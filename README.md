# Farm Ledger

A mobile-friendly farm worker ledger built as a single self-contained HTML application.

## Overview

Farm Ledger helps farm owners record worker attendance, wages, advances, payments, and Tiffin expenses. It is designed for quick daily use on a phone and stores data locally in the browser.

## Features

- Add and manage workers
- Record full-day, half-day, and absent attendance
- Track daily work descriptions
- Record Tiffin quantities and automatic costs
- Set Tiffin prices by month or for all workers
- Record advances and payments
- Calculate balances for individual workers
- View monthly reports
- Export reports as CSV or copy them to the clipboard
- Create, copy, download, and restore JSON backups
- Send worker statements through WhatsApp, SMS, Gmail, or another mail app
- Automatically suggest a backup after several days
- Support light and dark themes
- Install as a home-screen app from supported browsers

## Using the app

1. Open `farm-ledger-phone.html` directly in a web browser.
2. In the **Workers** tab, add workers with their full-day wage and optional half-day wage.
3. Use the **Today** tab to record attendance, work, and Tiffin entries.
4. Open a worker's record to add advances or payments and view their complete history.
5. Use the **Tiffin** tab to manage monthly Tiffin prices.
6. Use the **Report** tab for monthly totals and CSV export.
7. Use the **Backup** tab to save or restore worker data.

> Data is stored in `localStorage` under `farmLedger.v1` and belongs to the current browser and device. Export a backup before clearing browser data or changing devices.

## Running locally

No build tools or dependencies are required.

```bash
git clone https://github.com/kishoregdk09/develop.git
cd develop
```

Open `farm-ledger-phone.html` in a browser, or serve the repository locally:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080/farm-ledger-phone.html`.

## Language

The repository uses HTML, CSS, and JavaScript in a single standalone file.

## File

- [`farm-ledger-phone.html`](./farm-ledger-phone.html) — application interface and logic
