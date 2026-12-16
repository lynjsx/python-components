# Lyn Python Components

Ready-made UI components for [lyn-python](https://github.com/lynjsx/lyn-python) (`.lynpy`) apps. Browse them, try
their live demos, and install them with one click from **Lyn Studio**, or with one command from the terminal.

| Component | Category | What it gives you | JavaScript |
| --- | --- | --- | --- |
| [DataTable](components/Data/DataTable/docs/README.md) | Data | A table with search, column sorting, row selection and paging | small island |
| [VirtualList](components/Data/VirtualList/docs/README.md) | Data | A list that stays fast with 10,000+ rows | small island |
| [Pagination](components/Navigation/Pagination/docs/README.md) | Navigation | "Showing 21–40 of 235" and page links, for data loaded one page at a time | none |
| [CrudPanel](components/CRUD/CrudPanel/docs/README.md) | CRUD | Add, edit, delete and search rows, with required fields | small island |

These are the same components as Lyn PHP's [php-components](https://github.com/lynjsx/php-components), written in
Python.

---

## Install a component

You need a lyn-python app. If you don't have one yet:

```bash
pip install lyn-python
lynpy new my-app
cd my-app
lynpy serve
```

Then pick one of the three ways below. Each puts the component's file in your app's `ui/components/` folder.

### 1. From Lyn Studio's Online Explorer (shows this repository)

1. With `lynpy serve` running, open `http://127.0.0.1:8080/_lyn/studio`.
2. Click **UI Kit** in the top bar, then **Online Explorer** in the sidebar.
3. Each card has **Source**, **Demo**, **Docs** and **FAQ** buttons. **Demo** shows the component working.
4. Click **+ Install**.

Studio installs the exact commit you were looking at and records it, with a checksum, in `lyn-ui.lock.json` at the
root of your app. Commit that file: it says which version of each component you installed. **UI Kit → Lock File**
tells you if an installed file has changed since.

### 2. From Lyn Studio's built-in kit (no internet needed)

These four components also ship inside lyn-python. In Studio, open **UI Kit → Built-in UI Kit** and click
**+ Add to Project**.

### 3. From the terminal

```bash
lynpy ui:list               # show the built-in components
lynpy ui:add DataTable      # copy one into ui/components/
```

## Use it

Components are found by name, so there is nothing to import. In any page, for example `ui/pages/index.lynpy`:

```python
def Index():
    rows = [{"id": 1, "name": "Mug", "price": 12}, {"id": 2, "name": "Lamp", "price": 40}]
    columns = [{"key": "name", "label": "Product"}, {"key": "price", "label": "Price"}]
    return <DataTable rows={rows} columns={columns} title="Products" />
```

The installed file is yours: open it, read it, change colors or behavior. Each component's README has a "Changing
your copy" section with common edits.

---

## Repository layout

```text
registry.json                         # the list Lyn Studio reads: names, versions, file paths
components/
  <Category>/
    <Name>/
      component/<Name>.lynpy           # the component that gets installed
      demo/Demo.lynpy                  # a Demo() page that shows it working (Studio's Demo tab)
      docs/README.md                   # how to use it (Studio's Docs tab)
      faq/FAQ.md                       # common questions (Studio's FAQ tab)
      preview/preview.svg              # the picture on the Studio card (16:9)
```

## Contribute a component

New components are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to write one, test it in your own Lyn
Studio, and open a pull request.

## License

MIT. See [LICENSE](LICENSE).
