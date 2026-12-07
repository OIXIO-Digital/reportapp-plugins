# Reading a table's data — `tablixPreview.data()`

How to get the rows a dashboard table or matrix is showing, as JSON, so you can answer questions about the data itself: totals, comparisons, outliers, "which account is over budget", "what does this matrix say about Q3". 

Use it whenever the user asks about what is on screen rather than how the screen is built — the dashboard menu's "Alusta analüüsi" action starts here. Do not scrape the DOM for this: the grid draws rows in chunks of 100 as the user scrolls, so the DOM holds only part of a large table, and a matrix's cells carry formatted text (`7 250`), not values.

---

## 1. Availability

- **Any signed-in user.** `data()` is **not** admin-gated. It returns only rows the page already fetched for this user — data they can see and export anyway.
- **A `/grid/IndexPage?configId=<id>` dashboard tab.** The namespace also exists on `/masterdata`, but there are no dashboard tables to read there.
- **A build that has it.** Probe `typeof window.tablixPreview?.data === 'function'`. If it is missing, the deployed build predates the method; say so rather than falling back to DOM scraping.
- **The table has loaded.** A matrix in an inactive tab usually has 0 rows until the user opens that tab (the tab triggers the fetch). A `total: 0` on a tab you have not opened is not an empty dataset. Show it with `await switchTab(id)` (section 13), which returns once it has loaded, and read again. On a build without `switchTab`, ask the user to open the tab.

---

## 2. Finding the table id

The id is the key in `window.customTables` — a table's `id`, a matrix's `valueField`. Ask for a table that does not exist and the error lists the real ones:

```js
try { window.tablixPreview.data('?'); } catch (e) { e.message; }
// "tablixPreview: no table "?". Available: comments, log, thread, finTablix, finTablix1, finTablix2"
```

To match an id to what the user sees, pair each with its name and type:

```js
JSON.stringify(Object.entries(window.customTables)
  .filter(([k, t]) => k !== 'cellNote' && t.currentSetup?.containerId && !t.isFilter && !t.isDropdown)
  .map(([k, t]) => ({ id: k, name: t.name, type: t.type, rows: (t.data || []).length })));
```

A matrix's `name` is its tab label (`Esimene`, `Teine`, …); several matrices in one card are tabs, each its own id. `cards()` (section 13) lists every card with its tables, forms and charts and the one each shows. A chart's id given to `data()` returns what the chart draws, as `chart()` does (section 16).

---

## 3. Output safety — compute in the browser, return the answer

Tool output is silently truncated at roughly 4 KB. A 230-row matrix with 29 columns is far larger. **Never return `data()` whole.** Either:

- **Compute in the browser and return the result** — the preferred way. Sums, maxima, filtered lists and comparisons all run in the same call; return a few numbers or a short list.
- **Page it** with `offset` / `limit` when you genuinely need rows, and keep each page small.

```js
const d = window.tablixPreview.data('finTablix');
JSON.stringify({ total: d.total, columns: d.columns.map(c => c.label).slice(0, 30) });   // shape first
```

---

## 4. Call

```js
window.tablixPreview.data(tableId, { visibleOnly, offset, limit, raw })
```

| Option | Default | Effect |
|---|---|---|
| `visibleOnly` | `false` | Drop columns the user has hidden |
| `offset` | `0` | First row to return |
| `limit` | all | Maximum rows to return |
| `raw` | `false` | Flat tables: each row whole, as loaded — every field, nested collections included (section 5). Builds from 2026-12-02 on |

Every call returns a fresh copy; mutating it changes nothing on the page. `total` is always the full row count, so `offset + returned < total` means more pages.

What the rows are, for both shapes:

- **What the user sees, in the user's order.** If a column search is active, only matching rows; if the user sorted, rows come back sorted. Verified: search "an" + sort by Kaal gave the same 9 rows in the same order as the grid. Reading and setting the sort without clicking headers: `tablixPreview.sort()` / `setSort()`, `references/filters.md` section 8.
- **`searched`** (`{ field: text }`, absent when nothing is searched) says which column search is narrowing the rows — so `total` smaller than the table is read as a search, not as missing data. Reading and setting the search without typing: `tablixPreview.search()` / `setSearch()`, `references/filters.md` section 7.
- **All of them**, not just the rows drawn so far.
- **Raw values.** Numbers unformatted (`7250.1234567`, not `7 250`), dates as stored (`"2026-01-01"`, months as `20260201`), percentages as fractions (`0.38` for 38 %).
- **Dimension columns hold ids** in flat tables — see section 7.
- **Unsaved changes included.** Values the user typed or `stage()` put in but nobody has saved yet are what `data()` returns, and `pending` lists them (`{ rowId: [fields] }`, absent when nothing is pending). Matrix totals and formula rows are the exception — they only recalculate on Save (`references/table-editing.md` section 8).

To **write** values back — fill a budget, change cells for the user to accept with Save — see `references/table-editing.md`.

---

## 5. Flat tables

```js
{ tableId, name, type: 'flat', rowId, total, offset, returned, pending, closed, closedGroups,
  columns: [{ field, header, visible, formatType, dimId, editType, isRequired, editable }],
  cellOverrides: { 96671: { number: { editable: false } } },
  rows:    [{ id: 96671, text: 'Apple', number: 39.19, dropdown: 96225, ... }] }
```

- `editable` / `editType` / `isRequired` on a column, and `cellOverrides` (the cells whose editable, edit type, format or dimension differ from their column because of `customEditable`, `customFormats` or a cell condition), are for writing back with `stage()` — `references/table-editing.md` section 3. `cellOverrides` is absent when no cell differs.

- Rows are keyed by `field` (`valueField`); `columns[].header` is what the user sees. Talk to the user in headers, not fields.
- Only configured columns (plus the row id and, on hierarchical tables, the depth/parent fields) are included — internal row state is left out.
- **`raw: true`** returns each row whole instead: every field the page loaded, nested collections included, which the column projection leaves out. Use it for a full copy to rebuild or edit from; `columns` and the other fields are as usual. A build without it ignores the option and returns the projection — check that a nested field is there.
- `formatType` says how to read a value: `number`/`int`, `percentage` (fraction), `date`, `month` (`yyyymmdd`), `bool` / `boolInt`, `dimText` / `dropdownMulti` / `btnSelect` / `dimIcon` (dimension ids), `json` (a JSON string), `richText` (HTML).
- Synthetic row-group header rows are dropped; grouped tables return their real rows only. `closedGroups` lists the groups shown closed.
- On a table with a row hierarchy, `closed` lists the rows whose rows under them are hidden; rows under them are still in `rows`. Opening and closing rows: section 14.

---

## 6. Matrices

A matrix's internal rows are keyed by dimension codes joined with an invisible separator — meaningless to a reader. `data()` decodes them:

```js
{ tableId, name, type: 'matrix', total, offset, returned, pending, closed, closedColumnGroups,
  rowLevels:    ['Tase 1', 'Tase 2', 'Tase 3'],
  columnLevels: ['Periood', 'Mõõdik'],
  columns: [{ label: '01.26 › Eelarve',
              path: { Periood: '01.26', Mõõdik: 'Eelarve' },
              keys: { period: '2026-01-01', measureSeq: '4019' },
              isSubtotal: false, visible: true, formatType: 'number',
              code: '2026-01-01\x1F4019\x1F' }],
  rows: [{ id: '3243\x1F3249\x1F3250\x1F',
           label: 'Sotsiaalmaks', level: 2, levelName: 'Tase 3',
           path: ['Lõplikud eelarve numbrid', 'Tööjõumaksud', 'Sotsiaalmaks'],
           keys: { accountGroup1Id: '3243', accountGroup2Id: '3249', accountGroup3Id: '3250' },
           values: { '01.26 › Eelarve': 7250.1234567, '02.26 › Eelarve': 4100.4567891, ... },
           editable: ['01.26 › Eelarve', ...] }],
  totals: null }
```

Row `id` and column `code` are the raw grid keys; row `editable` lists the column labels this user may change in that row, and is absent when there are none. All three are for writing back with `stage()` — `references/table-editing.md`.

**Columns.** `label` joins the caption of every column level, outermost first, so it follows the matrix's own column order — `Tegelik › 01.26` on a measure-first matrix, `01.26 › Eelarve` on a period-first one. The label always names the measure, even when the grid's header hides it (a single-measure matrix shows only `01.26`). Use `path` to filter by one level (`c.path.Mõõdik === 'Eelarve'`), `keys` for the raw codes. Labels are unique; `row.values` is keyed by them.

**Rows (hierarchical layout).** `label` is the row's caption, `path` the captions from the top down to this row, `level` its indentation depth (0 = top). `levelName` is **which row dimension the row is** — read it, not `level`, to know what a row represents. `keys` are the raw dimension ids per level, and a `'0'` means *all of that level*.

The two differ when the last row level is shown as a breakdown under every level. On a matrix with rows `Tase 1 › Tase 2 › Tase 3 › Töötaja`:

| `path` | `level` | `levelName` | `keys` | Means |
|---|---|---|---|---|
| `Lõplikud eelarve numbrid` | 0 | Tase 1 | `3243` | the whole group |
| `Lõplikud eelarve numbrid / 230` | 1 | **Töötaja** | `3243/0/0/143` | employee 230, over all accounts of the group |
| `… / Tööjõumaksud` | 1 | Tase 2 | `3243/3249` | one sub-group |
| `… / Tööjõumaksud / Sotsiaalmaks / 230` | 3 | Töötaja | `3243/3249/3250/143` | employee 230 on one account |

**Rows (stepped layout)** — the setup's *Hierarhiline* switch off, one column per row dimension. There is no `label`/`level`/`path`; the dimension captions are in `fields`, keyed by row-level header: `fields: { 'Tase 1': 'Lõplikud eelarve numbrid', 'Tase 2': null, 'Tase 3': null, 'Töötaja': '230' }`. `null` is a level the row does not have (the grid shows it blank); `keys` still has the ids.

**Reading the numbers correctly:**

- **Rows overlap — never sum all of them.** Parent rows are subtotals, and breakdown rows (the Töötaja rows above) repeat the same money at every level. "Rows with no children" is not a safe rule either: `…/230` under the top row has no children and is still a subtotal. Sum one **slice** — rows with the same parent path and the same `levelName` — or read the single row that is the scope you want. A parent row can also be blank (`null` everywhere) while its breakdown rows carry the numbers; that is the matrix's layout, not missing data.
- **Empty cells are `null`**, not 0 — nothing is booked there. Say "no value" rather than "zero".
- **Totals and formula measures are ordinary columns.** Year totals (setup *Aasta kokku*) come back as e.g. `Tegelik › 2026`, or `Tegelik › Total › 2026` when Aasta is a column level too; rolling ranges as `09.25..09.26 › Eelarve`. With *Näita valemeid* / *Näita kontosid* on, the formula measures appear as `Valem › Valemid`, `Muutuja › Valemid`, `Konto › Valemid`, and their values are **strings** (`"(P+Li+Pu) * 33 / 100"`, `"So"`, `"4723"`). Exclude totals and formula columns before aggregating across periods.
- **Row captions are the grid's own.** Where the grid shows a code (e.g. employee `230`), so does `label`.
- `totals` is the grand-total row, keyed like `values`, or `null` when the matrix has none.
- **Closed rows and column groups** don't change what `data()` returns: every row and column is there. `closed` (row ids) and `closedColumnGroups` (`[{ code, label }]`) say what the user sees closed. Opening and closing them: section 14.

### Source rows behind one cell — `cellData()`

`data()` gives the aggregated grid. To see **which source records one matrix cell is built from** ("why is this 29 500?", "which accounts are in here?"), have the user click the cell, then:

```js
window.tablixPreview.cellData()            // the focused matrix cell
window.tablixPreview.cellData('finTablix') // only look in this matrix
```

```js
{ tableId: 'finTablix', rowId: '3243\x1F', colId: '2026-01-01\x1F4019\x1F',
  value: 29500.12345678, count: 9,
  data: [{ id: 'C|20260101|1001|0|1', quantity: 5000.00, accountCode: '4000',
           measureName: 'Eelarve', monthYear: '01.26', accountGroup3: 'Põhipalk', ... }, ...] }
```

- **It reads the focused cell** (`td.focus`, set by a click). With several matrices on the page, the one holding keyboard focus wins, else the first focused matrix cell. Flat-table cells are ignored. If nothing is focused it returns `null` and warns `no focused matrix cell - click a cell first` — ask the user to click the cell; don't try to guess which one they mean.
- **`data` holds raw source rows** with every field the data source returns, not only the configured columns. Field names are the source's own (`quantity`, `accountGroup1Id`, …), not headers. `rowId` / `colId` are the internal separator-joined codes; use `data()` for readable labels.
- **Same output safety as section 3.** A top-level cell can hold hundreds of rows — return `count` and a few picked fields, not `data` whole.
- **`sum(data)` need not equal `value`.** The source can include rows for the group lines themselves as well as their children: on `finTablix` the Tase 1 cell `01.26 › Eelarve` returned 9 rows whose `quantity` summed to exactly 3× `value` (line 3243, sub-group 3244 and their accounts). Don't report the plain sum as the cell's value. Filter to the leaf lines, or just compare against `value`.
- Not admin-gated, same as `data()`.

```js
const c = window.tablixPreview.cellData();
JSON.stringify(c && { value: c.value, count: c.count,
  rows: c.data.map(r => [r.lineId, r.accountCode, r.accountGroup3, r.quantity]) });
```

---

## 7. Dimension ids in flat tables

A flat table's dimension columns (`dimId` set in `columns`) carry the id, not the caption. Resolve them through the loaded dimension's `result` rows, whose caption field is named by the dimension's `displayedValue`. **Do not use `resultDict`** — it can be empty even when `result` is loaded.

```js
const d = window.tablixPreview.data('SisestusTest', { limit: 5 });
const dims = window.dimensions;
const captionsFor = dimId => {
  const dim = Array.isArray(dims) ? dims.find(x => x.id === dimId) : dims[dimId];
  const field = dim?.displayedValue || 'caption';
  const map = {};
  (dim?.result || []).forEach(x => { map[x.id] = x[field]; });
  return map;
};
const status = captionsFor(d.columns.find(c => c.field === 'dropdown').dimId);
const cats = captionsFor(d.columns.find(c => c.field === 'dropdownMulti').dimId);
JSON.stringify(d.rows.map(r => ({
  text: r.text,
  status: status[r.dropdown] ?? r.dropdown,
  // multi-selects are comma-separated id strings
  category: String(r.dropdownMulti ?? '').split(',').filter(Boolean).map(id => cats[id.trim()] ?? id),
})));
// [{"text":"Apple","status":"Done","category":["puuvili"]}, {"text":"Arugula",...,"category":["lehtköögivili","ristõieline köögivili"]}, ...]
```

A dimension with `result` of length 0 has not loaded (or its API failed). Some `formatType`s store a caption directly (`inputdropdown`, `btnSelect` often hold text such as `"Yes"` or `"kg"`); if a value is not found in the map, show it as-is.

---

## 8. Recipes

**Largest values in one column (flat):**

```js
const d = window.tablixPreview.data('SisestusTest');
JSON.stringify(d.rows.slice().sort((a, b) => (b.number ?? 0) - (a.number ?? 0)).slice(0, 5).map(r => [r.text, r.number]));
```

**Per-measure, per-month total of a group, from one slice (the employee rows directly under it), excluding totals and formula columns:**

```js
const d = window.tablixPreview.data('finTablix1');
const top = d.rows.find(r => r.level === 0);
const slice = d.rows.filter(r => r.path.length === 2 && r.path[0] === top.label && r.levelName === 'Töötaja');
const monthCols = d.columns.filter(c => /^\d\d\.\d\d$/.test(c.path.Periood));
const out = {};
slice.forEach(r => monthCols.forEach(c => {
  const v = r.values[c.label];
  if (typeof v === 'number') out[c.label] = (out[c.label] || 0) + v;
}));
JSON.stringify({ rows: slice.length, eelarve0126: out['Eelarve › 01.26'] });
// {"rows":9,"eelarve0126":29500.12345678} — equal to the group's own cell on the single-measure tab
```

Cross-check a derived total against a cell the matrix shows directly whenever one exists; it catches a wrong slice immediately.

**One account across all periods, found by caption path:**

```js
const d = window.tablixPreview.data('finTablix');
const row = d.rows.find(r => r.path?.join(' / ') === 'Lõplikud eelarve numbrid / Tööjõumaksud / Sotsiaalmaks');
JSON.stringify(row && Object.entries(row.values).filter(([, v]) => v != null));
```

Name the table, the filter/search state and which columns you summed when you report a number, so the user can match it against the screen.

---

## 9. Troubleshooting

| Symptom | Cause |
|---|---|
| `tablixPreview.data is not a function` | Build predates the method. |
| `tablixPreview.cellData is not a function` | Build predates `cellData()` (newer than `data()`). |
| `cellData()` returns `null`, "no focused matrix cell" | No matrix cell has been clicked, or the `tableId` passed is not the matrix holding the focus. |
| `cellData()` returns `null`, "no matrix entry for row …" | The focused cell is a header/caption cell, or the matrix was redrawn since the click. Click a value cell again. |
| Throws `no table "…"` | Wrong id; the message lists the real ones (section 2). |
| `total: 0` on a matrix | Its tab has not been opened yet. `switchTab(id)` shows it (section 13). Otherwise the selection really has no data. |
| Fewer rows than you expected | A column search is active — `data()` follows it and says so in `searched`. Check with the user before assuming data is missing; `clearSearch(tableId)` clears it (`references/filters.md` section 7). |
| A number does not match the screen | Formatting (the grid rounds), a parent row being summed with its children, or a total/formula column included (section 6). |
| Probe returns truncated JSON | You returned rows; compute in the browser instead (section 3). |

---

## 11. What kind of page this is, and a budget's FRD — `info()` / `frd()`

Not every dashboard is a plain Tablix view. A **budgeting solution** (metadata root `type: "budget"`) shows budget cards whose matrices are built on an FRD row definition: each such matrix carries an `frdCode` in `gridMatrices`. Call `info()` first on an unfamiliar page:

```js
const i = window.tablixPreview.info();
// { configId: 370, type: 'budget', isBudget: true,
//   tables: [{ tableId: 'finTablix', name: 'Esimene', type: 'matrix', frdCode: 'F1' }, ...], frd: '...' }
```

**`loading: true` means the page is still building itself** - a heavy dashboard prepares its matrices and timeline for several seconds after navigation, and until then `tables` (and `filters()`) are incomplete: on a page with five matrices and a timeline, a call 3 s after load listed two flat tables and nothing else. Wait and call again; never conclude "this page has no matrix / timeline" from a result that carries `loading`.

**Read-only.** On a budget page the FRD is information only. `frd()` has no write counterpart, and nothing else may be used to change the FRD from a budget page: no `stage()`, forms or imports aimed at it, and no direct calls to the finance API. If the user wants a line, formula or account changed, tell them it is done in the FRD editor. Entering budget values on the card itself (`stage()`, the user saves) is separate and unaffected.

A budget card shows only the measures the user has switched on, so a row's formula, budget account or account range may not be on screen at all. `frd()` returns the **whole** row definition from the finance reporter API, whatever is switched on. It is async, read-only, and not admin-gated (the API applies its own permissions to the user):

```js
const f = await window.tablixPreview.frd('finTablix'); // a matrix's tableId, an FRD code, or nothing when the page has one frdCode
// { frdCode, id, name, active, lineCount, lines: [
//   { id, parentId, lineNum, level, path: ['TULUD'], name: 'Müügitulu', type: 'Kanne', typeId: 0,
//     variable: 'MT', budgetAcct: '3000', formula, formulaHistory, calc: [{ line, lineId, variable, formulaType, calc }],
//     filters: { Konto: ['3000..3099', 'not 3050'] }, totalType, transactionType, reverseSign, isPositive, format, settings } ] }
```

- `formula` is the newest one; `formulaHistory` appears only when a line has several by start date. Formulas reference other lines by `variable`.
- `calc` lists the lines a Sum / Minus / Multiply / Divide / Formula line is built from, by name and id.
- `filters` are the account (and dimension) ranges a posting line collects, keyed by the constraint's name in the user's language; excluded ranges start with `not `.
- Empty fields are left out. The result is cached per code for the page's life.
- Match FRD lines to matrix rows by name (`lines[].name` ↔ `data().rows[].label`, `path` ↔ `path`).
- Same output rule as `data()` (section 3): find the lines you need in the browser and return those, not the whole definition.

| Symptom | Cause |
|---|---|
| `frd is not a function` | Build predates the method. |
| `several FRDs on this page` | Pass the matrix's `tableId` (from `info()`) or the code. |
| `the finance reporter API address is not on this page` | The server build is too old. |
| `no budget FRD "…"` while the card shows rows | The budget data comes from another environment than the finance API. |
| `401` / `403` | The finance API refused this user. Say so; don't work around it. |

---

## 12. A cell's links — `links()` / `openLink()`

Some columns carry **links in their right-click menu** — "Kauba kaart" on a Kaup cell opening the item in Business Central, say. `links()` gives them as URLs filled in from the row, the way the menu builds them; `openLink()` opens one, as picking it does. "Open this item in BC", "give me the link to PK-2XL's card", "which columns link somewhere?". **Never right-click a cell for this**: the menu shows the links only with exactly one cell selected.

```js
const p = window.tablixPreview;
p.links('flatTablix');
// { table, columns: [{ column: 'dimensionIds.item', header: 'Kaup', source: 'column', links: [{ name: 'Kauba kaart', link: '…[[dimensionIds.item]]…' }] },
//                    { column: 'dimensionIds.cust', header: 'Klient', source: 'rows', rows: 12 }] }
p.links('flatTablix', { row, column: 'Kaup' });
// { table, row, links: [{ column, header, links: [{ name: 'Kauba kaart', url: 'https://…IS \'PK-2XL\'' }, …] }] }
p.openLink('flatTablix', { row, column: 'Kaup', link: 'Kauba kaart' });   // or link: 0; → { …, url, blocked }
```

- **Builds:** probe `typeof window.tablixPreview?.links === 'function'`; missing means the build predates it. Not admin-gated; read-only — opening a link changes nothing on the page.
- **Where links come from:** `source: 'column'` — configured on the column, the same links on every row with the row's values put in; `source: 'rows'` — the data gives some rows links of their own (`rows` counts them), so ask per row. A column with its own links ignores links the rows carry, as the menu does.
- **`row`** as `stage()` takes it: a flat table's row id or `{ field: value }` picking one row; a matrix row's `id`, path or unique label from `data()`. **`column`** by field or unique header name — a matrix's row fields (Kaup, Klient) too; `'(row header)'` for a hierarchical matrix's row header. Without `column`, every column of that row with links.
- **Prefer giving the URL** in your answer — the user clicks it. Use `openLink` when they asked you to open it; `blocked: true` means the browser stopped the new tab, so give the URL instead.

| Thrown | Means |
|---|---|
| `row not found`, `row reference matches more than one row` | pick the row by its id from `data()` |
| `column "…" not found - see tablixPreview.links`, `is ambiguous - use its field` | as it says |
| `a column needs a row` | `links(t, { column })` alone isn't taken — give the row too, or no column for the overview |
| `link "…" not found - the cell offers …`, `matches more than one link - use its index` | pick from the list it names |

Report it as a link with its name: "[Kauba kaart — PK-2XL](https://…)".

---

## 13. A card's tabs — `cards()` / `switchTab()`

A card can hold several tables, forms and charts as **tabs**, and shows one at a time. A table on a tab that isn't shown has not loaded: `data()` reads 0 rows from it. `switchTab()` does what clicking the tab does and returns once the new element has loaded. "Show the Teine tab", "open the chart", "what's in the log tab?". **Never click the tab.**

```js
const p = window.tablixPreview;
p.cards();
// [{ card: 'matrixContainerMini', tabs: true, collapsed: false, elements: [
//      { id: 'finTablix', name: 'Esimene', type: 'table', kind: 'matrix', active: true },
//      { id: 'finTablix1', name: 'Teine', type: 'table', kind: 'matrix', active: false }, … ] },
//  { card: 'detailContainer', …, elements: [{ id: 'log', name: 'Muudatuste logi', type: 'table', kind: 'flat', … },
//                                           { id: 10027, name: 'Töötaja', type: 'form', … }] }, …]
await p.switchTab('Teine');                        // or the id: 'finTablix1'
// { card, shown: { id: 'finTablix1', name: 'Teine', … }, was: { id: 'finTablix', type: 'table' }, rows: 230 }
p.data('finTablix1').total;                        // 230 - loaded, read straight away
await p.switchTab('Töötaja', { type: 'form' });     // narrow a name that several elements share: { card } or { type }
```

- **Builds:** probe `typeof window.tablixPreview?.switchTab === 'function'`. If it's missing, the deployed build is older than this call: ask the user to open the tab. Not admin-gated. It changes only what this user sees.
- **`type`** is `table` (with `kind` `flat` or `matrix`), `form` or `graph` (with `kind` `chart`, …; a built-in chart also has `chart`: `bar`, `line` or `org`, and `chart()` reads it, section 16). `filter: true` marks the sidebar's filter table. `tabs: false` means the card draws no tab bar, because it has only one element.
- **What happens** is the same as a click. A collapsed card opens. Elements in other cards that are linked to this one switch with it (listed in `alsoSwitched`). A table selection on the tab that was shown is cleared, and so are the cross-filters it set, as with a click. A chart switches to its source table's data. `rows` is the new table's row count, the same as `data().total`.
- **Already shown:** it returns `already: true` and reloads nothing. To fetch the data again, use `refresh()` (`references/filters.md` § 12).
- **A form on its tab:** after `switchTab`, `openForm` / `fillForm` work on it (`references/forms.md`). A form tab with unsaved changes blocks switching away from it, as the click would ask.

| Thrown | Means |
|---|---|
| `no element "…". Elements: …` | pick one from the list it gives |
| `"…" matches … - give { card } or { type }, or the id` | as it says |
| `no card "…". Cards: …`, `unknown option …` | only `{ card, type }` are taken |
| `card "…" shows form "…" with unsaved changes` | the user submits the form (`submitForm`) or drops the changes (`closeForm`) first |

Report it in one line: "Showing *Teine* now (230 rows)." Don't report a switch the user didn't ask about. A tab you opened only to read a table may stay open, but mention it.

---

## 14. Opening and closing rows and column groups — `expandRows()` / `collapseRows()` / `expandColumns()` / `collapseColumns()` / `drill()`

A table with a row hierarchy shows an arrow on each row that has rows under it: a flat table with a hierarchy, a matrix in the hierarchical layout, and a table grouped with `setGroups` (each group is a row). A matrix with total columns also has arrows on its column-group headers, which close a group down to its total column. These calls do what clicking the arrows and the toolbar's drill buttons does. "Open Palgakulud", "close everything under Tööjõumaksud", "show only the top level", "collapse 2026 to its total", "open the Done group". **Never click the arrows or the drill buttons.**

```js
const p = window.tablixPreview;
await p.expandRows('finTablix', 'Palgakulud');              // one row, or an array of rows
// { table, expanded: ['3243\x1F3244\x1F'], closed: [ids of the rows still closed] }
await p.collapseRows('finTablix', ['Tööjõumaksud', 'Palgakulud']);
// { table, collapsed: [...], alreadyClosed: [...], refused: [{ row, reason }], closed: [...] }
await p.expandRows('orders', { Staatus: 'Done' });          // a setGroups group, by its grouping columns' values
p.collapseColumns('finTablix', '2026');                      // a column group: '2026', '2026 (total)' or its code
// { table, collapsed: ['2026'], closedColumnGroups: [{ code: '2026\x1F', label: '2026' }] }
p.expandColumns('finTablix', ['2026', '2027']);
await p.drill('finTablix', 'up');                            // a whole level: 'up' / 'down' rows, 'left' / 'right' column groups
// { table, direction: 'up', changed: true, closed: [...] }  - closedColumnGroups for left / right
```

- **Builds:** probe `typeof window.tablixPreview?.expandRows === 'function'`. If it's missing, the deployed build is older than these calls: ask the user to click the arrows. Not admin-gated. They change only what this user sees, and nothing is saved. A bookmark doesn't keep which rows are open: saving one stores the table's configured starting level instead.
- **`rows`** as `stage()` takes them: a flat table's row id or `{ field: value }`; a matrix row's `id`, path or unique label from `data()`. In an array, a matrix path is an array itself: `[['Lõplikud eelarve numbrid', 'Palgakulud']]`.
- **Groups (`setGroups`)** are given by their id (`'rg_…'`) or by `{ groupingColumn: value }`. The column can be a field or a header, and the value as the grid shows it (`'Done'`, a dimension's caption) or as stored. When the table is grouped by two columns, give both, or the reference matches several groups and is refused. A group is one level: the rows in it have no arrows of their own.
- **Opening** a row inside closed rows opens those first, as it has to be on screen. **Closing** a row also closes the rows under it, as the arrow does: open them again one by one, or `drill('down')`.
- **`drill`** works a level at a time, like the toolbar's buttons. `'down'` opens the outermost closed rows and `'up'` closes the innermost open ones. `'right'` / `'left'` do the same for column groups, on a matrix with total columns. `changed: false` means there was nothing left to open or close.
- **Reading the state:** `data()` lists `closed` (the ids of rows on that page whose rows under them are hidden), `closedGroups` (`[{ id, values }]`, on a grouped table, since the group rows are not in `rows`) and, on a matrix, `closedColumnGroups` (`[{ code, label }]`). An empty list means everything is open. `data()` returns hidden rows too: a row under a closed row is still in `rows`.

| Refused / thrown | Means |
|---|---|
| `has no row hierarchy` | a flat table without one, or a matrix in the stepped layout (its rows have no arrows). Group it with `setGroups` or switch the matrix to the hierarchical layout first, if the user wants that |
| `has no rows under it` | the row has no arrow |
| `is under a closed row - nothing of it is on screen to close` | open the row above it first, or leave it: it's hidden already |
| `a column search hides it` | `clearSearch` first (`references/filters.md` § 7), if the user wants it |
| `matches more than one group - give every grouping column, or the group id` | as it says |
| `row not found`, `row reference matches more than one row` | pick the row by its `id` from `data()` |
| `has no column groups to open or close` | the matrix has no total columns (`drawTotalCols`) or only one column level, or the table is no matrix |
| `column group not found` | pick one from `closedColumnGroups`, or a total column's label from `data().columns` |
| `drill: … not offered` | the toolbar has no such drill button for this table |

Report it in one line: "Closed *Tööjõumaksud* and *Palgakulud*." Name what was refused and why.

---

## 15. Moving rows — `moveRows()` / `placeRows()`

Some flat tables let the user move rows: a table that keeps its rows in an order the user sets (a budget's row definition, a task list), or one with a row hierarchy. The user selects rows and presses the toolbar's move buttons (up, down, a level out, a level in), or drags them. These calls do the same without clicking. "Move Palgakulud above Tööjõumaksud", "put these three rows under Kulud", "move it to the top level", "one place down". **Never click the move buttons or drag rows.**

**Both write to the server:** each move is saved straight away, as it is for the user. Call them only when the user asked for the move. There is no undo: to move a row back, move it again (the result's `before` says where it was).

```js
const p = window.tablixPreview;
// to a place in one step - prefer this
await p.placeRows('finReportLines', 28153, { after: 28136 });                 // next to a row: its parent and level
await p.placeRows('finReportLines', [28151, 28152], { before: 28136 });
await p.placeRows('finReportLines', 28152, { under: 28151 });                 // the last row under it
await p.placeRows('finReportLines', 28137, { under: 28154, first: true });    // the first row under it
await p.placeRows('finReportLines', 28143, { under: null });                  // the top level
// { placed: true, saved: true, rows: [{ id: 28153, before: { parent, level, order }, after: { parent, level, order } }] }
// { placed: true, unchanged: true, rows: [{ id, at: { parent, level, order } }] }   - it was there already
// { placed: false, reason: '…' }

// as the move buttons do, press by press
await p.moveRows('finReportLines', 28153, 'up');                  // 'up' / 'down' among its siblings
await p.moveRows('finReportLines', 28153, 'down', { steps: 3 });  // three places, saved once
await p.moveRows('finReportLines', 28153, 'left');                // a level out, from under its parent
await p.moveRows('finReportLines', 28153, 'right');               // a level in, under the row above it
// { moved: true, direction: 'down', steps: 3, saved: true, rows: [{ id, before, after }] }
// { moved: false, reason: '…' }
```

- **Builds:** probe `typeof window.tablixPreview?.placeRows === 'function'` (and `moveRows`). If they're missing, the deployed build is older than these calls: tell the user which rows to move where, and let them do it.
- **Which to use:** `placeRows` when you know where the rows should end up. It works out the parent, level and order numbers itself and saves once. `moveRows` when the user speaks in button presses ("one up", "indent it"). Reaching a place with several `moveRows` calls makes several saves, and a level move goes one level per call.
- **`rows`** are as `stage()` takes them: a row id, `{ field: value }`, or an array. Rows moved together keep their order among themselves. With `moveRows` they must be at the same level under the same parent, as the buttons need.
- **The rows under a moved row go with it.** They stay under it and keep their depth below it. So move a parent alone: a row given together with its own parent is refused.
- **The place** (`placeRows`): exactly one of `after`, `before` or `under`. `after` / `before` put the rows next to that row, at its level under its parent. `under` makes them its last rows, or its first with `first: true`. `under: null` is the top level.
- **Order numbers:** on a table that keeps an order (`fixedRowOrder`), the rows at the new place are numbered 1, 2, 3… and the rows left behind close up, as after a button move. Gaps in the old numbers are not kept. A table without a kept order changes only the parent and level (`note` says so).
- **Edit mode:** a table edited behind its Edit button shows the move buttons only in edit mode, and `toolbar()` lists them only then. Both calls switch edit mode on, as the Edit button does, and say so in `editMode`. The table stays in edit mode.
- **On screen:** `placeRows` opens the new place so the moved rows are visible. Rows under closed rows are moved all the same.
- **`saved: false`:** the server didn't accept the save (the toast says why). The move is on screen as unsaved changes: tell the user, who saves or discards them.

| Refused / thrown | Means |
|---|---|
| `has unsaved changes - the move's save would send them too` | the user saves or discards their edits first. Don't save them for the user |
| `a move is still being finished` | call again in a moment |
| `"move-up" is not on the toolbar of … for this user` (`moveRows`) | this table, or this user, has no move buttons |
| `need edit mode, and this user has no Edit button` | this user may not edit the table |
| `is not possible for this row - already first among its siblings` / `already last …` / `already at the top level` / `no row above it at its level to go under` (`moveRows`) | the button is greyed out for these rows. With `steps`, a `note` says when it stopped early at the first or last sibling |
| `they are not at the same level under the same parent` (`moveRows`) | move them one at a time, or use `placeRows` |
| `cannot be moved - the table doesn't allow it (draggable is off)` (`placeRows`) | rows of this table can't be moved by anyone |
| `is a matrix`, `is grouped (setGroups)` (`placeRows`) | a matrix's rows come from its dimensions. On a grouped table `clearGroups` first, if the user wants that (`references/filters.md` § 11) |
| `keeps no row order and has no hierarchy` | there is nothing a move would change |
| `has no row hierarchy - place rows with { after } or { before }` | `under` on a table without levels |
| `is one of the rows being placed`, `can't go under itself or one of its own rows`, `is under row … - place … alone` | the place given is inside what is being moved |
| `keeps every row at its level (keepHierDepth)` | on this table a row moves only among rows at its own level |
| `would go deeper than the table allows (maxHierLevels …)` | the row and the rows under it don't fit there |
| `row not found`, `row reference matches more than one row` | pick the row by its id from `data()` |
| thrown: `give exactly one of after, before, under`, `first goes with under`, `unknown …`, `direction must be up, down, left or right`, `steps is for up / down` | fix the call |

Report it in one line: "Moved *Palgakulud* under *Kulud*, as its first row." Name what was refused and why.

---

## 16. Charts — `chart()` / `setChart()`

A dashboard can show built-in charts: bar, line and org (organisation tree), each drawn from a table or matrix on the page. `chart()` reads what a chart draws. `setChart()` does what the chart's header dropdowns do (which table, which measures, which rows) and what an org chart's open/close toggles do. "What does the chart show", "which month is highest on the chart", "show only Tegelik in the chart", "chart Palgakulud and Tööjõumaksud", "switch the chart to Plant B", "open Production". **Never click the chart's dropdowns or toggles, and never read numbers off the drawing.**

```js
const p = window.tablixPreview;
p.cards();          // a chart is { type: 'graph', kind: 'chart', chart: 'bar' | 'line' | 'org' } in its card
p.chart('outputChart');                            // by id or name ('Output vs target'); data('outputChart') returns the same
// { chart: 'outputChart', name: 'Output vs target', kind: 'bar', card: 'barC', shown: true,
//   source: { table: 'outputTable', name: 'Plant A', type: 'flat' },
//   sources: [{ table: 'outputTable', name: 'Plant A', visible: true }, { table: 'outputTable2', name: 'Plant B', visible: true }],
//   series: [{ name: 'Output', mark: 'bar', field: 'out' }, { name: 'Target', mark: 'target', field: 'tgt' }],
//   points: [{ category: 'Line 1 – Cutting', row: 1, values: { Output: 328, Target: 350 }, text: { Output: '328', Target: '350' } }, …],
//   selected: [3] }
p.setChart('outputChart', { source: 'Plant B' });                     // the source dropdown
p.setChart('mxChart', { measures: ['Tegelik'] });                     // a matrix chart's measure dropdown; null = all again
p.setChart('mx2', { rows: ['Tööjõumaksud', 'Sotsiaalmaks'] });        // its row dropdown, when it has one; null clears
p.setChart('orgChart', { collapse: 'Production' });                   // an org chart's toggles; { expand: … } opens
// each returns chart() as it is afterwards
```

- **Builds:** probe `typeof window.tablixPreview?.chart === 'function'`. If it's missing, the deployed build is older than these calls: read the chart's source table with `data()` instead, and ask the user to use the chart's dropdowns. Not admin-gated. `setChart` changes only what this user sees; nothing is saved, and the picks last until the page is reloaded, as the dropdowns' picks do.
- **Finding a chart:** `cards()` marks each built-in chart with `chart: 'bar' | 'line' | 'org'`. `chart('?')` throws an error that lists the page's charts. A custom graph (`kind` other than `chart`, drawn by its own script) has no `chart()`: read its source table, which the error names.
- **Read whether shown or not.** `chart()` builds what the chart would draw with the same code the drawing uses, so it is right for a chart on a tab that isn't open. `shown` says whether it is on screen. `loading: true` means its source is still fetching: read again in a moment. A flat source on a tab that isn't shown has 0 rows until it is (`switchTab`, section 13).
- **`series`**: each with `name` (the legend's), `mark` (`bar` or `line` for data, `target` for a reference: a tick across the bar, a dashed line), and where it comes from: `field` (a flat table's column) or `row` + `measure` (a matrix). An org chart's series are the values shown on each node and have no `mark`.
- **`points`**: one per category (a bar or an x position), in the chart's order. `values` holds raw numbers by series name; `null` is no value (no bar, a gap in the line). `text` holds the same values as the tooltip shows them. A flat chart's point has the source `row` id; a matrix chart's has the x-axis `key` (a period: `'2026-03-01'`). An org chart's points are the nodes, with `parent`, `detail` and `avatar`.
- **Selecting from the chart:** clicking a bar, a point or an org node selects that row in the source table. That is `select(table, row)` (`references/forms.md` § 5), and the chart highlights it. `selected` lists the highlighted row ids. A matrix chart can't be clicked; its `selected` lists where the selected matrix cells land: `[{ key, series }]`.
- **`sources`** is listed when the chart can draw from several tables. It draws the one that is visible, and when several are, the header's source dropdown picks: `setChart({ source })` with a table id or name. A source that isn't visible is refused, as the dropdown doesn't offer it; `switchTab` to it.

**Matrix charts** (`source.type: 'matrix'`) plot rows of the grid as the user sees it: the period or another column level along `matrix.x`, and one series per measure (or per child row, `seriesBy: 'children'`).

- **`matrix.rows`** are the plotted rows (`id`, `label` as a path), and `matrix.rowsFrom` says where they come from:

| `rowsFrom` | Rows are | To plot other rows |
|---|---|---|
| `selection` | the rows of the selected cells | `select(matrix, [{ row, column }, …])`, one cell in each row wanted (`references/forms.md` § 5). The chart follows |
| `top row` | nothing is selected yet: the first row | as `selection` |
| `dropdown` | picked in the chart's row dropdown, which a chart has only when its matrix is not on the page at all | `setChart({ rows })` with row ids or labels from `matrix.rowOptions`; `null` goes back to the selection |
| `fixed`, `total` | set in the chart's metadata | can't be changed from the page |

- **Measures:** `matrix.measures` are the plotted ones. `matrix.measureOptions` is listed when the header has a measure dropdown (two or more measures with data). `setChart({ measures })` picks from it; with `seriesBy: 'children'` only one. A measure that isn't offered is switched off in the matrix itself: that is the matrix's measure filter, `setFilters({ measureId: […] }, { table })` (`references/filters.md` § 4), and then the chart offers it.

**Org charts:** `closed` lists the row ids of nodes shown closed. `expand` shows a node: it opens the node and every closed node above it. `collapse` closes a node that has nodes under it. Both take row ids or node titles, one or an array. They work once the chart has been drawn; before that `closed` is missing and a `note` says so (`switchTab` to it first).

| Thrown | Means |
|---|---|
| `no chart "…". Charts: …` | pick one from the list it gives |
| `graph "…" is a custom … graph` | not a built-in chart: read its source table with `data()` |
| `has one source`, `has no source "…"`, `draws the source that is visible: "…" is not` | as it says; `switchTab` shows a hidden source |
| `has no measure dropdown - …`, `offers no measure "…" - it offers …`, `plots one measure (seriesBy: "children")` | pick from `matrix.measureOptions`, or switch the measure on in the matrix |
| `is on a flat table: it draws every row` | a flat chart has no row picks: filter or search the table instead |
| `follows the cells selected in matrix "…"` | the matrix is on the page: `select` its cells |
| `has its rows fixed in its metadata` | as it says |
| `row "…" is not a row`, `matches … rows - use the id` | pick from `matrix.rowOptions` |
| `is a bar chart - expand / collapse open org chart nodes`, `has no node "…"`, `node "…" has nothing under it to close`, `has not been drawn yet` | as it says |
| `has no option …` | only `source`, `measures`, `rows`, `expand`, `collapse` are taken |

Report it in one line: "The chart now shows *Tegelik* only, for *Tööjõumaksud* and *Sotsiaalmaks*." Answer questions from `values`, and quote the `text` form.

---

## 17. Exporting a table to Excel — `exportTable()`

What the export button on a table's card does: the table as the user sees it goes into an `.xlsx` file, which the browser downloads. "Export this to Excel", "give me the table as a file", "download Tellimused". **Never click the export button.**

```js
const p = window.tablixPreview;
await p.exportTable('SisestusTest');
// { table: 'SisestusTest', file: 'Sisestus Test.xlsx', rows: 86, columns: 22, downloaded: true }
// { …, unsavedNotInFile: true }   - the table has unsaved changes, which the file leaves out
```

- **Builds:** probe `typeof window.tablixPreview?.exportTable === 'function'`. If it's missing, the deployed build is older than this call: tell the user to press the export button on the card. Not admin-gated: it writes only what the user can already see and export. It changes nothing on the page or on the server.
- **What goes in** is what the button writes: the columns the user shows, in their order, the rows as filtered, searched and sorted, a hierarchy's level column, a matrix with its column headers and total columns as on screen. The file is named after the table (its tab name, e.g. `Esimene.xlsx` for a matrix).
- **`rows` / `columns`** count the sheet's rows and columns that hold a value, header rows included. They are missing in the rare case the count fails; the file is written all the same.
- **Unsaved changes are not in the file.** The button exports the saved values, also while the user has typed or staged changes, and `unsavedNotInFile: true` says so. When the user wants their new values in the file, they save first (or `stage()` first and they press Save), then export.
- **The download** goes to the user's browser, to wherever their downloads go. You get only the summary above. To answer questions about the data, use `data()` instead: the file is for the user.
- **A table on a tab that isn't shown:** `switchTab` to it first (section 13). The export button sits on the card of the table shown.

| Thrown | Means |
|---|---|
| `is not shown - switchTab("…") first`, `is not shown - its card shows …` | the table isn't the one its card shows; `switchTab` to it |
| `is drawn inside form "…", whose card has no export button` | a grid inside a form has no export of its own |
| `has no export button for this user (exportEnabled)` | the table, or this user, has no export; read it with `data()` |
| `is being exported already - wait for that file` | an export of this table is still being built; it is done in a moment |
| `has its export button disabled right now` | as it says |
| `takes no options` | call it with the table only |
| `no table "…". Available: …` | pick one from the list |

Report it in one line: "Exported *Tellimused* to Tellimused.xlsx (89 rows) — it's in your downloads." Mention `unsavedNotInFile` when it is set.

