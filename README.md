# Diamond Ledger

A personal sports research viewer for six sports — **MLB, NFL, NBA, NHL, college football and college basketball** — with a **Parlay Lab** for exploring hypothetical multi-leg tickets.

**▶ Live site: https://clone9786.github.io/diamond-ledger/**

## What is this?

Diamond Ledger gathers each day's games, model forecasts and reported prices into a single "sports desk" you can browse. It's a hobby project, built for curiosity and for playing around with friends — a way to see how a model reads a slate and to experiment with parlay combinations.

**It is not betting advice.** The forecasts carry no validated betting edge, the figures are illustrative model scenarios, and nothing here is a tip, a prediction you should act on, or a recommendation to wager. Treat it as entertainment.

## How to use it

1. Open the live site. The **home page** shows today's slate across every sport — click any matchup to inspect its forecast and the reported market.
2. Use the search box, sport filters and sort options to find games.
3. The navigation also has **Prices** (every priced selection across sports), **Pick record** (how past picks did), **Team stats**, **Teasers** and **Playoffs**.
4. Open **Parlay Lab** from the top navigation to build a hypothetical ticket: choose a sport, number of legs, and how to rank candidates, and the lab estimates a hit chance and payout for each combination. "Full-hit chance" means every leg wins; payouts and returns shown are illustrative only.

The published site is read-only — the "Update" and "Refresh" buttons simply load the latest published data. Timestamps throughout show how fresh the data is. Scheduled updates run roughly every 30 minutes and can occasionally be delayed.

## Notes

- The forecasting and calculation code lives in a separate private repository; this repo holds the scheduled publishing workflow (`.github/workflows/refresh.yml`), which rebuilds and deploys the whole site from that code on every run. All sports update independently of any owner machine.
- `preview/` is a static snapshot of the viewer from October 2026. It is not what the live site serves.
- This is a personal trial, not a commercial hosting deployment. The site exposes no owner dashboard. It sends anonymous, aggregate usage events (which page and features are used, phone/tablet/desktop, time active) to a private collector, with no cookies or identifiers, and sends nothing when the browser's Do Not Track or Global Privacy Control setting is on.
- No license to reuse the code or published material is granted.
