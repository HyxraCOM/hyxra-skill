# Themes

- [What a theme can change](#what-a-theme-can-change)
- [Start](#start)
- [The way to a good one](#the-way-to-a-good-one)
- [Colours and shapes](#colours-and-shapes)
- [CSS and the named parts](#css-and-the-named-parts)
- [What lies over the backdrop](#what-lies-over-the-backdrop)
- [Behind and in front](#behind-and-in-front)
- [A scene that answers](#a-scene-that-answers)
- [Own components](#own-components)
- [A component library](#a-component-library)
- [Dressing what is there](#dressing-what-is-there)
- [Fonts, texts and saved things](#fonts-texts-and-saved-things)
- [Movement](#movement)
- [Sounds](#sounds)
- [Start and icon](#start-and-icon)
- [Rules](#rules)
- [Look at it](#look-at-it)

A theme is not a plugin with a page. It changes how all of Hyxra looks, moves and sounds, every plugin included, and people switch it on in **Settings > Appearance > Style**. It is one `.hyxtheme` file and can contain code, not only colours. People add it in the same menu with **Add a style…** (the way to do it on a phone), or drop the file on the window, or open it.

**Read [craft.md](craft.md) first.** It says how a theme becomes a place instead of a repaint. This file says how to build it.

## What a theme can change

| Part of the theme | For |
|---|---|
| `tokens` | Colours, corner radius, line width, shadows, fonts |
| `css` | Everything CSS can do |
| `Backdrop`, `Front` | A scene behind the whole app that answers the pointer, or something in front of it (sparks, snow) |
| `components` | Your own switch, menu, dialog, rail, home screen, even the page of one plugin |
| `enhance` | Adding something to elements that are already there |
| `motion` | How menus, dialogs, sheets and pages open and close, how light and dark change |
| `sounds` | Any of Hyxra's sounds, drawn in code or from a file |
| `splash` | The first seconds: Hyxra's own start in your material, or a start of your own |
| `icon` | The app's icon while the theme is worn |

Everything is optional, but colours alone are not a theme. The least that is worth making: colours, a scene people can see and touch, one or two own pieces, movement and sounds of the same material.

## Start

```sh
bun x --package https://hyxra.com/sdk/hyxra-sdk.tgz hyxra new night-train --theme --label "Night Train" --author "Their Name"
cd night-train
bun run dev
```

`bun run dev` installs it into Hyxra and again on every save. Choose it once under Settings > Appearance > Style; after that a new build shows at once. `bun run check` has to pass, and `bun x hyxra build --release` writes `dist/night-train.hyxtheme`.

The project already runs: a field of needles behind the app that turns toward the pointer and sends a ring through itself on a click, a switch, movements, two sounds, and the CSS that lets the scene be seen. **The needles are a placeholder.** Keep how it wakes, rests, answers and cleans up; replace what is drawn and how it behaves.

| File | What it is |
|---|---|
| `src/register.ts` | Exports `manifest` and `theme` |
| `src/theme.ts` | Puts everything together, with the colours |
| `src/theme.css` | Uncovers the scene, dresses the named parts |
| `src/Backdrop.tsx`, `src/scene/field.ts` | The scene |
| `src/lib/pulse.ts` | A loop that sleeps as soon as nothing moves |
| `src/lib/free.ts` | Says whether a click hit free ground |
| `src/parts/Switch.tsx` | An own component |
| `src/motion.ts`, `src/sounds.ts` | Movement and sounds |

In `manifest.json` `kind` is `theme` and `category` is `themes`; a theme has no permissions and no backend. The exact types are in `node_modules/@hyxra/sdk/types/core/theme-types.d.ts`. Tailwind classes work in your components as in a plugin. If the person gave no name for the author, ask for it once.

```ts
import { defineTheme } from "@hyxra/host";
import css from "./theme.css?inline";

export const theme = defineTheme({
  tokens: {
    both: { radius: "3px", "font-sans": '"Iowan Old Style", Georgia, serif' },
    dark: { app: "#12100e", surface: "#1c1916", editor: "#0d0b0a", line: "#38312a", hover: "#27221d", sel: "#332c25", ink: "#f4ead9", muted: "#bfae95", subtle: "#8f8069" },
    light: { app: "#f3ead7", surface: "#fbf5e8", editor: "#fffaf0", line: "#d8c9ab", hover: "#ece0c8", sel: "#e2d3b5", ink: "#2a2118", muted: "#6a5944", subtle: "#8b7860" },
  },
  css,
});
```

## The way to a good one

1. The sentence and the six decisions of craft.md. Tell the person the sentence.
2. Ground, colours for dark and light, and the scene standing still. **Look at it on Home now**: can you see the scene?
3. The toy: notices, answers, plays.
4. Named parts, one or two own components (`Switch` and `HomeClock` or `EmptyArt` are the best places), one law of movement, sounds.
5. The start, the icon, switches, Arabic, phones.
6. The list "Not finished until" in craft.md.

Whole working pieces for the hard parts are in [scenes.md](scenes.md): weather that thins out, traces that fade, things that notice the pointer, a veil that is exactly strong enough, a game in the clock, sparks, a switch, fingers on a phone.

## Colours and shapes

Always give both `dark` and `light`: people switch between them, and `both` is for what never changes.

- Colours: `app` (page), `surface` (cards, bars), `editor` (fields), `line`, `hover`, `sel`, `ink`, `muted`, `subtle`, `danger`, `success`, `warning`, `info`. What they are for is in [design.md](design.md#colours).
- `paper` is the ground under everything. If something should shine through, give `paper` a full colour and make `app` partly or fully see-through (`"rgb(18 16 14 / 0.4)"` or `"transparent"`). `app` is then the veil between your scene and the text in the tools: as strong as reading needs, no stronger.
- In CSS every colour is `var(--color-<name>)`: `--color-surface`, `--color-ink`, `--color-accent`. Corners are `--radius-md`, `--radius-lg`, shadows `--shadow-lift`, `--shadow-float`, fonts `--font-sans`, `--font-mono`. In components use the classes: `bg-surface`, `text-muted`, `border-line`.
- `text-app` and `bg-app` turn see-through together with `app`. In your own components use `paper` (`var(--color-paper)`) where a full colour is needed.
- **Leave `accent` out.** The accent belongs to the person: they picked it, and it colours their icons as well. Set `accent` and `onaccent` only if the idea falls apart without them. Then the choice disappears from Settings while the theme is worn.
- `radius`, `line-width`, `shadow-lift` (cards), `shadow-float` (menus, dialogs), `font-sans`, `font-mono`. Hyxra puts its Arabic font behind yours, so Arabic never breaks.
- Scrollbars, code editors included: `scrollbar-thumb`, `scrollbar-thumb-hover` and `scrollbar-track` are colours, `scrollbar-size` is the width of the lane (`10px`; the thumb is 4 px thinner), `scrollbar-radius` rounds the thumb. No blur and no moving picture on a scrollbar.
- Any other variable works by its full name: `"--ease-spring": "…"`.

In a plugin, `themeColors()` gives the colours of the worn theme as hex, or `null` in Hyxra's own look; `themeColors(true)` mixes see-through ones with the paper, which is what a canvas, a chart or a separate window needs.

## CSS and the named parts

Import the file with `?inline` and hand it over as `css`. It is active only while the theme is worn and beats Hyxra's own classes. `@keyframes`, `@font-face`, `@media` and `@supports` work in it; begin your own class names with the id of the theme. Build on the named parts, not on class names, which can change with every version:

| `data-part` | What it is |
|---|---|
| `backdrop`, `front` | Your two layers |
| `rail`, `sidebar`, `main` | Icons at the side, tools of a plugin, the work area |
| `header`, `toolbar`, `statusbar` | Strips of a plugin |
| `card`, `panel`, `tile`, `search` | Cards, boxes, tiles on Home, the search on Home |
| `page` | The page itself: Home and the inside of a tool |
| `sections`, `tiles` | A row of tabs, a grid of tiles to choose from |
| `folder` | The ground behind an open folder on the rail |
| `menu`, `dialog`, `palette`, `sheet`, `drawer` | Everything that opens over the page |
| `popup` | Small cards that float: hints, the color picker, short messages |
| `tray` | The slim strip under a list that holds what was hidden (`data-open` while it is open) |
| `pickfoot` | The row of buttons at the foot of a list while things in it are selected |
| `dock` | The bar at the bottom on phones |
| `frame` | You set this one: on your own box around a whole tool, so that the tool inside it moves for the keyboard and the box stays |

```css
[data-part="card"] {
    border-style: double;
    border-width: 3px;
}

[data-theme="light"] [data-part="rail"] {
    border-inline-end: 1px dashed var(--color-line);
}

:is([data-part="menu"], [data-part="dialog"]) {
    box-shadow: 0 10px 30px rgb(0 0 0 / 0.4);
}
```

Write both sides logically (`inline-start`, `inline-end`): Arabic runs from right to left.

Buttons, tabs, segmented controls, menu rows and fields have no named part. Change them through colours and `radius`, or replace the component ([below](#own-components)). Do not hunt for their class names.

**A card never moves on `:hover`.** It would leave the pointer, come back and leave again. Move something inside it or change its edge; a press may sink (`:active { translate: 0 1px }`).

## What lies over the backdrop

A see-through `app` alone shows nothing: Hyxra puts its own surfaces between the backdrop and the page. A theme with a `Backdrop` needs these rules, and the starting project has them. `bun run check` warns when they are missing.

```css
:root {
    --bars-surface: transparent;
}

[data-mobile-host],
[data-wall-ground],
[data-part="page"],
[data-part="main"] {
    background: transparent;
}

[data-part="main"] {
    border-start-start-radius: 0;
}

[data-part="sidebar"],
[data-part="drawer"],
[data-part="header"],
[data-part="toolbar"],
[data-part="statusbar"] {
    background: var(--color-surface);
}
```

The first two blocks open the view on computers and phones. The last one gives a full ground back to the bars and strips, so that small text never lies on the scene. The colour of `app` is painted once under everything and works as the veil. To make it stronger in tools than on Home, see [scenes.md](scenes.md#home-is-a-room-a-tool-is-a-desk).

With a see-through `app` two more rules belong to it. Hyxra writes some letters in `app`, and paints small boxes inside menus and dialogs with it:

```css
.text-app {
    color: var(--color-paper) !important;
}

:is([data-part="menu"], [data-part="dialog"], [data-part="palette"], [data-part="sheet"], [data-part="drawer"], [data-part="popup"], [data-part="dock"], [data-part="tray"], [data-part="pickfoot"], [data-part="header"], [data-part="toolbar"], [data-part="statusbar"]) {
    --color-app: var(--color-surface);
}
```

**How much is free on Home:** at 1440×900 the greeting stands at the top left, the clock at the top right, with an empty strip about 300 px wide between them; the search and the cards fill the width with gaps of 12 px, and below them a third of the window is usually empty. On a phone greeting, clock, search and cards stand under each other with 16 px at the sides and the bar at the foot. So put the big shapes at the top and at the bottom, and let the middle live from what shows between the cards. In a tool the whole page can be text: there the scene is only felt.

## Behind and in front

`Backdrop` lies behind the whole app, `Front` above everything; both let clicks through. The page covers the backdrop until you [open the view](#what-lies-over-the-backdrop). Both fill the whole window, behind title bar, rail and phone bar alike; what stands at the foot adds `var(--safe-bottom, 0px)` on phones. `Backdrop` gets `look`: the `scheme` (`dark` or `light`) and the `accent` that are on, as `#rrggbb`. `Front` gets nothing: read colours there from the CSS variables, and keep it for short things such as sparks at the pointer.

```tsx
export default function Backdrop() {
  return (
    <svg viewBox="0 0 1200 300" preserveAspectRatio="none" className="absolute inset-x-0 bottom-0 h-1/3 w-full">
      <path d="M0 160C200 60 380 70 600 150S1010 210 1200 90V300H0Z" fill="var(--color-hover)" />
      <path d="M0 230C240 150 460 210 700 220S1060 170 1200 200V300H0Z" fill="var(--color-sel)" />
    </svg>
  );
}
```

A drawing that stands still costs nothing, but it is only half a scene. If it moves by itself, 30 pictures a second are plenty, `reducedMotion()` switches it off, and it comes to rest about a minute after the last movement of the person. People keep Hyxra open all day: a theme that keeps the computer busy gets removed.

### Backgrounds to choose from

With `backdrops` a row of tiles appears under the style in Settings, from Hyxra 1.4.1 on; older versions leave the row out. What the person picked arrives in `look.backdrop`: one of yours (`drawn`), their own colour or their own picture. Hyxra keeps the picture, encrypted and on the device only, and gives you its address. From 1.4.2 on people may pick one background for light and another for dark: `look.backdrop` is always the one that belongs to `look.scheme`, and with a change of light or dark the background can change too, so `ready(look)` is asked then as well.

```tsx
import { defineTheme, type ThemeLook } from "@hyxra/host";

const SKIES: Record<string, string> = { night: "#0d1420", moss: "#16211a" };

function backgroundOf({ backdrop }: ThemeLook): string {
  if (backdrop?.kind === "color") return backdrop.color;
  if (backdrop?.kind === "picture") return `url("${backdrop.url}") center / cover`;
  return SKIES[backdrop?.id ?? "night"]!;
}

export const theme = defineTheme({
  tokens: { both: { app: "transparent" } },
  Backdrop: ({ look }) => <div className="absolute inset-0" style={{ background: backgroundOf(look) }} />,
  backdrops: {
    drawn: Object.keys(SKIES).map((id) => ({ id, name: () => id, preview: (look) => backgroundOf({ ...look, backdrop: { kind: "drawn", id } }) })),
    color: true,
    picture: true,
  },
});
```

- `preview` returns a CSS `background` for the tile. The first one in `drawn` is what people get without choosing. `look.fixed` is true when light and dark have their own row: then the tile belongs to `look.scheme` for good and must not follow the app.
- Text has to stay readable on every picture, in light and dark: lay a veil of black or white over it.
- Put the new background up in the same moment `look` changes, not some pictures later. What takes time before that (loading a picture, building a shader) belongs in `backdrops.ready(look)`: Hyxra waits for it, at most a second and a half, before the change starts.

### Switches of its own

Something in your theme that not everybody wants (movement behind the page, a sound that goes on) gets a switch. From Hyxra 1.4.8 on it appears under the style in Settings, and `look.switches` tells you how it stands:

```tsx
import { defineTheme } from "@hyxra/host";

export const theme = defineTheme({
  switches: [
    { id: "snow", name: () => "Falling snow" },
    { id: "gusts", name: () => "Feel the wind", hint: () => "One soft push with every gust.", off: true, needs: "swells" },
  ],
  Backdrop: ({ look }) => (look.switches?.snow === false ? null : <div className="snow absolute inset-0" />),
});
```

`off` starts it switched off. `needs` hides it on devices that cannot do it: `"taps"` for simple vibration, `"swells"` for pushes that grow and fade (`hapticSwell`). Two or three switches at most; a theme is not a settings page.

## A scene that answers

The background gets no clicks of its own, so the scene listens on the window and asks whether the place is free:

```ts
import { haptic, reducedMotion, sound } from "@hyxra/host";
import { isFree } from "./lib/free";
import { createPulse } from "./lib/pulse";

export function hangLamp(lamp: HTMLElement, scene: HTMLElement): () => void {
  let angle = 0;
  let speed = 0;

  const pulse = createPulse((seconds) => {
    speed += (-46 * angle - 1.5 * speed) * seconds;
    angle += speed * seconds;
    const rests = Math.abs(angle) < 0.04 && Math.abs(speed) < 0.3;
    lamp.style.rotate = rests ? "" : `${angle.toFixed(2)}deg`;
    return !rests;
  });

  const onMove = ({ clientX, clientY, movementX }: PointerEvent) => {
    if (reducedMotion()) return;
    const box = lamp.getBoundingClientRect();
    if (clientX < box.left || clientX > box.right || clientY > box.bottom) return;
    speed -= movementX * 2;
    pulse.wake();
  };

  const onClick = (event: MouseEvent) => {
    const box = lamp.getBoundingClientRect();
    const hit = event.clientX > box.left && event.clientX < box.right && event.clientY < box.bottom;
    if (!hit || event.defaultPrevented || !isFree(event.target, scene)) return;
    lamp.toggleAttribute("data-off");
    haptic("selection", null);
    sound?.("latch");
  };

  window.addEventListener("pointermove", onMove, { passive: true });
  window.addEventListener("click", onClick);
  return () => {
    pulse.stop();
    window.removeEventListener("pointermove", onMove);
    window.removeEventListener("click", onClick);
  };
}
```

- `haptic(kind, voice)` plays the sound that belongs to its kind. Give `null` as the second value when you play a sound of your own, otherwise two are heard.
- Measure boxes when something changes, not on every movement, as soon as there is more than one toy ([scenes.md](scenes.md#things-that-notice-you)).
- Something to discover may appear rarely: a visitor every one or two minutes, only while somebody is there.
- A switch in Settings turns off what moves by itself. What only answers needs none.

## Own components

Every shared piece of Hyxra can be replaced by name. Yours gets the same properties, plus `Original`, the piece it replaces. So you can start from nothing or wrap what is there:

```tsx
import type { Themed } from "@hyxra/host";

interface TicketProps {
  children?: React.ReactNode;
}

export const Ticket: Themed<TicketProps> = ({ Original, ...rest }) => (
  <div className="ticket">
    <Original {...rest} />
  </div>
);
```

```ts
import { defineTheme } from "@hyxra/host";
import { Switch } from "./parts/Switch";

export const theme = defineTheme({ components: { Switch } });
```

Names: `Button`, `IconButton`, `CopyButton`, `Switch`, `Checkbox`, `Slider`, `Segmented`, `SectionTabs`, `Tiles`, `TileGrid`, `TileDrop` (the mark that flows over a grid of tiles), `Input`, `Textarea`, `SelectField`, `DateField`, `TimeField`, `ColorPicker`, `Kbd`, `Panel`, `Toolbar`, `StatusBar`, `PageHeader`, `PluginHeader`, `NavList`, `ToolLayout`, `EmptyState`, `EmptyArt`, `Spinner`, `Loading`, `Modal`, `Sheet`, `Drawer`, `AnchoredMenu`, `MenuRow`, `MenuLine`, `OptionMenu`, `PopoverContent`, `TooltipContent`, `SettingGroup`, `SettingRow`, `Padlock`, `HyxraMark`, `HomeClock`, and the big ones: `Shell`, `Rail`, `ToolList`, `Home`, `CommandPalette`, `PhoneShell`, `PhoneTop`, `PhoneBar`, `WishSky`, `Splash`. `view:<plugin id>` replaces the page of one plugin, `window:<plugin id>/<window>` one of its windows.

The ones that are worth it, and what they get:

| Name | Properties | Size and place |
|---|---|---|
| `HomeClock` | `time` ("14:05", always 24 hours), `seconds` ("09") | About 64 px high, top right on Home, under or beside the greeting on phones. Renewed every second. A toy may live in it ([scenes.md](scenes.md#a-game-in-the-clock)) |
| `EmptyArt` | `icon` (a component), `children`, `className` | 96 px, above the text of an empty page |
| `Switch` | `checked`, `onChange(checked)`, `label`, `disabled` | 36×20 px, in rows of 44 to 56 px |
| `Spinner` | `share` (0 to 1, or nothing when unknown), `className` | 16 px, also inside buttons |
| `Loading` | `label`, `share`, `className` | Fills its place, drawing about 48 px |
| `Segmented` | `value`, `options` (`{ id, label, icon? }`), `onChange`, `size` | About 30 px high |
| `Kbd` | `children` | 20 px |
| `Checkbox`, `Slider` | Those of [Base UI](https://base-ui.com); `Slider` works with arrays | 16 px; full width |

- Your own piece answers by itself: `haptic("selection", "switchOn")` in your switch, `hapticSlide` in your slider ([design.md](design.md#haptics)). Pieces you only wrap with `Original` already do it.
- Keep the size of the original, otherwise rows and buttons around it shift.
- It has to be right when it appears while nobody sees it: Hyxra builds Home behind the start screen. An entrance ends there at once in its final state.
- Take every property the original takes: `disabled`, `label`, `title`, `className`, and keep `role` and `aria-…`, keyboard included.
- Replace small pieces first. The big ones carry a lot (drag and drop on the rail, the guide, phones): wrap `Original` unless the idea really needs another layout.
- Read the exact properties in `node_modules/@hyxra/sdk/types/core/theme-types.d.ts` and the files it points to.
- Your own `PhoneBar` tells Hyxra how much room it takes, so that pages end above it: call `keepDock(bar)` from `@hyxra/host` in an effect and return what it gives you (from Hyxra 1.4.8 on).

## A component library

If the person wants the look of an existing library, use the library itself instead of imitating it: `bun add <package>`, take its components for the names above, and its stylesheet with `import css from "<package>/styles.css?inline"`.

1. Read its documentation and look at its own demo first. Then compare your result with that demo side by side, not with your memory.
2. Leave its values alone. A look falls apart when its blur, shadow or easing is "improved".
3. Adapt only at the edge: a small file per component that turns Hyxra's properties into the library's.
4. Check the licence. The build puts its text into the package and stops when the library has none.
5. Check right to left and the keyboard. Many libraries know neither.

## Dressing what is there

`enhance` runs for every element that matches, now and later. Return a function that puts things back:

```ts
import { defineTheme } from "@hyxra/host";

export const theme = defineTheme({
  enhance: {
    '[data-part="card"]': (card) => {
      const cap = document.createElement("span");
      cap.className = "snow-cap";
      cap.setAttribute("aria-hidden", "true");
      card.append(cap);
      return () => cap.remove();
    },
  },
});
```

`start` runs once when the theme is put on, for listeners of the whole window; it returns its own clean-up too. After both have been undone nothing of the theme may be left. An element you add to a card needs `position: absolute`, `pointer-events: none` and `aria-hidden`; give the card `position: relative` only if it has none, and take it back.

## Fonts, texts and saved things

- **A font** goes into the package: `bun add @fontsource/<name>`, `import file from "@fontsource/<name>/files/<name>-latin-400-normal.woff2?url"`, and an `@font-face` in front of your css: `css: \`@font-face{font-family:"My Face";src:url(${file}) format("woff2")}\n\` + css`. Install it with `bun add`, not with `-d`: its licence is collected from `dependencies`. A display font belongs to titles, the clock and numbers; running text keeps a readable one. Add its `latin-ext` file as a second `@font-face` with a `unicode-range`, or é, ł and ş fall out of the line.
- **Texts of your own** (names of backgrounds, switches, a hint) go through `t()` with `src/locales/ar.json`, as in a plugin ([project.md](project.md#languages)), and are handed over as functions: `name: () => t("Falling snow")`. The name of the theme itself is translated in `manifest.json` under `locales`.
- **Saving** (a best result, a choice): `safeStorage` from `@hyxra/host`, the theme has its own area.
- Whatever leaves the page (`Modal`, menus) is drawn at the end of the document: dress it through its named part, not through your own box.

## Movement

`springCurve(stiffness, damping)` turns a real spring into a duration and an easing. Simple changes are one line per part: `menu`, `dialog`, `palette`, `sheet`, `drawer`, `tooltip`, `page`.

```ts
import { springCurve, type ThemeMotion } from "@hyxra/host";

const POP = springCurve(420, 26);

export const motion: ThemeMotion = {
  open: {
    menu: POP,
    dialog: (dialog, { from, to }) => dialog.animate([{ ...from, rotate: "-3deg" }, { ...to, rotate: "0deg" }], { ...POP, fill: "backwards" }),
  },
  close: { menu: { duration: 120, easing: "ease-in" } },
  toss: (copy) => copy.animate([{ transform: "none", opacity: 1 }, { transform: "scale(0.7) rotate(12deg)", opacity: 0 }], { duration: 320, easing: "ease-in" }),
  reveal: {
    theme: { run: ({ x, y, reach, page }) => (page({ clipPath: [`circle(0 at ${x}px ${y}px)`, `circle(${reach}px at ${x}px ${y}px)`] }, { duration: 700, easing: "ease-in-out" }), { lands: 700 }) },
  },
};
```

- A function gets the element and the scene and returns its animation, so that Hyxra knows when it is over. `from` and `to` are the frames Hyxra would use itself (`opacity` and `transform`, or `translate` and `scale`, depending on the part): `{ ...from, … }` and `{ ...to, … }` keep place and fading right. A menu already has its `transform-origin` at the button it grows out of. `origin` is the button it belongs to, `side` the side of that button on which it stands (`bottom`: it opens downwards). It can be called twice in a row for the same menu: stop your first animation before you start again.
- What closes has to keep its last picture (`fill: "both"`), otherwise it flashes once at the end. What opens uses `backwards` or nothing.
- `begins(part, opens, element)` tells you that something starts to move, also the tools of a plugin (`"tools"`): the moment to let your scene rest.
- `toss` is a deleted thing that leaves, `reveal` the change of light and dark (`theme`), of the accent colour and of the language. `lands` is the moment in milliseconds when it has arrived: the haptic and the hit of the sound fall there. `pieces: 1` to `3` gives you extra layers in the coming colours for `piece(1, …)`, `page` moves the new look, `before` the old one. The kinds are `theme`, `accent`, `language`, `backdrop`, `on` and `off`.
- `reveal.on` and `reveal.off` play when your theme is put on and taken off; without them `reveal.theme` does it.
- Leave `reveal` out when you have no better idea: Hyxra's own changes keep the whole app in view. Nothing may vanish, go blank or grow dull while a change plays.
- For looks that a picture of the window cannot show (`systemGlass`) there is `live`. It gets an empty `layer` over everything and the coming `look`, and returns `cover` (the animation that hides the window), `clear` (the one that opens it again) and `lands`. Hyxra changes the look while nothing of it can be seen and waits for `settled`, if you return it. `ready` prepares pictures before it starts.
- When the page changes its colors is up to you as well: return `holds`, a promise, and Hyxra repaints the open page only when it is done, so a wave can carry the new colors in piece by piece. From Hyxra 1.4.8 on.
- In a `live` reveal `await scene.picture?.()` gives you the window as it looks right now, Apple's glass included, as an image, or `null` where the system has none. From Hyxra 1.4.2 on. Lay it over the window to uncover the new look bit by bit.
- Look at every movement on every system you name in `platforms`. Mac, iPhone and Linux use another browser engine than Windows and Android. There `document.getAnimations()` and `getAnimations({ subtree: true })` can crash the page: ask single elements with `element.getAnimations()`.
- **Nothing is measured or drawn again while something slides or changes its size.** Side bars, panels and sheets move all day: a theme that redraws its surfaces in every frame makes the whole app stutter. Draw once when things stand still, and let the picture travel with its element. At rest a theme asks for no frames at all.
- **Glass has to be glass from its first frame**, never a dark box that turns into glass later. `backdrop-filter` sees nothing while the element, or anything around it, fades with `opacity`, has a `filter`, a `mask` or a `clip-path`: move such things with `transform` and fade only their content.
- Leaving is faster than arriving. Animate `transform`, `opacity` and `clip-path`. Hyxra leaves your movements out by itself when the person wants reduced motion.
- `resize: "glide"` keeps Hyxra's own movement when the window changes its size: things glide to their new place instead of jumping. Leave it out when your theme moves them itself.
- `spring` and `fluid` replace the two curves everything else uses.
- Something that repeats for a long time takes a plain curve (`ease-in-out`, `cubic-bezier`), not `linear(…)` or `steps` with many steps: on Mac and iPhone the others keep the page itself busy.

## Sounds

```ts
import type { ThemeSounds } from "@hyxra/host";
import bell from "./bell.mp3?inline";

export const sounds: ThemeSounds = {
  tap: { seconds: 0.2, volume: -28, draw: (pen) => pen.note(0, pen.notes.a5, pen.tones.wood, 0.03) },
  menuOpen: {
    seconds: 0.4,
    volume: -26,
    draw: (pen) => {
      pen.note(0, pen.notes.d5, pen.tones.glass, 0.06, 0.7);
      pen.note(0.05, pen.notes.a5, pen.tones.glass, 0.1);
      pen.room(0.2, 0.3);
    },
  },
  success: { file: bell, volume: -24 },
  tumble: false,
};
```

| The pen | What it draws |
|---|---|
| `note(at, hertz, tones, decay, level?, attack?)` | A struck tone. `tones`: `pen.tones.wood`, `reed`, `glass`, `gold`. `decay` 0.02 is a tick, 0.1 a clink, 0.4 a bell |
| `glide(at, from, to, span, decay, level?)` | A pure tone that bends from one pitch to another: drops, lasers, a chirp |
| `air(at, span, path, width, top, level)` | Noise through a filter: `path` is a list of pitches it wanders through (`[900, 2800]` is a rustle upwards), `width` 0.5 wide to 6 whistling, `top` the loudest moment (0 to 1) |
| `room(wet, tail)` | A little space around everything drawn before it. Always last |
| `out`, `rate` | The samples themselves, for a square wave or your own noise |

Times are seconds. `pen.notes` has `d4`, `fs4`, `a4`, `b4`, `d5`, `e5`, `fs5`, `a5`, `b5`, `d6`, `fs6`, `a6` and `d7`: one scale, so that sounds which follow each other always fit.

| Names | When |
|---|---|
| `tap`, `select`, `copy` | A click, a choice, something was copied |
| `switchOn`, `switchOff`, `slide` | A switch, a highlight that slides (tabs, segments) |
| `menuOpen`, `open`, `close` | A menu; a dialog opens and closes |
| `sheetOpen`, `sheetClose`, `drawerOpen`, `drawerClose` | Panels from the side; the menu of phones |
| `pageIn`, `pageBack` | One page deeper in a sheet, and back |
| `tick0` to `tick3` | Notches of a slider, light to firm |
| `success`, `warning`, `error` | The end of something that mattered |
| `lift`, `settle`, `pin`, `unpin`, `drop`, `tumble` | Picked up, put down, pinned, unpinned, a deleted thing falls, a plugin falls out |
| `dusk`, `dawn`, `peel`, `paint`, `script`, `scene`, `wear`, `shed` | To dark, to light, the accent lifts off and spreads, language, background, theme on, theme off |
| `uncork`, `pour`, `plink`, `seal`, `sweep`, `flood`, `land`, `home` | The start: the lid opens, it fills, a plugin jumps in, the lid closes, the app opens, something lands, the logo arrives |
| `latch`, `lock`, `unlock`, `glob`, `bop` | A catch, the vault, a soft blob, a ball |
| `drip`, `lap`, `swash`, `wish` | A drop, small waves, a big wave, a wish that is sent |

- `volume` is in decibels: small things around -30, big ones around -22. `lands` says after how many milliseconds the hit comes. Listen on a phone too: low notes vanish there.
- `sound?.("latch", { pitch: 5, side: -0.4 })` plays one of these from your scene, higher or lower in semitones and from the left or right. `wait` holds it back for some milliseconds, `topic: "play"` puts it under the switch for games in Settings. Your version is used when you drew one.
- `false` keeps a sound quiet; names you leave out keep Hyxra's. Make the ones people hear all day first: `tap`, `select`, `menuOpen`, `open`, `close`, `switchOn`, `switchOff`, `slide`.
- Every movement keeps its own sound, short and soft. The person's volume and switches still count.

## Start and icon

Hyxra starts in the colours of the worn theme by itself. With `splash` you go further: `css` dresses the official start, `picture` is what lies behind it.

```ts
import { defineTheme, type ThemeSplash } from "@hyxra/host";

const svg = (inside: string, size: number) => `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${size} ${size}" width="${size}" height="${size}">${inside}</svg>`;

export const splash: ThemeSplash = {
  css: ({ scheme }) => `#boot-splash .boot-tile{border-radius:50%;background:${scheme === "dark" ? "#332c25" : "#e2d3b5"}}`,
  picture: ({ scheme }) => `data:image/svg+xml,${encodeURIComponent(svg(`<path d="M0 600Q400 420 800 600T1600 560V1600H0Z" fill="${scheme === "dark" ? "#1c1916" : "#ece0c8"}"/>`, 1600))}`,
};

export const theme = defineTheme({
  splash,
  icon: ({ scheme, accent, size }) => svg(`<circle cx="${size / 2}" cy="${size / 2}" r="${size * 0.46}" fill="${scheme === "dark" ? "#1c1916" : "#fbf5e8"}"/><circle cx="${size / 2}" cy="${size / 2}" r="${size * 0.2}" fill="${accent}"/>`, size),
});
```

- Hyxra keeps the finished styles and the picture, so the very first frame already wears the theme, before any code of yours has run. They are made again when the theme, the accent or the screen changes.
- Pieces to dress, all inside `#boot-splash`: `.boot-cover` (the ground), `.boot-mark` (the H) with `.boot-shell` (its empty body), `.boot-wave` (what fills it) and `.boot-piece` (its lid), `.boot-tile` (the plugins), `.boot-drop` (splashes), `.boot-burst i` (the rings). Dress them, do not move them: Hyxra does that.
- With `[data-mode]` on `#boot-splash` the same scene swallows a dropped plugin file: keep its `.boot-cover` partly see-through.

**A start of your own:** `mount` replaces the official one. Hyxra calls `progress` with the real loading (0 to 1), `ready` when everything is loaded and `leave` to open the app, and waits for what `ready` and `leave` return, at most 2.2 seconds each.

```ts
import type { ThemeSplash } from "@hyxra/host";

export const splash: ThemeSplash = {
  mount: ({ stage, cover, accent, calm, home }) => {
    const lamp = document.createElement("div");
    lamp.style.cssText = `position:absolute;inset:calc(50% - 40px);border-radius:50%;background:${accent};scale:0.2;transition:scale 300ms ease-out`;
    stage.append(lamp);
    return {
      progress: (share) => void (lamp.style.scale = String(0.2 + share * 0.8)),
      ready: () => lamp.animate([{ opacity: 1 }, { opacity: 0.4 }, { opacity: 1 }], { duration: calm ? 0 : 360 }).finished,
      leave: () => {
        const from = lamp.getBoundingClientRect();
        const to = home() ?? from;
        cover.animate([{ opacity: 1 }, { opacity: 0 }], { duration: 400, fill: "both" });
        return lamp.animate([{ transform: "none" }, { transform: `translate(${to.x + to.width / 2 - from.x - from.width / 2}px,${to.y + to.height / 2 - from.y - from.height / 2}px) scale(0)` }], { duration: 500, easing: "ease-in", fill: "both" }).finished;
      },
      destroy: () => lamp.remove(),
    };
  },
};
```

- The app lies ready behind `cover`: fade, shrink or open it in `leave`. Without `leave` everything fades out. `home()` is where the logo sits in the app, `calm` is true when the person wants reduced motion.
- If it throws, the official start takes over at the same progress. Never make people wait for a show: it lasts as long as the loading.

**The icon** is asked for in 16, 32, 48, 128 and 256 pixels, for `dark` and `light`, and shows in the title bar, the taskbar, the tray and the Dock. Draw it with the `accent` you are given, and draw 16 and 32 simpler: whole pixels, no thin lines. Pictures inside it have to be `data:` addresses. Phones only show icons that are built into the app, so there Hyxra's own stays.

## Rules

- **Same app, new clothes.** Everything stays where it is and keeps its name, unless the person asks for another layout.
- **Their accent stays theirs**, and icons keep their shape.
- Text stays readable on whatever shines through: 4.5 to 1. When in doubt make `surface` less see-through.
- Phones count as much as computers. Hyxra's phone layout uses the same parts.
- A theme that breaks is taken off by Hyxra after two bad starts. Test a cold start: quit the app and open it again.
- Nothing from the internet at run time. Fonts, pictures and sounds go into the package.
- Do not copy a brand, a game or a film. "Like a night train" is an idea; somebody's logo is not yours.

## Look at it

**With your own eyes, or with a picture the person sends.** A theme cannot be judged from its code. With the theme on, go through Home, a plugin with tools, an editor, Settings with a select open, a dialog, the Plugins sheet and the search (Ctrl or Cmd and K); each in dark and light, English and Arabic, wide and at 390 px. Pass the pointer slowly over free places, click them, click fast, hold a finger on them. Quit the app and start it again: everything has to be there. Then take the theme off: Hyxra has to look exactly as before. Last, the list in [craft.md](craft.md#not-finished-until).
