# Ride Peravurani

## Run
    npm install
    npm run dev

## Deploy
Push to GitHub, import the repo in Vercel (Vite preset). No environment variables or keys.

## Data
Roads, buildings and named places load from OpenStreetMap (Overpass API) on first visit and are cached in the browser
(clear the `town` localStorage key to refresh). Only mapped places appear as missions. Palms and building heights are approximations.

## Controls
WASD / arrows, Shift boost, Space handbrake, V camera, H horn, R reset.

## Not built yet
Supabase login, saves and leaderboard; full zoomable map and turn-by-turn routing; detailed vehicle models;
collisions; rain and ambient sounds; separate profile and settings pages.

## Launch update
Landing page, share metadata, `public/og.png`, `public/instagram.png`, sitemap, and an OSM snapshot taken during `npm run build`.
If your site URL differs from https://rideperavurani.vercel.app, replace it in index.html, public/robots.txt and public/sitemap.xml.
Multiplayer, leaderboard and usernames are not implemented.
