# Fill the Cup: live overlay (spec)

A goal-meter overlay for live-shopping streams: a crystal trophy that fills with molten gold as orders land.
It runs live in the browser and works as an OBS Browser Source (400×540, transparent).

- **Demo page:** https://akultange.github.io/fill-the-cup/
- **OBS:** add a Browser Source at 400×540 with `https://akultange.github.io/fill-the-cup/?obs=1`. It runs a looping demo show. Keys in the Interact window: O order, B burst, T next tier, F fill, R reset.
- **Brands:** add `&brand=ice` or `&brand=crimson` to re-skin the same cup (colours, metal, logo, fonts, confetti). Both are made-up demo brands; each brand is one theme entry.
- **Lite:** add `&quality=lite` for weaker streaming PCs: no bloom, 2× MSAA, half the particles, 30 fps cap.
- **Walkthrough video (30 s):** https://akultange.github.io/fill-the-cup/video/

Four moments: order alert (coin with the buyer's name, bursts stack into a combo), tier unlock, Super Cup transformation, and idle states for the normal and Super stages.

Spec work by Luka Skhiladze · [skhiladze.com/work](https://skhiladze.com/work)
