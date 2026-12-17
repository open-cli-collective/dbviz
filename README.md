# dbviz

Show what a pull request's migrations change in a PostgreSQL database, without reading the SQL.

dbviz applies the migrations from both sides of a pull request to an empty, temporary PostgreSQL and compares the database before and after. From that it draws a card that shows:

- which tables and columns are added, changed, renamed or dropped, and what they connect to
- what changes for code that already uses the database, such as a dropped column, a new trigger, or a delete that now removes more rows
- which existing tables block reads or writes while the migration runs

Running the migrations, rather than parsing them, covers conditional blocks, renames and locks as PostgreSQL treats them.

## Status

Planned. Nothing is released yet.

## Limits

- It starts from an empty database, so it does not know how many rows a table holds, and it misses steps that only run on a database that already differs.
- It needs Docker, or a PostgreSQL server it can create a temporary database on.

## License

MIT
