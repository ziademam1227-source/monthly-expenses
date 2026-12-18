# Monthly Expenses — PWA starter

A mobile-first monthly income / savings / expenses tracker built from scratch with vanilla HTML, CSS and JavaScript, IndexedDB-free local persistence (localStorage), a PWA manifest/service worker, JSON backup/restore, and a Google Apps Script → Google Sheets sync adapter.

## Included
- Independent monthly records; new month carries forward income, savings and category names, while resetting amounts and paid flags.
- Editable fixed categories with separate planned amount and paid-so-far amount; the remaining amount is calculated per category.
- Variable expense entries (one variable entry by default) continue to count as actual spending.
- Total spending includes fixed amounts paid so far plus all variable expenses entered.
- Existing fixed categories are migrated automatically: previously checked as paid means fully paid; unchecked means paid amount starts at zero.
- Decimal amount entry, non-negative validation, no number spinners.
- Remaining-to-spend, overspending warning, income-based percentages.
- Local-first saves and cached app shell; JSON export/import.
- Apps Script creates `Monthly Expenses Tracker` with `Monthly Summary` and `Expense Details` tabs.

## Run locally for UI testing
Serve the `app` directory from a local static server. PWA service workers require localhost or HTTPS; opening `index.html` as a `file://` URL is not a valid PWA test. Example:

```bash
cd app
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Google Sheets setup
1. Open [Google Apps Script](https://script.google.com/) while signed into the Google account that should own the spreadsheet.
2. Create a new project and replace its `Code.gs` with `gas/Code.gs` from this package.
3. Run `setup()` once and approve the requested Google Sheets permissions. The function creates a spreadsheet named **Monthly Expenses Tracker** and stores its ID in Script Properties. Find the spreadsheet URL in the execution log.
4. Deploy → New deployment → Web app. Set **Execute as: Me**. For this personal JSONP adapter, set access to **Anyone** so the static PWA can call it without a Google sign-in redirect. Copy the `/exec` URL.
5. Paste that URL into the app's Google Apps Script URL field and press **Save URL**. Make a small test edit, wait for the debounced sync, then verify both worksheet tabs.

### Important security limitation
This simple Apps Script JSONP endpoint is intentionally easy to connect from a static PWA, but an `Anyone` web-app endpoint is publicly callable. Do not put highly sensitive information in this spreadsheet and do not treat the endpoint as a production-grade private API. JSONP also sends the sync payload in a URL query string, which is subject to URL length limits; it is suitable only for a modest personal tracker. For stronger security and larger datasets, replace this adapter with a backend that verifies Google OAuth tokens (for example, Cloud Run / Cloud Functions) and use POST requests. The client-side app does not contain a Google password or OAuth secret.

The Apps Script implementation rewrites the worksheet data body from the current browser snapshot on each sync. Use one primary device/browser at a time; simultaneous editing from multiple devices can cause last-writer-wins overwrites. Export JSON backups regularly. The browser copy remains available if a sync fails.

## HTTPS hosting and installation
Deploy the contents of `app/` (not the parent project folder) to a static host that provides HTTPS, such as GitHub Pages, Netlify, or Cloudflare Pages. Keep `index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `service-worker.js`, `offline.html`, and `icons/` at the same relative paths. After deployment:
- Android: open the HTTPS URL in Chrome → browser menu → **Install app** or **Add to Home screen** → confirm.
- iPhone: open the HTTPS URL in Safari → Share → **Add to Home Screen**. iOS installation behavior and background capabilities differ from Android.

The app shell is cached for offline opening and local edits persist in localStorage. Google Sheets synchronization requires connectivity. This initial version does not use a durable background-sync queue API; it retries on reconnect and debounces changes while the page is open. Keep the tab open until a successful sync indicator appears.

## Validation performed
- Source includes the specified formulas and category/month behavior.
- Static files and Apps Script are provided, but this package has not been authorized against your Google account, deployed to a public HTTPS host, or installed on a physical Android/iPhone device. Those steps must be completed and tested in your accounts before claiming live sync or installation success.


### Deleting a month
Use **Delete month** to permanently remove the selected month's income, savings, and expense records from this device. The app asks for confirmation, then syncs the updated complete month list to Google Sheets; the deleted month's rows are removed from both tracker tabs on the next successful sync. Export a JSON backup first if you may need the data later. Deletion cannot be undone from inside the app.

### Fixed expense tracking
For each fixed expense, enter the planned monthly amount and update **Paid so far** whenever you make another payment. The row shows `Planned amount - Paid so far` as the remaining amount. For example, a 2,000 EGP household budget with 900 EGP paid shows 1,100 EGP remaining. The dashboard counts the 900 EGP already paid as spending, not the full planned 2,000 EGP. Variable expenses are counted as entered. The Google Sheets `Expense Details` tab stores planned, paid, remaining, and amount-spent columns.
