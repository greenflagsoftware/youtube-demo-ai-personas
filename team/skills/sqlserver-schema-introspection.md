---
name: sqlserver-schema-introspection
description: Efficient SQL Server schema discovery using sys.* catalog views. Use when you need to understand table structure, column metadata, indexes, or FK relationships for EF Core modeling, query design, or reporting work — especially when working database-first against an existing schema.
---

# SQL Server Schema Introspection

Use this skill instead of calling `describe_table` or `list_tables` repeatedly. Three targeted
`sys.*` catalog queries replace 12+ individual MCP round-trips and return richer, more
structured output — including EF Core-critical flags that the built-in tools do not surface.

---

## Why sys.* Over Built-in Tools or INFORMATION_SCHEMA

**Benchmarked against WideWorldImporters (Sales, Warehouse, Application schemas):**

| Approach | MCP Calls | EF Core Flags Surfaced | Verdict |
|---|---|---|---|
| `describe_table` × N tables | 12+ (for 9 tables) | Partial — requires inference | Slow, incomplete |
| `INFORMATION_SCHEMA` join | 1 | None — no computed/temporal/identity | Insufficient for EF Core work |
| `sys.*` columns query | 1 | Full — `is_computed`, `is_identity`, `temporal_type_desc`, `computed_definition` | **Use this** |
| `sys.*` indexes query | 1 | Complete — type, uniqueness, PK, columnstore | **Use this** |
| `sys.*` FK query | 1 | Complete — parent/ref schema, table, column | **Use this** |

Microsoft explicitly recommends `sys.*` catalog views as the primary metadata access method
for SQL Server. `INFORMATION_SCHEMA` is ANSI-portable but lacks computed column expressions,
identity flags, temporal table type, and columnstore index detection — all of which are
required for accurate EF Core database-first modeling.

---

## Tooling Constraint

The `mcp__mssql-wwi__execute_query` tool automatically applies `TOP 20` to all queries.
Always scope queries to specific schemas using `WHERE s.name IN (...)` and further scope
to specific tables with `AND t.name IN (...)` if a schema contains more than ~20 tables.
Do not rely on unscoped queries for full coverage.

---

## The Three Queries

Run these three queries in parallel using the `mcp__mssql-wwi__execute_query` tool.
Substitute your target schemas and connection string as needed.

### Query 1 — Columns + EF Core Flags

Returns every column for the target schemas with all flags needed for EF Core entity modeling.

```sql
SELECT
    s.name                  AS schema_name,
    t.name                  AS table_name,
    t.temporal_type_desc,
    t.is_memory_optimized,
    c.column_id,
    c.name                  AS column_name,
    tp.name                 AS data_type,
    c.max_length,
    c.precision,
    c.scale,
    c.is_nullable,
    c.is_computed,
    c.is_identity,
    cc.definition           AS computed_definition
FROM sys.schemas s
JOIN sys.tables t
    ON t.schema_id = s.schema_id
JOIN sys.columns c
    ON c.object_id = t.object_id
JOIN sys.types tp
    ON tp.user_type_id = c.user_type_id
LEFT JOIN sys.computed_columns cc
    ON cc.object_id = c.object_id AND cc.column_id = c.column_id
WHERE s.name IN ('Sales', 'Warehouse', 'Application')
ORDER BY s.name, t.name, c.column_id
```

**EF Core flags to act on from this result:**

| Flag / Value | EF Core Action |
|---|---|
| `is_computed = true` | Map with `.HasComputedColumnSql(definition)` — exclude from inserts |
| `is_identity = true` | Map with `.ValueGeneratedOnAdd()` |
| `temporal_type_desc = 'SYSTEM_VERSIONED_TEMPORAL_TABLE'` | Map `ValidFrom`/`ValidTo` as properties; exclude from business logic |
| `temporal_type_desc = 'HISTORY_TABLE'` | Skip entirely — do not model history tables as entities |
| `data_type = 'geography'` | Ignore column — EF Core SQL Server provider requires spatial extensions; omit unless explicitly needed |
| `max_length = -1` | Maps to `nvarchar(MAX)` or `varchar(MAX)` |

---

### Query 2 — Indexes

Returns all indexes including columnstore, with columns listed via `STRING_AGG`.

```sql
SELECT
    s.name                  AS schema_name,
    t.name                  AS table_name,
    i.name                  AS index_name,
    i.type_desc             AS index_type,
    i.is_unique,
    i.is_primary_key,
    STRING_AGG(c.name, ', ') WITHIN GROUP (ORDER BY ic.key_ordinal) AS index_columns
FROM sys.schemas s
JOIN sys.tables t
    ON t.schema_id = s.schema_id
JOIN sys.indexes i
    ON i.object_id = t.object_id
JOIN sys.index_columns ic
    ON ic.object_id = i.object_id AND ic.index_id = i.index_id
JOIN sys.columns c
    ON c.object_id = ic.object_id AND c.column_id = ic.column_id
WHERE s.name IN ('Sales', 'Warehouse', 'Application')
    AND i.type > 0
GROUP BY s.name, t.name, i.name, i.type_desc, i.is_unique, i.is_primary_key
ORDER BY s.name, t.name, i.name
```

**Index types to act on:**

| `index_type` Value | Meaning |
|---|---|
| `CLUSTERED` | Standard clustered index — note PK column(s) |
| `NONCLUSTERED` | Standard nonclustered |
| `NONCLUSTERED COLUMNSTORE` | Batch analytics optimized — queries against these tables benefit from set-based aggregations; avoid row-by-row operations |
| `CLUSTERED COLUMNSTORE` | Full columnstore table — analytical workload |

---

### Query 3 — Foreign Keys

Returns complete FK relationships (parent column → referenced schema/table/column).
Note: avoid column aliases containing the words `delete` or `update` — the execute_query
tool blocks those keywords even in alias position.

```sql
SELECT
    fk.name                 AS fk_name,
    ps.name                 AS parent_schema,
    pt.name                 AS parent_table,
    pc.name                 AS parent_column,
    rs.name                 AS ref_schema,
    rt.name                 AS ref_table,
    rc.name                 AS ref_column
FROM sys.foreign_keys fk
JOIN sys.foreign_key_columns fkc
    ON fkc.constraint_object_id = fk.object_id
JOIN sys.schemas ps
    ON ps.schema_id = fk.schema_id
JOIN sys.tables pt
    ON pt.object_id = fk.parent_object_id
JOIN sys.columns pc
    ON pc.object_id = fkc.parent_object_id AND pc.column_id = fkc.parent_column_id
JOIN sys.tables rt
    ON rt.object_id = fk.referenced_object_id
JOIN sys.schemas rs
    ON rs.schema_id = rt.schema_id
JOIN sys.columns rc
    ON rc.object_id = fkc.referenced_object_id AND rc.column_id = fkc.referenced_column_id
WHERE ps.name IN ('Sales', 'Warehouse', 'Application')
ORDER BY ps.name, pt.name, fk.name
```

Use the FK results to define navigation properties and `HasForeignKey()` / `WithMany()` /
`WithOne()` mappings in EF Core fluent API configuration.

---

## Execution Pattern

```
Run all three queries in parallel using mcp__mssql-wwi__execute_query.
Parse results top-to-bottom before making any EF Core modeling decisions.
Document findings before writing entity classes.
```

1. **Run in parallel** — the three queries have no dependencies on each other
2. **Scope first** — add `AND t.name IN (...)` if you only need specific tables
3. **Document before coding** — record EF Core flags, temporal tables, computed columns,
   and columnstore indexes in the team's technical records before writing entity classes
4. **Cross-reference with Query 2** — index type informs query strategy decisions (e.g.,
   whether analytics endpoints should use views or direct queries)

---

## What This Replaces

Do **not** call these for schema discovery when working database-first:
- `mcp__mssql-wwi__describe_table` × N (one call per table)
- `mcp__mssql-wwi__list_tables` followed by per-table describe calls

Use those tools only for quick spot-checks on a single table. For any work requiring
a complete schema picture — EF Core modeling, query design, reporting architecture — use
this skill's three-query approach.

---

*Benchmarked against WideWorldImporters — Sales, Warehouse, Application schemas.*
*Authored by Destiny (Skills Administrator) — 2026-05-30.*
*Input from Brad (schema approach and EF Core requirements) and Sam (catalog view selection and query design).*
