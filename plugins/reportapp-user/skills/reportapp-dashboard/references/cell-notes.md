# Notes on cells — `tablixPreview.notes()` / `addNote()` / `editNote()` / `deleteNote()`

How to read, add, change and delete the **notes on individual cells** of a dashboard table or matrix — the small triangle in a cell's corner that shows the note when hovered — without using the note popup. Typical use: after filling in a budget, explain the months that differ from the usual pattern ("raise from April", "holiday in July", "one-off phone purchase") on exactly those cells.

Cell notes are not the same as a **discussion thread** ("Sõnumid", `comment()` in `references/forms.md` § 6). A thread message is a row in a separate table that refers to cells; a cell note lives on the cell itself and shows as its triangle. Use notes when the user says "add a note / comment to this cell", threads when they want a message others can reply to.

---

## 1. The rule: notes are saved at once

Unlike `stage()`, the note calls **write to the server immediately** — there is no Save button for a note, exactly as the popup's own Add / Save / Delete buttons work. So:

- Call `addNote`, `editNote` or `deleteNote` **only when the user asked for notes in this conversation** ("add notes to the unusual months", "change that note", "delete my note on March"). Don't add notes on your own initiative while filling in values.
- `deleteNote` deletes data: use it only for the notes the user named.
- **Values first, then notes.** A note is saved at once, but staged values wait for the user's Save. If the user throws the staged values away, the notes stay — on cells that never got the value they explain. When you fill values and annotate them in one task: stage the values, let the user save (or save with `action(table, 'save-changes')` only when they told you to), then add the notes.

---

## 2. Availability

- **A build that has it.** Probe `typeof window.tablixPreview?.addNote === 'function'`. Missing means the deployed build predates it — say so; don't fall back to clicking the triangle or the right-click menu.
- **A table with notes switched on.** On any other table every call throws `tablixPreview.notes: table "<id>" has no cell notes (hasNotes is off)`.
- **Matrices and flat tables.** In a matrix only value cells take a note, not the row captions.
- **Notes follow the page's selection.** A budget matrix loads the notes of the employee or department picked on the left, with its data. `notes()` reads what the page has loaded: pick the right selection first, and refresh the table (`await refresh(table)`, `references/filters.md` § 12; on builds without it `action(table, 'refresh')`) to see notes someone else has added since the page loaded.

---

## 3. Reading notes — `notes()`

```js
const p = window.tablixPreview;
p.notes('finTablix');                                                     // every note of the table
p.notes('finTablix', { row: ['Sisestusala', 'Lisatasu', 'Boonus summas'] });   // one row's notes
p.notes('finTablix', { column: '07.27 › Eelarve' });                      // one column's notes
p.notes('finTablix', { row: ['Sisestusala', 'Põhipalk'], column: '04.27 › Eelarve' });   // one cell
```

Rows and columns are addressed exactly like `stage()` (`references/table-editing.md` § 4). Returns the notes grouped by cell:

```js
{ tableId: 'finTablix',
  cells: [
    { row: ['Sisestusala', 'Töötatud aeg ja staatus', 'Puhkusepäevi'],   // readable: matrix path, or a flat row's id
      column: '07.27 › Eelarve',                                         // readable: column label or header
      rowId: '3252\x1F3260\x1F3263\x1F',                                 // raw ids, also accepted by the other calls
      columnCode: '2027-07-01\x1F4019\x1F',
      notes: [
        { id: 23, note: 'Põhipuhkus juulis, 20 tööpäeva.',
          createdByUser: '<user>', createdDateTime: '2026-11-20T13:27:46.748Z',
          modifiedByUser: '<user>', modifiedDateTime: '2026-11-20T13:27:46.748Z',
          editable: true }                                               // false: someone else's note - read only
      ] } ] }
```

A cell can hold several notes, from several people. `editable` says whether the signed-in user may change or delete that note: only its author may (or whoever the server marks as allowed).

A bad `row` or `column` reference throws: `tablixPreview.notes: row not found`, `… row reference matches more than one row`, and the same for `column`.

---

## 4. Adding, changing and deleting

```js
const p = window.tablixPreview;
const a = await p.addNote('finTablix', {
  row: ['Sisestusala', 'Töötatud aeg ja staatus', 'Puhkusepäevi'],
  column: '07.27 › Eelarve',
  note: 'Põhipuhkus juulis, 20 tööpäeva.'
});
// { ok: true, cell: { row: [...], column: '07.27 › Eelarve' }, note: { id: 23, note: '…', editable: true, … } }

await p.editNote('finTablix', { id: 23, note: 'Põhipuhkus juulis, 20 päeva.' });
// { ok: true, note: { … } }  -  the same text again: { ok: true, unchanged: true, note: { … } }

await p.deleteNote('finTablix', 23);
// { ok: true, deleted: { id: 23, … } }
```

- **Adding never replaces.** `addNote` on a cell that already has notes adds another one; other people's notes stay as they are.
- **Edit and delete by id**, as `notes()` lists it. Only the user's own notes (`editable: true`).
- **The note text** is plain text, and must not be empty — to remove a note use `deleteNote`.
- The cell's triangle appears, changes or disappears at once. If the note popup is open, it is closed first so it doesn't show an old copy.
- A matrix saves only the note. A flat table saves a note by saving its row, so it waits while the table has other unsaved changes (see the reasons below).
- Notes don't touch the cell's value or the table's staged changes: values staged before `addNote` are still staged afterwards.

### Refusals

The calls return `{ ok: false, reason }` and save nothing:

| `reason` | Means |
|---|---|
| `row not found` / `column not found` | The reference matches nothing |
| `row reference matches more than one row` / `column reference …` | Non-unique label — use the path, id or keys |
| `notes can't be added to this cell (not a value cell of the matrix)` | A row caption or other non-value cell |
| `the matrix has no notesUrl to save notes to` | The matrix has notes switched on but nowhere to save them — a configuration problem; tell the user |
| `note text is empty - use deleteNote to remove a note` | Empty or blank text |
| `no note id given - see tablixPreview.notes` / `no note "<id>" in this table - see tablixPreview.notes` | Unknown note id — read `notes()` again (another selection, or the note was deleted) |
| `only the note's author can change it (<author>)` | Someone else's note. Report it; don't look for a way around it — the server refuses it too |
| `table has unsaved changes - the user saves or discards them first (tablixPreview.discard), as saving a note would send them too` | Flat tables only |
| `the save failed - see the error message on the page` / `the delete failed - …` | The server turned it down; the page shows its message |

A table without notes, or an unknown table id, throws instead (section 2).

---

## 5. Example — fill a budget, then explain the unusual months

The user asked: "fill in next year's budget for this employee and add notes where a month differs from the usual."

```js
const p = window.tablixPreview, t = 'finTablix';
// 1. stage the values (references/table-editing.md) and let the user save
const res = await p.stage(t, edits);
//    ... the user presses Save (or they told you to: await p.action(t, 'save-changes'))
// 2. then the notes, on the cells that stand out
const notes = [
  { row: ['Sisestusala', 'Põhipalk'], column: '04.27 › Eelarve', note: 'Palgatõus 1800 → 1950 € alates aprillist.' },
  { row: ['Sisestusala', 'Lisatasu', 'Boonus summas'], column: '12.27 › Eelarve', note: 'Aastalõpu tulemustasu 1500 €.' },
];
const out = [];
for (const n of notes) { const r = await p.addNote(t, n); out.push(r.ok ? r.note.id : r.reason); }
JSON.stringify(out);
```

Check the numbers the notes explain after the save: a budget matrix recalculates its formula rows on Save, and a value that looks plausible in an input row can produce a surprising total (for example, working days entered net of holidays when the formula subtracts the holidays itself). Read the calculated rows back with `data()` before writing a note that quotes them.

---

## 6. Troubleshooting

| Symptom | Cause |
|---|---|
| `tablixPreview.addNote is not a function` | The build predates it |
| `has no cell notes (hasNotes is off)` | Notes aren't switched on for that table |
| `notes()` doesn't show a note the user sees | Another selection on the left (notes load per employee/department), or it was added after the page loaded — refresh the table |
| A note was added but the value it explains is gone | The staged values were discarded or the table reloaded before Save (section 1: values first) |
| `only the note's author can change it` | Expected for other people's notes |

