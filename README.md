# VicEmergency Desktop Widget for Übersicht

Victorian emergency incidents on your macOS desktop with live map, warning levels, fire danger and category breakdown.

Fetches directly from the official [VicEmergency](https://emergency.vic.gov.au) GeoJSON feed, fire danger ratings from the [CFA](https://www.cfa.vic.gov.au) forecast feeds, recent earthquakes from [Geoscience Australia](https://earthquakes.ga.gov.au) and Victorian coal generator output from [AEMO](https://nemweb.com.au) — no Home Assistant or other server required.

Works out of the box: every built-in feed is open public data, with no sign-up or key. Two extra feeds — **road disruptions** from the Department of Transport and Planning and **air quality** from EPA Victoria — can be switched on by entering your own free key in ⚙️ Settings. Without a key they stay off and nothing changes.

![screenshot](screenshot.png)

---

## Features

- **Desktop alerts** — a macOS notification (with sound) when a Watch & Act or Emergency Warning appears or escalates near you, when your home is inside any warning area, when a Total Fire Ban is declared for your district, or when fire danger is Extreme or Catastrophic. Each alert is sent once
- **Warning areas** — warning outlines are drawn on the map, and a red banner shows when your home is inside one
- **Warning advice** — each warning shows its recommended action (e.g. Stay Informed, Leave Now), the start of the advice text and a link to the full warning on VicEmergency
- **Fire danger rating & Total Fire Ban** — a 4-day fire danger outlook for your fire weather district, in the official Australian Fire Danger Rating colours, with Total Fire Ban flags. Shown even when all is clear; click it to open CFA's page for your district
- **Heat health & thunderstorm asthma** — a Heat Health Alert or a moderate/high epidemic thunderstorm asthma forecast for your district appears next to the fire danger rating. Nothing is shown on ordinary days
- **Issue times** — each warning shows when it was issued and each incident when it was last updated, so you can tell fresh news from old
- **Map symbols** — warnings are drawn as triangles in the Australian Warning System colours, growing with the warning level; incidents are circles styled by status: solid while crews are responding, faded once under control, dashed outline when safe or complete
- **Feed health** — the footer shows when VicEmergency last published its data ("Updated 9:26 am"); a ⚠️ appears if the data is stale, a backup feed (VicEmergency or fire danger) is in use, the earthquake feed is down, or an optional feed you have switched on stops answering
- **CFA district radio** — each CFA incident (in the list and in its map popup) links to the Broadcastify feed of the CFA dispatch channel for that incident's CFA district (listening requires a free Broadcastify account)
- **Category filter** — click a category chip to show only those incidents in the list and on the map; click it again (or ✕ Show all, the zone name, or an empty part of the widget) to show everything
- **Scrolling incident list** — the list scrolls on its own so the map always stays on screen
- **Duplicate reports grouped** — when several reports are most likely the same incident (same type, within 3 km and 30 minutes of each other, none finished), they are shown as one row and one map dot: "Westernport Rd, Lang Lang · 3 reports ▸". The row uses the most precise place name, the nearest distance, the first report's time, all appliances added together and the most serious status. Click **3 reports ▸** to see each original report — nothing is dropped. Warnings, earthquakes and finished incidents are never grouped, and alerts still come from every report
- **Road disruptions (optional)** — crashes, closures and hazards on state and council roads from the Department of Transport and Planning, listed with the other Transport incidents. A road report of a crash is grouped with the matching VicEmergency report. Needs your own free key — see [Optional feeds](#optional-feeds)
- **Air quality (optional)** — the rating of the nearest EPA Victoria air monitoring site within 60 km (Good, Fair, Poor, Very Poor, Extremely Poor) next to your fire danger district, coloured by rating; click it to open EPA AirWatch. Needs your own free key — see [Optional feeds](#optional-feeds)
- **Live incident tracking** — fires, floods, storms, transport, hazmat, outages within a configurable radius
- **Interactive Leaflet map** — light or dark Esri map (no API key needed), clickable incident markers with popups, warning-area outlines, dashed watch zone ring
- **Earthquakes** — recent quakes from Geoscience Australia within your radius, with magnitude, time since the quake and number of "felt" reports
- **Australian Warning System** — tracks Advice, Watch & Act, and Emergency Warning levels with colour-coded badges
- **8 category groups** — Fire, Flood, Storm, Transport, Hazmat, Outages, Quake and Other with emoji chips and counts
- **Victorian coal generators** — an eighth tile shows Yallourn, Loy Yang A and Loy Yang B output as a % of full capacity, coloured by AEMO's declared Lack of Reserve (LOR) level for Victoria (amber LOR2, red LOR3). Click it for each unit's output, planned/unplanned outages with expected return dates, forecast LOR notices, and the three sites on the map
- **Nearest incident** — distance and compass bearing updated every 2 minutes
- **Click-to-pan** — tap an incident row or a category chip to zoom the map to it, tap again to zoom back out. If the map is hidden it opens; it rolls up again once all incidents have cleared
- **Responsible agency on hover** — hover over an incident (in the list or on the map) to see which agency is handling it, e.g. CFA, Forest Fire Management Victoria or VICSES. For grouped reports the map lists every agency involved. CFA radio links appear only on CFA incidents
- **Auto-collapse** — compact banner when all clear, expands automatically when incidents appear
- **In-widget settings** — gear icon opens a config panel; click the map to pick your home location
- **Local emergency radio** — the footer links to the official ABC emergency broadcaster for your home location (e.g. ABC Central Victoria 91.1 FM around Bendigo, ABC Gippsland 828 AM around Sale) with its frequency, plus any local community emergency broadcaster nearby (e.g. UGFM, Alpine Radio)
- **Footer links** — VicEmergency website opens in your browser; your local emergency radio stations play directly in QuickTime Player
- **Feed health indicator** — green dot in the banner confirms the feed is responding
- **Three-tier feed fallback** — GeoJSON → JSON → XML with automatic recovery
- **Persistent config** — settings saved to `~/.vicemergency-config.json`, survives widget reloads
- **Update from GitHub** — in ⚙️ Settings, click **⬇️ Update from GitHub** to install the latest release in place (the old file is kept in `~/.vicemergency-backup`); **What's new** opens the release notes

---

## Installation

### Quick Install

1. Install [Übersicht](https://tracesof.net/uebersicht/) (or `brew install --cask ubersicht`)
2. Launch Übersicht
3. Download `vicemergency.widget.zip` from the [latest release](https://github.com/customwebsite/ubersicht-vicemergency-widget/releases/latest)
4. Double-click the zip — Übersicht auto-installs `.widget` bundles
5. Click the ⚙️ gear icon on the widget to set your location

### Manual Install

```bash
cp vicemergency.jsx ~/Library/Application\ Support/Übersicht/widgets/
```

### Update

Click ⚙️ → **⬇️ Update from GitHub**. The widget checks the [latest release](https://github.com/customwebsite/ubersicht-vicemergency-widget/releases/latest), and if it is newer it downloads it, keeps your current `vicemergency.jsx` in `~/.vicemergency-backup`, and installs the new one; Übersicht reloads the widget by itself. Your settings in `~/.vicemergency-config.json` are kept.

### Set Your Location

Click ⚙️ on the widget → click the map to drop a pin → hit **Save**. Or edit `~/.vicemergency-config.json` directly:

```json
{
  "HOME_LAT": -37.40,
  "HOME_LON": 144.59,
  "RADIUS_KM": 50,
  "ZONE_NAME": "Home"
}
```

---

## Configuration

All settings are accessible via the ⚙️ gear icon or the config file at `~/.vicemergency-config.json`.

| Setting | Default | Description |
|---|---|---|
| `HOME_LAT` / `HOME_LON` | `-37.40` / `144.59` | Your location (click the map to set) |
| `RADIUS_KM` | `50` | Monitoring radius in kilometres |
| `ZONE_NAME` | `"Home"` | Title displayed on the widget |
| `EXCLUDE_BURN_AREA` | `true` | Filter out historical burn boundaries |
| `SHOW_MAP` | `"auto"` | `"auto"` (when incidents), `true` (always), `false` (never) |
| `MAP_HEIGHT` | `260` | Map height in pixels |
| `MAP_ZOOM` | `10` | Default zoom level |
| `MAP_THEME` | `"light"` | `"light"` (Esri Light Gray) or `"dark"` (Esri Dark Gray) |
| `HIDE_WHEN_CLEAR` | `false` | **Invisible when all clear** in ⚙️ Settings. `true` makes the whole widget disappear when there are no incidents; it comes back by itself when one appears. `false` shows a compact "All clear" banner instead |
| `SHOW_EARTHQUAKES` | `true` | Include recent earthquakes from Geoscience Australia |
| `QUAKE_MIN_MAG` | `2.0` | Smallest earthquake magnitude to show |
| `ABC_STATION` | `"auto"` | ABC emergency radio station in the footer: `"auto"` picks it from your location, or one of `melbourne`, `ballarat`, `centralvic`, `gippsland`, `goulburnmurray`, `milduraswanhill`, `shepparton`, `southwestvic`, `wimmera` |
| `FIRE_DISTRICT` | `"auto"` | Fire weather district for the fire danger rating: `"auto"` picks it from your location, or a district name e.g. `"North East"` |
| `ALERTS` | `true` | Desktop notifications for warnings and fire bans |
| `ALERT_LEVEL` | `"watch_and_act"` | Lowest warning level that alerts: `"advice"`, `"watch_and_act"` or `"emergency_warning"`. A warning covering your home always alerts |
| `ALERT_SOUND` | `true` | Play a sound with each alert |
| `QUAKE_MAX_AGE_H` | `72` | Show earthquakes from the last this-many hours (feed covers 7 days) |
| `ROADS_KEY` | `""` | Optional: your Transport Victoria Open Data key for road disruptions. Empty = off |
| `EPA_KEY` | `""` | Optional: your EPA Victoria API key for air quality. Empty = off |

Widget position is set in the `.jsx` file:

```js
const WIDGET_POSITION = { top: "20px", right: "20px" };
```

---

## Optional feeds

Two feeds need a free key of your own. Keys are personal — each one is tied to its owner's account and has its own usage limit — so none is built into the widget. The widget works fully without them; with no key there is no extra download, no empty tile and no message.

| Feed | What it adds | Get a free key |
|---|---|---|
| **Road disruptions** — Department of Transport and Planning | Crashes, closures and hazards on state and council roads, near real-time | Register at the [Transport Victoria Open Data Portal](https://opendata-signup.transport.vic.gov.au/). Once signed in, the key is under **My Account → Profile → API Tokens → Subscription Keys** (a *Data Platform API token* is a different thing and will not work) |
| **Air quality** — EPA Victoria | Current air quality rating at the nearest monitoring site | Sign up at the [EPA Developer Portal](https://portal.api.epa.vic.gov.au/) and subscribe to the **Environment Monitoring** product; the key is then shown in your profile |

**To switch a feed on:** click ⚙️ on the widget, paste the key into **Road disruptions key** or **Air quality key** (each has a *get a free key ↗* link), and click **Save**. The feed starts straight away. To switch it off again, clear the field and save.

Keys are stored only in your own `~/.vicemergency-config.json`. To stay well inside each feed's usage limit the widget fetches road disruptions at most every 4 minutes and air quality every 15 minutes, and keeps the last good answer (shown for up to 30 minutes) in `~/.vicemergency-roads.json` and `~/.vicemergency-air.json`. If a feed stops answering or your key is not accepted, the widget carries on without it and the footer ⚠️ says which feed and why.

---

## Usage

**When all clear** — the widget shows a compact banner: zone name, "No active incidents", green feed dot, and ✅ All Clear badge. The ▲/▼ toggle lets you manually expand if you want to see the empty chips.

**When incidents exist** — auto-expands to show nearest incident bar, category chips with counts, incident list sorted by distance, and the interactive map. Tap an incident to zoom the map to it. Tap it again (or click the zone name) to zoom back out.

**Settings** — click the ⚙️ gear icon. The map appears with a crosshair cursor — click to drop a pin and auto-fill lat/lon. Save writes to `~/.vicemergency-config.json` and the widget reloads straight away with the new settings.

**Foreground / Background** — use Übersicht's built-in interaction shortcut (Preferences → Interaction Shortcut) to toggle between interactive foreground (clickable map, links work) and background mode (click-through to desktop).

---

### Design Approach

The widget follows the lesson of apps like Watch Duty: show what matters, then get out of the way. Non-events stay hidden (no heat or asthma chip on ordinary days, one quiet line when there is no fire danger rating), finished incidents are faded, and the most serious warnings are drawn largest and on top.

---

## ⚠️ Important Safety Notice

**This widget is an informational tool only.** It is not a replacement for official emergency warnings and should never be relied upon as your sole source of emergency information.

During an emergency, always:

- Visit **[emergency.vic.gov.au](https://emergency.vic.gov.au)** for official warnings and updates
- Tune in to your local **ABC Radio** station for emergency broadcasts — ABC Melbourne 774 AM in Melbourne ([listen live](https://www.abc.net.au/listen/live/melbourne)); the widget footer shows the station for your area
- Call **000** for life-threatening emergencies
- Call the **VicEmergency Hotline** on **1800 226 226**
- Monitor the **VicEmergency app** on your mobile device
- Follow instructions from emergency services personnel

Data feeds may be delayed, incomplete, or unavailable during major events. Always verify critical information through official channels before making safety decisions.

---

## Data Source

Fetches from `emergency.vic.gov.au/public/osom-geojson.json`, published by Emergency Management Victoria. The feed aggregates incidents from CFA, VICSES, BOM, Parks Victoria, VicRoads, ESTA, Melbourne Water, DEECA (formerly DELWP), FRV, and Ambulance Victoria.

### Alerts

Alerts use macOS notifications sent by Übersicht. The first time one appears, macOS may ask whether Übersicht can send notifications — allow it (System Settings → Notifications → Übersicht). What has already been alerted is remembered in `~/.vicemergency-alerted.json`, so each warning alerts once, and again only if it escalates.

### Fire Danger Rating & Total Fire Ban

The 4-day fire danger outlook and Total Fire Ban status come from the same sources, in the same order, as the [CFA Fire Danger Forecast](https://github.com/customwebsite/homeassistant-4-day-forecast) Home Assistant integration:

1. **CFA combined feed:** `www.cfa.vic.gov.au/cfa/rssfeed/tfbfdrforecast_rss.xml` (all nine districts)
2. **VicEmergency feed:** the `conditions` block of `osom-geojson.json`
3. **CFA district feed:** `www.cfa.vic.gov.au/cfa/rssfeed/{district}-firedistrict_rss.xml`, where `{district}` is the name without spaces (`central`, `northcentral`, `westandsouthgippsland` …), fetched only when the first two have no fire danger data

Each forecast day is matched to its date, so a forecast fetched before midnight is never shown as today's. Total Fire Ban is read from the district's own YES/NO line, otherwise from the declaration (the districts it names, or the whole State). Hover over the feed dot to see which source is in use; the footer ⚠️ shows when a backup source is in use, or when the CFA data was published more than 30 minutes ago.

Heat Health Alerts and thunderstorm asthma forecasts come from the VicEmergency feed only, per fire weather district. The district is chosen from your home location using CFA's list of councils in each district ([Find your fire weather district](https://www.cfa.vic.gov.au/warnings-restrictions/find-your-fire-weather-district)); near a district boundary check the district shown and set `FIRE_DISTRICT` in ⚙️ settings if needed. When no rating has been issued for any of the four days (usually outside the fire season) a single "No fire danger rating issued" line is shown instead.

### Emergency Radio

ABC Local Radio is Victoria's official emergency broadcaster, but the station depends on where you are — ABC Melbourne 774 AM covers Melbourne and its fringe, while regional areas are served by ABC Ballarat, Central Victoria, Gippsland, Goulburn Murray, Mildura-Swan Hill, Shepparton, South West Victoria or Wimmera.

The widget picks the station from your home location using a built-in table of towns and frequencies taken from Emergency Management Victoria's [list of regional emergency broadcasters](https://author.emv.vic.gov.au/node/1078). The footer shows the station and frequency (for a battery radio). Clicking it plays the station's live stream straight away in QuickTime Player — no web player to load — and falls back to the station's web page if QuickTime can't open it. Within 25 km of a town that also has a community emergency broadcaster (UGFM, Radio Mansfield, Alpine Radio, Radio KLFM, Plenty Valley FM, Radio Eastern) that station is listed too and plays the same way.

Coverage is approximate — check the ABC's [frequency finder](https://reception.abc.net.au) for your exact address, and choose the station in ⚙️ settings if the automatic choice is wrong. The station table was last checked in October 2026.

### CFA District Radio

CFA incidents carry a 🎧 link to the [Broadcastify](https://www.broadcastify.com) feed of the CFA dispatch channel for the district the incident is in (CFA operational districts 2–27). The district is taken from the nearest of the towns listed on each district's Broadcastify feed page (checked October 2026). The link opens Broadcastify's own web player. **Listening requires a free Broadcastify account** — [create one](https://www.broadcastify.com) and sign in once in your browser; the browser then remembers you. Playing a feed directly in another player (such as QuickTime) needs a paid Broadcastify premium subscription. Feeds are run by volunteers and may be offline at times.

### Earthquakes

Earthquakes come from Geoscience Australia's [Earthquakes@GA](https://earthquakes.ga.gov.au) service (National Earthquake Alerts Centre), using its public 7-day GeoJSON feed:

`earthquakes.ga.gov.au/geoserver/earthquakes/wfs?service=WFS&request=getfeature&typeNames=earthquakes:earthquakes_seven_days&outputFormat=application/json`

Quakes within `RADIUS_KM`, at or above `QUAKE_MIN_MAG` and newer than `QUAKE_MAX_AGE_H` are listed alongside other incidents and counted in the 🌏 Quake group. If this feed is unavailable the widget carries on with VicEmergency data only.

### Victorian Coal Generators & Reserve

From AEMO's public [NEMWeb](https://nemweb.com.au/Reports/Current/) reports, cached in `~/.vicemergency-nem`:

- **Unit output** — `Dispatch_SCADA` (every 5 minutes). Full capacity is each station's published capacity split evenly between its units (Yallourn 1,480 MW, Loy Yang A 2,210 MW, Loy Yang B 1,200 MW). A unit under 10 MW counts as down
- **Outage status** — `MTPASA_DUIDAvailability` (daily): owners' declared planned / unplanned outages and the first day the unit is available again. A unit that is down with no outage declared shows as "just dropped out"
- **Reserve warnings** — AEMO `Market_Notice` reserve notices for Victoria. Only declared actual LOR notices colour the tile; declared forecasts are listed with their times

### Fallback Chain

If the primary GeoJSON endpoint fails:

1. **Primary:** `emergency.vic.gov.au/public/osom-geojson.json` (full geometry, CAP warnings)
2. **Fallback JSON:** `data.emergency.vic.gov.au/Show?pageId=getIncidentJSON` (flat lat/lon, incidents only)
3. **Fallback XML:** `data.emergency.vic.gov.au/Show?pageId=getIncidentXML` (incident number and position as attributes with kebab-case tags; the older `<id>`/`<lat>`/`<lon>` layout is also read)

The feed status dot in the banner indicates the active source: green for primary GeoJSON, amber for a fallback endpoint, red on total failure. Fallback feeds have reduced data (no warning polygons, no CAP event types, no heat or asthma alerts) but still provide incident locations and categories; fire danger then comes from the CFA feeds.

### Road Disruptions & Air Quality (optional)

- **Road disruptions:** `api.opendata.transport.vic.gov.au/api/opendata/roads/disruptions/unplanned/v3`, Department of Transport and Planning ([Unplanned Disruptions – Road](https://opendata.transport.vic.gov.au/dataset/unplanned-disruptions-road)). The key goes in the `KeyId` request header. Disruptions marked inactive are left out; the rest within `RADIUS_KM` join the 🚗 Transport group
- **Air quality:** `gateway.api.epa.vic.gov.au/environmentMonitoring/v1/sites?environmentalSegment=air`, EPA Victoria ([Environment Monitoring API](https://discover.data.vic.gov.au/dataset/environment-monitoring-api)). The key goes in the `X-API-Key` request header. The PM2.5 rating is used where a site reports one

### Category Groups

| Group | Example incident types |
|---|---|
| 🔥 Fire | Bushfire, Planned Burn, Burn Area, Burn Advice |
| 🌊 Flood | Flood, Riverine Flood, Flash Flood, Coastal Flood, Dam Failure |
| ⛈️ Storm & Weather | Storm, Severe Storm, Severe Thunderstorm, Damaging Winds, Tsunami |
| 🚗 Transport | Vehicle/Aircraft/Rail/Marine Accident, Rescue |
| ☣️ Hazmat & Health | Hazardous Material, Medical, Shark Sighting, Water Pollution |
| ⚡ Outages & Closures | Power/Gas/Water Outage, Road Closed, School/Beach/Park Closure |
| 🌏 Quake | Earthquakes from Geoscience Australia |
| ❔ Other | Anything VicEmergency itself labels "Other" (e.g. some CFA and Triple Zero Victoria incidents) |

### References

- [EMV Emergency Data & Licence Terms](https://www.emv.vic.gov.au/responsibilities/victorias-warning-system/emergency-data)
- [VicEmergency Data Feed FAQ](https://support.emergency.vic.gov.au/hc/en-gb/articles/235717508-How-do-I-access-the-VicEmergency-data-feed)
- [Earthquakes@GA — Geoscience Australia](https://earthquakes.ga.gov.au)
- [Broadcastify — Victoria feeds](https://www.broadcastify.com/listen/stid/152)
- [CFA RSS Feeds](https://www.cfa.vic.gov.au/rss-feeds)
- [Transport Victoria Open Data Portal](https://opendata.transport.vic.gov.au)
- [EPA Victoria Developer Portal](https://portal.api.epa.vic.gov.au/)
- [Bureau of Meteorology Fire Weather Services](http://www.bom.gov.au/weather-services/fire-weather-centre/index.shtml)

---

## Platform

**macOS only.** [Übersicht](https://tracesof.net/uebersicht/) is a macOS-specific desktop widget engine using the native WebKit renderer. It is not available for Windows or Linux.

For Windows users, similar functionality could be achieved by packaging this widget as an [Electron](https://www.electronjs.org/) or [Tauri](https://tauri.app/) desktop app — the core logic (Leaflet map, feed parsers, fallback chain) is standard HTML/CSS/JS and would carry over with minimal changes.

---

## Related

- [vicemergency-ha](https://github.com/customwebsite/vicemergency-ha) — Home Assistant integration with Lovelace card and map
- [homeassistant-4-day-forecast](https://github.com/customwebsite/homeassistant-4-day-forecast) — CFA Fire Danger Forecast for Home Assistant

---

## License

MIT License — see [LICENSE](LICENSE) for details.

Data sourced from the State of Victoria under [Creative Commons Attribution 3.0 Australia](https://creativecommons.org/licenses/by/3.0/au/). Earthquake data © Commonwealth of Australia (Geoscience Australia), [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Optional road disruption data © State of Victoria (Department of Transport and Planning) and air quality data © EPA Victoria, both under Creative Commons Attribution licences.
