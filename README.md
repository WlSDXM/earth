# earth

> A living ocean for [ZigZag FM](https://www.zig-zag.fm/): Kana/ASCII/dither visuals, sonar, fishing, sea life, and more. Userscript for Tampermonkey.

## Screenshots

<img width="1270" height="614" alt="Screenshot 2026-11-13 021737" src="https://github.com/user-attachments/assets/c7c0ddcf-8a07-4deb-ad51-232c3054c8e9" />
<img width="2557" height="1240" alt="sssalt" src="https://github.com/user-attachments/assets/356e5a57-e7fd-4a13-86e9-2f976bd42d07" />
<img width="1675" height="955" alt="Screenshot 2026-11-13 220858" src="https://github.com/user-attachments/assets/cd826dbe-8360-4e3a-9af5-1ce72e72fe2e" />
<img width="1916" height="912" alt="Screenshot 2026-11-19 123439" src="https://github.com/user-attachments/assets/4e76bd1e-0306-4eb9-a7e8-29478558ae94" />
<img width="1915" height="911" alt="Screenshot 2026-11-19 124507" src="https://github.com/user-attachments/assets/f91e4cd6-b268-4751-9a99-0106cd978b6e" />
<img width="967" height="725" alt="Screenshot_2026-11-19_at_10 01 10" src="https://github.com/user-attachments/assets/26cd820e-acd9-4d8f-9c79-a39bc267e7a3" />

##  Features

### Visual Modes
- **Kana (Katakana)**, **ASCII**, **Dither**, and **Native** (ZigZag FM's own map with every effect on top)
- **CRT mode**, **Glitch mode**, **Matrix rain**, and **Shockwave** effects
- Island and genre names always stay crisp on top of the effects

### Ocean & Atmosphere
- **Ocean looks** — Dark (night sea), Aurora, Lagoon, Reef, and Real (satellite-style open ocean)
- **Realistic surf** — waves bend around every coast, break in sets, and leave foam and swash on the shore
- **Wave speed** slider
- **Caustics** — sunlight dancing on the sea bed in the shallows
- **Bioluminescence** — breaking waves and your wake glow blue, with drifting sparks
- **Clouds** — drifting over the sea and islands, casting shadows
- **Rain** — light, medium, heavy, or heavy with lightning: ripples on the water, splashes on land
- Fog banks, storms, a whirlpool, and a full day/night cycle with a moon
- Seagulls circling above your boat

### Gameplay & Interactivity
- **Sonar** — ping your surroundings from your boat
- **Fishing** — cast a line and fill out a full logbook of your catches
- **Sea life** — whales, dolphins, sharks, turtles, octopuses, and the occasional kraken appear on the map; wildlife reacts to your boat
- **Encounters** — whirlpools, icebergs, floating bottles, and treasure can show up as you sail
- **Audio-reactive visuals** — effects respond to whatever's playing

### Music Visualizers
- **Bars**, **Layered bars**, **Sine waves**, **Ridgeline**, **Ocean**, **Scope**, **Waterfall**, **Kana columns**, and **Kana matrix**
- **Visualizer colours** — presets (ocean, sunset, neon, vaporwave, fire, forest, sakura, gameboy, mono, matrix), match your ocean look, or pick your own three colours
- Colours can stay still, shift on every beat, slowly drift, or glow with the bass

##  Performance & Display Settings

- **Quality option** — dial the effects down if things get heavy on your machine
- **Cell size slider** — adjust the rendering cell size to taste
- **Native source map** — option to use the native source map alongside the other effects

##  How it works

Instead of heavy CPU processing, earth intercepts the WebGL canvas that ZigZag FM uses to draw the map. It captures the map frames and passes them through a custom GPU shader pipeline.

This shader shrinks the map into a grid, averages the colors, and renders ASCII, Dither, or Kana characters using a pre-rendered font atlas. Because the effects are calculated on your graphics card, the script can layer complex ocean waves, audio-reactive pulses, and sonar sweeps on top of the map without slowing down your browser. Audio data is captured securely via an injected script inside the YouTube player.

##  Compatibility

- Tested on **Firefox** and **Brave**
- Works on **Windows** and **macOS**
- Requires a userscript manager — [Tampermonkey](https://www.tampermonkey.net/)

##  Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) for your browser.
2. Install the script from this repo: **(https://github.com/WlSDXM/earth/releases/tag/v2.18.2)**
3. Press **Alt+Q** (Mac: **Option+Q**) for the settings panel. See the hotkey sheets for Windows and Mac in the release.
4. Open [ZigZag FM](https://www.zig-zag.fm/) and set sail.

##  License

MIT. See [LICENSE](LICENSE) for details.

##  Special Thanks

SVDOG, SALT, & KEIIZ for testing/providing screenshot's <333
