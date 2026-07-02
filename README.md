# Java 代码单功能梳理

> 🧠 **AI Skill 说明**: [中文版](SKILL.md) · [English](SKILL_EN.md)

一个用于 AI Agent（Trae / Cursor / Windsurf 等）的 skill，自动分析 Java Controller 接口的完整数据流，生成结构化笔记。

## 它做什么

你给 Agent 一个 Controller 接口（如 `GET /order/detail`），它追着调用链一层层往下挖，最终输出一份 Markdown 文档，包含：

- **主线树**：所有关键方法调用链，可点击跳转到详情
- **入参表**：接口接收哪些参数、从哪来
- **表操作总表**：涉及哪些数据库表、读/写什么字段
- **业务逻辑（以字段为着力点）**：每个方法操作了哪些 DB 字段，分支逻辑、外部调用、AI 回调都标清楚
- **出参表**：返回给前端的 VO 字段结构和来源

输出长这样（截取自实际产物）：

```markdown
### 主线

- `GET /order/detail` — 查询订单详情，返回订单+子订单树
  - [getOrderDetail()] — 主流程
    - [SQL] [selectOrderById()] — 查询订单+子订单，去重
    - [fillOrderDisplay()] — 状态/类型中文名
    - [fillOrderItems()] — 批量查子订单 [跨模块]
    ...
```

## 示例输出

基于真实 Spring Boot 项目（黑马点评）生成的完整文档：

- [VoucherOrderController](examples/VoucherOrderController.md) — 秒杀优惠券下单，Redis+Lua+RabbitMQ 异步架构
- [ShopController](examples/ShopController.md) — 商铺 CRUD + 缓存击穿防护 + GEO 附近搜索

## 怎么用

在 Controller 文件里选中接口的 `@GetMapping` / `@PostMapping` 注解行，直接对 Agent 说：

```
梳理一下这个接口功能，文档写到 xxx/代码功能/
```

Agent 会自动识别选中的行，追着调用链一层层往下挖，按模板输出到目标目录。也可以不选中，直接说具体的 Controller + 接口名（如"梳理一下 OrderController /detail 接口"）。

### 前提条件

**1. 准备数据库表文档**

此 skill 输出时需要在"表操作总表"中标注涉及的数据库表和字段，因此项目根目录下需要有一份数据库表字段说明文档。建议放到 `docs/entity/` 目录下，一个表一个 `.md` 文件，格式如下：

```
t_order
└── 字段
    ├── id (主键)
    ├── order_no
    ├── user_id
    ├── status
    ├── amount
    ...
```

你不需要手写——可以向 Agent 提问让它生成：

> 去查数据库 t_order 的表结构，把字段列出来写到 docs/entity/t_order.md

**2. 项目规范文档**

- `rules/项目代码规范.md` — 跨模块查询规范、事务规范等（可选，没有的话 Agent 会按通用规范判断）

**3. 实际代码**

- Controller → Service/ServiceImpl → Mapper XML — Agent 会从 Controller 入口逐层追踪调用链

## 怎么看生成的文档

> **配合 IDEA 使用效果最佳。** 这份文档帮你建立"大局观"（数据流向、表操作、业务分支），当你需要深入某个方法时，直接 Ctrl+Click 跳转到源码，利用 IDEA 的 Find Usages / Call Hierarchy 继续追踪。文档负责宏观导航，IDEA 负责微观定位。

### 1. 先看功能概述（1分钟）

了解这个接口的**一句话定位**——它主要干什么、面向谁。

### 2. 主线树（3分钟）

从 HTTP 入口开始，看方法调用链。每个节点有锚点，点击跳到详情。树里有特别标记：

| 标记 | 含义 |
|------|------|
| `[SQL] xxx()` | Mapper XML 的 SQL 查询节点，含去重/过滤/排序规则和性能索引建议 |
| `[共享方法]` | AI 判断该方法在此接口链中未利用实际入参（复用了其他接口的通用代码） |
| `[跨模块]` | 通过 Service 查了其他模块的表 |
| `[外部调用]` | 推测调用了 Feign 远程服务 |
| `[分支]` | 存在 if/else 分支路径 |

### 3. 表操作总表（2分钟）

一览接口涉及的所有数据表和读写字段。如果改字段，可以从这里快速评估影响面。

### 4. 业务逻辑（5-10分钟）

按方法逐个展开，**以字段为着力点**——每个方法对哪个 DB 字段做了什么操作、什么条件触发、外部依赖是什么。这是理解业务最重要的部分。

### 5. 出参表（2分钟）

前端收到的 VO 字段、类型、来源，适合做前后端联调对字段时使用。
