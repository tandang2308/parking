# SPEC-002: Search & Filter

| Field | Value |
|---|---|
| Epic | E2 |
| Status | Approved |
| Version | 0.2 |
| Author | Tech Lead |
| Reviewers | PO, Tech Lead, QA |
| Last updated | 2026-11-29 |
| Related | SPEC-001 (map, `nearby_lots`, BR-1–BR-17), ADR-0002, ADR-0007, ADR-0009, US-2.1, US-2.2, US-2.3 · depends on US-1.2 (map + RPC), US-4.1 (OSM data), US-4.4 (field survey — data for US-2.3), SPEC-003 (lot detail route `/lot/:id`, `opening_hours` format), SPEC-005 (i18n framework, analytics consent) |

**PO approval (2026-11-29, PR #47): all Tech Lead decisions and all §9 recommendations accepted.** Items marked *(Tech Lead decision — PO approves via PR)* are therefore approved as written. Real PO decisions are collected in §9 (Q-1 …). SPEC-001 rules (BR-n) are referenced as "SPEC-001 BR-n"; rules of this spec are **BR-F1 …** to avoid ID clashes.

## 1. Goal
Help a driver find a **suitable** lot, not just the nearest pin: only lots for their vehicle (US-2.1), a distance-sorted list for quick comparison (US-2.2), and — once the data exists — only lots that are open now and within their budget (US-2.3). E2 extends the E1 map screen (S2); it adds no new search triggers that send location in new ways and keeps all SPEC-001 privacy rules.

### 1.1 Data reality (honest baseline, 2026-11-24 OSM import, `supabase/data/osm_vung_tau.sql`)
| Field | Coverage in the 40 imported lots | Effect on E2 |
|---|---|---|
| `vehicle_types` | car 34 · motorbike 5 · both 1 | Motorbike filter returns **6 lots city-wide**. `amenity=parking` without motorbike hints is imported as car-only, although many Vietnamese lots also take motorbikes (Q-4). |
| `name` | 37 of 40 unnamed → placeholder `Bãi đỗ xe (OSM node/…)` | A list (US-2.2) of near-identical placeholder names is unusable (Q-5). |
| `price_motorbike` / `price_car` | **0 of 40** | Price filter cannot exclude anything. |
| `opening_hours` | **0 of 40** — the importer does not map the OSM `opening_hours` tag at all, and the jsonb format is not yet defined (to be in SPEC-003) | "Open now" filter cannot exclude anything. |
| `capacity`, `address` | capacity 0 of 40; address mostly empty | Not used by filters. |

**Conclusion:** US-2.1 and US-2.2 deliver value now. US-2.3 is technically buildable but **nearly useless until US-4.4 (field survey) or owner data (US-6.5)** fills prices and hours. See Q-1 (unknown values) and Q-2 (sprint timing).

### 1.2 Readiness (DoR) and estimates
| Story | Backlog SP | Proposed SP | DoR gaps after this spec |
|---|---|---|---|
| US-2.1 | 3 | **3** (unchanged) | "so that" clause (Q-9), mockup (Q-8), team estimate |
| US-2.2 | 5 | **5** (unchanged; +2 if the unnamed-lot fix in Q-5 option A is done inside the story instead of as a US-4.x data task) | Q-5, mockup, estimate; US-1.2 merged |
| US-2.3 | 5 | **Split (PO, Q-3): US-2.3a "open now" (5)** + **US-2.3b "price" (3)** — new RPC params, migration, opening-hours format and evaluation incl. over-midnight/time zone, unknown-value handling, importer mapping | Q-1, Q-2, Q-3, Q-6, `opening_hours` format agreed with SPEC-003, mockup, estimate |

## 2. User stories & acceptance criteria
All user-facing strings have a key in §6. Story wording adds a "so that" clause (DoR) — *(Tech Lead proposal; PO confirms wording, Q-9)*.

### US-2.1 — Filter lots by vehicle type
**As a** driver, **I want** to filter lots by vehicle type (motorbike / car), **so that** I only see lots where I can actually park my vehicle.

- **AC1 (control):** Given the map screen S2, then a vehicle filter with three exclusive options `filter_vehicle_all` / `vehicle_motorbike` / `vehicle_car` is visible in the filter bar (§3); default is "All" on first launch.
- **AC2 (server-side filter):** Given the user selects "Motorbike" (or "Car"), when the selection changes, then `nearby_lots` is called again with the **current search point and current radius** (BR-F2) and `vehicle_type = 'motorbike'` (or `'car'`); "All" sends `vehicle_type = null`. The filter is never applied only on the client (BR-F1).
- **AC3 (matching):** Given the "Motorbike" filter, then lots with `vehicle_types` = [motorbike] **and** [motorbike, car] are shown; car-only lots are not. Pin styles stay as SPEC-001 BR-6 (a "both" lot keeps its combined icon).
- **AC4 (loading / stale response):** Given a filter change while a request is in flight, then the progress indicator of SPEC-001 US-1.2 AC3 is shown, and only the response of the **latest** request is rendered (earlier responses are discarded).
- **AC5 (empty with filter):** Given a filtered search returns 0 lots, then `empty_filtered` ("No lots match your filters within {km} km") is shown with `btn_clear_filters`, plus `btn_expand` under the same conditions as SPEC-001 US-1.2 AC4 (position-based search at 1 km); for a "Search this area" search `empty_filtered_area` is shown with `btn_clear_filters` only. `hint_data_limited` is shown under both texts (BR-F7). "Clear filters" resets all filters to defaults and repeats the current search.
- **AC6 (persistence):** Given the user selected a vehicle type, when the app is relaunched / the page reloaded, then the same vehicle type is preselected. It is stored **on the device only** (Android SharedPreferences / Web localStorage) (BR-F3). *(Tech Lead decision — PO approves via PR)*
- **AC7 (all triggers keep the filter):** Given a vehicle filter is active, when any SPEC-001 BR-3 trigger runs (first position, My location, manual position, Search this area, Retry, Expand, auto retry), then the request carries the active filter.
- **AC8 (cap):** Given the filtered RPC returns 50 lots, then the SPEC-001 cap hint (`hint_cap`) is shown (the cap applies after filtering).
- **AC9 (indicator):** Given any filter differs from its default, then the filter bar shows the active state (highlighted options and an active-filter count with semantics `a11y_filters_active`).

### US-2.2 — List of lots sorted by distance
**As a** driver, **I want** a list of lots sorted by distance, **so that** I can compare nearby lots at a glance without tapping each pin.

- **AC1 (toggle):** Given S2, when the user taps the view toggle (`view_list`), then the list view S3 replaces the map and the toggle shows `view_map`; tapping it returns to the map with the **same camera, search and filters**. The chosen view is session-only (map on every launch). *(Tech Lead decision — PO approves via PR)*
- **AC2 (same result set):** Given the list view, then it shows exactly the lots of the **current search** (same point, radius, filters, max 50); opening the list sends **no** extra request (BR-F4).
- **AC3 (sort order):** Given a user position exists (SPEC-001 BR-11: manual, GPS or last-known), then rows are sorted by the client-side distance from that position ascending, tie-break by lot id, and each row shows that distance in SPEC-001 BR-15 format, with header `list_sorted_from_user`. Given **no** user position, then rows are sorted by the RPC `distance_m` (from the search point), the distance is **hidden** (SPEC-001 BR-11 / D7), and the header is `list_sorted_from_centre`. *(Tech Lead decision — PO approves via PR)*
- **AC4 (row content):** Each row shows: display name (BR-F5), vehicle-type icons (SPEC-001 BR-6), `label_customers_only` when applicable (SPEC-001 BR-16), distance (AC3), and — once US-2.3 provides the fields — price and open status per BR-F8. Address is shown as a second line when present.
- **AC5 (tap row):** When the user taps a row, then the lot detail route `/lot/:id` opens (SPEC-003); on back, the list is shown again at the same scroll position.
- **AC6 (states):** Loading, empty, error/offline and cap states reuse the SPEC-001 keys and rules (US-1.2 AC3–AC5, AC9) and the filtered empty state of US-2.1 AC5, rendered inside the list area. "Retry" and "Expand" work from the list. Previously loaded rows stay visible while loading.
- **AC7 (no auto-refresh):** Given the list view is open, then lots are not reloaded on user movement (same as SPEC-001 BR-3); the list re-sorts only when the user position changes by ≥ 10 m (SPEC-001 US-1.1 AC7) and keeps the scroll position on the first visible row. *(Tech Lead decision — PO approves via PR)*
- **AC8 (filters in list):** Given the list view, then the filter bar is visible and works as on the map (US-2.1, US-2.3).
- **AC9 (performance):** Given 50 rows, then switching map → list renders in ≤ 300 ms on the low-end test device and scrolls without visible jank (NFR-F1).

### US-2.3 — Filter by "open now" and price
**As a** driver, **I want** to filter by "open now" and price, **so that** I don't drive to a lot that is closed or too expensive for me.

- **AC1 (controls):** Given S2 or S3, then the filter bar shows the toggle chip `filter_open_now` and the chip `filter_price`; tapping "Price" opens a bottom sheet `filter_price_title` with exclusive presets: `filter_price_any` (default), `filter_price_free`, and two "up to" presets per vehicle type (BR-F9).
- **AC2 (price needs a vehicle type):** Given the vehicle filter is "All", when the user taps "Price", then the sheet shows `filter_price_needs_vehicle` and the presets are disabled; given a price preset is active and the user switches the vehicle filter to "All" or to the other type, then the price filter resets to "Any" (prices differ per type, BR-F9). *(Tech Lead decision — PO approves via PR)*
- **AC3 (server-side):** Given "Open now" and/or a price preset is active, when the selection changes, then `nearby_lots` is called with the current search point and radius plus `open_now = true` and/or `max_price` (§5); filtering is server-side (BR-F1).
- **AC4 (open now):** Given "Open now" is on, then lots whose opening hours say **closed** at the server's current time in `Asia/Ho_Chi_Minh` (BR-F10) are excluded; lots open now are shown; lots with **unknown** hours follow BR-F6.
- **AC5 (price):** Given a max price for vehicle type T, then lots whose known price for T is greater than the max are excluded; free lots (price 0) always match; lots with **unknown** price for T follow BR-F6.
- **AC6 (unknown values visible):** Given "Open now" is on, then list rows and the mini card show `status_open` / `status_closed` when known and `status_hours_unknown` for unknown lots; given a price filter is active, they show the price (BR-F11) or `price_unknown` (BR-F8).
- **AC7 (unknown share hint):** Given "Open now" is on and ≥ 1 returned lot has unknown hours, then `hint_unknown_hours` ("{n} lots have no opening hours yet and are still shown") is shown above the list / as a map hint; same for price with `hint_unknown_price`. *(depends on Q-1)*
- **AC8 (session only):** "Open now" and price reset to defaults on app restart / page reload (a stale "open now" from yesterday is confusing). *(Tech Lead decision — PO approves via PR)*
- **AC9 (empty / clear):** The empty states and "Clear filters" of US-2.1 AC5 apply.
- **AC10 (time of evaluation):** "Open now" is evaluated when the request runs; results are not re-evaluated while the screen stays open (a lot may close while shown). A new trigger (SPEC-001 BR-3) or filter change re-evaluates.

## 3. UX / UI
Figma: _TBD — required for DoR (Q-8)._ Text wireframe below is the Tech Lead proposal.

| Screen / element | Description |
|---|---|
| Filter bar (S2, S3) | One horizontal row directly **below** the SPEC-001 banner area and above the "Search this area" chip: segmented control All / Motorbike / Car · chip "Open now" · chip "Price ▾" (label shows the active preset, e.g. "≤ 10.000 đ") · "Clear filters" (only when a filter is active). Horizontally scrollable on narrow screens; touch targets ≥ 48 dp. Must never cover the tile attribution (SPEC-001 BR-13). |
| Price sheet | Bottom sheet, title `filter_price_title`, radio list of presets (BR-F9), "Apply" is implicit on tap; disabled state + `filter_price_needs_vehicle` when vehicle = All. |
| View toggle | Small FAB/button "List" / "Map" above the "My location" FAB on S2 and at the same place on S3. |
| S3 List view | Header (sort source, AC3), list of rows (US-2.2 AC4), cap hint at the end, state area for empty/error. No map tiles are loaded while S3 is shown. |
| Adjust mode (SPEC-001 US-1.3) | Filter bar and view toggle are hidden while adjust mode is active. |

**States (S2 and S3):** loading (spinner chip, previous results kept) · loaded · empty unfiltered (SPEC-001 keys) · empty filtered (`empty_filtered` / `empty_filtered_area` + Clear filters [+ Expand] + `hint_data_limited`) · error/offline (SPEC-001 banner + Retry) · cap hint · unknown-value hint (US-2.3 AC7). Banner priority of SPEC-001 §3 is unchanged; filter hints are not banners and never hide a banner.

## 4. Business rules
- **BR-F1 Server-side filtering:** all filters are RPC parameters; the 50-lot cap (SPEC-001 BR-2) applies **after** filtering, so a client-side filter of the nearest 50 would miss matching lots. *(Tech Lead decision — PO approves via PR)*
- **BR-F2 Filter change = repeat current search:** a filter change is a new trigger type **(f)** added to SPEC-001 BR-3: it repeats the current search with the same search point and the **same radius** (incl. an expanded 3 km), like BR-3 (e). It does not reset the radius to 1 km (D5 applies to position/area triggers only). *(Tech Lead decision — PO approves via PR)*
- **BR-F3 Filter storage (privacy):** filter values are not location data. Vehicle type is persisted on the device only; open-now and price are session-only. Filter values are never written to any table; they travel only as RPC parameters in the POST body together with the coordinates (SPEC-001 BR-10).
- **BR-F4 List = current result:** the list never queries on its own; it renders the latest `nearby_lots` result.
- **BR-F5 Display name:** a lot without a real name is shown as a generic, localised name by vehicle type — `lot_unnamed_motorbike` / `lot_unnamed_car` / `lot_unnamed_both` — followed by the address when known; the OSM placeholder text is never shown to users. Applies to the list, the mini card (SPEC-001 US-1.2 AC8) and a11y labels. Detection: see §5 and Q-5.
- **BR-F6 Unknown values (proposal, Q-1):** a lot with unknown opening hours **passes** the "open now" filter; a lot with unknown price for the selected type **passes** the price filter (lenient). Unknown lots are labelled (US-2.3 AC6) and keep the distance order (not ranked after known matches). Strict mode (unknown excluded) is supported by the RPC (`include_unknown = false`) but not exposed in the MVP UI.
- **BR-F7 Data-limited hint:** every filtered empty state shows `hint_data_limited`, because today most "no results" are data gaps, not real absence (§1.1). To be removed by the PO once data coverage is good.
- **BR-F8 Price / status display:** known values are always shown (list row, card); "unknown" labels are shown **only while the related filter is active** — otherwise 40 rows would all read "Price unknown · Hours unknown". *(Tech Lead decision — PO approves via PR)*
- **BR-F9 Price presets** (VND per visit, `per lượt`) *(assumption — PO to confirm, Q-6)*: motorbike: Free · ≤ 5,000 · ≤ 10,000; car: Free · ≤ 30,000 · ≤ 50,000. "Free" = `max_price = 0`. The price filter requires a selected vehicle type (US-2.3 AC2). Day/night, overnight and hourly tariffs are not modelled (§7).
- **BR-F10 Open-now evaluation:** evaluated **server-side** with the database time converted to `Asia/Ho_Chi_Minh` (UTC+7, no DST) — not the device clock or device time zone (tourists' phones may be set elsewhere). A range is open from its start (inclusive) to its end (exclusive); an end earlier than the start crosses midnight (e.g. 18:00–02:00 covers 01:00 of the next day); `24:00` is a valid end. *(Tech Lead decision — PO approves via PR)*
- **BR-F11 Price format:** vi `5.000 đ`, en `5,000 VND`; 0 → `price_free`. *(assumption — PO to confirm, Q-7)*
- **BR-F12 Customer-only lots:** no filter for them in the MVP; they are shown and labelled as in SPEC-001 BR-16 (§7).

## 5. Data & API
No new tables. All changes go through Supabase CLI migrations (ADR-0007) with explicit `GRANT`s; no SQL is written in this spec — the shapes below are the contract for supabase-dev.

### 5.1 Prerequisite (SPEC-001 v0.4)
`parking_lots.customers_only` and its RPC output field (SPEC-001 v0.4) exist in migration `20261128075707_add_customers_only.sql` (task #39, PR #42). It must be deployed to the cloud (`/deploy-db`) before the US-2.2 list label is released.

### 5.2 `nearby_lots` changes
US-2.1 and US-2.2 need **no** RPC change (`vehicle_type` exists). US-2.3 extends the RPC:

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| lat, lng, radius_m, vehicle_type | unchanged | | SPEC-001 §5 |
| `open_now` | boolean | false | true → exclude lots known to be closed now (BR-F10) |
| `max_price` | integer ≥ 0 | null | applies to the price of `vehicle_type`; **ignored when `vehicle_type` is null** |
| `include_unknown` | boolean | true | false → also exclude lots with unknown hours / price for the active filters (strict mode, not used by the MVP UI) |

| New output field | Type | Meaning |
|---|---|---|
| `price_motorbike`, `price_car` | integer, nullable | VND per visit; null = unknown; 0 = free |
| `open_status` | text | `open` / `closed` / `unknown`, always computed (filter on or off) |
| `has_name` | boolean | false when the lot has no real name (BR-F5) — only if Q-5 option B is chosen |

Implementation constraints for supabase-dev:
- Adding parameters changes the function signature: the migration must **drop the old 4-argument function** and create the new one (otherwise PostgREST sees two overloads), then `revoke … from public` and `grant execute … to anon, authenticated` again.
- Open-hours logic lives in a separate SQL helper (lot status at a given timestamp) so it can be SQL-tested with fixed times; the RPC calls it with the current time. The helper also needs `execute` for `anon`/`authenticated` (the RPC is `security invoker`).
- Filtering happens after `st_dwithin` and before `limit 50`; ordering unchanged (distance, then id). No new index needed for ≤ 5,000 lots (SPEC-001 NFR-2 check covers it).
- Response stays ≤ 20 KB at 50 lots (SPEC-001 NFR-2).

Example request (US-2.3):
```json
POST /rest/v1/rpc/nearby_lots
{ "lat": 10.3460, "lng": 107.0740, "radius_m": 1000, "vehicle_type": "motorbike",
  "open_now": true, "max_price": 5000, "include_unknown": true }
```
Example row (additional fields only):
```json
{ "price_motorbike": 5000, "price_car": null, "open_status": "unknown", "has_name": false }
```

### 5.3 `opening_hours` format (proposal — SPEC-003 owns the column)
The column exists (`jsonb`, "format defined in SPEC-003") but SPEC-003 is not written. US-2.3 cannot start without a format. *(Tech Lead proposal — to be adopted by SPEC-003; PO approves via PR)*
```json
{ "always_open": false,
  "week": { "mon": [["06:00", "22:00"]], "tue": [["06:00", "22:00"]], "sat": [["06:00", "12:00"], ["14:00", "24:00"]], "sun": [] } }
```
- Column `null` → hours **unknown**. `always_open: true` → open (24/7). A weekday missing from `week` or with `[]` → closed that day. Times `HH:MM`, 24 h; over-midnight per BR-F10.
- Public holidays / Tết exceptions: not modelled (§7).
- A validation check on the column (or in the admin process, SPEC-004) prevents malformed values.

### 5.4 Data import / data tasks (outside E2 stories — PO to schedule)
- **Importer** (`supabase/scripts/import-osm.mjs`): map the OSM `opening_hours` tag for the simple forms `24/7` and `Mo-Su HH:MM-HH:MM` (and day ranges) into §5.3; anything else → null with a log line. supabase-dev to check how many of the 40 OSM lots carry the tag (expected ≈ 0).
- **Unnamed lots (Q-5):** option A — `name` becomes nullable (check: null or non-blank), the importer writes null instead of the placeholder; option B — keep the placeholder and return `has_name` from the RPC. Option A also requires a client change (`ParkingLot.fromRpc` currently requires a non-null `name`) and a SPEC-001 §5 update.
- **US-4.4 survey:** to make US-2.3 useful, the survey sheet must capture per lot: vehicle types, price per visit per type, opening hours (§5.3), name. *(Tech Lead proposal for SPEC-004)*

### 5.5 RLS
Unchanged: `lots_public_read` (select for anon/authenticated). No writes from the client.

## 6. Non-functional
| ID | Requirement |
|---|---|
| NFR-F1 | Filter change → updated pins/list ≤ 2 s p75 on 4G mid-range Android (same measurement as SPEC-001 NFR-1); map → list switch ≤ 300 ms on the low-end device with 50 rows |
| NFR-F2 | Privacy/PDPL: SPEC-001 BR-10 and NFR-6 apply unchanged; filters add no new location transmission; no filter or location values in logs/Crashlytics |
| NFR-F3 | Accessibility: segmented options, chips and rows have semantics labels; active state announced (`a11y_filters_active`); touch targets ≥ 48 dp |
| NFR-F4 | Cost: no new service or package with a paid tier (ADR-0002); any new Flutter package must be permissively licensed (ADR-0012) |

**Localisation (vi/en; framework per SPEC-005)** — vi wording: PO to review (Q-7). `{…}` are placeholders. Reused SPEC-001 keys: `vehicle_motorbike`, `vehicle_car`, `btn_expand`, `btn_retry`, `error_load`, `hint_cap`, `empty_*`, `distance_*`, `label_customers_only`.
| Key | vi | en | Used in |
|---|---|---|---|
| filter_vehicle_all | Tất cả | All | US-2.1 AC1 |
| filter_open_now | Đang mở cửa | Open now | US-2.3 AC1 |
| filter_price | Giá | Price | US-2.3 AC1 |
| filter_price_title | Giá tối đa mỗi lượt | Max price per visit | price sheet |
| filter_price_any | Bất kỳ | Any | price sheet |
| filter_price_free | Miễn phí | Free | price sheet |
| filter_price_max | Tối đa {price} | Up to {price} | price sheet, chip label |
| filter_price_needs_vehicle | Chọn loại xe để lọc theo giá | Choose a vehicle type to filter by price | US-2.3 AC2 |
| btn_clear_filters | Xóa bộ lọc | Clear filters | US-2.1 AC5 |
| empty_filtered | Không có bãi xe phù hợp bộ lọc trong bán kính {km} km | No lots match your filters within {km} km | US-2.1 AC5 |
| empty_filtered_area | Không có bãi xe phù hợp bộ lọc trong khu vực này | No lots match your filters in this area | US-2.1 AC5 |
| hint_data_limited | Dữ liệu bãi xe ở Vũng Tàu chưa đầy đủ — chúng tôi đang bổ sung. | Parking data for Vũng Tàu is still incomplete — we're adding more. | BR-F7 |
| hint_unknown_hours | {n} bãi chưa có giờ mở cửa nhưng vẫn được hiển thị | {n} lots have no opening hours yet and are still shown | US-2.3 AC7 |
| hint_unknown_price | {n} bãi chưa có giá nhưng vẫn được hiển thị | {n} lots have no price yet and are still shown | US-2.3 AC7 |
| view_list / view_map | Danh sách / Bản đồ | List / Map | US-2.2 AC1 |
| list_sorted_from_user | Sắp xếp theo khoảng cách từ bạn | Sorted by distance from you | US-2.2 AC3 |
| list_sorted_from_centre | Sắp xếp theo khoảng cách từ điểm tìm kiếm | Sorted by distance from the search point | US-2.2 AC3 |
| lot_unnamed_motorbike | Bãi giữ xe máy | Motorbike parking | BR-F5 |
| lot_unnamed_car | Bãi đỗ ô tô | Car park | BR-F5 |
| lot_unnamed_both | Bãi giữ xe | Parking lot | BR-F5 |
| status_open / status_closed | Đang mở cửa / Đã đóng cửa | Open now / Closed | US-2.3 AC6 |
| status_hours_unknown | Chưa rõ giờ mở cửa | Hours unknown | US-2.3 AC6 |
| price_per_visit | {price}/lượt | {price}/visit | BR-F8, BR-F11 |
| price_free | Miễn phí | Free | BR-F11 |
| price_unknown | Chưa rõ giá | Price unknown | US-2.3 AC6 |
| a11y_filters_active | Đang bật {count} bộ lọc | {count} filters active | US-2.1 AC9 |
| a11y_list_row | {name}, {types}, {distance} | {name}, {types}, {distance} | US-2.2 rows ({distance} omitted when hidden) |

**Analytics events** (Firebase; collection off by default per SPEC-001 NFR-6; never coordinates, addresses or free text)
`filter_changed {filter: vehicle|open_now|price, value}` (price value = preset id, e.g. `moto_5000`), `filters_cleared {source: bar|empty_state}`, `filtered_empty {filters, radius_m, trigger}`, `view_toggled {view: map|list, count}`, `list_row_tapped {lot_id, position}`, `unknown_hint_shown {kind: hours|price, unknown_count, total}`. Existing `nearby_lots_loaded` gains `filters` (e.g. `vehicle=motorbike,open_now`) — useful to measure how often filters hit data gaps.

## 7. Out of scope
- Text / address / place search ("search" in the epic name means filtering the nearby search; free-text search is a later story — PO to decide if needed).
- Sorting by price or name; multi-select vehicle types; "closing soon"; capacity / availability filters (availability is US-6.7, SPEC-006).
- Hiding customer-only lots (BR-F12).
- Day/night, overnight, hourly or per-vehicle-size tariffs; public-holiday / Tết hours.
- Lot detail content (SPEC-003); editing prices/hours (SPEC-004 admin, SPEC-006 owner).
- Server-side storage of filter preferences or user profiles.

## 8. Test notes
Mock points: SPEC-001 §8 (MP-1 … MP-7). **Test data (local-only seed, supabase-dev; never pushed to cloud):** extend the SPEC-001 seed with lots near MP-1/MP-2 covering: motorbike-only, car-only, both; prices 0 / 5,000 / 10,000 / 30,000 / 60,000 and null per type; hours `always_open`, 06:00–22:00, over-midnight 18:00–02:00, closed on one weekday, `[]`, and null; ≥ 1 unnamed lot. Time-dependent cases run against the SQL helper with **fixed timestamps** (no waiting for real time).

| TC | Story/AC | Case |
|---|---|---|
| TC-2.1.1 | 2.1 AC1–AC3 | Motorbike → only motorbike + both lots; Car → car + both; All → all; network log shows `vehicle_type` in POST body |
| TC-2.1.2 | AC2, BR-F2 | Expand to 3 km, then change filter → request keeps 3 km and the same point |
| TC-2.1.3 | AC4 | Throttled network, change filter twice quickly → only the last response rendered |
| TC-2.1.4 | AC5, BR-F7 | MP-5 with Motorbike → `empty_filtered` + Clear filters + Expand + data hint; area search → `empty_filtered_area`, no Expand |
| TC-2.1.5 | AC6, BR-F3 | Select Car, restart / reload → Car preselected; value only in SharedPreferences/localStorage |
| TC-2.1.6 | AC7 | With Motorbike active: My location, Search this area, manual position, Retry → each request carries the filter |
| TC-2.1.7 | AC8 | MP-2 seed ≥ 60 motorbike lots → 50 returned + cap hint |
| TC-2.2.1 | 2.2 AC1–AC2 | Toggle map → list → map: same camera, same lots, no new request |
| TC-2.2.2 | AC3 | With GPS at MP-1: sorted by user distance, BR-15 format; consent declined: sorted by `distance_m`, distance hidden, centre header |
| TC-2.2.3 | AC4, BR-F5 | Unnamed lot shows generic name by type, never the OSM placeholder; customers-only label shown |
| TC-2.2.4 | AC5 | Tap row → `/lot/:id`; back → same scroll position |
| TC-2.2.5 | AC6 | Loading / empty / offline / cap states in list; Retry and Expand from list |
| TC-2.2.6 | AC7 | Mock movement ≥ 10 m → re-sort, no request; < 10 m → no change |
| TC-2.2.7 | AC9, NFR-F1 | 50 rows on low-end device: switch ≤ 300 ms, smooth scroll (profile build) |
| TC-2.3.1 | DB, BR-F10 | SQL helper at fixed times: inside/outside ranges, start inclusive, end exclusive, over-midnight next day, `24:00`, `always_open`, `[]`, null → unknown; UTC vs UTC+7 boundary (e.g. 23:30 UTC = 06:30 local) |
| TC-2.3.2 | DB | RPC: `open_now`, `max_price` per type, `max_price` ignored with null type, `include_unknown` true/false, cap after filtering, old 4-arg overload gone, anon can execute |
| TC-2.3.3 | 2.3 AC2 | Vehicle All → price presets disabled + hint; switch type with price active → price resets to Any |
| TC-2.3.4 | AC4–AC6, BR-F6, BR-F8 | Open now on: closed lot hidden, open shown, unknown shown with "Hours unknown"; labels hidden when filter off |
| TC-2.3.5 | AC7 | Unknown-count hint shows correct n |
| TC-2.3.6 | AC8 | Restart / reload → open now and price reset, vehicle kept |
| TC-2.3.7 | BR-F10 | Device time zone set to UTC−5 → open-now result unchanged (server time) |
| TC-2.3.8 | NFR-F2 | Traffic/analytics inspection: no coordinates in analytics, filters only in POST body |

## 9. Open questions — decided
**PO decision 2026-11-29 (PR #47 comment "Accept all recommendations"):** every recommendation below is accepted. In short: Q-1 option B (show unknown lots, labelled, with the hint) · Q-2 Sprint 2 = US-2.1 + US-2.2 + E4 data work; US-2.3 after US-4.4, threshold ≥ 30% of lots in Bãi Trước / Bãi Sau with hours/prices · Q-3 split into US-2.3a (5 SP) + US-2.3b (3 SP) · Q-4 keep car-only · Q-5 option A as a new E4 task (US-4.5) before US-2.2 · Q-6 presets as listed · Q-7 wording as drafted · Q-8 §3 text wireframe is enough for DoR · Q-9 §2 story wording adopted in the backlog · Q-10 no address search in the MVP.

- **Q-1 Unknown values in "open now" / price filters.** Options: (A) strict — hide unknown lots (today: every filter result is empty); (B) lenient — show unknown lots, labelled, plus the unknown-count hint; (C) lenient by default with a user switch "Include lots without info". **Recommendation: B** (BR-F6, US-2.3 AC6/AC7); the RPC keeps `include_unknown` so C or A can be added later without an API break.
- **Q-2 Sprint timing of US-2.3.** With 0 of 40 lots having hours or prices, the filters will exclude nothing at Sprint 2 review. **Recommendation:** Sprint 2 takes US-2.1 + US-2.2 (+ E4 data work, esp. US-4.4 with the survey fields of §5.4); US-2.3 is planned after US-4.4 has captured hours/prices for the pilot areas (e.g. ≥ 30% of lots in Bãi Trước / Bãi Sau — threshold PO to set).
- **Q-3 Re-estimate / split US-2.3.** **Recommendation:** split into US-2.3a "open now" (5 SP: format, helper, RPC, importer mapping, UI) and US-2.3b "price" (3 SP); otherwise re-estimate US-2.3 at 8 SP. US-2.1 stays 3, US-2.2 stays 5 (team to confirm in Planning Poker).
- **Q-4 OSM lots without vehicle hints are imported as car-only** (34 of 40), so the Motorbike filter shows only 6 lots. Options: keep car-only; treat untagged `amenity=parking` as "both"; mark vehicle type as unknown. **Recommendation:** keep car-only (no guessing — a wrong "motorbike OK" sends riders to the wrong place), show `hint_data_limited`, and verify vehicle types first in US-4.4.
- **Q-5 Display of unnamed lots (37 of 40).** **Recommendation:** BR-F5 generic name by vehicle type + address; implement detection via option A (nullable `name`, importer writes null) as a small E4 data task before US-2.2, and update SPEC-001 §5/US-1.2 AC8 in the same PR. Option B (`has_name` flag) is the fallback if the PO prefers no schema change.
- **Q-6 Price presets and model.** Confirm presets (motorbike Free / ≤ 5,000 / ≤ 10,000; car Free / ≤ 30,000 / ≤ 50,000 VND per visit) and that "per visit" is enough for the MVP. **Recommendation:** yes; day/night and overnight tariffs go to SPEC-003 / SPEC-006 later.
- **Q-7 Wording and formats.** Confirm the vi strings in §6, the price format (`5.000 đ` / `5,000 VND`) and the generic unnamed-lot names. **Recommendation:** accept as drafted; PO edits wording in the PR.
- **Q-8 Mockups (DoR).** Figma owner/date is still open (SPEC-001 §9 item 7). **Recommendation:** accept the §3 text wireframe for Sprint 2 DoR and review the real UI on the first PR's screenshots.
- **Q-9 Story wording.** The backlog stories US-2.1–2.3 lack the "so that" clause required by DoR. **Recommendation:** adopt the wording in §2 and update the backlog text.
- **Q-10 Free-text / address search.** Not in any E2 story. **Recommendation:** keep out of the MVP (§7); revisit after beta feedback.

## 10. Change history
| Version | Date | Change | By |
|---|---|---|---|
| 0.2 | 2026-11-29 | PO accepted all recommendations (PR #47): status Approved; §9 decisions recorded; US-2.3 split into US-2.3a/b; unnamed-lot fix = new US-4.5. | Main agent (for PO) |
| 0.1 | 2026-11-29 | Initial draft for Sprint 2 refinement: US-2.1–2.3 ACs, BR-F1–F12, RPC extension contract, `opening_hours` format proposal, data-gap analysis, l10n, analytics, TCs, Q-1–Q-10 | Tech Lead |
