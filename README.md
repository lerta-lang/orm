# orm

Tables for Lerta, of SQLite: a schema written apart, the Lerta code generated of it, and queries whose conditions are Lerta, checked as it is, and run as SQL.

## The schema

```
table teams: Team
  name: String(100) unique

table people: Person
  name: String(100)
  age: Int
  email: String? unique
  team: Team?
  index (team, age)
```

- `table <name>: <Row>` names the table and the type of its rows. Each row has the column `id`, an `INTEGER PRIMARY KEY`.
- A field is a column of `Int`, `Float`, `Bool` or `String`, or `String(n)`, a `VARCHAR(n)`, whose length SQLite does not check; `?` lets it be NULL, and `unique` makes it unique.
- A field of a row type is a relation: the row belongs to one of that table, by the column `<field>_id`, a foreign key. The other table has many of the rows, named as their table, or `<table>_of_<field>` where the table has two fields of that row type, a relation to itself included.
- `index (a, b)` and `unique (a, b)` index the columns together, a relation by its column.
- `#` begins a comment.

`lerta run <orm>/tools/generate.lerta -- schema.orm schema.lerta` writes the module of the schema, which imports this package as `orm`, or as `--package` names it.

## The module

```lerta
import Schema from './schema'
import SQLite from 'sqlite'

database := SQLite.open('app.db')
database.execute('PRAGMA foreign_keys = ON')  # SQLite checks the foreign keys only so
db := Schema(database)
db.create_tables()
core := db.teams.insert({ name: 'core' })
db.people.insert({ name: 'ann', age: 30, team_id: core.id })

adults := db.people.where(.age >= 18 and .team?.name == 'core').order_by(.name).all()
busy := db.teams.where(.people.any(.age < 18)).count()
people := db.people.with_team().all()  # people[0].team?.name
teams := db.teams.with_people(db.people.where(.age >= 18)).all()  # teams[0].people
db.people.where(.email == nil).update({ email: 'none' })
db.people.where(.age > 100).delete()
```

For each table, it gives:

- `Person`, a row, whose relations are of the types that its type arguments give: `Unloaded`, `{}`, until a query loads them, so that a relation not loaded cannot be read.
- `PersonRef`, the row that the conditions read, with its relations: the row it belongs to, or nil, and `Many<PersonRef>` of those it has many of, whose `any(condition)` and `count()` they read.
- `NewPerson`, the row to insert, whose columns that may be NULL may be left out.
- `PeopleQuery`, the query of the rows, as `db.people`:

| | |
|---|---|
| `where(condition)` | The rows of the condition too, a function of a `PersonRef` written as a [formula](../lerta/docs/reference/std.md#stdformula). |
| `order_by(key)`, `order_by_desc(key)` | In the order of the key, after the orders before it. |
| `limit(count)`, `offset(count)` | The window of the rows, which each sets in place of the one before it, and which `where` and `order_by` come before whatever their order: a `ValueError` for a count below 0. |
| `with_<relation>(query = all)` | The rows with those of the relation, which the query gives, with its own relations if it loads them: `db.articles.with_author(db.people.with_team())`. Its conditions and window are of all the rows it loads, not of each row's; a row that it leaves out, of a relation that a row cannot be without, is a `ValueError`. |
| `all()`, `first()`, `count()` | The rows, the first or nil, their count. |
| `insert(row)` | Inserts the row and gives it, with its `id`. |
| `update(changes)`, `delete()` | Sets the columns of the Partial of the rows, or deletes them, and gives how many. |

`Schema(connection)` holds the queries of the tables of a database or a transaction: `database.transaction((tx) -> Schema(tx).people.insert(...))`.

## Conditions

A condition is written in Lerta and computed in SQL:

| Lerta | SQL |
|---|---|
| `.age >= 18`, `.age + 1`, `and`, `or`, `not` | as written |
| `.name + '!'`, of text | `\|\|` |
| `.email == nil`, `.name != 'ann'` | `IS`, `IS NOT`, so that NULL compares as nil does |
| `.age in 18..65`, `.age in 18..=65` | `>= AND <`, `BETWEEN` |
| `.id in ids`, of an array | `IN (SELECT value FROM json_each(?))`, the array as one parameter |
| `'x' in .name`, of text | `instr(r.name, ?) > 0` |
| `.email else 'none'` | `COALESCE` |
| `.team?.name` | a subquery of the row it belongs to |
| `.people.any(.age < 18)`, `.people.count()` | `EXISTS`, `COUNT(*)` of the rows it has many of |

- A relation is compared by its column: `.team_id == nil`, as `.team` is a row, not a value.
- What reads no row is computed where the query is written, and passed as a parameter.
- As in SQL, `/` and `%` by 0 give NULL, which no comparison holds of.
- As in SQLite, an `Int` that overflows becomes a REAL.
- Anything else, as a method of a String, throws a `FormulaError` when `where` or `order_by` takes it.

## License

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
