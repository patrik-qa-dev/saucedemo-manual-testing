# Evidence

| File | What it shows |
|---|---|
| `visual_user-products-page.jpg` | Products page with `visual_user`: wrong Backpack image, cart icon below the title instead of the top right corner, random price ($57.04 instead of $29.99) |
| `sample-order-receipt.pdf` | PDF receipt generated with `standard_user` via "Generate PDF order" (order placed through the direct URL, so the "Ship to" section is missing – see BUG-54) |
| `cannot_type.mp4` | Screen recording with `problem_user` on "Checkout: Your Information": text typed into Last Name ends up in First Name (only the last character is kept), Last Name stays empty and Continue always shows "Error: Last Name is required" – see BUG-08 and BUG-09 |
