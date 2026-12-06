# uchi-transit

Personal transit tracker for UChicago commute. Single-file HTML app hosted on GitHub Pages.
The goal is to let you check upcoming ETAs at your most-used stops and routes as fast as possible,
aggregating UChicago shuttle (Passio/UGo) and CTA bus data into one view.
Config is pasted in from a private notes app (not stored in the repo) so API keys and stop preferences stay off GitHub. API keys go in their own fields on the config screen, so the config JSON itself has no secrets and can be regenerated or shared freely.

## Disclaimer

This project is not sponsored by, affiliated with, or operated by the Chicago Transit Authority (CTA), Metra, UChicago Transportation / UGo, Passio Technologies, or the University of Chicago. It fetches publicly available data from their APIs for personal use only.

**This app shows arrival time estimates only — it is not a wayfinding tool.** It does not plan routes, suggest which bus or train to take, or tell you where to go. For route planning, use the [CTA trip planner](https://www.transitchicago.com/travel-information/), [Metra schedules](https://metra.com/schedules), the Passio GO app, or Google Maps. You need to already know which stops and lines are relevant to your commute before configuring this app.

## Problem

I need to consult UChicago shuttles and CTAs to decide which to use for which I had to jump between apps. Both google maps and the passio app are map based which is slower then a simple number fetch. I just needed the ETA. And the CTA's text message ETA retrieval is very conveninet, but not when you want to compare two stops, or when you are not there and don't remember the code. 

## Architecture

- **Single file:** `index.html` — no build step; `protobuf.min.js` (protobufjs v7, vendored) is the only dependency and is served from the same origin
- **Config:** JSON pasted into the app on first visit → stored in localStorage under key `transit_cfg`. API keys and the proxy URL are entered in separate fields → stored under `transit_keys` and merged into the config at runtime
- **Hosting:** GitHub Pages (push `index.html` to repo root, enable Pages)
- **To update config:** hit the gear button in the app header, paste new JSON, hit Save. The key fields keep their values, so a new config doesn't need them. Key fields in the JSON itself still work but are overridden by the key fields
- **localStorage keys:** `transit_cfg` (config JSON, no keys), `transit_keys` (`cta_api_key`, `metra_api_key`, `cta_proxy_url`), `transit_stops` (saved favorites, JSON array of `{id, label}`; `id` is a stop or `stop.route`), `transit_tab` (last active tab index + timestamp, restored on load if < 30 min old)
- **Auto-refresh:** fetches on tab switch and every 30 s; pauses automatically when the browser tab is hidden and resumes immediately on visibility
- **Debug panel:** each tab has a collapsible Debug section at the bottom showing the raw parsed feed data for the last refresh — useful for verifying stop IDs and diagnosing missing arrivals. See [debug-guide.md](debug-guide.md) for annotated examples.

## Principles
- Must be efficient and fast.
- Must be accessible (WCAG 2.0 AA compliant).
- Must be mobile screen responsive.
- Must have or be in dark mode for outdoor and night usage. Optimized for OLED: page and card backgrounds are pure black (`#000`); cards are separated by a border rather than a fill.
- Must be focused and simple.
- Interactive elements (buttons, inputs, pills) use pill corners; cards and ETA chips keep rounded-rectangle corners so information doesn't look tappable.
- ETA chip colors: white = live minutes, green = within 5 min, yellow = due, blue = shuttle loop estimate, purple dashed = timetable time. The config screen has a legend explaining them; keep it in sync when adding a chip style.

## Stop IDs and route codes

The `stops/` folder has full stop tables (sourced from public GTFS feeds) for each line:

- [stops/route-4-x4.md](stops/route-4-x4.md) — CTA routes 4 and X4 (Cottage Grove / Cottage Grove Express)
- [stops/route-192.md](stops/route-192.md) — CTA route 192 (University of Chicago Hospitals Express)
- [stops/dcc.md](stops/dcc.md) — Downtown Campus Connector (UGo / Passio)
- [stops/metra-electric.md](stops/metra-electric.md) — Metra Electric District (all three branches)

## Data sources

### UGo (Passio) — CORS allowed, no API key needed
- Trip updates: `https://passio3.com/chicago/passioTransit/gtfs/realtime/tripUpdates`
- Vehicle positions: `https://passio3.com/chicago/passioTransit/gtfs/realtime/vehiclePositions` — fetched only when at least one stop has `lat`/`lon` configured. **Currently non-functional:** the endpoint returns 1165 bytes of binary with no `Content-Type` header that fails GTFS-RT protobuf decoding (`index out of range` inside a 74-byte sub-message); the trip updates endpoint works fine. The debug panel surfaces the actual decode error. The `lat`/`lon` config fields and bracketed ETA display are ready for when this is resolved.
- Format: binary protobuf (GTFS-RT), decoded with protobufjs from CDN
- UChicago system ID: `1068`
- **The Passio JSON API (`passiogo.com`) has no CORS — cannot use from browser.** To look up stop IDs from a terminal: POST `https://passiogo.com/mapGetData.php?getStops=2.73` with body `{"s0":"1068","sA":"1"}`. Unofficial API reference: [passiogo.readthedocs.io](https://passiogo.readthedocs.io/en/main/) and [github.com/athuler/PassioGo](https://github.com/athuler/PassioGo).
- **Loop routes and GTFS-RT:** for routes that run as a single loop (one trip per lap), a stop near the start of the loop will only appear as a future stop in a brief window at the beginning of each lap. If a stop reliably shows no ETAs despite active trips on the route, check its position in the loop — a stop at position 4/15 appears far less often than one at position 14/15.

### Metra Electric — proxied via Cloudflare Worker
- Trip updates: `https://gtfspublic.metrarr.com/gtfs/public/tripupdates?api_token=KEY`
- No CORS — requires the same Cloudflare Worker proxy as CTA (`worker.js`). Add `gtfspublic.metrarr.com` to the worker's allowlist (one line, already included in the repo's `worker.js`).
- Requires a free API key from [metra.com/metra-gtfs-api](https://metra.com/metra-gtfs-api) — license requires a non-affiliation disclaimer (see above) and routing data through a developer-owned proxy (satisfied by `worker.js`).
- Format: binary GTFS-RT protobuf — same `FeedMessage` schema as Passio
- **504s:** Metra's server sometimes times out. The app retries once, and if that fails keeps showing the last good feed for up to 5 minutes (ETAs come from absolute arrival times, so they stay correct). The Debug block notes when it's showing an older feed.
- **Direction filtering** via `destination_stop_id`: checks whether the destination stop appears *after* the target stop in each trip's remaining stops. No static GTFS lookup needed.
- Stop IDs: see [stops/metra-electric.md](stops/metra-electric.md)

### CTA Bus Tracker — proxied via Cloudflare Worker
- API: `https://www.ctabustracker.com/bustime/api/v3/getpredictions` (v3: same key as v2; predictions add a `dyn` field. Rows hide buses marked canceled, expressed or invalidated, and those trips don't come back as timetable chips. Stop search uses the direction `id` from `getdirections`. Alerts fall back to v2 `getservicebulletins` if v3 rejects it.)
- No CORS on the API itself — deploy `worker.js` to Cloudflare Workers (free tier) and enter its URL in the config screen's *Proxy URL* field
- Requires a free API key from ctabustracker.com
- JSONP is NOT supported by the CTA API (tested)
- Official developer guide (PDF): [v3, 2025-04-21](https://www.transitchicago.com/assets/1/6/cta_Bus_Tracker_API_Developer_Guide_and_Documentation_2025-04-21.pdf) · [v2, 2016](https://www.transitchicago.com/assets/1/6/cta_Bus_Tracker_API_Developer_Guide_and_Documentation_20160929.pdf)
- **Unlike Passio's GTFS-RT feed, the CTA API is stop-centric:** `getpredictions` answers "what are the next arrivals at this stop?" directly, regardless of where in a route the vehicle currently is. Passio's GTFS-RT is trip-centric: it returns the remaining future stops for currently-running trips, so a stop that is early in a loop route may show no ETAs if all active vehicles have already passed it.

### CTA timetable — `schedules.json`
- Bus Tracker only predicts a bus once its trip has started, so a peak-only route like 192 shows nothing until a few minutes before a bus arrives. For routes listed in `schedules.json`, rows fill their remaining slots with today's timetable. A scheduled time is shown as a clock time in a purple, dash-outlined chip (e.g. `4:11 PM`; `#bf5af2` on its 15% tint is 5.2:1), and drops out once a live prediction covers that trip (matched by trip ID, or within 3 min). A bus CTA marks as canceled also removes its timetable time, so a canceled trip doesn't show as scheduled.
- Built from CTA's static GTFS ([google_transit.zip](https://www.transitchicago.com/downloads/sch_data/google_transit.zip), ~70 MB, too big to fetch in the browser) by `tools/build-schedules.py`. Each feed only covers a few months, so the [Rebuild CTA schedules](.github/workflows/rebuild-schedules.yml) GitHub Action rebuilds it every Monday and commits it when the timetable changed (run it by hand from the Actions tab). To rebuild locally, e.g. when the Debug block's *Schedule* section shows a `warning`:

  ```bash
  python tools/build-schedules.py 192
  ```

  Pass more routes to include them (e.g. `192 X4`), and add them to the workflow's command too. Holidays come from `calendar_dates.txt`. If a feed has a `direction`, only trips in that direction are shown.

## Config JSON format

```json
{
  "passio_system_id": 1068,
  "tabs": [
    {
      "label": "Tab Name",
      "stops": [
        {
          "label": "Stop Name",
          "lat": 41.7886,
          "lon": -87.5987,
          "feeds": [
            { "source": "passio", "route": "ROUTE_ID", "stop_id": "STOP_ID", "route_label": "Route Name" },
            { "source": "cta", "route": "ROUTE_NUMBER", "stop_id": "STOP_ID", "direction": "Northbound" },
            { "source": "metra", "stop_id": "STOP_ID", "destination_stop_id": "TERMINUS_STOP_ID", "route_label": "ME → Millennium" }
          ]
        }
      ]
    },
    {
      "label": "CTA Stop",
      "type": "cta-stop"
    }
  ]
}
```

API key fields on the config screen (not part of the JSON):
- **CTA Bus Tracker key** (`cta_api_key`) — free from ctabustracker.com.
- **Metra key** (`metra_api_key`) — API key for `gtfspublic.metrarr.com`. Free; register at [metra.com/metra-gtfs-api](https://metra.com/metra-gtfs-api). Required only if any tab has a `"source": "metra"` feed.
- **Proxy URL** (`cta_proxy_url`) — URL of your Cloudflare Worker (see `worker.js`). Falls back to `https://api.allorigins.win/raw` if empty. **Required for Metra** (binary protobuf — allorigins.win may corrupt binary responses).

Optional fields:
- `lat` / `lon` on a stop — enables vehicle-position ETA for Passio feeds at that stop. A haversine estimate `[N]` appears beside arrivals ≤ 12 min. (Currently non-functional — see Issues.)
- `routes` on a `cta-alerts` tab — array of CTA route numbers to filter bulletins. Omit to fetch all active bulletins.
- `source_label` on a `cta-alerts` tab — badge label on each alert card. Defaults to `"CTA"`. Set to `"UGo"` (or anything else) for a future Passio alerts tab.
- `source_icon` on a `cta-alerts` tab — emoji icon shown in the badge. Auto-detected from `source_label` (`"UGo"` → 🚐, otherwise 🚌); override if needed.
- `loop_last_stop` + `loop_offset_min` on a Passio feed entry — for stops that are early in a loop route and therefore rarely appear as a future stop in the GTFS-RT feed. Set `loop_last_stop` to the stop ID of the last stop on the loop (the stop reliably present in all active trips), and `loop_offset_min` to the travel time in minutes from that last stop back around to your target stop. The app also queries the last stop and adds the offset, alongside the direct ETAs from shuttles that haven't reached your stop yet in their current lap. Measure `loop_offset_min` from riding the route. Example: `"loop_last_stop": "8591", "loop_offset_min": 7`.
- `destination_stop_id` on a `metra` feed entry — filters by direction. Only trips that still have this stop in their future stops (after the target stop) are shown. Use `"MILLENNIUM"` for inbound trains and `"UNIVERSITY"`, `"BLUEISLAND"`, or `"93RD-SC"` for outbound by branch. Omit to show both directions.
- Each entry in `stops` is one card with its own `label`, and its `feeds` may mix stop IDs and sources. Use this to combine a physical location that has different stop IDs across systems (e.g. the CTA and Passio stops at Roosevelt Station) into one custom stop.
- Multiple CTA feeds with the same `stop_id` in one stop are batched into a single API request.
- `stop_favorites` on the `cta-stop` tab — pre-populate the saved favorites. `id` is a stop (`"1591"`) or a stop narrowed to one route (`"1591.4"`); `label` is free text. Merged into localStorage on config load; config labels overwrite labels of already-saved favorites with the same `id`; UI-added favorites are appended. Cap is 6 total.

```json
{
  "label": "CTA Stop",
  "type": "cta-stop",
  "stop_favorites": [
    { "id": "316", "label": "Roosevelt & State" },
    { "id": "14760.4", "label": "Route 4 to work" }
  ]
}
```

Tab types:
- Default (omit `type`): list of `stops`, each containing a `feeds` array of Passio or CTA entries
- `"type": "cta-stop"`: ad-hoc stop lookup. The search bar sits at the bottom of every tab, next to the refresh button; typing on another tab jumps to this tab. It accepts:
  - a stop ID (e.g. `1591`): one card for the stop with all its lines. Tapping a route pill narrows the card to that line and the search changes to `1591.4`.
  - a route code (e.g. `X4`): pick a direction, then a stop; the card shows only that line (`15148.X4`), with "No service right now" if it isn't running.
  - `stop.route` (e.g. `1591.4`): the stop narrowed to one line. Clicking the stop name returns to all lines.
  - Pure digits could be a stop or a route, so both lookups run; direction pills and the stop card can appear together.
  Favorites (above the results) save whatever the card shows, a stop or a `stop.route`. Refresh re-fetches the card on screen.
- `"type": "cta-alerts"`: CTA service bulletins from `getservicebulletins`. Optional `routes` array filters to specific routes; omit for all alerts.

```json
{
  "label": "Alerts",
  "type": "cta-alerts",
  "routes": ["6", "55", "192"]
}
```

### Placeholder / example config

```json
{
  "passio_system_id": 1068,
  "tabs": [
    {
      "label": "To Work",
      "stops": [
        {
          "label": "Michigan & 16th",
          "feeds": [
            { "source": "cta", "route": "4",  "stop_id": "1591", "direction": "Southbound" },
            { "source": "cta", "route": "X4", "stop_id": "1591", "direction": "Southbound" }
          ]
        },
        {
          "label": "Roosevelt Station",
          "feeds": [
            { "source": "cta",    "route": "192",  "stop_id": "316",    "direction": "Southbound" },
            { "source": "passio", "route": "5704", "stop_id": "132968", "route_label": "Downtown Campus Connector" }
          ]
        }
      ]
    },
    {
      "label": "From Work",
      "stops": [
        {
          "label": "Cottage Grove & 55th",
          "feeds": [
            { "source": "cta", "route": "4",  "stop_id": "15148", "direction": "Northbound" },
            { "source": "cta", "route": "X4", "stop_id": "15148", "direction": "Northbound" }
          ]
        },
        {
          "label": "Cottage Grove & 57th",
          "feeds": [
            { "source": "cta", "route": "4",   "stop_id": "15164", "direction": "Northbound" },
            { "source": "cta", "route": "192", "stop_id": "15164", "direction": "Northbound" }
          ]
        },
        {
          "label": "55th & University",
          "feeds": [
            { "source": "passio", "route": "5704", "stop_id": "140009", "route_label": "Downtown Campus Connector" }
          ]
        },
        {
          "label": "55th–57th Metra Station",
          "feeds": [
            { "source": "metra", "stop_id": "55-56-57TH", "destination_stop_id": "MILLENNIUM", "route_label": "ME → Millennium" }
          ]
        }
      ]
    },
    {
      "label": "CTA Stop",
      "type": "cta-stop"
    },
    {
      "label": "Alerts",
      "type": "cta-alerts",
      "routes": ["4", "192", "X4"]
    }
  ]
}
```

## Issues

- **Passio vehiclePositions endpoint returns undecodable binary** — the endpoint responds with 1165 bytes of binary with no `Content-Type`, which fails GTFS-RT protobuf decoding. Root cause unknown; may be a different binary format or a Passio server misconfiguration. The bracketed position-based ETA (`[N]`) feature is wired up but non-functional until this is resolved.
- **No-service dash contrast** — the `—` shown for a route with no service (`.no-arr`, `#3a3a3c` on `#000`) is 1.85:1. Screen readers get "No service" from visually-hidden text, but the visible glyph is below the WCAG 1.4.3 text threshold.

- **CTA alerts on Bus Tracker v3 untested with a real key** — v3's guide doesn't document `getservicebulletins`, so the app falls back to v2 when v3 answers *Unsupported function*. v3 may also require `rt` or `stpid`, so a `cta-alerts` tab without `routes` might now show an error instead of all alerts. Check the alerts tab after deploying.

- **Timetable trip matching unconfirmed** — the app assumes Bus Tracker's `tatripid` equals GTFS `schd_trip_id` and falls back to "within 3 min" when it doesn't. Check the CTA and Schedule debug sections the next time a 192 is live.

### Resolved

- **Tab from the search box left the page** — the bottom bar came last in the page, so Tab after a search went to the browser. Fixed: the bar comes before `<main>` in the HTML (it's still fixed to the bottom on screen), so Tab goes search → Search → Refresh → saved stops → results.
- **Canceled CTA buses shown as arriving** — Bus Tracker v2 has no cancellation data. Fixed: moved to v3 (same key), whose predictions carry `dyn`. Rows and stop cards hide buses marked canceled, expressed (drop-off only) or invalidated, and their trips don't come back as timetable times. Stop search uses v3's direction `id`.
- **Route 192 showing one ETA or none (Dec 2026)** — `schedules.json` covered service only through Nov 30, so the timetable fallback was empty and only live predictions (about 30 min ahead) showed. Fixed: rebuilt the file, and a weekly GitHub Action now rebuilds it. `tools/build-schedules.py` also sends a User-Agent, since CTA's server returns 403 to urllib's default.

- **Accessibility pass (WCAG 2.0 AA)**:
  - **Pinch zoom:** removed `maximum-scale=1` from the viewport meta (1.4.4).
  - **Text contrast:** tertiary greys raised to ≥ 4.5:1 against their actual background: `#78787c` on `#000` (4.78:1) and `#98989d` on `#2c2c2e` chips and inputs (4.85:1). The affected elements are direction labels, `[N]` ETAs, status text, stop IDs, the filter placeholder and the × remove button. Filled blue buttons use `#0066e0` so white text is 5.28:1; `#0a84ff` was 3.65:1.
  - **Stop list roles:** `role="listitem"` moved off the stop-list `<button>` onto a wrapper `div`, so the button keeps its role. The "No matching stops" message is no longer inside a `role="list"`.
  - **Arrival text for screen readers:** arrival rows carry their summary ("Due, 4 min, 14 min") as visually-hidden text instead of `aria-label` on a generic `div`. The direction pill row is `role="group"`. CTA Stop results previously had no text alternative for the `aria-hidden` chips and now use the same summary.
  - **Quieter announcements:** arrival rows, alerts, stop results and the stop list are no longer `aria-live`, so the 30s auto-refresh is silent. A single `role="status"` region announces "Arrivals updated" or "Alerts updated" after the refresh button, a short summary after a stop lookup, and the match count while filtering stops (debounced).
  - **Reduced motion:** a `prefers-reduced-motion` guard disables transitions and the refresh button press animation.

- **Route-code search on the CTA Stop tab** — the search input now accepts a route code in addition to a stop ID. For pure-digit input both `getdirections` and `getpredictions` fire in parallel (a number like `316` is a valid stop ID but could also be a route); direction pills appear if a matching route is found, ETA cards appear if a matching stop is found. Letter-containing input (e.g. `X4`) is route-only. Stop list responses are cached for 5 minutes to avoid redundant API calls when toggling directions.

- **Line missing when not running (e.g. X4)** — picking a stop from a route's stop list showed every line at the stop, and a line with no predictions simply wasn't there. Picking a stop now narrows the card to that line (`stop.route`), which always shows a row for it, reading "No service right now" when the CTA returns *No service scheduled*.
- **Route 192 blank until the bus starts its trip** — Bus Tracker has no schedule endpoint and only predicts running trips. Fixed: today's remaining 192 times come from `schedules.json` (see *CTA timetable*).
- **Route 192 southbound always empty** — the example config used stop `2376` (State & Roosevelt), which CTA's GTFS lists for routes 29 and 62 only. Southbound 192 stops at `316` (Roosevelt & State, SE corner). The batch fetch also dropped CTA's per-stop errors whenever any other line had predictions, so the row showed `—` instead of saying why. Fixed: the example uses `316`, and a row now shows CTA's error for its stop + route unless it means "nothing running". Note that 192 runs weekdays only (southbound 6:00–9:00 am from Clinton & Madison, northbound 3:45–7:30 pm from 59th & Drexel), and Bus Tracker only predicts a 192 once its trip has started, so at `15164` (the second northbound stop) ETAs appear only a few minutes ahead.
- **Route 192 ETAs missing at shared stops** — the CTA Bus Tracker API caps results at 3 predictions by default when `top` is not set. At stops shared with more-frequent routes (e.g. route 4), those 3 slots fill with the frequent route and 192 is silently omitted from the response. Fixed: batch requests use `top=50`; the CTA Stop tab also uses `top=50` (it used `top=10`, which could drop infrequent lines from the all-lines card).
- **`stop_favorites` silently ignored** — `syncStopFavorites` was reading `tab.spot_favorites` after the localStorage key rename, so pre-populated favorites in the `cta-stop` tab config were never loaded. Fixed: reads `stop_favorites` (the old `spot_favorites` name is no longer read).
- **Passio vehicle positions debug showing `null`** — `fetchPassioVehicles` was swallowing errors with `.catch(() => null)`. Fixed: error is captured and surfaced in the debug block with the response size, content type, and decode message.

## Wishlist

- **Metra Electric direction label** — when no `destination_stop_id` is set and both inbound and outbound trains appear, the display doesn't distinguish direction. Could show the train headsign (e.g. "→ Millennium" / "→ University Park") if the GTFS-RT feed includes it, or derive it from the trip ID pattern.
- **Long-press shortcuts** — some apps surface shortcuts on long-press of the home screen icon; explore whether the Web App Manifest `shortcuts` key could expose quick-jump actions (e.g. "To Work", "From Work").
- **Arrival notifications** — "Notify me 5 min before [route] at [stop]" feature using the Notifications + Background Sync APIs. This feature needs to be thought through before implementing.

## Abandoned

- **PWA / offline** — service worker caches the last good arrival data so the app shows something useful instead of errors when offline. The website's purpose is to consutl live data. It has no purpose working offline.
- **CTA Train Tracker** — L train ETAs via the CTA Train Tracker API (same proxy, different endpoint); same stop/feed schema would accommodate it cleanly. CTA L trains come frequently, nobody checks when is the next one, you just go to the stop and get one.

## Deployment

```bash
git init
git add index.html
git commit -m "Initial commit"
gh repo create uchi-transit --public --push --source .
# Then: GitHub repo Settings → Pages → Branch: main, Folder: / (root)
```
