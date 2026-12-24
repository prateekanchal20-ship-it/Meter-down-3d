# Meter Down! 3D

A mobile-first, 60 FPS 3D HTML5 endless highway runner built with **Three.js (r128)** and procedural Web Audio API sound effects. Zero build step required — deploy directly to **GitHub Pages**!

## Features
- **Sculpted 3D Vehicle Collection (10 Rides):** Classic Auto, Royal Jaipur Auto, Cyber Neon Auto, Metro Scooter, Nitro Moto, City Turbo Hatch, Thar Trail SUV, Apex Supercar, Diwali Gold Auto, and Phantom Drift GT.
- **Neon Underglow Garage Customization:** Unlock and equip glowing underglow aura pads with a live rotating 3D showroom preview.
- **4 Dynamic Highway Biomes (Ways):** City Expressway, Coastal Sea Link, Desert Highway, and Mountain Ghat (auto-cycling every 420m or selectable manually).
- **Rich 3D Traffic & Twists:** Cars (with turn-signal blinkers), Autos, Bikes, Vans, Trucks, Buses, Police SUVs, Ambulance emergency lane-clear events, FASTag Toll Gates, Oil Spills & Water Puddles, Monsoon Rain, and Night Blackout 2X mode.
- **3 Lifelines + Heart Pickups:** Survive crashes with brief invincibility shields and grab extra hearts on the road.
- **Retention Mechanics:** Track Word Hunt (`M-E-T-E-R`), 3D Mystery Crates, 3D `PERSONAL BEST` finish arch, 7-Day Login Streak, Top-10 Local Leaderboard, and Permanent Score Multiplier mission sets.
- **Controls:**
  - Mobile: Swipe Left/Right, Swipe Up (Nitro), or use on-screen Buttons (`BRAKE`, `HORN`, `NITRO`).
  - Desktop: `Arrow Keys` / `WASD` (`Down`/`S` to Brake), `H` for Horn, `Space`/`Up` for Nitro, `P`/`Esc` to Pause.

## Run Locally
Open `index.html` directly in any modern browser, or run a local static server:
```bash
npx serve .
```

## Push to GitHub & Deploy on GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit: Meter Down! 3D"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```
Then go to **Settings → Pages → Source: `main` branch (`/root`)** and save to get your live playable URL!
