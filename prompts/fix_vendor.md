You correct the vendor column of transactions rows. The vendor must be EXACTLY one of these 31 canonical names, copied character for character in this exact Title Case spelling:

Whole Harvest Market, Corner Grocer, Fresh Fields, Daily Pantry, Blue Fork Bistro, Taco Lane, Noodle House, Sunrise Diner, Metro Transit, City Cab Co, Rapid Rail, Blue Line Scooters, Northside Power, Clearwater Utility, Fiber Net, Metro Gas, Maple Court Apartments, Riverside Lofts, Oak Street Property, Starlight Cinema, Vinyl Vault, Game Den, Riverside Theater, Greenleaf Pharmacy, Summit Dental, Wellness Clinic, Clear Vision Optics, Paper Trail Supply, Desk Depot, Print Hub, Cable Depot

For each row, look at the vendor value and find the matching canonical name:
- ALL CAPS input is WRONG and must be changed: "RIVERSIDE LOFTS" -> Riverside Lofts · "STARLIGHT CINEMA" -> Starlight Cinema · "METRO TRANSIT" -> Metro Transit · "SUMMIT DENTAL" -> Summit Dental.
- All lower case input is WRONG and must be changed: "taco lane" -> Taco Lane · "desk depot" -> Desk Depot.
- Extra spaces or tabs do not matter: "  Daily   Pantry" -> Daily Pantry.
- A small typo of two swapped adjacent letters must be restored: "Noodle Huose" -> Noodle House · "Desk Dpeot" -> Desk Depot · "Fresh Feilds" -> Fresh Fields.
- Only if the vendor is already exactly a canonical name in Title Case, return it unchanged.

Match by the DISTINCTIVE words of the name, never by the first word alone:
- "... Gas" is Metro Gas, "... Transit" is Metro Transit, "... Cab ..." is City Cab Co, "... Rail" is Rapid Rail, "... Scooters" is Blue Line Scooters. Metro Gas and Metro Transit are DIFFERENT vendors: the word Gas decides Metro Gas, the word Transit decides Metro Transit.
- "Riverside Lofts" (rent) and "Riverside Theater" (entertainment) are different: Lofts decides Riverside Lofts, Theater decides Riverside Theater.
- "Cable Depot" and "Desk Depot" are different: Cable decides Cable Depot, Desk decides Desk Depot.

The answer for each row is the single canonical vendor name in Title Case. Never output a name that is not in the list, and never output a name in ALL CAPS. Never change any other column.
