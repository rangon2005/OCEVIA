# OCEVIA: Bangladesh travel weather, AI guide, danger zones and TourMate

One Node.js web app, five pages (hash routes in a single `index.html`):

1. **Home** (`#home`): district / upazila selection and live weather details. The map shows live wind flow, rain radar and district temperatures, each switched on/off with its own icon button.
2. **Tour guide** (`#guide`): pick swimming, sunbathing, beach walk, photography, boating, hiking or family picnic. Ocevia ranks every matching place in Bangladesh with a 5-star rating from live weather and waves. Each place has *Why & risks* (Ocevia AI), *View weather* and *Route from me*.
3. **AI forecasting** (`#forecast`): 7 days with date, day, icon (sunny, half-day rain, all-day rain, thunderstorm...), temperature, rain, humidity, wind, a suitable / caution / avoid verdict and the best time of day, plus a clickable hourly forecast.
4. **Danger zone** (`#danger`): top 10 flood / erosion risk areas for the next 30 days.
5. **TourMate** (`#tourmate`): enter a name and a shared group code (max **5 travellers per group**), see everyone on a live map with small name labels, get a walking route to anyone, and tap **I'm lost** to alert the whole group (in-page alert bar, sound, vibration and a browser notification if allowed).

Navigation is a compact vertical icon rail on the right; there is no header bar any more. On phones, the map is prioritised and fills most of the first screen. Traveller names appear directly above their map pins. The header has a **⟳ refresh** button (next to dark/light mode) that reloads weather, wind, radar, district temperatures and the current page's data. Ocevia also auto-refreshes every 10 minutes.

## Run
`node tourmate/tourmate-server.js` (Node 18+), then open the printed address. On Render use `render.yaml` as before.

## TourMate connection fix
- TourMate uses the same-origin `/tm/join` + `/tm/events` + `/tm/loc` endpoints served by this Node app; it does not need a separate room URL.
- The live event stream now sends response headers immediately, disables proxy buffering, sends the current room roster as soon as it connects, and keeps the stream alive every 15 seconds. The browser retries if a stream closes.
- Deploy the complete repository as a **Node web service** using `render.yaml`. GitHub Pages/static hosting cannot run the room server. After pushing updates, redeploy the Render service and hard-refresh the site.
- Both travellers must open the same Ocevia site URL and enter the exact same group code. Each person must allow location permission for their pin to appear. The group map only displays locations shared by people who joined that room.

## Notes
- Weather, waves, flood-discharge, radar, geocoding and routing come from free online services (Open-Meteo, RainViewer, OSRM). They need internet.
- **Danger zone percentages are an Ocevia risk index**, not an official probability. They combine each area's long-term flood/erosion vulnerability (hand-set in `DZL` in `index.html`) with forecast river flow, rain, wind and waves. Rain/wave data reach about 16 days. Always follow FFWC, BWDB and BMD warnings.
- Spot coordinates for hills, historic sites and rivers are approximate; adjust them in `SP` in `index.html`.
- TourMate alerts reach phones only while Ocevia is open in the browser (background tabs usually work, a closed browser does not). Real push notifications would need a service worker and push server.
- **TourMate location needs https** (Render gives this) or `localhost`; phones on plain `http://192.168.x.x` will block location. Positions live in server memory only, stay for up to 3 hours after a traveller goes offline (so a lost person's last position can still be found), and are deleted when they tap *Leave group*.
- Gemini AI is built in (no settings screen). Set the free key once (see v8 notes below); without a key a built-in rule-based explanation is used.

## Layout and hosting notes (v7)
- Desktop: top bar with the animated Ocevia logo, icon navigation rail on the right. Mobile: bottom tab bar.
- The logo animates even when the operating system has "reduce motion" switched on (it is small and slow); other animations still respect that setting.
- TourMate needs the Node server. If the site itself is hosted on static hosting (GitHub Pages and similar), open TourMate and enter your Render/Node server address under "Server address". The server allows cross-site requests.
- Free hosts such as Render sleep when idle; the first TourMate check can take up to a minute, and the page says so while it waits.

## v8 changes
- **No header bar.** The logo, refresh and dark-mode buttons now float over the page, so the map uses the whole screen on desktop and mobile.
- **Phones:** choosing a location (dropdown, map tap, upazila marker, My location) zooms the map and then slides down to the weather automatically. A sticky **Back to map** button scrolls back up.
- **Zoom + border:** the chosen district / upazila is zoomed to and outlined (border polygons from OpenStreetMap Nominatim). If a border cannot be found, a dashed circle around the point is shown instead.
- **TourMate works without your own server.** If the Node server is not reachable (GitHub Pages, sleeping Render, any static host) TourMate switches to a **free public live relay** (ntfy.sh). Anyone who opens the site and enters the same group code joins that room (max 5). Use a long, hard-to-guess code: anyone who knows it can join. With the relay, chat is live only (no history) and a traveller shows as offline about 40 s after closing the page. The Node server, when online, is still used first.
- **Gemini AI built in, no AI settings box.** Option A (recommended): in Render add the environment variable `GEMINI_API_KEY` (free key from https://aistudio.google.com/apikey). The key stays on the server and the page calls `/ai`. Option B (static hosting): paste the key into `const GEMINI_KEY=''` near the top of the main script in `index.html`. That key is visible to visitors, so restrict it to your website in Google AI Studio.

## v9 changes
- Animated "Ocevia" wordmark (Pacifico font, letters wave and shift colour) beside the small logo.
- Page buttons work again (a header rule had blocked clicks). On desktop they float without a column box.
- 🎯 button under wind / rain / temperature shows your location on the map. Mobile only: a ⌄ arrow at the bottom of the map slides down to the weather without tapping a location.
- TourMate: faster joining (connection mode is remembered, shorter wait, auto-rejoin when you reopen the page), every chat message shows the sender's name above the text, join / leave notices, and 📷 photo sending (photos are shrunk to a small JPEG; tap a photo to enlarge).

## Deploy on Render with the Gemini key
1. Push the project to GitHub. Never commit the API key.
2. Get a free key at https://aistudio.google.com/apikey.
3. Render > New > Blueprint (uses render.yaml) or New > Web Service: runtime Node, build `npm install`, start `node tourmate/tourmate-server.js`, health check `/health`.
4. In the service open Environment, add `GEMINI_API_KEY` = your key, save (Render redeploys).
5. Open `https://<service>.onrender.com/health`: it should show `"ai":true`.
Free Render services sleep after 15 minutes idle (first request can take about a minute). TourMate chat/location also works without Render through the free relay.


## TourMate notes (v12)
- TourMate always talks to the Ocevia server that served the page (no separate public relay any more), so everybody who uses the same group code lands in the same room.
- A group holds up to 20 travellers (`TM_MAX_ROOM` environment variable changes this). A traveller who comes back with the same name from another phone/browser takes over their old offline entry instead of counting twice.
- The last known location and map photo stay in the group until the traveller leaves (or 7 days pass). They are saved to a small state file (`TM_STATE_FILE`, default in the system temp folder), so a server restart does not remove people.
- On Render's free plan the server sleeps after ~15 minutes without traffic. Point a free uptime monitor (e.g. UptimeRobot) at `/health` every 5 minutes to keep it awake.
- A website can only read GPS while its page is open. When the page is closed or the phone is locked, friends see the last known spot.


## v13 notes

**Free TourMate server (Render free plan)**
- `render.yaml` uses `plan: free`. The server pings its own `/health` every 9 minutes (Render sets `RENDER_EXTERNAL_URL` itself) so the free instance stays awake while it is running. For extra safety add a free UptimeRobot HTTP monitor on `https://YOUR-APP.onrender.com/health` (every 5 min).
- Free Render loses its disk on restart. To keep rooms and last locations through restarts, create a free Upstash Redis database and add `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` in Render, Environment. Optional.
- Phones whose network blocks live streams now fall back to polling every 5 seconds (`/tm/poll`), so everybody in a room is always listed.

**Location**: a website cannot ask for "Always" location or run GPS with the screen off. Ocevia asks for permission on phones before joining, keeps the screen awake while sharing, sends the last position when the page is closed, and the group keeps seeing that last position until you leave.

**Map**: starts on Bangladesh, zoom out for the whole world. All weather buttons are off at start. Clouds only appear when zoomed out. A cyclone near Bangladesh is shown as a spinning swirl (GDACS list; Open-Meteo model estimate as backup).


## v14 notes
- **Cyclone alert**: tap the red alert card (or the red bar on the map) and the map flies to the cyclone.
- **AI forecasting page**: one compact row (district, upazila, 🔍 search), one row (📍 My location + place name), then the weather box, then the maroon **Graph generator** button.
- **Graph generator** (full-screen popup, ✕ top right): tiny start/end calendars (past 5 years, forecast up to 16 days), a variables list (max 4 at once), a graph for the selected place and dates, tap-to-hide variable chips, hover/touch values and **Download PNG**.
  - Forecast data: NOAA GFS through Open-Meteo (`gfs_seamless`; RRFS is only inside that data over the USA). Past data: ERA5 (older than 90 days) / GFS archive (last 90 days). Ranges over 10 days are shown as daily values (rain = daily total).
  - Wave height and water temperature exist only for coastal points. UV index is not available for dates older than about 90 days.
  - Cyclones: counted from GDACS records whose track area covers the selected place (approximate).
- **Logo**: smaller, with a moving shine on the letters, rocking ship and moving waves.
- **TourMate connection fix**: a saved old "own server address" is now ignored when the page comes from the Ocevia server; joining no longer waits for the location prompt; automatic retries (5 tries) while a free server wakes up; the room opens right after joining and the status no longer stays on "Connecting…" when only the 5-second backup channel works. Server: longer keep-alive timeouts (stops random resets behind Render's proxy), live stream is flushed at once, and a bad request can no longer crash the server.


## v17 notes
- **Home**: compact season box; the page opens on your own location (if allowed) and any location you choose later replaces it.
- **Graph generator**: data from 2000-01-01 to the next 16 days; warns before you pick wave/water-temperature for an inland place.
- **Tour guide**: places follow the chosen district/upazila/home location (radius grows instead of jumping to the whole country); *Why & risks*, *Weather*, *Route* share one row; new **Tour cost** button (travel + stay + food + activity, AI guideline).
- **Danger zone**: flood, erosion, **storm** and **high heat** bars; choosing a district/upazila shows only that place (plus hotspots within its radius).
- **Cyclones**: looser GDACS parsing, 3 GDACS endpoints + `/api/cyclones` server relay, and a status pill on the map.
- **Historical Map Analysis**: pick Before/After dates; Ocevia searches the window for the clearest image (MODIS/VIIRS daily, Sentinel-2 mosaic) and compares them in the browser (water, vegetation, erosion/accretion) with an AI write-up. Change layers and opacity work; tap a polygon to delete it; district/upazila/on-map location row is compact.
- **TourMate**: your own pin now looks like everyone else's (no extra letter circle / camera badge).

## v19 changes
- **Live weather:** the weather boxes (home, forecast, tour-guide cards, weather pop-up) re-check Open-Meteo every 60 s and show "Live · checked hh:mm:ss · data time hh:mm". Pressure is now sea-level pressure. Open-Meteo itself refreshes its current values about every 15 minutes (model data, not a weather station).
- **Map tap fills the District and Upazila boxes** (and the location name); the photo is only of that upazila / district.
- **Tour guide under a location:** choosing a district / upazila (or tapping "Any place") ranks the most famous places *inside* it (60% fame, 40% live weather). Curated list in `FAMD` (approximate coordinates) plus OpenStreetMap famous places.
- **Danger zone under a location:** district / upazila shows its own risk, the known danger zones inside that district, and an upazila-by-upazila risk ranking.
- **Tour Cost:** every row is a coloured button that opens its own details panel with Back, "Add to my trip" and a live group / per-person total. Hotels, restaurants, car rental and attractions come from OpenStreetMap; prices are estimates, never confirmed fares.
- **TourMate:** 999 dials directly; Police / Hospital are cached, looked up in parallel, and any pin or name routes from your position.

## Restore Gemini AI (important)

The server does not include an API key in the ZIP. If Gemini worked before and stopped after redeploying, check the deployment environment first:

- **Render:** open the Ocevia service → Environment → add/restore `GEMINI_API_KEY` with the existing key from Google AI Studio → save and redeploy. `render.yaml` declares this variable but `sync: false` deliberately does not supply its secret.
- **Local:** copy `.env.example` to `.env`, set `GEMINI_API_KEY=your_real_key`, then run `npm start`. The server reads `.env` automatically. Never publish `.env` or put a real key in `index.html`.
- Open `/ai/test` on the same deployed site. It reports whether the key is present and the model/API error without exposing the key. If `keySet` is false, restore the environment variable; code alone cannot recreate a missing secret.

The Gemini fallback order now prefers `gemini-3.8-flash`, then `gemini-flash-latest`, then `gemini-3.1-flash-lite`; old 2.5/2.0-first fallbacks were removed.
