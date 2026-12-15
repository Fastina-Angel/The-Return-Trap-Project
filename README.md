# The Return Trap — GitHub Pages Edition

This is the static GitHub Pages version of The Return Trap. It uses HTML, CSS and JavaScript in the browser, so it does **not** need Flask, Python, or a backend server.

## Publish on GitHub Pages
1. Extract this ZIP.
2. Open your GitHub repository `Test-2`.
3. Upload **all the contents inside this folder** to the repository root (not the ZIP itself and not an extra nested folder).
4. Make sure `index.html`, `style.css`, `app.js`, and the `data` folder are at the repository root.
5. In GitHub, open **Settings → Pages**.
6. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
7. Wait for deployment and refresh `https://fastina-angel.github.io/Test-2/` (a hard refresh may help).

## Features
- Dark navy / violet responsive analytics dashboard.
- Loads the included CSV automatically from `data/order_dataset.csv`.
- Upload a different CSV using the Upload CSV button.
- Category, product and date filters.
- KPI cards, donut chart, category chart, monthly trend and most-returned products.
- Dataset quality metrics and descriptive statistics.
- Download filtered rows as CSV and restore original data.

## CSV format
The uploaded CSV must contain these columns:
`Item Name`, `Category`, `Version`, `Item Code`, `Item ID`, `Buyer ID`, `Transaction ID`, `Date`, `Final Quantity`, `Total Revenue`, `Price Reductions`, `Refunds`, `Final Revenue`, `Sales Tax`, `Overall Revenue`, `Refunded Item Count`, `Purchased Item Count`.

The dataset supplied with the project is included. Charts use Chart.js and CSV parsing uses Papa Parse from public CDNs, so internet access is needed for those libraries.
