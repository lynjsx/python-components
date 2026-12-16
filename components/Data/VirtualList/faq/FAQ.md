# VirtualList FAQ

**Is this the same as infinite scrolling?**
No. Infinite scrolling loads more data from the server as you reach the bottom. VirtualList has all the data
already. It only limits how many rows are *drawn* at once, which is what keeps the page fast.

**Rows overlap or there are gaps when I scroll.**
A row is taller or shorter than `row_height`. This usually happens after editing your copy: extra padding, a second
line of text, or a bigger font. Make the row exactly `row_height` pixels, or change `row_height` to match.

**Can rows have different heights?**
Not in this component. It relies on every row being the same height to compute what to show.

**How many rows is too many?**
Drawing stays fast at any size. The limit is the download: every row is sent with the page. Tens of thousands
of short rows is fine. For more, filter on the server first, or page with `Pagination`.

**Can I sort the list?**
Sort in Python before passing the rows in: `rows=sorted(rows, key=lambda r: r["created_at"], reverse=True)`. To
let people click headers to sort, use DataTable, or add a sort button to your copy.

**The filter is slow with 100,000 rows.**
The filter checks every row in the browser on each keystroke. Send fewer rows, or fewer columns: only the columns
you list are searched, but every row is.

**Does it work with keyboard and screen readers?**
The scroll area scrolls with the keyboard once focused, and the filter is a normal search box. Rows are `<div>`s,
not a table, so screen readers read them as text lines. For tabular data with sorting, DataTable is more
accessible.

**Why `row_height` and not CSS?**
The list needs the row height as a number to compute which rows to draw, so it is a prop.
