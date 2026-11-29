# Test report: PR #50, US-1.2 "Expand to 3 km" zooms out to show the found lots (bug #30) (Android)

| Field | Value |
|---|---|
| Story | US-1.2 (SPEC-001 v0.4.2, US-1.2 AC4; also AC5, AC6, AC8, AC9) · bug #30 |
| PR / branch / commit | PR #50 · `feature/US-1.2-expand-fits-lots` @ `57bd25e` (stacked on PR #49 `6e3b0ec`) |
| Date | 2026-11-29 |
| Device | Android emulator Pixel_6, API 35, 1080×2400, density 420 (about 411 dp wide), gesture navigation. Debug build. App language en |
| Backend / data | **Local** Supabase, reached through `adb reverse tcp:55321`. Tile config: build default (OpenFreeMap vector; the define file only holds Supabase settings) |
| Tester | `qa-tester` (AI sub-agent) |
| Test cases | docs/06-qa/test-cases/E1.md v0.4.1: TC-1.2.3 (new expected result), Expand + offline/Retry (AC4 + AC5). Regression: start at MP-1 (no zoom-out), TC-1.2.7 pin → card, TC-1.2.35 Back closes the card |

Screenshots (file names below) are kept outside the repo, in the QA scratch folder
`C:\Users\ASUS\AppData\Local\Temp\claude\f12079f5240a4840\70292e64-5a57-4f17-83f8-5b3a85c2a4bb\scratchpad\pr50\`.

**How the run was set up**
- GPS from `adb emu geo fix`. MP-1 (10.3460, 107.0740) and MP-5 (10.3400, 107.1150) are taken from E1.md.
- "Log" means the app line `nearby_lots loaded count=… radius_m=… trigger=…` (or `nearby_lots error: …`) from `adb logcat`. No network inspector on Android: "one request" means one log line.
- **Data check** (read-only `select` on the local DB): 82 lots in total. MP-5: **0** lots ≤ 1 km and **66** lots ≤ 3 km (nearest 1546 m, farthest 2693 m). So MP-5 still meets the E1 entry criterion and was used as is. Because 66 > 50, the 3 km search hits the BR-2 cap and returns the nearest 50. MP-1: 11 lots ≤ 1 km.
- **Offline:** as in the PR #49 run, `svc wifi/data disable` alone does not cut the local backend (it is reached through `adb reverse`), so I also removed the reverse (`adb reverse --remove tcp:55321`) and restored it afterwards.
- **Zoom 16 check** at MP-1: lot "TEST Bãi Trước 6" is 300 m due west of MP-1 (DB) and 335 px left of the blue dot on screen. That is 0.895 m/px, which is the zoom-16 scale at this latitude and density.

## 1. Summary

| Result | Count | Cases / checks |
|---|---|---|
| Pass | 6 | TC-1.2.3 · Expand offline → error → Retry fits · extra: Expand offline → auto-retry on reconnect fits · regression: MP-1 start without zoom-out · regression: pin tap → card (TC-1.2.7) · regression: Back closes the card (TC-1.2.35) |
| Fail | 0 | none |
| Blocked | 0 | none |
| Not run | Parts only | TC-1.2.3 on DC (desktop Chrome / Web) and the network-inspector part (request body) were not run, because this run was on Android only. The radius and trigger come from the app log. |

Automated: `flutter test test/nearby_lots_test.dart` gave **30/30 passed**, run by me on `57bd25e`. This includes the new widget test "AC4 / TC-1.2.3 (#30): Expand zooms out so the search point and all lots found within 3 km are on screen".

## 2. Results

| TC / check | Result | What I did | What I saw |
|---|---|---|---|
| TC-1.2.3 (P1), AC4 / BR-1 / D5 | **Pass** | en, GPS MP-5, cold start. 1) Waited for the first load. 2) Tapped "Expand to 3 km", waited 4 s. Then I sent two more GPS fixes (MP-5 and a point about 15 m away) and waited 10 s. 3) Put GPS back on MP-5 and tapped "My location". | 1: log `count=0 radius_m=1000 trigger=position`. Card "No parking lots within 1 km" + "Expand to 3 km", blue dot centred, FAB filled (follow on) (`01-mp5-start.png`). 2: log `count=50 radius_m=3000 trigger=position`. The empty message is gone. **The map zoomed out**: the blue dot is on the right (about x 975) and all lots are on the left, as 1 car pin + clusters 9 + 14 + 15 + 3 + 8 = **50 = all returned lots**, with no panning. Every marker sits between y ≈ 950 and 1410 px. That is well below the top chip (ends at y ≈ 282) and above the FAB (starts at y ≈ 2065). The FAB shows the outline icon (follow off). The chip slot shows the cap hint "Showing nearest 50 — zoom in to see more" (AC9, 50 = cap), and **no** "Search this area" (`02-after-expand.png`). After the GPS fixes the blue dot moved a few px, the **camera stayed** and no new log line appeared (`03-after-gps-update.png`). 3: log `count=0 radius_m=1000 trigger=position`. The camera is back on the blue dot with the same view as the cold start. The empty card + "Expand to 3 km" are back and the FAB is filled again (`04-my-location.png`). Over the whole case exactly one request per trigger (3 log lines). |
| AC4 + AC5: Expand offline → error → Retry (P1) | **Pass** | From the empty state of step 3 above: wifi + data off, reverse removed, tapped "Expand to 3 km". Then I restored the reverse only (no connectivity change, so no auto-retry) and tapped "Retry". Afterwards I turned wifi + data back on and waited 8 s. | Expand: log `nearby_lots error: network-_ClientSocketException`. Banner "Can't load parking lots" + "Retry". The camera did **not** move (no fit on error) and there was no crash (`05-offline-expand-error.png`). Retry: log `count=50 radius_m=3000 trigger=position` (same radius as the failed Expand, AC5). Banner gone, and the map is **fitted** to the same view as `02` with all 50 lots + blue dot visible, follow off, cap hint shown (`06-retry-fit.png`). Reconnecting wifi/data afterwards started **no** auto-retry (no new log line); the last request had succeeded, so that is correct. |
| Extra: Expand offline → auto-retry fits (AC4 + AC5) | **Pass** (extra check) | "My location" (empty state again), then offline (wifi + data off, reverse removed), tapped Expand. Then restored the reverse and turned wifi + data on. | Log `error: network-…`, error banner, camera unchanged (`07-offline-expand-error2.png`). After reconnect there was **one** automatic retry: log `count=50 radius_m=3000 trigger=position`. The banner is gone and the map is fitted to all 50 lots + blue dot (`08-autoretry-fit.png`). |
| Regression: MP-1 start, no zoom-out (P1) | **Pass** | Force-stopped the app, GPS MP-1, launched, then took screenshots 2 s and 10 s after the load. | Log `count=11 radius_m=1000 trigger=position` (one line). Camera centred on the blue dot at **zoom 16** (scale check above). FAB filled (follow on). The two screenshots are the same, so no zoom-out or other camera move happened. 9 markers are visible for 11 lots, so some lots lie off screen, as before this PR (`11-mp1-start.png`, `12-mp1-after-10s.png`). |
| Regression: TC-1.2.7 pin → card (P1) | **Pass** | MP-1: tapped the single green pin west of the dot. | The pin got bigger. Card "TEST Bãi Trước 6 · Motorbike · 300 m >" at the bottom, left of the FAB. The camera did not move and there was no request (`13-mp1-card.png`). |
| Regression: TC-1.2.35 Back closes the card (P2) | **Pass** | With the card open, pressed Back (`KEYCODE_BACK`). | The card closed and the pin went back to normal size. The map is unchanged and there was no request. `topResumedActivity` is still `vn.parkfinder.parkfinder/.MainActivity` (`14-mp1-after-back.png`). |

## 3. Bugs

None found in the scope of PR #50.

## 4. Observations

- **O1 ("Search this area" right after the fit):** The fit moves the camera, but the BR-3 reference point stays the search point (MP-5), which now sits near the right edge. It is about 435 px (40% of the width) away from the map centre. The reference zoom is set to the fitted zoom, because the fit is a programmatic move. As a result, the chip threshold depends on which way the user pans:
  - A **tiny pan** of about 20 px to the right (westward) right after the fit at once shows "Search this area" and hides the cap hint (`10a-fit-again.png` → `10-tiny-pan-after-fit.png`).
  - A pan of about 380 px (35% of the width) the other way, towards the blue dot, shows **no** chip, because the map centre gets closer to the search point (`09-pan-after-fit.png`).

  This follows BR-3 as written ("map centre moved … > 30% … from the last search centre"). Still, it does not fit the intent of AC6 ("the user pans or zooms beyond BR-3's threshold"), because the user moved only 20 px. No request was made in either case, so AC6 "never reloaded automatically" holds. See Q1.
- **O2 (the fit includes only the 50 capped lots):** 66 lots lie within 3 km of MP-5, but the RPC returns the nearest 50 (BR-2). The fit covers those 50 and the cap hint is shown, so this is as specified. I did not check by name which 50 were returned. The log count (50) and the cluster sum (50) match.
- **O3 (follow off after the fit, FAB icon):** After the fit, the FAB shows the outline icon (follow off). A GPS update does not pull the camera back. "My location" returns to the close view and follow mode turns on. This matches SPEC-001 v0.4.2 AC4.
- **O4 (keep-alive while "offline"):** The first Expand tap after `svc wifi/data disable` + `reverse --remove` still **succeeded** (log `count=50 radius_m=3000`, `07a-keepalive-expand-ok.png`). The next "My location" also succeeded (`07b-fab-offline.png`), probably over an already open connection. After waiting about 20 s, the next Expand failed as expected (`07-…`). Same effect as O6 in the PR #49 run. These were not counted as results. They did show once more that a successful Expand fits the camera.
- **O5 (fit margins):** The search point (blue dot) is about 105 px (≈ 40 dp) from the right edge, which matches the 40 dp side padding in the PR. Pins are well clear of the top chip and the FAB at MP-5. The data here lies in a wide, flat band, so the width sets the zoom. A tall, narrow spread (top/bottom padding 140 dp) was not tested on the device; the widget test covers lots north and south of the centre.

## 5. Open questions

- **Q1 (O1):** After the Expand fit, should the "Search this area" threshold (BR-3) be measured from the **fitted camera** (centre and zoom after the fit) instead of from the search point? Today a 20 px pan in one direction shows the chip, while a 35% pan in the other direction does not. SPEC-001 is silent on programmatic camera moves that leave the search point off-centre. (Q-QA-12 defined the threshold only for user pans away from a centred search.)

Environment left running: emulator Pixel_6 (app language en, wifi/data on, `adb reverse tcp:55321` active, GPS at MP-1, app open on the map at MP-1) and local Supabase.
