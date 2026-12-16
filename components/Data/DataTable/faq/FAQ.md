# DataTable FAQ

**Do I need npm, React or any JavaScript library?**
No. DataTable is a `.lynpy` file. lyn-python compiles it to a small amount of browser JavaScript for you, and
renders the first page on the server.

**Do I have to import DataTable in my page?**
No. After `lynpy ui:add DataTable`, every page can use `<DataTable ... />`. lyn-python finds components by name in
your source folders.

**My table is empty. What's wrong?**
Check these, in order:
1. `rows` is a **list of dicts**, like `[{"id": 1, "name": "Mug"}]`, not a list of tuples or objects.
   Convert objects with `[{"id": o.id, "name": o.name} for o in objects]`.
2. Each column's `"key"` matches a key in your rows exactly, including case: `"Name"` is not `"name"`.
3. The search box is empty: a leftover search hides rows.

**A column shows nothing for some rows.**
Those rows don't have that key. DataTable shows an empty cell instead of failing.

**Why does my Price column sort 10 before 9?**
At least one value in the column isn't a number: perhaps a formatted string like `"$9.00"`, or an empty `""`.
Then the whole column sorts as text. Keep the raw number in the column you sort by.

**How many rows can it handle?**
A few thousand comfortably. All rows are sent with the page and searched in the browser. For 20,000+ rows use
`VirtualList`. For data too big to send at once, load one page at a time on the server and use `Pagination`.

**Can I click a row to open it?**
Not out of the box. Edit your copy: wrap a cell's text in a link, for example
`<a href={f"/orders/{row.get('id', '')}"}>{str(row.get(col["key"], ""))}</a>` in the cell list.

**Can I show HTML, like a colored badge, in a cell?**
Values are escaped on purpose, so data from users can't inject HTML. To show badges, edit your copy and render
an element for that column, for example
`<span class="badge">{row["status"]}</span> if col["key"] == "status" else str(row.get(col["key"], ""))`.

**Can I get the selected rows on the server?**
Yes: in your copy, add a button that calls a server function with `selected` (a list of row ids). The
[README](../docs/README.md#6-changing-your-copy) has an "Archive selected" example.

**Does it remember the search when I reload the page?**
No. Search, sort, page and selection reset on reload.

**Will updating lyn-python change my copy?**
No. Your copy is your file. To get the latest built-in version, run `lynpy ui:add DataTable --force`; commit your
own changes first, because it overwrites the file.
