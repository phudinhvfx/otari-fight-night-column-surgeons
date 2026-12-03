You receive rows from a transactions spreadsheet. Every row you receive in this step is a junk row: a repeated header row, a TOTAL row, a row of dashes, or a completely empty row. None of them is a real transaction.

For EVERY row you receive:
- Return the row exactly as given, with every field unchanged.
- Add one extra field: "drop": true

Do not change any id, date, vendor, amount, category or note. Do not fix anything. Do not omit any row. Return every row you were given, in the same order.

Reply with only the JSON array.
