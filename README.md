# តារាងចំណាយលើប្រេង — Khmer Oil Expense Report & Invoice Generator

A single-file, offline-capable web app for recording monthly fuel usage of machinery and
vehicles, converting litres into cost, and printing or exporting a clean Khmer report/invoice.

**Live app:** https://saran4722.github.io/oil-expense-report/

## What it does

- **Fuel table** — machinery/vehicle name, quantity, unit (ដើម / គ្រឿង or custom), cans, litres, notes, with auto row numbers and totals.
- **Monthly summary** — fuel cost converted from litres × price × days, plus editable extra expenses and a grand total.
- **Report templates** — colour (ទម្រង់មានពណ៌), plain black & white (ទម្រង់ស-ខ្មៅ), and invoice (ទម្រង់វិក្កយបត្រ).
- **Print-ready A4** — proper `@media print` layout, optional title underline, optional blank rows to fill by hand, optional signature blocks.
- **Exports** — PDF (jsPDF + html2canvas, bundled), standalone HTML, and Excel-friendly CSV.
- **Share sheet** — native file share where supported, plus Telegram / WhatsApp / email helpers.
- **Customisable** — report title, company name, invoice number, period/date, project or site, monthly remarks, fuel price and days per month.
- **Themes and devices** — light/dark mode, mobile card layout for phones, keyboard-friendly inputs.

## Privacy

Everything runs in the browser. There is no server and no account: the app is a single
self-contained `index.html` with its libraries inlined. Your data is stored only in this
browser's `localStorage`, so it stays on the device you used — clearing site data (or using
another browser/device) starts with fresh sample data. Use the PDF/HTML/CSV export to keep a copy.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML + CSS + JS, libraries bundled). This is what GitHub Pages serves. |
| `README.md` | This document. |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Publishing

GitHub Pages serves the `main` branch root. After editing `index.html`, commit and push:

```bash
git add index.html README.md
git commit -m "Update report"
git push
```

The site rebuilds automatically in a minute or two at
https://saran4722.github.io/oil-expense-report/

## Notes

- Khmer text uses the system font stack (`Khmer OS Battambang`, `Noto Sans Khmer`, fallbacks), so
  install or allow one of those fonts for the best rendering.
- PDF export rasterises the report, which keeps Khmer glyphs exact; the HTML export keeps real text.
