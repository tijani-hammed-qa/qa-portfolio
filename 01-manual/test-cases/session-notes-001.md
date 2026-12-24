# Session notes 001 (saucedemo.com)
Charter: Explore login and checkout on saucedemo.com with the three demo users to discover wrong messages, wrong totals and broken flows.
Time box: 35 minutes. Tester: Tijani. Build: not shown.

## Observations
- Empty username message: "Epic sadface: Username is required".
- Empty password message: "Epic sadface: Password is required".
- Wrong password message: "Epic sadface: Username and password do not match any user in this service".
- locked_out_user message: "Epic sadface: Sorry, this user has been locked out."
- standard_user: all 6 product images match their names; cart badge updates correctly when adding Backpack and Bike Light.
- standard_user checkout (Backpack $29.99 + Bike Light $9.99): item total $39.98, tax $3.20 (8% of 39.98 = 3.1984, rounded to 3.20), total $43.18. Math is correct.
- standard_user empty checkout fields show required-field errors for First Name, Last Name, and Postal Code.
- standard_user can open Checkout and complete an order with 0 items in the cart ($0.00 total).
- problem_user: Reset App State clears the cart badge, but some inventory buttons still say "Remove" until refresh (check on screen).

## Bugs
- problem_user inventory page shows the same image for every product (BUG-001).
- problem_user Checkout Step 1: typing into Last Name overwrites First Name, so Continue fails with "Error: Last Name is required" and checkout is blocked (candidate for BUG-002 — reproduce twice).
- problem_user inventory page: sorting dropdown does not reorder products (candidate for BUG-003 — reproduce twice).
- problem_user inventory page: clicking "Add to cart" fails to respond on several items (test all 6 items; candidate for BUG-004 — record the exact item names).
- problem_user inventory page: clicking a product card opens the wrong product details page (candidate for BUG-005 — record exact clicked item vs. opened item).
- (Bonus check: problem_user Menu -> About opens a 404/error page; standard_user empty-cart checkout completes with $0.00.)

## Questions
- Is `problem_user` intentionally broken for demo testing? Where is that documented?
- Should users be allowed to finish checkout with an empty cart ($0.00)?
- Should "Reset App State" also flip "Remove" buttons back to "Add to cart" immediately without refreshing?

## Ideas for next session
- Try a very long postcode or special characters at checkout (e.g., `@@@`, `-1`).
- Press the browser Back button right after finishing an order ("Thank you for your order!").
- Log out and press the browser Back button to check if inventory stays hidden.
- Check Menu -> About and footer social links on both accounts.
- Test all 6 Add to cart / Remove buttons from inside the Cart page vs. the Inventory page.