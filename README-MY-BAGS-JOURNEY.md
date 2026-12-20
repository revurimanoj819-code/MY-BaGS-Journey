# MY BaGS Journey — South India Edition (v2)

**Designed & developed by Mr. Munnuru Bhavani Prasad and Mr. Revuri Manoj.**

## What's new in v2
- **Home search bar** — type a state, district or place; suggestions are grouped, keyboard-navigable, and jump to the place page or apply the filter.
- **Filters** (replaces the old "All places" / "Districts" options on the home page) — three draggable rows: southern **state** → that state's **districts** → place **category** (Hilly Areas, Wildlife, Nature & Lakes, Waterfalls, Beaches & Coast, Forts & History, Temples & Spiritual, Culture & Local Life, Must Visit). Results and the live map follow the filters.
- **Place guide redesign** — hero photo, at-a-glance cards, what to experience, travel prices from your city, stay prices by comfort level, live map, visitor tips, "plan this trip" call-to-action.
- **Voice history** — listen in English (default, clear Indian-English voice, slow/normal/fast), Telugu, Tamil, Kannada or Malayalam, with sentence highlighting.
- **Live maps** — 2D map, Terrain and Satellite views with proper tile attribution. Map pins now sit at real district-headquarters coordinates for all 142 districts.
- **Budget-first trip planner** — the plan never exceeds the budget entered. It steps comfort and travel mode down (then days, if needed) to fit, explains every adjustment, itemises travel / stay / food / local transport / tickets / buffer, and refuses (with the minimum needed) when a budget is impossible.
- **Real photos** — resolved from Wikipedia / Wikimedia Commons, cached, with category-image fallback.
- All third-party builder branding, config, error reporting and an unused maps gateway were removed. The `mongose` package (a typo-squat placeholder, not `mongoose`) was removed too.

## Run (Windows PowerShell)
```powershell
npm.cmd install
npm.cmd run dev
```
Open the URL Vite prints (usually http://localhost:5173).

## Real photos for every place
Photos load live. For instant, offline-ready photos run (needs internet, resumable):
```powershell
npm.cmd run photos
```
This writes `src/data/place-photos.json`. Places with no published photo keep the category image.

## Translation settings (optional, `.env`)
- `VITE_MYMEMORY_EMAIL=you@example.com` — raises the free MyMemory quota from ~5,000 to ~50,000 characters/day.
- `VITE_TRANSLATE_URL` / `VITE_TRANSLATE_KEY` — use your own LibreTranslate server instead.

Spoken voices come from the visitor's device; Telugu/Tamil/Kannada/Malayalam voices must be installed there (Chrome on Android usually has them).

## Accuracy notes
- Distances, fares, stay prices and timings are planning estimates, not live quotations.
- Only the entries with a verified profile have place-specific history/hubs/stays; others show a general overview.
- Pins for places without verified coordinates are approximate positions near the district headquarters.
- The catalogue covers Andhra Pradesh, Karnataka, Kerala, Tamil Nadu and Telangana.


---

# v2.1 — Multi-modal transport fares (State RTC bus · IRCTC train · Flight)

## What it does
For every leg of a generated plan (outbound and return) the **Transport cost breakdown** section shows Bus, Train and Flight options with:
`source`, `verifiedAt`, `fareType` (`live_verified` | `cached` | `range_estimate` | `unavailable`) and a validated HTTPS `bookingUrl` on an allow-listed official site.
It also shows a trip-level comparison (Bus vs Train vs Flight totals, plus the cheapest combination across modes), a per-leg **Verify price** button, and a warning if verified live fares push the trip over your budget.

**Honesty rule:** an estimate is never shown as a quote. With no live provider (missing key, rate limit, timeout, bad response, no services) the UI shows
**"Unverified / Estimate — Confirm on official site"** or **"Live fare unavailable"**, with ranges instead of single prices.

## Architecture
```
src/lib/fares/
  types.ts            shared types (FareQuote, FareType, LegFareRequest…)
  schema.ts           zod validation of lookup requests
  booking-links.ts    official portals, host allow-list, safeBookingUrl()
  estimates.ts        transparent per-km planning RANGES (fallback only) + budget upper bounds
  legs.ts             builds outbound/return legs, airport & station context (no network)
  server/             SERVER-ONLY (never bundled to the browser)
    config.server.ts  reads env vars / .env
    http.server.ts    POST helper, timeout, error mapping
    cache.server.ts   TTL cache, in-flight de-dupe, per-minute limiter
    bus.server.ts     State RTC adapter (APSRTC, TGSRTC, KSRTC-KA, KSRTC-KL, TNSTC)
    train.server.ts   IRCTC adapter
    flight.server.ts  Duffel + generic flight adapter
    service.server.ts per-leg orchestration, provider status
src/lib/fares.functions.ts      createServerFn wrappers (fetchLegFares, getFareProviderStatus)
src/data/transport-hubs.ts      airports + station codes
src/components/TransportCostBreakdown.tsx
src/lib/trip-planner.ts         itinerary + budget fit; now consumes the fares module (no inline fare math)
```

## Setup
1. Copy `.env.example` to `.env` and fill only what you have. Keys stay on the server (never `VITE_`-prefixed).
2. `npm.cmd install` then `npm.cmd run dev`.
3. Open a plan → **Transport cost breakdown** → "Check live fares for all legs".
4. Self-test (no keys/internet): `npm.cmd run test:fares`. Check portal links (internet): `npm.cmd run verify-links`.

## What needs real credentials (honest status)
| Mode | Status | What you must supply |
|---|---|---|
| State RTC bus | **Adapter ready, no data source bundled.** No state RTC publishes an open fare API. | `RTC_FARE_API_URL` (+ key) pointing to an authorised RTC/partner/aggregator backend that returns the JSON documented in `bus.server.ts`. Per-corporation overrides supported. |
| IRCTC train | **Adapter ready, no data source bundled.** IRCTC has no open public fare API; third-party "IRCTC API" wrappers are unofficial. | `IRCTC_FARE_API_URL` (+ key) for an authorised backend returning the JSON in `train.server.ts`. |
| Flights | **Duffel adapter implemented** (not tested against Duffel's live API from this build environment) + generic endpoint. Amadeus Self-Service was shut down on 17 July 2026 and is not used. | `DUFFEL_API_TOKEN` (live token; sandbox tokens are refused as real fares) or `FLIGHT_FARE_API_URL`. Duffel's coverage of Indian carriers should be confirmed with them. |

Estimates (used when no live data): bus/train/flight per-km ranges in `estimates.ts` — **planning ranges, not quotes**; edit them freely.

## Known limitations
- IRCTC does not accept pre-filled search links, so the UI shows the exact search context (stations, date, quota) to type in.
- Destination railway station codes are resolved by your IRCTC backend from the district HQ name; only starting cities carry built-in codes (verify them on IRCTC).
- Booking portal addresses were compiled from public sources; only APSRTC's was confirmed during this build. Run `npm run verify-links` to check all of them.
- The trip budget uses conservative *upper-bound* estimates; live fares can still differ — the app warns when verified fares exceed the planned travel amount.
