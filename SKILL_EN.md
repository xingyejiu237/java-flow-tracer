---
name: "java-code-flow-tracer"
description: "Analyze the complete data flow of a Java Controller endpoint and generate structured documentation. Invoke when the user asks to 'analyze XXX endpoint', 'trace XXX flow', or 'how does XXX work'."
---

# Java Code Flow Tracer

## Trigger Conditions

Invoke this skill **immediately** when the user says any of the following:
- "analyze XXX endpoint / method"
- "trace the flow of XXX"
- "how does XXX work"
- "explain the data flow of XXX"
- "梳理 XXX 接口 / 功能"
- "XXX 的链路 / 数据流"
- "XXX 的流程是什么"

Do not reply with text first — start analyzing directly.

## Core Analysis Principles

### Layering Strategy

- **Business layer** (validation, state checks, field operations): Analyze carefully — this is where business logic lives. **Use database fields as anchors** — treat each field as a "switch/knob" and describe how logic operates on them.
- **Utility layer** (FFmpeg frame extraction, Thread launches, OSS uploads, ConcurrentHashMap): One-sentence summary of "what it does". **Do not** drill into the call chain.

### Handling Uncertainty

- Uncertain branch paths → list all possibilities, mark with `[Branch]` in business logic
- Uncertain external service calls → mark with `[External Call Inferred]`, **must** attribute to a specific calling method, format: `selfMethod() → [External Call Inferred] feignClient.xxx()`
- Callbacks / async invocations → mark with `[Callback]` in business logic, explain trigger conditions

### Method Description Conventions

**Utility call chain**: Write `self-starting-method → final-utility-method`, skip intermediate pass-through methods (readers can find those via IDE navigation).

**External calls**: Must clarify two parts —
1. Attribution: `selfMethod() → [External Call Inferred] feignClient.xxx()`
2. How the return value is used: describe how the method body obtains/filters it (e.g., `.stream().filter().findFirst()`), not just "the API returns XX".

**If-guard validations**: Summarize parameter/state validity checks at the beginning of a method in one sentence — what conditions are filtered out. Don't list line by line.

**Methods not directly operating on DB fields**: Must state "this method serves which database field operation", so readers understand its purpose in the data flow.

**Field naming convention**: Write Java entity/VO property names (e.g., `order.status`), since that's what readers see in entity/MyBatis-Plus setters. On first occurrence, annotate with entity name and DB mapping in parentheses: `order.status` (`Order.status → t_order.status`). Subsequent fields from the same entity can omit the mapping.

## Output Template

````markdown
## [Feature Name]

### Mainline

Expand a tree of all self-written methods. Each node is a method name, clickable to jump to "Business Logic" details. Write only method names and one-sentence descriptions — no locations or signatures here.

Use Markdown nested lists. **Do not** use code blocks (```` ` ```), otherwise anchor links will break.

- `POST /xxx` — **one-line description of what it does**
  - [`subMethodA()`](#a) — one-line description
    - [`subMethodA.1()`](#a1) — one-line description
    - [`subMethodA.2()`](#a2) — one-line description
  - [`subMethodB()`](#b) — one-line description [Shared Method]
  - [SQL] `mapperMethod()` — one-line description (SQL query with dedup/filter logic)
  - [`subMethodC()`](#c) — one-line description

- `GET /xxx` — **another flow**
  - [`subMethodD()`](#d) — one-line description

- `@Scheduled(xxx)` — **if there is a scheduled task**
  - [`subMethodE()`](#e) — one-line description

**Mainline structure rules**:
- Expand **all key self-written methods** (non-framework, non-library) under each HTTP endpoint, indentation indicates nesting level
- Each method name uses a Markdown anchor link `[methodName](#anchor)` jumping to "Business Logic" details below
- Third-party tool calls (OSS upload, AI APIs, video frame extraction) are NOT separate nodes — they belong inside the self-written methods that invoke them
- If a self-written method calls another self-written method, indent further in the tree
- **Note**: Anchor links inside code blocks are rendered as plain text and won't work, so the mainline MUST use list format, not code blocks

**SQL node rules**:
- SQL queries in Mapper XML are listed as independent nodes in the mainline tree, since they are the first stop in the data flow
- Format: `[SQL] mapperMethodName()`, also with an anchor link to "Business Logic" details
- In business logic, for SQL nodes write only **business meaning** (filter conditions, dedup rules, sort logic) — do not explain syntax line by line
- Provide a `file:///` link to the Mapper XML file so readers can view the raw SQL if needed
- May include a `[Performance Notes]` paragraph with involved tables, key columns, and suggested indexes

**Shared Method tag**:
- When a method in the call chain has no effect on the Controller's **actual input parameters** (e.g., the method processes fieldA but the Controller never passes fieldA), yet it's still executed in the chain, mark it `[Shared Method]` in both the mainline and details
- Meaning: AI judges that this method does not utilize the endpoint's actual input params in this call chain — likely retained due to code reuse with other endpoints
- **Note**: This tag is AI judgment, not a recommendation to delete — it may be reserved for future extension or be a reasonable cost of shared code
- Only tag methods that are truly "ineffective" for this endpoint's input params; effective methods get no tag

---

### Details

##### Input Parameters
<details>
<summary>Parameters received and their sources</summary>

| Param | Type | Source | Description |
|-------|------|--------|-------------|
| param1 | Long | Request param | ... |
</details>

##### Table Operations (Summary)
<details>
<summary>Involved database tables and field changes</summary>

Reference DB table docs: `docs/entity/*.md`

| Table | Operation | Key Fields | Description |
|-------|-----------|------------|-------------|
| t_order | INSERT | type=1, status=1, field1, field2 | Written on creation |
| t_order | UPDATE | status=0, closeTime=now | Updated on close |
| t_order | SELECT | type, status | Query for status validation |
</details>

##### Business Logic (Field-Focused)
<details>
<summary>How each method operates on database fields, including branches/external calls/callbacks</summary>

Describe each method in mainline order, **centered on which database fields are operated on**. Branches, external calls, and callbacks are written inline within their respective methods.

<a id="a"></a>
**subMethodA()** — [FileName:line](file:///absolute/path)
- Purpose: one-line description
- Input validation: filters out 3 conditions including null status, non-existent order [Branch]
- Field operations:
  - `order.status` (`Order.status → t_order.status`): validates it equals 1, otherwise returns early (idempotent) [Branch]
  - `order.closeTime`: set to `LocalDateTime.now()` on close
- [External Call Inferred] via `inventoryService.queryStock()` — obtains stock list, uses `.stream().filter().findFirst()` to match item by `skuId`
- Utility: `selfMethod → ossClient.upload()` — uploads image to OSS

<a id="b"></a>
**subMethodB()** — [FileName:line](file:///absolute/path) `[Shared Method]`
- Purpose: one-line description
- *AI judgment: This method has no actual effect in this endpoint's call chain (Controller only passes fieldX, not fieldY). Retained due to code reuse with other endpoints.*
- Does not directly operate on DB fields. Serves the writing of `order_item.itemType`: dispatches analysis task to remote service, so that when it later calls back `handleCallback()`, it can write `itemType=2` (analysis result) to `t_order_item`
- Input `enableFlag=1` start → notifies remote service to begin; `=0` stop → notifies remote service to stop
- [External Call Inferred] subMethodB() → `analyticsClient.submitTask()` — dispatches analysis task

<a id="sql-mapperMethod"></a>
**[SQL] mapperMethod()** — [MapperXMLFileName:line](file:///absolute/path)
- Purpose: one-line description of what this SQL query does
- Query conditions: briefly list main filter conditions
  - `ta.is_deleted = 0`
  - `ta.exec_status IN (1,2)` — only query running/pending
- Core logic: one-line description of the most critical business rule in the SQL (e.g., dedup, exclusion)
- Sort: `ORDER BY ...`
- [Performance Notes] Involved tables: `t_xxx`, `t_yyy`; key columns: `exec_status`, `sku_id`, `task_id`; suggested indexes: `t_xxx(exec_status, is_deleted)` etc.
- Raw SQL: see [MapperXMLFileName](file:///absolute/path/to/xml)

<a id="c"></a>
**subMethodC()** — [FileName:line](file:///absolute/path)
- Purpose: one-line description
- Field operations:
  - `order_item.itemType` (`OrderItem.itemType → t_order_item.item_type`): INSERT as 1 (default type)
  - `order_item.resultType`: INSERT as 6 (specific result type)
- [Branch] If target type is not in allowed set → throw exception

Simpler methods may be combined into one description.
</details>

##### Output Parameters
<details>
<summary>Data returned to frontend</summary>

If there are nested VOs, indicate field ownership:

**Outer VO** (e.g., OrderDetailVO):

| Field | Type | Description |
|-------|------|-------------|
| field1 | Boolean | ... |
| nestedList | List\<SubVO\> | Nested sub-VO list — see fields below |

**SubVO** (nested within field1):

| Field | Type | Description |
|-------|------|-------------|
| subField1 | String | ... |
</details>
````

## Required Reference Materials

1. **Database table docs**: `docs/entity/*.md` — must read corresponding table docs before documenting table operations
2. **Project conventions**: `rules/project-conventions.md` — especially cross-module query conventions and transaction conventions (optional; general best practices used if absent)

## Notes

- **Must** write the final analysis result to a `.md` file. **Do not** output the full document directly in the chat. If the user has not specified an output directory, default to the project root and notify the user "Written to XXX.md".
- **Do not** create separate sections for "Entry Point", "Methods", "Branches" etc. — they all belong inline within "Business Logic"
- **Do not** repeat entry point info (location, method signature) already in the mainline — the mainline index is sufficient
- The table operations summary **must** cover all involved tables, each row describing operation type and key fields — this is the core for understanding the feature
- In business logic, each method uses `<a id="anchor"></a>` as anchor, one-to-one with method names in the mainline tree
- The mainline tree **must** expand all key self-written methods under each entry point, not just the first level — missing methods prevent readers from fully understanding the data flow
