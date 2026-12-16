# CrudPanel

A complete "list, add, edit, delete" screen in one tag, with search, paging and required fields.

![CrudPanel preview](../preview/preview.svg)

CRUD stands for **C**reate, **R**ead, **U**pdate, **D**elete: the four things most admin screens do. CrudPanel shows
your rows in a table with **Edit** and **Delete** buttons, a **+ New** button that opens a form, a search box, and
Prev/Next paging. It checks required fields before saving.

Out of the box, the rows live **in the browser**: changes are lost when the page reloads. That makes it a quick
prototype or demo. Section 5 shows how to save changes to your database with a few small edits.

---

## 1. Install it

```bash
lynpy ui:add CrudPanel
```

Or in Lyn Studio (`/_lyn/studio`): **UI Kit → + Add to Project**, or **UI Kit → Online Explorer → + Install**.

## 2. Your first panel

`ui/pages/team.lynpy`:

```python
def Team():
    columns = [
        {"key": "name", "label": "Name", "required": True},
        {"key": "role", "label": "Role", "required": True},
        {"key": "email", "label": "Email"},
    ]
    people = [
        {"id": 1, "name": "Elena Santos", "role": "Chair", "email": "elena@example.com"},
        {"id": 2, "name": "Marco Reyes", "role": "Treasurer", "email": "marco@example.com"},
    ]
    return <CrudPanel title="Team Members" columns={columns} initial_rows={people} />
```

Open `/team`, then try each part:
1. Click **+ New** and then **Save** with the form empty: "Name is required." appears.
2. Fill in a name and role, and save: the new row appears at the end, with the next free id (3).
3. Click **Edit** on a row: the form opens filled in, titled "Edit #1". Change something, and save.
4. Click **Delete**: the row disappears.
5. Type in the search box: only matching rows are shown.

## 3. Props

| Prop | Type | Default | What it does |
| --- | --- | --- | --- |
| `title` | `str` | required | Heading at the top left |
| `columns` | `list[dict]` | required | `[{"key": "...", "label": "...", "required": True}]`. `required` is optional |
| `initial_rows` | `list[dict]` | `[]` | The rows to start with. Each needs a unique number `"id"` |
| `per_page` | `int` | `10` | Rows per page |

Each column becomes a table column **and** a text field in the form. New rows get the highest existing `id` + 1.

---

## 3½. What happens where

It helps to know which code runs where:

| Code | Runs on |
| --- | --- |
| Your page function (`Team()`), and the first render of the panel | the server, once per page load |
| Search, paging, opening the form, Save, Edit and Delete | the browser, instantly |
| Lowercase functions you call from a button, like `save_product(...)` | the server, called by the browser for you |

That last row is how you keep changes: next section.

---

## 4. Use cases (in the browser only)

### Prototype a screen before the database exists

```python
def Suppliers():
    columns = [
        {"key": "company", "label": "Company", "required": True},
        {"key": "contact", "label": "Contact"},
        {"key": "phone", "label": "Phone"},
    ]
    return <CrudPanel title="Suppliers" columns={columns} />
```

Show it to the people who'll use it, agree on the fields, then add the database (section 5).

### Start from data you load

```python
def Tags():
    rows = Db.table("tags").select("id", "name", "color").order_by("name").get()
    columns = [{"key": "name", "label": "Tag", "required": True}, {"key": "color", "label": "Color"}]
    return <CrudPanel title="Tags" columns={columns} initial_rows={rows} per_page={20} />
```

The rows come from the database, but edits are still only in the browser until you do section 5.

---

## 5. Saving changes to the database

You'll make your own copy of CrudPanel for one table, and give it three server functions: one to list rows, one
to save, one to delete. Here is the complete example for a `products` table.

**Step 1: copy the component under a new name.** This keeps the original for other screens:

```bash
cp ui/components/CrudPanel.lynpy ui/components/ProductPanel.lynpy
```

In `ProductPanel.lynpy`, rename the component function `def CrudPanel(` to `def ProductPanel(`.

**Step 2: add the server functions** at the top of `ProductPanel.lynpy`, under the docstring:

```python
def list_products():
    return Db.table("products").select("id", "name", "price").order_by("id").get()


@auth("admin")
def save_product(row: dict):
    clean = validate(
        {"name": str(row.get("name", "")).strip(), "price": str(row.get("price", "")).strip()},
        {"name": "required|max:120", "price": "required"},
    )
    row_id = int(row.get("id") or 0)
    if row_id > 0:
        Db.table("products").where("id", row_id).update(clean)
    else:
        Db.table("products").insert(clean)
    return list_products()


@auth("admin")
def delete_product(row_id: int):
    Db.table("products").where("id", int(row_id)).delete()
    return list_products()
```

What each part does:
- They are **lowercase** functions in the same file as the component, so when a button calls one, lyn-python
  sends the call to your server and gives the result back. You don't write any fetch code.
- `@auth("admin")` means only logged-in admins may call them. Without it, **anyone** who can open the page could
  change your data. See [Auth & middleware](https://github.com/lynjsx/lyn-python/blob/main/docs/auth-and-middleware.md).
- `validate(...)` checks the input **on the server** (the browser's "required" check can be bypassed). When it fails,
  the error message comes back to the browser.
- Each function returns the fresh list, so the panel shows exactly what is in the database.

**Step 3: call them from the panel.** In `ProductPanel.lynpy`, replace the inside of `save()` and `remove()`:

```python
    def save():
        for col in columns:
            if col.get("required") and str(draft.get(col["key"], "")).strip() == "":
                error = f"{col['label']} is required."
                return
        try:
            rows = save_product({**draft, "id": editing_id})
        except Exception as ex:
            error = ex.message          # for example the validation message from the server
            return
        show_form = False
        error = ""

    def remove(row_id):
        rows = delete_product(row_id)
```

**Step 4: use it in a page,** starting from the rows in the database:

```python
# ui/pages/products.lynpy
def Products():
    columns = [
        {"key": "name", "label": "Name", "required": True},
        {"key": "price", "label": "Price", "required": True},
    ]
    rows = Db.table("products").select("id", "name", "price").order_by("id").get()
    return <ProductPanel title="Products" columns={columns} initial_rows={rows} />
```

The page queries the table itself: functions in one `.lynpy` file (like `list_products`) aren't visible in
another, while components (like `ProductPanel`) are found by name everywhere.

Now every Save and Delete goes to the database, and a reload shows the saved data.

---

## 6. Changing your copy

- **Colors:** the green buttons use `#10b981`. The form background is `#f0fdf4`.
- **Field types:** every field is a text box. For a number field, change the form's `<input` to
  `<input type="number"`, or render a different input for one column:

```python
{<input type="number" value={str(draft.get(col["key"], ""))} onInput={lambda e: set_field(col["key"], e.target.value)} /> if col["key"] == "price" else <input value={str(draft.get(col["key"], ""))} onInput={lambda e: set_field(col["key"], e.target.value)} />}
```

- **Confirm before deleting:** in `remove()`, return early unless the user confirms, using the browser's
  `confirm()` dialog: `if not confirm("Delete this row?"): return`.
- **Hide a column from the table but keep it in the form,** or the other way round: give columns a flag like
  `"table": False` and skip those in the table's list comprehension.

## 7. Good to know

- In browser-only mode (sections 2 and 4), nothing is saved. Reloading resets the rows.
- `id`s must be numbers. New rows get the highest `id` + 1.
- The required check in the browser is for convenience. Always validate on the server too, as in section 5.
- Values are shown as escaped text.

See also the [FAQ](../faq/FAQ.md) and the [live demo](../demo/Demo.lynpy).
