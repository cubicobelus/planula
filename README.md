# Planula

A 2D colony sim where you grow from one coral larva (a planula) into a living reef city that raises its own island.

![Planula: a grown coral reef rising toward the surface.](preview.jpg)

## Play

**[▶ Play in your browser](https://cubicobelus.github.io/planula/)**: nothing to download or install.

To play offline, download the repo and open `index.html` in a browser. The game is that one file, with nothing to install or build. It saves itself in the browser.

## How a run goes

You start as a single larva. Swim to a rock, settle, and catch plankton with your tentacles. The energy buds new polyps, and the reef grows from there, cell by cell, in whatever shape you build.

| Stage | How you reach it |
|---|---|
| **Polyp** | Settle on rock |
| **Colony** | 5 polyps |
| **Reef** | 60 polyps on 3 rock patches, 2 coral types, 3 resident species |
| **Reef crest** | 250 polyps, 6 species, and a storm season with under 10% of the reef lost |
| **Atoll** | A crest 12 columns wide at the surface, and 100 sand |
| **Island** | Survive the final cyclone with enough crest and land still standing |

If the cyclone wins, it comes back in a later storm season and you try again. Once the island has risen, you can keep playing the same reef.

## What is in it

- **Four coral types** (branching, plate, brain and sea fan), plus anemones that shelter clownfish.
- **Shape matters.** Coral shades what is below it, slows the current behind it, and thin branches snap in storms.
- **Residents** move in when the reef has the right home for them: clownfish in an anemone, a moray eel in a tunnel, cleaner shrimp in a cave, and more. Each has a job.
- **A year with four seasons**, day and night, and trouble to match: heat waves, storms, seaweed, disease, worms and crown-of-thorns starfish.
- **A tech tree** of about 40 unlocks, from self-feeding polyps to coral genetics.
- **A field guide** that fills in as you meet things, a reef report that points at the biggest problems, and 17 achievements.

## Controls

Planula needs a computer with a mouse and keyboard. On a phone it only shows a screen to send yourself the link.

| Key or mouse | Does |
|---|---|
| WASD or arrow keys | Swim as a larva, pick a direction as a polyp |
| Hold the mouse | Catch plankton with your tentacles |
| Click a glowing cell | Bud a new polyp there |
| Direction, then hold Space | Bud by keyboard; as a larva, Space settles |
| Wheel, Z | Zoom, see the whole reef |
| Q (Shift+Q) | Next (previous) coral type |
| R | Leave the polyp and swim free as a larva |
| E or right click | Sting |
| F | Snap off a branch tip and throw it |
| G, then click | Guided growth: the colony grows toward that spot by itself |
| P | Growth plan: up, wide, thicken or off |
| V | Overlay: structure, light, flow or off |
| T | Tech tree |
| Tab | Reef report |
| B | Field guide |
| J | Achievements |
| M | Mute |
| 1 / 2 | Choose in an event card |

Some keys only do something after the matching unlock in the tree, or once the reef is big enough.

## Names

Planula is the public name. The repo started as "reef", so the code, save keys and some comments still use that name.

## License

MIT, see LICENSE.
