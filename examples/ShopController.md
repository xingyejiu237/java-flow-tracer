## 商铺管理接口

`@RequestMapping("/shop")` — 商铺的增删改查接口

### 主线

- `GET /{id}` — **根据商铺ID查询商铺详情（带缓存逻辑）**
  - [`queryById()`](#queryById) — 通过逻辑过期策略查询商铺缓存
    - [`CacheClient.queryWithLogicalExpire()`](#queryWithLogicalExpire) — 通用缓存工具方法，查Redis → 判断逻辑过期 → 过期则异步重建缓存
      - [`getById()`](#getById) — MyBatis-Plus根据ID查询数据库 [SQL]
      - [`setWithLogicalExpire()`](#setWithLogicalExpire) — 将数据封装逻辑过期对象写入Redis

- `POST /` — **新增商铺**
  - [`save()`](#save) — MyBatis-Plus写入数据库，返回商铺ID

- `PUT /` — **更新商铺信息（带缓存删除）** `[@Transactional]`
  - [`update()`](#update) — 先更新数据库，再删除Redis缓存
    - [`updateById()`](#updateById) — MyBatis-Plus更新数据库 [SQL]

- `GET /of/type` — **根据商铺类型分页查询（支持地理坐标距离排序）**
  - [`queryShopByType()`](#queryShopByType) — 按typeId分页查询，支持按距离排序
    - [Redis GEO] `stringRedisTemplate.opsForGeo().search()` — 查询指定范围内店铺ID及距离
    - [SQL] `query().in("id", ids).last("order by field(...)")` — 根据ID列表查询并保持GEO排序

- `GET /of/name` — **根据商铺名称关键字分页查询**
  - [SQL] `query().like("name", name).page()` — MyBatis-Plus按名称模糊查询分页

---

### 详情

##### 入参
<details>
<summary>接收的参数及来源</summary>

| 接口 | 参数 | 类型 | 来源 | 说明 |
|------|------|------|------|------|
| `GET /{id}` | id | Long | 路径参数 | 商铺ID |
| `POST /` | shop | Shop | 请求体JSON | 商铺完整信息（不含id，自增主键） |
| `PUT /` | shop | Shop | 请求体JSON | 商铺完整信息（必须含id） |
| `GET /of/type` | typeId | Integer | 请求参数 | 商铺类型ID |
| | current | Integer | 请求参数 | 页码，默认1 |
| | x | Double | 请求参数 | 经度（可选，传了则按距离排序） |
| | y | Double | 请求参数 | 纬度（可选，传了则按距离排序） |
| `GET /of/name` | name | String | 请求参数 | 商铺名称关键字（可选） |
| | current | Integer | 请求参数 | 页码，默认1 |
</details>

##### 表操作（总表）
<details>
<summary>涉及的数据表及字段变更</summary>

| 表 | 操作 | 关键字段 | 说明 |
|----|------|---------|------|
| `tb_shop` | SELECT | id, name, type_id, images, area, address, x, y, avg_price, sold, comments, score, open_hours, create_time, update_time | 按ID/类型/名称查询 |
| `tb_shop` | INSERT | 全部字段（不含id） | 新增商铺 |
| `tb_shop` | UPDATE | 按传入shop实体更新非空字段 | 更新商铺信息 |
</details>

##### 业务逻辑（以字段为着力点）

<details>
<summary>每个方法如何操作数据库字段，含分支</summary>

<a id="queryById"></a>
**queryById()** — [ShopServiceImpl.java:57](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/service/impl/ShopServiceImpl.java#L57)
- 作用：根据商铺ID查询商铺详情，使用**逻辑过期**缓存策略
- 调用 `CacheClient.queryWithLogicalExpire()` 完成缓存查询
- 如果返回 null，返回 `Result.fail("店铺不存在！")`
- 否则返回 `Result.ok(shop)`

<a id="queryWithLogicalExpire"></a>
**CacheClient.queryWithLogicalExpire()** — [CacheClient.java:74](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/utils/CacheClient.java#L74)
- 作用：通用缓存工具方法，按"逻辑过期"策略查询缓存
- 步骤：
  1. 从 Redis 获取 `cache:shop:{id}` 的 JSON 数据
  2. 如果 key 不存在 → 直接返回 null（代表店铺不存在）
  3. 将 JSON 反序列化为 `RedisData` 对象，从中取出 `Shop` 数据和逻辑过期时间 `expireTime`
  4. **判断是否过期**：`expireTime.isAfter(LocalDateTime.now())`
     - 未过期 → 直接返回商铺数据
     - 已过期 → 进入缓存重建流程
  5. 缓存重建：尝试获取互斥锁 `lock:shop:{id}`（Redis SETNX，10秒过期）
     - 获取成功 → 提交异步线程执行重建：调用 `dbFallback.apply(id)` 查数据库 → `setWithLogicalExpire()` 写入新缓存 → 释放锁
     - 获取失败 → 跳过，直接返回**过期的商铺数据**
- 工具：`自写方法 → stringRedisTemplate.opsForValue().set()/get()` — Redis 基础操作

<a id="getById"></a>
**[SQL] getById()** — MyBatis-Plus 内置方法
- 作用：根据主键 ID 查询 `tb_shop` 表
- SQL: `SELECT * FROM tb_shop WHERE id = ?`
- [性能说明] 表 `tb_shop`，主键索引 `id`

<a id="setWithLogicalExpire"></a>
**setWithLogicalExpire()** — [CacheClient.java:33](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/utils/CacheClient.java#L33)
- 作用：将数据封装为 `RedisData`（含数据本体 + 逻辑过期时间），写入 Redis
- 操作字段：
  - `RedisData.expireTime`：当前时间 + 30分钟（`CACHE_SHOP_TTL`）
  - `RedisData.data`：商铺 JSON 数据

<a id="update"></a>
**update()** — [ShopServiceImpl.java:234](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/service/impl/ShopServiceImpl.java#L234) `[@Transactional]`
- 作用：更新商铺信息，并删除缓存保证一致性
- 入参校验：`shop.id` 为空则返回 `Result.fail("店铺id不能为空")`
- 操作字段：
  - `tb_shop` 中对应 `id` 的行的全部字段：根据 `shop` 实体中非 null 字段更新
- 缓存策略：先更新数据库，再删除 Redis key `cache:shop:{id}`（保证最终一致性）

<a id="updateById"></a>
**[SQL] updateById()** — MyBatis-Plus 内置方法
- SQL: `UPDATE tb_shop SET ... WHERE id = ?`

<a id="queryShopByType"></a>
**queryShopByType()** — [ShopServiceImpl.java:247](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/utils/../service/impl/ShopServiceImpl.java#L247)
- 作用：按商铺类型分页查询，支持按地理位置距离排序
- **[分支]** 如果 `x==null || y==null`（不传坐标）：
  - 直接按 `type_id` 查询数据库分页，每页 `DEFAULT_PAGE_SIZE=5` 条
- **[分支]** 如果传了坐标：
  1. 计算分页参数 `from` 和 `end`
  2. **Redis GEO 查询**：`stringRedisTemplate.opsForGeo().search(SHOP_GEO_KEY+typeId, x, y, 5000米, limit end)` — 从 Redis GEO 集合中查询 5000 米范围内的店铺，按距离排序，获取 `end` 条结果（含距离）
  3. 解析结果：跳过前 `from` 条（实现分页），提取 `shopId` 和 `distance`
  4. **MySQL 查询**：`query().in("id", ids).last("ORDER BY FIELD(id, ...))"` — 根据 ID 列表查询，保持与 GEO 排序一致
  5. 将 Redis 查到的 `distance` 设置到 `shop.distance` 字段（该字段非 DB 映射，`@TableField(exist=false)`）
- 工具：`自写方法 → stringRedisTemplate.opsForGeo().search()` — Redis GEO 地理位置搜索

<a id="queryByTypeNoGeo"></a>
**普通分页（无坐标）** — [ShopServiceImpl.java:251](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/service/impl/ShopServiceImpl.java#L251)
- [SQL] `SELECT * FROM tb_shop WHERE type_id = ? LIMIT ?` — 按 typeId 条件分页查询
- [性能说明] 表 `tb_shop`，`type_id` 建议建普通索引

**按名称模糊查询** — [ShopController.java:93](file:///e:/IDEA_code/dianping-master/src/main/java/com/hmdp/controller/ShopController.java#L93)
- 直接在 Controller 中通过 MyBatis-Plus 的 `like()` 方法完成
- 如果 `name` 为空字符串或 null，则忽略 name 条件（`StrUtil.isNotBlank(name)` 控制）
- 每页最大 `MAX_PAGE_SIZE=10` 条
</details>

##### 出参
<details>
<summary>返回给前端的数据</summary>

统一使用 `Result` 包装：

| 接口 | 出参 | 说明 |
|------|------|------|
| `GET /{id}` | `Result.ok(Shop)` | Shop 实体，含所有商铺字段 + 距离（仅在按距离查询时有值） |
| `POST /` | `Result.ok(shopId)` | 新增的商铺 ID |
| `PUT /` | `Result.ok()` | 空成功响应 |
| `GET /of/type` | `Result.ok(List<Shop>)` | Shop 列表，含 distance 字段（按距离查询时） |
| `GET /of/name` | `Result.ok(List<Shop>)` | Shop 列表 |
</details>
