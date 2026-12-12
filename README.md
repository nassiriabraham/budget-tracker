# Budget Tracker

A one-page budget tracker that runs on GitHub Pages.

- Monthly summary: income, spending and what's left.
- Spending by category, with budgets you can change.
- Add, edit and delete transactions, and export them to CSV.

## Where your data lives

This repository holds **code only**. Your budget is saved in two places:

1. In the browser you're using, so the page works offline.
2. In a **private gist** on your GitHub account (`budget-tracker.json`), so every device stays in sync.

## Connect a device

1. Create a token at <https://github.com/settings/tokens/new?scopes=gist&description=Budget%20Tracker> with only the **gist** scope.
2. Open the site, click **Settings**, paste the token, then click **Save & sync**.

The first device creates the gist. Other devices find it on their own.
Sync runs when you make a change, when you return to the tab, and once a minute while the page is open.
If two devices change things at once, the newest edit to each transaction or category wins.
