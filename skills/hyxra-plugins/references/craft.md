# Craft

How something becomes worth keeping. For every theme, and for every plugin with a look of its own. Read it before you choose a colour.

- [What goes wrong](#what-goes-wrong)
- [One sentence first](#one-sentence-first)
- [Six decisions](#six-decisions)
- [Something to play with](#something-to-play-with)
- [Colour with a method](#colour-with-a-method)
- [Life without waste](#life-without-waste)
- [Drawing](#drawing)
- [Words](#words)
- [Mistakes and their cures](#mistakes-and-their-cures)
- [Not finished until](#not-finished-until)

## What goes wrong

The usual first result is a repaint: new colours, a border, a shadow, a font, and a soft shape in the corner that nobody notices. It passes every check and is forgotten in a minute. People do not want Hyxra in brown when they say "café". They want to sit in one.

So measure yourself with one question: **if somebody covers the colours, can they still tell what this is?** By what it is made of, how it moves, how it sounds, and what happens when they touch it. If the answer is no, you have a palette, not a theme.

## One sentence first

Write one sentence that contains a place or a thing, a material, a time or weather, and something that happens.

| Asked for | Repaint | A sentence to build from |
|---|---|---|
| "a café style" | brown, cream, a cup icon | A window seat on a rainy evening: the glass is misted, you can draw on it, and a cat sleeps on the sill |
| "a space arcade style" | black, neon, a pixel font | An old cabinet screen: everything moves in steps, saucers fly by behind the page, and the clock is a game |
| "something calm" | pale green, big gaps | A pond at dawn: rings run from wherever you touch, and fish keep away from the pointer |
| "a notebook" | beige, lines | Squared paper and a real pencil: things are underlined by hand as you point, and rubbed out when they go |

Say the sentence to the person in your first answer. It costs nothing to change now.

## Six decisions

Take the sentence and decide these before you write code. Every later choice follows from them.

1. **Material.** What are cards, bars and the page made of? Wood, enamel, paper, glass, felt, a cathode ray tube. A material decides corners, edges, how thick a line is and how a press looks (felt sinks in, enamel does not).
2. **Light.** Where does it come from, and what does it do in dark and in light? Dark and light are two times of day of the same place, not one palette and its opposite.
3. **Law of movement.** One law for everything. Things made of pixels move in steps. Hanging things swing and settle. Liquid flows and never stops dead. Paper slides and lies still. Write the law down as one spring or one step function and use it for menus, dialogs, switches and the scene.
4. **Source of sound.** One instrument or material for all sounds: porcelain, a square wave, wood. Short and quiet.
5. **The toy.** One thing people play with, see below.
6. **Two small discoveries.** Things nobody is told about: the cat opens one eye when you come close, the hundredth saucer is golden. They cost ten lines and are what people show each other.

Then leave things out. One material, one display font, one toy. A café does not also need stars.

## Something to play with

A theme or a plugin with a look **must answer the hand**. This is not decoration for later, it is the first thing you build after the ground. Three layers, and you need all three:

| Layer | What it does | Examples |
|---|---|---|
| Notices | Reacts to the pointer passing, costs nothing to the person | Needles turn toward it, grass bends, a cat's eyes follow |
| Answers | Reacts to a click or a finger on a free place, with a sound and one soft tick | A ring runs through the field, a lamp goes out, a saucer bursts |
| Plays | Can be done again and again, with a result that differs | Draw on the misted glass, catch the falling thing, a round of a ten second game in the clock |

Good places for the toy: the background (there is free room around the greeting, between the cards and below them), the clock on Home (`HomeClock`), the drawing of empty pages (`EmptyArt`), the switch. Never in the way of work: no toy covers a button, asks for attention or makes a sound by itself.

Whole pieces to start from are in [scenes.md](scenes.md). How to build it so that it holds:

- **Listen on `window`, not on your drawing.** The background lies behind the page and gets no clicks. Take `pointermove` and `click` from the window, and ask whether the place under the pointer is free. The starting project has `lib/free.ts` for that: free means no control, no words, no card, nothing that covers the background.
- **A real weight.** Give the thing a position and a speed, and let a force pull it. It then answers a quick hand differently from a slow one, and can be interrupted at any moment. Never play a finished animation from the start each time.
- **Catchable.** On touch `pointermove` only comes while a finger is down: whatever follows the mouse needs an answer to a tap as well.
- **One tick, one sound, at the moment it lands.**

## Colour with a method

1. **Pick the ground first**, dark and light, with a hint of the material's colour. Not pure grey, unless the idea is grey.
2. **Build the steps from the ground**: `surface` a little nearer to the light, `hover` and `sel` one and two steps further, `line` clearly visible on both ground and surface. In dark, a step is about 4 to 6 points of lightness in OKLCH; in light, 2 to 4.
3. **Text next**: `ink` at least 10:1 on `surface`, `muted` at least 6:1, `subtle` at least 4.5:1, on `surface` **and** on what shines through where text lies directly on the background. Compute it, do not guess:

```ts
const line = (value: number) => (value <= 0.04045 ? value / 12.92 : ((value + 0.055) / 1.055) ** 2.4);
const light = (hex: string) => [1, 3, 5].map((at) => line(parseInt(hex.slice(at, at + 2), 16) / 255)).reduce((sum, value, index) => sum + value * [0.2126, 0.7152, 0.0722][index]!, 0);
export const contrast = (one: string, two: string) => (Math.max(light(one), light(two)) + 0.05) / (Math.min(light(one), light(two)) + 0.05);
```

4. **The person's accent is a guest you do not know**: it may be gold, pink or green. Use it for the one thing that is alive (the lit window, the flying saucer, the ring) and look at your work with three very different accents.
5. **On a background with a picture** measure the brightest and the darkest spot where text can lie, not the average, and lay a veil of the ground colour between picture and page until the worst spot passes.

## Life without waste

People keep Hyxra open all day. A scene that keeps the computer busy is removed the same evening.

- **At rest nothing runs.** One `step(seconds)` that returns whether anything still moves; when it says no, ask for no more frames. The next pointer or click wakes it. `lib/pulse.ts` in the starting project does exactly this.
- **Nothing inside an `<svg>` moves for ever.** A moving `<path>` or `<g>` (steam, a breathing animal, walking legs) makes the browser paint the whole drawing again in every frame, and phones stutter. Give each moving part an `<svg>` of its own, laid over the others with the same `viewBox`, and move that one with `transform` or `opacity` only.
- **Ambient life has an end.** Rain may fall while somebody is there and for about a minute after the last movement, then it thins out and stops. Do not ask `document.hasFocus()`: a window beside another one is still being looked at.
- Move with time, not with frames: 60, 120 and 144 pictures a second must look the same. Cap one step at 0.05 s, so that nothing jumps after a pause.
- A canvas takes `Math.min(2, devicePixelRatio)`, one call per colour (`Path2D`), and no `filter`, `shadowBlur` or gradient per frame. Paint what stands still once into a picture.
- `reducedMotion()` gets a finished, still scene that answers without movement: the lamp still goes out, the ring does not run.
- **Something can be built while nobody sees it**: behind the start screen or in a hidden tool. An entrance that waits for its turn must end in its final state there, otherwise the digits stay away for good.

## Drawing

- Draw with a few big shapes that overlap, in three to five tones of one colour, and one warm or bright spot. Depth comes from tone: far is close to the ground colour, near is stronger.
- Keep a light side and a dark side, the same everywhere.
- Uneven on purpose: three plants of different height, windows lit at random, not a row of equal things.
- Everything that stands needs ground under it. A thing cut off at the lower edge or floating looks broken at once: look at 1440×900, 1920×1080 and a phone.
- No emoji, no clip art, no gradients in purple. If you cannot draw a thing well, choose something you can: a window, a lamp, rain, a hill, a boat.
- A material is a small repeated picture (`url("data:image/svg+xml,…")`), very quiet: seen when you look for it, never under small text.

## Words

- Texts of your own are few, plain and translated (`createI18n`, English and Arabic).
- A hint like "Press the clock to play" stands there once, small, and goes after it was used.
- The app's name in Arabic is هايكسرا.

## Mistakes and their cures

| What you see | Why | Cure |
|---|---|---|
| The background is there, but nobody can see it | Hyxra's own surfaces lie over it | "What lies over the backdrop" in themes.md |
| It looks dull in dark | All tones within a few steps | More distance between ground, scene and surface, one bright spot |
| Cards jump away under the pointer | `:hover` moves the card | Move something **inside** the card or its edge; the card stays |
| Text is hard to read in tools | Text lies directly on the scene there | Quieter scene or a veil in `app`, and full surfaces for header, toolbar and status line |
| Numbers or pictures missing after a cold start | Built behind the start screen, entrance never ended | Finish entrances when `document.hidden` or the box has no size |
| Everything glows | Glow instead of light | One lamp. Its light is a flat, warm shape on the wall |
| It feels like a game menu, not like an app | Everything shouts | The scene may be rich, controls stay calm and where they were |
| It stutters when a menu opens | The scene redraws under it, or `backdrop-filter` everywhere | Rest while something opens, no blur over a moving scene |

## Not finished until

Go through this list with your eyes on the app or on pictures of it, not from memory.

- [ ] Covering the colours, one can still tell what it is.
- [ ] The scene is visible on Home at first sight, on a computer and on a phone.
- [ ] Passing the pointer changes something. A click on a free place answers with movement, sound and one tick.
- [ ] There is one thing you yourself did more than three times.
- [ ] Menus, dialogs, sheets, switches and the scene obey the same law of movement.
- [ ] At least `tap`, `select`, `switchOn`, `switchOff`, `menuOpen`, `open`, `close` have sounds of the same material.
- [ ] Dark and light are two moods of one place, each looked at by itself.
- [ ] Contrast was computed, at the worst spot too.
- [ ] Three accents (gold, pink, green) look intended.
- [ ] Arabic: mirrored, no letter cut, your own texts translated.
- [ ] 0 frames asked for when you let go for a minute.
- [ ] A cold start shows everything. Taking it off leaves nothing behind.
- [ ] One thing was removed at the end.
