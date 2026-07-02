## 秒杀优惠券下单接口

`POST /voucher-order/seckill/{id}` — **秒杀优惠券下单（异步处理，Redis+Lua+RabbitMQ 架构）**

### 主线

- `POST /voucher-order/seckill/{id}` — **秒杀下单入口**
  - [`seckillVoucher()`](#seckillVoucher) — 执行Lua脚本校验库存与去重 → 生成全局唯一订单ID → 发送RabbitMQ异步处理
    - [`RedisIdWorker.nextId()`](#nextId) — 基于Redis自增生成全局唯一ID（时间戳+序列号）
    - [Lua] `seckill.lua` — **原子操作**：查库存 → 查是否已下单 → 扣库存 → 记录下单用户 → 发Redis Stream消息
    - [RabbitMQ] `rabbitTemplate.convertAndSend("X", "XA", jsonStr)` — 发送订单消息到交换机X，路由到队列QA（TTL 10秒）

- `@RabbitListener(queues = "QA") receivedA()` — **正常消费：从QA队列消费订单**
  - 保存订单到 `tb_voucher_order`
  - 扣减 `tb_seckill_voucher.stock`

- `@RabbitListener(queues = "QD") receivedD()` — **死信队列消费：从QD队列消费（QA超时未ACK的消息）**
  - 保存订单到 `tb_voucher_order`
  - 扣减 `tb_seckill_voucher.stock`

- `POST /voucher/seckill` — **新增秒杀券（管理后台）**
  - [`addSeckillVoucher()`](#addSeckillVoucher) — 保存秒杀券到DB + 初始化Redis库存

- `GET /voucher/list/{shopId}` — **查询店铺优惠券列表**
  - [SQL] `queryVoucherOfShop()` — 左连接查询 `tb_voucher` + `tb_seckill_voucher`

---

### 详情

##### 入参
<details>
<summary>接收的参数及来源</summary>

| 接口 | 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|------|
| `POST /voucher-order/seckill/{id}` | voucherId | Long | 路径参数 | 秒杀优惠券ID |
| `POST /voucher/seckill` | voucher | Voucher | 请求体JSON | 优惠券+秒杀信息（含stock/beginTime/endTime） |
| `GET /voucher/list/{shopId}` | shopId | Long | 路径参数 | 商铺ID |
</details>

##### 表操作（总表）
<details>
<summary>涉及的数据表及字段变更</summary>

| 表 | 操作 | 关键字段 | 说明 |
|----|------|---------|------|
| `tb_voucher` | INSERT | id, shop_id, title, sub_title, rules, pay_value, actual_value, type=1, status=1 | 新增秒杀券 |
| `tb_seckill_voucher` | INSERT | voucher_id, stock, begin_time, end_time | 新增秒杀券库存信息 |
| `tb_seckill_voucher` | UPDATE | stock = stock - 1 | 扣减库存（带 `stock > 0` 条件防超卖） |
| `tb_voucher_order` | INSERT | id, user_id, voucher_id, pay_type=1, status=1 | 创建订单 |
| `tb_voucher` | SELECT + LEFT JOIN `tb_seckill_voucher` | 全部字段 + stock, begin_time, end_time | 查询店铺优惠券列表 |
</details>

##### 业务逻辑（以字段为着力点）

<details>
<summary>每个方法如何操作数据库字段，含分支/外部调用/回调</summary>

<a id="seckillVoucher"></a>
**seckillVoucher()** — [VoucherOrderServiceImpl.java:204](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/service/impl/VoucherOrderServiceImpl.java#L204)
- 作用：秒杀下单入口，**同步完成校验，异步完成订单落库**
- 流程：
  1. 从 `UserHolder` 获取当前登录用户ID
  2. 调用 `RedisIdWorker.nextId("order")` 生成全局唯一订单ID
  3. **执行 Lua 脚本** `seckill.lua`，传入 `[voucherId, userId, orderId]`
     - Lua 返回 `0`=成功 / `1`=库存不足 / `2`=重复下单
     - 如果 `r != 0` → 返回 `Result.fail("库存不足" 或 "不能重复下单")`
  4. Lua 执行成功后，构造 `VoucherOrder` 对象（含 id / userId / voucherId）
  5. 将订单 JSON 发送到 **RabbitMQ** 交换机 `X`，路由键 `XA`，进入队列 `QA`
     - QA 队列配置了 10 秒 TTL，超时未消费自动转发到死信交换机 `Y` → 死信队列 `QD`
  6. 直接返回 `Result.ok(orderId)` 给前端（**下单结果异步处理**）

<a id="nextId"></a>
**RedisIdWorker.nextId()** — [RedisIdWorker.java:21](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/utils/RedisIdWorker.java#L21)
- 作用：生成全局唯一分布式ID（64位long）
- 组成：**时间戳（高32位）+ 自增序列号（低32位）**
  - 时间戳 = 当前秒数 - 基准时间 `2022-01-01 00:00:00`（`1640995200L`）
  - 序列号 = Redis INCR `icr:order:{yyyy:MM:dd}`，按天自增（每天重置，方便统计）
- 工具：`自写方法 → stringRedisTemplate.opsForValue().increment()` — Redis 原子自增

<a id="lua-seckill"></a>
**[Lua] seckill.lua** — [seckill.lua](file:///e:/IDEA_code/dianping-master/src/main/resources/seckill.lua)
- 作用：**原子化执行**秒杀核心校验和扣减操作，避免并发竞态
- 入参：`ARGV[1]=voucherId`, `ARGV[2]=userId`, `ARGV[3]=orderId`
- Redis Key：
  - `seckill:stock:{voucherId}` — 库存
  - `seckill:order:{voucherId}` — 已下单用户集合（Set）
- 流程：
  1. `GET seckill:stock:{voucherId}` 获取库存
     - 如果 key 不存在 → 返回 `-1`（异常）
     - 如果 `stock <= 0` → 返回 `1`（库存不足）
  2. `SISMEMBER seckill:order:{voucherId} {userId}` 判断是否已下单
     - 如果已存在 → 返回 `2`（重复下单）
  3. `INCRBY seckill:stock:{voucherId} -1` 扣减库存
  4. `SADD seckill:order:{voucherId} {userId}` 记录下单用户
  5. `XADD stream.orders * userId ... voucherId ... id ...` 发消息到Redis Stream（**当前代码实际改用RabbitMQ，此步为遗留代码**）
  6. 返回 `0`（成功）

<a id="addSeckillVoucher"></a>
**addSeckillVoucher()** — [VoucherServiceImpl.java:46](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/service/impl/VoucherServiceImpl.java#L46) `[@Transactional]`
- 作用：运营后台新增秒杀券，**同步初始化 Redis 库存**
- 操作字段：
  - `tb_voucher.type`：设为 `1`（秒杀券）
  - `tb_voucher.status`：设为 `1`（上架）
  - `tb_seckill_voucher.stock`：写入传入的库存值
  - `tb_seckill_voucher.beginTime / endTime`：秒杀活动起止时间
- **Redis 初始化**：`SET seckill:stock:{voucherId} {stock}` — 将库存写入Redis，供Lua脚本扣减
- 工具：`自写方法 → stringRedisTemplate.opsForValue().set()` — Redis 基础操作

<a id="queryVoucherOfShop"></a>
**[SQL] queryVoucherOfShop()** — [VoucherMapper.xml:5](file:///e:/IDEA_code/dianping-master/src/main/resources/mapper/VoucherMapper.xml#L5)
- 作用：查询店铺的优惠券列表（含普通券和秒杀券）
- SQL：
  ```sql
  SELECT v.id, v.title, v.type, sv.stock, sv.begin_time, sv.end_time
  FROM tb_voucher v
  LEFT JOIN tb_seckill_voucher sv ON v.id = sv.voucher_id
  WHERE v.shop_id = #{shopId} AND v.status = 1
  ```
- 核心逻辑：
  - 左连接秒杀券表，秒杀券有 stock/beginTime/endTime，普通券为 null
  - `v.status = 1` 只查上架的优惠券
- [性能说明] 表 `tb_voucher` + `tb_seckill_voucher`，`shop_id` + `status` 建议建联合索引

<a id="listenerA"></a>
**@RabbitListener(queues = "QA") receivedA()** — [SeckillVoucherListener.java:32](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/listener/SeckillVoucherListener.java#L32)
- 作用：从正常队列 QA 消费秒杀订单，**异步落库**
- 操作字段：
  - `tb_voucher_order`：INSERT — `id`, `user_id`, `voucher_id`, `pay_type=1`, `status=1`
  - `tb_seckill_voucher.stock`：`SET stock = stock - 1`（带 `stock > 0` 条件防超卖）
- 注意：此处 **MQ 消费者直接操作 DB**（非事务），与前一个 `createVoucherOrder()` 的事务隔离

<a id="listenerD"></a>
**@RabbitListener(queues = "QD") receivedD()** — [SeckillVoucherListener.java:53](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/listener/SeckillVoucherListener.java#L53)
- 作用：从死信队列 QD 消费**超时消息**（QA 10秒未ACK自动转发）
- 操作字段：同 `receivedA()`，双写 `tb_voucher_order` 和 `tb_seckill_voucher.stock`
- 死信机制：
  - 正常队列 `QA` 配置 `x-dead-letter-exchange=Y`、`x-dead-letter-routing-key=YD`、`x-message-ttl=10000`
  - 消息在 QA 中停留超过 10 秒 → 自动转发到 `Y` 交换机 → 路由到死信队列 `QD`

<a id="rabbitmq-config"></a>
**RabbitMQ 队列配置** — [QueueConfig.java](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/config/QueueConfig.java)

| 组件 | 名称 | 类型 | 说明 |
|------|------|------|------|
| 交换机 X | `X` | Direct | 接收秒杀订单消息 |
| 交换机 Y | `Y` | Direct | 死信交换机 |
| 队列 QA | `QA` | — | 绑定 X，routingKey=XA，TTL=10s，死信→Y |
| 队列 QD | `QD` | — | 绑定 Y，routingKey=YD，死信队列 |
</details>

##### 出参
<details>
<summary>返回给前端的数据</summary>

| 接口 | 出参 | 说明 |
|------|------|------|
| `POST /voucher-order/seckill/{id}` | `Result.ok(orderId)` | 订单ID（创建实际是异步的，前端拿ID轮询或等通知） |
| 失败时 | `Result.fail("库存不足")` | 或 `"不能重复下单"` |
| `POST /voucher/seckill` | `Result.ok(voucherId)` | 创建的优惠券ID |
| `GET /voucher/list/{shopId}` | `Result.ok(List<Voucher>)` | 优惠券列表，含 stock/beginTime/endTime |
</details>

##### 整体架构图（文字描述）
<details>
<summary>秒杀核心链路</summary>

```
┌─────────────┐     ┌───────────────────────────────────────┐
│  前端请求     │     │  POST /voucher-order/seckill/{id}     │
│  秒杀下单     │ ──→ │  VoucherOrderController               │
└─────────────┘     └───────────────┬───────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────────┐
│  seckillVoucher()                (同步，毫秒级)              │
│                                                               │
│  1. UserHolder.getUser() → 获取 userId                       │
│  2. RedisIdWorker.nextId("order") → 生成全局唯一ID           │
│  3. EXECUTE seckill.lua (原子操作)                            │
│     ├─ GET seckill:stock:{voucherId}  → 库存不足? → return 1 │
│     ├─ SISMEMBER seckill:order:{id}   → 重复下单? → return 2 │
│     ├─ INCRBY stock -1                → 扣库存               │
│     ├─ SADD order set {userId}        → 记录下单用户         │
│     └─ return 0                       → 成功                 │
│  4. 构造 VoucherOrder → JSON                                  │
│  5. RabbitTemplate → X交换机 → QA队列 (TTL 10s)              │
│  6. 直接返回 Result.ok(orderId) 给前端                        │
└───────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                ┌────────────────────────────┐
                │   RabbitMQ 异步消费         │
                │                            │
        ┌───────┴───────┐         ┌──────────┴──────────┐
        │  队列 QA       │ 10s未ACK │   死信队列 QD       │
        │  (正常消费)     │ ──────→ │   (死信消费)        │
        │               │         │                     │
        │ receivedA()   │         │  receivedD()        │
        │               │         │                     │
        │ 1.INSERT       │         │ 1.INSERT            │
        │   tb_voucher_  │         │   tb_voucher_order  │
        │   order        │         │ 2.UPDATE            │
        │ 2.UPDATE       │         │   tb_seckill_       │
        │   tb_seckill_  │         │   voucher.stock -1  │
        │   voucher.stock-1│       │                     │
        └────────────────┘         └─────────────────────┘
```
</details>
