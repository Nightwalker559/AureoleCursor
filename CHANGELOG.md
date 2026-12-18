# Aureole Cursor – Changelog

---

## 1.2.3

### Changed
- TOC: added Interface 12.2 (120200).

## 1.2.2

### New
- Themes **Christmas** (red, green and gold) and **New Year's Eve** (gold, magenta and cyan). Like the pumpkin of Halloween, each brings a trail shape of its own that only exists with the theme: falling **Baubles** for Christmas and a rising **Rocket** for New Year's Eve. The shape setting is greyed out while the theme is on; leaving it brings back your earlier shape.

### Changed
- TOC: added Interface 12.1.7 (120107).

## 1.2.1

### Fixed
- `/ac` showed "Interface action failed because of an addon" on the WoW Forever client. The settings now open without it.

### Compatibility
- The addon now also loads on WoW Forever.

## 1.2.0

### Color themes
- Five new themes: **Faction** (follows your faction: blue and gold for the Alliance, red and amber for the Horde), **Void** (indigo, magenta and a cyan accent), **Fel** (toxic green with a violet accent), **Blood** (crimson, dark red and gold) and **Aurora** (green, turquoise and violet like the northern lights). Like the class theme, Faction has no fixed colors; every new theme brings its own core color for the line.

### Rings
- **Ring line style** (General): the Main, GCD and Cast Ring can be solid (as before), dashed, dotted, ticks (like a clock, with a longer tick at each compass point) or segments. The progress of the GCD and Cast Ring runs over the pattern as usual, and the thickness setting of each ring decides how heavy the dashes, dots, ticks or segments are. The click pulse of the center dot keeps its solid ring.
- **Wave on click** (Main Ring): a click sends a thin ring out from the Main Ring, growing to 2.5 times its size while it fades out. It has the color of the Main Ring (also the combat color) and you can choose the mouse button (left, right or both). It is off by default.

### New trail shapes
- **Paw print**: stays where it lands, turns in the direction of the mouse and alternates left and right of the path, like footsteps.
- **Bat**: flutters upwards with a slight tilt.
- **Smoke**: soft puffs that rise, drift and turn slowly while they grow and fade. They start white (Custom color) and can be tinted.
- **Ripple**: thin rings that spread out like water and fade. Starts in the Water colors.
- Smoke and Ripple grow instead of shrinking, so the **Shrink** switch is hidden while one of them is selected.

### Fixed
- The mouse button and size options of the click pulse (center dot) did not grey out or come back when you switched the whole element on or off; they follow it now, and so does the button of the new click wave.

### Tooltips
- The long tooltips (Shape, Color theme, Main style, Pointer glow lead, Color mode, GCD in the ring, Ring line style) are down to two or three sentences.

### Under the hood
- Click pulse and wave share one helper (animation, mouse button, conditions), as do the trail dots and the click effects for their fade animation, the deep copy and the options of a click effect.
- Shapes that only jitter or turn to face the mouse no longer play an empty motion animation per dot.
- `Core.lua` is split by topic: texture paths (`Media.lua`), saved settings of older versions (`Migrate.lua`), animation helpers (`Effects.lua`) and slash commands (`Slash.lua`).

---

## 1.1.3

### New trail shape
- **Line**: one glowing stroke behind the cursor that gets thinner towards its end. With the color mode Rainbow the color changes along the line. Size is the width of the line, spacing the density (small values give a smooth line). Its core (see below) is on by default.

### Line core
- The new shape **Line** has a core: a solid stroke in the middle of the line, in a color of its own (**Core color**), inside the glowing edge. The switch **Core in its own color** turns it on or off; both settings only show with the shape Line. The core color applies with the color mode Custom color (and with every theme); with the other color modes the core is a lighter shade of the color of each dot, so the color is only editable where it is used. Every color theme brings a light core color that suits it, and **Customize theme** takes it over. The switch can be used while a theme is active, only the color is locked.

### Fixed
- The color swatches in the settings could still be clicked and changed while their row was greyed out (the trail colors without the color mode Custom color, and all colors while a color theme is active). Now they are locked and dimmed together with the row.
- A trail shape without rotation (like the heart) kept turning by the last value of a rotating shape (like the blossom) after you switched.

### Mouse trail on fast movement
- With a small spacing (like the new line) a fast mouse movement left gaps: only 40 dots per frame are drawn, so only the last part of the path got dots. Now the dots of that frame are spread out over the whole stretch, as far as they still overlap (up to half their size). Real jumps (Alt-Tab) are still clipped.

### Addon icon
- The addon icon is 64x64 pixels now (was 256x256). The addon list shows it at about 32 pixels, so it looks the same and the file shrinks from 256 KB to 16 KB.

---

## 1.1.2

### Color themes
- New theme **Lagoon**: turquoise, ocean blue and indigo.
- New theme **Anniversary** (for the game's birthday): light blue, orange and blue like the birthday balloons. It brings a trail shape of its own, **Balloon**: rising balloons. Like the pumpkin of Halloween, the shape only exists with its theme and the shape setting is greyed out while it is active; leaving the theme brings back your earlier shape.

### Pointer glow lead
- The default **Lead** of the pointer glow is 1.0 now (was 0.8); measured by hand at 30 to 120 FPS, about 1 frame fits every frame rate.

---

## 1.1.1

### Pointer border
- The pointer glow has a new setting **Look**: **Halo** (the soft glow, as before), **Border** (a crisp frame right at the edge of the pointer) or **Halo and border**. The border is as wide as the new setting **Border width** says (four steps, it grows with the pointer size you set in the game) and has the colors of the glow: one or two colors, gradient or halves, the combat color and the color themes. Offset and lead work for it like for the halo, and the copy of the pointer while the game hides it gets the border too.

### Smaller download
- All textures (rings, center marks, trail shapes, pointer glow) are PNG files now instead of uncompressed TGA files. The addon shrinks from about 6 MB to under 1 MB. Nothing changes visually: every pixel of every texture is identical to before. Only the small addon icon stays a TGA.

---

## 1.1.0

### Color themes
- New dropdown **Color theme** in General with ready-made colors for everything at once: **Class color** (your class color with a darker and a lighter shade), **Fire**, **Ice**, **Nature**, **Arcane**, **Shadow**, **Holy**, **Sunset**, **Silver** and **Halloween**. A theme is three colors: the Main Ring takes the main color, the center dot the accent, the pointer glow blends from color 1 to 2, the trail runs through all three, and the GCD Ring (1 to 2) and the Cast Ring (1 to 3) fade through them while they run.
- **Halloween** (orange, deep orange and purple) also brings a trail shape of its own: **Pumpkin**. Choosing the theme switches the trail to falling pumpkins; the trail shape setting is greyed out while the theme is active (it shows the pumpkin), and leaving the theme (or using it as your own colors) brings back the shape you had before.
- While a theme is active, all color settings are greyed out and show the colors of the theme. The combat color still applies. **Custom colors** keeps your own colors, they are not touched while a theme is chosen, and the button **Use as custom colors** takes the active theme over as your own colors so you can adjust it.
- The **GCD Ring** has a color gradient of its own now (color 1 to color 2 while the global cooldown runs), like the Cast Ring.
- The class color is a theme now: the **Class color** switches of the elements and the trail color mode "Class color" are gone. If you used one of them, your theme is set to Class color on the first start.

### New shapes
- Six new **center marks**: **Diamond**, **Arrowhead**, **Crosshair with dot**, **Double ring**, **Corner brackets** and **Hexagon**. Each has its own default size, which you can change.
- Eight new **trail shapes** with their own motion and colors: **Ember** (small glowing sparks that rise quickly), **Raindrop** (falls), **Feather** (drifts down and turns), **Lightning** (short flashes around the cursor), **Crystal** (drifts and turns), **Coin** (floats up, gold), **Rune** (glows and turns, arcane) and **Confetti** (tumbles down, rainbow).
- Two new trail color modes for them: **Arcane** (violet and blue) and **Storm** (white, yellow and cyan).

### Removed
- The **ghost** (a ghost floating above the cursor while you are dead) is gone, together with its settings and its texture.

### Opacity
- There is no opacity per element any more, only the overall opacity (General), the opacity out of combat and one **Track opacity** for the background tracks of the GCD and Cast Ring (it replaces the three separate track opacities, and also applies to the ring of the center dot with "GCD in the ring"). Existing settings are converted: the opacity of the Main Ring (of the pointer glow if that is your main style) is folded into the overall opacity, so the main element looks the same. Other elements that had a different opacity look a little different. The default overall opacity is 80 %.

### Under the hood
- The settings are stored in a new layout (colors in one place, config version 2) and converted automatically on the first start. Every element asks one function for its colors, which is how the color themes replace them all at once.

---

## 1.0.6

### Pointer glow
- New slider **Lead** (0 to 3 frames, default 0.8, 0 = off). The game draws its pointer at the very end of the frame, while the glow can only use the position read at the start of it, so the glow trails behind the pointer when you move the mouse. Lead places the glow ahead along the movement of the last frame by that many frames (1 = the distance the mouse moved in the last frame). Because it counts frames, it follows your frame rate on its own. For very fast movements the shift is limited softly to about the size of the pointer, so a flick does not pull the glow far ahead. Jumps of more than 600 pixels in one frame are not treated as movement.

### Center dot
- New option **GCD in the ring** for the shape "Dot with ring". The global cooldown then runs as progress in the ring of the center dot, so the dot does the job of the GCD ring. The GCD ring is switched off and its options are hidden; color, opacity and the combat color come from the center dot. **Ring opacity at rest** sets how visible the ring is while no GCD runs.

---

## 1.0.5

### Mouse trail
- The trail now adapts to a low frame rate. Every frame covers a longer stretch of the mouse path, so a slow game used to spawn more dots per frame exactly when it was struggling. Below 45 FPS the dots get sparser (up to twice the spacing, down to half the dots per frame), and below 20 FPS the trail pauses and picks up again without a streak from the old position. At 45 FPS and above nothing changes.

### Performance
- "Hide while mouse-looking" no longer asks the game every frame whether the mouse is looking. The cursor anchor and the ghost now follow the game's start and stop events for looking and turning, like the pointer glow already did.

---

## 1.0.4

### Mouse trail
- Two new shapes for spring and summer: **Blossom** (five petals that tumble down while they fade, spring colors in pink and white with a touch of green) and **Butterfly** (small butterflies that flutter up and sideways, summer colors in yellow, orange, blue and green). Both come with matching color modes **Spring** and **Summer**, and every shape remembers its own settings like the other themed shapes.
- The motion of the themed shapes (rise, drift, spin) now runs in its own animation group that only plays for those shapes. Dot, leaf, snowflake, star, mist and energy no longer carry a translation and a rotation of zero on every dot and every frame, which takes work off the engine while the trail is on screen.

### Ghost
- New **Ghost** section: while you are dead (corpse or spirit) a ghost floats above the cursor and bobs gently up and down. Off by default. Size, height above the cursor, color (or class color), opacity and the floating motion can be set. It works with the rings and with the pointer glow and follows the overall scale and opacity. It has a frame of its own, so it also shows when "Show in combat only" is on (you are not in combat when you are dead). Feigning death does not count. The bobbing is played by the engine.

### Pointer glow
- The copy of the pointer shown while the game hides the cursor (right mouse button held, camera turned) is now always fully opaque. It no longer follows the overall opacity, only the glow does. It is still hidden when everything else is invisible (overall opacity 0).

### Slash commands
- The shortcuts `/aureole scale`, `alpha` and `ring <element> size` now accept the same ranges as the sliders on the settings page (scale 0.5 to 3, opacity 0.1 to 1, size 8 to 400, mouse trail 4 to 64). Before, they could set values the slider could not show.

---

## 1.0.3

### Mouse trail
- Four new themed shapes: **Flame** (rises and glows, fire colors), **Heart** (floats up, pink and red), **Bubble** (a ring with a highlight that rises, blue tones) and **Glitter** (small four-point sparks scattered around the cursor that spin and glow, gold). Flame and glitter use additive blending so overlapping dots glow brighter. The motion is played by the engine like the fading, so it costs next to nothing per frame.
- Four matching color modes: **Fire**, **Love**, **Water** and **Gold** pick a color of the palette for every dot, like Autumn, Winter and Christmas.
- Every shape now remembers its own color mode (like its size, duration and spacing). Flame, heart, bubble and glitter start with their own palette, all other shapes keep the color mode you have.

### Pointer glow
- New **Main style** option in General: the cursor is surrounded either by the **Main Ring** (as before, still the default) or by the new **pointer glow**, a soft halo in the shape of the game's mouse pointer. With the glow there are no rings and no center dot: Main, GCD and Cast Ring, the center dot, the ring layout and their options are hidden. The mouse trail works independently of it. The settings of the hidden elements are kept, so switching back restores them.
- The glow is slightly larger than the pointer and follows the game's cursor size automatically (Options > Accessibility > Cursor Size), has its own color, class color and opacity, and a horizontal and vertical offset to fine-tune how it sits around the pointer.
- The glow can use **one or two colors**, set up like the custom colors of the mouse trail (number of colors and a color row). With two colors they blend smoothly from top to bottom or from left to right (**Gradient** on) or fill one half each (off). The opacity setting applies to both colors; class color replaces color 1.
- In combat the glow takes the combat color automatically (if "Tint automatically in combat" is on); the gradient is replaced by that color until the fight ends.
- While the game hides the pointer (right mouse button held, camera turned with the mouse) a copy of the pointer is shown at the same spot, so the glow does not hang around an invisible cursor. It can be switched off ("Show pointer while turning").
- The glow always has the shape of the normal pointer, also when the game shows a sword, a bag or a pickaxe; the game does not tell addons about those cursors.

### Code
- Release check: the display-change events (UI scale, resolution) moved from the rings to the core because they serve every element; shared helpers for the color rows in the settings and for stopping and shrinking trail dots; clearer option names and comments.

---

## 1.0.2

### Mouse trail
- "Custom color" now supports up to four colors. With **Gradient** on, the trail blends smoothly from one color to the next and back to the first; with it off, every dot picks one of the colors at random. The colors sit side by side in one row, as many as you choose. The opacity setting applies to all colors. Existing settings keep working (one color, as before).

### Rings
- New **Ring layout** option in General: "Individual rings" (as before), "Main + Cast Ring" or "Main + GCD Ring". The ring that is not used is turned off and its options are hidden in the settings. Its own settings are kept, so switching back restores them.
- The Cast Ring can now use a **color gradient** between two colors: it starts with color 1 and moves to color 2 while the cast progresses (works for casts, channels and empowered spells). The opacity applies to both colors, class color is ignored while the gradient is on.

### General
- The combat color moved to General and can now be applied to either the **Main Ring** or the **center dot** (including its click pulse). Your existing Main Ring combat color settings are carried over.

### Code
- All code comments are now in English.
- Cleanup: removed settings migrations from versions before the first release, merged duplicated code in the settings page.

---

## 1.0.1

### Mouse trail
- Two new shapes: **Mist**, a soft cloud that you can tint with every color mode, and **Energy**, a glowing energy pattern taken from the game files (nothing extra is shipped). Energy keeps its original colors, so color mode and color are disabled while it is selected; only the opacity applies.
- Every shape now has its own default size, duration and spacing. Values you set yourself are remembered per shape, like the sizes of the center mark.

### Defaults
- New defaults for the rings and the center mark: thicker rings, a larger white Cast Ring, a more visible background track, combat tint off, a bigger center dot and click pulse on both mouse buttons. Your existing settings stay as they are, only new installs and "Reset" use the new defaults.

---

## 1.0.0

First release.

### Rings
- Main Ring around the mouse cursor. In combat it can switch to a combat color automatically and back afterwards (on by default, the color is adjustable).
- GCD Ring that shows the global cooldown and drains while it runs.
- Cast Ring for casts (fills up), channels (drains) and empowered spells.
- Optional background track behind the GCD and Cast ring, so you can see how much is left.
- Ring thickness in eight steps. The ring textures come in several resolutions and are chosen by the on-screen size, so small rings stay sharp.

### Center mark
- Shapes: dot, crosshair with a gap, dot with a ring or a four-point sparkle. Every shape has its own default size, and a size you set yourself is remembered for that shape.
- Click pulse: a ring expands from the center and fades out when you press a mouse button. Options: on/off, mouse button (left, right or both) and the final size.

### Mouse trail
- A trail of dots that fades out and shrinks, with adjustable size, duration and spacing. Fast mouse movements stay gap-free.
- Shapes: dot, leaf, snowflake or star. Leaves, snowflakes and stars are rotated randomly.
- Color mode: rainbow, autumn, winter, Christmas, class color or a custom color.

### Settings and commands
- One settings page with a section per element. Options that depend on another one are greyed out while they do not apply.
- Every element has its own color, opacity and class color option. The color picker is greyed out while class color is active.
- Visibility: overall opacity, a separate opacity out of combat, "show in combat only", hide while mouse-looking and the frame layer.
- Open the settings with `/ac` or `/aureole`. `/aureole help` lists the other commands.
- English and German.
