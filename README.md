# Lode Runner — for Omarchy Game Vibes

The 1983 classic as a one-file [Omarchy](https://omarchy.org) Game Vibes game:
run, climb ladders, cross ropes, dig holes to trap the guards, grab every coin,
then climb the exit ladder out the top. All 150 classic levels, 5 lives,
250 points per coin + 500 per level. A trapped guard coughs up the coin it was
carrying onto the lip of the hole — dash across and pinch it back.

![Gameplay](screenshot.png)

## Install in Game Vibes

```bash
omarchy games vibes install https://github.com/ecalzz/omarchy-loderunner-game.git
```

Or from the Omarchy menu:
**Install → Gaming → Game Vibes**, then paste the repo URL.

## Play online

A GitHub Pages build is published from this repo's `main` branch: open the
repo's Pages URL in a browser and play — no install needed. (`index.html`
loads Game Vibes' `../three.min.js` when present and falls back to the bundled
`three.min.js` beside it, which is what makes the Pages version work.)

## Controls

| Key | Action |
|---|---|
| ← → / A D | Run |
| ↑ ↓ / W S | Climb ladders, hang on ropes |
| Z / X | Dig a hole to your left / right |
| R | Restart level (lose a life) |
| ← → on title screen | Choose starting level (up to your unlocked level) |
| Esc / P | Pause |
| M | Sound on/off |
| ? | Help |

Runs at a relaxed 25 engine ticks/second (the original plugin runs 45);
guards sit in dug holes a little longer before climbing out.

## Credits

Engine, tile set, level parser and the 150 level layouts are adapted from
[gregoftheweb/omarchy-loderunner](https://github.com/gregoftheweb/omarchy-loderunner)
(MIT, © gonzo 2026; see `LICENSE`), itself converted from the Simon Hung
JavaScript port of the classic Broderbund level set. Rendering as a 3D-lite
three.js board, scoring, synthesized sound, level select and the relaxed
tempo are new. three.js r180 (MIT) is bundled as `three.min.js` for the
Pages build; Game Vibes provides its own copy at `../three.min.js`.
