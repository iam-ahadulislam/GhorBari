# GHORBARI ঘরবাড়ি - House Rent Manager 

A simple, elder-friendly, Bengali-language rent management web app for a multi-flat building. It was built for **A commarcial Building rent management** (20 flats) but works for any building.

- **Front end:** one static page (HTML + CSS + JavaScript, no framework, no build step), hosted free on **GitHub Pages**.
- **Database:** a **Google Sheet** that you own.
- **Back end:** a small **Google Apps Script** web app that works as a private JSON API in front of the sheet.
- **Cost:** free. No server, no paid database.

> Interface language: Bengali. Currency: Bangladeshi Taka (৳). Time zone: `Asia/Dhaka` (change one constant to use another).

## Screenshots

All screenshots use fake demo data.

| Login | Dashboard | Collect rent |
|---|---|---|
| ![Login](docs/screenshots/01-login.jpeg) | ![Dashboard](docs/screenshots/02-dashboard.jpeg) | ![Collect rent](docs/screenshots/03-collect-rent.png) |

| Receipt preview | Monthly report | Notices |
|---|---|---|
| ![Receipt preview](docs/screenshots/04-receipt-preview.jpeg) | ![Monthly report](docs/screenshots/05-monthly-report.png) | ![Notices](docs/screenshots/06-notices.png) |

| Settings | Dark mode | Desktop |
|---|---|---|
| ![Settings](docs/screenshots/07-settings.jpeg) | ![Dark mode](docs/screenshots/08-dark-mode.jpeg) | ![Desktop](docs/screenshots/09-desktop.jpeg) |

Thermal receipts (pure black and white, drawn on a canvas):

| 58 mm receipt | 80 mm receipt | Rent summary report (58 mm) |
|---|---|---|
| ![58 mm](docs/screenshots/10-receipt-58mm.jpeg) | ![80 mm](docs/screenshots/11-receipt-80mm.jpeg) | ![Summary](docs/screenshots/12-rent-summary-58mm.jpeg) |

## Features

**Flats and tenants**
- Flat plates in a fixed order (`G1, G2, 1A, 1B, 2A … 6C, ROOFTOP`); the order can be changed in the app (move up, down, to front, to end).
- Tenant name, phone and a **fixed monthly rent** per flat, set once and auto-filled on every payment (it can be overridden for one payment, or made permanent).
- Add a new tenant, edit details, vacate a flat, delete a flat.
- Each plate is **green** (rent paid for the current month), **red** (unpaid or due) or neutral (vacant). The month rolls over automatically.

**Payments**
- Rent plus other charges: current bill, gas, water, parking, service charge and other.
- **Partial payments**, **due tracking** and **advance payments**.
- Pay **1, 2 or 3 months** in one go, with a smart default start month.
- A preview of the receipt is always shown **before** saving.
- Cancel the most recent receipt of a flat (receipt numbers are never reused).

**Receipts and reports**
- **POS thermal receipt**, **58 mm and 80 mm**, black and white only: logo, building details, tenant details, rent month, charges, totals, footer message, QR code, real-time timestamp.
- Share, save as PDF or print.
- Monthly report with totals, plus a printable **rent-only summary** (excluding bills and charges) with dues.

**Messages**
- Automatic **WhatsApp** message to the tenant when a payment is saved (WhatsApp Cloud API, template message).
- A separate **urgent notice** screen with ready-made texts (including the 1st-to-10th rent reminder) sent to chosen flats.
- A monthly report e-mail to the sheet owner on the 1st of each month.

**Other**
- Login with a server-checked username and password.
- Light and dark theme, responsive layout from small phones (320 px) to desktop.
- Installable on a phone home screen (PWA manifest and service worker, GitHub Pages build).

## Architecture

```
Browser (GitHub Pages: index.html, config.js)
        |  POST text/plain  (JSON: {fn, args, token})
        v
Google Apps Script web app  (Code.gs: doPost -> api())
        |
        v
Google Sheet  (tabs: Flats, Payments, Settings, Notices)
        |
        +--> WhatsApp Cloud API   (UrlFetchApp)
        +--> Gmail (monthly report e-mail)
```

The same `Index.html` can also be served directly by Apps Script (`doGet`), with no GitHub at all. In that mode the page talks to the server through `google.script.run`; the API and the login are identical.

### Repository layout

```
index.html              GitHub Pages build of the app (fonts and icons are local)
config.js               holds API_URL (your Apps Script /exec address)
sw.js                   service worker (network-first, same-origin only)
manifest.webmanifest    PWA manifest
icon-192.png icon-512.png apple-touch-icon.png
fonts/                  Hind Siliguri and Noto Sans Bengali (self-hosted)
apps-script/Code.gs     server code, paste into Apps Script
apps-script/Index.html  the same app for Apps Script hosting
docs/screenshots/       images used in this README
```

## How it works (logic and design decisions)

### Transport
- The page calls one endpoint with `fetch(API_URL, {method: 'POST', mode: 'cors', credentials: 'omit', headers: {'Content-Type': 'text/plain;charset=utf-8'}, body: JSON.stringify({fn, args, token})})`.
- `text/plain` is deliberate: it is a "simple" CORS request, so the browser sends no preflight, which Apps Script cannot answer.
- Read-only calls retry once on a network error. The timeout is 60 seconds.
- `doPost` parses the body and returns `ContentService` JSON: `{ok: true, result}` or `{ok: false, error, code}`.
- `GET ?ping` returns a health-check JSON.

### Authentication and security
- Login is checked **on the server**. The client sends `SHA-256('clint|username|password')`; the server stores only `'sv1:' + SHA-256('srv|' + thatHash)`. The sheet never holds a usable password.
- A successful login creates a random session token (two UUIDs). Only the SHA-256 of the token is stored (in Script Properties), with an expiry of 30 days ("remember me") or 12 hours.
- Every API function except `authStatus`, `login` and `setupAccount` needs a valid token. Otherwise the API answers `code: 'AUTH'` and the app returns to the login screen.
- After 8 wrong passwords, logins are blocked for 10 minutes (the counter is kept in `CacheService`).
- The **first account** can only be created while no account exists, and only with the secret `SETUP_KEY` stored in Script Properties.
- Changing the username or password needs the current password and invalidates all other sessions.
- `getData` never returns the password hash. `saveSettings` accepts only a whitelist of keys, so the login keys cannot be written through the API.
- The handler functions on the server end with `_` (for example `getData_`), so Apps Script treats them as private and they cannot be called directly through `google.script.run`. Only `api()` is callable.
- Because the web app is deployed as "Anyone", the endpoint address is public. Protection comes from the server-side login, the throttle and the whitelist, not from keeping the address secret.

### Data model (Google Sheet)
- `Flats`: `flat, name, phone, rent, current, gas, water, parking, service, due, note, rentDue, advance, since, ord`
- `Payments`: `id, receiptNo, date, month, flat, name, phone, rent, current, gas, water, parking, service, other, prevDue, total, paid, due, note, status, whatsapp, rentPaid, rentDue, prevRentDue, advance, span`
- `Settings`: key/value (building name, address, phone, website, logo as a data URL, footer, paper width, account keys)
- `Notices`: log of sent notices
- All cells are text-formatted, and values starting with `= + - @` are prefixed to prevent formula injection. Sheets, missing columns and the 20 seed flats are created automatically on first use (`ensureHeaders_`).
- Every write runs inside `LockService`, so two people saving at once cannot corrupt data.

### Payment logic
- A payment has a `month` (the last month it covers, or `'advance'`) and a `span` (1–12 months).
- A month counts as **paid** for a flat when a non-cancelled receipt covers it (`covers_`).
- A partial payment goes to the **rent first**; `rentPaid`, `rentDue` and `prevRentDue` keep the rent part separate so the rent-only summary stays correct.
- `due` and `advance` on the flat are updated by the **difference** of each payment, and cancelling the last receipt reverses exactly that difference.
- **Tenant change:** `since` stores the last receipt number at the moment a new tenant moved in, so the previous tenant's receipts never count as paid for the new tenant.

### Receipt numbers
- Sequential: `001, 002, 003 …` (at least 3 digits, `1000` after `999`).
- The next number is `max(existing numeric receipt numbers) + 1`; **cancelled numbers are never reused**.

### Receipts (canvas drawing)
- Receipts are drawn with the Canvas 2D API in pure black and white (thermal printers cannot show gray), at 384 px (58 mm) or 576 px (80 mm) width.
- Text is centred inside boxes by measuring real glyph bounds, so Bengali vowel signs do not push the text upward.
- The QR code is generated in the browser (an inlined MIT-licensed qrcode generator) and carries building, flat, receipt number, month, paid and due.
- PDF files are produced by a small JavaScript PDF writer, with no external library.
- Printing: on GitHub Pages `window.print()` is used. Inside the Apps Script frame (where printing is blocked) a pop-up window with the receipt image and an `@page` size is opened.

### WhatsApp
- Uses the **WhatsApp Cloud API** with approved **template messages**, so they can be delivered outside the 24-hour window.
- `rent_received` takes 6 parameters: tenant name, flat, rent month, paid, due, receipt number.
- `urgent_notice` takes 1 parameter: the message text.
- Empty parameters are replaced with `-`. The token and phone-number ID are stored only in Script Properties and never reach the browser or the repository.

### What this project does not do
- It is not a multi-user system: there is a single owner account and no roles.
- It does not accept online payments and does not hold card data.
- There are no automatic bank or bKash checks; payments are recorded manually.

## Deploy your own copy

You need a Google account and a free GitHub account. Plan for about 20 minutes.

### 1. Google Sheet and Apps Script (database and API)
1. Create a new Google Sheet.
2. Open **Extensions → Apps Script**. Replace the contents of `Code.gs` with `apps-script/Code.gs`.
3. Add a file with **+ → HTML**, name it `Index`, and paste in `apps-script/Index.html`.
4. Open **Project Settings (gear) → Script properties** and add:
   - `SETUP_KEY`: a secret code you invent. It is needed once, to create the first account.
   - Optional, for automatic WhatsApp: `WA_TOKEN` and `WA_PHONE_ID`. Optional overrides: `WA_VERSION`, `WA_LANG`, `WA_RECEIPT_TEMPLATE`, `WA_NOTICE_TEMPLATE`.
5. In the editor, choose the function `setup` and press **Run**. Grant the permissions. This creates the sheets and the monthly e-mail trigger.
6. **Deploy → New deployment → Web app**. Set *Execute as*: **Me** and *Who has access*: **Anyone**. Deploy and copy the Web app URL (it ends with `/exec`).
7. Open `<that URL>?ping`. You should see `{"ok":true,"ping":"ok"}`.

After any later change to `Code.gs`: **Deploy → Manage deployments → pencil → Version: New version → Deploy**. The URL stays the same.

### 2. GitHub Pages (front end)
1. Fork this repository, or create a new **public** repository and upload the files.
2. Edit `config.js`, paste your `/exec` URL **in full**, and commit:
   ```js
   window.APP_CONFIG = {
     API_URL: 'https://script.google.com/macros/s/XXXXXXXX/exec'
   };
   ```
3. Go to **Settings → Pages → Build and deployment**. Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
4. After a minute or two the app is live at `https://<user>.github.io/<repo>/`.
5. Open it. The first screen asks you to create the account. Enter a username, a password and your `SETUP_KEY`.

> Upload several files in a single commit when you can. Several quick commits start several Pages deployments, and GitHub cancels the older ones (this is harmless).

### 3. Make it yours
- **Building details:** open the app, go to **Settings** (name, address, phone, website, logo, footer message, paper width 58 or 80 mm). No code change is needed.
- **Flat list and default data:** the 20 flats are seeded from `FLAT_LIST` at the top of `Code.gs`. Edit this array **before the first run**; afterwards add, delete and reorder flats in the app. Default building details are in `settings_()`.
- **Time zone:** change `TZ` at the top of `Code.gs`.
- **Language:** the interface text is in `Index.html` (Bengali). To translate, search and replace the strings.
- **Colours and fonts:** all colours are CSS variables at the top of the `skin2` style block.

## Alternative: no GitHub, Apps Script only
Do step 1 only (including the `Index` file) and open the `/exec` URL. It works the same way and avoids cross-origin requests. The trade-offs: the page runs inside Google's frame, and installing it to the home screen is less polished.

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| "সংযোগ হয়নি" (connection failed) with `TypeError Failed to fetch` | Wrong or truncated `API_URL` in `config.js`; *Who has access* is not **Anyone**; the new version was not deployed. Test `<URL>?ping` first. |
| "config.js ফাইলে … URL বসানো হয়নি" | `API_URL` is empty in `config.js`. |
| "সার্ভার থেকে সঠিক উত্তর আসেনি" | The deployed version has no `doPost` (old code) or the script threw an error; see **Executions** in Apps Script. |
| Setup code error | `SETUP_KEY` is missing from Script properties, or it was typed differently. |
| WhatsApp fails | Wrong `WA_TOKEN` or `WA_PHONE_ID`, or the templates are not approved. |
| Old design after an update | Refresh, or use the "clear saved files" button on the error screen. |

## Security notes
- This repository is **public**. Never commit tokens, passwords or tenant data. Tenant data lives only in your Google Sheet.
- Keep `WA_TOKEN` in Script Properties only. Never share it.
- Use a strong password. Login attempts are throttled, but the endpoint is reachable by anyone who knows the address.
- GitHub Pages terms restrict commercial SaaS and sensitive transactions. This app handles neither (the login goes to Google, not to GitHub), but read the current terms for your own use.

## Limits
- Apps Script calls take roughly 1–3 seconds, and Google applies daily quotas. This is far more than enough for one building.
- The logo is stored in a sheet cell, so it must stay small (about 49,000 characters as a data URL).
- A single sheet is not designed for thousands of tenants.

## Tests
The project was checked with scripted tests that run the real `Code.gs` against a fake Spreadsheet and the real `Index.html` in a headless browser:
- Server rules: payments, partial, advance, multi-month, cancel, receipt numbers, tenant change, ordering, authentication, throttling, session expiry and the settings whitelist.
- Browser flows in two modes: Apps Script (`google.script.run`) and GitHub Pages (`fetch` to the API).
- No horizontal overflow at 320 px width.

Not covered by those tests: a real Google deployment, real WhatsApp delivery, a real thermal printer and phone QR scanning. Check these on your own setup.

## Credits and licences
- Developed with the support of **SOFTOFly**.
- Fonts: Hind Siliguri and Noto Sans Bengali (SIL Open Font License), self-hosted in `fonts/`.
- QR code: `qrcode-generator` by Kazuhiko Arase (MIT), inlined in `index.html`.
- Add your own `LICENSE` file before publishing if you want others to reuse the code (MIT is a common choice).
