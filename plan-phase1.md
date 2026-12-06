# Phase 1 detailed plan

**Status authority:** this document is the implementation source of truth for Phase 1. Use [docs/plan-theblock-front.md](docs/plan-theblock-front.md) for confirmed product decisions and current phase context, not as a second implementation checklist.

Expands Phase 1a through 1e into concrete architecture, file-level steps, implementation status, and verification gates. Historical implementation notes in this file describe work that has already been verified and should not be reinterpreted as pending code.

Phase 1 wires the production buyer experience to the real Flask backend. No mock rows, no hard-coded guests, no local-only bidding. The frozen demo under `front-client/public/demo/` stays untouched the whole time.

## Grounding: what exists today

Facts from the current code that shape every step below.

- The mock lives in [DataGridDemo.jsx](front-client/src/DataGridDemo.jsx) (~2,190 lines). It is already orphaned: nothing imports it since Phase 0 removed the `/demo/*` route. The frozen snapshot has its own byte-identical copy, so extracting from this file is safe.
- `VehicleGrid` ([DataGridDemo.jsx](front-client/src/DataGridDemo.jsx#L505)) takes `{ dataRows = rows, favorites, toggleFavorite, compare, toggleCompare, base, showActions = true }`. The default `dataRows = rows` is the mock dataset. Pagination is uncontrolled (`initialState`, pageSize 5, options 5/10/25). Detail navigation is double-click plus a click-delay context menu. There is no bid action in the grid; bidding exists only as local state in the mock details page.
- `InventorySearchBar` ([InventorySearchBar.jsx](front-client/src/components/inventory/InventorySearchBar.jsx)) is controlled: `{ value, onChange, onSearch, suggestions, placeholder }`. Keep this interface.
- `InventorySidebarFilter` ([InventorySidebarFilter.jsx](front-client/src/components/inventory/InventorySidebarFilter.jsx)) is controlled: `{ filters, onFilterChange, onResetSection, onResetAll, counts }`. All option lists are hard-coded with fake counts (`'Clean Title (100+)'`), make and model lists are independent, `onResetAll`/`counts` are accepted but never rendered, and a dead `excludePurpleWave` filter exists in the mock filter shape.
- `api.jsx` always calls `response.json()`, which throws on the backend's 204 DELETE responses. `BASE_URL` is hard-coded to `http://localhost:5000`. The 404 branch throws a trip-specific message. There is no cancellation support. `X-User-Id` is re-read from `localStorage.user` per request.
- `UserContext` stores the joined user as JSON in `localStorage.user` and exposes `{ isJoined, user, loading, login, logout }`. This mechanism stays.
- `WelcomeForm.handleBrowseInventory` does a client-only fake join and navigates to `/demo`. This is the main mock path left in production code and must become a real guest join.
- `Navbar` shows an always-on `DEMO` chip, a hard-coded `GUEST22` fallback greeting, and tabs that are plain hrefs into `/demo/`, `/demo/favorites`, `/demo/compare`.
- Backend: all vehicle/tracking endpoints require a numeric `X-User-Id`. `POST /users/join` with a blank name creates `GUEST{id}`. Vehicles come from `GET /api/the-block` as a full array, no pagination. Datetimes serialize without offsets and mean UTC. Bids go to `POST /api/bid-tracker` and return `{ theblock_id, my_bid, current_bid, bid_count, status, reserve_met }`. Favorites and comparison deletes return 204.
- Backend field names differ from mock names: `odometer_mi`/`odometer_km` (not `mileage`), `selling_dealership` (not `seller`), `title_status` (not `title_type`), plus `damage_notes`, `lot`, `province`, `city`, `current_winner_id`.
- [reset_db.py](back-api/reset_db.py) drops and recreates all tables interactively (`[y/N]` prompt). [import_vehicles.py](back-api/import_vehicles.py) loads `data/vehicles.json` (200 records), skips duplicate VINs, derives `odometer_mi` and `auction_end = auction_start + 5 days`. `--random-auction` randomizes `auction_start` uniformly in [now − 5 days, now + 5 days] UTC, so roughly half the inventory is live.
- Vitest and Testing Library are the frontend unit/component runner for production code. [demo-hosting.test.js](front-client/demo-hosting.test.js) remains on `node --test` and stays separate.
- `index.css` globally hides scrollbars, which masks horizontal overflow on mobile instead of fixing it. The mock grid has a fixed 480px height and ~950px of columns, so phones get an invisible scroll region.

## Target architecture

### App bootstrap and providers

[main.jsx](front-client/src/main.jsx) stays as it is: `ThemeProvider` + `CssBaseline` + `App`. Do not add StrictMode in this phase; the double-effect behavior would surface races in code we are not touching yet.

[App.jsx](front-client/src/App.jsx) owns the provider tree:

```
UserProvider                    (unchanged mechanism)
  └─ VehicleCatalogProvider     (new, Phase 1a)
       └─ BrowserRouter
            └─ MainLayout
                 └─ Routes
```

`DemoProvider` leaves the production tree. It is demo-only after Phase 0, and nothing in production may read `demo_favorites`/`demo_compare`. Navbar counts for Favorites/Compare become disabled controls until Phases 2 and 3 add their real providers.

### React Router routes

Add two protected buyer routes in [routes.jsx](front-client/src/routes/routes.jsx):

| Path            | Page                 | Guard            |
| --------------- | -------------------- | ---------------- |
| `/inventory`    | `InventoryPage`      | `ProtectedRoute` |
| `/vehicles/:id` | `VehicleDetailsPage` | `ProtectedRoute` |

Both routes need a joined user because every vehicle endpoint requires `X-User-Id`. `ProtectedRoute` already redirects to `/welcome`; keep it and strip its debug logging. Entry flow: `WelcomeForm` join (named or guest) does a real `POST /users/join`, then navigates to `/inventory`. Trip routes stay untouched.

### Shared layouts

[MainLayout.jsx](front-client/src/layouts/MainLayout.jsx) stays the buyer shell: Navbar, `Container main`, fixed Footer. Remove the dead `isDemo` branch (no production path starts with `/demo` anymore). [DashboardLayout.jsx](front-client/src/layouts/DashboardLayout.jsx) and the trip pages are out of scope. Layouts own navigation, page width, footer, and the responsive shell. They never fetch data.

### Route-level pages

Pages load and coordinate. They own no JSX for tables or cards beyond composition.

- [InventoryPage.jsx](front-client/src/pages/InventoryPage.jsx) (new): reads filter/sort/page state from the URL, pulls records from the catalog, computes visible inventory through the auction helpers, renders `VehicleGrid` on desktop or `VehicleCardList` + Filters drawer on mobile.
- [VehicleDetailsPage.jsx](front-client/src/pages/VehicleDetailsPage.jsx) (new): resolves `:id` against the catalog, falls back to a direct fetch, renders specs and the bid section with real auction state.

### Reusable UI components

Production copies, seeded once from the mock and then diverging freely:

- [VehicleGrid.jsx](front-client/src/components/inventory/VehicleGrid.jsx): shared MUI DataGrid used by Inventory now and by Favorites/Compare later (`showActions={false}` there). No mock import, no demo context, no HTTP.
- [VehicleCardList.jsx](front-client/src/components/inventory/VehicleCardList.jsx) and `VehicleCard.jsx`: mobile renderer built from plain MUI `Card`, not DataGrid Pro. Same records and callbacks as the grid.
- `InventorySearchBar` and `InventorySidebarFilter`: reused as-is in interface, re-fed with options derived from real records.

### Feature-specific components and hooks

New folder `front-client/src/features/vehicles/` holds the buyer-domain logic:

| Module                                                            | Responsibility                                                                                                                                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `vehicleMapping.js`                                               | The one field-mapping boundary. `mapVehicle(apiRecord)` returns the view model.                                                                                    |
| `auctionTime.js`                                                  | Date parsing (offset-free means UTC), auction phase, ordering comparators.                                                                                         |
| `useAuctionClock.js`                                              | One shared ticking `now`, recomputed on tab resume.                                                                                                                |
| `BidDialog.jsx`                                                   | Bid form, client-side validation, pending state, server error display.                                                                                             |
| `inventoryFilters.js`                                             | Pure filter/search/option-derivation functions, unit-tested. Lives in `features/inventory/`.                                                                       |
| `inventoryUrlState.js`, `inventoryView.js`, `useInventoryView.js` | URL parsing, the filter/sort/page pipeline, and the hook that ties them to the router. All in `features/inventory/`. See "Inventory view state and renderer swap". |

`VehicleDetailsPage` gets a small `useVehicleDetails(id)` hook for direct-load fetching with cancellation.

### Service and data-access layer

- [api.jsx](front-client/src/services/api.jsx): hardened, still the single fetch client. Fixes listed under Phase 1a step 4.
- [vehicleService.js](front-client/src/services/vehicleService.js) (new): `listVehicles({ signal })`, `getVehicle(id, { signal })`. Maps responses through `mapVehicle`.
- [bidService.js](front-client/src/services/bidService.js) (new, Phase 1e): `placeBid({ theblockId, amount }, { signal })`.
- [tripService.jsx](front-client/src/services/tripService.jsx): untouched. Do not copy its `response.data` assumptions into the vehicle services.

The `VehicleCatalogProvider` ([VehicleCatalogContext.jsx](front-client/src/context/VehicleCatalogContext.jsx), new) is the single data owner: `{ status, records, byId, error, ensureLoaded, refresh, applyBidResult, getById }`. It fetches the full array once per joined user, dedupes concurrent loads with an in-flight promise ref, keys records by UUID in a `Map`, and resets when `user.id` changes. `applyBidResult(theblock_id, { current_bid, bid_count })` patches the cached record so details and inventory agree after an accepted bid, without a full refetch. Closed records stay in the cache; only the inventory view hides them.

### Proposed folder map

```
front-client/src/
  main.jsx                          (unchanged)
  App.jsx                           (provider tree, no DemoProvider)
  routes/routes.jsx                 (+ /inventory, /vehicles/:id)
  layouts/MainLayout.jsx            (drop dead isDemo branch)
  pages/InventoryPage.jsx           (new)
  pages/VehicleDetailsPage.jsx      (new)
  context/UserContext.jsx           (unchanged storage contract)
  context/VehicleCatalogContext.jsx (new data owner)
  services/api.jsx                  (hardened)
  services/vehicleService.js        (new)
  services/bidService.js            (new in 1e)
  features/vehicles/                (mapping, auction time, clock, bid dialog)
  features/inventory/               (filter helpers, URL-state hook)
  components/inventory/
    VehicleGrid.jsx                 (extracted, production)
    VehicleCardList.jsx, VehicleCard.jsx (new mobile renderer)
    InventorySearchBar.jsx          (reused)
    InventorySidebarFilter.jsx      (reused, options from real data)
```

## State placement

| State                                                         | Lives in                                                              | Reason                                                                                                                |
| ------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Joined user `{ id, name }`                                    | Shared app state: `UserContext` + `localStorage.user`                 | Every request needs `X-User-Id`; existing mechanism, unchanged                                                        |
| Vehicle records, `byId` map, load status                      | Shared app state: `VehicleCatalogContext`                             | Inventory, details, and later favorites/compare reuse one fetch                                                       |
| Accepted bid results                                          | Written into the catalog via `applyBidResult`                         | Keeps every screen consistent without refetching                                                                      |
| Auction clock `now`                                           | One `useAuctionClock` per page (single interval + `visibilitychange`) | No per-row timers, no refetch per tick                                                                                |
| Committed search text, sidebar filters, sort, page, page size | URL search params via `useInventoryView`, read in `InventoryPage`     | Survives the details round trip, refresh, and shared links. Resize safety comes from owning this above both renderers |
| Search input draft                                            | `InventoryPage` local state                                           | Keeps typing responsive. Committed to the URL after a pause                                                           |
| Mobile Filters drawer open                                    | `InventoryPage` local state                                           | Transient UI                                                                                                          |
| Details record + fetch status                                 | `useVehicleDetails(id)` feature hook                                  | Direct-load and refresh without an inventory visit                                                                    |
| Bid dialog open, amount input, submit pending, bid error      | `VehicleDetailsPage` component state                                  | Transient, per-interaction                                                                                            |
| Favorite/compare selections                                   | Phase 2/3 shared state; Phase 1 renders disabled controls             | Out of scope now                                                                                                      |
| Snackbar notices                                              | Page-local state                                                      | Transient                                                                                                             |

Two consequences. First, DataGrid `sortModel` and `paginationModel` become controlled props owned by the page, because the mock's uncontrolled `initialState` resets whenever the grid remounts. Second, auction phase is derived during render from `records + now`, with no `useEffect` mirrors of filtered lists.

## Inventory view state and renderer swap

### Decision

Keep search, filters, sort, page, and page size in the URL, owned by `InventoryPage`, with a local draft for the search box.

The earlier rationale was wrong in one respect. The URL is not what makes resizing safe. A resize only swaps `VehicleGrid` and `VehicleCardList` inside `InventoryPage`, and the page stays mounted, so plain `useState` in the page would also survive it. What page state cannot survive is leaving the page. Inventory to details and Back unmounts `InventoryPage`, and that is the main buyer loop: browse, open a car, bid, go back. With page state, every Back lands on an unfiltered page 1.

| Option            | Survives resize | Survives details and Back | Survives refresh and shared link | Cost                                     |
| ----------------- | --------------- | ------------------------- | -------------------------------- | ---------------------------------------- |
| Page `useState`   | yes             | no                        | no                               | none                                     |
| Context           | yes             | yes                       | no                               | provider, reset on user switch           |
| URL search params | yes             | yes                       | yes                              | parse/serialize module, input sanitizing |

The URL wins on the Back loop and refresh. If its serialization cost proves too high in practice, context is the fallback. Only `useInventoryView` knows where the state lives, so the pure pipeline and both renderers would not change.

### Rules that make resize safe, whatever the storage

1. State lives above both renderers. Neither the grid nor the card list owns sort, page, or filters. They receive props and call callbacks.
2. One renderer is mounted at a time. Branch with `useMediaQuery(theme.breakpoints.down('md'), { noSsr: true })`. Without `noSsr`, MUI returns `false` on the first render and corrects after an effect, so a phone would flash the desktop grid and mount a DataGrid it never needs. This app is client-only, so `noSsr` is safe. Do not mount both and hide one with CSS. That doubles the DOM and the accessibility tree.
3. The page sorts and slices, not the renderers. `inventoryView.js` produces the ordered array and the `pageRows` slice. DataGrid runs with `sortingMode="server"`, `paginationMode="server"`, `rowCount`, and controlled `sortModel` and `paginationModel`, so it only draws header arrows and the pager. If the grid sorted its own copy through column `valueGetter`s, the cards would drift from the grid, and the default end-time order would have to be re-expressed as a sort model. The mobile pager is a MUI `TablePagination` fed the same numbers. The mobile sort `Select` writes the same sort state as the grid headers.
4. One `SORTABLE_FIELDS` list feeds the grid columns, the mobile `Select`, and the URL parser. A field missing from it is not sortable anywhere.
5. Both renderers allow page sizes 5, 10 and 25. A fresh desktop view starts
   at 25 and a fresh mobile view at 10. Keep the current size when resizing;
   these defaults intentionally differ from the frozen demo.

### URL schema

| Key                                                                                                                  | Meaning                               | Omitted when                   |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ------------------------------ |
| `q`                                                                                                                  | committed search text                 | empty                          |
| `sort`                                                                                                               | `field:asc` or `field:desc`           | default end-time order         |
| `page`                                                                                                               | 1-based page number                   | 1                              |
| `size`                                                                                                               | 5, 10 or 25                           | initial desktop 25 or mobile 10, persisted before navigation |
| `odo`                                                                                                                | `min-max` miles                       | `0-250000`                     |
| `titleType`, `year`, `condition`, `vehicleType`, `make`, `model`, `engine`, `transmission`, `fuelType`, `drivetrain` | repeated key, one value per selection | nothing selected               |

Filter keys reuse the names in the filter object, so there is no mapping table to drift. Values are repeated keys, never comma-joined, because makes and models can contain commas. Defaults are omitted so the clean URL is `/inventory`. The grid uses a 0-based page, so convert once inside the hook and expose a ready-made `paginationModel`.

### Parsing treats the URL as untrusted input

- Ignore unknown keys. They disappear on the next write.
- `page` must be an integer of at least 1, else 1. `size` must be in the whitelist, else the default.
- `sort` needs a field in `SORTABLE_FIELDS` and a direction of `asc` or `desc`, else no sort.
- `odo` needs two integers, clamped to 0 to 250,000, and swapped if min exceeds max.
- `year` accepts integers only. Empty strings are dropped.
- Values are compared as data and never rendered as HTML.

### Derive, do not write back

Once the catalog is ready:

- Effective filters are the parsed filters intersected with the options derived from the active inventory. A shared link with a make that no longer exists produces no hidden filter. Skip this while the catalog is loading, because the options are empty then and the intersection would wipe everything.
- Effective page is `min(page, pageCount)`, again only when ready.

Both are computed during render. No effect writes them back. The URL cleans up on the next user action, because every write serializes the effective state.

### Writes

- `update(patch)` is the only writer. It reads the latest effective state, merges the patch, applies the cross-field rules, serializes, and calls `setSearchParams(next, { replace: true })` once. React Router documents that the function form of `setSearchParams` does not queue like `setState`, so two calls in one tick do not build on each other. Never call it twice in a handler. Clear all is one patch that resets query, filters, and page.
- Cross-field rules. A patch that touches query, filters, sort or size sets page to 1 unless it sets `page`. Changing the make selection removes selected models that belong to none of the selected makes. This needs `modelsByMake` from `deriveFilterOptions`.
- Use `replace`, not push. History keeps one inventory entry, so Back from details returns to it with the view intact, and Back from inventory leaves the page. Pushing every checkbox would trap the buyer.
- Opening a vehicle is a normal push to `/vehicles/:id`.
- The navbar Inventory link points at bare `/inventory`, which resets the view. That is intended. Back preserves the view and the tab click clears it.

### Search box draft

- `InventorySearchBar` binds to a local `draftQuery`. Results filter on the committed `q`, which follows the draft after a 300 ms pause.
- Commit immediately on Enter, the search button, a suggestion pick, and clear. Clear the timer on unmount.
- Do not write each keystroke. A controlled input fed back through a router transition can drop characters or jump the cursor, and Safari rate-limits `history.replaceState` and throws past the limit.
- Resync the draft when `q` changes from outside, for example the navbar link, Clear all, or a hand-edited URL. In an effect on the committed `q`, call `setDraft` only if the value differs from `lastCommittedRef.current` and no commit timer is pending. Every commit of our own sets the ref before it writes. One narrow race remains, two commits inside a single router transition, and a test covers it.

### What resets on a swap, and what to do

- DataGrid internal state such as column widths, scroll position, focus, and the hovered row is lost. Accept it. Nothing in it is a filter.
- `InventorySidebarFilter` keeps section expansion, per-section search text, and the uncommitted odometer slider in local state. That state is lost when the component moves between the inline sidebar and the drawer. It is also lost on every drawer close unless the Drawer uses `keepMounted`, so set it. Committed filters are unaffected. An uncommitted slider value is not a filter by design.
- Drawer open state is local. Render `open={isMobile && drawerOpen}`. Growing past `md` closes it without moving focus. Shrinking never opens it.
- Keyboard focus drops when the renderer swaps. This cannot be avoided.
- `BrowserRouter` has no scroll restoration, because `ScrollRestoration` needs a data router. Back from details lands at the top of the list. Page size is bounded, so accept it and do not change routers. On a page change, scroll the card list top into view.

### Clock and filter options

When an auction closes at a tick, the active inventory shrinks. The derived page clamp keeps the page valid, and the counts update from the same array. Filter options come from the active inventory, not all fetched records, so a make that exists only on closed vehicles never appears and no option promises rows that cannot show.

### Tests

Pure tests, no DOM:

- parse and serialize round trip, with defaults omitted
- hostile and malformed params
- stale make dropped when ready, kept while loading
- page clamp when ready
- a make change prunes models
- every patch kind resets the page
- one ordered array feeds both renderers, and no sort restores the default order

Component tests with a mocked `matchMedia` and `MemoryRouter`:

- one `setSearchParams` call per user action
- a draft is not overwritten while the user types
- crossing the breakpoint passes identical filter, sort, and page props to both renderers
- the drawer closes when the viewport grows

## Dependencies that stay unchanged

No new runtime dependencies. No TypeScript migration. No state library (no Redux, Zustand, SWR, react-query); the catalog is a context plus a reducer.

| Package / area                                                                                                                          | Constraint                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| react / react-dom ^19.3.0                                                                                                               | unchanged                                                                   |
| react-router-dom ^7.0.2                                                                                                                 | unchanged                                                                   |
| @mui/material, @mui/icons-material ^7.3.11                                                                                              | unchanged                                                                   |
| @mui/x-data-grid ^9.15.0                                                                                                                | community tier only; no Pro features, mobile cards use plain `Card`         |
| @emotion/react, @emotion/styled, dayjs, @mui/x-date-pickers                                                                             | unchanged (pickers serve legacy trip code)                                  |
| vite ^6.0.1, eslint 9 stack                                                                                                             | unchanged                                                                   |
| [theme.js](front-client/src/theme.js) tokens                                                                                            | unchanged; new components use theme values instead of the mock's inline hex |
| Demo snapshot (`demo-snapshot/`, `public/demo/`, `demo-hosting.js`)                                                                     | frozen; zero edits, zero imports from production                            |
| `localStorage` keys `user`, `demo_favorites`, `demo_compare`                                                                            | unchanged; production adds none in Phase 1                                  |
| Backend: Flask app, blueprints, `X-User-Id` middleware, endpoint paths, response shapes, `POST /users/join` guest behavior, 204 deletes | unchanged except the Phase 1d `POST /api/bid-tracker/buy-now` route (no schema change); otherwise the frontend adapts to the backend, not the reverse |
| Backend query surface: `make`, `body_style`, `sort` only                                                                                | no new server params, no server pagination in Phase 1                       |
| Trip routes, pages, services                                                                                                            | untouched unless a direct conflict forces a targeted fix                    |
| `demo-hosting.test.js` on `node --test`                                                                                                 | stays on its own runner                                                     |

The only dependency additions are dev-only test tooling in Phase 1a step 8 (Vitest + Testing Library + jsdom).

## Phase 1a. Production structure and API boundaries

Everything else in Phase 1 builds on this. Gate: the foundation passes its checks before 1b starts.

### 1a.0 Real data, no mocks

The site must be clean and real before the first bidder joins. Phase 1a therefore starts with the database, not the UI.

1. Run `python back-api/reset_db.py` and confirm `y`. This drops and recreates every table (users, trips, the_block, favorites, comparison_items, bid_tracker). It is destructive and interactive by design; run it once, manually, and never wire it into npm scripts or CI.
2. Run `python back-api/import_vehicles.py --random-auction`. This loads the 200 real records from `data/vehicles.json` with randomized auction windows, deriving `odometer_mi` and `auction_end`. The importer creates no users, so the users table stays empty until the first real join.
3. Keep it clean: `verify/verify_schema.py` expects `seed_validation.py` to have created `GUEST1`/`GUEST3`. If schema verification is needed, run it before the final reset, or reset again afterward. `verify/verify_api.py` is always safe; it uses a throwaway database in a temp directory.
4. Smoke the result manually: start the API, `POST /users/join` with an empty body, then `GET /api/the-block` with the returned `X-User-Id`. Expect 200 records with mixed upcoming/open/closed states. This is the dataset all Phase 1 browser checks run against.
5. If a later import lands an all-closed dataset, the UI must show the honest empty state. Never reseed or shift dates to fake activity.

### 1a.1 Routes and entry flow

1. Add `/inventory` and `/vehicles/:id` to the protected routes, rendering placeholder pages.
2. Rewrite `WelcomeForm`: remove `handleBrowseInventory`'s client-only `login({ name })`. Both submit and Browse Inventory call the real join (blank name yields a valid `GUEST{id}`), then navigate to `/inventory`. Keep the client-side `guest\d*` name block consistent with the backend's reserved-name rule.
3. Navbar: brand navigates to `/` via the client router; the `DEMO` chip goes away in production; the `GUEST22` fallback becomes `user?.name || 'Guest'`; Inventory tab becomes a client-route link to `/inventory`; Favorites and Compare render as disabled controls with an explicit "coming in a later phase" tooltip, replacing the `/demo/*` href tabs.
4. Remove `ProtectedRoute` debug logging.

### 1a.2 Layout boundaries

Keep the split the main plan defines: layouts own navigation, width, footer, responsive shell; pages own loading and coordination; services own HTTP. Remove `MainLayout`'s dead `isDemo` branch. Nothing else moves.

### 1a.3 Vehicle and bid service shells

Create `vehicleService.js` with `listVehicles`/`getVehicle` calling `GET /api/the-block` and `GET /api/the-block/:id` through the hardened client. `bidService.js` arrives in 1e; 1a only reserves its location. Plain JavaScript, repository style, backend UUIDs everywhere.

### 1a.4 Harden `api.jsx`

1. Return `null` for 204 before any JSON parsing; read the body as text and parse conditionally so non-JSON error pages cannot throw `SyntaxError`.
2. Throw an `ApiError` carrying `status` and the backend's `{ error }` message verbatim. Replace the trip-specific `'Trip not found'` generic branch.
3. Resolve the base URL from `import.meta.env.VITE_API_BASE_URL` with `http://localhost:5000` as the development fallback.
4. Accept an optional `AbortSignal` on every method and pass it to `fetch`. Page transitions and user switches must be able to cancel in-flight reads.
5. Replace the 401 hard redirect with a registered `onUnauthorized` callback. `UserContext` registers `logout()` plus a navigation to `/welcome`, so React state and storage clear together. Missing or expired identity always lands on a join/rejoin screen, never on mock data.
6. Remove the `console.log('API Response:', ...)` debug line.

### 1a.5 Identity

Reuse `UserContext` and `/users/join` exactly. No hard-coded database users anywhere.

### 1a.6 Extract the production VehicleGrid

1. Copy `VehicleGrid`, `FavoriteCell`, `CompareCell` from the mock into `components/inventory/VehicleGrid.jsx`, then stop importing the mock.
2. New props: `{ rows, rowCount, onOpenDetails, onToggleFavorite, onToggleCompare, favoriteIds, compareIds, showActions = true, sortModel, onSortModelChange, paginationModel, onPaginationModelChange, loading }`. `rows` is the current page slice only, and the grid runs in server sorting and pagination mode. No default dataset, no `base` (the page passes `onOpenDetails = (v) => navigate(\`/vehicles/${v.id}\`)`), no demo context, no HTTP.
3. Columns reference backend field names via the view model. Fix the `'current_id'` and `'body_style'` header typos. Keep condition formatting, double-click details, and the dedicated heart/compare cells.
4. Add `VehicleCardList`/`VehicleCard` in the same folder: year/make/model, current bid, mileage, auction status, and explicit Details / Favorite / Compare buttons, touch- and keyboard-operable (no double-click), minimum 44px targets. Cards share records and callbacks with the grid; filtering and auction rules stay outside both renderers.
5. `VehicleGrid`'s `showActions` prop stays for Phases 2 and 3.

### 1a.7 Catalog provider

Create `VehicleCatalogContext` as specified above. Inventory, details, and later favorites/compare all read from it. User switching resets it; stale responses are discarded via the abort signal plus a request-generation token.

### 1a.8 Minimal test setup

Add dev-only `vitest`, `@testing-library/react`, `jsdom`, and a `test` script. Colocate tests as `*.test.js(x)` next to sources. Phase 1a tests cover: `mapVehicle` field mapping, `auctionTime` date policy, and the API client (204 returns null, error bodies preserved, base URL resolution, abort pass-through). `demo-hosting.test.js` keeps its own runner.

### 1a gate

`npx vitest run` green on the new tests, `npm run build` clean, targeted eslint clean, placeholder `/inventory` reachable after a real guest join, and `/demo/` hashes byte-identical.

## Phase 1b. Inventory

Prerequisite: 1a gate.

1. `InventoryPage` calls `ensureLoaded()` on entry. Render four states: loading skeleton, retryable failure with the server message, honest empty state when every auction is closed, and a no-filter-match state distinct from empty inventory.
2. `auctionTime.js`: `parseAuctionDate(value)` appends `Z` to offset-free strings (backend naive means UTC), respects explicit offsets, returns `null` for `null`, and flags unparseable values as data errors. `getAuctionPhase(vehicle, now)` returns `upcoming | open | closed | open-ended`. Invalid dates surface as a data-error row state, never as a fabricated active auction.
3. Visible inventory derivation: exclude `auction_end <= now`, keep upcoming and open-ended, order finite ends ascending, null ends last, tie-break by UUID for determinism.
4. Raw records stay in the catalog regardless of visibility.
5. `useAuctionClock`: one 30-second interval plus a `visibilitychange` recompute per page. Phase flips happen at tick boundaries; no per-row timers.
6. Desktop renders `VehicleGrid`; below the `md` breakpoint render `VehicleCardList`. The page owns the breakpoint via `useMediaQuery(theme.breakpoints.down('md'))`. Cards show year/make/model, current bid, mileage, auction status, and the three explicit controls; Favorite/Compare are visibly disabled with a reason until their phases.
7. Default order is soonest-ending. A user column sort overrides it. Clearing the sort restores the default. The page applies the sort itself and the grid only displays it.
8. A fresh desktop view starts at 25 rows and a fresh mobile view at 10. Both renderers receive the same `pageRows` slice from the page and allow 5/10/25 page sizes. A compact mobile sort `Select` writes the same sort state as the grid headers. Resizing preserves the current page size, search, sort and page because that state sits in `InventoryPage` above both renderers. A details round trip keeps it because the state is mirrored in the URL. Sidebar filters and their drawer remain Phase 1c.
9. Mobile layout fits the viewport at 320px and 390px: search, cards, nav, and footer all inside the width, no horizontal page overflow. Fix overflow by layout, not by clipping or shrinking controls. The global scrollbar-hiding in `index.css` makes overflow invisible; scope a targeted exception for the inventory page if needed rather than clipping content.

Gate: full-array fetch once per session; correct visibility/ordering across upcoming, open, closed, open-ended, and invalid-date records; clock boundary flips without refetch; mobile cards paginate and navigate by touch and keyboard; no horizontal overflow at 320px; the view-state tests listed under "Inventory view state and renderer swap" pass, including the identical-props check across the breakpoint.

## Phase 1c. Search and sidebar filters

Prerequisite: 1b gate.

1. Mount `InventorySearchBar` and `InventorySidebarFilter` unchanged in interface.
2. Extract filtering into `features/inventory/inventoryFilters.js`: `applySearch(records, query)`, `applyFilters(records, filters)`, `deriveFilterOptions(records)`, `countActiveFilters(filters)`. Pure functions, unit-tested against real field names. Preserve the mock's field coverage (text over make/model/year/VIN, plus the eleven sidebar categories) and its clear/reset semantics. Delete the dead `excludePurpleWave` filter.
3. `deriveFilterOptions` builds every option list from the active inventory, not all fetched records, with real counts. It also returns `modelsByMake`. Make selection constrains the model list, and choosing a make drops any selected models that no longer apply, inside the same `update(patch)` call. No hard-coded options remain.
4. Filters apply on top of the active-inventory result, so closed auctions can never reappear through search or reset. Default auction ordering holds unless the user picks a grid sort.
5. Counts and the "N of M shown" chip read from the same derived array. Any query, filter, sort, or page-size change resets to page 1 inside the same `update(patch)` call.
6. No new server query parameters. Filtering stays client-side over the full array.
7. Mobile: search bar first, then cards. The sidebar leaves the flow; a Filters button with an active-filter count badge opens a temporary MUI `Drawer` rendering the same `InventorySidebarFilter` against the same view state, with a Clear all action wired to the previously unused `onResetAll`.
8. Drawer accessibility: focus moves into the drawer on open, Escape and the close button dismiss, focus returns to the Filters button, and long filter lists scroll inside the drawer. Selections persist across open/close because committed filters live in the view state, and the Drawer uses `keepMounted` so section expansion and search text persist too.

Gate: each filter category, combined filters, make/model dependency, reset, and no-results all pass against the real 200-record dataset; closed auctions never reappear; drawer focus behavior verified by keyboard.

## Phase 1d. Vehicle details

Prerequisite: 1a gate (can run parallel to 1b/1c).

1. `VehicleDetailsPage` resolves `:id` from `getById` first; on a direct load or refresh it fetches `getVehicle(id)` with cancellation and merges the result into the catalog.
2. Render specs, condition grade and report, damage notes, dealership, photos with the existing fallback/alt behavior, lot, VIN, title status, city/province, prices, and auction dates, all through `mapVehicle`. No mock field names, no mock fallback strings (`'24,500 mi'`, `'Paul_V'`, and friends are gone).
3. Auction state is real: phase label and remaining time derive from `auctionTime` + `useAuctionClock`. The hard-coded "2 Days" and the stray "anything to display ?" text die here.
4. Closed and upcoming vehicles stay viewable with bid controls disabled and an explicit reason ("Auction has ended", "Bidding opens {start}"). A 404 renders a not-found state; network failures render retry. Never substitute a mock vehicle.
5. Preserve the mock's responsive detail layout and image accessibility.
6. Buy Now wins the auction: `POST /api/bid-tracker/buy-now` (`{theblock_id}`) is the one backend addition. It sets `current_bid` to `buy_now_price` (winning bid and final price), increments `bid_count`, sets `current_winner_id` to the buyer and `auction_end` to server now, and upserts the buyer's tracker row. It runs as a race-safe conditional update and returns 422 when the auction is upcoming or closed, when no Buy Now price is set, or when `current_bid >= buy_now_price`. The UI confirms in a dialog, patches the catalog via `applyBidResult`, refreshes the clock so the phase flips to closed immediately, and shows the win.

Status: implemented. `VehicleDetailsPage` + `components/vehicleDetails/*`, `useVehicleDetails`, `auctionActions`, `vehicleFormat`, `vehicleSpecs`, `bidService.buyNow`, catalog `upsertRecord`. Mileage renders from `odometer_mi` only; `odometer_km` is never shown. Verified with Vitest, `back-api/verify/verify_api.py`, and a live browser run (direct load, upcoming, no-Buy-Now, Buy Now → closed/won persisted across reload, 404, 320/390px without overflow).

Gate: direct refresh on `/vehicles/:id` works without an inventory visit; loading, error, 404, closed, and upcoming states all render correctly; every displayed field traces to the backend record.

## Phase 1e. Real bidding

Prerequisites: 1b, 1c, 1d gates.

1. `BidDialog` submits through `bidService.placeBid`, which posts `{ theblock_id, amount }` with the current user's identity.
2. Client validation mirrors the backend exactly: positive finite number, at most two decimals, below 10^10; when `bid_count === 0` the amount may equal `starting_bid`; otherwise it must strictly exceed `current_bid`. The quick-increment buttons (+$250/+$500/+$1,000) stay as conveniences, clearly not minimums. Reserve price is never the minimum.
3. The submit control disables while a request is in flight. Success UI appears only after a 201.
4. Errors render the server's message verbatim: 401 routes to rejoin, 404 to a not-found treatment, 422 to an inline reason.
5. On acceptance, write `{ current_bid, bid_count }` (plus `my_bid`, `status`, `reserve_met` for the details view) into the catalog via `applyBidResult`. Inventory ordering and details update without a refetch.
6. On a 422 that signals staleness (bid no longer high enough, auction ended), refetch the vehicle so the UI shows server truth, while keeping the original error message visible.
7. After rejection or a clock-driven phase flip, the backend stays authoritative even if the browser clock disagrees.
8. No retract-bid control. `DELETE /api/bid-tracker/:id` deletes a tracker row, not the bid, and Phase 1 does not expose it.

Gate: equal-to-starting accepted, equal-to-current rejected, decimal and boundary validation, duplicate-submit prevention, 401/404/422 display, accepted bids visible across details and inventory, and a stale-bid rejection that recovers with fresh server state.

Decisions: a bid at or above `buy_now_price` is an ordinary bid, and the auction continues (Buy Now is the separate "take the Buy Now price and win" action from 1d). Commas count only as thousands separators, and a decimal comma such as "500,50" is rejected rather than read as $50,050. Inventory "Time left" uses "Ends in N min" (capped at 59) and "Ends in <1 min".

Status: implemented with no backend change. Added `components/vehicleDetails/BidDialog.jsx`, `features/vehicles/bidValidation.js`, and `bidService.placeBid`. Changed `getBidAvailability` to enable bidding while open, and `formatMoney` to show cents only when non-zero. A 401 uses the existing global logout/rejoin. Verified with Vitest (226 tests, including `bidValidation.test.js` and page bid flows), build, targeted eslint, and a live browser run on the Honda Accord `03118bbb…`:
- validation messages
- the +$500 quick amount
- a double-click submit of $12,000 that recorded exactly one bid
- an inventory row showing the new price without a reload
- a stale rejection (outbid to $13,000 through the API, then 12500 submitted) that kept "Bid must be higher than the current bid." and refetched to $13,000 with 2 bids
- the closed Jeep with Place bid disabled
- a 320px dialog with no overflow and 44px targets

Note: these live bids were placed against the dev database on :5000. That follows the earlier Buy Now precedent, which the user approved.

## Cross-phase verification

Run each phase's gate before starting the next. Then, after 1e:

- `npx vitest run`, `npm run build`, targeted `npx eslint` on changed files. Separate pre-existing lint failures from new ones.
- `python verify/verify_api.py` only, which uses its own throwaway database. Do not reset or reseed the dev database for verification, and do not run mutating checks against port 5000.
- Resize checks in a real browser: set a filter, a sort, and page 3, then drag across the `md` breakpoint both ways and confirm all three hold. Open a vehicle, press Back, and confirm the view returns intact. Reload and confirm the same. Load `/inventory` first on a 390px viewport and confirm no desktop grid flashes.
- Browser checks on desktop and at 320px/390px: join as guest, inventory ordering and pagination, search and every filter, drawer behavior, details refresh, accepted and rejected bids, and user switching. Confirm `/demo/` still renders identically with production API calls blocked.

## Explicit non-goals for Phase 1

- Favorites and compare persistence (Phases 2 and 3). Their production controls are disabled with reasons, never silently mock-backed.
- Server-side search, pagination, or sorting.
- Seller workflows, checkout, payments, auth redesign, trip-code cleanup.
- Deleting `DataGridDemo.jsx` and its dead variant files. They are orphaned and harmless; removal is a separate deliberate cleanup after Phase 1, not part of it.
- Any edit inside `demo-snapshot/` or `public/demo/`.
