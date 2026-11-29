# Sauce Demo – Manual Testing

![Test steps](https://img.shields.io/badge/test%20steps-185-blue)
![Passed](https://img.shields.io/badge/passed-121-brightgreen)
![Bugs](https://img.shields.io/badge/bugs%20found-64-red)
![Users](https://img.shields.io/badge/users%20covered-5-informational)

Manual functional, exploratory and UI testing of the **[Sauce Demo](https://www.saucedemo.com)** web shop with all
of its demo users. The test cases and the bugs found here are the basis of the
[automated tests](https://github.com/patrik-qa-dev/saucedemo-automation-testing), which mirror them 1:1.

📊 **Live test case workbook (no Excel needed):** https://patrik-qa-dev.github.io/saucedemo-manual-testing/

![Test case workbook online](docs/img/workbook-screenshot.png)

🔗 **Related:** [Test automation (Playwright & Cypress)](https://github.com/patrik-qa-dev/saucedemo-automation-testing) ·
[Playwright report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/playwright/) ·
[Cypress report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/cypress/)

📄 **Start here:** [Test Plan](TEST-PLAN.md) → [Test Summary Report](TEST-SUMMARY.md)

---

## What is in this repository

| | |
|---|---|
| [`TEST-PLAN.md`](TEST-PLAN.md) | Objective, scope, approach, environment, entry / exit criteria, bug classification, risks and deliverables |
| [`TEST-SUMMARY.md`](TEST-SUMMARY.md) | Scope, approach, results, top bugs, risks and recommendations, on one page |
| [`bugs/BUG-REPORTS.md`](bugs/BUG-REPORTS.md) | 64 detailed bug reports: severity, user, component, link to the exact test step, numbered steps to reproduce, expected and actual result, console errors, impact and evidence |
| [`test-cases/saucedemo-manual-test-cases.xlsx`](test-cases/saucedemo-manual-test-cases.xlsx) | The test case workbook: Summary, 9 test suites, Bugs, Coverage matrix – also [viewable online](https://patrik-qa-dev.github.io/saucedemo-manual-testing/) |
| [`docs/index.html`](docs/index.html) | Browser view of the workbook with tabs and clickable bug → test step links (published with GitHub Pages) |
| [`evidence/`](evidence/) | Screenshots, a sample generated PDF receipt and a screen recording of a checkout bug ([`cannot_type.mp4`](evidence/cannot_type.mp4)) |

---

## Highlights

- **5 users × 18 areas** covered: `standard_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user`
- **Hidden page found:** `/inventory-long.html` is not linked anywhere in the UI. I found it by analysing the application's routes, tested it, and it contains a critical checkout bug.
- **Baseline UI comparison:** the layout of every page was recorded with `standard_user` and compared automatically with every other user. Moved, resized or changed elements were reported with their measured positions and sizes.
- **Video evidence:** [`evidence/cannot_type.mp4`](evidence/cannot_type.mp4) shows the `problem_user` checkout bug, where the Last Name typed into the form ends up in the First Name field.
- **Beyond the happy path:** direct URL access, empty orders, non-existent products, session expiry, keyboard use, console errors and the content of the generated PDF receipts.

---

## Test case workbook structure

| Tab | Content |
|---|---|
| Summary | Test date, version, platform, status of every suite (auto-calculated), bug count |
| 1 Login … 5 Logout | Functional test suites. Each step has Expected and Actual results and a Passed/Failed status |
| 6 Special Users | The same flows with every demo user (bug hunting) |
| 7 Edge Cases | Invalid data, direct URLs, hidden page, PDF receipt, session and keyboard handling |
| Bugs | All failed steps with severity |
| Coverage | Users × areas matrix |

---

## From manual testing to automation

Every test case of this workbook is automated twice, with the same numbering, and every bug is an automated
test that is expected to fail until the bug is fixed:

| | Repository / report |
|---|---|
| Playwright + TypeScript | [framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/playwright-e2e-framework) · [live report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/playwright/) |
| Cypress + TypeScript | [framework](https://github.com/patrik-qa-dev/saucedemo-automation-testing/tree/main/cypress-e2e-framework) · [live report](https://patrik-qa-dev.github.io/saucedemo-automation-testing/cypress/) |

---

*Manual testing by an ISTQB-certified QA engineer. Feel free to reach out if you need structured testing like this for your product – with detailed, customer-friendly reports.*
