# Test report: PR #49, US-1.2 Back closes the mini card and cap hint hidden after a pan or an error (Android)

| Field | Value |
|---|---|
| Story | US-1.2 (SPEC-001 v0.4.1, US-1.2 AC8, AC9) · BR-17 (US-1.1, from PR #42) |
| PR / branch / commit | PR #49 · `feature/US-1.2-back-closes-card-cap-hint` @ `6e3b0ec` (based on main, so it includes PR #42 BR-17 and PR #43) |
| Date | 2026-11-29 |
| Device | Android emulator Pixel_6, API 35, 1080×2400, density 420 (about 411 dp wide), gesture navigation. Debug build. App language en and vi (per-app locale) |
| Backend / data | **Local** Supabase, reached through `adb reverse tcp:55321`. Tile config: build default (OpenFreeMap vector; the define file only holds Supabase settings) |
| Tester | `qa-tester` (AI sub-agent) |
| Test cases | docs/06-qa/test-cases/E1.md v0.4: TC-1.2.35, TC-1.2.36, TC-1.1.33. Regression smoke: FAB "My location", attribution, adjust mode enter/cancel |

Screenshots (file names below) are kept outside the repo, in the QA scratch folder
`C:\Users\ASUS\AppData\Local\Temp\claude\f12079f5240a4840\70292e64-5a57-4f17-83f8-5b3a85c2a4bb\scratchpad\pr49\`.

**How the run was set up**
- GPS from `adb emu geo fix`. MP-1 and MP-2 are taken from E1.md.
- "Log" means the app line `nearby_lots loaded count=… radius_m=… trigger=…` (or `nearby_lots error: …`) from `adb logcat`.
- **Data check** (read-only `select` on the local DB): **82** lots in total. 66 are ≤ 1 km from MP-2 and 11 from MP-1. So MP-2 still hits the 50 cap (BR-2). The previous run (PR #43) had 122 lots, 73 at MP-2 and 20 at MP-1. The local data changed between the runs (see O5).
- **Offline:** `svc wifi/data disable` alone does not cut the local backend, because it is reached through `adb reverse`. I also removed the reverse (`adb reverse --remove tcp:55321`) to make the request fail, then restored it.
- **Language switch:** `adb shell cmd locale set-app-locales vn.parkfinder.parkfinder --locales vi|en` (Android per-app language).
- Back: `adb shell input keyevent KEYCODE_BACK`. Back gesture: `adb shell input swipe 2 1200 400 1200 300` (swipe in from the left edge).

## 1. Summary

| Result | Count | Cases / checks |
|---|---|---|
| Pass | 6 | TC-1.2.35 · TC-1.2.36 · TC-1.1.33 · regression: FAB "My location" · regression: attribution bottom-left · regression: adjust mode enter/cancel |
| Fail | 0 | none |
| Blocked | 0 | none |
| Not run | Parts only | TC-1.2.35 on AE (Android emulator Web) is not applicable here; TC-1.2.36 and TC-1.1.33 on DC (desktop Chrome / Web) were not run, because this run was on Android only |

Automated: `flutter test test/nearby_lots_test.dart` gave **29/29 passed**, run by me on `6e3b0ec`. This includes the new widget test "AC8 (PO 2026-11-29, QA Q1): system Back closes the mini card first and keeps the map".

## 2. Results

| TC / check | Result | What I did | What I saw |
|---|---|---|---|
| TC-1.2.35 (P2), AC8 Back | **Pass** | en, GPS MP-2. Tapped a single pin to open the mini card, pressed Back (keyevent), then pressed Back again. I repeated this with the Android **back gesture** (edge swipe) instead of the key. | Card "TEST Bãi Sau 42 · Motorbike · 490 m", pin enlarged (`02-card-open.png`). 1st Back: the card closes and the pin returns to normal size. The map, camera, cap hint and pins are unchanged. `MainActivity` is still the top resumed activity. **No** `nearby_lots` request was logged (`03-after-back1.png`). 2nd Back: the app leaves to the launcher (`topResumedActivity = NexusLauncherActivity`, `04-after-back2.png`). Gesture: the card closed and the app stayed (`05-card-open-again.png` → `06-after-gesture-back.png`, MainActivity still on top). |
| TC-1.2.36 (P3), AC9 cap hidden | **Pass** | en, GPS MP-2. 1) Loaded (cap hint shown). 2) Swiped the map horizontally about 450 px. 3) Went offline (wifi + data off, reverse removed), panned again, tapped "Search this area". 4) Restored `adb reverse` only (no connectivity change, so no auto-retry), tapped "Retry". | 1: log `count=50 radius_m=1000 trigger=position`, chip "Showing nearest 50 — zoom in to see more" (`01-mp2-start.png`, `07-fab-recentre.png`). 2: the chip slot now shows "Search this area" and the **cap hint is hidden**. No request on pan (`08-panned.png`). 3: log `nearby_lots error: network-_ClientSocketException`. Banner "Can't load parking lots" + "Retry". The old pins stay in the same places. **No cap hint**, and no "Search this area" (`11-offline-search-error.png`; same pins as `10-panned-offline.png`). 4: log `nearby_lots loaded count=50 radius_m=1177 trigger=area`. Banner gone, **cap hint shown again** (`12-after-retry.png`). |
| TC-1.2.36 extra (AC9, error without a pan) | **Pass** (extra check) | At MP-2 with follow on: went offline (reverse removed, wifi/data still off), tapped My location. Then I restored the reverse and turned wifi + data on. | Log `error: network-…`. Error banner shown, cap hint hidden, pins kept (`13-offline-fab-error.png`). After reconnect, **one** auto-retry: log `count=50 radius_m=1000 trigger=position`. Banner gone, cap hint back, without a tap (`14-online-autoretry.png`). This matches AC5 auto-retry. |
| TC-1.1.33 (P2), BR-17 | **Pass** | GPS MP-1. a) en (cold start): zoom 16 and zoom 17 (double-tap). b) Switched to vi with `set-app-locales` while the app was open. c) Force-stopped and relaunched in vi: zoom 16 and 17. d) Switched back to en, relaunched, zoom 17. | a) en labels use English names where OSM has them: "Front Beach Park", "FRONT BEACH", "Coconut Bay", "Vinh Nghiem Buddhist Temple", "Vung Tau Book Street", "Triangle Park", "Xom Luoi Market", "Chau Thanh Secondary School", "Truong Vinh Ky Street" (`15-en-mp1-z16.png`, `16-en-mp1-z17.png`). Places without an English name fall back to the local name and are never empty: "Quang Trung", "Lê Lợi", "Thống Nhất", "Hạ Long", "Cảng tàu khách Vũng Tàu", "Đảng ủy phường Vũng Tàu" (step 3). b) The app UI changed to vi at once ("Tìm trong khu vực này"), but **map labels stayed English** until the next style load (`17-vi-live-switch.png`). This matches BR-17: "a locale change applies on the next map/style load". c) vi labels use the local Vietnamese names: "BÃI TRƯỚC", "Công viên Bãi Trước", "Vịnh Hàng Dừa", "Chùa Vĩnh Nghiệm", "Đường Sách Vũng Tàu", "Công viên Tam Giác", "Chợ Xóm Lưới", "Trương Vĩnh Ký" (`18-vi-mp1-z16.png`, `19-vi-mp1-z17.png`). d) English names are back ("Front Beach Park", "FRONT BEACH") (`20-en-again-mp1-z17.png`). |
| Regression: FAB "My location" (P2) | **Pass** | a) MP-2, after a back-gesture swipe that turned follow off: tapped the FAB. b) MP-1, after a double-tap zoom (follow off, "Search this area" shown): tapped the FAB. | a) Camera back on the blue dot, follow icon filled, one log `count=50 radius_m=1000 trigger=position` (`07-fab-recentre.png`). b) Camera back on MP-1 at the default zoom, follow icon filled, "Search this area" gone, one log `count=11 radius_m=1000 trigger=position` (`21-fab-mp1.png`). |
| Regression: attribution bottom-left (P2) | **Pass** | Checked every screenshot of this run: map only, card open, cap hint, error banner, adjust mode, vi and en. | Always at the bottom-left (x = 0, about y 2285–2335 px). The text is exactly "OpenFreeMap © OpenMapTiles Data from OpenStreetMap". It is not translated in vi and never covered. The card and the adjust buttons end above it (`02-…`, `19-…`, `23-adjust-mode.png`). |
| Regression: adjust mode enter/cancel (P2) | **Pass** | en, MP-1: ⋮ → "Set my position" → "Cancel". | Menu item "Set my position" (`22-menu.png`). Adjust mode: crosshair pin at the centre, hint "Move the map to your exact position", Cancel / Confirm (`23-adjust-mode.png`). Cancel: back to the normal map, blue dot and pins unchanged, **no** `nearby_lots` log (`24-adjust-cancel.png`). |

## 3. Bugs

None found in the scope of PR #49.

## 4. Observations

- **O1 (Back in adjust mode, outside AC8):** In adjust mode (menu → "Set my position"), system Back leaves the app at once (to the launcher). It does not cancel adjust mode first (`25a-adjust-before-back.png` → launcher, `topResumedActivity = NexusLauncherActivity`). SPEC-001 v0.4.1 only defines Back for the mini card. See Q1.
- **O2 (follow after Cancel):** Before adjust mode the FAB icon was filled (follow on). After "Cancel" it is the outline icon (follow off) (`22-menu.png` vs `24-adjust-cancel.png`). Position and pins were unchanged and no request was sent, so US-1.3 AC5 is met. The spec does not say whether follow mode should come back after Cancel. See Q2.
- **O3 (back gesture moves the map slightly):** After the edge-swipe back gesture, the card closed. The map had also shifted by about 1–2 px and follow mode turned off (outline FAB icon, `06-after-gesture-back.png`). This may come from the synthetic `adb input swipe` (the touch starts at x = 2, inside the map) and not from a real finger gesture. Low impact. It should be checked on a real device.
- **O4 (labels in vi that look English):** In vi a few labels are still English or Latin text, for example "Petro House Vũng Tàu", "Circle K", "BBQ World", "TGG Disco Club", "Vung Tau Hash House Harriers (VH3)" (`18-…`, `19-…`). This is expected under BR-17: their OSM `name` itself is in that language. Street names were all Vietnamese in vi.
- **O5 (test data changed):** The local DB now has 82 lots (11 within 1 km of MP-1, 66 of MP-2). The PR #43 run on the same day had 122 lots (20 / 73). The `supabase_db_parking` container had restarted about 10 minutes before this run started. The MP-2 cap (≥ 50) still holds, so no case was blocked. The E1 entry criterion data (≥ 60 lots around MP-2) is still met (66).
- **O6 (keep-alive while "offline"):** The first "Search this area" tap right after `svc wifi/data disable` + `reverse --remove` still **succeeded** (log `count=50 radius_m=1177 trigger=area`, `09-area-search-ok-keepalive.png`), probably on an already open connection. The next tap failed as expected. This was not counted as a result. It also showed that the cap hint comes back after a successful area search with 50 results (AC9 "returns with the next successful result of 50").

## 5. Open questions

- **Q1 (O1):** Should system Back in adjust mode (US-1.3) cancel adjust mode first, like it closes the mini card, instead of leaving the app? SPEC-001 is silent.
- **Q2 (O2):** After "Cancel" in adjust mode, should follow mode return to what it was before (on), or stay off? US-1.3 AC5 only says that position and pins are unchanged.

Environment left running: emulator Pixel_6 (app language en, density 420, wifi/data on, `adb reverse tcp:55321` active, GPS at MP-1) and local Supabase.
