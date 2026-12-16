# Pagination FAQ

**Why doesn't `base_url="?page="` work in my page?**
lyn-python pages get their parameters from the URL **path** (`/items/3`), not from the query string (`?page=3`).
Set `base_url` to your route, like `"/items/"`, and declare `page` as a page parameter: `def Items(page: int)`.

**I visit `/items` and get "Not Found".**
`def Items(page: int)` lives at `/items/:page`, so `/items` alone is a different URL. Link to `/items/1`, or add a
page that redirects (see [the README](../docs/README.md#also-serving-items-without-a-number)).

**What happens with `/items/999` when there are only 12 pages?**
Pagination shows page 12 as current. Your page should do the same for its data: `page = min(page, last_page)`,
as the `paginate()` helper in the README does. Otherwise the list is empty.

**Does Pagination need JavaScript?**
No. It is plain links rendered on the server. It ships 0 bytes of JavaScript.

**How do I compute `last_page`?**
`max(1, (total + per_page - 1) // per_page)`. This divides and rounds **up**, so 21 items at 20 per page give 2 pages.
The `max(1, ...)` keeps it at 1 page when there are no items.

**Can I use it with DataTable?**
Yes: load one page of rows on the server, give them to DataTable for quick search and sorting within the page, and
put Pagination under it. See "Paginated table" in the README.

**Why is my page number a string?**
If the URL isn't a number (`/items/abc`), lyn-python can't convert it and passes the text through. Use the
`to_page()` helper from the README before doing math with it.
