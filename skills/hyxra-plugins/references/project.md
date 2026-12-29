# The project

- [Files](#files)
- [register.ts](#registerts)
- [manifest.json](#manifestjson)
- [The icon](#the-icon)
- [Languages](#languages)
- [The guide](#the-guide)
- [Commands](#commands)
- [What check refuses](#what-check-refuses)
- [Sharing and updating](#sharing-and-updating)

## Files

```
my-tool/
  manifest.json      name, description, icon, permissions
  package.json       "version" is the plugin's version
  bun.lock           keep it
  tsconfig.json      leave it alone
  CHANGELOG.md       "## 1.0.0 — 2026-01-31" for every version
  store/             optional screenshots (png, jpg, webp)
  backend/           optional Rust program
  src/register.ts    what Hyxra loads
  src/locales/       translations, one file per language
```

The project stands on its own: no imports from outside its folder, no Sass, Less, PostCSS config or `.env` files.

## register.ts

```ts
import manifest from "../manifest.json";
import MyToolView from "./MyToolView";

export { manifest };
export { MyToolView as View };
export { default as SettingsSection } from "./MyToolSettings";
export { guide } from "./guide";

export function preload() {
  void import("./MyToolView");
}
```

| Export | Meaning |
|---|---|
| `manifest`, `View` | Required. `View` is a React component and gets `{ active?: boolean }` |
| `SettingsSection` | A page in Hyxra's Settings, only for choices that last |
| `guide` | `() => PluginGuide`, see below |
| `tools` | `() => ToolNavGroup[]`, the same list you give `ToolLayout`. People can then find, pin and open single tools from Home and the search |
| `preload` | Called shortly before the plugin opens |
| `initBackground`, `disposeBackground` | Work that goes on while the plugin is closed. Undo everything in `disposeBackground` |
| `isBusy` | `() => boolean`. Return `true` while a reload would lose work, such as an unsaved file or a running export |
| `windows` | `Record<string, ComponentType>`: components for extra windows |

`View` stays alive while the person uses another plugin. It is only hidden, and `active` turns `false`. Inside a tool of `ToolLayout`, `useToolShown()` says whether that tool is on the screen.

## manifest.json

```json
{
  "id": "my-tool",
  "label": "My Tool",
  "sidebarLabel": "My Tool",
  "description": "One honest line, at most 160 characters",
  "author": "Their Name",
  "category": "productivity",
  "tags": ["timer", "focus"],
  "minHost": "1.4.0",
  "icon": { "path": "M…Z", "accent": "M…Z", "motion": "pop" },
  "slideFrom": "right",
  "permissions": []
}
```

- `sidebarLabel` is the short name under the icon.
- `platforms`: only if it cannot run everywhere, a list of `windows`, `macos`, `linux`, `android`, `ios`. Plugins with a backend, extra windows, a tray icon or other programs need a computer: `["windows", "macos", "linux"]`. A backend only runs on the systems it was compiled on.
- `homepage`: optional https address.
- `locales`: the same texts in other languages, `{ "ar": { "label": "…", "sidebarLabel": "…", "description": "…" } }`.
- `permissions`: see device.md.

## The icon

Every plugin has its own drawing, never the template's. Filled shapes on a 24×24 grid, no strokes, no text:

- `path`: the body, one path or a list. Drawn in the text colour.
- `accent`: the one piece in the person's accent colour. Pick the part with the meaning: the hand of the clock, the lens, the flame.
- `motion`: how that piece moves on hover: `pop`, `lift`, `slide`, `turn` or `quarter`.
- `viewBox`: optional, default `0 0 24 24`.

Keep a margin of about 3 units, corners with a radius of 1 to 3, gaps of at least 1.5 so it reads at 20 px. For a hole, draw the inner shape in the opposite direction in the same path. Example, a timer:

```json
{
  "path": "M12 5a8 8 0 1 1 0 16 8 8 0 0 1 0-16Zm0 2.6a5.4 5.4 0 1 0 0 10.8 5.4 5.4 0 0 0 0-10.8ZM9.6 2h4.8a.9.9 0 0 1 0 1.8H9.6a.9.9 0 0 1 0-1.8Z",
  "accent": "M12 9.2a1.2 1.2 0 0 1 1.2 1.2v2.1l1.5 1.5a1.2 1.2 0 0 1-1.7 1.7l-1.85-1.85a1.2 1.2 0 0 1-.35-.85v-2.6A1.2 1.2 0 0 1 12 9.2Z",
  "motion": "turn"
}
```

In your own code use the icons of `@hyxra/host`, or small inline SVGs in the same style: `<svg viewBox="0 0 24 24" fill="currentColor" className={className}>`.

## Languages

English texts are the keys. A text without a translation simply stays English, so nothing breaks while you work.

```ts
import { createI18n } from "@hyxra/host";
import ar from "./locales/ar.json";

export const { t, plural, rich } = createI18n({ ar });
```

```tsx
t("Saved as {name}", { name })
plural(files.length, "{count} file", "{count} files")
rich("Press {key} to stop", { key: <Kbd>Esc</Kbd> })
```

```json
{
  "Saved as {name}": "حُفظ باسم {name}",
  "{count} files": { "zero": "لا ملفات", "one": "ملف واحد", "two": "ملفان", "few": "{count} ملفات", "many": "{count} ملفًا", "other": "{count} ملف" }
}
```

- Translate into Arabic if you can do it well. If not, leave `src/locales/ar.json` as `{}`: English shows instead.
- A new language is a new file `src/locales/<code>.json`, handed to `createI18n({ ar, de })`.
- `bun x hyxra lang` lists what is missing or unused, `--text` also finds texts in the code that nobody can translate.
- When the language changes, Hyxra reloads the plugin. In your own windows call `useLanguage()` in the component.
- `formatDate(value, options?)` and `formatNumber(value, options?)` follow the language.
- Right to left: use `ms-` `me-` `ps-` `pe-` `start-` `end-` `text-start` `border-s` `rounded-e`. Mirror sideways motion and arrows (`rtl:-scale-x-100`). Code, paths, colours, addresses and times get `dir="ltr"`; file names go into `<bdi>`.
- Never build a sentence from pieces, and do not use `t()` with placeholders for a file name.

## The guide

Optional, and loved: Hyxra shows a "?" that walks people through the plugin and lights up the real buttons.

```ts
import type { PluginGuide } from "@hyxra/host";
import { t } from "./i18n";

export function guide(): PluginGuide {
  return {
    about: t("Stay with one thing until the bell rings."),
    can: [t("Start a round with one key"), t("See how the week went")],
    topics: [
      {
        id: "start",
        title: t("Start a round"),
        text: t("It takes one click."),
        steps: [
          { target: "length", live: true, title: t("Choose the length"), body: t("Drag the ring. It snaps to five minutes.") },
          { target: "start", press: true, title: t("Go"), body: t("The ring empties while you work.") }
        ]
      }
    ]
  };
}
```

A step points at `data-guide="length"` on an element. In a plugin with several tools add `tool: "<tool id>"` to the topic. What a step can say:

| Field | Meaning |
|---|---|
| `target` | The name in `data-guide`, or a list of names: the first one that can be seen counts |
| `title`, `body` | A few words, and one or two sentences |
| `press` | Next presses the element |
| `live` | People can use it while it is lit |
| `also` | A second element that is lit together with it |
| `until` | Leave the step out when this is already on the screen |
| `when` | Show the step only when this is on the screen |
| `quiet` | Part of the tour, but not in the written list |
| `phone` | Other texts for phones, or `false` to leave the step out there |

The lit element gets `data-lit`, so a button that normally shows on hover can show itself.

## Commands

| Command | What it does |
|---|---|
| `bun run dev` | Build, install into the app, and again on every save |
| `bun run check` | Audit, types, release build, package. Has to pass |
| `bun x hyxra build` | `dist/<id>.hyxra` (a theme: `<id>.hyxtheme`) for testing, contains the source |
| `bun x hyxra build --release` | The file for other people, without the source |
| `bun x hyxra lang --text` | Missing translations |

`dev` installs into `%APPDATA%\Hyxra\plugins` on Windows, `~/Library/Application Support/Hyxra/plugins` on a Mac and `~/.local/share/Hyxra/plugins` on Linux. `--plugins-dir <folder>` installs somewhere else.

## What check refuses

Warnings do not stop it, but they are always worth a look: a `Backdrop` that nobody can see, a `minHost` older than the types.

- `console.log`, `console.debug`, `console.info`, `debugger`. `console.warn` and `console.error` are fine for real problems.
- `TODO`, `FIXME`, `HACK`, `XXX` and commented-out code.
- Tests, `docs/`, `examples/`, `screenshots/`, source maps, lock files of npm, yarn or pnpm.
- Markdown other than `CHANGELOG.md`, `README.md`, `LICENSE.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`.
- A host command whose permission is not in the manifest, and type errors.
- A missing `CHANGELOG.md` section for the version in `package.json`.

If it complains about something you did not write, read the message: it names the file and the line.

## Sharing and updating

`bun x hyxra build --release` writes the file people install. They drop it on the Hyxra window, double-click it, or pick it in **Plugins > Installed**. Hyxra lists its permissions and asks once.

Update: raise `version` in `package.json` (`1.0.0` to `1.0.1` for fixes, `1.1.0` for something new), add the changelog section, build, share the new file. People keep their data, because the id stayed the same. When you change the shape of saved data, read the old shape too.
