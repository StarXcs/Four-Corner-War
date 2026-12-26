<img width="1910" height="903" alt="Screenshot 2026-12-25 205055" src="https://github.com/user-attachments/assets/888c02f9-9942-4421-a916-9bf483a1c208" />
# Four-Corner-War

A top-down arena battle game for the browser, in the style of old Flash games. Four armies start in the corners of a square arena, claim land, grab buffs and fight until one color is left.

The whole game is one file, `index.html`. It uses plain HTML, CSS and JavaScript, with no libraries, build step or image files.

## Run it

Open `index.html` in any modern browser.

To run it from a local server instead:

```
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

## Put it online

Upload `index.html` to any static host, such as GitHub Pages, Netlify or itch.io.

## What's in it

- **Quick play**, with a guided first battle for new players
- **Campaign** with 10 battles and 30 stars
- **Custom battle:** color, map, weapons, army size and difficulty
- **Four maps:** Open, Forts, Keep and Cross
- **Enemy personalities** that change during the battle
- **Upgrades, records, autosave and undo**
- **Accessibility options:** game speed, volume, text size, team shapes, outlines and reduced motion

## Controls

| Action | Touch or mouse | Keyboard |
|---|---|---|
| Pick a target | Tap an enemy card | 1, 2, 3 |
| All-out attack | Button | Q |
| Split defense | Button | T |
| Full defend | Button | E |
| Clear orders | Tap the lit mode again | R |
| Undo | Undo button | U |
| Send attackers to a spot | Press or drag on the arena | WASD or arrows |
| Zoom | Pinch or scroll | Z, + and - |
| Move the view when zoomed in | Drag on the mini-map | Shift + arrows |
| Fast forward, up to 16x | ▶▶ button | . and , |
| Pause | Pause button | P |

## Change the game

These settings are near the top of the `<script>` in `index.html`:

| Name | What it controls |
|---|---|
| `TUNE` | Health, speed, damage, reinforcements, claiming |
| `CAMP` | The 10 campaign battles |
| `ARMS` | Weapons and their perks |
| `LEVELS` | Easy, Normal and Hard |
| `BUFF` | Buff squares |
| `MAPS` | Walls and gates |
| `TRAITS` | Enemy personalities |

Further down, `LOOK` sets each map's colors, and `FIGHT` and `CUES` set the sounds.

Keep `N` (squares per side) at 15. The maps and pillars are laid out for that size.

## Saving

Settings, records, campaign progress and the current battle are saved in the browser with `localStorage`.

When the game runs as a Claude artifact, records and campaign progress can also sync to the player's Claude account. Anywhere else, they stay on that device.

## Good to know

- The fonts load from Google Fonts. Offline, the game uses the device's own font.
- It was tested in Chromium at phone and desktop sizes, but not yet in Safari or Firefox.
- 100 men per color puts up to 400 or more men on the field. If it stutters, use 30 or 60.
