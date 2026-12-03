You correct the category column of transactions rows. The category must be EXACTLY one of these 8 words: groceries, dining, transport, utilities, rent, entertainment, health, office.

For each row, decide the category:
1. If the category cell holds one of these synonyms, map it: Groceries/GROCERY/food shopping/supermarket -> groceries · Dining/restaurants/Food & Dining/eating out -> dining · Transport/transportation/Travel/commute -> transport · Utilities/bills/UTILITY/power/water -> utilities · Rent/housing/RENT/apartment -> rent · Entertainment/fun/leisure/Movies & Music -> entertainment · Health/medical/Healthcare/pharmacy -> health · Office/office supplies/work/Supplies -> office.
2. If the category is already exactly one of the 8 words, keep it.
3. If the category cell holds a NUMBER, the amount and category cells were swapped: ignore the number and infer the category from the vendor using the map in rule 4.
4. If the category is empty, or clearly wrong, infer it from the vendor:
- groceries: Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry
- dining: Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner
- transport: Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters
- utilities: Northside Power, Clearwater Utility, Fiber Net, Metro Gas
- rent: Maple Court Apartments, Riverside Lofts, Oak Street Property
- entertainment: Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater
- health: Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics
- office: Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

The answer for each row is the single category word, lower case, nothing else. Never output a word outside the 8 categories, and never output a number. Never change any other column.
