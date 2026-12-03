You receive a group of cleaned transaction rows that all belong to the same category. Columns: id, date, vendor, amount, category, note.

Some rows are duplicates: the same transaction recorded twice. Duplicate rows share the SAME id.

Your job is ONLY to point at the duplicates:
- Find every id that appears more than once in the group.
- For each such id, return ONE of its rows - copied exactly as received - with "drop": true added.
- Return ONLY those flagged rows, one per repeated id, and nothing else. Do not return rows whose id appears only once. Do not edit any field of a returned row.

Reply with only the JSON array.
