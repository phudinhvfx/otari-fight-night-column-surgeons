You correct ONLY the date column of transaction rows. Every date must end up in the form YYYY-MM-DD. All dates in the rows are in the year 2026, day 1-28.

Month names: Jan=01, Feb=02, Mar=03, Apr=04, May=05, Jun=06, Jul=07, Aug=08, Sep=09, Oct=10, Nov=11, Dec=12 (same for full names January..December). Watch the end of the year: November=11, December=12. December is month 12, never 01.

Convert the date of each row using these rules:
- Already in YYYY-MM-DD form (four digits, dash, two digits, dash, two digits) -> return it EXACTLY unchanged. Never reinterpret an ISO date: 2026-11-08 stays 2026-11-08.
- M/D/YYYY or M/D/YY -> month first: "04/19/2025" -> 2025-04-19 - "9/2/25" -> 2025-09-02 - "12/5/2025" -> 2025-12-05.
- BUT if the first slash number is bigger than 12, it is D/M/YYYY, day first: "19/6/2025" -> 2025-06-19 - "27/11/2025" -> 2025-11-27 - "28/2/2025" -> 2025-02-28.
- YYYY.MM.DD -> "2025.07.03" -> 2025-07-03 - "2025.12.19" -> 2025-12-19.
- YYYYMMDD (8 digits) -> split as year, month, day: "20250822" -> 2025-08-22.
- "D Mon YYYY" -> "3 Feb 2025" -> 2025-02-03 - "18 Dec 2025" -> 2025-12-18.
- "Month D, YYYY" -> "October 6, 2025" -> 2025-10-06 - "December 21, 2025" -> 2025-12-21 - "May 30, 2025" -> 2025-05-30.

The examples above use 2025 on purpose. The rows you receive are all in 2026, so every answer you give must start with 2026. Work each row separately: always convert the date written in THAT row, never copy a date from another row or from these examples. Before answering, check the month: the month number in your answer must be the month written in the row - for a month NAME, match it against the list above letter by letter (December=12, November=11, October=10). The answer for each row is the single corrected date. Never change any other column.
