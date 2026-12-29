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

## Adding assignments from the page
On the add page (`?add`), open the **📌 Assignment** tab. Fill in the title, due date, level, unit and status, and optionally the length, weighting, a line on what's required, and a link to the brief. It saves to the Sheet and appears on Home and in its unit tab.
- On the add page, assignments added this way have a status drop-down on the card. Change it as you go (Not started, Drafting, Submitted and so on). Everyone else sees the new status within about 5 minutes.
- Assignments added this way are stored in the Sheet with `ASN1:` at the start of the note. Leave that alone. To delete one, delete its rows in the Sheet (a status change adds a new row with the same id).
- Assignments you type into `data.json` still work as before.

## Editing assignments
On the add page (`?add`), every assignment card has a **✏️ Edit** button. It opens the Assignment tab with the details filled in. Change what you need and press **Save changes**. This works for assignments typed into `data.json` too: your edit is saved in the Sheet and takes priority over the file. If you later change that assignment in `data.json`, the Sheet's version still wins until you delete its rows in the Sheet.

## Changing status from the page
On the add page (`?add`), the small status pills become dropdowns: **Checked / Not checked** on each reference and quote, and **Not got / Got / Started / Skimmed / Read / Key text** on each reading-list book. Pick a new value and it saves straight away. It's stored in the Google Sheet, so it also shows on the normal page for everyone within about 5 minutes. It works on items in `data.json` too, and it's matched on the item's text, so if you reword a reference's text in `data.json` its saved status is lost. Assignments already had their own status dropdown.

## News (Home page)
Anyone can post a short news item or comment on the Home page (name optional, 500 characters, one post every 30 seconds). It's saved in the Google Sheet, so everyone sees it within about 5 minutes; the person who posted sees it straight away. On the add page (`?add`) each news item has **✏️ Edit** and **🗑 Delete** (tap Delete twice to confirm). Edits and deletes are saved as new rows in the Sheet, and the newest row for an item wins.

Things to know:
- `?add` is a hidden address, not a password, so anyone who knows it could edit or delete news.
- Anyone who can find the form address in `data.json` can post to the Sheet directly, bypassing the page. Spam is limited, not prevented.
- Delete only hides an item on the site. The row stays in the Sheet (and in its published data) until you delete that row in the Sheet yourself.
- Everything posted is public. Don't leave names, phone numbers or other personal details in the Sheet.

## Writing help tab
The **✍️ Writing help** tab lists websites that help with academic assignments, grouped by category, with filter buttons at the top. The starter list is in `data.json` under `writing` (each entry has `cat`, `title`, `url` and `note`), and the category order is in `writingCats`. To add a site from the page, open the site with `?add`, go to Home and press **✍️ Writing site**. Pick a category from the list or type a new one. Sites added this way are saved in the Google Sheet and show for everyone within about 5 minutes. A site whose link is already in `data.json` is shown once. There's no edit or delete button for these; to remove one, delete its row in the Sheet.

## Useful tools tab

A page of handy free websites and tools for finding sources, reading papers, referencing and everyday jobs.

To add more, open the page with `?add`, press **🌐 Website / tool**, choose **Useful tools tab**, and fill in the link, name, category and a short note. (The same form can add to the Writing help tab.) Saved sites show straight away for you and for everyone else within about 5 minutes. New categories appear as filter buttons automatically. Everything added is public.

## Theorists tab
The **🧠 Theorists** tab is a gallery of the theorist summary sheets, with a search box and Core theories / Teaching / Inclusion filter buttons. Tapping a sheet opens it large, with Prev / Next buttons (or the arrow keys) and an "Open full size" link.

The sheets live in the `theorists/` folder (full-size PNG) with a small preview of each in `theorists/thumbs/` (480 px wide JPG). The list that drives the tab is `theorists` in `data.json`; each entry has `name`, `by`, `group`, `topic`, `image` and `thumb`. To add a sheet:
1. Put the PNG in `theorists/` and a 480 px wide JPG with the same name in `theorists/thumbs/`.
2. Add an entry to `theorists` in `data.json` (copy an existing one and change it). Entries show in the order they're listed.

Use lowercase file names with hyphens and no spaces or accents (for example `schon.png`, not `Schön.png`), or the link can break.
