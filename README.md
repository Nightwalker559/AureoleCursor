# Aureole Cursor

Rings or a pointer glow around your mouse cursor, plus an optional mouse trail. All settings are on one page.

For World of Warcraft: Midnight (12.1.5). English and German. The GCD and cast rings read their timing from Blizzard's duration objects, so they keep working when combat values are restricted.

**Author:** Nightwalker559 · **License:** MIT with AI restriction

---

## Features

- **Rings:** the **Main Ring**, a **GCD Ring** that drains while the global cooldown runs, and a **Cast Ring** that fills during casts, drains during channels and handles empowered spells. GCD and Cast Ring can fade between two colors. You can use all three, only Main + Cast or only Main + GCD. Options of unused rings are hidden.
- **Line style:** solid, dashed, dotted, ticks or segments, in eight thicknesses, with an optional faint background track.
- **Pointer glow:** replaces the rings with a halo, a border or both, shaped like the game's pointer and drawn in one or two colors. While the game hides the pointer (mouse-looking), the glow draws a copy of it. Only the glow follows the opacity settings.
- **Center mark:** dot, crosshair, double ring, corner brackets, sparkle, diamond, arrowhead, hexagon and a few others. A click pulse and a **click wave** can be switched on for the left, the right or both mouse buttons.
- **Combat color:** the Main Ring, dot or glow changes color in combat and returns to normal afterwards.
- **Mouse trail:** dots, leaves, snowflakes, stars, hearts, flames, paw prints, lightning, runes, confetti, energy and other shapes. Color modes include rainbow, seasons, fire, water, arcane and custom gradients. Every shape has its own default duration, spacing and size. Fast mouse movement leaves no gaps.
- **Color themes:** one dropdown sets all colors at once: class, faction, fire, ice, nature, arcane, shadow, void, holy, fel, blood, aurora, sunset, silver and lagoon. Halloween, Anniversary, Christmas and New Year's Eve also change the trail (falling pumpkins, rising balloons, baubles, rockets). A button copies a theme into your own colors.
- **Visibility:** overall opacity, a separate opacity out of combat, show in combat only, hide while mouse-looking, frame layer.
- **Textures:** PNG in several resolutions with sharp edges, about half a MB in total.

## Usage

Open the settings with `/ac`, `/aureole` or `/aureolecursor`. Options that depend on another one are greyed out while they do not apply.

| Command | What it does |
| --- | --- |
| `/ac`, `/aureole` | Open the settings |
| `/aureole help` | Show the current state and the commands |
| `/aureole scale <n>` | Overall scale |
| `/aureole alpha <n>` | Overall opacity (0.1 to 1) |
| `/aureole combat on\|off` | Show only in combat |
| `/aureole ring main\|gcd\|cast\|dot\|trail on\|off` | Switch an element on or off |
| `/aureole ring <element> size <n>` | Change the size of an element |
| `/aureole reset` | Reset all settings |

## Good to know

- There are no health or power rings. Since Midnight those values are restricted for addons.
- The trail reuses a fixed pool of textures and lets the game engine run the animations.

---

## Feedback

Found a bug or have an idea? [Open an issue on GitHub](https://github.com/Nightwalker559/AureoleCursor/issues).

## License

MIT with AI restriction (no use for AI or machine learning), see [LICENSE.md](https://github.com/Nightwalker559/AureoleCursor/blob/main/LICENSE.md).
