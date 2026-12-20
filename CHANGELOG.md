# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added

- Add a description to the page

### Fixed

- Redirect every path to the app on Netlify so a reload does not 404
- Link the web app manifest from the page so the app can be installed

### Changed

- Update the dependencies, `pnpm` to 12.30 and Node to 26.15, which also fixes the `vite` security advisory
- Override `glob` to 15 to fix the audit advisories coming from `workbox-build`
- Turn off the `vitest` padding lint rules, they conflict with the no empty lines rule of the tests
- Update `framer-motion` to 15
- Generate the app icons from the logo with `build:assets`
- Replace the VS Code oxc settings with a colour scheme to tell this project window apart
- Move `tailwindcss` to the dev dependencies
- Keep the semver ranges of the dependencies when Renovate updates them
- Serve the e2e tests from the built app instead of the dev server, so they stop timing out when the other checks load the CPU
- Make the e2e tests wait for the data import to end and drop a redundant page load before each test
- Drop the redundant `run_install` option from the CI
- Use the dot reporter for the unit tests
- Ignore the Playwright report in git instead of in the formatter
- Drop the redundant `onlyBuiltDependencies` from the pnpm workspace
- Align the web manifest colors and the VS Code window colors on the theme color
- Keep a single web app manifest, the PWA plugin no longer generates a second one
- Update @testing-library/jest-dom to 8
- Stop exporting types nothing else imports

## [0.13.0] - 2026-08-10

### Added in 0.13.0

- Free-form comments field on assets — jot notes ("Core holding, low fees") in the edit form, view page, and as a table column
- PEA eligibility flag — mark assets as eligible for a PEA account, shown as a dedicated table column and edit-form checkbox
- Quick preset filters on the assets table — "Only PEA", "With RR5y", and "Score > 50" buttons narrow the table instantly, correctly scoped to the main assets view only (they no longer affect the portfolio page or the asset-picker modal)

## [0.12.1] - 2026-07-07

### Added in 0.12.1

- `translation-diff` CLI — compares a locale file's current state against a given commit and generates one `.xlsx` diff report per locale, with color-coded added/changed/deleted/un-touched rows; supports a `--demo` mode to preview the report styling without a real diff

### Fixed in 0.12.1

- CI now fetches full git history so `translation-diff` can resolve historical commits

## [0.12.0] - 2026-06-22

### Added in 0.12.0

- i18n support — the app now ships with English and French translations; a locale switcher in the navbar lets users toggle between languages, and the selected locale persists across sessions
- `TranslationProvider` and `useTranslation` hook — a type-safe translation context with compile-time enforcement of message keys, placeholder interpolation, and plural selection
- `readableTime` utility — displays durations in a human-readable, translated format (e.g. "3 days", "4 months") for both long and short variants
- `LocaleSwitcher` component — a compact button in the navbar that cycles through available locales

### Fixed in 0.12.0

- Switching back to English after activating French now correctly restores English messages; previously the UI remained in French until a hard reload

## [0.11.1] - 2026-06-12

### Changed in 0.11.1

- Updated all dependencies to latest versions : `@tanstack/react-router` ^1.170.15, `@types/node` ^25.9.3, `@types/react` ^19.2.17, `@typescript/native-preview` 20260612 nightly, `daisyui` ^5.5.23, `es-toolkit` ^1.47.1, `happy-dom` ^20.10.2, `knip` ^6.16.1, `lucide-react` ^1.18.0, `oxfmt` ^0.54.0, `oxlint` ^1.69.0, `turbo` ^2.9.18

## [0.11.0] - 2026-05-22

### Added in 0.11.0

- Theme switcher — a DaisyUI-powered dropdown in the navbar lets users pick from ten light and dark themes; the selection persists across sessions and the PWA theme-color meta tag updates accordingly
- Dedicated Navbar component — navbar logic was extracted from app.tsx into its own component, improving separation of concerns and making the layout easier to extend

### Changed in 0.11.0

- Responsive layout improvements — asset and portfolio pages are more adaptive at different viewport widths
- Style normalization — shared styles were consolidated and utility class usage was streamlined across components
- Popover positioning logic was refined for more reliable anchor alignment

### Fixed in 0.11.0

- clearTimeout cleanup added to theme-color sync hook to prevent stale timers on rapid theme changes

## [0.10.0] - 2026-05-21

### Added in 0.10.0

- Save modal trend and reset controls — the save modal now highlights trends and includes per-row reset actions so edits can be reviewed and reverted with less friction
- Page header animations — header text animations were added and now correctly reset when the animated content changes
- Investment amount popover details — the portfolio view now surfaces an amount-to-invest popover to make investment context easier to understand while reviewing charts

### Changed in 0.10.0

- Chart popover behavior — portfolio chart popovers are now always visible and better positioned for readability
- Portfolio metric presentation — metrics were refined and chart/advice sections were reorganized so allocations stay visible below the table and key indicators are easier to scan
- Layout and readability polish — asset edit/view sections are more responsive, table cells avoid wrapping for dense data, and offline-warning background opacity is more balanced
- Save modal copy was simplified to keep trend feedback focused and easier to parse

### Fixed in 0.10.0

- Target portfolio chart and asset picker review feedback fixes were applied to stabilize target-chart behavior and picker interactions

## [0.9.0] - 2026-05-14

### Added in 0.9.0

- Target portfolio — each holding can now have a target amount, shown in a new "Target" column with a trend icon (equal/up/down/zero) indicating whether the current position is on track. The target can be set by units or by percentage of target portfolio value
- Target allocation charts — the portfolio page now shows side-by-side actual vs target geography and sector pie charts, so you can see at a glance where your allocation drifts from intent
- Capital-weighted allocation previews in the asset picker — when adding assets to a portfolio, the "Selected geography" and "Selected sectors" charts are now weighted by your actual holding sizes rather than averaged equally. A new investment amount input lets you simulate how new purchases would shift the allocation
- Amount percentages — the "Amount" column now shows each holding's share of the total portfolio value alongside the unit count

### Changed in 0.9.0

- Scoring method — the asset score now blends 1y/3y/5y performance and risk/reward metrics with weights (0.2/0.5/0.3). Missing timeframes contribute 0 rather than being normalized away, so funds with longer tracked histories score proportionally higher
- Data quality score now accounts for allocation completeness — assets with empty geographic or sector allocations score 0; partial allocations reduce the score proportionally to coverage
- Other threshold in allocation charts removed — the "Other" slice now appears for any allocation sum below 1 (previously 0.95)
- Note column is wider and sortable by note content
- Fee warning color adjusted to use error/warning semantics more consistently

## [0.8.0] - 2026-05-11

### Added in 0.8.0

- Similarity detection — the asset table now shows a "Similarity" column that flags ETFs with overlapping geographic or sector allocations above a warning/error threshold, with a hover popover showing the percentage and the matched fund name
- Dismiss/un-dismiss similarity — users can dismiss a similarity warning from the popover and restore it from the edit page dismissed-similarities section, with ISIN rename cascading into stored dismissed-similarity references
- Notes on portfolio entries — each portfolio position can now have a free-text note, editable inline when the portfolio is in edit mode and displayed in the asset table

### Fixed in 0.8.0

- Luxembourg and Israel added to country schemas and allocation charts (geo allocation pie charts)

## [0.7.0] - 2026-05-10

### Added in 0.7.0

- Allocation pie charts — geo and sector breakdowns now show interactive pie charts on the view and portfolio pages, with hover tooltips and a dashed ring on the hovered slice
- Balance score — each allocation chart shows how evenly distributed the holdings are (0–100%, where 100% = perfectly balanced)
- Stock price fetching — the proxy can now scrape live prices from logical-invest.com via FlareSolverr for assets not covered by JustETF
- ETF price fetching — JustETF proxy extended to fetch the latest quoted price alongside existing ETF data
- Data score metric on portfolio page — shows average completeness of asset data (price, allocations, performance) across all portfolio holdings
- Before/after allocation preview in the asset picker — opening the portfolio asset selector now shows current vs. projected geo and sector charts side by side so you can see the impact of your selection before confirming

### Changed in 0.7.0

- Removed 5-year performance from the data score calculation — only fields available on most assets are counted
- Entries with zero amount are treated as absent for data scoring purposes
- All module-level constants converted to camelCase throughout the codebase

### Fixed in 0.7.0

- Allocation "Other" slice can no longer have a negative value when allocations sum exceeds 100%
- Before-state allocation chart in asset picker modal now freezes at open time instead of recomputing when the parent passes a new Set reference

## [0.6.2] - 2026-05-09

### Added in 0.6.2

- Turborepo build caching — all lint, build, and test tasks are now cached by content hash; repeat runs skip unchanged work entirely
- Custom Playwright summary reporter — E2E runs print a compact pass/skip/fail summary instead of verbose output
- Animated link component (`Link000`) — asset names in the table now show a sliding underline animation on hover

### Changed in 0.6.2

- Dependency bumps: React 19.2.6, TanStack Router 1.169.2, Zod 4.4.3, Zustand 5.0.13, Tailwind 4.3.0, Vite 8.0.11, Vitest 4.1.5, TypeScript 6.0.3, and many others
- CI no longer pins a specific pnpm version — the `packageManager` field in `package.json` drives selection
- Turbo task graph: `build:vite` now runs after `build:tsc` to prevent caching stale artifacts during parallel type errors
- `lint:fallow` inputs now include `.fallowrc.json` so lint-rule changes properly invalidate cache
- Coverage reporter simplified to `lcov` only (used by CI); human-readable text output removed from local runs

## [0.6.1] - 2026-05-07

### Added in 0.6.1

- Staleness tier system for export/import buttons — tracks data freshness with visual feedback (fresh, warning, stale)
- Edit count tracking — global counter of un-exported changes across assets and portfolios; resets on export
- Enhanced about page with detailed export button staleness tier information and visual indicators
- New `import-export-utils.ts` — shared utilities for export button state determination

### Changed in 0.6.1

- Export button now displays staleness tier (fresh/warning/stale) instead of just a timestamp
- Import/export button styling refined with tier-aware visual states
- Portfolio store now tracks edit counts for improved UX feedback

## [0.6.0] - 2026-05-06

### Added in 0.6.0

- `computeDataScore` — data quality score (0–100) based on field completeness and freshness; constants `DATA_SCORE_PERCENT` (100) and `DATA_SCORE_WARN_THRESHOLD` (75) exported from schemas
- `updatedAt` (ISO datetime) field on `AssetSchema` — populated automatically when ETF data is fetched
- `makeDataScoreColumn` — "Data" table column with a colored dot indicator (green / yellow / red) showing data quality per asset
- `makeAmountUpdatedAtColumn` — "Amt. updated" portfolio column tracking when each position's amount was last changed
- `Updated` column in the asset table rendering the `updatedAt` date for each asset
- `amountUpdatedAt` timestamp on portfolio entries, set automatically via `updatePortfolioEntryAmount` store action
- `formatDate` utility for displaying ISO dates in a human-readable format
- `parseCountriesFromAjaxXml` — parses country allocation data from ETF AJAX XML responses (alongside the existing sector parser)
- ISIN is now editable on the asset edit page; renaming an ISIN automatically cascades to all portfolio entries that reference it
- `react-hot-toast` — toast notification system; success toasts now appear after creating a portfolio, importing, and exporting data

### Changed in 0.6.0

- `resolveWicketPath` helper refactored out of `fetchEtfData` and reused for both sector and country AJAX paths
- Progress bar thresholds updated
- Primary color darkened from `sky-600` to `sky-700`; theme meta color updated to `#0069a8`; main layout uses `bg-base-200` (taupe-50) background; navbar is no longer sticky
- Amount input `step` changed to `0.1`; price input `step` changed to `1`

## [0.5.0] - 2026-05-06

### Added in 0.5.0

- `SaveModal` — confirmation modal on the asset edit page that shows a diff table of all changed fields before committing the save; user can confirm, reset to original, or dismiss
- `buildDiffRows` — computes a flat list of `DiffRow` records comparing two `FormState` snapshots across all scalar fields and allocations (geo + sector)
- `useConfirmAssetSave` — hook encapsulating modal open/close state, diff computation, and snapshot-based save logic; snapshot is captured at modal-open time so edits made behind the open modal are never silently saved
- Allocation keys in diff and allocation displays are formatted with `startCase` for readability

### Changed in 0.5.0

- `hasChanges` in `useAssetEditForm` is now computed via `useMemo` instead of recomputing on every render
- `ModalHeader` subtitle now renders at `text-sm text-base-content/70` for better visual hierarchy
- Save confirmation diff table uses `text-sm` (was `text-xs`) for improved readability

## [0.4.0] - 2026-05-02

### Added in 0.4.0

- `IsinFetchRow` — shared component for the ISIN input + Fetch button row, used by both `AssetCreatePage` and `AssetEditPage`
- `useEtfFetch` — shared hook encapsulating ETF fetch state (`isFetching`, `fetchError`, `handleFetch`); eliminates the duplicated inline logic that existed in both pages
- `AppDataSchema` now enforces uniqueness of ISINs and portfolio IDs via `superRefine` — duplicate entries produce field-level Zod issues
- `addAsset` store action rejects duplicate ISINs atomically (reads live state inside `set()`) and enforces the `MAX_ISINS` cap
- PWA icons — `public/icon-192.png` (192×192), `public/icon-512.png` (512×512), and `public/favicon.svg` (rising chart line, blue #0069a8 background)
- 18 unit tests for `applyEtfPrefill` covering all scalar fields, optional patches, and allocation maps

### Changed in 0.4.0

- CORS proxy path guard tightened: only URLs matching `/proxy/…` or exactly `/proxy` are forwarded; `/proxyfoo` now returns 404
- CORS proxy `buildUpstreamHeaders` strips a leading `/` from `wicket-ajax-baseurl` before building the `Referer` header (prevents `https://host//path` double-slash)
- CORS proxy `proxyReq` error handler calls `res.destroy(err)` when headers are already sent (was calling `res.end()`, which could corrupt the in-flight response stream)

## [0.3.0] - 2026-05-01

### Added in 0.3.0

- `AssetEditPage` — full form to create and edit assets, with per-field validation via Zod and inline error display
- `AssetViewPage` — read-only detail view for a single asset with a back button that uses `history.back()` (falls back to home on deep links)
- `NumberField`, `TextField`, `CheckboxField`, `JsonTextarea` — reusable controlled form components with `data-testid` generated from field name via `kebabCase`
- `parseZodErrors` — exported helper that maps Zod issues to a `Record<string, string>` field-error map, routing empty/numeric-path issues to a top-level `"form"` key
- `buildAssetFromForm` / `toFormState` — bidirectional converters between the `Asset` schema type and the string-based form state
- `updateAssetPrice` store action — updates a single asset's price in place without touching other fields
- Price editing mode on `AssetTable` — toggle via "Edit prices" action button; inline `NumberField` per row
- `PageHeader` component — renders a page title, optional metrics badges, and action buttons with auto-generated `data-testid="action-{label}"` IDs
- Unique `data-testid` per boolean cell in `AssetTable` (e.g. `bool-is-accumulating-{isin}`)
- Export error state in `ImportExportButtons` — shown when `jsonStringify` returns `undefined`, with `data-testid="export-error"`
- `jsonStringify` now returns `string | undefined` and logs the error on failure instead of throwing

### Changed in 0.3.0

- `NumberField` uses `step="any"` (was `step="1"`) to accept decimal inputs without browser validation noise
- Removed `hover:font-bold` from form field wrappers — it caused layout shifts on hover
- Removed unused `nbDecimals` constant from `src/utils/constants.ts`
- Navigation to asset edit and view pages uses `{ replace: true }` to avoid cluttering browser history
- All unit-test element queries migrated to `getByTestId` / `queryByTestId` — no `getByRole` / `getByText` in tests

### Fixed in 0.3.0

- Empty `fees` string in the edit form is treated as `0` (free fund) instead of failing validation
- `history.back()` on the asset view page navigates home when there is no prior history (direct/deep link)
- `booleanCell` in `AssetTable` used a shared `data-testid="bool-cell"` — each cell now has a unique ID including the ISIN

## [0.2.0] - 2026-04-23

### Added in 0.2.0

- Portfolio management: create portfolios with a name and broker, navigate between them via the sidebar
- `AssetPickerModal` — select and deselect instruments for a portfolio from the full asset table
- `PortfolioPage` — per-portfolio view with asset table, asset count, and a remove-with-confirmation flow
- `CreatePortfolioModal` — validated form (name required, broker required) with `autoFocus` on first field and per-field error clearing
- `ModalHeader`, `ModalActions`, `FormActions` — shared modal shell components, eliminating dialog boilerplate
- `addPortfolio`, `deletePortfolio`, `updatePortfolio`, `setPortfolioAssets` store actions
- `MAX_PORTFOLIOS` (50) cap enforced at store level — `addPortfolio` ignores calls beyond the limit
- Export enabled when portfolios exist even with no assets loaded
- 9 Playwright E2E tests covering portfolio creation, navigation, asset editing, and export
- `e2e/tsconfig.json` — dedicated TypeScript config for Playwright tests (Node + DOM types)

### Changed in 0.2.0

- `broker` field on `PortfolioSchema` is now required (`min(1)`) — portfolios must always have a broker name
- `FormControl` `autoFocus` is now an optional prop (default `false`) instead of hardcoded `true`
- Export button disabled condition updated: disabled only when both assets and portfolios are empty
- Download filename now uses `ISO_TIME_START`/`ISO_TIME_END` constants for the time slice; removed `toLocaleString()` no-op

### Fixed in 0.2.0

- `URL.revokeObjectURL` now deferred 100 ms after `anchor.click()` to prevent race with browser download pipeline
- `addPortfolio` previously bypassed the `MAX_PORTFOLIOS` schema limit; now capped in the store

## [0.1.0] - 2026-04-21

### Added in 0.1.0

- Full project scaffold: Vite + React + TypeScript with Tailwind CSS and PWA support
- Zod v4 data model: `IsinSchema`, `PortfolioSchema`, `SettingsSchema`, and `AppDataSchema` with referential integrity validation
- `computeScore` — ranks instruments by combining 3-year performance, risk/reward ratio, and fees into a single comparable score
- `safeImportJson` / `parseAppData` helpers for importing and validating JSON data files
- `provider` field on `IsinSchema` (e.g. "Amundi", "iShares")
- ISIN format validation via regex (`^[A-Z]{2}[A-Z0-9]{9}[0-9]$`)
- Geo and sector allocation key validation against known enum values (O(1) Set-based lookup)
- Array bounds on isins (max 5000) and portfolios (max 50)
- ISO-8601 datetime validation on `lastExportedAt`
- 37 Vitest unit tests + 4 Playwright E2E smoke tests
- oxlint + oxfmt linting and formatting pipeline
- gstack skill routing and project conventions in CLAUDE.md

### Changed in 0.1.0

- `CountrySchema` now derived from `CountryEuropeSchema` and `CountryAsiaSchema` — single source of truth, no drift
- `COUNTRIES_EUROPE` and `COUNTRIES_ASIA` arrays derived directly from sub-schema options
- `Isin` type now uses type-predicate refines for proper `Partial<Record<Country|Sector, number>>` inference — `IsinRaw` workaround removed
- `safeImportJson` now preserves the original JSON parse error message instead of swallowing it

### Fixed in 0.1.0

- PWA startup failure (stale service worker serving wrong HTML) now shows a visible error message instead of a blank page
- Formula test previously used imported weight constants (tautological); now hardcodes expected values to verify the formula independently
