# Cineworld Ticket Drops

Tracks every film that goes on sale at Cineworld Ireland (cineworld.ie, Cineworld Dublin)
and logs the moment tickets first become available.

## Run

Double-click `start.bat`, or run `node server.js`, then open http://localhost:4321.
Requires Node 18+ and curl (built into Windows 10/11).

The tracker only records drops while it is running. Leave it running, or add a shortcut to
`start.bat` in your Startup folder (Win+R → `shell:startup`) so it starts at login.

## How it works

- Every 12 hours (and whenever you press **Check now**) the server reads cineworld.ie's own API:
  `scheduledMovies` (every film with bookable showtimes) and `schedule` (each showtime with
  format, occupancy and booking link). Press **Check now** when you know tickets are due to go on sale.
- A film appearing there for the first time is logged as **New** (tickets released). The log
  also records **Dates** (new show days added), **Left** (no more showtimes) and **Back**
  (on sale again).
- **Coming soon** lists films that have a page on cineworld.ie but no showtimes yet. The site keeps that list
  in a Gatsby static-query file (`/page-data/sq/d/<hash>.json`, found via the homepage's `staticQueryHashes`).
  New listings are logged as "announced"; when tickets open, the film shows up as a normal new drop.
  It also reads Cineworld's live `categories` API (New, Premiere, Pre-book, Special Screenings, ...): films in a
  category with no page and never seen on sale are added too, and each film's categories show in its panel.
- **Watchlist**: type films you see in the Cineworld app (e.g. Unlimited screenings, which the website doesn't
  list). It's stored in your browser only; each refresh matches the titles against cineworld.ie and alerts you
  when one gets a page or tickets.
- The first run records the films already on sale as a baseline ("tracked since").
- History is saved to `data/state.json`. Delete it to start over.
- **Fresh ticket drops** (top of the page) lists new films and new dates. **Likely to sell out** rates films by
  how full their screenings are, how fast they filled between your checks, IMAX/4DX screens, preview
  screenings, Q&A events and how few showings there are.
- **My hours** (default Mon–Fri 08:00–16:30, 30 min travel buffer, +20 min trailers) picks the
  ★ best screening for you: the earliest one outside work that is under 70% full. Saved in your browser.
- The page refreshes every minute. Click **Notify me** to get a desktop notification for each new drop.

Settings (environment variables): `PORT` (default 4321), `POLL_MINUTES` (default 720 = 12 h).

Cloudflare blocks Node's built-in HTTP client on cineworld.ie, so requests go through `curl`.

## GitHub Pages

The page is published at https://w0pz.github.io/cineworld-tracker/ so you can see it from your phone.

cineworld.ie blocks requests from GitHub's servers, so **the checks run on your PC**: while `start.bat`
(or `node server.js`) is running, each check (every 12 hours, or **Check now** on the local page) commits
`data/state.json` and pushes it to GitHub. `.github/workflows/check.yml` then rebuilds the page from that
file; it never contacts cineworld.ie. The published page shows when it was last updated and has no
Check now button. Set `PUBLISH=0` to stop pushing.

To test the static page locally: `node server.js --build --out site`, serve `site/`, and add `?static` to the URL.
