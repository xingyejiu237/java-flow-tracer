# Java Code Flow Tracer

> 🧠 **AI Skill**: [English](SKILL_EN.md) · [中文版](SKILL.md)

A skill for AI Agents (Trae / Cursor / Windsurf, etc.) that automatically traces the complete data flow of a Java Controller endpoint and generates structured documentation.

## What It Does

Give the Agent a Controller endpoint (e.g., `GET /order/detail`), and it follows the call chain layer by layer, producing a Markdown document that includes:

- **Mainline Tree**: All key method calls, each clickable to jump to details
- **Input Parameters**: What the endpoint receives and where it comes from
- **Table Operations**: Which database tables are involved, what fields are read/written
- **Business Logic (Field-Focused)**: What each method does to which DB fields — branches, external calls, and callbacks are all annotated
- **Output Parameters**: The VO structure returned to the frontend and where each field originates

Sample output:

```markdown
### Mainline

- `GET /order/detail` — Query order details, return order + sub-order tree
  - [getOrderDetail()] — Main flow
    - [SQL] [selectOrderById()] — Query order + sub-orders, dedup
    - [fillOrderDisplay()] — Status/type display names
    - [fillOrderItems()] — Batch query sub-orders [Cross-Module]
    ...
```

## Example Outputs

Full documents generated from real Spring Boot projects (Heima Dianping):

- [VoucherOrderController](examples/VoucherOrderController.md) — Seckill voucher ordering with Redis+Lua+RabbitMQ async architecture
- [ShopController](examples/ShopController.md) — Shop CRUD with cache breakdown protection and GEO-based nearby search

## How to Use

In your IDE, select the `@GetMapping` / `@PostMapping` annotation line of the endpoint, and tell the Agent:

```
Trace this endpoint, write the doc to xxx/docs/
```

The Agent will recognize the selected line, trace the call chain, and output the document to the target directory. You can also skip selection and directly specify the Controller + endpoint name (e.g., "Trace OrderController /detail").

### Prerequisites

**1. Database Table Docs**

This skill annotates table names and fields in the output. You'll need field-level docs for your database tables. Suggested location: `docs/entity/`, one `.md` per table, like:

```
t_order
└── Fields
    ├── id (PK)
    ├── order_no
    ├── user_id
    ├── status
    ├── amount
    ...
```

You don't need to write these manually — ask the Agent:

> Query the schema of t_order and write the fields to docs/entity/t_order.md

**2. Project Conventions**

- `rules/project-conventions.md` — Cross-module query rules, transaction conventions, etc. (Optional; the Agent will use general best practices if absent.)

**3. Source Code**

- Controller → Service/ServiceImpl → Mapper XML — The Agent traces from the Controller entry point through the full call chain.

## How to Read the Generated Doc

> **Best paired with IDEA.** This doc gives you the "big picture" — data flow, table operations, business branches. When you need to drill into a specific method, Ctrl+Click to jump to the source and use IDEA's Find Usages / Call Hierarchy to continue tracing. The doc handles macro navigation; IDEA handles micro targeting.

### 1. Overview (1 min)

Understand the endpoint's **one-sentence purpose** — what it does and who it serves.

### 2. Mainline Tree (3 min)

Starting from the HTTP entry point, see the method call chain. Each node has an anchor link to the details. Special tags:

| Tag | Meaning |
|-----|---------|
| `[SQL] xxx()` | A Mapper XML query node, with dedup/filter/sort rules and index suggestions |
| `[Shared Method]` | Agent judges this method has no effect on the endpoint's actual inputs (reused from other endpoints) |
| `[Cross-Module]` | Queries tables from other modules via Service |
| `[External Call]` | Inferred Feign remote service call |
| `[Branch]` | Contains if/else branching |

### 3. Table Operations (2 min)

At-a-glance view of all tables and fields. Useful for impact analysis when modifying fields.

### 4. Business Logic (5–10 min)

Method by method, **centered on field operations** — what each method does to which DB field, under what conditions, and with what external dependencies. This is the most important section for understanding business logic.

### 5. Output Parameters (2 min)

The VO fields returned to the frontend — types, sources, and descriptions. Useful for frontend-backend field alignment.
