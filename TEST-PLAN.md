# Test Plan – Sauce Demo (Round 1)

| | |
|---|---|
| **Application** | Sauce Demo – https://www.saucedemo.com (public demo web shop) |
| **Test round** | Round 1 · 2026-11-28 |
| **Test type** | Manual functional, exploratory and UI testing, followed by test automation |
| **Tester** | Patrik (QA engineer) |
| **Related documents** | [Test Summary Report](TEST-SUMMARY.md) · [Bug Reports](bugs/BUG-REPORTS.md) · [test case workbook](test-cases/saucedemo-manual-test-cases.xlsx) ([online](https://patrik-qa-dev.github.io/saucedemo-manual-testing/)) |

## 1. Objective

Find out whether the shopping flow of Sauce Demo – login, product list, cart, checkout, order completion – works
correctly and safely for **every demo user**, and document every deviation as a reproducible bug.
The manual test cases are then the basis of the automated regression tests.

## 2. Scope

**In scope**

| Area | What is checked |
|---|---|
| Login | valid login, locked out user, wrong / unknown / empty credentials, protected pages |
| Products page | product cards, sorting (4 options), name and image links, Add to cart / Remove, cart badge |
| Product details | name, description, price, image, Add to cart / Remove, Back to products – for all 6 products |
| Cart | content, removing, Continue Shopping, Checkout |
| Checkout | required fields, invalid input (spaces, very long text, script), Overview totals, Finish, Complete page |
| Generate PDF order | the downloaded receipt compared with the order |
| Side menu | All Items, Dynamic Catalog (Lazy Load, Spinner, Slider), About, Logout, Reset App State |
| Footer | social links, legal text |
| Edge cases | non-existent product id, empty cart, direct URLs of the checkout steps, unknown URL |
| Hidden page | `/inventory-long.html` – not linked in the UI, found by analysing the app's routes |
| Session & keyboard | session expiry, page reload, keyboard use (Tab, Enter, Escape), focus |
| Basic accessibility | image alt texts, button names, page headings |
| UI comparison | every page compared with the `standard_user` baseline (position, size, colour, text, image) |
| Timing & console | load times, JavaScript errors in the console |

**Users:** `standard_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user`
(+ `locked_out_user` for the login). The full users × areas matrix (5 × 18) is the **Coverage** tab of the workbook: [coverage matrix](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s11-r1).

**Out of scope for this round:** mobile view, Firefox and Safari, load testing, in-depth security testing, the back end and
the API (Sauce Demo is a front-end demo).

## 3. Approach

| Step | Activity | Output |
|---|---|---|
| 1. Analyse | Explore the application, its users and routes; identify the risky areas | This test plan, [coverage matrix](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s11-r1) (Coverage tab of the workbook) |
| 2. Test design | Test cases per feature (suites 1–5), special users (suite 6), edge cases (suite 7). Expected results describe the **correct** behaviour | Test case workbook (9 suites) |
| 3. Execution | Every step run with `standard_user`, then the same flows with every special user; actual result and Passed / Failed recorded | Filled-in workbook |
| 4. Exploratory testing | Hidden page, direct URLs, session and keyboard handling, PDF content | Additional test cases (suite 7) |
| 5. Bug reporting | Every failed step reported with severity, priority, steps to reproduce, expected / actual result and evidence | Bug reports |
| 6. Reporting | Results, top bugs, risks and recommendations | Test summary report |
| 7. Automation | The same test cases automated 1:1 with Playwright and Cypress, every bug as a test, CI with live reports | [Automation repository](https://github.com/patrik-qa-dev/saucedemo-automation-testing) |

**Test design techniques:** equivalence partitioning and boundary values (input fields), error guessing
(empty / whitespace / very long / script input, non-existent ids, direct URLs), state transitions (cart, session,
logout), comparison with a baseline (UI of the special users), exploratory testing.

## 4. Test environment

| | |
|---|---|
| Browser | Chromium (64-bit), desktop viewport; 1280×900 for the UI measurements |
| OS | Windows 10/11 |
| Test data | the public demo users and password shown on the login page; customer data `John` / `Tester` / `1051` |
| Tools | test case workbook (Excel), browser DevTools (console, network, storage), screen recording |

## 5. Entry and exit criteria

**Entry:** the application is reachable, the demo users can log in, the test cases are written.

**Exit:** every planned step has been executed (Passed or Failed), every failure is reported as a bug with
severity and steps to reproduce, and the test summary report is written.

## 6. Bug classification

| Severity | Meaning | Priority |
|---|---|---|
| 🔴 Critical | blocks the purchase or corrupts data | P1 – fix immediately |
| 🟠 High | a main function is broken | P1 – fix before release |
| 🟡 Medium | a function works incorrectly, a workaround exists | P2 – fix in the next sprint |
| 🟢 Low | cosmetic or minor | P3 – fix when possible |

## 7. Risks

| Risk | Mitigation |
|---|---|
| The demo users behave differently on purpose – a deviation could be mistaken for "expected" | the expected results always describe the **correct** behaviour, so every deviation is reported |
| Some behaviour is random or intermittent (prices of `visual_user`, Spinner delay) | repeated measurements; the automation confirms or rejects the manual result |
| The public demo can change at any time | test date and browser version recorded; the automated tests detect changes |

## 8. Deliverables

| Deliverable | File |
|---|---|
| Test plan | this document |
| Coverage matrix | [coverage matrix](https://patrik-qa-dev.github.io/saucedemo-manual-testing/#s11-r1) (Coverage tab of the workbook) |
| Test cases and results | [`test-cases/saucedemo-manual-test-cases.xlsx`](test-cases/saucedemo-manual-test-cases.xlsx) · [online](https://patrik-qa-dev.github.io/saucedemo-manual-testing/) |
| Bug reports | [`bugs/BUG-REPORTS.md`](bugs/BUG-REPORTS.md) |
| Test summary report | [`TEST-SUMMARY.md`](TEST-SUMMARY.md) |
| Evidence | [`evidence/`](evidence/) |
| Automated tests | [saucedemo-automation-testing](https://github.com/patrik-qa-dev/saucedemo-automation-testing) – Playwright and Cypress, live reports |
