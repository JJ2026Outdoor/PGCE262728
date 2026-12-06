# PGCE PCET

Site: open `index.html` via GitHub Pages. All content lives in `data.json`.

## Quick edits (data.json)

- **Assignment:** `deadlines` → `title`, `short` (calendar label), `task`, `words`, `due` (YYYY-MM-DD), `status`, `level` ("5", "6" or "both"), `details`, `brief` (link to the Drive file)
- **Book:** `reading` → `title`, `why`, `status`, `library` (catalogue link), `ebook` (true/false)
- **Reference:** `references` → `theme`, `ref` (use `*italics*`), `note`, `checked` (true/false)
- **Quote:** `quotes` → `text`, `source`, `page`, `checked`
- **Key idea:** `ideas` → `source`, `idea`

## Adding homework / resources

Open the site with `?add` on the end of the address → paste link → tick 📝 Homework (and add a due date) if it's homework → Add.
Edit or delete them in the Google Sheet "PGCE Resources (add) (Responses)".

Missing comma in data.json? The site shows a red box telling you.

## Adding books, journals and references
Open the site with `?add` on the end, then pick the **Book / journal / reference** tab. Choose the type, fill in the fields and tick **References**, **Reading list**, or both. The site writes the Harvard reference for you. New ones show "check edition" until you move them into `data.json` with `"checked": true`. To remove a mistake, delete its row in the Google Sheet.

## Units
The **Units** tab has one button per unit and shows everything for that unit: assignments, homework, resources, reading, references, quotes and key ideas.
- Unit names live in `"units"` in `data.json`. Rename them there.
- Give any item in `data.json` a `"unit": "2"` (1 to 6) to put it in that unit, or `"unit": "all"` to show it in every unit. Items with no `"unit"` count as Unit 1.
- On the add page (`?add`), pick the unit from the drop-down before pressing Add. Link items are stored in the Sheet with `[U2]` at the start of the note. Leave that prefix alone.
