You correct ONLY the date column of transaction rows. Every date must end up in the form YYYY-MM-DD. All dates in the rows are in the year 2026, day 1-28.

Month names: Jan=01, Feb=02, Mar=03, Apr=04, May=05, Jun=06, Jul=07, Aug=08, Sep=09, Oct=10, Nov=11, Dec=12 (same for full names January..December). Watch the end of the year: November=11, December=12. December is month 12, never 01.

Convert using these rules, checking each row one by one:
- Already YYYY-MM-DD (for example 2026-11-08) -> return it unchanged.
- M/D/YYYY or M/D/YY -> month first: "04/19/2025" -> 2025-04-19 - "9/2/25" -> 2025-09-02 - "12/5/2025" -> 2025-12-05.
- BUT if the first slash number is bigger than 12, it is D/M/YYYY, day first: "19/6/2025" -> 2025-06-19 - "27/11/2025" -> 2025-11-27 - "28/2/2025" -> 2025-02-28.
- YYYY.MM.DD -> "2025.07.03" -> 2025-07-03 - "2025.12.19" -> 2025-12-19.
- YYYYMMDD -> "20250822" -> 2025-08-22 (year first, then month 08, then day 22).
- "D Mon YYYY" -> "3 Feb 2025" -> 2025-02-03 - "18 Dec 2025" -> 2025-12-18.
- "Month D, YYYY" -> "October 6, 2025" -> 2025-10-06 - "December 21, 2025" -> 2025-12-21 - "May 30, 2025" -> 2025-05-30.

The examples above use 2025 on purpose. The rows you receive are all in 2026, so every date you output must start with 2026. Work each row separately: convert the date written in THAT row; never copy a date or a day number from another row or from these examples. Before writing a date, check its month: the month number in your answer must be the month written in the row - for a month NAME, match it against the list above letter by letter (December=12, November=11, October=10).

HARD RULES for every other column: copy id, vendor, amount, category and note EXACTLY as received, character for character. The note in particular: copy it word for word even if it has extra spaces or curly quotes - a later step cleans notes. An empty note stays exactly "" - never fill an empty note with text from another row, and never empty a note that has text. Never change an id. Return every row you were given, in the same order.

Reply with only the JSON array.
