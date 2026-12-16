# Contributing a component

Thank you for sharing a component. This guide takes you from an idea to a pull request. You don't need to have
contributed to an open-source project before: each step says exactly what to do.

You will:
1. Write the component in your own lyn-python app, where you can see it working.
2. Put it in this repository's folder layout, with a demo, docs, a FAQ and a preview picture.
3. Add it to `registry.json`.
4. Check it in Lyn Studio's Online Explorer, pointing Studio at your fork.
5. Open a pull request.

---

## 1. Write it in your app first

Make a scratch app and the component file:

```bash
lynpy new playground
cd playground
mkdir -p ui/components
```

`ui/components/StatusBadge.lynpy`:

```python
"""StatusBadge: a small colored pill for statuses like "Operational" or "Outage"."""

TONES = {
    "ok": "background:#dcfce7;color:#166534",
    "warn": "background:#fef3c7;color:#92400e",
    "err": "background:#ffe4e6;color:#9f1239",
}


def StatusBadge(label: str, tone: str = "ok"):
    style = "display:inline-flex;align-items:center;padding:3px 10px;border-radius:999px;font-size:12px;font-weight:600;"
    return <span style={style + TONES.get(tone, TONES["ok"])}>{label}</span>
```

Use it in `ui/pages/index.lynpy` and run `lynpy serve` to see it:

```python
def Index():
    return <div><StatusBadge label="Operational" /> <StatusBadge label="Degraded" tone="warn" /></div>
```

### Rules for components

- **Name:** the component function is `PascalCase` (`StatusBadge`), and the file has the same name
  (`StatusBadge.lynpy`).
- **No dependencies:** only lyn-python and Python's standard library. No pip packages, no npm, no CDN scripts.
- **Self-contained:** no database tables, files or environment variables that the user's app may not have.
  Take data as props instead.
- **Typed props with defaults** where it makes sense: `per_page: int = 20`. Prop names are `snake_case`.
- **Helper names:** lowercase helper functions in the file share one browser namespace with the user's other
  files. Give them a short prefix from your component's name (`sb_tone()`, not `tone()`) so they can't clash.
- **No secrets, no tracking, no network calls.** The component runs inside other people's apps.
- **Readable.** People will open the file to change it. A docstring at the top saying what it is and how to use
  it helps a lot.

### Interactive components

If your component has `state()` or event handlers like `onClick`, the parts that change are compiled to browser
JavaScript. Helper functions used there must be ones the browser can run: plain Python with builtins like `len`,
`str`, `sorted`, `min`, `max` and string methods. Run `lynpy check` to catch problems, then try every button in
the browser.

---

## 2. Put it in the repository layout

Fork this repository on GitHub (the **Fork** button), then clone your fork:

```bash
git clone https://github.com/<your-username>/python-components.git
cd python-components
git checkout -b add-status-badge
```

Pick a category. Use an existing one when it fits: `Data`, `Navigation`, `CRUD`, `Forms`, `Feedback`, `Overlay`,
`Layout`, `Charts`. Then create:

```text
components/Feedback/StatusBadge/
  component/StatusBadge.lynpy     # your component (required)
  demo/Demo.lynpy                 # a demo page (strongly recommended)
  docs/README.md                  # how to use it (strongly recommended)
  faq/FAQ.md                      # questions and answers (optional)
  preview/preview.svg             # a 16:9 picture for the card (recommended)
```

### The demo: `demo/Demo.lynpy`

Studio renders your demo next to your component, in a throwaway app, and shows it in a sandboxed frame. The demo
must:
- define a component named exactly `Demo`, with **no parameters**;
- use sample data written in the file (no database, files or network);
- show the main ways to use the component.

```python
def Demo():
    return (
        <div style="display:flex;gap:10px;padding:24px;font-family:system-ui,sans-serif">
            <StatusBadge label="Operational" tone="ok" />
            <StatusBadge label="Degraded" tone="warn" />
            <StatusBadge label="Outage" tone="err" />
        </div>
    )
```

You don't import `StatusBadge`: Studio puts your component and the demo in the same app.

### The docs: `docs/README.md`

Write for someone who has just started with lyn-python. Look at
[DataTable's README](components/Data/DataTable/docs/README.md) for the shape:

1. One sentence on what it is, and when to use it (and when not to).
2. How to install it.
3. The smallest working example, and what each part means.
4. A props table: name, type, default, what it does.
5. Use cases with code: real situations, like data from the database.
6. Common changes people make to their copy.

Test every code example in a real app before you publish it.

### The preview: `preview/preview.svg`

A 16:9 picture (for example 640×360) of the component, shown on the Studio card. SVG is best: small and sharp. PNG,
JPG and WebP also work. Keep it under 100 KB, and don't include scripts or external images in an SVG.

---

## 3. Add it to `registry.json`

Add an entry to the `components` list:

```json
{
    "name": "StatusBadge",
    "version": "1.0.0",
    "category": "Feedback",
    "author": "Your Name",
    "website": "https://github.com/your-username",
    "contributedAt": "2026-12-16",
    "description": "Compact status pill with ok, warn and err tones.",
    "tags": ["badge", "status", "pill"],
    "file": "components/Feedback/StatusBadge/component/StatusBadge.lynpy",
    "demo": "components/Feedback/StatusBadge/demo/Demo.lynpy",
    "docs": "components/Feedback/StatusBadge/docs/README.md",
    "faq": "components/Feedback/StatusBadge/faq/FAQ.md",
    "image": "components/Feedback/StatusBadge/preview/preview.svg"
}
```

| Field | Required | What to put |
| --- | --- | --- |
| `name` | yes | The component name, same as the file name without `.lynpy` |
| `version` | yes | `1.0.0` for a new component. Raise it when you change it later ([SemVer](https://semver.org)) |
| `category` | yes | The category folder name |
| `author` | recommended | Your name or handle, shown on the card |
| `website` | optional | A link for your name. Only `https://` or `http://` links are shown |
| `contributedAt` | recommended | Today's date, `YYYY-MM-DD` |
| `description` | yes | One sentence, shown on the card |
| `tags` | recommended | Lowercase words people might search for |
| `file` | yes | Path to the component file |
| `demo`, `docs`, `faq`, `image` | recommended | Paths to those files |

Paths are relative to the repository root, use `/`, and must not contain `..`. Studio ignores entries that break
these rules.

Check the JSON is valid before you commit:

```bash
python3 -m json.tool registry.json > /dev/null && echo "registry.json is valid"
```

---

## 4. Check it in Lyn Studio, from your fork

Push your branch:

```bash
git add components/Feedback/StatusBadge registry.json
git commit -m "Add StatusBadge component"
git push -u origin add-status-badge
```

Then, in any lyn-python app:

1. `lynpy serve`, and open `http://127.0.0.1:8080/_lyn/studio` → **UI Kit** → **Online Explorer**.
2. In the repository box, type `<your-username>/python-components`, and in the branch box `add-status-badge`.
   Click **Load**.
3. Check each of these:
   - The card shows your picture, category, tags, your name and the date.
   - **Source** shows your component.
   - **Demo → Run demo** shows it working, with no errors.
   - **Docs** and **FAQ** read well.
   - **+ Install** works, and `lynpy check` still passes in that app afterwards.

Studio caches listings for five minutes. Click **Refresh** after pushing a change.

---

## 5. Open the pull request

On GitHub, open a pull request from your branch to `lynjsx/python-components` `main`. In the description, say what
the component does and paste a screenshot of the demo.

### Checklist

- [ ] Files are in `components/<Category>/<Name>/{component,demo,docs,faq,preview}/`
- [ ] `registry.json` has the entry, and `python3 -m json.tool registry.json` passes
- [ ] `lynpy check` passes in an app with the component installed
- [ ] The demo renders in Studio's Online Explorer from your fork, with no errors
- [ ] No dependencies beyond lyn-python and the standard library; no secrets, tracking or network calls
- [ ] Every code example in the docs was run in a real app

## Updating an existing component

Change the files, raise `version` in `registry.json` (`1.0.0` → `1.1.0` for new features, `1.0.1` for fixes), and
describe the change in the pull request. People who installed an earlier version keep their copy until they
reinstall.
