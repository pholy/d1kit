# d1kit

Small typed D1 repository kit for **Blood 0.0.23** + **Cloudflare Workers (Artery / artery-workers 0.3.0)**.

It is a **mini-ORM**, not a full ORM: SQL stays explicit, but table/column names, bind values, and common write shapes are centralized and type-directed.

## Why

Hand-written D1 access often drifts into stringly-typed plumbing:

- SQL strings with scattered `?` params
- manual row mapping (`rows.text("name")`, `rows.int("id")`)
- repeated tenant/owner scope (`WHERE account_id = ? ...`) in every query
- easy to mix up column order / param order

`d1kit` makes the safe path small:

- table/column defs are constants (`Table`, `Col<T>`)
- write helpers build `Stmt { sql, params }` for `Db.run/query/rows`
- tenant-scoped helpers require the scope key
- reads use Artery's `@derive(artery.FromRow)` + `artery.Rows` (`rows.all()?/first()?`)
- complex joins/aggregates remain explicit SQL; map them with `FromRow`

## Versions (pinned / tested)

- Blood: `0.0.23` (`~/.blood/bin/blood`)
- Artery: `artery-workers ^0.3.0` (npm devDependency; Blood workspace resolves `node_modules/artery-workers/artery`)

## Install / layout

This repo is a plain Blood package with an Artery dependency:

```text
package.blood      # Package { name: "d1kit", deps: [Dep { name: "artery" }] }
workspace.blood    # Workspace { members: [".", "node_modules/artery-workers/artery"] }
package.json       # npm devDependency on artery-workers (provides the artery Blood package)
lib.blood          # library
lib_test.blood     # native tests
migrations/        # hand-written SQL migration example
```

Install deps and run tests:

```sh
npm install
~/.blood/bin/blood test
```

## API

### Core types

```blood
pub struct Table { pub name: str }
pub struct Col<T> { pub table: str, pub name: str }      // T documents intended field type
pub struct Binding { pub column: str, pub value: artery.Value }
pub struct Where { pub sql: str, pub params: Vec<artery.Value> }
pub struct Stmt { pub sql: str, pub params: Vec<artery.Value> } // pass to Db.run/query/rows
```

### Schema definition (constants)

```blood
pub const POSTS: Table = Table { name: "posts" }
pub const POST_ID: Col<i64> = Col<i64> { table: "posts", name: "id" }
pub const POST_ACCOUNT_ID: Col<i64> = Col<i64> { table: "posts", name: "account_id" }
pub const POST_TITLE: Col<str> = Col<str> { table: "posts", name: "title" }
```

### Typed bindings (value type checked at call site)

```blood
bind_i64(col: Col<i64>, value: i64) -> Binding
bind_str(col: Col<str>, value: str) -> Binding
bind_bool(col: Col<bool>, value: bool) -> Binding               // stored as 0/1
bind_bytes(col: Col<Vec<u8>>, value: Vec<u8>) -> Binding
bind_opt_str(col: Col<Option<str>>, value: Option<str>) -> Binding
bind_opt_i64(col: Col<Option<i64>>, value: Option<i64>) -> Binding
bind_some_str(col: Col<Option<str>>, value: str) -> Binding
bind_null_str(col: Col<Option<str>>) -> Binding
```

### WHERE / statements

```blood
eq_i64(col: Col<i64>, value: i64) -> Where
eq_str(col: Col<str>, value: str) -> Where
is_null<T>(col: Col<Option<T>>) -> Where
and_all(move clauses: Vec<Where>) -> Where

insert(table: Table, move values: Vec<Binding>) -> Stmt
insert_or_ignore(table: Table, move values: Vec<Binding>) -> Stmt
update(table: Table, move values: Vec<Binding>, move where: Where) -> Stmt  // WHERE required
delete(table: Table, move where: Where) -> Stmt                            // WHERE required

select_where(table: Table, select_sql: str, move where: Where) -> Stmt
select_where_suffix(table: Table, select_sql: str, move where: Where, suffix_sql: str) -> Stmt
```

### Tenant-scoped helpers (safe path)

Use these when rows belong to an owner/tenant (account, org, workspace, project, etc.). They require the scope key:

```blood
select_by_id_scoped(table, select_sql, scope_col, scope, id_col, id) -> Stmt
list_scoped(table, select_sql, scope_col, scope, suffix_sql) -> Stmt
update_by_id_scoped(table, scope_col, scope, id_col, id, move values) -> Stmt
delete_by_id_scoped(table, scope_col, scope, id_col, id) -> Stmt
```

These always emit `WHERE <scope_col> = ? AND ...` so call sites can't forget the tenant key.

## Example (end-to-end)

```blood
@derive(artery.D1) @artery.binding("DB")
pub service Db {
    fn query(sql: str, params: Vec<artery.Value>) -> Vec<artery.Row> fails { artery.BindingError };
    fn rows(sql: str, params: Vec<artery.Value>) -> artery.Rows fails { artery.BindingError };
    fn run(sql: str, params: Vec<artery.Value>) -> artery.D1Run fails { artery.BindingError };
}

pub const POSTS: Table = Table { name: "posts" }
pub const POST_ID: Col<i64> = Col<i64> { table: "posts", name: "id" }
pub const POST_ACCOUNT_ID: Col<i64> = Col<i64> { table: "posts", name: "account_id" }
pub const POST_TITLE: Col<str> = Col<str> { table: "posts", name: "title" }

@derive(artery.FromRow)
pub struct PostRow { id: i64, title: str }

pub fn create_post(account_id: i64, title: str) -> artery.D1Run needs { Db } fails { artery.BindingError } {
    let stmt: Stmt = insert(POSTS, [bind_i64(POST_ACCOUNT_ID, account_id), bind_str(POST_TITLE, title)])
    Db.run(stmt.sql, stmt.params)?
}

pub fn rename_post(account_id: i64, id: i64, title: str) -> artery.D1Run needs { Db } fails { artery.BindingError } {
    let stmt: Stmt = update_by_id_scoped(POSTS, POST_ACCOUNT_ID, account_id, POST_ID, id, [bind_str(POST_TITLE, title)])
    Db.run(stmt.sql, stmt.params)?
}

pub fn find_post(account_id: i64, id: i64) -> Option<PostRow> needs { Db } fails { artery.BindingError } {
    let stmt: Stmt = select_by_id_scoped(POSTS, "id, title", POST_ACCOUNT_ID, account_id, POST_ID, id)
    Db.rows(stmt.sql, stmt.params)?.first()?
}
```

Complex read (explicit SQL, typed mapping):

```blood
@derive(artery.FromRow)
pub struct PostSummary { id: i64, title: str, comment_count: i64 }

pub fn list_post_summaries(account_id: i64) -> Vec<PostSummary> needs { Db } fails { artery.BindingError } {
    let sql: str = """
SELECT p.id, p.title, COUNT(c.id) AS comment_count
FROM posts p
LEFT JOIN comments c ON c.post_id = p.id AND c.account_id = p.account_id
WHERE p.account_id = ?
GROUP BY p.id
ORDER BY p.id DESC
"""
    Db.rows(sql, [artery.Value.Int { value: account_id }])?.all()?
}
```

## Native tests (fast loop)

Tests use Artery's D1 fake, no Worker runtime:

```blood
test "exact sql and params" {
    provide { artery.Testing, Db.Memory } {
        artery.D1Control.answer("SELECT id, title FROM posts WHERE account_id = ? AND id = ?",
            [artery.Row.of(["id", "title"], [artery.Value.Int { value: 42 }, artery.Value.Text { value: "Hello" }])])
        let stmt = select_by_id_scoped(POSTS, "id, title", POST_ACCOUNT_ID, 7, POST_ID, 42)
        let got: Option<PostRow> = Db.rows(stmt.sql, stmt.params)?.first()?
        assert got is .Some(PostRow { id: 42, title: "Hello" })
        assert artery.D1Control.log().contains("SELECT id, title FROM posts WHERE account_id = ? AND id = ? [7, 42]")
    }
}
```

## Guarantees

- **Type-checked at Blood compile time**: binding value kinds (`bind_i64` takes `i64`, etc.), struct field types for `FromRow`, statement/param plumbing, and the scoped-helper call shape (scope/id are explicit args).
- **Centralized names**: table/column names live in constants; helpers reuse them for insert/update/delete/scoped where clauses.
- **Safer tenant path**: scoped helpers require `scope_col` + scope value.
- **Exact SQL/params testable**: `Stmt` is plain data; `D1Control.log()` asserts the final SQL and encoded params.

## Limitations / not checked

- **SQL is not parsed/typechecked by the compiler.** `select_sql` / suffix fragments and generated SQL are strings.
- **Column names are not proven to match the DB schema.** A typo compiles; it fails at runtime/query time. (`FromRow` fails with a clear `BindingError` when a column is missing/wrong type.)
- **`Col<T>` is a convention, not a schema proof.** It documents intent and types bindings, but it cannot enforce that `posts.title` is actually `TEXT` in SQLite.
- **No migrations/schema diff.** Write SQL migrations by hand (see `migrations/001_init.sql`).
- **No relations/joins/lazy loading/query builder.** Use explicit SQL for joins/aggregates.
- **No compile-time "field set" for models.** Blood has no reflection/macros like Rust derives over struct fields; this kit keeps model defs small and explicit instead.
- **D1/SQLite value model only** (via `artery.Value`: null/int/real/text/blob).

## Compared with TS Drizzle / full ORM

- **Drizzle**: richer schema/type inference, query builder, migrations, dialect awareness; still TS runtime/compile model. d1kit is much smaller and Blood-native.
- **Full ORM**: manages identity, relations, lazy loading, sessions, SQL generation. d1kit intentionally does none of that.
- **d1kit sweet spot**: agent-written Cloudflare Workers where explicit SQL is preferred, but stringly-typed column/param/scope mistakes are the real footgun.

## Files

- `lib.blood` - library API
- `lib_test.blood` - example schema + passing native tests (`Db.Memory` + `D1Control`)
- `migrations/001_init.sql` - hand-written example migration
- `package.json` / `node_modules/artery-workers/` - Artery dependency installed via npm (not vendored from another project)
- `README.md` - API, tradeoffs, guarantees/limitations
