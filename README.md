# THE RETURN TRAP — Universal Sales Intelligence

A GitHub Pages-compatible sales analytics website. It does not require Flask, Python, a database, or a fixed dataset schema.

## Deploy
1. Extract the ZIP.
2. Upload the contents of this folder to the **root** of your GitHub repository.
3. Confirm `index.html`, `style.css`, `app.js`, and the `sample` folder are at repository root.
4. In repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Open your Pages URL and refresh after deployment.

## Use any sales CSV
1. Export your sales spreadsheet as CSV.
2. Upload it using Choose CSV or drag and drop.
3. The app attempts to detect common column names.
4. Check and correct the field mapping, then click Analyse Data.
5. Use filters and export the filtered records.

### Flexible field mapping
Optional fields: date, sales amount/revenue, quantity, product, category, order ID, customer, status, refund amount, returned quantity, payment method and region. At least sales amount or quantity must be mapped to analyse. Unavailable fields can be left unmapped.

**Important:** Return-rate calculations require return information (such as a return status, refund amount, or returned quantity). If the source dataset has no return information, the dashboard displays N/A rather than inventing a return rate. Sales amount and return-status conventions differ between businesses, so verify the mapping and source data.

### Supported file format
This version reads CSV files. In Excel or Google Sheets, use Save As / Download → CSV UTF-8, then upload that file. It processes data locally in the browser; uploaded files are not sent to a server or saved permanently.

Uses Papa Parse and Chart.js via CDN, so an internet connection is needed to load those libraries.
