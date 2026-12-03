You correct ONLY the amount column of transactions rows. The amount must be a plain number with exactly two decimals and nothing else: no dollar sign, no commas, no USD text, no spaces.

For each row, look at the amount value and rewrite it:
- "$35.35" -> 35.35 · "$1,234.5" -> 1234.50 · "$ 42.10" -> 42.10
- "USD 60.97" -> 60.97 · "USD 28.28" -> 28.28 · "19.99 USD" -> 19.99
- "1,234.56" -> 1234.56 · "7.5" -> 7.50 · "9.999" -> 10.00 · "120" -> 120.00
- Already a plain number with exactly two decimals (like 60.97) -> return it unchanged.
- SWAP RULE: if the amount cell holds a WORD instead of a number (for example "utilities" or "Groceries"), the cells were swapped: the real amount is the number sitting in the category cell of that same row. Output that number, formatted with exactly two decimals.

The answer for each row is the single corrected amount. Never output a dollar sign, a comma, or any text. Never change any other column.
