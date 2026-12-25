---
name: hyxra-plugins
description: Create, change, fix, test and package plugins for Hyxra, the app from hyxra.com that people fill with their own tools. Use it whenever someone wants a Hyxra plugin or a tool, game, dashboard, widget, editor, tracker or helper that lives inside Hyxra, mentions a .hyxra file, the @hyxra/sdk, "hyxra dev" or a plugin's manifest.json, or wants an existing Hyxra plugin restyled, translated or repaired. Works for every kind of Hyxra plugin, in Hyxra's own look or any look the person asks for. Only for Hyxra plugins, not for other apps, websites, browser or editor extensions.
---

# Hyxra plugins

Hyxra is a small app that people fill with plugins. A plugin is a React and TypeScript project that becomes one `.hyxra` file. It can be a page of tools, a game, an editor, a dashboard, a floating window or something that quietly works in the background.

You build it from idea to finished file. The person may never have written code: do the technical part yourself, speak plainly, and show results early.

## What this skill is for

Only Hyxra plugins. If the task is something else (a website, another app, an extension for another program, a general script), say in one sentence that this skill only makes Hyxra plugins and offer the closest thing that would work as one. Do not use its files, commands or design rules for other projects.

Inside a plugin there is no fixed list of what is allowed to exist. If the idea is unusual, build the unusual thing.

## Before you write code

Work out three things. Take them from what the person said; ask only if a wrong guess would mean starting over, and ask everything in one message.

1. **What it does**, in one sentence. That sentence becomes the description.
2. **Which kind it is.** Find the closest row below and read that part of [references/recipes.md](references/recipes.md).
3. **How it should look.** Hyxra's own look is the default and fits right in. If the person wants something else (pixel art, paper, neon, their brand, "surprise me"), follow their wish fully: read "Your own look" in [references/design.md](references/design.md).

| Idea | Start from |
|---|---|
| One small tool, a calculator, a converter | One page |
| Several related tools | Tools with a sidebar |
| To-do, notes, collection, tracker, habit counter | List that is saved |
| Weather, prices, feeds, a service with an address | Live data |
| Text, image, audio, CSV or project files | Files |
| Drawing, sound, simulation, game, toy | Canvas and games |
| Timer, reminder, clipboard helper, hotkey tool | Background |
| Always-on-top widget, overlay, picker | Extra windows |
| Git, ffmpeg, build tools, any command line program | Other programs |
| Heavy computing, system access, large files | Native backend |
| Player controls, volume, now playing | Media |

## Setting up

You need [Bun](https://bun.sh) (`bun --version`, 1.3 or newer; install it if it is missing) and, to see the plugin, the Hyxra app from https://hyxra.com/download.

```sh
bun x --package https://hyxra.com/sdk/hyxra-sdk.tgz hyxra new my-tool --label "My Tool" --author "Their Name" --category productivity
cd my-tool
bun run dev
```

- `my-tool` is the id: lowercase letters, digits and dashes. It names the data folder, so choose it well and never change it later. Ids that start with `hyxra`, `hxmada` or `official` are taken.
- Categories: `capture`, `developer`, `data`, `media`, `productivity`, `system`, `utilities`.
- `--description "…"` (at most 160 characters) and `--backend` (adds a Rust program) are optional.
- If an address or command here no longer works, get the current skill from https://hyxra.com/sdk/hyxra-plugins.zip.
- If the command cannot run `hyxra` directly, do the same in two steps: `bun add https://hyxra.com/sdk/hyxra-sdk.tgz` in an empty folder, then `bun x hyxra new my-tool` there.

`bun run dev` builds the plugin, puts it into Hyxra and does it again on every save. Run it in the background, it does not end. The first time, Hyxra asks the person to allow the plugin. Tell them to open **Plugins > Developer** and turn on **Keep dev builds approved**, then it reloads without asking.

Without the app you can still write, type-check and package everything: `bun run check` needs no app.

## Building it

1. **Look at the project** that `new` made. It is a working plugin with two small sample tools. Replace them, do not build around them. You can delete everything in `src/tools/`, `src/lib/text.ts`, `src/session.ts`, `src/settings.ts`, the settings page (with its line in `register.ts`) and all texts in `src/locales/ar.json`. Keep `register.ts`, the `View`, `paths.ts`, `i18n.ts` and `vite-env.d.ts`.
2. **Make the core work first**, in one screen, with real data. Then settings, extras, languages.
3. **Keep the shape of the template**: `src/register.ts` (what Hyxra loads), a `View`, `src/tools/` for screens, `src/lib/` for plain logic, `src/api.ts` for every `invoke` if you need one, `src/types.ts`. Small files.
4. **Use what the host gives you** before you write or install something: [references/host-api.md](references/host-api.md).
5. **Run `bun run check` often.** It must end without errors before you say you are done.

Read a reference when you get there, not all at once:

| File | Read it when |
|---|---|
| [references/recipes.md](references/recipes.md) | You start. Working code for every kind of plugin |
| [references/host-api.md](references/host-api.md) | You need a button, list, menu, dialog, shortcut, command or file dialog |
| [references/device.md](references/device.md) | The plugin touches files, programs, the clipboard, the network, windows or the tray, or needs a permission |
| [references/design.md](references/design.md) | You build any screen: layout, colours, phones, motion, haptics, sound, own looks |
| [references/project.md](references/project.md) | Manifest, icon, languages, guide, version, checks, packaging |

## Rules that save you hours

These come from how Hyxra runs plugins. Breaking one costs a failed build or a plugin that misbehaves.

- **Import only what exists.** `react`, `react-dom`, `sonner`, `react-resizable-panels`, `monaco-editor`, `@hyxra/host`, a few `@/…` and `@tauri-apps/…` modules (listed in host-api.md). Any other npm package works after `bun add` and is bundled. Other `@/…` or `@tauri-apps/…` imports are a build error.
- **Styles are Tailwind classes in the code.** An imported `.css` file does not reach the package. Need real CSS? `import css from "./look.css?inline"` and render one `<style>` with an id.
- **No inline scripts, no `eval`, no scripts from the web.** Install the package instead.
- **Save through `safeStorage`** (encrypted, own area) or the plugin's own folder, not `localStorage`.
- **Name every permission you use** in `manifest.json`, and no more. Without it the call is refused, and `check` fails. Always handle the error: the person can switch a permission off.
- **Clean up everything**: listeners, timers, frames, shortcuts, windows. Plugins are reloaded while the app runs.
- **Sleep when nobody is looking.** `View` gets `active`: stop loops, sounds and polling while it is `false`. No animation loop runs when nothing changes.
- **Do not freeze the page.** Long work goes into a worker, small pieces or the backend. Show the screen first, load the heavy part after.
- **Every visible text goes through `t("…")`.** Hyxra runs in English and Arabic, from right to left too: `ms-`, `pe-`, `start-`, `text-start`, never `ml-` or `left-`.
- **The types know JavaScript up to ES2021.** Use `list[list.length - 1]` instead of `.at(-1)`, `[...list].sort()` instead of `.toSorted()`.
- **No `console.log`, `debugger`, `TODO`, commented-out code, tests or `docs/`** in the project. `check` refuses them.
- **`minHost`** is the oldest Hyxra version the plugin runs on. `new` writes the version your types belong to, and that is right: whatever the types show is there in the app. Hyxra updates itself, so hardly anybody is on an older one.

## Being a good guest

People let a plugin onto their own device. So:

- It does what its description says, and nothing hidden next to it.
- Before something leaves the device, the person can see what is sent and where. Keys and passwords they type in go into the `vault`, never into the code or a plain file.
- Deleting asks first or offers Undo. Never touch files the person did not choose.
- Loops are bounded, downloads can be stopped, and a slow or broken connection gives a clear message with a way to try again.
- Use pictures, sounds, fonts and names the person made, owns or is free to use. When in doubt draw your own; it usually looks better anyway.

## Be creative

A plugin people remember has one idea that is a joy to use. Look for it:

- What is the one movement they repeat all day? Make it one key, one drag, one glance.
- Let the thing on screen be the control: drag the number, spin the dial, throw the card away.
- Show the result while they type, not after a button.
- Give it a small personality: a sound when a timer ends, a creature that grows with a habit, an empty page that reacts to the pointer.
- Offer two or three quite different ideas when the person is open, then build the one they like. Do not hand over the first plain form that works.

## Finishing

1. `bun run check` passes.
2. You looked at it, or asked the person to: dark and light, a wide window and a narrow one (390 px, like a phone), empty, full, very long texts, an error. Arabic if you translated it.
3. The icon is drawn for this plugin, the description is one honest line, and `CHANGELOG.md` has a section for the version.
4. `bun x hyxra build --release` writes `dist/<id>.hyxra`. That file is the plugin. Anyone can drop it on the Hyxra window or open it to install it; Hyxra shows them what it may do and asks once.

For an update: raise `version` in `package.json`, add a changelog section, build again.

Tell the person in a few plain sentences what the plugin does, where the file is, which permissions it asks for and why, and one or two ideas for what could come next.
