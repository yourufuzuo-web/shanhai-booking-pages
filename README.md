# 山海 LIVE SHOW — 线上预定页面

Live booking pages for Shanhai LIVE SHOW, a live-music bar in Langfang.

- **Seat map:** https://shanhailiveshow.com — 78 tappable tables, table type and minimum spend (weekday / Fri–Sat), connected-table pairs, WeChat booking button
- **Drink menu:** https://jiushui.shanhailiveshow.com — 7 tabs (recharge / beer / spirits / props / snacks & drinks / birthday / à la carte), 25 menu images

## What's in this repo

- `seatmap/index.html` — the seat-map page (single file, no build step)
- `seatmap/hotspots.json` — coordinates for all 78 tables, measured from the venue map
- `drink-menu/index.html` — the drink-menu page (single file, no build step)

Menu / map images are served from Tencent Cloud COS in production and are not
committed here; the pages fall back to local images when present.

## Notes

- Built with Muse (AI assistant) in December 2026, iterated table by table
  with the venue owner.
- Booking is via WeChat / phone — no payment is taken on the page.
- Prices and minimums are in the venue's own images and in `hotspots.json`
  (seat-map data); update those two places together when prices change.
