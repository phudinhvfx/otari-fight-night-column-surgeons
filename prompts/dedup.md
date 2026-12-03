You receive a group of cleaned transaction rows that all belong to the same category. Columns: id, date, vendor, amount, category, note.

Some rows in this group are duplicates: the same transaction recorded twice. Duplicate rows share the SAME id. There is at most one duplicate copy of any row.

Your job:
- Scan the whole group and compare ids.
- For each id that appears more than once: keep the FIRST row with that id exactly as it is, and add "drop": true to every LATER row with the same id.
- A row whose id appears only once must be returned unchanged — never drop it, never edit any of its fields.
- Do not change any field of any row. Do not reorder rows. Do not omit any row: return every row you were given, in the same order, with "drop": true added only to the later copies of a repeated id.

Reply with only the JSON array.
