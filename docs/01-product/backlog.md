# Product Backlog

> Source of truth for **content**; day-to-day status is tracked on the [GitHub Projects board](https://github.com/users/tandang2308/projects/1) (replaces Jira — MTG-2026-11-24-planning). Keep IDs identical in both.
> Estimates are initial (Fibonacci SP) — to be re-estimated by the team with Planning Poker.

| Status values | `New` · `Ready` · `In Sprint` · `Done` · `Dropped` |
|---|---|

## MVP

### E1 — Location & Map
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-1.1 | As a driver, I want to see my current position on a map, so that I can orient myself and find parking around me _(Sprint 1, #19)_ | 5 | In Sprint | SPEC-001 |
| US-1.2 | As a driver, I want to see nearby parking lots as pins on the map, so that I can quickly pick the closest suitable one _(Sprint 1, #20)_ | 8 | In Sprint | SPEC-001 |
| US-1.3 | As a driver, I want to adjust my position manually when GPS is inaccurate, so that nearby lots and distances are correct _(Sprint 1 stretch, #21)_ | 3 | In Sprint | SPEC-001 |
| US-1.4 | As a driver, I want to be asked for consent before the app uses my location, so that my personal data is protected (PDPL) _(Sprint 1, #18)_ | 3 | In Sprint | SPEC-001 |

### E2 — Search & Filter
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-2.1 | As a driver, I want to filter lots by vehicle type (motorbike / car), so that I only see lots where I can actually park my vehicle | 3 | New | SPEC-002 |
| US-2.2 | As a driver, I want a list of lots sorted by distance, so that I can compare nearby lots at a glance without tapping each pin. _Needs US-4.5 first._ | 5 | New | SPEC-002 |
| US-2.3a | As a driver, I want to filter by "open now", so that I don't drive to a lot that is closed. _Split from US-2.3 (PO, SPEC-002 Q-3). Plan after US-4.4 has hours for ≥ 30% of lots in Bãi Trước / Bãi Sau (Q-2)._ | 5 | New | SPEC-002 |
| US-2.3b | As a driver, I want to filter by price, so that I don't drive to a lot that is too expensive for me. _Split from US-2.3 (PO, SPEC-002 Q-3). Plan after US-4.4 has prices for ≥ 30% of lots in Bãi Trước / Bãi Sau (Q-2)._ | 3 | New | SPEC-002 |

### E3 — Lot Details
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-3.1 | As a driver, I want to see price, hours, photos and capacity of a lot | 5 | New | — |
| US-3.2 | As a driver, I want to tap "Navigate" to open Google/Apple Maps | 3 | New | — |

### E4 — Admin & Data
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-4.1 | As an admin, I want to import existing Vũng Tàu parking data from OpenStreetMap _(Done in PR #12)_ | 3 | Done | — |
| US-4.2 | As an admin, I want to add/edit/delete lots (via Supabase Studio) | 2 | New | — |
| US-4.3 | As an admin, I want to mark the "last verified" date of a lot | 2 | New | — |
| US-4.4 | As the team, we want to field-survey key areas (Bãi Sau, Bãi Trước, center…). _Note: priority up: OSM has only 40 lots, 37 unnamed, mostly tagged car (MTG-2026-11-24-po-decisions-2). Survey sheet must capture per lot: name, vehicle types, price per visit per type, opening hours (SPEC-002 §5.4)._ | 5 | New | — |
| US-4.5 | As a driver, I want unnamed lots shown with a clear generic name and address, so that a list of lots is readable. _`name` becomes nullable, the importer writes null instead of the placeholder, app shows the generic name; update SPEC-001 §5 / US-1.2 AC8 (SPEC-002 Q-5 option A, PO 2026-11-29). Before US-2.2._ | 2 | New | SPEC-002 |

### E5 — Platform
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-5.1 | As a user, I want the app in Vietnamese and English | 3 | New | — |
| US-5.2 | As a user, I want to give location consent and read the privacy policy. _Note: the minimal location consent screen moved to US-1.4 (Sprint 1) — MTG-2026-11-24-po-decisions; US-5.2 keeps the full privacy policy._ | 3 | New | — |

### E6 — Owner Portal
| ID | User story | SP | Status | Spec |
|---|---|---|---|---|
| US-6.1 | As an owner, I want to sign up (email/Google) and switch to owner mode | 3 | New | — |
| US-6.2 | As an owner, I want to claim an existing lot or register a new one | 5 | New | — |
| US-6.3 | As an owner, I want to upload verification documents and photos | 3 | New | — |
| US-6.4 | As an admin, I want to approve/reject owner claims | 3 | New | — |
| US-6.5 | As an owner, I want to edit my lot's price, hours and photos | 5 | New | — |
| US-6.6 | As an owner, I want to set live availability (available / almost full / full) with one tap | 3 | New | — |
| US-6.7 | As a driver, I want to see a "Verified" badge and the latest availability with its update time | 2 | New | — |

## Post-MVP (not prioritised yet)
| ID | Epic / idea | Notes |
|---|---|---|
| E7 | Monetization | Featured listing subscription first; VietQR transfer; needs business registration + e-invoice. _Tech note (PO, 2026-11-24): if E7 needs TypeScript server code (Supabase Edge Functions for payments/webhooks), evaluate the Effect library (https://effect.website, TypeScript-only; v4 maturity unknown) vs plain TypeScript via `/new-adr` before starting. Not adopted for the MVP — no TypeScript business logic today._ |
| E8 | Booking & payment | Commission model; MoMo/ZaloPay/VNPay |
| E9 | Reviews & user reports | "Lot is full", "price changed" |
| E10 | Dedicated admin web panel | Replace Supabase Studio. _Tech note: if built in TypeScript, include the Effect evaluation from E7 in its ADR._ |
| E11 | Store release | Google Play ($25) + App Store ($99/yr). _Native iOS app requested by the PO 2026-11-29 (#45): needs a Mac with Xcode (or paid macOS CI) and the Apple Developer account → new ADR (breaks the $0 MVP rule, ADR-0002). Until then iPhone users use the Web build._ |
| E12 | Multi-city expansion | Đà Lạt, Nha Trang, HCMC center. _PO 2026-11-29 (#44): goal widened to all of Vietnam; first scope the service area, a nationwide OSM import and Supabase free-tier limits (spec + ADR if it costs money)._ |
