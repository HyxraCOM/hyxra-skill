# Scenes that live

Small, whole pieces to build a theme from. Every block works by itself with `lib/pulse.ts` and `lib/free.ts` of the starting project. Take the mechanics, never the subject: a theme made of the examples below in other colours has missed the point.

- [Home is a room, a tool is a desk](#home-is-a-room-a-tool-is-a-desk)
- [Weather that comes and goes](#weather-that-comes-and-goes)
- [Traces that fade](#traces-that-fade)
- [Things that notice you](#things-that-notice-you)
- [A veil that is exactly strong enough](#a-veil-that-is-exactly-strong-enough)
- [A game in the clock](#a-game-in-the-clock)
- [Sparks where something was pressed](#sparks-where-something-was-pressed)
- [A switch of your own](#a-switch-of-your-own)
- [Fingers](#fingers)
- [What usually breaks](#what-usually-breaks)

## Home is a room, a tool is a desk

On Home the scene may be rich. In a tool people read and type, so there it only shines through. Hyxra does not mark the two for you, but Home is the only page with `data-home-scroll`, and every page sits in a `.tool-stage`:

```ts
import { defineTheme } from "@hyxra/host";

export const theme = defineTheme({
  enhance: {
    "[data-home-scroll]": (scroller) => {
      const stage = scroller.closest(".tool-stage");
      stage?.setAttribute("data-dune-home", "");
      return () => stage?.removeAttribute("data-dune-home");
    },
  },
});
```

```css
.tool-stage:not([data-dune-home]) {
    background: color-mix(in srgb, var(--color-paper) 78%, transparent);
}
```

Then `app` itself can be `transparent` or nearly so. `lib/free.ts` takes everything stronger than `SEEN_THROUGH` for covered ground, so a click in a tool reaches the scene only if you raise that number above your veil. Do it when the toy is quiet, leave it when it would disturb.

**Text that lies directly on the scene on Home:** the greeting, the clock and the titles of the parts in `ink`, the date in `muted`. Everything else has a card under it. Measure those at the worst spot.

## Weather that comes and goes

Something falls or drifts while somebody is there, thins out after a minute and stops. The trick is one number, `strength`, that eases towards 0 or 1 and decides how many pieces are drawn.

```ts
import { reducedMotion } from "@hyxra/host";
import { createPulse } from "./lib/pulse";

interface Flake {
  x: number;
  y: number;
  size: number;
  sway: number;
  push: number;
}

const FLAKES = 90;
const STAYS = 60_000;
const REACH = 90;

export function createSnow(canvas: HTMLCanvasElement, color: () => string): () => void {
  const pen = canvas.getContext("2d")!;
  const flakes: Flake[] = Array.from({ length: FLAKES }, () => ({ x: Math.random(), y: Math.random(), size: 1 + Math.random() * 2.4, sway: Math.random() * 6, push: 0 }));
  const hand = { x: -999, y: -999 };
  let seen = performance.now();
  let strength = 0;
  let width = 0;
  let height = 0;

  const pulse = createPulse((seconds) => {
    const wanted = performance.now() - seen < STAYS && !document.hidden ? 1 : 0;
    strength = Math.min(1, Math.max(0, strength + Math.sign(wanted - strength) * seconds * (wanted ? 0.8 : 0.2)));
    const shape = new Path2D();
    for (const flake of flakes.slice(0, Math.round(FLAKES * strength))) {
      flake.y += (seconds * (18 + flake.size * 16)) / height;
      flake.sway += seconds;
      const away = flake.x * width + flake.push - hand.x;
      if (Math.abs(away) < REACH && Math.abs(flake.y * height - hand.y) < REACH) flake.push += Math.sign(away) * seconds * 220;
      flake.push *= 1 - Math.min(1, seconds * 1.2);
      if (flake.y > 1.02) Object.assign(flake, { x: Math.random(), y: -0.02, push: 0 });
      const x = flake.x * width + flake.push + Math.sin(flake.sway) * 8;
      const y = flake.y * height;
      shape.moveTo(x + flake.size, y);
      shape.arc(x, y, flake.size, 0, Math.PI * 2);
    }
    pen.clearRect(0, 0, width, height);
    pen.fillStyle = color();
    pen.fill(shape);
    return strength > 0;
  });

  const fit = () => {
    const sharp = Math.min(2, window.devicePixelRatio);
    width = canvas.clientWidth;
    height = canvas.clientHeight;
    canvas.width = Math.round(width * sharp);
    canvas.height = Math.round(height * sharp);
    pen.setTransform(sharp, 0, 0, sharp, 0, 0);
    if (!reducedMotion()) pulse.wake();
  };

  const onMove = ({ clientX, clientY }: PointerEvent) => {
    const box = canvas.getBoundingClientRect();
    hand.x = clientX - box.x;
    hand.y = clientY - box.y;
    seen = performance.now();
    if (!reducedMotion()) pulse.wake();
  };

  const watcher = new ResizeObserver(fit);
  watcher.observe(canvas);
  window.addEventListener("pointermove", onMove, { passive: true });
  return () => {
    pulse.stop();
    watcher.disconnect();
    window.removeEventListener("pointermove", onMove);
  };
}
```

- Flakes keep out of the way of the hand and drift back: that is the layer "notices" for ten lines.
- Read `color()` once per change of light, dark or accent and keep it, not in every frame, if it asks `getComputedStyle`.
- Give the person a switch for it (`switches`), see [themes.md](themes.md#switches-of-its-own).

## Traces that fade

Footprints in sand, a finger on a cold window, chalk that is wiped: a second canvas in a **quarter of the size** holds only the traces. It is blurred for free when it is scaled up, and fading means painting over it with a little transparency.

```ts
import { hapticNotch, sound } from "@hyxra/host";
import { isFree } from "./lib/free";
import { createPulse } from "./lib/pulse";

const SMALL = 4;
const FADES = 5;
const NOTCH = 46;

export function createTraces(canvas: HTMLCanvasElement, width: number): () => void {
  const pen = canvas.getContext("2d")!;
  let from: { x: number; y: number } | null = null;
  let since = 0;
  let left = 0;

  const pulse = createPulse((seconds) => {
    if (from) return true;
    left -= seconds;
    pen.globalCompositeOperation = "destination-out";
    pen.fillStyle = `rgb(0 0 0 / ${Math.min(1, seconds * 1.6).toFixed(3)})`;
    pen.fillRect(0, 0, canvas.width, canvas.height);
    if (left <= 0) pen.clearRect(0, 0, canvas.width, canvas.height);
    return left > 0;
  });

  const place = ({ clientX, clientY }: PointerEvent) => {
    const box = canvas.getBoundingClientRect();
    return { x: (clientX - box.x) / SMALL, y: (clientY - box.y) / SMALL };
  };

  const onDown = (event: PointerEvent) => {
    if (event.button !== 0 || !isFree(event.target, canvas)) return;
    from = place(event);
    since = 0;
    pulse.wake();
  };

  const onMove = (event: PointerEvent) => {
    if (!from) return;
    const to = place(event);
    pen.globalCompositeOperation = "source-over";
    pen.strokeStyle = "#000";
    pen.lineCap = "round";
    pen.lineWidth = width / SMALL;
    pen.beginPath();
    pen.moveTo(from.x, from.y);
    pen.lineTo(to.x, to.y);
    pen.stroke();
    since += Math.hypot(to.x - from.x, to.y - from.y) * SMALL;
    if (since > NOTCH) {
      since = 0;
      hapticNotch(0, null);
    }
    from = to;
  };

  const onUp = () => {
    if (!from) return;
    from = null;
    left = FADES;
    sound?.("slide");
    pulse.wake();
  };

  const fit = () => {
    canvas.width = Math.ceil(canvas.clientWidth / SMALL);
    canvas.height = Math.ceil(canvas.clientHeight / SMALL);
  };

  const watcher = new ResizeObserver(fit);
  watcher.observe(canvas);
  window.addEventListener("pointerdown", onDown, { passive: true });
  window.addEventListener("pointermove", onMove, { passive: true });
  window.addEventListener("pointerup", onUp, { passive: true });
  window.addEventListener("pointercancel", onUp, { passive: true });
  return () => {
    pulse.stop();
    watcher.disconnect();
    window.removeEventListener("pointerdown", onDown);
    window.removeEventListener("pointermove", onMove);
    window.removeEventListener("pointerup", onUp);
    window.removeEventListener("pointercancel", onUp);
  };
}
```

Let the trace **uncover** something instead of painting a colour: give the layer above your picture this canvas as what is cut out of it, or draw the clear picture into the trace with `source-in`. A line that shows the street behind the mist is worth ten lines in white.

## Things that notice you

More than one toy: keep them in one list with one listener, and measure their boxes only when the window changes.

```ts
import { haptic, sound } from "@hyxra/host";
import { isFree } from "./lib/free";

export interface Toy {
  node: HTMLElement;
  near?: (x: number, y: number, close: boolean) => void;
  press: () => void;
}

const CLOSE = 140;

export function watchToys(scene: HTMLElement, toys: Toy[]): () => void {
  let boxes: DOMRect[] = [];
  const close = new Set<Toy>();
  const measure = () => void (boxes = toys.map(({ node }) => node.getBoundingClientRect()));

  const onMove = ({ clientX, clientY }: PointerEvent) => {
    toys.forEach((toy, index) => {
      const box = boxes[index]!;
      const x = clientX - (box.x + box.width / 2);
      const y = clientY - (box.y + box.height / 2);
      const isClose = Math.hypot(x, y) < CLOSE;
      if (!isClose && !close.has(toy)) return;
      close[isClose ? "add" : "delete"](toy);
      toy.near?.(x, y, isClose);
    });
  };

  const onClick = (event: MouseEvent) => {
    if (event.defaultPrevented || !isFree(event.target, scene)) return;
    const index = boxes.findIndex((box) => event.clientX > box.left && event.clientX < box.right && event.clientY > box.top && event.clientY < box.bottom);
    if (index < 0) return;
    toys[index]!.press();
    haptic("selection", null);
    sound?.("bop", { side: (event.clientX / window.innerWidth) * 2 - 1 });
  };

  const watcher = new ResizeObserver(measure);
  watcher.observe(scene);
  window.addEventListener("pointermove", onMove, { passive: true });
  window.addEventListener("click", onClick);
  return () => {
    watcher.disconnect();
    window.removeEventListener("pointermove", onMove);
    window.removeEventListener("click", onClick);
  };
}
```

A pair of eyes that follows, for example: `near: (x, y, close) => { const far = Math.hypot(x, y) || 1; pupil.style.translate = close ? \`${(x / far) * 3}px ${(y / far) * 3}px\` : ""; }` with a `transition: translate 200ms` in the css. Something that hangs, swings and can be pushed is in [themes.md](themes.md#a-scene-that-answers).

Put toys where nothing covers them: the strip between greeting and clock, and the lower edge. On phones add `var(--safe-bottom, 0px)` and the height of the bar at the foot, or they stand behind it.

## A veil that is exactly strong enough

Do not guess how strong the veil over a picture must be. Look at the picture in small, ask for the strength at which the quiet text passes nearly everywhere, and use that number.

```ts
type Rgb = [number, number, number];

const line = (value: number) => (value / 255 <= 0.04045 ? value / 255 / 12.92 : ((value / 255 + 0.055) / 1.055) ** 2.4);
const light = ([red, green, blue]: Rgb) => 0.2126 * line(red) + 0.7152 * line(green) + 0.0722 * line(blue);
const contrast = (one: Rgb, two: Rgb) => (Math.max(light(one), light(two)) + 0.05) / (Math.min(light(one), light(two)) + 0.05);

export function veilOver(picture: CanvasImageSource, ground: Rgb, text: Rgb): number {
  const small = document.createElement("canvas");
  small.width = 48;
  small.height = 30;
  const pen = small.getContext("2d", { willReadFrequently: true })!;
  pen.drawImage(picture, 0, 0, 48, 30);
  const { data } = pen.getImageData(0, 0, 48, 30);
  const spots = Array.from({ length: 48 * 30 }, (_, index) => [data[index * 4]!, data[index * 4 + 1]!, data[index * 4 + 2]!] as Rgb);
  for (let share = 0.2; share < 0.95; share += 0.03) {
    const fine = spots.filter((spot) => contrast(text, spot.map((value, at) => value * (1 - share) + ground[at]! * share) as Rgb) >= 4.5);
    if (fine.length > spots.length * 0.97) return share;
  }
  return 0.95;
}
```

`ground` is your `paper`, `text` your `muted`. Do it once for each picture and scheme, in `backdrops.ready(look)` when people can bring their own picture, and keep the number.

## A game in the clock

The clock on Home is the best place for a toy: always there, never in the way. The rules fit into one sentence, one press starts it, and after the round it is a clock again. Here a bead runs to and fro under the time; press while it is over the mark, and it gets faster.

```tsx
import { useEffect, useRef, useState, type ComponentProps } from "react";
import { haptic, safeStorage, type ThemableComponents, type Themed } from "@hyxra/host";

type ClockProps = ComponentProps<ThemableComponents["HomeClock"]>;

const BEST = "clock-best";
const MARK = 0.09;

export const HomeClock: Themed<ClockProps> = ({ time, seconds }) => {
  const bead = useRef<HTMLSpanElement>(null);
  const run = useRef<Animation | null>(null);
  const [score, setScore] = useState<number | null>(null);
  const [best, setBest] = useState(() => Number(safeStorage.getItem(BEST) ?? 0));

  useEffect(() => () => run.current?.cancel(), []);

  const start = (points: number) => {
    run.current?.cancel();
    run.current = bead.current!.animate({ left: ["0%", "100%", "0%"] }, { duration: Math.max(520, 1900 * 0.86 ** points), iterations: Infinity });
    setScore(points);
  };

  const press = () => {
    if (score === null) {
      haptic("tap", "uncork");
      return start(0);
    }
    const box = bead.current!.parentElement!.getBoundingClientRect();
    const at = (bead.current!.getBoundingClientRect().x - box.x) / box.width;
    if (Math.abs(at - 0.5) < MARK) {
      haptic("selection", ["glob", { pitch: score, topic: "play" }]);
      return start(score + 1);
    }
    run.current?.cancel();
    haptic("warning", ["tumble", { topic: "play" }]);
    if (score > best) {
      safeStorage.setItem(BEST, String(score));
      setBest(score);
    }
    setScore(null);
  };

  return (
    <button type="button" dir="ltr" data-own-drag onClick={press} aria-label={time} className="block w-36 cursor-pointer bg-transparent p-0 text-start text-ink tabular-nums">
      <span className="block text-[52px] leading-none font-semibold">{score ?? time}</span>
      <span className="relative mt-2 block h-1 bg-line">
        <span className="absolute inset-y-0 start-[41%] w-[18%] bg-accent" />
        <span ref={bead} className="absolute -top-1 left-0 h-3 w-1 bg-ink" />
      </span>
      <span className="mt-1.5 block h-4 text-xs text-muted">{score === null && best > 0 ? best : seconds}</span>
    </button>
  );
};
```

- `time` is always "HH:MM" in 24 hours, `seconds` two digits. Both change while a round is running: never start again because of them.
- Keep width and height of the piece the same while it is played, or let the extra room open with `Unfold`. Home must not jump.
- A round ends by itself, on Escape, and when the window is hidden. A longer game needs those three.
- `topic: "play"` puts a sound under the switch for games in Settings.
- `safeStorage` can be read at once, also in the very first drawing. Saved things live as long as the theme is installed.

## Sparks where something was pressed

For `Front`, which lies above everything and lets clicks through. Six elements that fly and remove themselves cost nothing in between.

```tsx
import { useEffect, useRef } from "react";
import { reducedMotion } from "@hyxra/host";

const BITS = 6;

export default function Front() {
  const layer = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const onDown = ({ clientX, clientY, target }: PointerEvent) => {
      if (reducedMotion() || !(target instanceof Element) || !target.closest("button, a, [role='button']")) return;
      for (let index = 0; index < BITS; index++) {
        const bit = document.createElement("i");
        const way = ((index + Math.random()) / BITS) * Math.PI * 2;
        const far = 18 + Math.random() * 22;
        bit.style.cssText = `position:absolute;left:${clientX - 2}px;top:${clientY - 2}px;width:4px;height:4px;background:var(--color-accent)`;
        layer.current!.append(bit);
        const flight = bit.animate([{ transform: "none", opacity: 1 }, { transform: `translate(${Math.cos(way) * far}px, ${Math.sin(way) * far + 14}px) scale(0.3)`, opacity: 0 }], { duration: 320 + Math.random() * 160, easing: "cubic-bezier(0.2, 0.7, 0.4, 1)" });
        flight.onfinish = flight.oncancel = () => bit.remove();
      }
    };
    window.addEventListener("pointerdown", onDown, { passive: true });
    return () => window.removeEventListener("pointerdown", onDown);
  }, []);

  return <div ref={layer} className="absolute inset-0" />;
}
```

## A switch of your own

People press switches more than anything else you draw. It keeps Hyxra's size (36×20), answers with its own sound for on and off, and mirrors in Arabic.

```tsx
import { haptic } from "@hyxra/host";

interface SwitchProps {
  checked: boolean;
  onChange: (checked: boolean) => void;
  label?: string;
  disabled?: boolean;
}

export function Switch({ checked, onChange, label, disabled }: SwitchProps) {
  const flip = () => {
    haptic("selection", checked ? "switchOff" : "switchOn");
    onChange(!checked);
  };
  return (
    <button type="button" role="switch" aria-checked={checked} aria-label={label} disabled={disabled} onClick={flip} className={`relative h-5 w-9 shrink-0 cursor-pointer rounded-md transition-colors duration-200 disabled:cursor-not-allowed disabled:opacity-50 ${checked ? "bg-accent" : "bg-line"}`}>
      <span className={`absolute start-0.5 top-0.5 h-4 w-4 rounded-[4px] transition-[translate,rotate] duration-300 ${checked ? "translate-x-4 rotate-90 bg-onaccent rtl:-translate-x-4" : "bg-ink"}`} />
    </button>
  );
}
```

## Fingers

On a phone the browser takes a finger that moves and scrolls with it: your scene gets `pointercancel` after a few pixels. Where people should draw or push sideways, leave only the scrolling up and down to it:

```css
[data-home-scroll] {
    touch-action: pan-y;
}
```

- Now a stroke that begins sideways is yours to the end. One that begins upwards still scrolls.
- A swipe from the left to the right opens Hyxra's menu (mirrored in Arabic). That stays: people need it more than the toy.
- Treat `pointercancel` like a finger that was lifted, always.
- A tap has to do something too. Many people never drag.

## What usually breaks

| What you see | Why | Cure |
|---|---|---|
| Letters vanish on dark tiles in some tools | `text-app` paints with `app`, and yours is see-through | `.text-app { color: var(--color-paper) !important; }` |
| A white or grey box inside a menu or dialog | `bg-app` is see-through there too, over your surface | `:is([data-part="menu"], [data-part="dialog"], [data-part="palette"], [data-part="sheet"], [data-part="drawer"], [data-part="popup"], [data-part="dock"], [data-part="tray"], [data-part="pickfoot"], [data-part="header"], [data-part="toolbar"], [data-part="statusbar"]) { --color-app: var(--color-surface); }` |
| Accented letters fall back to another font | Only the `latin` file of the font was taken | A second `@font-face` with the `latin-ext` file and its `unicode-range` |
| It builds here but not on another computer | Two files whose names differ only in capitals (`Clock.ts` and `clock.ts`) | Give them different names |
| Two sounds at one click | `haptic(kind)` already plays the one of its kind | `haptic(kind, null)` next to your own `sound?.()`, and `null` as the third value in `hapticScore([[0, "selection", null]])` |
| The scene shows a slit at the title bar | You left room for it | `Backdrop` fills the whole window, behind title bar, rail and phone bar alike |
