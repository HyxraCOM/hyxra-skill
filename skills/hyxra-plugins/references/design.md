# Design

- [Hyxra's look in one line](#hyxras-look-in-one-line)
- [Colours](#colours)
- [Shape and type](#shape-and-type)
- [Layout](#layout)
- [Phones](#phones)
- [Light and dark, left and right](#light-and-dark-left-and-right)
- [Motion](#motion)
- [Haptics](#haptics)
- [Sound](#sound)
- [Your own look](#your-own-look)
- [Look at it](#look-at-it)

## Hyxra's look in one line

True black, flat, one accent colour, tidy, and alive. "Dull" and "dead" are as wrong as "overloaded". The first screen people see should already hold something they want to touch.

This is the default. If the person wants another look, go to [Your own look](#your-own-look); the parts about layout, phones, motion and haptics still help there.

## Colours

Only through these Tailwind names. They change by themselves with light, dark and the person's accent:

| Name | Use |
|---|---|
| `app` | The page. True black, or a soft light grey |
| `surface` | Cards, bars, strips |
| `editor` | Fields and places to type |
| `line` | Hairlines, 1px |
| `hover`, `sel` | Under the pointer, chosen |
| `ink`, `muted`, `subtle` | Text: important, normal, quiet |
| `accent`, `onaccent` | The person's colour, and text on it |

`bg-surface`, `border-line`, `text-muted`, `bg-accent text-onaccent`. In CSS: `var(--color-accent)`.

- The accent fills things: the main button, a switch, progress, the chosen piece, one word or small icon. Not borders, rings, underlines or glows.
- One main button per screen. Everything else is quiet.
- Red only for deleting and errors, on the text or the icon, not as a big area.
- Data has its own colours when it needs them (charts, tags, notes): few, equally strong, readable on black and on white. Offer `ColorPicker` instead of guessing.

## Shape and type

- Corners `rounded-md` (6px) everywhere. Depth is a 1px line; things that float also get one soft black shadow (`shadow-[0_12px_32px_rgba(0,0,0,0.35)]`).
- No colour gradients, no glass, no blur, no glow, no decorative dots.
- Text comes from size and weight, not colour: `text-[13px]` for most things, `text-[11px]` for hints, `text-base font-semibold` for titles. A number that is the point of the screen may be huge: `text-6xl font-semibold tracking-tight tabular-nums`.
- Numbers that change always get `tabular-nums`, otherwise they shake.
- Buttons with words. An icon alone only when it is obvious, and then with a `title` (`IconButton` does it): Hyxra draws the tooltip itself.
- Short labels, two or three words. A hint only when it adds something.

## Layout

- Use the whole width. On wide screens two columns, or the work in the middle and a side of 340 to 420 px for its settings. Never one thin column with empty sides.
- Measure the space of the plugin, not the window: put `@container` on the root and use `@3xl:` and `@max-3xl:`. Say both states: `@max-3xl:flex-col @3xl:flex-row`, not a base class plus one variant. A container inside another one needs a name, because `@3xl:` always asks the nearest: `@container/card` and `@3xl/card:flex-row`.
- Everything lines up. Same height for things side by side, same gaps, equal halves really equal.
- What a tool made ends in one joined strip: main action | Copy | Save.

```tsx
<div className="grid shrink-0 auto-rows-[3rem] grid-cols-3 divide-x divide-line border-t border-line bg-surface pb-[var(--safe-bottom,0px)]">
  <button type="button" className="bg-accent font-semibold text-onaccent" onClick={again}>{t("Another one")}</button>
  <button type="button" className="text-ink hover:bg-hover" onClick={copy}>{t("Copy")}</button>
  <button type="button" className="text-ink hover:bg-hover" onClick={keep}>{t("Save")}</button>
</div>
```

- Results appear while typing. A "Calculate" button is only for work that takes long.
- Lists that can grow (tags, categories) go into a `SelectField` or a menu, not into a row of chips.
- An empty page says what it is for and holds the first action: `EmptyState`, or your own small drawing that reacts.
- Every item in a list has a right-click menu, and the same actions somewhere visible.

## Phones

If the plugin can run on a phone, make it good there, not merely smaller.

- `useMobile()` tells you, and `@max-3xl:` handles most of it. `PageHeader` shrinks to its actions by itself.
- 16px margin on both sides (`px-4`). Strips, bars and feet run from edge to edge in `bg-surface`.
- The last element of a page, a foot or the scrolling area, gets `pb-[var(--safe-bottom,0px)]`: Hyxra's bar floats above it. Write `px-4 pt-4 pb-[max(1rem,var(--safe-bottom,0px))]`, not `p-4` plus a `pb-`.
- Things to tap are at least 44px high. Nothing may only work on hover.
- Text fields have at least 16px letters there (`text-base`), otherwise iPhones zoom in.
- A sideways swipe opens Hyxra's menu. Something the person drags sideways itself (a slider, a canvas, a card) gets `data-own-drag` and `touch-none`.
- Short forms go into `Modal`: it is a drawer on phones and stays above the keyboard.
- When the keyboard comes, Hyxra makes the page shorter and keeps the field 16px above it, nothing to do for that. To make even more room, let something less important shrink along with it: `--typing` runs from 0 to 1 on the page, as in `max-h-[calc(200px*(1-var(--typing,0)))] overflow-hidden`.
- **Going back** is a swipe from the edge, and Android's own back button: menus, dialogs and sheets from `@hyxra/host` know both. A page of your own that people go into and come back from says so with [`useBack`](host-api.md#going-back).
- **Held sideways** a phone is wide and very low. Put things side by side there (`useLandscape()`, or `@media (orientation: landscape) and (max-height: 540px)`), and keep what floats off the notch with `--safe-left` and `--safe-right`.
- No sideways scrolling of the page, ever. Long words: `min-w-0 truncate` or `break-words`.

## Light and dark, left and right

Both themes must look intended. Check that lines are visible, that quiet text is readable, and that a drawing with fixed colours works on both.

Arabic runs from right to left: use `ms-` `pe-` `start-` `border-s` `text-start`. Sideways movement turns around as well: `const way = document.documentElement.dir === "rtl" ? -1 : 1`. Code, paths, times and formulas keep `dir="ltr"`.

## Motion

Motion explains what happened. Things come from where they were called, go back there, and land.

- **Arriving**, growing, being pressed: `ease-[var(--ease-spring)]`, 400 to 600 ms. **Leaving**, colour, opacity: `ease-[var(--ease-fluid)]`, 120 to 200 ms. In code: `SPRING` and `FLUID` from `@hyxra/host`.
- Ready classes: `hx-rise` (comes up), `hx-pop` (grows in), `hx-fade`, and `hx-stagger` on a parent whose children follow one another.
- `Unfold` for anything that opens in place, `tossOut` before something is deleted, `useRowMotion` when rows change places, `glideTo(target, fromRect)` when a thing flies from one place to another, `RollText` for a word that changes.
- Everything that can be pressed answers: `active:scale-[0.96]`, an icon that grows a little on hover. A thing must never move away from the pointer.
- Next comes from the end, previous from the start. A new item lands, an old one falls.
- Animate `transform`, `translate`, `scale`, `rotate`, `opacity`. Not `width`, `height`, `top`, `box-shadow` or `filter` of large areas.
- Own movements with the Web Animations API, so React does not draw every frame:

```ts
import { FLUID, SPRING, hapticScore, reducedMotion } from "@hyxra/host";

export function hop(node: HTMLElement): void {
  if (reducedMotion()) return;
  node.animate([{ translate: "0 0", easing: FLUID }, { translate: "0 -18px", offset: 0.35, easing: "ease-in" }, { translate: "0 0" }], { duration: 420 });
  hapticScore([[420, "selection"]]);
}

export function dealIn(node: HTMLElement, index: number): void {
  if (reducedMotion()) return;
  node.animate([{ transform: "translateY(26px) rotate(3deg)", opacity: 0 }, { transform: "none", opacity: 1 }], { duration: 480, delay: index * 35, easing: SPRING, fill: "backwards" });
}
```

- Frame loops only for things that are held, thrown or simulated, and they stop when everything rests or `active` is `false`.
- Never start again from zero when somebody clicks twice: read where the thing is now and go on from there.
- Always respect `reducedMotion()`.

## Haptics

People with a phone, a trackpad or a modern mouse feel Hyxra. Buttons, switches, menus and dialogs from `@hyxra/host` do it by themselves. For your own movements:

| Call | When |
|---|---|
| `haptic("tap")` | A plain click on something of your own |
| `haptic("selection")` | Something was chosen or landed |
| `haptic("success")`, `"warning"`, `"error"` | The end of something that mattered |
| `haptic("threshold")` | A drag passes the point where letting go does something |
| `hapticSlide(from, to, { min, max, step })` | Every change of a slider you draw yourself: a fine notch per step, a firmer one at round values, a stop at both ends. The shared `Slider` does it by itself |
| `hapticNotch(0…3)` | Every step of a dial, light to firm |
| `hapticScore([[420, "selection"]])` | A movement lands after 420 ms |
| `hapticSwell?.(0.4, 60, 180)` | A soft push that grows and fades (strength 0 to 1, then both times in ms), like something heavy leaning against the side. From Hyxra 1.4.8 on, felt only where a device can do more than ticks |

One movement is one soft tick, at the moment it lands. Two ticks for one click feel broken; a tick for everything feels like a fault.

## Sound

Hyxra 1.3.4 and newer has small sounds that belong to its movements, and pieces from `@hyxra/host` play them by themselves. For your own: `sound?.("drop", { lands: 420 })`. `lands` is the moment in milliseconds when your movement arrives: the sound starts so that its hit falls exactly there. Without it the sound plays at once. The `?.` keeps the plugin working in versions that have no sounds yet. Names: `tap`, `select`, `slide`, `open`, `close`, `success`, `error`, `drop`, `copy` and more in `types/lib/sound-forge.d.ts`.

For something that goes on for a while (water, wind, a rolling ball) there is `hum?.("swash", level, { side })` from Hyxra 1.4.8 on. Call it in every frame in which the thing moves: `level` runs from 0 to 1 and follows how strongly it moves, `side` from -1 (left) to 1 (right). It fades by itself as soon as you stop calling it.

A game or an instrument makes its own with the Web Audio API (see "Canvas and games" in recipes.md). Start sound only after a click, give it a switch, and be silent while `active` is `false`.

## Your own look

A plugin may look like something else entirely: a wooden metronome, an old terminal, a sticker album, a pixel pet, somebody's brand. Do it with conviction or not at all. [craft.md](craft.md) says how such a look comes alive: one sentence, six decisions, something to play with. The points here are what is special about plugins.

1. **Name the idea in one sentence** before you pick colours: "a night train timetable whose letters flip", "a science book of 1920 with plates that fold out". Every choice follows from it.
2. **Pick few things and repeat them**: two or three colours next to a neutral one, one display font and one for reading, one kind of corner, one kind of line, one way of moving.
3. **Keep the colours in one place**, scoped to your root:

```ts
export const LOOK_CSS = `
.my-tool { --paper: #f3ead7; --pen: #22304a; --mark: #d8432e; background: var(--paper); color: var(--pen); }
.dark .my-tool { --paper: #1c1a17; --pen: #e9dfca; --mark: #f0644c; }
`;
```

```tsx
<div className="my-tool h-full">
  <style id="my-tool-look">{LOOK_CSS}</style>
  …
</div>
```

Then `bg-[var(--paper)]`, `text-[var(--pen)]`. Start every class with your plugin's id, so nothing leaks into the rest of Hyxra. Do not restyle `body`, `html` or Hyxra's own classes. A `Modal`, `Sheet` or menu is drawn outside of your root: put `my-tool` on the element inside it as well, otherwise your colours are missing there.

4. **Decide about light and dark**: two versions, or one that is right in both because it brings its own background.
5. **Fonts**: `bun add @fontsource/<name>`, then `import regular from "@fontsource/<name>/files/<name>-latin-400-normal.woff2?url"` and write the `@font-face` yourself with `src: url(${regular}) format("woff2")`, so it works offline. One or two weights are enough. For Arabic add the `arabic` file of a font that has one.
6. **Use gradients, textures and shadows if the idea needs them**, but not in things that move in: they make the first animation stutter. Prefer drawn shapes, small patterns in SVG and flat colours.
7. **Dialogs and menus from `@hyxra/host` keep Hyxra's look**, and that is good: people know them. Build your own only when it carries the idea.
8. **The basics stay**: readable contrast (4.5:1 for text), visible focus, big enough targets, right to left, `reducedMotion()`.

If the whole of Hyxra should look like that, make a theme instead: [themes.md](themes.md).

Avoid the look everything has these days: purple gradients, glass cards, big emoji, three identical boxes in a row, a hero text over a tool. If the design could belong to any app, it is not finished.

## Look at it

Never call a screen done without seeing it, or asking the person for a picture of it. Go through: dark, light; wide, 390 px; empty, one item, a hundred items, a very long name; loading, no network; hover, press, keyboard only; Arabic if it is translated. Fix what is cut off, jumps or does not line up. Then take one more look and remove one thing.
