# Mara and the Last Lighthouse

A complete point-and-click adventure game, written from scratch in vanilla
JavaScript + canvas 2D. No libraries, no network requests, no image or audio
files — every background, character and sound is drawn or synthesized in code.

## The story

Mara, a young lighthouse keeper, must relight the lamp before the fishing
boats return at dusk. The lamp needs oil. Her grandmother's note says Bram
the fisherman keeps the oil-barrel key under the third flowerpot in the
square — and that he likes to be asked first.

## How to play

- Click a glowing hotspot to walk over and look, take or use it.
- Click an object in your satchel to pick it up, then click a hotspot to use
  it there. Click the object again to put it away.
- Talk to Bram. He remembers whether you asked first.
- Pause, Undo and Reset sit at the top right (Esc, U and R work too).
- Your progress saves itself in the page address (`location.hash`) — reload
  the page and the evening waits for you. No localStorage, no cookies.

The chain: read Gran's note → take the key from the third flowerpot → unlock
the barrel → fill the empty oil can → pour oil into the lamp → strike the
flint. About 2–10 minutes.

## How to run

Serve `game/` from any static server and open `index.html`, e.g.:

```sh
cd game && python3 -m http.server 8080
```

Then open <http://localhost:8080>. Screenshot presets: `?shot=title`,
`?shot=cottage`, `?shot=square`, `?shot=win`.

## Layout

- `game/index.html` — the page and canvas
- `game/src/main.js` — bootstrap, game loop, input, screens
- `game/src/state.js` — the shape of one game
- `game/src/scenes.js` — the three scenes, hotspots and the puzzle chain
- `game/src/art.js` — everything painted in code
- `game/src/audio.js` — WebAudio synthesized sounds
- `game/src/dialogue.js` — every line of writing, including Bram's memory
- `game/src/inventory.js` — the satchel strip and item icons
- `game/src/save.js` — autosave in `location.hash`
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json`
- `vendor/makefun-game.ts` — the kit's library, unchanged
