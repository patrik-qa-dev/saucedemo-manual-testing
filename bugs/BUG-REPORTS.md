# Bug Reports – Sauce Demo

**64 bugs** found in manual testing on 2026-11-28 — 🔴 Critical 5 · 🟠 High 15 · 🟡 Medium 25 · 🟢 Low 19

## Test environment (applies to every report)

| | |
|---|---|
| Application | Sauce Demo – https://www.saucedemo.com (production demo) |
| Test date | 2026-11-28 |
| Browser | Chromium 156.0.8078.100 (64-bit) |
| OS | Windows 10/11 |
| Viewport | Desktop; 1280×900 for UI measurements |
| Password | `secret_sauce` (public demo password, shown on the login page) |
| Test cases | [`../test-cases/saucedemo-manual-test-cases.xlsx`](../test-cases/saucedemo-manual-test-cases.xlsx) |

**Severity:** 🔴 Critical – blocks the purchase or corrupts data · 🟠 High – a main function is broken · 🟡 Medium – a function works incorrectly, a workaround exists · 🟢 Low – cosmetic or minor

**Status:** all bugs are *Open* (found on 2026-11-28, to be re-tested after the fixes). **User(s)** lists the users the bug was observed with.

## Overview

| ID | Severity | User(s) | Title |
|---|---|---|---|
| [BUG-09](#bug-09) | 🔴 Critical | problem_user | problem_user: checkout is blocked – "Last Name is required" although it was filled in |
| [BUG-27](#bug-27) | 🔴 Critical | error_user | error_user: "Finish" does nothing – the order cannot be completed |
| [BUG-41](#bug-41) | 🔴 Critical | error_user → visual_user | The cart is not cleared on logout – the next user inherits the previous user's cart |
| [BUG-45](#bug-45) | 🔴 Critical | standard_user (the item can also be added with visual_user and performance_glitch_user) | Adding the non-existent product crashes the checkout (blank Overview page) |
| [BUG-58](#bug-58) | 🔴 Critical | standard_user | /inventory-long.html: size variants in the cart crash the checkout (blank Overview) |
| [BUG-04](#bug-04) | 🟠 High | problem_user | problem_user: 3 of 6 "Add to cart" buttons do not react |
| [BUG-05](#bug-05) | 🟠 High | problem_user | problem_user: "Remove" buttons on the Products page do nothing |
| [BUG-06](#bug-06) | 🟠 High | problem_user | problem_user: every product name opens the details page of a different product |
| [BUG-07](#bug-07) | 🟠 High | problem_user | problem_user: Add/Remove on the details page is broken and the non-existent item can be added |
| [BUG-08](#bug-08) | 🟠 High | problem_user | problem_user: Last Name input is written into First Name – only the last typed character remains |
| [BUG-12](#bug-12) | 🟠 High | problem_user | problem_user: every amount on the Checkout Overview is doubled |
| [BUG-14](#bug-14) | 🟠 High | problem_user | problem_user: product images open the details page of a different product |
| [BUG-22](#bug-22) | 🟠 High | error_user | error_user: 3 of 6 "Add to cart" buttons throw an error |
| [BUG-23](#bug-23) | 🟠 High | error_user | error_user: "Remove" throws an error and nothing is removed |
| [BUG-24](#bug-24) | 🟠 High | error_user | error_user: Add/Remove on the product details pages throw errors |
| [BUG-25](#bug-25) | 🟠 High | error_user | error_user: nothing can be typed into the Last Name field |
| [BUG-26](#bug-26) | 🟠 High | error_user | error_user: Last Name validation is skipped – Continue works with an empty Last Name |
| [BUG-46](#bug-46) | 🟠 High | standard_user, visual_user, performance_glitch_user | An empty cart can be ordered |
| [BUG-50](#bug-50) | 🟠 High | all 5 users | The "Your Information" step can be skipped – orders without customer data via direct URL |
| [BUG-57](#bug-57) | 🟠 High | standard_user | /inventory-long.html: added size variants are not shown in the cart |
| [BUG-01](#bug-01) | 🟡 Medium | standard_user | "Reset App State" empties the cart but the product buttons keep showing "Remove" |
| [BUG-03](#bug-03) | 🟡 Medium | problem_user | problem_user: sorting does not work – the dropdown jumps back to "Name (A to Z)" |
| [BUG-11](#bug-11) | 🟡 Medium | problem_user | problem_user: the "About" menu item points to a 404 page |
| [BUG-13](#bug-13) | 🟡 Medium | problem_user | problem_user: the cart is not emptied after the order is finished |
| [BUG-15](#bug-15) | 🟡 Medium | problem_user | problem_user: the hidden page /inventory-long.html has the same defects |
| [BUG-16](#bug-16) | 🟡 Medium | performance_glitch_user | performance_glitch_user: login takes ~5 seconds |
| [BUG-17](#bug-17) | 🟡 Medium | performance_glitch_user | performance_glitch_user: "Back to products" takes ~5 seconds |
| [BUG-18](#bug-18) | 🟡 Medium | performance_glitch_user | performance_glitch_user: "Continue Shopping" takes ~5 seconds |
| [BUG-19](#bug-19) | 🟡 Medium | performance_glitch_user | performance_glitch_user: "Back Home" after the order takes ~5 seconds |
| [BUG-20](#bug-20) | 🟡 Medium | performance_glitch_user | performance_glitch_user: "All Items" and "Cancel" on the Overview take ~5 seconds |
| [BUG-21](#bug-21) | 🟡 Medium | error_user | error_user: every sort option shows the alert "Sorting is broken!" |
| [BUG-28](#bug-28) | 🟡 Medium | error_user | error_user: product descriptions are missing on the details pages |
| [BUG-29](#bug-29) | 🟡 Medium | error_user | error_user: "Generate PDF order" button missing and "Back Home" misplaced on the Complete page |
| [BUG-30](#bug-30) | 🟡 Medium | error_user | error_user: the hidden page /inventory-long.html has the same defects |
| [BUG-31](#bug-31) | 🟡 Medium | visual_user | visual_user: product prices are wrong and change on every render |
| [BUG-33](#bug-33) | 🟡 Medium | visual_user | visual_user: sorting by price looks wrong because the displayed prices differ from the real ones |
| [BUG-34](#bug-34) | 🟡 Medium | visual_user | visual_user: prices on the Products page differ from the prices in the cart |
| [BUG-39](#bug-39) | 🟡 Medium | visual_user | visual_user: the "Checkout" button on the Cart page is moved into the header |
| [BUG-44](#bug-44) | 🟡 Medium | all 5 users | A non-existent product id shows an "ITEM NOT FOUND" page with an active "Add to cart" button |
| [BUG-48](#bug-48) | 🟡 Medium | standard_user, visual_user, performance_glitch_user | Checkout accepts customer data that consists only of spaces |
| [BUG-51](#bug-51) | 🟡 Medium | error_user (app-level route) | The order confirmation page can be opened without an order |
| [BUG-56](#bug-56) | 🟡 Medium | standard_user | /inventory-long.html: size variants open "ITEM NOT FOUND" |
| [BUG-60](#bug-60) | 🟡 Medium | logged out and standard_user | Unknown URLs show a completely blank page instead of a 404 page |
| [BUG-61](#bug-61) | 🟡 Medium | standard_user (app-level) | The session always expires 10 minutes after login, even while the user is active |
| [BUG-62](#bug-62) | 🟡 Medium | standard_user (app-level) | The cart is not cleared when the session expires |
| [BUG-02](#bug-02) | 🟢 Low | problem_user | problem_user: every product shows the same broken image |
| [BUG-10](#bug-10) | 🟢 Low | problem_user | problem_user: broken product images are displayed stretched |
| [BUG-32](#bug-32) | 🟢 Low | visual_user | visual_user: some prices are shown with only one decimal |
| [BUG-35](#bug-35) | 🟢 Low | visual_user | visual_user: Sauce Labs Backpack shows a wrong image |
| [BUG-36](#bug-36) | 🟢 Low | visual_user | visual_user: the cart icon is misplaced on every page |
| [BUG-37](#bug-37) | 🟢 Low | visual_user | visual_user: two product names are right-aligned |
| [BUG-38](#bug-38) | 🟢 Low | visual_user | visual_user: the "Add to cart" button of the 6th product sticks out of its card |
| [BUG-40](#bug-40) | 🟢 Low | visual_user | visual_user: the hidden page /inventory-long.html has the same visual defects |
| [BUG-42](#bug-42) | 🟢 Low | standard_user | Footer: "Terms of Service" and "Privacy Policy" are not links |
| [BUG-43](#bug-43) | 🟢 Low | all 5 users | Accessibility: the pages have no <h1> heading |
| [BUG-47](#bug-47) | 🟢 Low | standard_user | Inconsistent total format on an empty order ("$0" vs "$0.00") |
| [BUG-49](#bug-49) | 🟢 Low | standard_user | Checkout fields have no length limit |
| [BUG-52](#bug-52) | 🟢 Low | standard_user, visual_user, performance_glitch_user | PDF receipt: the file name uses UTC, the receipt shows local time |
| [BUG-53](#bug-53) | 🟢 Low | standard_user | PDF receipt of an order placed via the direct URL has no "Ship to" section |
| [BUG-54](#bug-54) | 🟢 Low | standard_user | A PDF receipt is generated for an empty order |
| [BUG-55](#bug-55) | 🟢 Low | standard_user | /inventory-long.html: "Test.allTheThings() T-Shirt (Red) (L)" is listed twice |
| [BUG-59](#bug-59) | 🟢 Low | standard_user | /inventory-long.html: "Back to products" returns to the normal list |
| [BUG-63](#bug-63) | 🟢 Low | standard_user | Accessibility: keyboard focus is lost after pressing "Add to cart" |
| [BUG-64](#bug-64) | 🟢 Low | login page (before login) | Accessibility: no visible focus indicator on the login fields |

## Reports

<a id="bug-09"></a>
### BUG-09 – problem_user: checkout is blocked – "Last Name is required" although it was filled in

| | |
|---|---|
| **Severity** | 🔴 Critical |
| **Priority** | P1 – fix immediately |
| **User(s)** | problem_user |
| **Component** | Checkout: Your Information |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 13](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r13) – Click on the "Continue" button. |
| **Status** | Open |

**Preconditions**
- Follow BUG-08 up to step 4.

**Steps to reproduce**
1. Click "Continue".

**Expected result**  
The "Checkout: Overview" page opens.

**Actual result**  
The error "Error: Last Name is required" is shown, all fields are marked red, and the user cannot get past this step in any way.

**Impact**  
**No order can be placed with this user** – complete loss of the purchase flow.

**Evidence / notes**  
Video: [`../evidence/cannot_type.mp4`](../evidence/cannot_type.mp4)

[↑ Back to overview](#overview)

---

<a id="bug-27"></a>
### BUG-27 – error_user: "Finish" does nothing – the order cannot be completed

| | |
|---|---|
| **Severity** | 🔴 Critical |
| **Priority** | P1 – fix immediately |
| **User(s)** | error_user |
| **Component** | Checkout: Overview › Finish |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 45](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r45) – Click on the "Finish" button. |
| **Status** | Open |

**Preconditions**
- Follow BUG-26 (the Overview page is open).

**Steps to reproduce**
1. Click "Finish".

**Expected result**  
The "Checkout: Complete!" page opens with "Thank you for your order!".

**Actual result**  
Nothing happens, the user stays on the Overview page.

**Console**  
`Uncaught TypeError: wa.cesetRart is not a function`

**Impact**  
**No order can be placed with this user.**

[↑ Back to overview](#overview)

---

<a id="bug-41"></a>
### BUG-41 – The cart is not cleared on logout – the next user inherits the previous user's cart

| | |
|---|---|
| **Severity** | 🔴 Critical |
| **Priority** | P1 – fix immediately |
| **User(s)** | error_user → visual_user |
| **Component** | Logout / Cart storage |
| **Test case** | 6 Special Users › Verify that carts are separated between users |
| **Test step** | [6 Special Users › row 74](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r74) – Log in as "visual_user" and check the cart. |
| **Status** | Open |

**Preconditions**
- Two users log in one after the other in the same browser.

**Steps to reproduce**
1. Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
2. Add 3 products to the cart.
3. Log out via the side menu without ordering.
4. Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).
5. Check the cart badge and open the cart.

**Expected result**  
The cart of visual_user is empty.

**Actual result**  
The cart contains the 3 products of error_user (badge **3**). The cart is stored in `localStorage` without a user binding.

**Impact**  
**Data leak between users** on shared devices; wrong orders.

[↑ Back to overview](#overview)

---

<a id="bug-45"></a>
### BUG-45 – Adding the non-existent product crashes the checkout (blank Overview page)

| | |
|---|---|
| **Severity** | 🔴 Critical |
| **Priority** | P1 – fix immediately |
| **User(s)** | standard_user (the item can also be added with visual_user and performance_glitch_user) |
| **Component** | Cart / Checkout: Overview |
| **Test case** | 7 Edge Cases › Verify a non-existent product |
| **Test step** | [7 Edge Cases › row 19](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r19) – Click on "Add to cart", open the cart and continue to the Overview. |
| **Status** | Open |

**Preconditions**
- Follow BUG-44.

**Steps to reproduce**
1. Click "Add to cart" on the "ITEM NOT FOUND" page.
2. Open the cart.
3. Click "Checkout", enter `John` / `Tester` / `1051`, click "Continue".

**Expected result**  
The non-existent product cannot be added; the checkout works.

**Actual result**  
The badge shows **1** but the cart page is empty; the Checkout Overview renders a **completely blank page**.

**Console**  
`TypeError: Cannot read properties of undefined (reading 'price')`

**Impact**  
**The checkout crashes** and the user cannot continue without clearing the browser storage.

[↑ Back to overview](#overview)

---

<a id="bug-58"></a>
### BUG-58 – /inventory-long.html: size variants in the cart crash the checkout (blank Overview)

| | |
|---|---|
| **Severity** | 🔴 Critical |
| **Priority** | P1 – fix immediately |
| **User(s)** | standard_user |
| **Component** | /inventory-long.html › Checkout: Overview |
| **Test case** | 7 Edge Cases › Verify the hidden page /inventory-long.html (not linked anywhere, found in the app code) |
| **Test step** | [7 Edge Cases › row 40](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r40) – Continue to the Checkout Overview. |
| **Status** | Open |

**Preconditions**
- Follow BUG-57.

**Steps to reproduce**
1. Click "Checkout", enter `John` / `Tester` / `1051`, click "Continue".

**Expected result**  
The Overview lists the variants with the correct totals.

**Actual result**  
The Overview page is **completely blank**.

**Impact**  
**The checkout crashes** for every variant order.

[↑ Back to overview](#overview)

---

<a id="bug-04"></a>
### BUG-04 – problem_user: 3 of 6 "Add to cart" buttons do not react

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Products page › Add to cart |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 8](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r8) – Click on the "Add to cart" button of every product. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Click "Add to cart" on all 6 products one by one.
2. Check the cart badge and the button texts.

**Expected result**  
The badge shows **6** and every button shows "Remove".

**Actual result**  
Only Backpack, Bike Light and Onesie are added (badge **3**). The buttons of Bolt T-Shirt, Fleece Jacket and Test.allTheThings() T-Shirt (Red) do not react at all.

**Impact**  
Half of the catalogue cannot be bought.

[↑ Back to overview](#overview)

---

<a id="bug-05"></a>
### BUG-05 – problem_user: "Remove" buttons on the Products page do nothing

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Products page › Remove |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 9](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r9) – Click on the "Remove" button of the added products. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- Backpack, Bike Light and Onesie are in the cart (badge 3).

**Steps to reproduce**
1. Click "Remove" on Backpack, Bike Light and Onesie.
2. Check the badge and the buttons.

**Expected result**  
The products are removed, the badge disappears and the buttons show "Add to cart" again.

**Actual result**  
Nothing happens: the badge stays **3** and the buttons keep showing "Remove".

**Impact**  
Products cannot be removed from the Products page.

[↑ Back to overview](#overview)

---

<a id="bug-06"></a>
### BUG-06 – problem_user: every product name opens the details page of a different product

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Products page › Product links / Product details |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 10](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r10) – Click on the name of every product one by one. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Click on the name "Sauce Labs Backpack".
2. Note the product shown on the details page and its URL, then click "Back to products".
3. Repeat for the other 5 products.

**Expected result**  
Every link opens the details page of the clicked product.

**Actual result**  
Every link opens the next product id: Backpack → Fleece Jacket (`id=5`), Bike Light → Bolt T-Shirt (`id=1`), Bolt T-Shirt → Onesie (`id=2`), Fleece Jacket → **"ITEM NOT FOUND"** (`id=6`, price `$√-1`), Onesie → Red T-Shirt (`id=3`), Red T-Shirt → Backpack (`id=4`).

**Impact**  
Users see and may buy the wrong product; one link leads to an error page.

[↑ Back to overview](#overview)

---

<a id="bug-07"></a>
### BUG-07 – problem_user: Add/Remove on the details page is broken and the non-existent item can be added

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Product details page |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 11](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r11) – On the details pages click on "Add to cart", then on "Remove". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Open each product details page (via the product links).
2. Click "Add to cart", check the badge, then click "Remove" and check the badge again.

**Expected result**  
The product is added (badge +1) and removed (badge −1) on every details page; non-existent products cannot be added.

**Actual result**  
Fleece Jacket and Bolt T-Shirt cannot be added; "Remove" does not work on any page; the **"ITEM NOT FOUND"** page (`id=6`) has a working "Add to cart" button and increases the badge.

**Impact**  
Cart state becomes inconsistent; a non-existent product ends up in the cart.

[↑ Back to overview](#overview)

---

<a id="bug-08"></a>
### BUG-08 – problem_user: Last Name input is written into First Name – only the last typed character remains

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Checkout: Your Information |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 12](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r12) – Go to checkout and type "John", "Tester", "1051" in the fields. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- At least one product is in the cart.

**Steps to reproduce**
1. Open the cart and click "Checkout".
2. Click into "First Name" and type `John`.
3. Click into "Last Name" and type `Tester`.
4. Click into "Zip/Postal Code" and type `1051`.
5. Check the values of the three fields.

**Expected result**  
First Name = `John`, Last Name = `Tester`, Zip/Postal Code = `1051`.

**Actual result**  
Every character typed into **Last Name** replaces the content of **First Name**, so First Name contains only `r` (the last character of "Tester") and Last Name stays empty. The Zip/Postal Code field works.

**Impact**  
The checkout cannot be completed (see BUG-09).

**Evidence / notes**  
Video: [`../evidence/cannot_type.mp4`](../evidence/cannot_type.mp4)

[↑ Back to overview](#overview)

---

<a id="bug-12"></a>
### BUG-12 – problem_user: every amount on the Checkout Overview is doubled

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Checkout: Overview |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 16](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r16) – With Backpack and Bike Light in the cart open checkout-step-two.html directly. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- Backpack ($29.99) and Bike Light ($9.99) are in the cart.

**Steps to reproduce**
1. Open https://www.saucedemo.com/checkout-step-two.html directly (the normal way is blocked by BUG-09).
2. Check Item total, Tax and Total.

**Expected result**  
Item total $39.98, Tax $3.20, Total $43.18 (the same as for every other user with this cart).

**Actual result**  
Item total **$79.96**, Tax **$6.40**, Total **$86.36** – every amount is exactly twice the correct value, although the item list shows only the 2 products.

**Impact**  
The customer would be charged double.

**Evidence / notes**  
Verified with the same cart for standard_user, error_user, visual_user and performance_glitch_user: correct totals.

[↑ Back to overview](#overview)

---

<a id="bug-14"></a>
### BUG-14 – problem_user: product images open the details page of a different product

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | problem_user |
| **Component** | Products page › Image links |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 18](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r18) – Click on the product IMAGES (not the names) one by one. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Click on the **image** (not the name) of every product one by one and note which details page opens.

**Expected result**  
Every image opens the details page of its own product.

**Actual result**  
Same shift as for the names (BUG-06): Backpack → Fleece Jacket, Bike Light → Bolt T-Shirt, Bolt T-Shirt → Onesie, Fleece Jacket → **"ITEM NOT FOUND"**, Onesie → Red T-Shirt, Red T-Shirt → Backpack.

**Impact**  
Every way into the details page is broken for this user.

[↑ Back to overview](#overview)

---

<a id="bug-22"></a>
### BUG-22 – error_user: 3 of 6 "Add to cart" buttons throw an error

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | error_user |
| **Component** | Products page › Add to cart |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 39](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r39) – Click on the "Add to cart" button of every product. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Click "Add to cart" on all 6 products.
2. Check the badge and open the browser console.

**Expected result**  
Badge 6, every button shows "Remove".

**Actual result**  
Only Backpack, Bike Light and Onesie are added (badge **3**).

**Console**  
`Uncaught Error: Failed to add item to the cart.` (3×)

**Impact**  
Half of the catalogue cannot be bought.

[↑ Back to overview](#overview)

---

<a id="bug-23"></a>
### BUG-23 – error_user: "Remove" throws an error and nothing is removed

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | error_user |
| **Component** | Products page › Remove |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 40](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r40) – Click on the "Remove" button of the added products. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
- Backpack, Bike Light and Onesie are in the cart.

**Steps to reproduce**
1. Click "Remove" on the added products.

**Expected result**  
The products are removed, the badge disappears.

**Actual result**  
Nothing happens, the badge stays **3**.

**Console**  
`Uncaught Error: Failed to remove item from cart.` (3×)

**Impact**  
Products cannot be removed.

[↑ Back to overview](#overview)

---

<a id="bug-24"></a>
### BUG-24 – error_user: Add/Remove on the product details pages throw errors

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | error_user |
| **Component** | Product details page |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 42](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r42) – On the details pages click on "Add to cart", then on "Remove". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Open each product details page.
2. Click "Add to cart", then "Remove".

**Expected result**  
Add and Remove work on every page.

**Actual result**  
Bolt T-Shirt, Fleece Jacket and Red T-Shirt cannot be added; "Remove" never works.

**Console**  
`Failed to add item to the cart.` / `Failed to remove item from cart.`

**Impact**  
Same defect as BUG-22/24 on a second screen.

[↑ Back to overview](#overview)

---

<a id="bug-25"></a>
### BUG-25 – error_user: nothing can be typed into the Last Name field

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | error_user |
| **Component** | Checkout: Your Information |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 43](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r43) – Go to checkout and type "John", "Tester", "1051" in the fields. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
- At least one product is in the cart.

**Steps to reproduce**
1. Open the cart and click "Checkout".
2. Type `John` into First Name, `Tester` into Last Name and `1051` into Zip/Postal Code.

**Expected result**  
All three fields contain the typed values.

**Actual result**  
Last Name stays empty, every key press is rejected.

**Console**  
`TypeError: Cannot read properties of undefined (reading 'value')` on every key press.

**Impact**  
Required customer data cannot be entered.

[↑ Back to overview](#overview)

---

<a id="bug-26"></a>
### BUG-26 – error_user: Last Name validation is skipped – Continue works with an empty Last Name

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | error_user |
| **Component** | Checkout: Your Information › Validation |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 44](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r44) – Click on the "Continue" button with an empty Last Name. |
| **Status** | Open |

**Preconditions**
- Follow BUG-25 (Last Name is empty).

**Steps to reproduce**
1. Click "Continue".

**Expected result**  
The error "Error: Last Name is required" is shown and the user stays on the page.

**Actual result**  
No error – the Overview page opens with an empty Last Name.

**Impact**  
An order can be created with incomplete customer data.

[↑ Back to overview](#overview)

---

<a id="bug-46"></a>
### BUG-46 – An empty cart can be ordered

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | standard_user, visual_user, performance_glitch_user |
| **Component** | Cart / Checkout |
| **Test case** | 7 Edge Cases › Verify checkout edge cases |
| **Test step** | [7 Edge Cases › row 21](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r21) – With an empty cart click on "Checkout" and complete the order. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Open the cart and click "Checkout".
2. Enter `John` / `Tester` / `1051` and click "Continue".
3. Click "Finish".

**Expected result**  
The "Checkout" button is disabled or an error says the cart is empty.

**Actual result**  
The order is completed with a **$0.00** total and "Thank you for your order!"; a PDF receipt can even be generated.

**Impact**  
Empty orders reach the order system.

[↑ Back to overview](#overview)

---

<a id="bug-50"></a>
### BUG-50 – The "Your Information" step can be skipped – orders without customer data via direct URL

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | all 5 users |
| **Component** | Checkout flow |
| **Test case** | 7 Edge Cases › Verify direct URL access to the checkout steps |
| **Test step** | [7 Edge Cases › row 28](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r28) – With products in the cart open checkout-step-two.html directly, without entering customer data. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- Backpack and Bike Light are in the cart.

**Steps to reproduce**
1. Without clicking "Checkout", type https://www.saucedemo.com/checkout-step-two.html into the address bar and press Enter.
2. Click "Finish".

**Expected result**  
The user is redirected to "Checkout: Your Information" because no customer data was entered.

**Actual result**  
The Overview page opens and the order is completed ("Thank you for your order!") **without first name, last name and postal code**. The Overview page opens this way with all 5 users.

**Impact**  
Orders without shipping data; the checkout steps are not enforced.

**Evidence / notes**  
The PDF receipt of such an order has no "Ship to" section (BUG-53).

[↑ Back to overview](#overview)

---

<a id="bug-57"></a>
### BUG-57 – /inventory-long.html: added size variants are not shown in the cart

| | |
|---|---|
| **Severity** | 🟠 High |
| **Priority** | P1 – fix before release |
| **User(s)** | standard_user |
| **Component** | /inventory-long.html › Cart |
| **Test case** | 7 Edge Cases › Verify the hidden page /inventory-long.html (not linked anywhere, found in the app code) |
| **Test step** | [7 Edge Cases › row 39](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r39) – Add size variants to the cart and open the cart. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Click "Add to cart" on "Sauce Labs Bolt T-Shirt (S)", "(XL)" and "Test.allTheThings() T-Shirt (Red) (L)".
3. Open the cart.

**Expected result**  
The 3 variants are listed in the cart.

**Actual result**  
The badge shows **3** but the cart page is empty (ids 21, 19, 13 are unknown to the cart).

**Impact**  
Products disappear from the cart.

[↑ Back to overview](#overview)

---

<a id="bug-01"></a>
### BUG-01 – "Reset App State" empties the cart but the product buttons keep showing "Remove"

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | standard_user |
| **Component** | Side menu › Reset App State / Products page |
| **Test case** | 5 Logout › Verify Reset App State |
| **Test step** | [5 Logout › row 11](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s7-r11) – Check the "Sauce Labs Backpack" button. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- The cart is empty.

**Steps to reproduce**
1. On the Products page click "Add to cart" on "Sauce Labs Backpack".
2. Check that the cart badge shows **1** and the button shows "Remove".
3. Open the side menu (☰) and click "Reset App State".
4. Close the menu and look at the cart badge and the Backpack button.

**Expected result**  
The cart is emptied, the badge disappears and the Backpack button changes back to "Add to cart".

**Actual result**  
The badge disappears and the cart is empty, but the Backpack button still shows "Remove". Clicking it does not add the product (it toggles to "Add to cart"), so the UI is out of sync with the cart until the page is reloaded.

**Impact**  
The user sees a product as "in the cart" although the cart is empty, which leads to confusion and wrong orders.

[↑ Back to overview](#overview)

---

<a id="bug-03"></a>
### BUG-03 – problem_user: sorting does not work – the dropdown jumps back to "Name (A to Z)"

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | problem_user |
| **Component** | Products page › Sort dropdown |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 7](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r7) – Select each sort option: "Name (Z to A)", "Price (low to high)", "Price (high to low)". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open the sort dropdown and select "Name (Z to A)".
2. Repeat with "Price (low to high)" and "Price (high to low)".
3. Check the order of the products and the selected option after each change.

**Expected result**  
The products are re-ordered according to the selected option and the dropdown shows the selected option.

**Actual result**  
Nothing happens for any option: the dropdown immediately jumps back to "Name (A to Z)" and the list keeps the default order.

**Impact**  
Users cannot sort the catalogue.

[↑ Back to overview](#overview)

---

<a id="bug-11"></a>
### BUG-11 – problem_user: the "About" menu item points to a 404 page

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | problem_user |
| **Component** | Side menu › About |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 15](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r15) – Check the "About" menu item. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open the side menu (☰).
2. Check the link target of "About" (hover or click).

**Expected result**  
It points to https://saucelabs.com/ (as for every other user).

**Actual result**  
It points to https://saucelabs.com/error/404.

**Impact**  
Broken navigation to the company site.

[↑ Back to overview](#overview)

---

<a id="bug-13"></a>
### BUG-13 – problem_user: the cart is not emptied after the order is finished

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | problem_user |
| **Component** | Checkout: Complete |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 17](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r17) – Click on "Finish" and check the cart. |
| **Status** | Open |

**Preconditions**
- Follow BUG-12.

**Steps to reproduce**
1. Click "Finish".
2. Check the cart badge on the "Checkout: Complete!" page.

**Expected result**  
The cart is emptied (no badge).

**Actual result**  
The cart still contains the 2 products (badge **2**).

**Impact**  
The same products can be ordered again by mistake.

[↑ Back to overview](#overview)

---

<a id="bug-15"></a>
### BUG-15 – problem_user: the hidden page /inventory-long.html has the same defects

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | problem_user |
| **Component** | /inventory-long.html |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 19](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r19) – Open the hidden page /inventory-long.html. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Check the images, sort the list, click every "Add to cart" button.

**Expected result**  
The 22 products work like for standard_user.

**Actual result**  
All 22 images are broken, sorting does nothing, and only **11 of 22** "Add to cart" buttons react.

**Impact**  
The defects are not limited to the main Products page.

[↑ Back to overview](#overview)

---

<a id="bug-16"></a>
### BUG-16 – performance_glitch_user: login takes ~5 seconds

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | performance_glitch_user |
| **Component** | Login |
| **Test case** | 6 Special Users › Verify the application with performance_glitch_user |
| **Test step** | [6 Special Users › row 22](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r22) – Log in as "performance_glitch_user". |
| **Status** | Open |

**Preconditions**
- Open https://www.saucedemo.com, enter `performance_glitch_user` / `secret_sauce`.

**Steps to reproduce**
1. Click "Login" and measure the time until the Products page with 6 products is displayed.

**Expected result**  
The Products page appears within 2 seconds (standard_user: ~0.03 s).

**Actual result**  
The Products page appears after **5.0 s (5005 ms)**. There is no loading indicator in the meantime.

**Impact**  
Users may think the login failed and click again.

[↑ Back to overview](#overview)

---

<a id="bug-17"></a>
### BUG-17 – performance_glitch_user: "Back to products" takes ~5 seconds

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | performance_glitch_user |
| **Component** | Product details › Back to products |
| **Test case** | 6 Special Users › Verify the application with performance_glitch_user |
| **Test step** | [6 Special Users › row 25](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r25) – Open a product, then click on "Back to products". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `performance_glitch_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open any product details page.
2. Click "Back to products" and measure until the Products page is displayed.

**Expected result**  
Within 2 seconds.

**Actual result**  
**~5.0 s** (5002–5005 ms, measured for all 6 products).

**Impact**  
Slow navigation on the most used route.

[↑ Back to overview](#overview)

---

<a id="bug-18"></a>
### BUG-18 – performance_glitch_user: "Continue Shopping" takes ~5 seconds

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | performance_glitch_user |
| **Component** | Cart › Continue Shopping |
| **Test case** | 6 Special Users › Verify the application with performance_glitch_user |
| **Test step** | [6 Special Users › row 26](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r26) – Open the cart and click on "Continue Shopping". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `performance_glitch_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open the cart.
2. Click "Continue Shopping" and measure until the Products page is displayed.

**Expected result**  
Within 2 seconds.

**Actual result**  
**~5.0 s** (5003 ms).

**Impact**  
Slow navigation.

[↑ Back to overview](#overview)

---

<a id="bug-19"></a>
### BUG-19 – performance_glitch_user: "Back Home" after the order takes ~5 seconds

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | performance_glitch_user |
| **Component** | Checkout: Complete › Back Home |
| **Test case** | 6 Special Users › Verify the application with performance_glitch_user |
| **Test step** | [6 Special Users › row 28](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r28) – Click on the "Back Home" button. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `performance_glitch_user` (password `secret_sauce`).
- An order has been completed.

**Steps to reproduce**
1. On "Checkout: Complete!" click "Back Home" and measure until the Products page is displayed.

**Expected result**  
Within 2 seconds.

**Actual result**  
**~5.0 s** (5002 ms).

**Impact**  
Slow navigation.

[↑ Back to overview](#overview)

---

<a id="bug-20"></a>
### BUG-20 – performance_glitch_user: "All Items" and "Cancel" on the Overview take ~5 seconds

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | performance_glitch_user |
| **Component** | Side menu › All Items / Checkout: Overview › Cancel |
| **Test case** | 6 Special Users › Verify the application with performance_glitch_user |
| **Test step** | [6 Special Users › row 29](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r29) – Click on "All Items" in the menu and on "Cancel" on the Overview page. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `performance_glitch_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open the side menu and click "All Items" – measure.
2. Go to the Checkout Overview and click "Cancel" – measure.

**Expected result**  
Within 2 seconds.

**Actual result**  
**5008 ms** and **5007 ms**.

**Impact**  
Every route to the Products page is slow (root cause: the Products page itself).

[↑ Back to overview](#overview)

---

<a id="bug-21"></a>
### BUG-21 – error_user: every sort option shows the alert "Sorting is broken!"

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | error_user |
| **Component** | Products page › Sort dropdown |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 38](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r38) – Select each of the 4 sort options. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).

**Steps to reproduce**
1. Select each of the 4 sort options, including the already selected "Name (A to Z)".

**Expected result**  
The list is sorted, no error.

**Actual result**  
A browser alert "Sorting is broken! This error has been reported to Backtrace." appears every time and the order does not change.

**Impact**  
Sorting is unusable; the alert blocks the page.

[↑ Back to overview](#overview)

---

<a id="bug-28"></a>
### BUG-28 – error_user: product descriptions are missing on the details pages

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | error_user |
| **Component** | Product details page |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 46](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r46) – Check the product descriptions on the details pages. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open the details page of any product (all 6 checked).

**Expected result**  
The product description is shown under the name (as for standard_user).

**Actual result**  
The description is missing; name, price, image and button are shown.

**Console**  
`Error: This component failed to render!`

**Impact**  
Users cannot read the product information.

[↑ Back to overview](#overview)

---

<a id="bug-29"></a>
### BUG-29 – error_user: "Generate PDF order" button missing and "Back Home" misplaced on the Complete page

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | error_user |
| **Component** | Checkout: Complete |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 47](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r47) – Open the Complete page (directly, because Finish does not work) and compare it with standard_user. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).
- Because Finish does not work (BUG-27), open https://www.saucedemo.com/checkout-complete.html directly.

**Steps to reproduce**
1. Compare the page with the Complete page of standard_user.

**Expected result**  
"Generate PDF order" and "Back Home" buttons as for standard_user.

**Actual result**  
The "Generate PDF order" button is missing; "Back Home" is smaller (32 px instead of 54 px high) and moved to a different position.

**Impact**  
No receipt can be downloaded.

**Evidence / notes**  
Found with the automatic baseline comparison.

[↑ Back to overview](#overview)

---

<a id="bug-30"></a>
### BUG-30 – error_user: the hidden page /inventory-long.html has the same defects

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | error_user |
| **Component** | /inventory-long.html |
| **Test case** | 6 Special Users › Verify the application with error_user |
| **Test step** | [6 Special Users › row 49](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r49) – Open the hidden page /inventory-long.html. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Sort the list and click every "Add to cart" button.

**Expected result**  
Works like for standard_user.

**Actual result**  
Sorting shows the "Sorting is broken!" alert; only **11 of 22** buttons work.

**Console**  
11 × `Failed to add item to the cart.`

**Impact**  
The defects affect every product list.

[↑ Back to overview](#overview)

---

<a id="bug-31"></a>
### BUG-31 – visual_user: product prices are wrong and change on every render

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | visual_user |
| **Component** | Products page › Prices |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 55](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r55) – Check the product prices, reload the page and change the sorting. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Note the price of "Sauce Labs Backpack".
2. Reload the page and note the price again.
3. Change the sorting and note the price again.

**Expected result**  
The price is always $29.99 (as for standard_user).

**Actual result**  
The price is different every time: $47.64 → $57.04 → $3.61 → $20.45. All 6 prices are random.

**Impact**  
Customers see wrong prices – misleading information.

**Evidence / notes**  
Screenshot: [`../evidence/visual_user-products-page.jpg`](../evidence/visual_user-products-page.jpg)

[↑ Back to overview](#overview)

---

<a id="bug-33"></a>
### BUG-33 – visual_user: sorting by price looks wrong because the displayed prices differ from the real ones

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | visual_user |
| **Component** | Products page › Sort by price |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 57](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r57) – Select "Price (low to high)" and check the displayed prices. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Select "Price (low to high)".
2. Read the displayed prices from top to bottom.

**Expected result**  
The displayed prices are in ascending order.

**Actual result**  
The list is sorted by the hidden real prices (Onesie first), so the displayed prices look unsorted (e.g. first item $35.47).

**Impact**  
Users cannot trust the sorting.

[↑ Back to overview](#overview)

---

<a id="bug-34"></a>
### BUG-34 – visual_user: prices on the Products page differ from the prices in the cart

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | visual_user |
| **Component** | Products page vs. Cart |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 59](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r59) – Open the cart and compare the prices with the Products page. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Note the displayed price of Backpack on the Products page.
2. Add it to the cart and open the cart.

**Expected result**  
The same price on both pages.

**Actual result**  
Products page: e.g. **$57.04**, cart: **$29.99**. The cart, the Overview and the PDF use the real price.

**Impact**  
Price mismatch between pages – customers may feel deceived.

[↑ Back to overview](#overview)

---

<a id="bug-39"></a>
### BUG-39 – visual_user: the "Checkout" button on the Cart page is moved into the header

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | visual_user |
| **Component** | Cart › Checkout button |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 65](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r65) – Check the position of the "Checkout" button on the Cart page. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).
- At least one product is in the cart.

**Steps to reproduce**
1. Open the cart.
2. Check the position of the "Checkout" button.

**Expected result**  
Below the cart list, on the right (y≈604).

**Actual result**  
At the very top of the page (y = 0), overlapping the header.

**Impact**  
The main call-to-action is hard to find.

**Evidence / notes**  
Found with the automatic baseline comparison.

[↑ Back to overview](#overview)

---

<a id="bug-44"></a>
### BUG-44 – A non-existent product id shows an "ITEM NOT FOUND" page with an active "Add to cart" button

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | all 5 users |
| **Component** | Product details page |
| **Test case** | 7 Edge Cases › Verify a non-existent product |
| **Test step** | [7 Edge Cases › row 18](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r18) – Open https://www.saucedemo.com/inventory-item.html?id=99 |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-item.html?id=99

**Expected result**  
An error / not-found page without purchase options.

**Actual result**  
A product page "ITEM NOT FOUND" with a placeholder text, the price **"$√-1"** and an active "Add to cart" button.

**Impact**  
Leads directly to BUG-45.

[↑ Back to overview](#overview)

---

<a id="bug-48"></a>
### BUG-48 – Checkout accepts customer data that consists only of spaces

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | standard_user, visual_user, performance_glitch_user |
| **Component** | Checkout: Your Information › Validation |
| **Test case** | 7 Edge Cases › Verify checkout edge cases |
| **Test step** | [7 Edge Cases › row 23](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r23) – Enter only spaces in First Name, Last Name and Zip/Postal Code, then click on "Continue". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- At least one product is in the cart.

**Steps to reproduce**
1. Open the cart, click "Checkout".
2. Enter three spaces into First Name, Last Name and Zip/Postal Code.
3. Click "Continue".

**Expected result**  
An error message (e.g. "First Name is required").

**Actual result**  
No error, the Overview page opens.

**Impact**  
Orders without real customer data.

[↑ Back to overview](#overview)

---

<a id="bug-51"></a>
### BUG-51 – The order confirmation page can be opened without an order

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | error_user (app-level route) |
| **Component** | Checkout: Complete |
| **Test case** | 7 Edge Cases › Verify direct URL access to the checkout steps |
| **Test step** | [7 Edge Cases › row 29](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r29) – Open checkout-complete.html directly. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `error_user` (password `secret_sauce`).

**Steps to reproduce**
1. Type https://www.saucedemo.com/checkout-complete.html into the address bar and press Enter.

**Expected result**  
Redirect to the cart or the Products page.

**Actual result**  
"Checkout: Complete!" with "Thank you for your order!" is shown although no order was placed.

**Impact**  
Misleading confirmation.

[↑ Back to overview](#overview)

---

<a id="bug-56"></a>
### BUG-56 – /inventory-long.html: size variants open "ITEM NOT FOUND"

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | standard_user |
| **Component** | /inventory-long.html › Product links |
| **Test case** | 7 Edge Cases › Verify the hidden page /inventory-long.html (not linked anywhere, found in the app code) |
| **Test step** | [7 Edge Cases › row 38](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r38) – Click on the name of a size variant, e.g. "Sauce Labs Fleece Jacket (M)". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Click on "Sauce Labs Fleece Jacket (M)".

**Expected result**  
The details page of the variant opens.

**Actual result**  
"ITEM NOT FOUND" (`id=7`, price `$√-1`) opens.

**Impact**  
Variants have no details page.

[↑ Back to overview](#overview)

---

<a id="bug-60"></a>
### BUG-60 – Unknown URLs show a completely blank page instead of a 404 page

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | logged out and standard_user |
| **Component** | Routing / error handling |
| **Test case** | 7 Edge Cases › Verify navigation, session and keyboard handling |
| **Test step** | [7 Edge Cases › row 43](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r43) – Open an unknown URL, e.g. https://www.saucedemo.com/valami-nem-letezo-oldal |
| **Status** | Open |

**Preconditions**
- Any state.

**Steps to reproduce**
1. Open https://www.saucedemo.com/valami-nem-letezo-oldal

**Expected result**  
A 404 page with a link back to the shop.

**Actual result**  
A completely blank white page, no text, no navigation.

**Impact**  
Users are stuck and must edit the URL manually.

[↑ Back to overview](#overview)

---

<a id="bug-61"></a>
### BUG-61 – The session always expires 10 minutes after login, even while the user is active

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | standard_user (app-level) |
| **Component** | Session handling |
| **Test case** | 7 Edge Cases › Verify navigation, session and keyboard handling |
| **Test step** | [7 Edge Cases › row 46](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r46) – Check the expiry of the session cookie while using the site. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Check the expiry of the `session-username` cookie right after login.
2. Keep using the site (navigate, add products) and check the expiry again.

**Expected result**  
The session is extended while the user is active (sliding expiry).

**Actual result**  
The expiry stays fixed at login time + 10 minutes; the user is logged out mid-shopping.

**Impact**  
Active users lose their session during checkout.

[↑ Back to overview](#overview)

---

<a id="bug-62"></a>
### BUG-62 – The cart is not cleared when the session expires

| | |
|---|---|
| **Severity** | 🟡 Medium |
| **Priority** | P2 – fix in the next sprint |
| **User(s)** | standard_user (app-level) |
| **Component** | Session handling / Cart storage |
| **Test case** | 7 Edge Cases › Verify navigation, session and keyboard handling |
| **Test step** | [7 Edge Cases › row 48](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r48) – After the session expired, check the cart. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- A product is in the cart.

**Steps to reproduce**
1. Let the session expire (or delete the `session-username` cookie).
2. Click any link – the login page is shown.
3. Log in with another user.

**Expected result**  
The cart is cleared together with the session.

**Actual result**  
The cart stays in `localStorage` and is inherited by the next user (see BUG-41).

**Impact**  
Data leak between users.

[↑ Back to overview](#overview)

---

<a id="bug-02"></a>
### BUG-02 – problem_user: every product shows the same broken image

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | problem_user |
| **Component** | Products page |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 6](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r6) – Check the product images. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).

**Steps to reproduce**
1. Look at the product images on the Products page.

**Expected result**  
Every product shows its own image (Backpack, Bike Light, Bolt T-Shirt, Fleece Jacket, Onesie, Red T-Shirt).

**Actual result**  
All 6 products show the same placeholder image `sl-404.jpg` (a dog photo).

**Console**  
`Failed to load resource: 404` for the product images.

**Impact**  
Users cannot recognise the products visually.

[↑ Back to overview](#overview)

---

<a id="bug-10"></a>
### BUG-10 – problem_user: broken product images are displayed stretched

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | problem_user |
| **Component** | Products page (UI) |
| **Test case** | 6 Special Users › Verify the application with problem_user |
| **Test step** | [6 Special Users › row 14](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r14) – Compare every page with the standard_user baseline (positions, sizes, colours, texts, images). |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `problem_user` (password `secret_sauce`).
- Viewport 1280×900.

**Steps to reproduce**
1. Compare the product image size on the Products page with standard_user.

**Expected result**  
The image box has the same size as for standard_user (159 × 238 px).

**Actual result**  
The broken images are rendered **262 × 238 px** (wider), so they look distorted and push the text to the right.

**Impact**  
Visual quality issue in addition to BUG-02.

**Evidence / notes**  
Found with the automatic baseline comparison (element positions and sizes vs. standard_user).

[↑ Back to overview](#overview)

---

<a id="bug-32"></a>
### BUG-32 – visual_user: some prices are shown with only one decimal

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | Products page › Price format |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 56](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r56) – Check the price format. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Check the format of all prices on the Products page (reload a few times).

**Expected result**  
Every price has two decimals (e.g. `$6.90`).

**Actual result**  
Some prices miss the second decimal: "$6.9", "$93.3", "$72.5".

**Impact**  
Unprofessional price display.

[↑ Back to overview](#overview)

---

<a id="bug-35"></a>
### BUG-35 – visual_user: Sauce Labs Backpack shows a wrong image

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | Products page › Images |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 60](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r60) – Check the product images. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Look at the image of "Sauce Labs Backpack" on the Products page.

**Expected result**  
The backpack photo.

**Actual result**  
A dog photo (`sl-404.jpg`), additionally stretched to 262 px width. The details page shows the correct image.

**Impact**  
Wrong product image.

**Evidence / notes**  
Screenshot: [`../evidence/visual_user-products-page.jpg`](../evidence/visual_user-products-page.jpg)

[↑ Back to overview](#overview)

---

<a id="bug-36"></a>
### BUG-36 – visual_user: the cart icon is misplaced on every page

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | Header › Cart icon |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 61](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r61) – Check the position of the cart icon. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).
- Viewport 1280×900.

**Steps to reproduce**
1. Check the position of the cart icon on Products, details, Cart, Checkout, Complete and Dynamic Catalog pages.

**Expected result**  
Top right corner of the header (x≈1205, y≈10).

**Actual result**  
In the middle, below the "Swag Labs" title (x≈1019, y≈39) on every page.

**Impact**  
Inconsistent, unexpected layout.

**Evidence / notes**  
Screenshot: [`../evidence/visual_user-products-page.jpg`](../evidence/visual_user-products-page.jpg)

[↑ Back to overview](#overview)

---

<a id="bug-37"></a>
### BUG-37 – visual_user: two product names are right-aligned

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | Products page › Product names |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 62](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r62) – Check the alignment of the product names. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Check the alignment of the product names.

**Expected result**  
Every name is left-aligned.

**Actual result**  
"Sauce Labs Bolt T-Shirt" and "Sauce Labs Fleece Jacket" (3rd and 4th item) are right-aligned.

**Impact**  
Inconsistent layout.

[↑ Back to overview](#overview)

---

<a id="bug-38"></a>
### BUG-38 – visual_user: the "Add to cart" button of the 6th product sticks out of its card

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | Products page › Add to cart button |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 63](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r63) – Check the alignment of the "Add to cart" buttons. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).
- Viewport 1280×900.

**Steps to reproduce**
1. Check the "Add to cart" button of "Test.allTheThings() T-Shirt (Red)".

**Expected result**  
The button is inside the product card, aligned like the others.

**Actual result**  
The button is shifted 54 px to the right and sticks out of the card.

**Impact**  
Broken layout.

[↑ Back to overview](#overview)

---

<a id="bug-40"></a>
### BUG-40 – visual_user: the hidden page /inventory-long.html has the same visual defects

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | visual_user |
| **Component** | /inventory-long.html |
| **Test case** | 6 Special Users › Verify the application with visual_user |
| **Test step** | [6 Special Users › row 68](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s8-r68) – Open the hidden page /inventory-long.html. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `visual_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html and check prices, images, alignment and the cart icon.

**Expected result**  
Looks like for standard_user.

**Actual result**  
Random prices, wrong Backpack image, misplaced cart icon; the 3rd and 4th names are right-aligned and the 6th item's button (Bolt T-Shirt (XL)) sticks out – the defects follow the list position, not the product.

**Impact**  
Visual defects on every list.

[↑ Back to overview](#overview)

---

<a id="bug-42"></a>
### BUG-42 – Footer: "Terms of Service" and "Privacy Policy" are not links

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Footer |
| **Test case** | 7 Edge Cases › Verify the links and basic accessibility |
| **Test step** | [7 Edge Cases › row 14](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r14) – Check the "Terms of Service \| Privacy Policy" text in the footer. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Scroll to the footer and click "Terms of Service" or "Privacy Policy".

**Expected result**  
They open the documents.

**Actual result**  
They are plain text, nothing happens.

**Impact**  
Legal information is not reachable.

[↑ Back to overview](#overview)

---

<a id="bug-43"></a>
### BUG-43 – Accessibility: the pages have no <h1> heading

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | all 5 users |
| **Component** | All pages (accessibility) |
| **Test case** | 7 Edge Cases › Verify the links and basic accessibility |
| **Test step** | [7 Edge Cases › row 16](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r16) – Check the page headings. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Inspect the page structure (or use a screen reader heading list).

**Expected result**  
Every page has one `<h1>` describing the page.

**Actual result**  
There is no `<h1>` on any page.

**Impact**  
Screen reader users cannot navigate by headings (WCAG 1.3.1, 2.4.6).

[↑ Back to overview](#overview)

---

<a id="bug-47"></a>
### BUG-47 – Inconsistent total format on an empty order ("$0" vs "$0.00")

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Checkout: Overview |
| **Test case** | 7 Edge Cases › Verify checkout edge cases |
| **Test step** | [7 Edge Cases › row 22](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r22) – Check the totals of the empty order. |
| **Status** | Open |

**Preconditions**
- Follow BUG-46 up to the Overview page.

**Steps to reproduce**
1. Check Item total and Total.

**Expected result**  
Both use the same format: `$0.00`.

**Actual result**  
"Item total: **$0**" and "Total: **$0.00**".

**Impact**  
Cosmetic.

[↑ Back to overview](#overview)

---

<a id="bug-49"></a>
### BUG-49 – Checkout fields have no length limit

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Checkout: Your Information › Validation |
| **Test case** | 7 Edge Cases › Verify checkout edge cases |
| **Test step** | [7 Edge Cases › row 24](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r24) – Enter 300 characters in the names and 100 digits in the Zip/Postal Code, then click on "Continue". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).
- At least one product is in the cart.

**Steps to reproduce**
1. Enter 300 characters into First Name and Last Name and 100 digits into Zip/Postal Code.
2. Click "Continue".

**Expected result**  
The fields have a reasonable maximum length.

**Actual result**  
Everything is accepted, the Overview page opens.

**Impact**  
Risk of broken layouts and bad data downstream.

[↑ Back to overview](#overview)

---

<a id="bug-52"></a>
### BUG-52 – PDF receipt: the file name uses UTC, the receipt shows local time

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user, visual_user, performance_glitch_user |
| **Component** | Generate PDF order |
| **Test case** | 7 Edge Cases › Verify the "Generate PDF order" button |
| **Test step** | [7 Edge Cases › row 32](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r32) – Compare the file name with the order date in the PDF. |
| **Status** | Open |

**Preconditions**
- Time zone of the computer: Europe/Budapest (UTC+1).
- Complete an order.

**Steps to reproduce**
1. Click "Generate PDF order".
2. Compare the time in the file name with the Order Date in the PDF.

**Expected result**  
Both show the same time.

**Actual result**  
File name "swag-labs-order-2026-11-28_**21**-42-00.pdf" (UTC), receipt "November 28, 2026 at **10**:42 PM" (local).

**Impact**  
Confusing when receipts are filed.

[↑ Back to overview](#overview)

---

<a id="bug-53"></a>
### BUG-53 – PDF receipt of an order placed via the direct URL has no "Ship to" section

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Generate PDF order |
| **Test case** | 7 Edge Cases › Verify the "Generate PDF order" button |
| **Test step** | [7 Edge Cases › row 33](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r33) – Generate the PDF for an order placed via the direct URL (no customer data). |
| **Status** | Open |

**Preconditions**
- Place an order via BUG-50 (no customer data).

**Steps to reproduce**
1. Click "Generate PDF order" and open the PDF.

**Expected result**  
The receipt always contains the shipping data.

**Actual result**  
The "Ship to" section is missing.

**Impact**  
Consequence of BUG-50.

**Evidence / notes**  
[`../evidence/sample-order-receipt.pdf`](../evidence/sample-order-receipt.pdf)

[↑ Back to overview](#overview)

---

<a id="bug-54"></a>
### BUG-54 – A PDF receipt is generated for an empty order

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Generate PDF order |
| **Test case** | 7 Edge Cases › Verify the "Generate PDF order" button |
| **Test step** | [7 Edge Cases › row 34](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r34) – Generate the PDF for an empty order. |
| **Status** | Open |

**Preconditions**
- Place an empty order (BUG-46).

**Steps to reproduce**
1. Click "Generate PDF order".

**Expected result**  
No receipt (an empty order should not exist).

**Actual result**  
A receipt with no items and **$0.00** totals is downloaded.

**Impact**  
Consequence of BUG-46.

[↑ Back to overview](#overview)

---

<a id="bug-55"></a>
### BUG-55 – /inventory-long.html: "Test.allTheThings() T-Shirt (Red) (L)" is listed twice

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | /inventory-long.html |
| **Test case** | 7 Edge Cases › Verify the hidden page /inventory-long.html (not linked anywhere, found in the app code) |
| **Test step** | [7 Edge Cases › row 37](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r37) – Check the product names. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Check the product names.

**Expected result**  
Every product is listed once (22 unique products).

**Actual result**  
"Test.allTheThings() T-Shirt (Red) (L)" appears twice and both entries share one button id.

**Impact**  
Duplicate catalogue entry.

[↑ Back to overview](#overview)

---

<a id="bug-59"></a>
### BUG-59 – /inventory-long.html: "Back to products" returns to the normal list

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | /inventory-long.html › Navigation |
| **Test case** | 7 Edge Cases › Verify the hidden page /inventory-long.html (not linked anywhere, found in the app code) |
| **Test step** | [7 Edge Cases › row 41](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r41) – Open a product and click on "Back to products". |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Open https://www.saucedemo.com/inventory-long.html
2. Open a product (e.g. Sauce Labs Backpack).
3. Click "Back to products".

**Expected result**  
The user returns to /inventory-long.html.

**Actual result**  
The user is sent to /inventory.html (the normal 6-product list).

**Impact**  
The user loses their place.

[↑ Back to overview](#overview)

---

<a id="bug-63"></a>
### BUG-63 – Accessibility: keyboard focus is lost after pressing "Add to cart"

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | standard_user |
| **Component** | Products page (keyboard) |
| **Test case** | 7 Edge Cases › Verify navigation, session and keyboard handling |
| **Test step** | [7 Edge Cases › row 51](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r51) – Use Tab to reach "Add to cart" and press Enter. |
| **Status** | Open |

**Preconditions**
- Log in at https://www.saucedemo.com as `standard_user` (password `secret_sauce`).

**Steps to reproduce**
1. Press Tab until "Add to cart" of Sauce Labs Backpack is focused.
2. Press Enter.
3. Check where the focus is.

**Expected result**  
The product is added and the focus stays on the (now "Remove") button.

**Actual result**  
The product is added, but the focus jumps to the page body; keyboard users have to start tabbing from the top.

**Impact**  
Poor keyboard usability (WCAG 2.4.3 Focus Order).

[↑ Back to overview](#overview)

---

<a id="bug-64"></a>
### BUG-64 – Accessibility: no visible focus indicator on the login fields

| | |
|---|---|
| **Severity** | 🟢 Low |
| **Priority** | P3 – fix when possible |
| **User(s)** | login page (before login) |
| **Component** | Login (keyboard) |
| **Test case** | 7 Edge Cases › Verify navigation, session and keyboard handling |
| **Test step** | [7 Edge Cases › row 52](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s9-r52) – Tab through the login form. |
| **Status** | Open |

**Preconditions**
- Open https://www.saucedemo.com

**Steps to reproduce**
1. Press Tab to move through Username, Password and Login.
2. Watch the focused field.

**Expected result**  
The focused field is visibly highlighted (outline, border or shadow).

**Actual result**  
Nothing changes visually (outline: none, same border and shadow). Tab order and Enter-to-submit work.

**Impact**  
Keyboard users cannot see where they are (WCAG 2.4.7 Focus Visible).

[↑ Back to overview](#overview)

---
