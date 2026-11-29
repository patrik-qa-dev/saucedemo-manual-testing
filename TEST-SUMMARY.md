# Test Summary Report – Sauce Demo (Round 1)

| | |
|---|---|
| **Application** | Sauce Demo – https://www.saucedemo.com (public demo web shop) |
| **Test round** | Round 1 · 2026-11-28 |
| **Test type** | Manual functional, exploratory and UI testing |
| **Environment** | Chromium 156 (64-bit), Windows, desktop viewport (1280×900 for the UI comparison) |
| **Test plan** | [`TEST-PLAN.md`](TEST-PLAN.md) |
| **Test basis** | 9 test suites, 185 test steps → [`test-cases/saucedemo-manual-test-cases.xlsx`](test-cases/saucedemo-manual-test-cases.xlsx) · [online](https://patrik-qa-dev.github.io/saucedemo-manual-testing/) |
| **Automated tests** | The same 185 steps automated 1:1 with Playwright and Cypress → [saucedemo-automation-testing](https://github.com/patrik-qa-dev/saucedemo-automation-testing) · live reports: [Playwright](https://patrik-qa-dev.github.io/saucedemo-automation-testing/playwright/), [Cypress](https://patrik-qa-dev.github.io/saucedemo-automation-testing/cypress/) |

## 1. Result at a glance

| Test steps | Passed | Failed | Bugs found |
|---:|---:|---:|---:|
| **185** | **121** | **64** | **64** (🔴 5 Critical · 🟠 15 High · 🟡 25 Medium · 🟢 19 Low) |

**Verdict:** with `standard_user` the main shopping flow works, but the application is **not release-ready**. Several defects affect every user:

- the "Your Information" step can be skipped with a direct URL,
- an empty cart can be ordered,
- a non-existent product can be added and crashes the checkout (blank page),
- the cart is not cleared on logout or session expiry, so the next user inherits it.

## 2. Scope

**In scope**

- Login (valid, invalid, locked out), side menu, logout, Reset App State
- Products page: list, sorting (4 options), product details (name and image links), cart badge
- Cart, checkout (3 steps), order completion, **Generate PDF order** (content of the PDF checked)
- Dynamic Catalog (Lazy Load, Spinner, Slider), About and footer links
- **Hidden page `/inventory-long.html`**: not linked anywhere in the UI, found by analysing the application's routes
- Edge cases: non-existent product id, empty cart, whitespace-only and over-long input, direct URLs, unknown URL
- Session handling, page reload, basic keyboard and accessibility checks, console errors
- **All 5 demo users**: `standard_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user` (+ `locked_out_user` for login)

**Out of scope for this round:** mobile view, Firefox and Safari, and measuring the login time of every user.

Full matrix: tab **Coverage** in the test case workbook (5 users × 18 areas).

## 3. Approach

1. **Test design:** test cases written per feature (suites 1–5), with the expected results describing the correct behaviour.
2. **Execution with `standard_user`:** every suite run step by step, actual results recorded.
3. **Bug hunting with the special users:** the same flows with every demo user (suite 6), and every deviation recorded as a bug.
4. **Edge cases and exploratory testing** (suite 7): invalid ids, empty orders, input validation, direct URLs, session and keyboard handling.
5. **UI comparison:** the layout of every page (position, size, colour, alignment, text, image of every element) was captured as a **baseline** with `standard_user` and compared automatically with every other user. Any element that moved or changed was reported.
6. **Evidence:** console errors and timings were recorded, and the generated PDFs were checked against the cart and the order overview.

## 4. Main findings by user

| User | Result | Typical defects |
|---|---|---|
| `standard_user` | ✅ main flow works | App-level defects only (see verdict) + minor accessibility and formatting issues |
| `problem_user` | ❌ checkout impossible | Broken and stretched images, sorting does nothing, half of the Add/Remove buttons dead, every product link opens the next product, Last Name typed into First Name, doubled totals on the Overview, About → 404 |
| `error_user` | ❌ order cannot be finished | "Sorting is broken!" alert, Add/Remove throw JS errors, Last Name cannot be typed and its validation is skipped, Finish throws `wa.cesetRart is not a function`, product descriptions and the PDF button missing |
| `visual_user` | ⚠️ works, looks wrong | Random prices that change on every render (cart and PDF use the real ones), wrong Backpack image, misplaced cart icon, right-aligned names, Add to cart and Checkout buttons out of place |
| `performance_glitch_user` | ⚠️ works, slow | Every load of the Products page takes ~5.0 s (login included) |

## 5. Top 5 bugs

| ID | Severity | Summary |
|---|---|---|
| BUG-45 | 🔴 Critical | A non-existent product (`inventory-item.html?id=99`) can be added to the cart; the Checkout Overview then renders a **blank page** (`Cannot read properties of undefined (reading 'price')`). |
| BUG-58 | 🔴 Critical | Size variants on the hidden `/inventory-long.html` page break the cart (empty cart, badge 3) and the Checkout Overview (blank page). |
| BUG-41 | 🔴 Critical | Logout does not clear the cart. **The next user inherits the previous user's cart.** |
| BUG-50 | 🟠 High | `checkout-step-two.html` can be opened directly. An order can be placed **without any customer data** (all users). |
| BUG-46 | 🟠 High | An **empty cart can be ordered** ($0.00, "Thank you for your order!", even a PDF receipt). |

Detailed reports with steps to reproduce: [`bugs/BUG-REPORTS.md`](bugs/BUG-REPORTS.md)

## 6. Risks and recommendations

- **Checkout integrity:** server-side validation is needed for the cart content, the customer data and the order steps. Today the client trusts whatever is in local storage and in the URL.
- **Session and data separation:** bind the cart to the user and clear it on logout and session expiry. Consider a sliding session instead of a fixed 10-minute session.
- **Error handling:** add a 404 page and error boundaries, so an unknown URL or a missing product does not render a blank page.
- **Regression safety:** cover the flows above with automated E2E tests and visual regression tests that run on every change. This is done in the [automation repository](https://github.com/patrik-qa-dev/saucedemo-automation-testing) (Playwright and Cypress).

## 7. Deliverables

| File | Content |
|---|---|
| [`TEST-PLAN.md`](TEST-PLAN.md) | Objective, scope, approach, entry / exit criteria, risks |
| [`test-cases/saucedemo-manual-test-cases.xlsx`](test-cases/saucedemo-manual-test-cases.xlsx) | Summary, 9 suites (185 steps), Bugs (64), Coverage matrix |
| [`bugs/BUG-REPORTS.md`](bugs/BUG-REPORTS.md) | 64 detailed bug reports, sorted by severity, each with a link to its test step |
| [`evidence/`](evidence/) | Screenshots, a sample PDF receipt and a screen recording of the `problem_user` checkout bug |
