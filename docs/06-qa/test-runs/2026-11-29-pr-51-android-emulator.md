# Test report: PR #51, US-1.3 Back cancels adjust mode, Cancel restores follow mode (Android) + re-check of PR #50

| Field | Value |
|---|---|
| Story | US-1.3 (SPEC-001 v0.4.3, US-1.3 AC5; also AC2, AC3) · re-check of US-1.2 AC4/AC6 fix from PR #50 (#30, O1 of the PR #50 run) |
| PR / branch / commit | PR #51 · `feature/US-1.3-adjust-back-follow` @ `1a3a576` (contains PR #50 `57bd25e` + `46bd4c1`, and PR #51 `845d4d7`) |
| Date | 2026-12-01 (started 2026-11-29, **interrupted and resumed**, see below) |
| Device | Android emulator Pixel_6, API 35, 1080×2400, density 420 (about 411 dp wide), gesture navigation. Debug build. App language en |
| Backend / data | **Local** Supabase, reached through `adb reverse tcp:55321`. Same seed as the PR #50 run (MP-1: 11 lots ≤ 1 km; MP-5: 0 ≤ 1 km, 66 ≤ 3 km, the 3 km search returns the nearest 50) |
| Tester | `qa-tester` (AI sub-agent) |
| Test cases | docs/06-qa/test-cases/E1.md v0.4.2: TC-1.3.19 (steps 1–3 + long-press entry + edge-swipe Back). Extra: Back order card / adjust mode, Confirm regression (TC-1.3.2 style), PR #50 O1 re-check (small / large pan after the Expand fit) |

Screenshots (file names below) are kept outside the repo, in the QA scratch folder
`C:\Users\ASUS\AppData\Local\Temp\claude\f12079f5240a4840\70292e64-5a57-4f17-83f8-5b3a85c2a4bb\scratchpad\pr51\`.

**How the run was set up**
- GPS from `adb emu geo fix` (MP-1 = 10.3460, 107.0740; MP-5 = 10.3400, 107.1150; from E1.md). The emulator sometimes drops a single fix, so each fix was sent twice.
- "Log" means the app line `nearby_lots loaded count=… radius_m=… trigger=…` from `adb logcat` (cleared before each step). No network inspector on Android: "no request" means no new log line.
- Follow mode was checked two ways: the FAB icon (filled = on, outline = off) and a GPS move of about 70 m (MP-1 → 10.3464, 107.0746): with follow on the camera moves with the dot, with follow off the dot moves and the pins stay. Pin positions were read with `uiautomator dump` (reference pin "TEST Bãi Trước 6" at MP-1, "TEST Bãi Sau 55" at MP-5).
- **Interrupted run:** steps 1–3 and the first part of step 4 were run on 2026-11-29 (screenshots `01`–`53`). The PC was then restarted before the report was written. On 2026-12-01 I restarted Docker, local Supabase (`npx supabase start`, local only), the emulator and `adb reverse`, re-installed the same APK (commit unchanged at `1a3a576`) and ran step 4 again in full (screenshots `60`–`76`). Results from the first session are reused only where a screenshot or log line proves them.
- Small pans with `adb shell input swipe`: a slow swipe of ≤ 30 px (1000 ms) is a **long-press** and opens adjust mode (seen in `42-pan-r30.png`; those first attempts were discarded). Pans were therefore sent with 400 ms. The system touch slop eats about 20 px, so the camera moves less than the swipe; the real move is measured from the reference pin.

## 1. Summary

| Result | Count | Cases / checks |
|---|---|---|
| Pass | 11 | TC-1.3.19 step 1 (Cancel) · step 2 (Back key) · step 2 (edge-swipe Back) · step 3 (pan first, Cancel) · extra: pan first, Back · long-press entry, Back · Back order card → app · no card in adjust mode · Confirm regression · PR #50 re-check: small pans · PR #50 re-check: large pans |
| Fail | 0 | none |
| Blocked | 0 | none |
| Not run | Parts | TC-1.3.19 on MA (real Android device) and the network-inspector part were not run (emulator only, log lines used instead) |

Automated: `flutter test test/adjust_position_test.dart test/location_controller_test.dart test/nearby_lots_test.dart` on `1a3a576`: **101/101 passed** (run by me on 2026-11-29). TC-1.3.19 is also covered by the widget tests in `adjust_position_test.dart`.

## 2. Results

| TC / check | Result | What I did | What I saw |
|---|---|---|---|
| TC-1.3.19 step 1 (P2), AC5 Cancel | **Pass** | Cold start at MP-1, waited for the load (follow on, filled FAB). Menu → "Set my position", dragged the map about 240/600 px, tapped Cancel. Then moved GPS about 70 m. | Start: log `count=11 radius_m=1000 trigger=position`, blue dot centred, filled FAB (`01-mp1-start.png`). Adjust mode: crosshair, hint "Move the map to your exact position", Cancel / Confirm; FAB and menu hidden (`03-adjust-mode.png`, `04-adjust-dragged.png`). After Cancel: adjust mode gone, camera back on the blue dot at the same zoom, filled FAB; the screen is identical to `01` (`05-after-cancel.png`). No log line. After the GPS move the camera followed the dot (reference pin moved from (142,1137) to (69,1187), dot still centred), so follow is really on (`06b-follow-check.png`). No request. |
| TC-1.3.19 step 2 (P2), AC5 Back key | **Pass** | GPS back on MP-1. Menu → "Set my position", dragged the map (camera now over the sea, `08-adjust-dragged2.png`), pressed `KEYCODE_BACK`. Then moved GPS about 70 m. | Adjust mode ended, the app stayed on the map (`topResumedActivity` = `vn.parkfinder.parkfinder/.MainActivity`), **no manual marker**, blue dot centred, filled FAB (`09-after-back.png`). No log line. GPS move: camera followed (pin (142,1137) → (72,1185)) (`10-follow-after-back.png`). |
| TC-1.3.19 step 2, edge-swipe Back (P2) | **Pass** | Same as above, but Back as a gesture: swipe from the left edge (x = 2 → 450 px, 250 ms). | The swipe was taken as system Back, not as a map drag: adjust mode ended, camera back on the dot (reference pin back at (142,1137)), filled FAB, app still in front, no request (`11-adjust-dragged3.png` → `12-after-edge-swipe.png`). |
| TC-1.3.19 step 3 (P2), pan first, Cancel | **Pass** | At MP-1 with follow on, panned the map (+200, −300 px, FAB turns outline). Menu → "Set my position", dragged (−240, −300 px), Cancel. Then moved GPS about 70 m. | After the pan: outline FAB, pin at (328,858) (`13-panned.png`). After Cancel: adjust mode gone, **outline FAB (follow off)**, the camera stayed where it was (it did not jump to the dot); pin at (105,579), i.e. the view left by the drag in adjust mode (`15-cancel-follow-off.png`). No request. GPS move: the dot moved, the pin stayed at (105,579), so follow is off (`16-follow-off-gps.png`). See O1 about which view "stays". |
| Extra: pan first, Back (P2) | **Pass** | Same as step 3, with `KEYCODE_BACK` instead of Cancel. | Same result as Cancel: adjust mode gone, app still on the map, follow off, camera unchanged (pin at (105,579)), no request (`20-panned-adjust-back.png`). |
| Extra: long-press entry, Back (P2), AC2 + AC5 | **Pass** | "My location" (log `count=11 radius_m=1000 trigger=position`, follow on, `17-mylocation.png`). Long-pressed (800,1700) for 1.2 s, then `KEYCODE_BACK`. | Long-press started adjust mode and moved the pressed point under the crosshair (blue dot moved by (−260, −500) px) (`18-longpress-adjust.png`). Back: adjust mode ended, app on the map, camera back on the dot, filled FAB, no manual marker, no request (`19-longpress-back.png`). |
| Back order: card → leave app (P2), US-1.2 AC8 + AC5 | **Pass** | Tapped the pin "TEST Bãi Trước 6" → card. Pressed Back, then Back again. | Card "TEST Bãi Trước 6 · Motorbike · 300 m" (`25-card-again.png`). 1st Back: card closed, app still in front (`26-back-closes-card.png`). 2nd Back: the app went to the background; `topResumedActivity` = `NexusLauncherActivity` (`27-back-leaves-app.png`). No request. |
| No card in adjust mode (P2) | **Pass** | a) Card open, then Menu → "Set my position". b) In adjust mode tapped the same pin. c) With no card open: adjust mode, tapped the pin, Back. | a) The card is hidden in adjust mode and the pin is no longer marked as selected (`22-adjust-with-card.png`, `31-A-adjust-card-hidden.png`). b) Tapping a pin in adjust mode shows **no** card and does not select it (`23-adjust-tap-pin.png`, `29-B-adjust-tap-pin.png`). c) After Back no card appears (`30-B-after-back.png`). But see O2: a card that was open **before** adjust mode comes back after Cancel / Back (`24-…`, `32-…`, `33-A-after-cancel.png`). |
| Confirm regression (P1), TC-1.3.2 style, AC3 | **Pass** | At MP-1 (follow on, no card): Menu → "Set my position", dragged the map 225 px up (≈ 200 m at zoom 16), Confirm. Then moved GPS about 70 m. | The blue dot is replaced by the manual marker at the crosshair point (semantics "Your position (set manually)"); exactly **one** log line `count=11 radius_m=1000 trigger=position`; FAB outline (follow off) (`34-confirm-before.png`, `35-confirm-after.png`). GPS move: manual marker and pins did not move, no request (AC4) (`36-confirm-gps-ignored.png`). |
| PR #50 re-check: small pans after the Expand fit (P1), AC4 / AC6 / BR-3 | **Pass** | Resumed session. Cold start at MP-5, tapped "Expand to 3 km". From the fitted view I panned and then panned back to the fit each time: right, left, up, down, diagonal, and a small right pan (the direction that showed the chip in the PR #50 run). | Start: log `count=0 radius_m=1000` + empty card + "Expand to 3 km" (`60-resume-mp5-start.png`). Expand: log `count=50 radius_m=3000 trigger=position`, map fitted to all lots + blue dot, cap hint shown, outline FAB (`61-resume-fit.png`, same view as `41-mp5-expanded.png` of the first session). Measured camera moves: **24 px right** (`72-pan-right-small.png`), 39 px right (`62-pan-right.png`), 59 px left (`64-pan-left.png`), 60 px up (`66-pan-up.png`), 60 px down (`68-pan-down.png`), 50/50 px diagonal (`70-pan-diag.png`). In **every** case: **no** "Search this area" chip, the cap hint "Showing nearest 50 — zoom in to see more" stays, no request. O1 of the PR #50 run (chip after a 20 px pan to the right) is fixed. |
| PR #50 re-check: large pans after the fit (P1) | **Pass** | From the fitted view: dragged 400 px right (camera moved 379 px = 35% of the width). Dragged back to the fit. Then dragged 400 px left. | 379 px right: "Search this area" shown, cap hint hidden (AC9 v0.4.1), no request (`74-large-pan-right.png`). Back at the fitted view: chip gone, cap hint back (`75-pan-back-to-fit.png`). Large pan left (towards and past the blue dot): "Search this area" shown, no request (`76-large-pan-left.png`). In the PR #50 run a 35% pan in this direction showed **no** chip; now both directions behave the same. |

## 3. Bugs

None found in the scope of PR #51.

## 4. Observations

- **O1 (step 3, which view "stays"):** With follow off, Cancel / Back keeps the camera where the user dragged it **in adjust mode**; it does not go back to the view from before adjust mode (pin (328,858) before adjust mode, (105,579) after Cancel). SPEC-001 AC5 says the previous position and pins are unchanged and, for follow off, says nothing about the camera; E1 TC-1.3.19 step 3 says "camera stays". I read "stays" as "no camera jump" and recorded Pass. See Q1.
- **O2 (card comes back after leaving adjust mode):** If a mini card is open when adjust mode starts, the card is hidden in adjust mode (as expected), but it **comes back** (pin selected again) after Cancel or Back (`32-A-after-back-card-back.png`, `33-A-after-cancel.png`). A pin tap in adjust mode is ignored and does not open a card later (`30-B-after-back.png`). The Back order still works: one more Back closes the restored card, the next one leaves the app. The spec is silent; see Q2.
- **O3 (chip threshold after the fit):** After the fix in `46bd4c1`, the threshold is measured from the fitted camera: a pan back to the fitted view hides "Search this area" again and brings the cap hint back (`75-…`). This matches BR-3 / AC6 / AC9 as written.
- **O4 (long-press vs. small slow drags):** A slow drag of ≤ 30 px over 1 s is a long-press and opens adjust mode (AC2), moving the pressed point under the crosshair (`42-pan-r30.png`). This is expected Flutter behaviour (movement below touch slop), not a bug; noted only because real users who rest a finger on the map will see adjust mode.
- **O5 (follow restore zoom):** After Cancel / Back with follow on, the zoom was the same as before adjust mode (screens `05`, `09`, `12`, `19` identical to `01`). Zoom changes inside adjust mode were not tested (pinch is not possible with `adb input`); see "Not run".
- **O6 (environment):** The 2026-11-29 session was cut by a PC restart. The resumed session used the same APK (same commit) and the same local data; the MP-5 fitted view was pixel-identical to the first session (`41-…` vs `61-…`).

**Not run:** pinch-zoom inside adjust mode followed by Cancel (AC5 "zoom unchanged" in that case) – needs two-finger input (real device or Android Studio multi-touch); TC-1.3.19 on MA (real device); request bodies via a network inspector.

## 5. Open questions

- **Q1 (O1):** With follow off, should Cancel / Back in adjust mode restore the camera to the view from before adjust mode, or keep the view the user dragged to (current behaviour)? SPEC-001 US-1.3 AC5 only defines the camera for the follow-on case.
- **Q2 (O2):** Should a mini card that was open before adjust mode come back after Cancel / Back (current behaviour), or stay closed? SPEC-001 is silent.

Environment left running: emulator Pixel_6 (app language en, wifi/data on, `adb reverse tcp:55321` active, GPS at MP-1, app open on the map at MP-1 with follow on) and local Supabase.
