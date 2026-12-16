# DataTable

A table you can search, sort, select rows in and page through, without writing any JavaScript.

![DataTable preview](../preview/preview.svg)

You give `DataTable` a list of rows (Python dicts) and the columns to show. It renders the table on the server,
so the first page appears instantly, and then runs in the browser: typing in the search box, clicking a column
header or changing pages updates the table immediately, with no request to your server.

**Use it for:** admin lists, reports, catalogs, search results: anything up to a few thousand rows.

**Use something else when:**
- You have tens of thousands of rows to scroll through: use [`VirtualList`](../../VirtualList/docs/README.md).
- You have more rows than you want to send to the browser at once: page on the server with
  [`Pagination`](../../../Navigation/Pagination/docs/README.md).
- People need to add or edit rows: use [`CrudPanel`](../../../CRUD/CrudPanel/docs/README.md).

---

## 1. Install it

Pick one of these. Each one copies `DataTable.lynpy` into your app's `ui/components/` folder:

```bash
# From the terminal, inside your app's folder
lynpy ui:add DataTable
```

- **Lyn Studio, built-in kit:** run `lynpy serve`, open `http://127.0.0.1:8080/_lyn/studio`, click
  **UI Kit**, then **+ Add to Project** on DataTable.
- **Lyn Studio, Online Explorer:** **UI Kit → Online Explorer** lists this repository. Click **+ Install**.
  This also records the exact version you installed in `lyn-ui.lock.json`.

The file is now part of your app: you can open it, read it, and change it. You don't need to import it: any page
can use `<DataTable ... />`, because lyn-python finds components by name.

## 2. Your first table

Create `ui/pages/products.lynpy`:

```python
def Products():
    columns = [
        {"key": "name", "label": "Product"},
        {"key": "price", "label": "Price"},
    ]
    rows = [
        {"id": 1, "name": "Mug", "price": 12},
        {"id": 2, "name": "Lamp", "price": 40},
        {"id": 3, "name": "Desk", "price": 250},
    ]
    return <DataTable rows={rows} columns={columns} title="Products" />
```

Open `http://127.0.0.1:8080/products`. You should see three rows, a search box and a page-size selector.

What each part means:
- `columns` decides **which** keys of each row are shown and in **what order**. `key` is the dict key to read
  and `label` is the header text. Keys you don't list (here, `id`) are not shown.
- `rows` is the data. Each row needs an `"id"`, unique within the table: the table uses it to keep track of
  selected rows.
- The table starts sorted by the **first column**.

## 3. Props

| Prop | Type | Default | What it does |
| --- | --- | --- | --- |
| `rows` | `list[dict]` | required | The data. Each dict is one row, with a unique `"id"` |
| `columns` | `list[dict]` | required | `[{"key": "...", "label": "..."}]`: the columns, in order |
| `per_page` | `int` | `15` | Rows per page at first. The reader can switch to 10, 15, 25 or 50 |
| `title` | `str` | `""` | Text shown at the top left. Leave empty for none |
| `search_placeholder` | `str` | `"Search..."` | Grey hint text inside the search box |

## 4. How searching and sorting work

- **Search** looks in every column you listed, ignoring upper/lower case. Typing `kit` finds "Kitchen".
  Searching goes back to page 1.
- **Sorting:** click a header to sort by that column (▲), and click it again to reverse (▼).
  - If every value in the column looks like a number (`12`, `"40"`, `-2.5`), it sorts as numbers, so 9 comes
    before 10.
  - Otherwise it sorts as text, ignoring case, so "apple" and "Apple" sit together.
- **Selection:** tick rows, and the header shows "2 selected". Selection is remembered while you page and search.

All of it happens in the browser, using the rows that were sent with the page.

---

## 5. Use cases

### Rows from your database

`Db` is available in every `.lynpy` file. Query in the page and pass the result in:

```python
def Customers():
    rows = Db.table("customers").order_by("name").get()   # a list of dicts, one per row
    columns = [
        {"key": "id", "label": "#"},
        {"key": "name", "label": "Name"},
        {"key": "email", "label": "Email"},
        {"key": "city", "label": "City"},
    ]
    return <DataTable rows={rows} columns={columns} title="Customers" per_page={25} />
```

The query runs once, on the server, when the page is requested. The browser gets the rows as part of the page.

### Only some fields, or columns from a join

Select just what you show: less data travels to the browser, and private fields (password hashes, tokens) never
leave the server.

```python
def Users():
    rows = Db.table("users").select("id", "name", "email").order_by("name").get()
    return <DataTable rows={rows} columns={[{"key": "name", "label": "Name"}, {"key": "email", "label": "Email"}]} />
```

For a join, write the SQL yourself:

```python
def Orders():
    # Raw SQL for a join; values you pass go in `params`, never into the SQL string
    rows = Db.connection().query(
        "SELECT o.id, o.total, o.status, c.name AS customer "
        "FROM orders o JOIN customers c ON c.id = o.customer_id "
        "WHERE o.status != ? ORDER BY o.id DESC LIMIT 500",
        ["cancelled"],
    )
    columns = [
        {"key": "id", "label": "Order"},
        {"key": "customer", "label": "Customer"},
        {"key": "status", "label": "Status"},
        {"key": "total", "label": "Total"},
    ]
    return <DataTable rows={rows} columns={columns} title="Latest orders" />
```

> The [database guide](https://github.com/lynjsx/lyn-python/blob/main/docs/database.md) lists every query
> method.

### Formatting values before showing them

DataTable shows each value as text. To show money, dates or yes/no nicely, build the display values in Python
first:

```python
def format_product(p):
    return {
        "id": p["id"],
        "name": p["name"],
        "price": f"${p['price']:,.2f}",          # 1234.5 -> "$1,234.50"
        "in_stock": "Yes" if p["stock"] > 0 else "No",
    }


def Inventory():
    products = Db.table("products").get()
    rows = [format_product(p) for p in products]
    columns = [
        {"key": "name", "label": "Product"},
        {"key": "price", "label": "Price"},
        {"key": "in_stock", "label": "In stock"},
    ]
    return <DataTable rows={rows} columns={columns} />
```

Note that `"$1,234.50"` is text, so the Price column now sorts as text. To keep sorting by amount, keep a numeric
column too (`"price": p["price"]`) and show the formatted one under another key.

### Data from a JSON file or an API

Any list of dicts works:

```python
import json


def load_countries():
    with open("data/countries.json", encoding="utf-8") as fh:
        return json.load(fh)        # [{"id": "fr", "name": "France", "capital": "Paris"}, ...]


def Countries():
    columns = [{"key": "name", "label": "Country"}, {"key": "capital", "label": "Capital"}]
    return <DataTable rows={load_countries()} columns={columns} title="Countries" per_page={50} />
```

### Several tables on one page

Each `DataTable` keeps its own search, sort and page:

```python
def Dashboard():
    return (
        <main style="display:grid;gap:24px">
            <DataTable title="Open tickets" rows={open_tickets()} columns={ticket_columns()} per_page={10} />
            <DataTable title="New sign-ups" rows={new_users()} columns={user_columns()} per_page={10} />
        </main>
    )
```

### Showing an empty state

With no rows, or no rows matching the search, the table shows "No matching records." You can show your own
message instead when there is no data at all:

```python
def Invoices():
    rows = Db.table("invoices").get()
    if len(rows) == 0:
        return <p>No invoices yet. <a href="/invoices/new">Create the first one</a>.</p>
    return <DataTable rows={rows} columns={[{"key": "number", "label": "Number"}, {"key": "total", "label": "Total"}]} />
```

---

## 6. Changing your copy

`ui/components/DataTable.lynpy` is ordinary `.lynpy` code. Some common edits:

**Different colors:** search the file for `#10b981`-style colors and `background:` styles, and change them.

**Different page sizes:** edit the `<option>` lines:

```python
<option value="20">20 / page</option>
<option value="100">100 / page</option>
```

**Doing something with the selected rows:** `selected` holds the ids of the ticked rows. Add a button that uses
it, for example one that calls a server function in the same file:

```python
def archive_rows(ids: list):
    Db.table("tickets").where("id", "in", [int(i) for i in ids]).update({"archived": 1})   # runs on the server
    return []


# ...inside DataTable, next to the "selected" badge:
<button onClick={lambda: (selected := archive_rows(selected))}>Archive selected</button>
```

Calling a lowercase function from an event handler sends it to the server automatically, so you don't write any
fetch code. The function's return value (here an empty list) becomes the new `selected`. Check that the user is
allowed to do it: see
[Auth & middleware](https://github.com/lynjsx/lyn-python/blob/main/docs/auth-and-middleware.md).

**Re-installing the original:** `lynpy ui:add DataTable --force` overwrites your copy. Commit your changes first.

---

## 7. Good to know

- Everything in `rows` is sent to the browser, so don't include secrets.
- Thousands of rows are fine. For 20,000+ rows, use `VirtualList` or server-side pages.
- Each row's `"id"` must be unique within the table. Without one, selection can't tell rows apart.
- Values are escaped, so a name like `<b>Bob</b>` shows as text, not bold.

See also the [FAQ](../faq/FAQ.md) and the [live demo](../demo/Demo.lynpy).
