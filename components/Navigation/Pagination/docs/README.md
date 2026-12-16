# Pagination

Page links for long lists: "Showing 21–40 of 235", Prev, 1 … 4 5 **6** 7 8 … 12, Next.

![Pagination preview](../preview/preview.svg)

Pagination is for data you load **one page at a time on the server**: page 6 of your orders means the server reads
only orders 101–120. It is plain HTML links, so it ships **no JavaScript**, works without JavaScript, and every page
has its own URL you can bookmark or share.

**Use it for:** blog archives, order histories, search results, any table that is too big to send all at once.

**Use something else when:** all the rows are already in the page and you want instant search and sorting: that is
[`DataTable`](../../../Data/DataTable/docs/README.md), which has paging built in.

---

## 1. Install it

```bash
lynpy ui:add Pagination
```

Or in Lyn Studio (`/_lyn/studio`): **UI Kit → + Add to Project**, or **UI Kit → Online Explorer → + Install**.

## 2. How the page number gets to your page

In lyn-python, a **page parameter becomes part of the URL**. A file `ui/pages/items.lynpy` with

```python
def Items(page: int):
    ...
```

is the page at `/items/:page`: visiting `/items/3` calls `Items(page=3)`. So the links Pagination makes are
`base_url + number`, and with `base_url="/items/"` they are `/items/1`, `/items/2`, and so on.

## 3. Your first paginated page

`ui/pages/items.lynpy`:

```python
PER_PAGE = 20


def to_page(value) -> int:
    """The page number from the URL, or 1 when it isn't a positive whole number (like /items/abc)."""
    text = str(value)
    return int(text) if text.isdigit() and int(text) > 0 else 1


def Items(page: int):
    page = to_page(page)
    total = Db.table("items").count()
    last_page = max(1, (total + PER_PAGE - 1) // PER_PAGE)    # 235 items / 20 per page -> 12 pages
    rows = Db.table("items").order_by("id").limit(PER_PAGE).offset((page - 1) * PER_PAGE).get()

    return (
        <main>
            <ul>{[<li key={item["id"]}>{item["name"]}</li> for item in rows]}</ul>
            <Pagination page={page} last_page={last_page} total={total} per_page={PER_PAGE} base_url="/items/" />
        </main>
    )
```

Step by step:
1. `to_page` protects you from URLs like `/items/abc` or `/items/0`.
2. `count()` tells you how many items there are in total.
3. `(total + PER_PAGE - 1) // PER_PAGE` is "total divided by per page, rounded **up**": 235 items need 12 pages, not 11.
4. `offset((page - 1) * PER_PAGE)` skips the earlier pages: page 1 skips 0 rows, page 2 skips 20, page 6 skips 100.
5. `limit(PER_PAGE)` reads only this page's rows.

### Also serving `/items` (without a number)

`/items` alone doesn't match `/items/:page`. Add `ui/pages/items/index.lynpy` to send visitors to page 1:

```python
def Index():
    Page.redirect("/items/1")
    return <p>Redirecting to page 1…</p>
```

## 4. Props

| Prop | Type | Default | What it does |
| --- | --- | --- | --- |
| `page` | `int` | required | The current page, starting at 1. Out-of-range values are clamped, text becomes 1 |
| `last_page` | `int` | required | How many pages there are |
| `total` | `int` | required | How many items in all, for the "Showing 21–40 of 235" text |
| `per_page` | `int` | `20` | Items per page, for the "Showing" text |
| `base_url` | `str` | `"?page="` | Each link is `base_url + page number`. Set it to your route, like `"/items/"` |

What you see:
- The current page is highlighted, with two pages either side: `4 5 [6] 7 8`.
- The first and last page are always there, with `…` for the gap.
- On page 1, "Prev" is grey text instead of a link; on the last page, so is "Next".

---

## 5. Use cases

### Paginated table

Combine with a plain table, or with `DataTable` for search and sorting **within** the page:

```python
def Orders(page: int):
    page = to_page(page)
    total = Db.table("orders").count()
    last_page = max(1, (total + 50 - 1) // 50)
    rows = Db.table("orders").order_by("id", "desc").limit(50).offset((page - 1) * 50).get()
    columns = [{"key": "id", "label": "Order"}, {"key": "status", "label": "Status"}, {"key": "total", "label": "Total"}]
    return (
        <main>
            <DataTable rows={rows} columns={columns} per_page={50} title={f"Orders, page {page}"} />
            <Pagination page={page} last_page={last_page} total={total} per_page={50} base_url="/orders/" />
        </main>
    )
```

(`to_page` is the helper from section 3: copy it into this file too, or into a shared `.lynpy` file.)

### Filtered results with the filter in the URL

Put the filter in the path as well, so every page link keeps it:

```python
# ui/pages/search.lynpy  ->  /search/:category/:page
def Search(category: str, page: int):
    page = to_page(page)
    query = Db.table("products").where("category", category)   # the filter, written once
    total = query.count()                                        # count first...
    last_page = max(1, (total + 20 - 1) // 20)
    rows = query.order_by("name").limit(20).offset((page - 1) * 20).get()   # ...then add paging and read
    return (
        <main>
            <h1>{category}</h1>
            <ul>{[<li key={p["id"]}>{p["name"]}</li> for p in rows]}</ul>
            <Pagination page={page} last_page={last_page} total={total} base_url={f"/search/{category}/"} />
        </main>
    )
```

`count()` leaves the query as it was, so the same filtered query gives both the total and the rows. Call
`count()` **before** adding `limit()` and `offset()`: those change the query you call them on.

### A reusable helper

When several pages paginate, put the math in one place:

```python
def paginate(table: str, page: int, per_page: int = 20, order: str = "id"):
    page = to_page(page)
    total = Db.table(table).count()
    last_page = max(1, (total + per_page - 1) // per_page)
    page = min(page, last_page)
    rows = Db.table(table).order_by(order).limit(per_page).offset((page - 1) * per_page).get()
    return {"rows": rows, "page": page, "last_page": last_page, "total": total, "per_page": per_page}


def Customers(page: int):
    p = paginate("customers", page, per_page=25, order="name")
    return (
        <main>
            <ul>{[<li key={c["id"]}>{c["name"]}</li> for c in p["rows"]]}</ul>
            <Pagination page={p["page"]} last_page={p["last_page"]} total={p["total"]} per_page={p["per_page"]} base_url="/customers/" />
        </main>
    )
```

### Pages of a list you already have

Paginating a Python list works the same way, with slicing instead of `limit`/`offset`:

```python
ARTICLES = load_articles()   # a list


def Blog(page: int):
    page = to_page(page)
    per_page = 10
    last_page = max(1, (len(ARTICLES) + per_page - 1) // per_page)
    start = (page - 1) * per_page
    shown = ARTICLES[start:start + per_page]
    return (
        <main>
            {[<article key={a["slug"]}><h2>{a["title"]}</h2></article> for a in shown]}
            <Pagination page={page} last_page={last_page} total={len(ARTICLES)} per_page={per_page} base_url="/blog/" />
        </main>
    )
```

---

## 6. Changing your copy

- **Colors:** the green current page is `#10b981` in `active_style`, and the other link styles are just above it.
- **More pages around the current one:** change the `2` in `start = max(1, page - 2)` and `end = min(last_page, page + 2)`.
- **Translate the words:** edit "Showing", "of", "Prev" and "Next" in the file.

## 7. Good to know

- With SPA navigation on (the default in new apps), clicking a page link swaps the page content without a full
  reload, and the URL changes as usual.
- The current page link has `aria-current="page"`, and the whole bar is a `<nav aria-label="Pagination">`, so
  screen readers announce it properly.
- Pagination doesn't load data. It only draws the links; your page decides what is on each page.

See also the [FAQ](../faq/FAQ.md) and the [demo](../demo/Demo.lynpy).
