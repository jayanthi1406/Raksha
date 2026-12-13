# RAKSHA mobile UI validation

## Scope

The active UI is the root `index.html` application, served by Vite and embedded in the Capacitor Android WebView. This pass changed presentation and front-end interactions only. The Express API, PostgreSQL provider, deployment configuration, Kotlin prototype, and package dependencies were not changed. There is no Settings screen in the active UI; SOS Contacts and Alert History share one screen.

## Screens inspected

| Screen | Review |
| --- | --- |
| Home | Zone reference data, SOS actions, emergency number links, feature navigation |
| Safety Map | City and area controls, layer and basemap selectors, Leaflet sizing, details panel |
| Safer Routes | Origin and destination selectors, three route option cards, map actions |
| Fraud Shield | SMS, URL and caller modes, sample input, scan result and recommendation |
| SOS Contacts & Alert History | Saved contacts, add dialog, delete and call actions, recorded alert events |
| Rakshak AI Advisor | Quick prompts, conversation scroll and message input |
| Authentication overlay | Login and registration forms, labels, feedback and short-screen scrolling |
| SOS countdown dialog | Countdown, cancellation, dialer action and disclosure |

## Design and interaction changes

- Added navy surface, text, accent, spacing, radius, safe-area and shadow tokens in the root stylesheet.
- Standardized screen spacing, panel surfaces, feature buttons, keyboard focus rings, dialog bounds and touch target sizing.
- Reworked the header into a compact responsive grid and removed the static “Account protected” claim.
- Changed mobile navigation to Home, Map, Routes and Fraud, with Contacts and Advisor in an accessible More menu. All six destinations remain in desktop navigation.
- Added programmatic active navigation states, current city button states, fraud mode tab states and Escape handling for the More menu and dialogs.
- Made feature shortcuts semantic buttons. Added dialog labels, field associations, an accessible send label, and contact dialog focus/return behavior.
- Removed claims that SOS broadcasts messages or GPS, and added reference-data caveats to map, route and fraud screens. Route scores are described as static endpoint estimates. AI responses include a general-information caveat.
- Corrected fraud result rendering to accept the API’s `risk_level` and `result_summary` response fields; the previous UI read nonexistent `title` and `severity` properties and rendered “undefined.” No backend contract changed.
- Added flexible Leaflet frame sizing and map invalidation after tab changes, viewport resize, orientation change and visual viewport resize.
- Added safe-area padding, dynamic viewport sizing, short-screen dialog rules, zoom-friendly viewport metadata, reduced-motion handling, and keyboard-aware navigation/chat sizing.

## Validation evidence

- **Direct runtime checks:** API test suite and manual UI flows ran against a loopback server with an in-memory pg-mem database; no persistent database was used.
- **Static source checks:** checked inline JavaScript syntax, duplicate IDs, screen destinations, relevant API usage, and changed inline handlers against checkpoint `27d41f6`. The two replaced contact handlers are now the edit-aware `showAddContactModal(this)` and form `saveContact(event)` handlers; no unrelated handler was removed.
- **Browser responsive checks:** computed visibility and overflow were checked in the rendered app at the widths below, followed by compact dialog and landscape/portrait map checks.
- **Android emulator:** not tested; no emulator validation is claimed.
- **Physical Android device:** not tested; native safe-area, keyboard, and system-bar behavior remain pending.

## Responsive checks

Browser automation measured all six screens at each of these widths: **320, 360, 375, 390, 412, 430, 600, 768, 1024 and 1280 CSS pixels**, at an 844px viewport height. All 60 screen/width combinations showed exactly the selected screen, hid the other five, and had no document horizontal overflow. The viewport tool's 0.9 scale was calibrated against `window.innerWidth` and `window.innerHeight` before measuring.

The contact dialog was also checked at exactly 320 × 640 CSS pixels; it remained within the viewport and above the dock. The map container remained nonzero after switching away and back, and resized after changing the browser viewport between portrait and landscape proportions. Browser visual keyboard simulation is not available here; the app uses `visualViewport` resize observation and remains to be confirmed with the Android keyboard.

Baseline Home, Map and Advisor screenshots were captured during the audit. The revised UI was inspected in the browser while running responsive measurements and interaction checks; no screenshot artifacts were added to the repository. The map tiles returned HTTP 403 in this preview environment, so marker overlays and remote basemaps could not be fully visually verified. That is an external tile availability limitation, not a local layout failure.

## Functional flows checked

Direct browser interaction checks ran against a temporary local server using an in-memory pg-mem database and a synthetic UI-review account. No Neon credentials, production account data or external records were used. Registration, login and logout were exercised. Contact create/read/update/delete ran through the UI and existing API; cancelling an edit left the saved values unchanged. The local test server was shut down after the checks.

- Switched through all six screens using desktop navigation or mobile navigation and More as appropriate; actual computed visibility was checked at all 60 viewport combinations.
- Opened More and checked arrow-key movement, outside-click dismissal, Escape dismissal, `aria-expanded`, focus return, and focus movement to the selected screen after navigation.
- Opened the Add Contact dialog at 320 × 640 CSS pixels and confirmed the name field received focus; created, edited, cancelled an edit, updated and deleted a temporary contact through the existing API.
- Started the SOS countdown and cancelled it before completion; the local API recorded the cancellation. The phone dialer was not opened.
- Selected a fraud sample and ran a scan; the API saved its summary without retaining the full input, and the UI now displays the returned result fields.
- Compared route options and confirmed three route cards rendered. Opened the Advisor and sent a quick prompt.
- Verified Leaflet rendered a nonzero map container after tab changes and resized when the browser viewport changed orientation proportions.

Static inspection confirmed no new API routes, database configuration, secrets, environment-file changes or deployment settings. Existing API tests separately cover account, ownership and backend contracts. Physical dialing, external route-service success, and a configured Gemini response were not exercised.

## External resources and offline behavior

No CDN dependency was removed or replaced. Leaflet CSS and JS remain pinned to 1.9.4; Tailwind is loaded from its unversioned CDN script; Lucide uses `@latest`; Google Fonts are remote. Public OpenStreetMap/Esri tiles and OSRM routing also require network access. The Vite production build retains these external HTML references. Offline operation was not simulated; these resources will not be available without network access unless supplied by the browser cache. No local bundling change was made because this task did not validate replacement behavior.

## Android-specific status

Safe-area CSS and `interactive-widget=resizes-content` are present, but Android system bars, keyboard resize behavior, tap-to-dial handoff, WebView scrolling and real device cutouts remain pending device testing. No Android SDK, emulator or Android Studio validation is claimed here.

## Commands

| Command | Result |
| --- | --- |
| `npm run lint` | Exit 0 (`tsc --noEmit`) |
| `npm run build` | Exit 0; Vite 8.3.5 built `dist/index.html` (288.43 kB, 64.00 kB gzip), with no `__dirname` warning |
| `npm test` | Exit 0; 15 passed, 0 failed, 0 skipped |

The first sandboxed `npm test` attempt could not bind `127.0.0.1` (`listen EPERM`) and failed before test assertions ran. Rerunning with local loopback permission completed the unchanged suite: 15 passed, 0 failed, 0 skipped. Lint and build completed in the workspace. `git diff --check` was run after the UI changes.
