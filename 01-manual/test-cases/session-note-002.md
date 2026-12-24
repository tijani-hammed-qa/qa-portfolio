# Session notes 002 (practicesoftwaretesting.com)
Charter: Explore search, filters and sorting on the product list with partial words, empty search and special characters to discover results that do not match what you asked for.
Time box: 35 minutes. Tester: Tijani. Build: not shown.

## Observations
- Partial word search "ham": "ham" showed Hammer items.
- Empty search: did nothing.
- Spaces-only search ("   "): did nothing.
- Special characters ("@#$", "'''"): did nothing.
- Category / Brand filter + Price range slider: Accurate.
- Sort dropdown ("Price (Low - High)", "Price (High - Low)", "Name (A - Z)", "Name (Z - A)"): Accurate.

## Bugs
  - Sort "Price (Low - High)" shows a higher-priced item before a lower-priced item.
  - Page 2 drops the active category filter or sort order.

## Questions
- When a user searches with only spaces ("   "), should it trim spaces and show all products, or ask for a search word?
- Does the search box look inside product descriptions too, or only product names?
- If a user picks a Category filter and then types a Search word, should they work together (AND) or should Search reset the filter?
- What is the maximum character length allowed in the search box?

## Ideas for next session
- Try searching with uppercase vs. lowercase ("HAMMER" vs. "hammer") to confirm case-insensitivity.
- Try pasting a very long word (200+ letters) into the search box to check layout and errors.
- Try searching with a word that has a leading/trailing space (" hammer ").
- Try combining two categories with zero matching products and check how clear the empty-state message is.