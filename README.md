# Colorful Fishes

A colorful aquarium in blue water: fishes swimming, a larger golden fish you
control that presents cupcakes to smaller fishes (and can eat the big
birthday cake, then sing — the cake returns after the song), crabs, lobsters, starfish, jellyfish, an
octopus, stones, a yellow submarine, and a mermaid sitting on a pile of
stones. It is also Leah's birthday scene — a "Happy Birthday Leah!" sign,
fireworks, and a cake with 24 candles on a table in front of the mermaid.

## ▶ Play now

- **GitHub Pages (once enabled):** https://pashhub.github.io/colorful-fishes/
  To enable: repository **Settings → Pages → Deploy from a branch → `main`,
  `/ (root)` → Save**, then wait about a minute.
- **Offline / local:** download `index.html` and open it in any browser. It is
  a single self-contained file (the birthday voice recording is embedded in
  it), so it plays with no internet and no build step.
- **Local server:** clone this repo and run `python3 -m http.server 8000`,
  then open http://localhost:8000/

## Controls

- Drag your finger (or mouse), or use arrow keys / WASD, to steer the big
  golden fish; smiling, it gives cupcakes to smaller fishes. Guide it to
  the big cake and it eats the cake, sings Happy Birthday, and the cake
  returns after the song.
- Tap the water or **Feed** to drop food; **+ Fish** adds a fish; **Bubbles**
  makes a burst of bubbles.
- **🌙 Night / ☀️ Day** switches dark night water.
- **🚢 Submarine On/Off** shows or hides the yellow submarine.
- **🔊 Sound / 🔇 Muted** toggles bubble sounds.
- **🎵 Sing Happy Birthday** plays Muse's voice singing to Leah, with lyrics,
  dancing candle flames, and fireworks.

## Files

- `index.html` — the whole app, standalone.
- `assets/happy-birthday-leah-voice.mp3` — the voice recording (also embedded
  in `index.html` so the single file works on its own).
- `space.json` — Muse space metadata.
