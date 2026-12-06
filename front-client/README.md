# The Block frontend

The Block frontend uses React and Vite. The production application and the frozen interactive demo run side by side.

## Overview

Production retains the existing dashboard during Phase 0. The reference at `/demo/` has its own document, bundled JavaScript and CSS, dependencies, and local mock state.

## Getting Started

### Prerequisites

- Node.js 20.19 or higher
- npm v8 or higher

### Installation

1. Fork and Clone the repository
2. Navigate to the client directory:
   ```bash
   cd front-client
   ```
3. Install dependencies:
   ```bash
   npm ci
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## Available Scripts

- `npm run dev` - Runs the app in development mode with Vite
- `npm run build` - Builds the app for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Lint the codebase using ESLint
- `npm test` - Run production unit and component tests
- `npm run check` - Run lint, tests, the production build, and demo-hosting tests
- `node --test demo-hosting.test.js` - Check isolated demo routing and asset errors

## Production inventory, Phase 1b

Run Flask on port 5000 and Vite on port 5173. Set `VITE_API_BASE_URL` before
starting Vite to use a different API origin. Join through `/welcome`, then open
`/inventory`. Inventory uses the full real catalog once per joined session.
Closed records stay cached for details, but do not appear in inventory.

A fresh desktop view starts with 25 rows. A fresh mobile view starts with 10.
Both allow 5, 10 or 25 rows. Resizing preserves the current size, page, search
and sort. View state is stored in the URL so browser Back from details restores
the inventory view. Clicking the Inventory navigation link resets it.
The desktop table grows to show every row on the selected page. Scroll the
browser page rather than a fixed-height box inside the table.

Search covers year, make, model and VIN. Typing commits after 300 ms; Enter,
the search button and clear commit immediately. Desktop column sorting and
the mobile sort selector order the same records. Reset sorting restores
soonest-ending auctions first, with no-end auctions last.

The grid shows Trim rather than Body Style and has no Condition column.
Trim is plain text. Make, Model, Year, Trim and Odometer use matching font
size and weight. There is no Actions column. Click a row and choose See
Details, double-click a row, or press Enter on a vehicle cell to open details.
Odometer comes before the compact Time left column.
Time left replaces Status on desktop and mobile. It shows minutes below one
hour, hours through 24 hours, and days above 24 hours, rounded up. Under one
minute it shows `Ends in <1 minute`. Open auctions use an orange badge within
24 hours and a red badge within one hour. Auctions whose start time has not
arrived show only `Coming soon`, without an end countdown. Hovering that badge
shows the start time; other timed auctions show the end time, in the browser's
local timezone.

Auction times without an offset mean UTC. Inventory checks the clock every
30 seconds and when the tab becomes visible, without downloading the catalog
again. Invalid auction dates show an error and the affected IDs, not active
vehicles. An all-closed catalog shows an empty state. No dates are shifted.
Catalog request failures stay visible until the user selects Retry.

Favorites and Compare remain disabled pending Phases 2 and 3. Full sidebar
filters, the mobile Filters drawer, vehicle details, Buy Now, and real bidding
are implemented in Phase 1. See [the detailed Phase 1 plan](../plan-phase1.md)
for implementation status and verification details.

### Human verification

If the imported catalog has only closed auctions, the correct result is the
empty state, not a grid or cards. Skip the row-dependent checks below until
the database contains genuinely unexpired auctions. Automated tests cover
active rows with test fixtures; never reseed or shift stored dates just to
make this screen look populated.

1. Leave the existing Flask and Vite processes running. In PowerShell,
   `Get-NetTCPConnection -LocalPort 5000 -State Listen` should show one listener.
2. Open `http://localhost:5173/inventory` at desktop width. Join if asked.
   Confirm 25 rows per page, real vehicle records and soonest-ending order.
   Check that Favorite and Compare are disabled with explanations.
3. Select page 2, then sort a column. Sorting should return to page 1.
   Use Reset sorting and confirm the original end-time order returns.
4. Search a real make or VIN. Search for a nonsense value and confirm the
   no-match message. Clear it to restore results.
5. Open Details, then use browser Back. Confirm the page, page size, search
   and sorting are restored. Refresh the inventory URL and check again.
6. Open a fresh bare `/inventory` at a 390px viewport. Confirm 10 cards per
   page, visible time remaining and Details buttons. Use the mobile sort and
   pager. Repeat at 320px; the document should not scroll horizontally.
7. Resize a paged or sorted view between desktop and mobile. Confirm the
   same page size and records remain selected. A 25-row desktop view should
   stay at 25 when resized, not reset to the fresh-mobile default.
8. Use Tab and Enter to open card Details. On desktop, verify See Details
   in the row menu, double-click navigation, and Enter on a vehicle cell.
9. Leave a tab hidden across an auction end and return. Within the clock
   update, the ended vehicle should disappear without another catalog fetch.
   Do not reset or reseed the database to create this case.
10. Open `/demo/` separately. It should remain the frozen mock reference,
    including its original pagination, unrelated to production defaults.

Run automated checks from this directory:

```powershell
npm test
npm run build
node --test demo-hosting.test.js
```

### Test organization

Keep unit and component tests beside the code they cover, such as
`src/features/vehicles/auctionTime.test.js` and `vehicleMapping.test.js`.
This keeps related changes together and makes test imports short. Vite builds
the application import graph, so these unimported test files are not shipped
to users. Vitest discovers them through `src/**/*.test.{js,jsx}`.

Use a separate `tests/` directory for future cross-feature integration or
end-to-end tests. Moving existing unit tests is optional, not needed to keep
the production bundle clean. Such a move would also require updating imports,
mock paths and Vitest's include pattern.

## Frozen interactive reference

Open `http://localhost:5173/demo/` next to production in another browser window. `/demo`, `/demo/compare`, `/demo/favorites`, and `/demo/vehicles/:id` load the snapshot document directly, including on refresh. The production footer uses a normal Demo anchor so navigation loads that separate document.

The source lives in [demo-snapshot](./demo-snapshot). Its built output lives in [public/demo](./public/demo). `npm run build` copies that output into the production distribution but does not rebuild the snapshot. Production code, CSS, theme and dependency changes must not modify the snapshot output.

See [snapshot instructions](./demo-snapshot/README.md) for explicit refresh and integrity verification commands. Refresh only after approving a new reference. The demo uses mock identity and namespaced local storage; it must never call production join/logout or tracking APIs. Vehicle images still depend on external `placehold.co` URLs.

### Production hosting

The Vite development and preview servers handle demo routes before the production SPA fallback. A deployed host must do the same:

1. Serve existing `/demo/` files from the built `dist/demo` directory, with the correct content types.
2. Serve `dist/demo/index.html` for `/demo`, `/demo/`, `/demo/compare`, `/demo/favorites`, `/demo/welcome`, and `/demo/vehicles/:id`.
3. Return 404 for missing demo assets. Never fall back to production `dist/index.html` for `/demo/*`.
4. Apply the usual production SPA fallback only to non-demo routes.

For example, an nginx host with `root` pointing to the production `dist` directory can use:

```nginx
location = /demo { try_files /demo/index.html =404; }
location = /demo/ { try_files /demo/index.html =404; }
location ~ ^/demo/(compare|favorites|welcome)/?$ {
    try_files /demo/index.html =404;
}
location ~ ^/demo/vehicles/[^/]+/?$ {
    try_files /demo/index.html =404;
}
location /demo/ { try_files $uri =404; }
location / { try_files $uri $uri/ /index.html; }
```

### Verified October 10, 2026

- 91 production tests passed across 13 files. The production build and
  targeted ESLint passed. Vite still reports its large-bundle warning;
  the catalog context retains its existing Fast Refresh export warning.
- Backend API verification passed against a temporary database.
- Shared-browser checks passed for desktop 25-row and mobile 10-row defaults,
  page 2 across a renderer swap, Details and browser Back, URL refresh,
  keyboard Details activation, search misses and clear, sorting and reset.
  The document fits both 320px and 390px widths.
- The browser recorded one full-catalog download during inventory navigation,
  search, sorting, pagination and the Details round trip.
- All 10 frozen-demo file hashes matched the baseline. Demo hosting tests
  passed. Port 5000 has one listener.
- The first import used the JSON's March/April auction dates, so all 200
  records were correctly hidden. After explicit approval, the database was
  reset and imported with `--random-auction`. All 200 records imported,
  with no duplicate skips. At verification, 95 auctions were open and 105
  upcoming. The shared browser joined again through the real welcome flow.

For a deliberately fresh randomized dataset, the operator must first approve
the destructive reset. From the repository root:

```powershell
& .\.venv\Scripts\python.exe .\back-api\reset_db.py
# Confirm y only when deleting all current data is intended.
& .\.venv\Scripts\python.exe .\back-api\import_vehicles.py --random-auction
```

Running the importer alone skips existing VINs and does not update their dates.
Randomization creates start times within five days either side of import time;
end times are five days after each start. After a reset, join again.

Place demo rules before any other regex asset rules. Do not use `^~ /demo/`, which would prevent the demo deep-link regex rules from running.

### Human approval gate

Phase 0 ends with browser and integrity checks. A human must verify desktop/mobile appearance, filters, details, mock bidding, favorites, comparison and local user switching before production inventory work begins. Phase 0 does not replace the dashboard.

## Technologies Used

- React 19
- Vite
- React Router DOM
- Material UI (MUI)
- Emotion for styling
- ESLint for code quality

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
