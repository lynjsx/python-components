# VirtualList

A list that stays fast with 10,000 or 100,000 rows. Only the rows you can see (plus a few extra) exist in the page.

![VirtualList preview](../preview/preview.svg)

A normal table with 10,000 rows puts 10,000 rows into the page, and the browser slows down. `VirtualList` puts in
about 25: it keeps an empty box as tall as the whole list, so the scrollbar is right, and as you scroll it swaps in
the rows for the new position. To the reader it looks like one long list.

**Use it for:** logs, event streams, large exports, address books: long lists people scroll and filter.

**Use something else when:**
- The list is a few hundred rows and people want to sort or select: use
  [`DataTable`](../../DataTable/docs/README.md).
- The data is too big to send to the browser at once (hundreds of thousands of rows, or large rows): load one
  page at a time on the server with [`Pagination`](../../../Navigation/Pagination/docs/README.md).

---

## 1. Install it

```bash
lynpy ui:add VirtualList
```

Or, in Lyn Studio (`/_lyn/studio`): **UI Kit → + Add to Project**, or **UI Kit → Online Explorer → + Install**.
This writes `ui/components/VirtualList.lynpy`, which every page can use without an import.

## 2. Your first list

`ui/pages/log.lynpy`:

```python
def Log():
    rows = [{"id": i, "message": f"Event number {i}"} for i in range(10000)]
    columns = [{"key": "id", "label": "#"}, {"key": "message", "label": "Message"}]
    return <VirtualList rows={rows} columns={columns} />
```

Open `/log` and scroll: 10,000 rows, and the counter at the top says which ones are in the page
("Window 4995–5019 of 10,000").

## 3. Props

| Prop | Type | Default | What it does |
| --- | --- | --- | --- |
| `rows` | `list[dict]` | required | The data. Give each row a unique `"id"` |
| `columns` | `list[dict]` | required | `[{"key": "...", "label": "..."}]`, in display order |
| `row_height` | `int` | `40` | Height of **every** row, in pixels |
| `height` | `int` | `460` | Height of the scrolling area, in pixels |
| `overscan` | `int` | `6` | Extra rows kept above and below the visible ones, so fast scrolling shows no gaps |
| `search_placeholder` | `str` | `"Filter rows..."` | Grey hint text in the filter box |

How many rows are in the page: about `height / row_height + 2 × overscan`. With the defaults that is
460 / 40 + 12, so about 24.

**Every row must be exactly `row_height` pixels tall.** The list works out which rows to show by dividing the
scroll position by `row_height`. Long text is cut off with "…" to keep rows the same height.

## 4. Filtering and picking

- The filter box matches any listed column, ignoring case, and jumps back to the top.
- Clicking a row highlights it (green). The highlight follows the row's `"id"`.

---

## 5. Use cases

### A log from a file

```python
def read_log():
    with open("logs/app.log", encoding="utf-8") as fh:
        return [{"id": n, "line": line.rstrip()} for n, line in enumerate(fh, start=1)]


def Logs():
    return <VirtualList rows={read_log()} columns={[{"key": "id", "label": "Line"}, {"key": "line", "label": "Text"}]} height={600} />
```

### Rows from the database

```python
def Events():
    rows = Db.table("events").select("id", "kind", "created_at").order_by("id", "desc").limit(50000).get()
    columns = [
        {"key": "id", "label": "#"},
        {"key": "kind", "label": "Event"},
        {"key": "created_at", "label": "When"},
    ]
    return <VirtualList rows={rows} columns={columns} />
```

Every row is sent to the browser with the page, so select only the columns you show, and put a `limit()` on it.
50,000 short rows is a few megabytes.

### Compact rows

```python
<VirtualList rows={rows} columns={columns} row_height={28} height={560} overscan={10} />
```

Smaller rows mean more rows on screen, so raise `overscan` a little to keep fast scrolling smooth.

### Full-height list

`height` is in pixels. To fill most of a laptop screen, use something like `height={700}`. For a truly responsive
height, edit your copy and change the `height:{height}px` style to `height:70vh`.

---

## 6. Changing your copy

`ui/components/VirtualList.lynpy` is yours to edit:

- **Highlight color:** change `#ecfdf5` (the picked row) in the row's `style`.
- **Do something with the picked row:** `picked` holds its id. Show details under the list:

```python
# inside VirtualList, after the scrolling <div>:
{<p>Selected event #{picked}</p> if picked >= 0 else None}
```

- **Column widths:** every column is `flex:1` (equal widths). Give one column more room with `flex:3` for it.

To get the original back: `lynpy ui:add VirtualList --force` (commit your changes first).

---

## 7. Good to know

- All rows travel with the page. Rendering stays fast, but download size grows with your data.
- Rows must all be the same height (see above).
- Give each row an `"id"`: it keeps rows stable while you scroll and makes the click highlight work.
- Values are shown as escaped text.

See also the [FAQ](../faq/FAQ.md) and the [live demo](../demo/Demo.lynpy).
