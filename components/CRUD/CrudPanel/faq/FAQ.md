# CrudPanel FAQ

**I added a row and it disappeared when I reloaded. Is that a bug?**
No. Out of the box, CrudPanel keeps rows in the browser only. To save them, give your copy server functions:
the [README](../docs/README.md#5-saving-changes-to-the-database) walks through it step by step.

**Do I need to write JavaScript or API endpoints to save to the database?**
No. A lowercase function in the same `.lynpy` file, called from a button, runs on the server automatically. You
write Python on both sides.

**Why does saving say "Name is required." when I typed a name?**
The column's `"key"` and the form field must match. Check that the key in `columns` (for example `"name"`) is the
same key your rows use, including case.

**How are new ids chosen?**
The highest `id` in `initial_rows`, plus one. When you save to a database (README section 5), the database
chooses the id and the panel shows what the database returns.

**Can two people edit at the same time?**
In browser-only mode, each person has their own copy of the rows. With database saving, each save returns the
latest rows from the database, so people see each other's changes when they next save or reload. For live
updates while both are looking, see `live()` in the
[realtime guide](https://github.com/lynjsx/lyn-python/blob/main/docs/live.md).

**Is the required check enough to protect my data?**
No. Browser checks can be bypassed by anyone calling your server functions directly. Always use `validate(...)`
in the server function, and protect it with `@auth(...)`.

**Can I have dropdowns or checkboxes in the form?**
Yes, in your copy: replace the `<input>` for that column with a `<select>` or `<input type="checkbox">`. The README's
"Changing your copy" section shows how to render a different field for one column.

**Can I use it for a table with 10,000 rows?**
It isn't built for that: every row is sent to the browser. For big tables, page on the server with `Pagination`
and edit one record per page.
