<div align="center">

<img src="assets/logo.png" alt="Voxelia" width="560">

### Infinite blocks. One HTML file. Free.

A blocky survival sandbox that runs in your browser — infinite worlds, caves, ores, crafting, smelting, mobs, day/night and TNT.<br>
No install, no account, no engine. Just open it and play.

[![Play in browser](https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-in%20your%20browser-66a83e?style=for-the-badge)](https://sehzad17silent-bot.github.io/voxelia/)
[![Download](https://img.shields.io/badge/DOWNLOAD-Windows%20%7C%20Mac%20%7C%20Linux-6f6f6f?style=for-the-badge)](https://github.com/sehzad17silent-bot/voxelia/releases/latest)

![Single file](https://img.shields.io/badge/game-1%20HTML%20file-ffff55?labelColor=2b1d12)
![Size](https://img.shields.io/badge/code-~800%20lines-ffff55?labelColor=2b1d12)
![Dependencies](https://img.shields.io/badge/dependencies-three.js%20only-ffff55?labelColor=2b1d12)
![License](https://img.shields.io/badge/license-MIT-ffff55?labelColor=2b1d12)

<img src="assets/flyover.gif" alt="Flying over a Voxelia world at sunset" width="720">

</div>

---

## What is this

I wanted to see how much game you can fit in **one HTML file**. Turns out: a lot.

Voxelia is a full voxel survival sandbox — procedurally generated infinite terrain, 4 biomes, caves, ores, a 3×3 crafting grid, furnaces, health and hunger, pigs, zombies at night, and TNT that actually blows holes in the world. Every texture is drawn by code at startup. There are **zero image files** in the game itself.

It runs in any modern browser, on a potato laptop, and there's a desktop app if you want it in your dock/taskbar.

Built with Claude as my technical cofounder.

## Screenshots

| | |
|:-:|:-:|
| <img src="assets/hero.png" alt="Sunset over the hills"> | <img src="assets/biomes.png" alt="Plains meeting snowy biome"> |
| **Sunset over rolling hills** | **Biomes blending into each other** |
| <img src="assets/beach.png" alt="Ocean and beach biome"> | <img src="assets/inventory.png" alt="Creative inventory"> |
| **Oceans and beaches** | **Inventory, crafting, creative mode** |

## Features

- 🌍 **Infinite, seeded worlds** — type any word as a seed, get the same world every time
- 🏔️ **4 biomes** — plains, forest, desert, snow — plus oceans, beaches, caves and ores (coal, iron, gold, diamond)
- ⛏️ **Mining with real break times** — tools matter, crack animation, item drops
- 🧰 **Crafting** — 2×2 in your inventory, 3×3 on a crafting table, 20+ recipes, tools in wood/stone/iron/diamond
- 🔥 **Furnaces** that smelt ore and cook pork in real time
- ❤️ **Survival** — health, hunger, fall damage, drowning, regen
- 🐷🧟 **Mobs** — pigs by day, zombies at night that actually chase you
- 💥 **TNT** — chain reactions, craters, knockback
- 🌅 **Day/night cycle** with sunsets, stars, moon and torch lighting
- 🌑 **Smooth lighting** — ambient occlusion + skylight + torchlight, baked per vertex
- 🕊️ **Creative mode** — every block, instant break, double-tap Space to fly
- 💾 **Auto-save** — your world is saved in your browser
- 📸 **F2 screenshots** with a watermark, and **shareable world links**

## Send someone your world

Every world is a seed. Press **Esc → Copy World Link** and anyone who opens it spawns in the exact same world:

```
https://sehzad17silent-bot.github.io/voxelia/?seed=voxelia
https://sehzad17silent-bot.github.io/voxelia/?seed=lava&mode=c
```

Found a crazy seed? Drop it in [Discussions](https://github.com/sehzad17silent-bot/voxelia/discussions) or the issues with a screenshot (**F2**).

<img src="assets/screenshot-share.png" alt="An F2 screenshot with the Voxelia watermark" width="640">

## Controls

| Key | Action |
|---|---|
| **WASD** | Move |
| **Mouse** | Look (click the game to capture the mouse) |
| **Space** | Jump / swim up — **double-tap** to fly in creative |
| **Shift** | Sneak (won't walk off edges) |
| **Ctrl / R / double-tap W** | Sprint |
| **Left click (hold)** | Mine / attack |
| **Right click** | Place / use (crafting table, furnace, TNT) |
| **1–9 / Wheel** | Hotbar |
| **E** | Inventory & crafting |
| **Q** | Drop item (Ctrl+Q drops the stack) |
| **F2** | Screenshot |
| **F3** | Debug info |
| **F11** | Fullscreen (desktop app) |
| **Esc** | Pause, save, share world link |

If your browser blocks mouse capture, just drag with the left mouse button (or use arrow keys) to look around.

## Download the desktop app

Grab the latest build from **[Releases](https://github.com/sehzad17silent-bot/voxelia/releases/latest)**:

| Platform | File |
|---|---|
| Windows | `Voxelia-x.y.z-win-x64.exe` (installer) or `Voxelia-x.y.z-portable.exe` (no install) |
| macOS (Intel + Apple Silicon) | `Voxelia-x.y.z-mac-universal.dmg` |
| Linux | `Voxelia-x.y.z-linux-x86_64.AppImage` or `.deb` |

It's the exact same game, fully offline, with the Voxelia icon, fullscreen on F11, and F2 screenshots saved to `Pictures/Voxelia`.

> **First launch warnings:** the app isn't code-signed yet (certificates cost money 😅).
> - **Windows:** SmartScreen → *More info* → *Run anyway*
> - **macOS:** right-click the app → *Open* → *Open*. If it says "damaged", run `xattr -cr /Applications/Voxelia.app`
> - **Linux:** `chmod +x Voxelia-*.AppImage` then run it

## Run it yourself

It's one HTML file — you don't need to build anything:

```bash
git clone https://github.com/sehzad17silent-bot/voxelia.git
cd voxelia
# open index.html in your browser, or serve it:
npx http-server -p 8080 .
```

Desktop app from source:

```bash
npm install
npm start          # run the Electron app
npm run dist       # build installers for your OS into dist/
```

## How it works (for the nerds)

Everything lives in [`index.html`](index.html). The only dependency is [three.js r128](https://threejs.org/), vendored in `vendor/` so it works offline.

- **Terrain** — seeded 2D/3D simplex noise. Height, temperature and moisture pick the biome; 3D noise carves caves; hashed noise places ore veins and trees.
- **Chunks** — 16×16×64 chunks streamed around the player (render distance 6). At most 3 chunks generated and 2 meshed per frame, so it never hitches.
- **Meshing** — only faces touching air/transparent blocks get emitted. Each vertex gets ambient occlusion (with quad flipping to avoid the AO seam), a skylight value from a per-chunk heightmap, and torchlight.
- **Rendering** — one custom `ShaderMaterial` for all opaque terrain, a second transparent pass for water/glass/leaves, custom fog that matches the sky color through the day/night cycle.
- **Textures** — a 256×64 atlas painted pixel by pixel on a canvas at startup: grass, stone, ores, planks, tools, crack stages, all of it. Item icons are rendered isometrically from the same atlas. The logo too.
- **Physics** — AABB collision resolved per axis with substeps, voxel DDA raycasting for block targeting, ray-vs-box for hitting mobs.
- **Saves** — only your edits are stored (per chunk) in `localStorage`, so the world regenerates from the seed and saves stay tiny.
- **Audio** — every sound is synthesized with WebAudio. No audio files either.

## Roadmap

Ideas I'm thinking about — open an issue if you want one of these badly:

- [ ] Multiplayer (WebRTC, peer-to-peer)
- [ ] More mobs (sheep, skeletons, cave spiders)
- [ ] Redstone-style logic blocks
- [ ] Villages and structures
- [ ] Touch controls for phones
- [ ] World export / import
- [ ] Texture packs

## Contributing

PRs welcome. The one rule: **the game stays a single HTML file** with three.js as the only dependency. Keep it fast on low-end machines.

1. Fork it
2. Edit `index.html`
3. Open it in a browser, make sure the console is clean
4. Open a PR with a screenshot or GIF

## Credits

- Game, art and code: Sehzad
- [three.js](https://github.com/mrdoob/three.js) (MIT)
- [Silkscreen](https://fonts.google.com/specimen/Silkscreen) font by Jason Kottke (SIL Open Font License)

Inspired by the whole blocky-sandbox genre. Voxelia is an independent project and isn't affiliated with any other game or company.

## License

[MIT](LICENSE) — do whatever you want, just keep the notice.

<div align="center">

**If this made you smile, drop a ⭐ — it genuinely helps more people find it.**

</div>
