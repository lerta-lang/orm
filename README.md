# orm

Tables for Lerta, of SQLite, MySQL and PostgreSQL: a schema written apart, the Lerta code generated of it, and queries whose conditions are Lerta, checked as it is, and run as SQL.

## The schema

```
table teams: Team
  name: String(100) unique

table people: Person
  name: String(100)
  age: Int
  email: String(100)? unique
  team: Team?
  index (team, age)
```

- `table <name>: <Row>` names the table and the type of its rows. Each row has the column `id`, an integer that the database gives the rows it inserts.
- A field is a column of `Int`, `Float`, `Bool` or `String`, a `TEXT`, a `VARCHAR(255)` of MySQL, so that an index there can hold it, or `String(n)`, a `VARCHAR(n)`, whose length SQLite does not check; `?` lets it be NULL, and `unique` makes it unique. In MySQL a String of no length holds 255 characters, and no type of text yet holds more than a row does, of 65535 bytes at most, all its columns together; an index is of 3072 bytes at most, 4 bytes a character of a String, so that it holds three Strings of no length together, or one `String(768)`.
- Text compares and orders by its code points, as Lerta's does: its columns are of a binary collation in MySQL and PostgreSQL.
- A field of `UTCDateTime` or `LocalDateTime` of std:time is a time, a `TEXT` of SQLite, a `DATETIME(6)` of MySQL and a `timestamptz` of PostgreSQL, kept to the microsecond at the offset of the connection's time zone (see [Times](#times)).
- A field of a row type is a relation: the row belongs to one of that table, by the column `<field>_id`, a foreign key. The other table has many of the rows, named as their table, or `<table>_of_<field>` where the table has two fields of that row type, a relation to itself included.
- `index (a, b)` and `unique (a, b)` index the columns together, a relation by its column. An index is named `<table>__<column>...__index` or `__unique`, of 63 bytes at most.
- `#` begins a comment.

`lerta run <orm>/tools/generate.lerta -- schema.orm schema.lerta` writes the module of the schema, which imports this package as `orm`, or as `--package` names it.

## The module

```lerta
import Schema from './schema'
import open from 'orm/sqlite'

db := Schema(await open('app.db'))
await db.connection.execute('PRAGMA foreign_keys = ON', [])  # SQLite checks the foreign keys only so
await db.create_tables()
core := await db.teams.insert({ name: 'core' })
await db.people.insert({ name: 'ann', age: 30, team_id: core.id })

adults := await db.people.where(.age >= 18 and .team?.name == 'core').order_by(.name).all()
busy := await db.teams.where(.people.any(.age < 18)).count()
people := await db.people.with_team().all()  # people[0].team?.name
teams := await db.teams.with_people(db.people.where(.age >= 18)).all()  # teams[0].people
await db.people.where(.email == nil).update({ email: 'none' })
await db.people.where(.age > 100).delete()
```

The connection is of the module of the database, which gives its package's class too, so that a program links only the C files of the database it reads:

| Module | |
|---|---|
| `orm/sqlite` | `open(path, { ..., time_zone = '+00:00', log })`, of the options of `SQLite.open`, and `connection_of(database: SQLite, { time_zone = '+00:00', log })` of a database opened apart, with `SQLite`, `OpenMode` and `SQLiteError` of [sqlite](../sqlite) |
| `orm/mysql` | `connect(host, { ..., time_zone = '+00:00', log })`, of the options of `MySQL.connect`, as `await connect('127.0.0.1', user: 'app', database: 'app')`, and `connection_of(database: MySQL, { time_zone = '+00:00', log })`, with `MySQL` and `MySQLError` of [mysql](../mysql) |
| `orm/postgres` | `connect(host, { ..., time_zone = '+00:00', log })`, of the options of `PostgreSQL.connect`, and `connection_of(database: PostgreSQL, { time_zone = '+00:00', log })`, with `PostgreSQL` and `PostgreSQLError` of [pg](../pg) |

`log: (sql, values) -> ...` gives each statement of the queries, the schema and the migrations to a function before it runs, as `log: (sql, values) -> print "#{sql} #{values}"` prints them: the SQL as the database reads it, of `$1` and on in PostgreSQL, and the values as the statement was given them, a time before it is written at the offset. The statements that set up the session and those that begin and end a transaction are not given to it.

`open`, `connect` and `connection_of` give a `Promise` of the connection, SQLite's too, whose times are at the offset from UTC of `time_zone` (see [Times](#times)).

For each table, it gives:

- `Person`, a row, whose relations are of the types that its type arguments give: `Unloaded`, `{}`, until a query loads them, so that a relation not loaded cannot be read.
- `PersonRef`, the row that the conditions read, with its relations: the row it belongs to, or nil, and `Many<PersonRef>` of those it has many of, whose `any(condition)` and `count()` they read.
- `NewPerson`, the row to insert, whose columns that may be NULL may be left out.
- `PeopleQuery`, the query of the rows, as `db.people`:

| | |
|---|---|
| `where(condition)` | The rows of the condition too, a function of a `PersonRef` written as a [formula](../lerta/docs/reference/std.md#stdformula). |
| `order_by(key)`, `order_by(key, DESC)` | In the order of the key, ascending or descending, as a `SortOrder` (`ASC` or `DESC`) tells, after the orders before it. |
| `limit(count)`, `offset(count)` | The window of the rows, which each sets in place of the one before it, and which `where` and `order_by` come before whatever their order: a `ValueError` for a count below 0. |
| `with_<relation>(query = all)` | The rows with those of the relation, which the query gives, with its own relations if it loads them: `db.articles.with_author(db.people.with_team())`. Its conditions and window are of all the rows it loads, not of each row's; a row that it leaves out, of a relation that a row cannot be without, is a `ValueError`. |
| `all()`, `first()`, `count()` | The rows, the first or nil, their count, each a `Promise`, as are those below. |
| `insert(row)` | Inserts the row and gives it, with its `id`. |
| `update(changes)`, `delete()` | Sets the columns of the Partial of the rows, or deletes them, and gives how many. |

`Schema(connection)` holds the queries of the tables, with:

- `create_tables()`, which creates the tables and their indexes that do not exist, a table after those it refers to: MySQL and PostgreSQL refuse tables that refer to each other, as the first refers to one not created yet;
- `transaction(body)`, which runs the body, given a `Schema` of the transaction, and commits it once the body ends, or rolls it back if the body throws, and throws again: `await db.transaction((tx) -> await tx.people.insert(...))`;
- `close()`, which closes the database.

## Conditions

A condition is written in Lerta and computed in SQL:

| Lerta | SQL |
|---|---|
| `.age >= 18`, `.age + 1`, `and`, `or`, `not` | as written |
| `.name + '!'`, of text | `\|\|`, `CONCAT` of MySQL |
| `.email == nil`, `.name != 'ann'` | `IS NULL`; `IS`, `<=>` of MySQL, `IS NOT DISTINCT FROM` of PostgreSQL, so that NULL compares as nil does |
| `.age / 2`, of integers | `/`, `DIV` of MySQL, which truncates |
| `.age in 18..65`, `.age in 18..=65` | `>= AND <`, `BETWEEN` |
| `.id in ids`, of an array | `IN` of the array as one parameter of JSON, as a database takes some thousands of parameters at most |
| `'x' in .name`, `.name.contains('x')` | `instr`, `INSTR` of MySQL, `strpos` of PostgreSQL |
| `.name.starts_with('a')`, of a prefix from outside | `GLOB` of SQLite, as its `LIKE` ignores the case of ASCII, and `LIKE` of the others, by a pattern that escapes the wildcards, so that an index finds the rows |
| `.name.starts_with(t.code)`, of another prefix | a position of 1, by `instr`, `INSTR` or `strpos`, which no index finds the rows of |
| `.name.ends_with('z')` | the end of the text, of the length of the other, by `substr`, `RIGHT` of MySQL, `right` of PostgreSQL |
| `.email else 'none'` | `COALESCE` |
| `.team?.name` | a subquery of the row it belongs to |
| `.people.any(.age < 18)`, `.people.count()` | `EXISTS`, `COUNT(*)` of the rows it has many of |

- A relation is compared by its column: `.team_id == nil`, as `.team` is a row, not a value.
- What reads no row is computed where the query is written, and passed as a parameter.
- As in SQL, `/` and `%` by 0 give NULL, which no comparison holds of, but in PostgreSQL, which fails the statement.
- An `Int` that overflows becomes a REAL in SQLite, and fails the statement in MySQL and PostgreSQL.
- SQLite ends text at a NUL character for its length and its patterns, so that `starts_with` and `ends_with` of text that holds one may not be Lerta's.
- Anything else, as a method of a String, throws a `FormulaError` when `where` or `order_by` takes it.

## Times

A database keeps a time as the date and the time of day at the offset of the connection's time zone, `2026-12-20 12:00:00.000000` at `+09:00`, as a database of times of JST keeps them:

- A time is written at the offset, rounded to the microsecond: a `LocalDateTime` of another offset is the same time at the offset. A year outside 1000 to 9999 at the offset, the years of MySQL, is a `ValueError` on every database.
- A time is read as the same time in UTC, or in the program's local time, as std:time's `LocalDateTime` is, so that a program whose time zone is the connection's reads the date and the time of day that the database keeps: a program of times of JST runs with `TZ=Asia/Tokyo`. MySQL's date of zeros, `0000-00-00`, is read as nil, which a column without `?` cannot be, and a time that no `UTCDateTime` is, as PostgreSQL's `infinity`, or of a year outside 1000 to 9999, is a `ValueError`.
- MySQL's and PostgreSQL's session is of the time zone too, so that their `NOW()` agrees with it, and a MySQL `TIMESTAMP` column that another program made too. SQLite's `datetime('now')` stays of UTC.
- SQLite compares the text of times, so that a time that another program wrote in another form, as `2026-12-20 12:00:00` without the microseconds or `2026-12-20T12:00:00Z`, compares and orders apart from those of the queries, though it is read.
- `update` takes a time as std:serialize writes it, as the seconds since the epoch, a Float, which holds its microseconds until 2242, and `insert` takes it as it is.
- The session's time zone is set when the connection is made, so that a statement that resets the session, as PostgreSQL's `DISCARD ALL`, leaves times of no offset read at another.
- A time zone is an offset of MySQL's, `-13:59` to `+14:00`, not a name, as std:time knows of no other than local time.

## Migrations

`lerta run <orm>/tools/migration.lerta -- schema.orm migrations add_tags` drafts the steps that alter the tables of the schema as it was at the last migration, which `migrations/schema.orm` keeps a copy of, to the schema as it is: it writes them to `migrations/0002_add_tags.lerta`, numbered after the others, lists it in `migrations/index.lerta`, and copies the schema; of a schema that has not changed, it writes nothing.

```lerta
# A migration drafted of how the schema changed: check it, and write what it could not tell.
import Column, Migration from 'orm'

export up := (m: Migration): Promise ->
  await m.create_table('tags', [Column({ name: 'label', type: 'String', unique: true })])
  await m.add_column('people', Column({ name: 'age', type: 'Int' }), value: TODO)
```

- A draft tells no rename: a table or a column renamed is dropped and added, with a comment, as `m.rename_column('people', 'name', 'full_name')` keeps its rows.
- A column that is not optional, added to a table, takes `value:`, which the rows that the table has get: the draft leaves `TODO` there, which no program compiles.
- A column that comes to be not optional is refused by the database of rows of NULL: the draft writes a comment before it, as the rows are filled by `m.execute`.
- A column that comes to refer to another table is dropped and added, as `change_column` changes its type, its length, whether it is optional and whether it is unique only.
- `change_column` converts the values as the database casts them: PostgreSQL refuses a cast that it does not make by itself, as of text to an integer, which `m.execute` writes with `USING`.
- A step writes SQL of its own by `m.execute(sql, values)` and `m.query(sql, values)`.

A program of the project applies the steps:

```lerta
import MIGRATIONS from './migrations/index'
import run_migrations from 'orm'
import open from 'orm/sqlite'

await run_migrations(-> await open('app.db'), MIGRATIONS)
```

- It applies the steps that the table `orm_migrations` does not record, in their order, and records each; with `--status`, it prints whether each step is applied or pending. `migrate(connection, MIGRATIONS)` applies them of a connection.
- A step that is recorded but not listed, or listed after one that is not recorded, is a `MigrationError`.
- A step applied before runs again without its statements, so that the migration knows the tables, of which SQLite alters a column by a new table of all of them: `m.execute` runs nothing there and `m.query` gives no rows, and a step should alter the tables alike of whatever they give.
- SQLite and PostgreSQL apply a step in a transaction. MySQL commits each statement, so that a step that fails leaves its statements before it applied, and those after it to apply by hand, or by a step of their own.
- SQLite checks the foreign keys once a step is applied, before it commits, with them turned off as it runs.
- Steps apply from one program at a time.
- A unique column's index is named `<table>__<column>__unique`, and a foreign key `<table>__<column>__fkey`, as a migration drops them by name; `create_tables()` names them so too. A database's tables are made by its migrations or by `create_tables()`, not both: migrations know only the tables that their steps made.

## Tests

`compose.yaml` runs MySQL and PostgreSQL, which the tests run against beside SQLite where their ports are given:

```sh
docker compose up -d --wait
ORM_MYSQL_PORT=3307 ORM_PG_PORT=5433 lerta test tests
```

## License

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
