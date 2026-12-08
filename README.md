<p align="center">
  <img src="docs/images/banner.png" alt="School IT Toolkit: small tools for a school's IT office" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/google-apps-script-4285f4-ed1934.svg" alt="Google Apps Script" />
  <img src="docs/images/badges/google-sheets-34a853-4c2951.svg" alt="Google Sheets" />
  <img src="docs/images/badges/javascript-f7df1e-9c3bed.svg" alt="JavaScript" />
  <img src="docs/images/badges/html-and-css-e34f26-639c22.svg" alt="HTML and CSS" />
  <img src="docs/images/badges/edge-extension-manifest-v3-0078d7-a6e262.svg" alt="Edge extension, Manifest V3" />
</p>

School IT Toolkit is a collection of ten small tools built for the IT office of an international school. Each one removes a manual step from day-to-day IT and admin work: checking the IT asset register room by room, keeping a central asset register and a supplies stock in Google Sheets, printing ID photos on A4, issuing account slips for new students and parents, logging IT tickets from the browser, and running quick check-ins in meetings. Most are single HTML files that open from a shared drive with no install; the rest run inside Google Workspace or Microsoft Edge. This is a demo copy: names, rooms, accounts and IDs are fictional.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

| Screenshot | Tool | Tech |
|---|---|---|
| <img src="docs/images/it-register-check.png" width="240" alt="IT register check: room cards grouped by floor with progress bar, ticked rows and a mismatch note" /> | **IT register check**<br>Phone-first checklist for walking the building and confirming the IT asset register room by room. | HTML, CSS, JavaScript, localStorage |
| <img src="docs/images/photo-print-a4.png" width="400" alt="Photo print A4: three placeholder portraits with quantities per size and the packed A4 sheet preview" /> | **Photo print A4**<br>Crops ID photos, whitens the background and packs mixed sizes onto A4 sheets ready to cut. | HTML, CSS, JavaScript, Canvas, MediaPipe |
| <img src="docs/images/account-slip.png" width="400" alt="Account slip: pasted example.com emails turned into student and parent login slips" /> | **Account slip**<br>Turns a pasted list of student and parent emails into printable login slips. | HTML, CSS, JavaScript |
| <img src="docs/images/floorplan-room-namer.png" width="400" alt="Room namer: floor tabs and an editable room layout with corridor" /> | **Room namer**<br>Edits room numbers and names on a simple floor-by-floor building layout. | HTML, CSS, JavaScript, localStorage |
| <img src="docs/images/checkin-random.png" width="400" alt="Check-in and random picker: check-in list with times and a picked name" /> | **Check-in and random picker**<br>Takes attendance in a meeting or class and picks names at random without repeats. | HTML, CSS, JavaScript, Web Crypto |
| <img src="docs/images/asset-register.png" width="400" alt="Asset register: check dialog listing duplicate codes, rows without codes and rows without condition" /> | **Central asset register**<br>One Google Sheet where every department keeps its own asset tab, with codes, dashboard and change log. | Apps Script, Google Sheets |
| <img src="docs/images/purchasing-inventory.png" width="300" alt="Purchasing inventory: receive dialog with item, current balance, quantity and PO number" /> | **Purchasing inventory**<br>Stock of consumables such as paper and toner, with receive, issue and adjust dialogs. | Apps Script, Google Sheets |
| <img src="docs/images/it-console-extension.png" width="240" alt="IT console extension: launcher buttons, ticket form and saved ticket number" /> | **IT console (Edge extension)**<br>Toolbar popup with shortcuts, a quick ticket form and a badge counting open tickets. | Edge Manifest V3, Apps Script web app |

<sub>Screenshots use fictional data. The two spreadsheet dialogs are the real dialog HTML rendered outside Google Sheets with sample rows; the portraits are drawn placeholder figures.</sub>

## Features

| Tool | What it does |
|---|---|
| IT register check | Room cards grouped by floor with an overall progress bar and per-floor chips; one tap confirms a whole room, and minus and plus buttons correct the count of a single row; marks individual items as not found and records extra equipment that is missing from the register; notes per room; search by room, asset code or computer name; hide checked rooms; a list of devices with an unknown room to assign while walking; a summary of every mismatch that can be copied as text; progress is saved on the device |
| Photo print A4 | Add photos by drag and drop, file picker or paste; drag to position, scroll or keys to zoom; four standard photo sizes (editable) with a quantity per size; packs the photos onto A4 sheets and shows the photo and page count; white border and gap settings; white background by on-device edge flood fill or an optional AI segmentation mode; printer colour compensation (brightness, contrast, saturation, warm or cool) with an optional test strip; print setup reminder; undo for deletes; photos never leave the computer |
| Account slip | Reads emails from pasted text, tells student and parent addresses apart, builds display names, picks up a nickname and year group written on the same line, and outputs one login slip per student with the parent's login, a parent title and a footer; copy to clipboard or download as text |
| Room namer | Edit room numbers and names floor by floor; add or remove rooms and floors; rename floors; search highlights matching rooms; autosaves in the browser; export and import JSON; reset to the starting layout; print the current floor |
| Check-in and random picker | Check-in by name with the time recorded and duplicate names blocked; paste a whole list at once; export to CSV that opens correctly in Excel; random pick with an unbiased generator; no repeats until everyone has been picked; picked history |
| Central asset register | One setup run builds a tab per department, dropdowns, a combined register, a dashboard (items, pieces and value by department and category, plus a needs-attention list) and a change log; assigns codes such as `FAC-AC-0001` without clashing across tabs; checks for duplicate codes and missing category, code or condition; moves a row to another department while keeping its code; normalises typed or pasted category and condition text; logs changes to location, condition and custodian; locks each tab to its department's editors; colours rows by condition; Thai and English labels |
| Purchasing inventory | Items, stock log and dashboard sheets created by one setup run; receive, issue, adjust count and add item dialogs; balance is always calculated from the log; issuing more than the balance is refused; duplicate item names are caught; item codes are assigned automatically; low and out-of-stock rows are highlighted and listed for reorder with the last ten movements |
| LINE broadcast archive | Creates a Google Form, a linked response sheet and a Drive folder in one run so staff log every LINE Official Account broadcast with its ID, time, audience and message; validates the broadcast ID format; highlights duplicate IDs in red; a check function confirms the image upload question has been added |
| IT console (Edge extension) | Launcher buttons for admin sites; ticket form that appends a row to the IT log with the next `T-YYYY-NNNN` number; toolbar badge with the number of open tickets, refreshed every ten minutes |
| Google default search (Edge extension) | Sets Google as the address bar search engine in Microsoft Edge through a Manifest V3 settings override |

## Highlights

- **No server and no build step for the browser tools.** Each is one HTML file with inline CSS and JavaScript. Staff open it straight from a file, it runs without a network connection (apart from web fonts and the optional AI mode), keeps its state in the browser, and offers JSON, CSV or text output wherever the data needs to leave the page.
- **Spreadsheets that repair themselves.** The setup functions in the Sheets tools are idempotent: they can be run again to restore headers, dropdowns, formulas, protections and tab order without touching data. When someone has typed stock balances over a formula column, setup converts the typed numbers into adjustment entries in the log before restoring the formula, so nothing is lost.
- **Totals that cannot drift.** Stock balances are formulas over an append-only movement log, and the asset dashboard is built from formulas over a combined register, so the numbers always match the rows behind them.
- **Safe with many editors.** Code assignment, transfers and stock movements run under a document lock; asset codes stay the same when an item moves between departments; every change to location, condition or custodian is written to a log with who and when.
- **Print-shop results from an office printer.** The photo tool lays out mixed sizes row by row to keep cutting simple, estimates the number of cuts, and applies colour correction with CSS filters and an SVG colour matrix, which the browser also uses when printing.
- **Built for the people who use it.** The walk-through checklist is sized for one-handed phone use; the Sheets tools show Thai and English side by side for a mixed Thai and international team; error messages say what to do next.

## Tech stack

- **Browser tools:** HTML, CSS and vanilla JavaScript with no framework; localStorage; Canvas API; Web Crypto for random picks; MediaPipe Tasks Vision (loaded on demand) for the optional AI background mode
- **Google Workspace:** Google Apps Script (V8) with SpreadsheetApp, FormApp, DriveApp, HtmlService dialogs, LockService, PropertiesService, developer metadata and simple triggers
- **Browser extensions:** Microsoft Edge Manifest V3 with a service worker, `chrome.alarms`, action badge and `chrome_settings_overrides`; an Apps Script web app as the JSON API for the IT log

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Single-file browser tools"]
        RC["IT register check"]
        PP["Photo print A4"]
        AS["Account slip"]
        RN["Room namer"]
        CR["Check-in and random picker"]
    end
    Browser --> LS[("Browser storage<br/>localStorage")]
    Browser --> OUT["Print, CSV, JSON, text"]

    subgraph Workspace["Google Workspace"]
        AR["Asset register<br/>Apps Script"] --> ARS[("Asset register sheet")]
        PI["Purchasing inventory<br/>Apps Script"] --> PIS[("Inventory sheet")]
        LB["Broadcast archive<br/>Apps Script"] --> LBF["Google Form, sheet<br/>and Drive folder"]
        API["IT log web app<br/>Apps Script"] --> ITL[("IT log sheet")]
    end

    subgraph Edge["Microsoft Edge"]
        EXT["IT console extension"] -->|HTTPS JSON| API
        GS["Default search extension"]
    end
```

Modules at a glance:

- **Browser tools:** five independent HTML apps; each holds its own state in localStorage and needs nothing else to run.
- **Sheet-bound scripts:** the asset register and purchasing inventory each live in one Apps Script file bound to its spreadsheet, with a custom menu, setup and repair, dialogs and an edit trigger.
- **Standalone script:** the broadcast archive creates and links its form, sheet and folder, then stores their IDs in script properties.
- **Extensions:** the IT console talks to an Apps Script web app that reads and appends rows in the IT log; the default search extension is a manifest only.

## Notes

- Demo copy: names, rooms, accounts, asset codes and IDs are fictional, and the school name has been replaced with "Demo International School".
- The interfaces are mainly in Thai, and the spreadsheet tools show Thai and English labels together.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
