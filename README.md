# Stella Compass

A fan-made **Stella Sora** toolkit: a database, team builder, collection tracker and team recommender. It's a static site: `npm run build` outputs plain files in `dist/` that any static host can serve.

> Not affiliated with Yostar. Stella Sora and all its assets © Yostar, Inc.

## Features

| Area | Pages |
|---|---|
| **Home** | Dashboard: daily and weekly reset timers, events (on now / next / archive), live banners, upcoming birthdays, trekker of the day |
| **My account** | **My Collection**: mark owned trekkers and discs, with bulk actions, progress stats and JSON export/import · **Team Builder**: preset visualizer with share links, PNG export, saved presets, Musical Note and Harmony tracking, **recommendations for any main trekker** |
| **Library** | Trekkers (skills with level sliders, potentials, talents, stats, gifts, upgrade costs) · Discs (Melody and Harmony skills, note requirements, support notes) · Emblems · Enemies · Monolith · Birthdays |
| **Teams** | Community Builds (StellaDB guides, rendered with potential, disc and skill icons) |
| **Schedule** | Banners · Events & Roadmap (interactive timeline) |
| **Combat** | Raids · Raid Ranking · Boss Blitz · Blitz Ranking · World Boss |
| **Calculators** | Affinity (gift planner with loved-gift bonus) · Resources (EXP, promotion and skill materials) |
| **Site** | ⌘K / Ctrl+K search, light and dark themes, mobile layout, Changelog, About & Credits |

### How the recommender works

Pick a main (vanguard) trekker in the Team Builder. Every candidate support, main disc and support disc gets a score from four signals, and each reason is shown next to its pick:

1. **Element & role synergy**: same element, Support/Versatile role, and whether a support's potentials buff the damage type your main relies on (Auto Attack, Skill, Ultimate, Mark or Minion, worked out from the main's skills and potentials).
2. **Community builds**: appearances in curated StellaDB builds for that main.
3. **Leaderboard meta**: how often top-100 Boss Blitz and raid players pair them, across every tracked season (weighted down when only a few teams exist).
4. **Disc notes / Harmony fit**: main discs that boost your main's damage type and element, and support discs whose Musical Notes unlock those main discs' Harmony skills.

Turn on **Only what I own** and anything you don't own is replaced with your closest owned option (same element and role, overlapping buffs). The original pick stays visible so you know what you're missing.

The logic lives in `src/lib/recommend.ts` if you want to tune the weights.

---

## Run it locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
npm run sync       # refresh public/data from the upstream repos
npm run build      # production build in dist/
npm run preview    # serve the production build locally
```

### Keeping data fresh

Game data lives in `public/data/` and is included, so the site builds without network access. To update it, run `npm run sync`, then rebuild and redeploy. The script pulls the latest trekkers, discs, banners, events, rankings and community builds. If one source is unreachable, it keeps the previous file for that dataset.

### Deploying

The build uses relative paths and hash routing (`#/trekkers`), so `dist/` works from any URL or subfolder with no server configuration.

### Customizing

Edit `src/config.ts` to set the site name, tagline, version, and optional source and feedback links. The footer and About page hide those links while they're empty.

## Project layout

```
scripts/sync-data.mjs          pulls and slims upstream data → public/data/*.json
public/data/                   the synced data (committed, so builds work offline)
src/config.ts                  site name, links, version
src/lib/recommend.ts           team recommender
src/lib/collection.ts          collection store (localStorage + export/import)
src/pages/                     one file per page
src/components/                layout, search, pickers, markdown renderer, UI bits
```

Your collection and saved presets live only in the visitor's browser (`localStorage`). There is no server or account system.

## Data sources & credits

- Game data: [AutumnVN/ss-data](https://github.com/AutumnVN/ss-data) (GPL-3.0)
- Images: [AutumnVN/ssassets](https://github.com/AutumnVN/ssassets), loaded straight from GitHub
- Rankings: [AutumnVN/ssleaderboard](https://github.com/AutumnVN/ssleaderboard) (GPL-3.0)
- Community builds: [AutumnVN/stelladb](https://github.com/AutumnVN/stelladb) (AGPL-3.0)
- Inspired by [KiyoStella](https://kiyostella.vercel.app/) and [StellaBase](https://stella.ennead.cc/)

## License

**AGPL-3.0-or-later**, because the site includes StellaDB's AGPL-licensed community builds. If you run a modified version publicly, you must make your source available, for example by setting `sourceUrl` in `src/config.ts` to wherever the code is published.
