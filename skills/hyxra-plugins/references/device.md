# Files, programs, network, windows

- [Permissions](#permissions)
- [The plugin's own folder](#the-plugins-own-folder)
- [Files anywhere](#files-anywhere)
- [Network](#network)
- [Clipboard](#clipboard)
- [Other programs](#other-programs)
- [Links and folders](#links-and-folders)
- [Global shortcuts](#global-shortcuts)
- [Extra windows](#extra-windows)
- [Tray](#tray)
- [Notifications](#notifications)
- [Media](#media)
- [Screen](#screen)
- [Tilting and shaking](#tilting-and-shaking)
- [Native backend](#native-backend)
- [What works on phones](#what-works-on-phones)

Everything goes through `invoke` from `@tauri-apps/api/core`. Keep these calls in `src/api.ts`. Each one returns a promise that fails with a readable text.

## Permissions

Write what you use into `permissions` in `manifest.json`. Ask for as little as you can: people see the list before they allow the plugin.

| Permission | Allows |
|---|---|
| none | Its own folder and storage, web requests with `fetch`, everything on the screen of the plugin |
| `fs:any` | Read and write files outside its own folder |
| `process` | Start and stop other programs |
| `network` | Download through Hyxra, without the browser's cross-site limits |
| `clipboard` | Copy images and files, read what was copied |
| `windows` | Extra windows, always on top, move them |
| `shortcuts` | Keys that work in other programs |
| `tray` | An icon in the tray, keep Hyxra running, quit it |
| `shell` | Open web addresses and folders |
| `media` | See and control what is playing, volume |
| `capture` | See the screen |
| `notifications` | Messages of the system |
| `autostart` | Start Hyxra when the person signs in |
| `native` | The plugin's own Rust program |

Commands of another plugin's data or of Hyxra itself are refused.

## The plugin's own folder

No permission. `path` is relative to the folder.

```ts
import { invoke } from "@tauri-apps/api/core";

export const readText = (path: string) => invoke<string>("host_read_text", { pluginId: PLUGIN_ID, path });
export const writeText = (path: string, content: string) => invoke<void>("host_write_text", { pluginId: PLUGIN_ID, path, content });
```

| Command | Arguments besides `pluginId` |
|---|---|
| `host_load_store`, `host_save_store` | `key`, and `data` (a string) to save |
| `host_read_text`, `host_write_text` | `path`, `content` |
| `host_read_bytes`, `host_write_bytes` | `path`, `data` as `number[]` |
| `host_path_exists`, `host_create_dir`, `host_remove_file`, `host_remove_dir`, `host_clear_dir` | `path` |
| `host_copy_file` | `src`, `dest` |
| `host_list_tree` | `path`, gives `{ name, path, rel, isDir, children }[]` |
| `host_plugin_data_path` | the full path of the folder |

## Files anywhere

Permission `fs:any`. Let the person choose the path with the dialog; do not go looking around.

```ts
import { invoke } from "@tauri-apps/api/core";
import { open, save } from "@tauri-apps/plugin-dialog";

export async function pickCsv(): Promise<{ path: string; text: string } | null> {
  const path = await open({ multiple: false, filters: [{ name: "CSV", extensions: ["csv"] }] });
  return typeof path === "string" ? { path, text: await invoke<string>("host_read_text_abs", { path }) } : null;
}

export async function saveAs(content: string, name: string): Promise<string | null> {
  const path = await save({ defaultPath: name });
  if (path) await invoke<void>("host_write_text_abs", { path, content });
  return path;
}

export async function readBytes(path: string): Promise<Uint8Array> {
  return new Uint8Array(await invoke<ArrayBuffer>("host_read_bytes_abs_raw", { path }));
}
```

| Command | Arguments |
|---|---|
| `host_read_text_abs`, `host_write_text_abs` | `path`, `content` |
| `host_read_bytes_abs_raw` | `path`, gives an `ArrayBuffer`: the fast way for pictures, audio, large files |
| `host_write_bytes_abs` | `path`, `data` as `number[]` |
| `host_list_dir_abs` | `path`, gives the names of the files in it; with `folders: true` (1.4.1) the names of the folders |
| `host_path_exists_abs`, `host_file_size_abs`, `host_create_dir_abs`, `host_remove_file_abs` | `path` |
| `host_user_dirs` | gives `{ home, downloads, pictures }` |

Show a picture: `URL.createObjectURL(new Blob([bytes]))`, and `URL.revokeObjectURL` when it is gone. Ask before you overwrite or remove something.

## Network

`fetch` works without a permission for services that allow it (CORS). For others, or for downloads, use permission `network`:

```ts
export async function download(url: string): Promise<Uint8Array> {
  return new Uint8Array(await invoke<number[]>("host_fetch_bytes", { url }));
}
```

It is a plain GET without own headers. Services that need headers, a key or other methods: use `fetch`, and if they refuse browsers, a native backend.

A request that behaves:

```ts
export async function loadJson<T>(url: string, signal: AbortSignal): Promise<T> {
  const response = await fetch(url, { signal: AbortSignal.any([signal, AbortSignal.timeout(12_000)]) });
  if (!response.ok) throw new Error(t("The service answered with {code}", { code: response.status }));
  return (await response.json()) as T;
}
```

Keep the last good answer in `safeStorage` and show it at once while the new one loads. Ask again only while `active`, not more often than the data changes. Streaming answers: read `response.body` with a reader.

## Clipboard

Copying text needs nothing: `CopyButton` or `navigator.clipboard.writeText(text)`. With permission `clipboard`:

| Command | Arguments |
|---|---|
| `host_clipboard_read_text` | gives a string |
| `host_clipboard_read_image` | gives an `ArrayBuffer` with a PNG, empty when there is no picture |
| `host_clipboard_write_files` | `paths`: copy files, as in a file manager |

Dragging files out into other programs: `dragOut` in host-api.md.

Copy a picture on every system:

```ts
export async function copyPicture(png: Blob): Promise<void> {
  try {
    await invoke<void>("host_clipboard_write_image", { data: Array.from(new Uint8Array(await png.arrayBuffer())) });
  } catch {
    await navigator.clipboard.write([new ClipboardItem({ "image/png": png })]);
  }
}
```

The command does the work on a Mac, the browser does it everywhere else.

Watching the clipboard: read it every second or so in the background, only when the person switched it on.

## Other programs

Permission `process`. Pass arguments as a list, never as one line, and never start something whose name came from a file or the web.

```ts
interface RunResult { code: number; stdout: string; stderr: string }
export const run = (program: string, args: string[], cwd?: string) => invoke<RunResult>("host_run_process", { program, args, cwd });
```

For long jobs with live output:

```ts
interface Poll { running: boolean; stdout: string; stderr: string; code: number | null; pid: number | null }

export async function runLive(program: string, args: string[], onText: (poll: Poll) => void, signal: AbortSignal): Promise<Poll> {
  const id = await invoke<string>("host_process_start", { program, args });
  for (;;) {
    const poll = await invoke<Poll>("host_process_poll", { id });
    onText(poll);
    if (!poll.running) return poll;
    if (signal.aborted) {
      await invoke<void>("host_process_kill", { id });
      return poll;
    }
    await new Promise((resolve) => setTimeout(resolve, 150));
  }
}
```

Every poll brings only the new text since the last one, so add it up yourself. The program has to exist on the device: check first (`git --version`) and say kindly how to get it.

## Links and folders

Permission `shell`: `host_open_url` (`url`, only http, https, mailto, tel) and `host_open_folder` (`path`).

## Global shortcuts

Permission `shortcuts`. Let the person choose the keys and expect that another program already has them.

```ts
import { register, unregister } from "@tauri-apps/plugin-global-shortcut";

let current = "";

export async function setShortcut(keys: string, run: () => void): Promise<boolean> {
  if (current) await unregister(current).catch(() => {});
  current = "";
  if (!keys) return true;
  try {
    await register(keys, (event) => event.state === "Pressed" && run());
    current = keys;
    return true;
  } catch {
    return false;
  }
}
```

Keys look like `"CommandOrControl+Shift+Space"`. Unregister in `disposeBackground`.

## Extra windows

Permission `windows`. The label must start with `pw-<plugin id>-`, the component is in `windows` in `register.ts`:

```ts
import { WebviewWindow } from "@tauri-apps/api/webviewWindow";

const LABEL = `pw-${PLUGIN_ID}-mini`;

export async function toggleMini(): Promise<void> {
  const known = await WebviewWindow.getByLabel(LABEL);
  if (known) return known.close();
  new WebviewWindow(LABEL, { url: `plugin-window.html?plugin=${PLUGIN_ID}&view=mini`, title: "Mini", width: 260, height: 96, decorations: false, alwaysOnTop: true, skipTaskbar: true, resizable: false, shadow: true });
}
```

```ts
export const windows = { mini: MiniWindow };
```

- Drag it with `data-tauri-drag-region` on an element. Close with `getCurrentWindow().close()`.
- See-through: `transparent: true` and `&transparent=1` in the address.
- Such a window has the plugin's own styles only, not Hyxra's. Wear the theme yourself: read `hyxra.settings` from `localStorage` (`theme`, `accent`), set `data-theme`, the class `dark` and `--color-accent` on `document.documentElement`, and do it again on the `storage` event.
- Talk to the plugin with `emit` and `listen` from `@tauri-apps/api/event`; name events `my-tool://tick`. Shared data in `safeStorage` arrives through `watch`.
- Close your windows in `disposeBackground`.

## Tray

Permission `tray`.

```ts
await invoke("host_tray_set", { pluginId: PLUGIN_ID, tooltip: t("Focus"), items: [{ id: "start", label: t("Start") }, { id: "stop", label: t("Stop"), separatorBefore: true }] });
const stop = await listen<{ pluginId: string; itemId: string }>("hyxra://tray-menu", ({ payload }) => payload.pluginId === PLUGIN_ID && pick(payload.itemId));
```

`host_tray_remove` with `pluginId` takes it away. `host_close_to_tray` with `enabled: true` keeps Hyxra running when its window is closed: only with a switch for it.

## Notifications

Permission `notifications`. For things that matter while the person is elsewhere, such as a finished timer. Not for news about the plugin itself.

```ts
export const notify = (title: string, body: string) => invoke<void>("plugin:notification|notify", { options: { title, body } }).catch(() => {});
```

## Media

Permission `media`. `host_media_start` with `levels: false` begins listening, `host_media_stop` ends it. The event `hyxra://media/now-playing` brings every change.

- `host_media_get_now_playing` gives `{ hasMedia, title, artist, album, artDataUrl, isPlaying, positionMs, durationMs, canNext, canPrev, canSeek, … } | null`.
- `host_media_control` with `action`: `"playpause"`, `"play"`, `"pause"`, `"next"`, `"prev"`, or `"seek"` with `positionMs`.
- `host_media_volume` with `level` (0 to 1) or `muted`.

## Screen

Permission `capture`. `host_capture_peek` with `x`, `y`, `width`, `height`, `seen: 0` reads a part of the screen, at most 4096 real pixels wide and high. The answer is an `ArrayBuffer`: three little-endian `u32` (width, height, stamp), then the pixels as RGBA. Send the stamp back as `seen` next time: without a change you get only the first 12 bytes.

```ts
export async function peek(x: number, y: number, width: number, height: number): Promise<ImageData> {
  const answer = await invoke<ArrayBuffer>("host_capture_peek", { x, y, width, height, seen: 0 });
  return new ImageData(new Uint8ClampedArray(answer, 12), width, height);
}
```

Only look when the person asked for it, and show that you do.

## Tilting and shaking

No permission. From Hyxra 1.4.8 on (`minHost`) `watchMotion` says how a phone or tablet is held, in m/s²: `x` grows when its left edge goes down, `y` is about 9.8 while it stands upright. So a ball on the screen falls towards `-x` and `y`:

```ts
import { watchMotion } from "@hyxra/host";

export function followTilt(roll: (right: number, down: number) => void): () => void {
  return watchMotion((x, y) => roll(-x, y));
}
```

- Values come only while the device is moved. Keep the last one, and do not wait for the next.
- The directions belong to the device, not to the picture: when the screen is turned, turn them by `screen.orientation.angle`.
- Not every device has the sensor, and a computer hardly ever does. The thing has to work without it, and nothing in your texts may promise it.
- Listen only while `active`, and call the returned function when you stop.

## Native backend

Permission `native`, made by `hyxra new … --backend`. A small Rust program in `backend/`, for heavy work, databases, hardware or web services that refuse browsers. Hyxra starts it for one question and reads one answer:

```ts
export const ask = <T>(method: string, params: object = {}) => invoke<T>("host_plugin_invoke", { pluginId: PLUGIN_ID, method, params });
```

It reads `{"method", "params"}` as JSON from its input and prints one line: `{"ok": true, "result": …}` or `{"ok": false, "error": "…"}`. It has 60 seconds and keeps no state between calls: put files into `HXM_APP_DATA/plugin_data/<id>/`. Errors are plain sentences for people.

You need Rust (https://rustup.rs) to build it, and it is compiled only for the system you are on: set `platforms` accordingly. If JavaScript or WebAssembly in a worker can do it, prefer that: the plugin then runs everywhere.

## What works on phones

Pages, storage, vault, `fetch`, canvas, sound, camera input. Not on phones: `process`, `native`, `windows`, `tray`, `shortcuts`, `capture`, `media`. A plugin that needs them gets `platforms` without `android` and `ios`; one that only profits from them hides that part (`useMobile()`).
