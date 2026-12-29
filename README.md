<p align="center"><a href="https://hyxra.com/skill"><picture><source media="(prefers-color-scheme: dark)" srcset="art/skill-hero-dark.svg"><img src="art/skill-hero-light.svg" width="100%" align="top" alt="Say it, get it. One free skill lets any AI agent build a plugin for Hyxra"></picture></a><a href="https://hyxra.com"><picture><source media="(prefers-color-scheme: dark)" srcset="art/site-dark.svg"><img src="art/site-light.svg" width="33.33%" align="top" alt="hyxra.com"></picture></a><a href="skills/hyxra-plugins/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="art/skill-dark.svg"><img src="art/skill-light.svg" width="33.33%" align="top" alt="Read the skill"></picture></a><a href="https://hyxra.com/download"><picture><source media="(prefers-color-scheme: dark)" srcset="art/get-dark.svg"><img src="art/get-light.svg" width="33.33%" align="top" alt="Get Hyxra"></picture></a></p>

This skill teaches an AI agent to build plugins and styles for [Hyxra](https://hyxra.com), the app you fill with your own tools. You describe the idea, the agent builds it, and Hyxra shows it while it grows.

## Install it

```sh
bunx skills add hyxra.com
```

Or tell your agent:

```text
Install the skill from https://hyxra.com/skill and use it to make me a Hyxra plugin.
```

It works with any agent that reads skills. The plugin itself needs [Hyxra](https://hyxra.com/download), which is free to use.

## Ask for something

```text
A timer with a cat that falls asleep when I take a break.
```

```text
A page that tracks my plants and tells me when to water them.
```

```text
A pixel drawing pad that exports PNG files.
```

```text
A style for all of Hyxra: a rainy café with a window I can draw on.
```

The last one is real: [Rainy Café](https://hyxra.com/plugins/rainy-cafe) and [Space Arcade](https://hyxra.com/plugins/space-arcade) began as examples of this skill. You can try both live on [hyxra.com/skill](https://hyxra.com/skill).

## What is inside

| File | What the agent learns from it |
|---|---|
| [SKILL.md](skills/hyxra-plugins/SKILL.md) | The way from an idea to a finished `.hyxra` or `.hyxtheme` file |
| [project.md](skills/hyxra-plugins/references/project.md) | Files, manifest, commands and packaging |
| [recipes.md](skills/hyxra-plugins/references/recipes.md) | Working starts for tools, lists, games, windows and more |
| [host-api.md](skills/hyxra-plugins/references/host-api.md) | Everything the app gives a plugin |
| [device.md](skills/hyxra-plugins/references/device.md) | Files, shortcuts, programs and phones |
| [design.md](skills/hyxra-plugins/references/design.md) | Hyxra's look and motion, or your own |
| [craft.md](skills/hyxra-plugins/references/craft.md) | How something becomes alive and worth keeping, instead of a repaint |
| [themes.md](skills/hyxra-plugins/references/themes.md) | Styles: another look, movement and sound for all of Hyxra |
| [scenes.md](skills/hyxra-plugins/references/scenes.md) | Working pieces for styles: weather, traces, toys, a game in the clock |

Questions and ideas: [help@hyxra.com](mailto:help@hyxra.com)

<sub>Free to use for making Hyxra plugins, see [LICENSE](LICENSE). Hyxra itself is not open source.</sub>
