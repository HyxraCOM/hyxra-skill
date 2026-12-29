# What Hyxra gives you

- [Modules you can import](#modules-you-can-import)
- [Frame of the plugin](#frame-of-the-plugin)
- [Buttons, fields, switches](#buttons-fields-switches)
- [Menus and selects](#menus-and-selects)
- [Dialogs](#dialogs)
- [Going back](#going-back)
- [Lists](#lists)
- [Messages](#messages)
- [Commands and search](#commands-and-search)
- [Keyboard](#keyboard)
- [Opening and saving files](#opening-and-saving-files)
- [Saving data](#saving-data)
- [Continue where you left off](#continue-where-you-left-off)
- [Secrets](#secrets)
- [Theme in code](#theme-in-code)
- [Icons](#icons)

The exact types are in `node_modules/@hyxra/sdk/types/`. When a prop is not here, look there instead of guessing: `components/kit.d.ts`, `components/menu.d.ts`, `components/overlay.d.ts`, `lib/*.d.ts`.

## Modules you can import

These come from the app while it runs and are not bundled:

| Module | |
|---|---|
| `react`, `react-dom`, `sonner`, `react-resizable-panels` | The app's own copies. Do not add other versions |
| `@hyxra/host` | Everything below |
| `@/components/ui/…` | `button`, `calendar`, `checkbox`, `combobox`, `context-menu`, `input`, `menubar`, `popover`, `resizable`, `slider`, `tooltip` |
| `@/lib/settings`, `@/lib/utils` | `loadSettings()` (theme, accent), `cn` that merges Tailwind classes |
| `@tauri-apps/api/…` | `core` (only `invoke`), `dpi`, `event`, `webview`, `webviewWindow`, `window` |
| `@tauri-apps/plugin-…` | `dialog`, `global-shortcut`, `opener` |
| `monaco-editor` | A full code editor. Call `await ensureMonaco()` first, create it with `contextmenu: false` |

Everything else on npm: `bun add <name>`. Small packages without their own look fit best. The plugin is one file, so mind the size.

## Frame of the plugin

**Several tools.** `ToolLayout` puts the tools into Hyxra's sidebar, the phone menu and the search by itself:

```tsx
import { useState, type ReactNode } from "react";
import { ClockIcon, TableIcon, ToolLayout, type ToolNavGroup } from "@hyxra/host";

const GROUPS: ToolNavGroup[] = [
  { title: t("Focus"), items: [
    { id: "timer", label: t("Timer"), description: t("One round at a time"), icon: ClockIcon },
    { id: "week", label: t("Week"), description: t("How it went"), icon: TableIcon }
  ] }
];
const TOOLS: Record<string, () => ReactNode> = { timer: () => <Timer />, week: () => <Week /> };

export default function MyToolView({ active = true }: { active?: boolean }) {
  const [tool, setTool] = useState("timer");
  return <ToolLayout groups={GROUPS} active={tool} onSelect={setTool}>{(TOOLS[tool] ?? TOOLS.timer!)()}</ToolLayout>;
}
```

**One screen.** No layout needed. The root fills the space:

```tsx
<div className="@container flex h-full min-h-0 flex-col">
  <PageHeader title={t("Focus")} description={t("One round at a time")} icon={ClockIcon} actions={…} />
  <div className="min-h-0 flex-1 overflow-y-auto px-5 py-4">…</div>
  <StatusBar end={…}>…</StatusBar>
</div>
```

| Piece | Props |
|---|---|
| `PageHeader` | `title`, `description`, `icon`, `actions` |
| `Toolbar` | `children` on the left, `end` on the right |
| `Panel` | `title`, `hint`, `actions`, `variant="surface" \| "editor"`, `className`, `bodyClassName` |
| `StatusBar` | `children`, `end` |
| `EmptyState` | `icon`, `title`, `body`, `actions`. Centres itself inside a `flex flex-col` parent with a height |
| `EmptyArt` | Only the drawing of `EmptyState`, which reacts to the pointer: `icon` or `children` |
| `Loading` | Centred, `label`, `share` (0 to 1) for real progress |
| `Unfold` | `open`: rows and hints that open and close softly |

On phones the title bar shows the plugin's name and `PageHeader` only its `actions`, so anything important belongs into the page.

`useMobile()` is true on phones, `useLandscape()` when one is turned. `isTauri()` is false in a browser preview without the app.

## Buttons, fields, switches

Class names from `ui`: `ui.primary`, `ui.ghost`, `ui.subtle`, `ui.danger`, `ui.icon`, `ui.input`, `ui.card`, `ui.chip`, `ui.section`. To change a size use `cn` from `@/lib/utils`, which replaces the old class.

```tsx
<button type="button" onClick={start} className={cn(ui.primary, "h-8 px-3 py-0 text-[13px]")}>{t("Start")}</button>
<IconButton icon={TrashIcon} label={t("Delete")} tone="danger" size="sm" onClick={remove} />
<CopyButton value={text} />
<Segmented size="sm" value={mode} options={[{ id: "a", label: t("Day") }, { id: "b", label: t("Week") }]} onChange={setMode} />
<Switch checked={on} onChange={setOn} label={t("Ring at the end")} />
<Tiles label={t("Size")} value={size} options={[{ value: 1, label: "S" }, { value: 2, label: "M" }]} onPick={setSize} />
<ColorPicker value={color} onChange={setColor} />
<DateField label={t("Day")} value={day} onPick={setDay} />
<TimeField label={t("Time")} value={time} onPick={setTime} />
```

`DateField` works with `"2026-01-31"`, `TimeField` with `"18:30"`. A slider is `Slider` from `@/components/ui/slider` (`value`, `min`, `max`, `step`, `onValueChange`). `Kbd` draws a key, `Spinner` fits into a button (`share` for progress).

Two that move under the finger, from Hyxra 1.4.4 on. `SectionTabs` is a bar for the pages of one tool, with an icon over each word: tap, or hold and slide. `TileGrid` is a choice of pictures (shapes, looks, frames) where the mark flows from tile to tile and can be dragged:

```tsx
<SectionTabs label={t("Pages")} value={page} items={[{ id: "shape", label: t("Shape"), icon: <ShapeIcon /> }, { id: "color", label: t("Colors"), icon: <DropIcon />, badge: 2 }]} onChange={setPage} />
<TileGrid label={t("Shape")} value={shape} options={["square", "round", "leaf"] as const} columns={3} names={(id) => t(NAMES[id])} draw={(id) => <ShapePicture id={id} />} onChange={setShape} />
```

`ring` on a `TileGrid` draws a frame around the chosen tile instead of filling it, for pictures that need their own colors. Use `Segmented` for two to four plain words and `SectionTabs` for three to six pages.

In `SettingsSection` use `SettingGroup` (`title`, `description`) with `SettingRow` (`label`, `hint`, control as child).

## Menus and selects

Never the browser's own `<select>` or date input.

```tsx
<SelectField label={t("Sound")} value={bell} options={[{ value: "bell", label: t("Bell") }, { value: "wood", label: t("Wood"), hint: t("soft") }]} onPick={setBell} />
```

A menu on a button:

```tsx
const menu = useMenuAnchor();
<button type="button" {...menu.trigger} aria-label={t("More")} className={ui.icon}>…</button>
<AnchoredMenu menu={menu} align="end">
  <MenuRow icon={<CopyIcon />} label={t("Duplicate")} onPick={copy} />
  <MenuLine />
  <MenuRow icon={<TrashIcon />} label={t("Delete")} danger onPick={remove} />
</AnchoredMenu>
```

A right-click menu, which is a long press on phones by itself:

```tsx
import { useContextMenu } from "@/components/ui/context-menu";

const spot = useContextMenu();
const [chosen, setChosen] = useState<Item | null>(null);
<li onContextMenu={(event) => { setChosen(item); spot.open(event); }}>…</li>
<AnchoredMenu at={spot.menu} title={chosen?.name} onClose={spot.close}>…rows…</AnchoredMenu>
```

## Dialogs

`Modal` (`open`, `onClose`, `title`, `description`, `footer`, `size="sm" | "md" | "lg"`) for a question or a short form. On phones it becomes a drawer from the bottom by itself and stays above the keyboard. `Sheet` (`side="end"`, `width`) for details beside the content. Put `data-autofocus` on the first field. `tabs` (from 1.4.4 on) takes a `Segmented` or `SectionTabs` that stays under the title while the rest scrolls.

```tsx
<Modal open={asking} onClose={() => setAsking(false)} title={t("Delete this list?")} description={t("Its 12 entries go with it.")}
  footer={<><button type="button" className={ui.ghost} onClick={() => setAsking(false)}>{t("Keep it")}</button><button type="button" className={ui.danger} onClick={remove}>{t("Delete")}</button></>}>
  {null}
</Modal>
```

Never `alert`, `confirm` or `prompt`.

## Going back

On phones people go back with a swipe from the edge of the screen, or with the back button of Android. Dialogs, sheets and menus from `@hyxra/host` answer to both. When your plugin opens a page of its own over another one, from Hyxra 1.4.8 on (`minHost`) tell Hyxra how to leave it:

```tsx
import { useRef } from "react";
import { leanBack, useBack } from "@hyxra/host";

export function EntryPage({ active, onClose, children }: { active: boolean; onClose: () => void; children: React.ReactNode }) {
  const page = useRef<HTMLDivElement>(null);
  useBack(active, onClose, { layer: "screen", lift: () => leanBack(page.current, onClose) });
  return <div ref={page} className="absolute inset-0 overflow-y-auto bg-app">{children}</div>;
}
```

- The first value says whether there is something to leave right now. Tie it to `active` as well: a plugin that is not shown must not take the swipe.
- `layer` is `"screen"` for a page, `"sheet"` for something that lies over it, `"menu"` for the smallest things. The one on top goes first.
- `lift` moves the page along with the finger. `leanBack` does the usual movement; for your own return `{ move: (share) => …, end: (goes) => … }` with `share` from 0 to 1. Without `lift` it simply goes back when the finger lets go.
- Keep a visible Back button too, and let Escape do the same on a keyboard.

## Lists

- `tossOut(element)` right before you remove an item from the state: it falls out of the window and the rest close up.
- `useRowMotion(listRef, keys, rowHeight, moves)` slides rows to their new places when a list is sorted or changed.
- `className="hx-stagger"` on a list lets its items appear one after the other.
- Over about 300 rows draw only what is in view.

## Messages

```ts
import { toast } from "sonner";

toast.success(t("Saved"));
toast.error(t("The file could not be read"), { description: message });
toast(t("Entry deleted"), { action: { label: t("Undo"), onClick: restore } });
```

Short success messages appear as a small note at the button that was pressed. Say nothing when the change is visible anyway. Use a toast for errors and for Undo.

## Commands and search

Everything in a `ToolLayout` is in the search (Ctrl+K) already. Add your own actions as a function, so they follow the language:

```ts
import { openPlugin, registerCommands } from "@hyxra/host";

const stop = registerCommands(() => [
  { id: "my-tool:start", title: t("Start a round"), group: t("My Tool"), keywords: ["timer", "focus"], run: () => void openPlugin(PLUGIN_ID).then(start) }
]);
```

Call it in `initBackground` and `stop()` in `disposeBackground`.

## Keyboard

Inside the plugin use normal key listeners, only while `active`, and ignore keys while someone types:

```ts
useEffect(() => {
  if (!active) return;
  const onKey = (event: KeyboardEvent) => {
    if ((event.target as HTMLElement).closest("input, textarea, [contenteditable]")) return;
    if (event.code === "Space") { event.preventDefault(); toggle(); }
  };
  window.addEventListener("keydown", onKey);
  return () => window.removeEventListener("keydown", onKey);
}, [active, toggle]);
```

Leave Ctrl+K and Ctrl+, to Hyxra. Shortcuts that work in other programs: device.md.

## Opening and saving files

Let people pick files with `open` and `save` from `@tauri-apps/plugin-dialog`; reading and writing the chosen path needs `fs:any` (device.md). Without any permission you can use `<input type="file">` and `file.text()` for reading.

Files dropped on Hyxra go to the plugin that is shown, if it says what it takes:

```ts
useEffect(() => (active ? registerFileOpener({ pluginId: PLUGIN_ID, label: t("Open in My Tool"), extensions: ["csv", "tsv"], open: (paths) => void load(paths[0]!) }) : undefined), [active]);
```

It gives you paths, so it needs `fs:any` too. From Hyxra 1.4.1 on you can also ask for more:

- `folders: true` takes whole folders, and files of other kinds that lie among yours. Look at every path yourself then: `host_list_dir_abs` lists what is inside.
- `open(paths, at)` says where they were let go, in pixels of the window. `at` is missing in older versions.
- `onOver(at)` follows the pointer while files are held over the window, and gives `null` when they leave. Use it to show where they will land.

## Dragging files out

`dragOut` (Hyxra 1.4.1, permission `clipboard`) hands real files to other programs: a chat, an email, the desktop. Call it while the button is still pressed, for example when the pointer leaves the window:

```ts
import { dragOut } from "@hyxra/host";

export async function giveAway(paths: string[]): Promise<boolean> {
  if (typeof dragOut !== "function") return false;
  return (await dragOut({ paths })) === "dropped";
}
```

The answer is `"dropped"` (another program took them), `"inside"` (they came back into Hyxra) or `"cancelled"`. The files have to lie on the disk, so write them into your plugin's folder first and get the full path with `host_plugin_data_path`. `picture: { data, x, y, scale }` shows your own PNG (a data address) under the pointer, `onOver`, `onLeave` and `onDrop` tell you what happens above your own window. Linux and phones cannot do this: when it fails or is missing, copy the files instead (`host_clipboard_write_files`) and say that Ctrl+V pastes them.

## Copying a picture

`copyPicture` (Hyxra 1.4.8, no permission) puts a PNG on the clipboard on every system. Hand it the promise, not the finished picture, and call it right in the click: phones refuse the clipboard once something was awaited.

```ts
import { copyPicture } from "@hyxra/host";

export async function copyCanvas(canvas: HTMLCanvasElement): Promise<void> {
  const png = new Promise<Blob>((done, fail) => canvas.toBlob((blob) => (blob ? done(blob) : fail(new Error("canvas"))), "image/png"));
  if (typeof copyPicture === "function") return copyPicture(png);
  await navigator.clipboard.write([new ClipboardItem({ "image/png": png })]);
}
```

## Saving data

`safeStorage` is the simplest and best place for settings and small lists. It works like `localStorage`, but it is encrypted, belongs only to your plugin and keeps several windows in step:

```ts
import { safeStorage } from "@hyxra/host";

export function loadItems(): Item[] {
  try {
    const parsed: unknown = JSON.parse(safeStorage.getItem("items") ?? "[]");
    return Array.isArray(parsed) ? parsed.filter(isItem) : [];
  } catch {
    return [];
  }
}

export function saveItems(items: Item[]): void {
  safeStorage.setItem("items", JSON.stringify(items));
}
```

`safeStorage.watch(listener)` tells you when another window of the plugin changed something. Always check what you load: it may come from an older version. Large things (pictures, databases, exports) go into the plugin's folder, see device.md.

## Continue where you left off

Home shows what the person worked on last, with a small preview, and one tap opens it again. Every plugin can be there. If yours has things one comes back to (a document, a list, a drawing, a project), always do this. It takes three calls:

```ts
import { resume } from "@hyxra/host";

export function remember(doc: { id: string; name: string; text: string; locked: boolean }): void {
  resume.keep({ id: doc.id, tool: "editor", title: doc.name, locked: doc.locked, preview: () => ({ kind: "text", text: doc.text }) });
}

export function forgetDoc(id: string): void {
  resume.forget(id);
}

export function useReopen(open: (id: string) => boolean): void {
  resume.useOpen("editor", open);
}
```

- `keep` when something is opened or changed, as often as you like. Not when the plugin merely starts, otherwise it is on Home although nobody did anything.
- `useOpen` in the component that shows it. Hyxra switches to your plugin and the tool, then calls it with the id. Return `false` when the thing no longer exists. While your data is still loading pass `null` instead of the function: Hyxra waits.
- `forget` when it is deleted or emptied.
- `renew` in `initBackground`, only when your plugin gives things a name by itself ("List 1", "Untitled"). It is asked for the words of every card of a tool and keeps their order, so a changed language reaches Home too. Return `null` for cards that stay as they are. It came with Hyxra 1.4.1, so call it as `resume.renew?.(…)`. With `true` at the end (from Hyxra 1.4.2 on) it is asked again in the same moment the language changes, so read what is saved each time and never keep an old copy:

```ts
export function initBackground(): void {
  const words = (id: string) => {
    const doc = findDoc(id);
    return doc ? { title: doc.name || t("Untitled"), locked: doc.locked, preview: () => ({ kind: "text", text: doc.text }) } : null;
  };
  resume.renew?.("editor", words, true);
}
```

`tool` is the id of the tool in your `ToolLayout`. A plugin with one page leaves it out and calls `useOpen("", …)`. A preview is `text`, `code`, `list`, `table` or `picture` (a small data URL). Set `locked: true` for everything protected: then no title and no preview are kept. Text with passwords or keys in it goes without a preview. Add `temporary: true` to something that is not saved and is gone after a restart. Do not keep results nobody comes back to. It needs Hyxra 1.4.0 (`minHost`).

## Secrets

Passwords, tokens and API keys the person types in go into the vault. Hyxra asks for the PIN, you only see your own entries:

```ts
import { vault } from "@hyxra/host";

export async function saveKey(key: string): Promise<boolean> {
  if (!(await vault.open(t("Keep your API key")))) return false;
  await vault.save("api-key", key);
  return true;
}

export async function readKey(): Promise<string | null> {
  if (!(await vault.open(t("Use your API key")))) return null;
  return vault.load("api-key");
}
```

Never write a key into the code: everybody who gets the plugin can read it.

## Theme in code

For canvas or SVG read the colours from the page, and again when the theme changes:

```ts
export function readColors() {
  const style = getComputedStyle(document.documentElement);
  const read = (name: string) => style.getPropertyValue(name).trim();
  return { ink: read("--color-ink"), muted: read("--color-muted"), line: read("--color-line"), accent: read("--color-accent"), surface: read("--color-surface") };
}

export function watchColors(changed: () => void): () => void {
  const observer = new MutationObserver(changed);
  observer.observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme", "style"] });
  return () => observer.disconnect();
}
```

A style the person wears (see [themes.md](themes.md)) can change the colours too: `subscribeTheme(changed)` from `@hyxra/host` tells you about that and returns the function that stops it.

Some values contain `color-mix(…)`. A canvas understands them; if you need numbers, draw one pixel and read it.

## Icons

From `@hyxra/host`: `CodeIcon` `ToolsIcon` `SettingsIcon` `PluginsIcon` `PaletteIcon` `ThemeIcon` `PlusIcon` `ReloadIcon` `TrashIcon` `PlayIcon` `CopyIcon` `CloseIcon` `FolderIcon` `FolderOpenIcon` `FileIcon` `ChevronIcon` `LinkIcon` `KeyIcon` `HashIcon` `TagIcon` `LockIcon` `ClockIcon` `TicketIcon` `DatabaseIcon` `TableIcon` `WandIcon` `ImageIcon` `SearchIcon`. For anything else draw your own filled 24×24 SVG or `bun add lucide-react`.
