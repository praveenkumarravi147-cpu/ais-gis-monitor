# AIS GIS Subscription Monitoring Portal

A browser-based static web app for monthly AIS Group Insurance Scheme (GIS) deduction reconciliation.

## Included
- Master list upload (one combined file or multiple IAS/IPS/IFS workbooks)
- Monthly Treasury / PAO deduction Excel upload
- Name similarity matching (70–85% threshold)
- Identity cross-checks using IAS ID, GPF/PRAN and IFHRMS where available
- Review queue for uncertain or conflicting matches
- Monthly paid / pending / review counts and ₹ subscription calculation
- Excel report with Summary, Full Register, Deducted, Pending and Review sheets
- CSV downloads and saved month history in the same browser

## Run locally
1. Extract this ZIP.
2. Open `index.html` in Chrome or Edge.
3. Internet access is required to load the SheetJS Excel library from jsDelivr CDN.
4. Upload your master workbook(s), then upload each monthly deduction workbook.

## Publish on GitHub Pages
1. Sign in to GitHub and create a new repository, e.g. `ais-gis-monitor`.
2. Choose **Public** only if the repository contains this app's source code alone. Do not put officer spreadsheets, personal data, reports or uploaded files in the repository.
3. Upload `index.html` and this README to the repository root.
4. Open **Settings → Pages**.
5. Under Build and deployment choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the URL.

## Important data protection notes
- This is a static front-end app. Excel files are read in the user's browser; they are not uploaded to GitHub or a server by this code.
- Reconciliation records are stored in browser localStorage on that computer/browser. They do not synchronize across users or devices.
- Use only department-approved devices and follow applicable government data-security and retention requirements.
- Do not commit master lists, payment workbooks, reports, officer contact details or other confidential data to a public repository.
- Export reports and keep approved backups. Clearing browser storage can erase saved records.
- For a production multi-user departmental system, use an approved authenticated backend, role-based access, audit logs, encrypted storage, backups and formal security review.

## Matching logic and review
- Name similarity uses normalized name tokens and edit-distance similarity.
- A name score at or above the selected threshold becomes a candidate, not automatically a confirmed payment.
- Where both master and deduction records have matching IAS ID / GPF / IFHRMS values and no conflicting identifiers, the match can be marked deducted automatically.
- Name-only or conflicting-identifier candidates are sent to the Review queue. An authorized user must approve or reject them.
- Records with a detected deduction month different from the selected reporting month are not automatically counted for the selected month.
- Previous-month columns are recognized as hints. For best month-by-month accuracy, ensure the source workbook includes a clear month/date field for each deduction entry.

## Important limitation
The current uploaded master workbook is an IAS directory (325 entries). Your September deduction workbook contains IAS, IPS and IFS entries. Upload separate IPS and IFS master lists, or a combined authoritative AIS master list, before relying on service-wide pending totals.
