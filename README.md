# ✨ Spellstorm: Magic Sandbox

A 3D wizard sandbox built for phones (made with a Galaxy Z Fold in mind, folded or unfolded). Thirteen over-the-top spells, a painted meadow full of towers that crumble block by block, and a Rewind spell that puts it all back together.

**▶ Play it:** `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`

---

## Spells

| | Spell | What it does |
|---|---|---|
| 🔮 | Arcane Barrage | A storm of homing magic missiles |
| ⚡ | Thunder Spear | A sky rune that hammers the ground with lightning |
| ❄️ | Glacial Rift | Giant ice spikes erupt in a line, then shatter |
| 🗡️ | Sky Rend | A colossal crescent blade that slices towers in half |
| 🌠 | Starfall | Dozens of shooting stars rain down |
| 🌪️ | Fire Cyclone | A tornado of flame that sucks everything up |
| 🌀 | Gravity Well | Lifts everything into the air, then slams it down |
| 🌈 | Prism Beam | A rainbow laser you sweep to carve the ground |
| ☄️ | Meteor | One enormous burning meteor and a crater |
| 🕳️ | Singularity | A black hole that devours things, then goes nova |
| ☀️ | Supernova | A newborn star that explodes |
| ⏳ | Rewind | Every block, tree and crater flies back into place |
| 🔥 | Cataclysm | The sky darkens and a pillar of light levels everything |

## Sandbox tools

- 🐢 **Slow motion** (0.4× and 0.15×): the world slows down, you don't
- 🌙 **Night mode**: stars come out and every spell glows harder
- ♾️ **Chaos mode**: no cooldowns
- ♻️ **Rebuild** the world instantly, and 📖 → Sandbox to **spawn** towers, walls and crates wherever you aim
- **Graphics settings** (Low / Medium / High) if your phone needs it

## Controls

- **Move:** left thumb anywhere on the left side
- **Look and aim:** drag anywhere else. Spells land on the glowing ring under the crosshair
- **Cast:** tap a spell button
- **Jump:** tap again in the air for up to 3 air-jumps. **💨 Dash** zips you along
- **Computer:** WASD to move, drag the mouse to look, number keys for spells, Space to jump, Shift to dash, R to rebuild

## Put it on GitHub Pages

1. On GitHub tap **+ → New repository**, name it (for example `spellstorm`), make it **Public**.
2. **Add file → Upload files** and upload: `index.html`, `manifest.webmanifest`, `icon.png`, `sw.js`, `README.md`
3. **Settings → Pages**, Source: *Deploy from a branch*, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two your game is at `https://YOUR-USERNAME.github.io/spellstorm/`

Each game lives in its own repository, so you can have as many as you like on one account.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game, with the 3D engine (three.js) built in, so no build step |
| `manifest.webmanifest` | Lets phones install it full-screen on the home screen |
| `sw.js` | Makes it installable and playable offline |
| `icon.png` | App icon |

## Credits

Spellstorm is an original game. Built with [three.js](https://threejs.org) (MIT licence). Title font: Cinzel (SIL Open Font License).
