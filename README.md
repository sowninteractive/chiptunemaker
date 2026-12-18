# Chiptune Maker

Make retro music in the browser by clicking squares. The grid is constrained to the key and the chord, so it sounds right before you know what you're doing.

![Chiptune Maker](docs/screenshot.png)

**[Open Chiptune Maker →](https://sowninteractive.github.io/chiptune-maker/)**

## What it does

- Pick a mood, then press play and edit live
- Sixteen-bar sections with lead, harmony, bass and drum lanes
- One chord per bar; squares that fit the chord are marked
- Echo, tone, evolve and swing, all adjustable
- Chain sections into a song with a one-time intro, then export the loop

## Why the grid is constrained

Most sequencers assume you can hear when a note is wrong. This one assumes you can't yet. Every note you can place fits the current chord, so the worst case is boring rather than broken. Change the chord and the available notes change with it.

## Built with

Vanilla JavaScript and the Web Audio API. Single file, no dependencies, no build step.

## Run locally

Download the repo and open `index.html`.

## License

MIT. Use it, fork it, ship it, no attribution needed.

Built with AI assistance for prototyping; design and mechanics are hand-tuned.
