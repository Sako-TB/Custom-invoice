# Tomorrow.bio — Customs Invoice Generator

A single-page web app for generating customs / shipment invoices for Tomorrow Biostasis GmbH. Designed to print cleanly on A4.

## Features

- Editable invoice number, date of issue, bill-to details, description, quantity, and amount
- Auto-calculated unit price (amount ÷ quantity)
- Four toggleable customs declaration statements:
  - Shipment is valued for customs purposes only
  - Shipment is not for resale
  - Shipment is only used for research
  - Shipment has no commercial value
- One-click **Print A4** (works as "Save as PDF" from the browser print dialog)
- Fixed A4 layout — content never overflows the page
- No build step, no dependencies — just a single `index.html`

## How to publish on GitHub Pages

1. **Create a new repository** on GitHub (e.g. `customs-invoice`).
2. **Upload `index.html`** to the root of the repository (drag & drop on github.com works).
3. Go to **Settings → Pages**.
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**. After 1–2 minutes the site is live at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```

That's it. Visiting the URL gives you the invoice generator, ready to fill in and print.

## How to use

1. Click any yellow-highlighted field to edit it.
2. Fill in the "Bill to" block, invoice number, description, quantity, and amount.
3. Tick the customs declaration statements you need at the bottom.
4. Click **🖨 Print A4** — in the print dialog choose your printer, or select *"Save as PDF"* as the destination.

## Tomorrow Biostasis GmbH details (pre-filled)

- Graefestraße 11, 10967 Berlin, Germany
- Phone: +41 79 825 50 95
- Email: support@tomorrow.bio
- UStG: DE321641229
- Contact: Sako Jola

To change these, open `index.html` in a text editor and edit the block inside `<section class="addresses">`.

## Notes

- Works fully offline — you can also just double-click `index.html` locally without hosting.
- No data is sent anywhere; everything stays in the browser.
- Tested in Chrome, Safari, Firefox, and Edge.
