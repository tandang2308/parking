# Test report: PR #43, US-1.2 UI fixes for #40 (attribution) and #41 (cap hint) (Android)

| Field | Value |
|---|---|
| Story | US-1.2 (SPEC-001 v0.4, BR-13, US-1.2 AC9) · bugs #40, #41 |
| PR / branch / commit | PR #43 · `feature/US-1.2-ui-fixes-40-41` @ `3880f7f` |
| Date | 2026-11-29 |
| Device | Android emulator Pixel_6, API 35, 1080×2400, density 420 (≈ 411 dp wide). Debug build. App language en and vi (per-app locale) |
| Backend / data | **Local** Supabase (122 lots, including the QA seed `TEST …` lots), reached through `adb reverse tcp:55321`. Tile config: build default (OpenFreeMap; the define file only holds Supabase settings) |
| Tester | `qa-tester` (AI sub-agent) |
| Test cases | docs/06-qa/test-cases/E1.md: TC-1.1.21; TC-1.2.6 (cap hint part, #41); regression smoke for the My location FAB, pin → card and the error banner Retry |

Screenshots (file names below) are kept outside the repo, in the QA scratch folder
`C:\Users\ASUS\AppData\Local\Temp\claude\f12079f5240a4840\70292e64-5a57-4f17-83f8-5b3a85c2a4bb\scratchpad\pr43\`.

**How the run was set up**
- GPS from `adb emu geo fix` (accuracy 5 m). MP-1, MP-2 and MP-6 are taken from E1.md.
- **Cap data check** (read-only `select` on the local DB): 73 lots are ≤ 1 km from MP-2 and 20 from MP-1. So at MP-2 the RPC hits the 50 cap (BR-2).
- "Log" means the app line `nearby_lots loaded count=… radius_m=… trigger=…` from `adb logcat`.
- Zoom 17 came from a double-tap. Zoom 15 came from "Go to Vũng Tàu" (TC-1.1.9: default centre at zoom 15). Zoom 16 is the default after the first fix.
- **Narrow-phone check for #41:** `wm density 540` (1080 px / 3.375 = **320 dp** logical width), first with font scale 1.0, then 1.3. Both were reset afterwards (density 420, font 1.0).
- **Offline:** `svc wifi/data disable` alone does not cut the local backend, because it is reached through `adb reverse`. I also removed the reverse while testing the error banner, then restored it.

## 1. Summary

| Result | Count | Cases / checks |
|---|---|---|
| Pass | 4 | TC-1.1.21 (#40) · #41 cap hint vi + en (TC-1.2.6 hint part / US-1.2 AC9) · regression: FAB "My location" · regression: pin → card, banner Retry |
| Fail | 0 | none |
| Blocked | 0 | none (the cap was reachable with local data at MP-2) |
| Not run | Parts only | TC-1.1.21 on other devices in the "All" matrix (LA, IS, DC); TC-1.1.21 "text equals the tile config" with a non-default `TILE_ATTRIBUTION` build (only the default build was run) |

Automated: `flutter test test/nearby_lots_test.dart` gave **27/27 passed**, run by me on `3880f7f`. The 320 px widget test (attribution left < 16 px; cap text does not exceed max lines, wraps, and stays inside the chip) covers #40 and #41 at widget level.

## 2. Results

| TC / check | Result | What I did | What I saw |
|---|---|---|---|
| TC-1.1.21 (P1), #40 | **Pass** | en, GPS MP-1. Checked the map at zoom 16 (first fix), at 17 (double-tap), with a mini card open at 17, in adjust mode (⋮ → "Set my position"), and with the out-of-area banner at MP-6. Then I tapped "Go to Vũng Tàu" (zoom 15, banner still shown) and opened a mini card at zoom 15 with the banner. Then vi at MP-2 (cap chip shown), and vi at 320 dp with font scale 1.3 and a card open. | In every state the attribution is at the **bottom-left** (x = 0, about y 2285–2335 px) and reads exactly **"OpenFreeMap © OpenMapTiles Data from OpenStreetMap"**. The uiautomator semantics label is the same text. It is never covered. The card ends at y ≈ 2210 and the FAB at ≈ 2210 (`04-card-zoom17.png`, `09-zoom15-banner-card.png`). The adjust buttons Cancel / Confirm end at ≈ 2210 (`06-adjust.png`). The banners are at the top (`07-mp6-banner.png`, `08-zoom15-banner.png`). Zoom 16 / 17: `02-map-mp1.png`, `03-zoom17.png`. **Not translated**: the same text in vi (`11-vi-cap-mp2-tiles.png`). At 320 dp with font 1.3 the text wraps to 2 lines across the full width. It still sits below the FAB and card, with no overlap (`13-…`, `14-vi-320dp-font130-card.png`). |
| #41 cap hint, vi (TC-1.2.6 hint part, US-1.2 AC9) (P2) | **Pass** | App language vi, GPS MP-2, cold start. Repeated at 320 dp (font 1.0 and 1.3). | Log `nearby_lots loaded count=50 radius_m=1000 trigger=position`. Chip **"Đang hiển thị 50 bãi gần nhất — phóng to để xem thêm"** (semantics label = the full text, §6 `hint_cap`). 411 dp: 2 lines, centred, whole text readable, nothing cut off (`10-vi-cap-mp2.png`, `11-vi-cap-mp2-tiles.png`). 320 dp: 2 lines (`12-vi-cap-320dp.png`). 320 dp + font 1.3: 3 lines, all readable (`13-vi-cap-320dp-font130.png`). The chip does not overlap the ⋮ menu button. |
| #41 cap hint, en (P2) | **Pass** | App language en, GPS MP-2, cold start. | `count=50`. **"Showing nearest 50 — zoom in to see more"** on one line, fully visible (`15-en-cap-mp2.png`). |
| Regression: FAB "My location" (P2) | **Pass** | a) At MP-1, GPS moved to MP-6, tapped the FAB. b) At MP-2, panned the map away, then tapped the FAB. | a) Camera moved to MP-6, blue dot shown, out-of-area banner (`07-mp6-banner.png`). b) While panned, the FAB icon changes to the outline (follow off) and "Search this area" shows (`20-panned.png`). After the tap: camera back on the blue dot at MP-2, follow icon filled, **one** log line `count=50 radius_m=1000 trigger=position` (`21-fab-back.png`). |
| Regression: pin tap → card (P2) | **Pass** | Tapped single pins at zoom 17 (MP-1), at zoom 15 (with the banner) and at MP-2 (vi, 320 dp, font 1.3). | Mini cards "TEST Bãi Trước 3 · Motorbike · 150 m" (`04-…`), "TEST Bãi Trước 7 · Car · 62.6 km" (distance from GPS at MP-6, BR-11) (`09-…`), and "TEST Bãi Sau 33 · Xe máy · 430 m" (`14-…`). The tapped pin is enlarged. |
| Regression: error banner Retry (P2) | **Pass** | At MP-2: wifi + data off and `adb reverse` removed. Tapped My location to trigger a load. Restored `adb reverse` and tapped "Retry". | Log `nearby_lots error: network-_ClientSocketException`. Banner "Can't load parking lots" + "Retry" at the top. The cap chip moves below the banner, with no overlap (`16-offline-error-banner.png`, `18-offline-error-2.png`). After Retry: log `nearby_lots loaded count=50 radius_m=1000 trigger=position`, banner gone (`19-after-retry-2.png`). (In a first attempt I turned wifi back on before tapping. The banner was already gone, probably the auto-retry on reconnect, but I had cleared logcat too late to prove it. So that attempt is not counted, see O2.) |

## 3. Bugs

None found in the scope of PR #43.

## 4. Observations

- **O1 (BR-17, outside this PR):** With the app language **vi**, some map labels are English OSM names, for example "Thi Sach Street", "Su Van Hanh Street", "Lac Long Quan Street", "University of Mining & Geology - Vung Tau campus" (`11-vi-cap-mp2-tiles.png`, `20-panned.png`). Others are Vietnamese ("Đài liệt sĩ", "Thùy Vân"). BR-17 (SPEC-001 v0.4) says vi → OSM `name`. The spec changelog says BR-17 is a follow-up task that is not implemented yet, so this is expected for now. TC-1.1.33 should be run when that task lands. _Main-agent note: BR-17 was implemented in PR #42 (task #39), which was not part of the tested branch (`3880f7f` was based on main before #42 merged). So this is expected for this build; run TC-1.1.33 on current main._
- **O2 (Retry / auto-retry):** In the first offline attempt, turning wifi + data back on (with `adb reverse` already restored) removed the error banner before I tapped Retry. This fits the auto-retry in E1.md, but I have no log line for it (logcat was cleared after the reload). It was not tested on purpose.
- **O3 (info):** Android Back while a mini card is open leaves the app (it goes to the home screen) and does not close the card first. The spec says nothing about system Back (see Q1).
- **O4 (info):** The cap chip stays while the error banner is shown and while the map is panned far away from the pins (`16-…`, `20-panned.png`). This matches AC9 as written (the hint follows the last RPC result).
- **O5 (info):** At 320 dp with font scale 1.3, the card's lot name wraps to 2 lines ("TEST Bãi / Sau 33") and the card grows upward. It still ends above the attribution.

## 5. Open questions

- **Q1 (O3):** Should Android Back close an open mini card (or the lot sheet) before it leaves the app? SPEC-001 is silent on system Back.
- **Q2 (O4):** Should the cap hint hide while the lots error banner is shown, or after the user pans away (so "Search this area" is shown)? AC9 only covers when it appears.

Environment left running: emulator Pixel_6 (app language en, density and font scale reset, wifi/data on, `adb reverse tcp:55321` active) and local Supabase.
