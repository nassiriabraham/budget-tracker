# Budget Tracker

A one-page budget and expense tracker that runs on GitHub Pages.

- One number up top: how much you can still spend this month.
- One row per category with a bar, so budget and spending are in one place. Tap a category to see its expenses or change its budget.
- A big **Add expense** button: amount, category, done. Tap any expense to edit or delete it.
- **Receipts:** attach a photo or screenshot to any expense as proof. If the receipt has a QR code, the amount, date and shop are filled in for you where the code includes them. Supported: Saudi ZATCA e-invoices, receipt links with an amount, and plain text with a total.

## Install on your phone

- **iPhone (Safari):** Share → *Add to Home Screen* → *Add*.
- **Android (Chrome):** tap *Install app* at the top of the page, or menu ⋮ → *Add to Home screen*.

The installed app opens full screen and works offline (changes sync when you're back online).
It keeps its own storage, separate from the browser, so open ⚙ in the app and paste your token once.

## Where your data lives

This repository holds **code only**.

| What | Where |
|---|---|
| Budget, expenses, income | This browser, plus a **private gist** (`budget-tracker.json`) |
| Receipt photos | This browser, plus the **private repo** `budget-receipts` |

## Connect a device (once per device)

1. Make a fine-grained token at <https://github.com/settings/personal-access-tokens/new>:
   - Repository access: **Only select repositories** → `budget-receipts`
   - Repository permissions → **Contents: Read and write**
   - Account permissions → **Gists: Read and write**
2. Open the site, click ⚙, paste the token, then click **Save & sync**.

Sync runs when you make a change, when you return to the tab, and once a minute while the page is open.

## Third-party code

`vendor/jsQR.js` is [jsQR 1.4.0](https://github.com/cozmo/jsQR) (Apache-2.0, see `vendor/jsQR-LICENSE.txt`), used to read QR codes in browsers without built-in QR support. It is loaded only when a receipt photo is added.
