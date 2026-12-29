# Recipes

Working code for each kind of plugin. Take the part that fits, keep its bones, change the idea and the looks. File names stand above each block; `t` comes from `src/i18n.ts`, `PLUGIN_ID` from `src/paths.ts`, both made by `hyxra new`.

- [One page](#one-page)
- [Tools with a sidebar](#tools-with-a-sidebar)
- [List that is saved](#list-that-is-saved)
- [Live data](#live-data)
- [Files](#files)
- [Canvas and games](#canvas-and-games)
- [Background](#background)
- [Extra windows](#extra-windows)
- [Other programs](#other-programs)
- [Native backend](#native-backend)
- [Media](#media)
- [Mixing them](#mixing-them)

## One page

The whole plugin is one screen, and the number itself is the control: drag it, or use the arrow keys. Good for calculators, converters, generators.

**`src/DragNumber.tsx`**

```tsx
import { useRef, type KeyboardEvent, type PointerEvent } from "react";
import { formatNumber, hapticNotch } from "@hyxra/host";

const STEP_PX = 9;

export function DragNumber({ label, value, min, max, step = 1, onChange }: { label: string; value: number; min: number; max: number; step?: number; onChange: (value: number) => void }) {
  const held = useRef<{ x: number; value: number } | null>(null);

  const set = (next: number) => {
    const clean = Math.min(max, Math.max(min, next));
    if (clean === value) return;
    hapticNotch(0);
    onChange(clean);
  };

  const onPointerDown = (event: PointerEvent<HTMLDivElement>) => {
    event.currentTarget.setPointerCapture(event.pointerId);
    held.current = { x: event.clientX, value };
  };

  const onPointerMove = (event: PointerEvent<HTMLDivElement>) => {
    if (!held.current) return;
    const way = document.documentElement.dir === "rtl" ? -1 : 1;
    set(held.current.value + Math.round(((event.clientX - held.current.x) * way) / STEP_PX) * step);
  };

  const onKeyDown = (event: KeyboardEvent<HTMLDivElement>) => {
    const move = { ArrowUp: step, ArrowRight: step, ArrowDown: -step, ArrowLeft: -step }[event.key];
    if (move === undefined) return;
    event.preventDefault();
    set(value + move);
  };

  return (
    <div className="flex min-w-0 flex-col gap-1">
      <span className="text-[13px] text-muted">{label}</span>
      <div role="slider" tabIndex={0} aria-label={label} aria-valuenow={value} aria-valuemin={min} aria-valuemax={max} data-own-drag onPointerDown={onPointerDown} onPointerMove={onPointerMove} onPointerUp={() => (held.current = null)} onPointerCancel={() => (held.current = null)} onKeyDown={onKeyDown} className="w-fit cursor-ew-resize touch-none rounded-md text-6xl font-semibold tracking-tight text-ink tabular-nums outline-none select-none focus-visible:bg-hover">
        {formatNumber(value)}
      </div>
    </div>
  );
}
```

**`src/SplitView.tsx`**

```tsx
import { useState } from "react";
import { CopyButton, PageHeader, TagIcon, formatNumber } from "@hyxra/host";
import { DragNumber } from "./DragNumber";
import { plural, t } from "./i18n";

export default function SplitView() {
  const [bill, setBill] = useState(64);
  const [people, setPeople] = useState(4);
  const [tip, setTip] = useState(10);
  const each = formatNumber((bill * (1 + tip / 100)) / people, { minimumFractionDigits: 2, maximumFractionDigits: 2 });

  return (
    <div className="@container flex h-full min-h-0 flex-col">
      <PageHeader title={t("Split it")} description={t("Drag a number to change it")} icon={TagIcon} />
      <div className="grid min-h-0 flex-1 content-center gap-8 overflow-y-auto px-6 py-6 @3xl:grid-cols-3 @max-3xl:grid-cols-1">
        <DragNumber label={t("Bill")} value={bill} min={0} max={2000} onChange={setBill} />
        <DragNumber label={t("People")} value={people} min={1} max={40} onChange={setPeople} />
        <DragNumber label={t("Tip in percent")} value={tip} min={0} max={50} onChange={setTip} />
      </div>
      <div className="flex shrink-0 items-center gap-3 border-t border-line bg-surface px-6 pt-4 pb-[max(1rem,var(--safe-bottom,0px))]">
        <span className="min-w-0 flex-1 text-[13px] text-muted">{plural(people, "{count} person pays", "Each of {count} people pays")}</span>
        <span className="text-3xl font-semibold text-ink tabular-nums">{each}</span>
        <CopyButton value={each} />
      </div>
    </div>
  );
}
```

In `src/register.ts`: `export { default as View } from "./SplitView";`

## Tools with a sidebar

One file per tool in `src/tools/`. The view only knows the list. Give each tool its own id and never change it, the search and the phone menu use it.

**`src/ToolsView.tsx`**

```tsx
import { useEffect, useState, type ReactNode } from "react";
import { HashIcon, TagIcon, ToolLayout, safeStorage, type ToolNavGroup } from "@hyxra/host";
import { t } from "./i18n";
import { CountTool } from "./tools/CountTool";
import { LinesTool } from "./tools/LinesTool";

const GROUPS: ToolNavGroup[] = [
  {
    title: t("Text"),
    items: [
      { id: "count", label: t("Count"), description: t("Words, letters and reading time"), icon: HashIcon },
      { id: "lines", label: t("Lines"), description: t("Sort lines and remove doubles"), icon: TagIcon },
    ],
  },
];

const TOOLS: Record<string, (active: boolean) => ReactNode> = {
  count: () => <CountTool />,
  lines: () => <LinesTool />,
};

export default function ToolsView({ active = true }: { active?: boolean }) {
  const [tool, setTool] = useState(() => safeStorage.getItem("tool") ?? "count");
  useEffect(() => safeStorage.setItem("tool", tool), [tool]);

  return (
    <ToolLayout groups={GROUPS} active={TOOLS[tool] ? tool : "count"} onSelect={setTool}>
      {(TOOLS[tool] ?? TOOLS.count!)(active)}
    </ToolLayout>
  );
}
```

**`src/tools/CountTool.tsx`**

```tsx
import { useState } from "react";
import { formatNumber, ui } from "@hyxra/host";
import { cn } from "@/lib/utils";
import { t } from "../i18n";

const WORDS_A_MINUTE = 220;

export function CountTool() {
  const [text, setText] = useState("");
  const words = text.trim() ? text.trim().split(/\s+/).length : 0;
  const facts = [
    { label: t("Words"), value: words },
    { label: t("Letters"), value: [...text].length },
    { label: t("Minutes to read"), value: Math.ceil(words / WORDS_A_MINUTE) },
  ];

  return (
    <div className="@container flex min-h-0 flex-1 flex-col">
      <textarea value={text} onChange={(event) => setText(event.target.value)} dir="auto" placeholder={t("Type or paste something")} className={cn(ui.input, "min-h-0 flex-1 resize-none rounded-none border-0 px-5 py-4 text-base leading-relaxed")} />
      <div className="grid shrink-0 grid-cols-3 divide-x divide-line border-t border-line bg-surface pb-[var(--safe-bottom,0px)]">
        {facts.map((fact) => (
          <div key={fact.label} className="flex min-w-0 flex-col gap-0.5 px-5 py-3">
            <span className="text-2xl font-semibold text-ink tabular-nums">{formatNumber(fact.value)}</span>
            <span className="truncate text-[11px] text-subtle">{fact.label}</span>
          </div>
        ))}
      </div>
    </div>
  );
}
```

**`src/tools/LinesTool.tsx`**

```tsx
import { useState } from "react";
import { CopyButton, Segmented, Toolbar, ui } from "@hyxra/host";
import { cn } from "@/lib/utils";
import { t } from "../i18n";
import { plainLines } from "../lib/lines";

export function LinesTool() {
  const [text, setText] = useState("");
  const [order, setOrder] = useState<"up" | "down">("up");
  const result = plainLines(text, order);

  return (
    <div className="@container flex min-h-0 flex-1 flex-col">
      <Toolbar end={<CopyButton value={result} />}>
        <Segmented size="sm" value={order} options={[{ id: "up", label: t("A to Z") }, { id: "down", label: t("Z to A") }]} onChange={setOrder} />
      </Toolbar>
      <div className="grid min-h-0 flex-1 @3xl:grid-cols-2 @max-3xl:grid-rows-2">
        <textarea value={text} onChange={(event) => setText(event.target.value)} dir="auto" placeholder={t("One entry per line")} className={cn(ui.input, "resize-none rounded-none border-0 px-5 py-4 text-base")} />
        <pre dir="auto" className="min-h-0 overflow-auto border-line bg-surface px-5 pt-4 pb-[max(1rem,var(--safe-bottom,0px))] font-sans text-base text-ink @3xl:border-s @max-3xl:border-t">{result}</pre>
      </div>
    </div>
  );
}
```

**`src/lib/lines.ts`**

```ts
export function plainLines(text: string, order: "up" | "down"): string {
  const lines = [...new Set(text.split("\n").map((line) => line.trim()).filter(Boolean))].sort((a, b) => a.localeCompare(b));
  return (order === "up" ? lines : lines.reverse()).join("\n");
}
```

A page in Hyxra's Settings, only for choices that last:

**`src/ToolsSettings.tsx`**

```tsx
import { useState } from "react";
import { SettingGroup, SettingRow, Switch, safeStorage } from "@hyxra/host";
import { t } from "./i18n";

export default function ToolsSettings() {
  const [keep, setKeep] = useState(() => safeStorage.getItem("keep-text") !== "no");
  const change = (on: boolean) => {
    setKeep(on);
    safeStorage.setItem("keep-text", on ? "yes" : "no");
  };

  return (
    <SettingGroup title={t("Text")}>
      <SettingRow label={t("Keep my text")} hint={t("Until next time")}>
        <Switch checked={keep} onChange={change} label={t("Keep my text")} />
      </SettingRow>
    </SettingGroup>
  );
}
```

## List that is saved

To-do lists, collections, trackers. Saved on every change, a right-click menu on each entry, deleting with Undo, two windows stay in step, and Home offers to continue with it. The store is outside of React, so background work and other windows use the same one.

**`src/habits.ts`**

```ts
import { useSyncExternalStore } from "react";
import { resume, safeStorage } from "@hyxra/host";
import { t } from "./i18n";

export interface Habit {
  id: string;
  name: string;
  days: string[];
}

const KEY = "habits";
const listeners = new Set<() => void>();
let habits = read();

function isHabit(value: unknown): value is Habit {
  const habit = value as Partial<Habit> | null;
  return typeof habit?.id === "string" && typeof habit.name === "string" && Array.isArray(habit.days);
}

function read(): Habit[] {
  try {
    const parsed: unknown = JSON.parse(safeStorage.getItem(KEY) ?? "[]");
    return Array.isArray(parsed) ? parsed.filter(isHabit) : [];
  } catch {
    return [];
  }
}

function publish(): void {
  listeners.forEach((listener) => listener());
}

safeStorage.watch((key) => {
  if (key !== KEY) return;
  habits = read();
  publish();
});

export function changeHabits(change: (list: Habit[]) => Habit[]): void {
  habits = change(habits);
  safeStorage.setItem(KEY, JSON.stringify(habits));
  publish();
  if (habits.length === 0) return resume.forget(KEY);
  resume.keep({ id: KEY, title: t("Habits"), preview: () => ({ kind: "list", items: habits.map(({ name, days }) => ({ text: name, done: days.includes(dayKey()) })) }) });
}

export function useHabits(): Habit[] {
  return useSyncExternalStore((listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener);
  }, () => habits);
}

export function dayKey(back = 0): string {
  const day = new Date();
  day.setDate(day.getDate() - back);
  return `${day.getFullYear()}-${String(day.getMonth() + 1).padStart(2, "0")}-${String(day.getDate()).padStart(2, "0")}`;
}

export function streak(habit: Habit): number {
  let length = 0;
  let back = habit.days.includes(dayKey()) ? 0 : 1;
  while (habit.days.includes(dayKey(back++))) length++;
  return length;
}
```

**`src/HabitsView.tsx`**

```tsx
import { useRef, useState, type FormEvent } from "react";
import { toast } from "sonner";
import { AnchoredMenu, ClockIcon, CopyIcon, EmptyState, MenuLine, MenuRow, PageHeader, PlusIcon, SPRING, TrashIcon, formatDate, haptic, reducedMotion, resume, tossOut, ui } from "@hyxra/host";
import { useContextMenu } from "@/components/ui/context-menu";
import { cn } from "@/lib/utils";
import { changeHabits, dayKey, streak, useHabits, type Habit } from "./habits";
import { plural, t } from "./i18n";

const WEEK = [6, 5, 4, 3, 2, 1, 0];

export default function HabitsView() {
  const habits = useHabits();
  const [name, setName] = useState("");
  const [chosen, setChosen] = useState<Habit | null>(null);
  const spot = useContextMenu();
  const list = useRef<HTMLUListElement>(null);

  resume.useOpen("", () => {});

  const add = (event: FormEvent) => {
    event.preventDefault();
    const clean = name.trim();
    if (!clean) return;
    changeHabits((all) => [...all, { id: crypto.randomUUID(), name: clean, days: [] }]);
    setName("");
  };

  const toggle = (habit: Habit, day: string, node: HTMLElement) => {
    const done = habit.days.includes(day);
    changeHabits((all) => all.map((item) => (item.id === habit.id ? { ...item, days: done ? item.days.filter((known) => known !== day) : [...item.days, day] } : item)));
    haptic("selection");
    if (!done && !reducedMotion()) node.animate([{ scale: "0.6" }, { scale: "1" }], { duration: 420, easing: SPRING });
  };

  const remove = (habit: Habit) => {
    const place = habits.indexOf(habit);
    tossOut(list.current?.querySelector(`[data-habit="${habit.id}"]`) ?? null);
    changeHabits((all) => all.filter((item) => item.id !== habit.id));
    toast(t("{name} deleted", { name: habit.name }), { action: { label: t("Undo"), onClick: () => changeHabits((all) => [...all.slice(0, place), habit, ...all.slice(place)]) } });
  };

  const copy = (habit: Habit) => changeHabits((all) => [...all, { ...habit, id: crypto.randomUUID(), days: [] }]);

  return (
    <div className="@container flex h-full min-h-0 flex-col">
      <PageHeader title={t("Habits")} description={t("Tap a day when it is done")} icon={ClockIcon} />
      <form onSubmit={add} className="flex shrink-0 gap-2 border-b border-line px-4 py-3">
        <input value={name} onChange={(event) => setName(event.target.value)} dir="auto" placeholder={t("A new habit")} aria-label={t("A new habit")} className={cn(ui.input, "h-10 min-w-0 flex-1 py-0 text-base")} />
        <button type="submit" disabled={!name.trim()} className={cn(ui.primary, "h-10 px-4 py-0")}>
          <PlusIcon className="h-4 w-4" />
          {t("Add")}
        </button>
      </form>
      {habits.length === 0 ? (
        <EmptyState icon={ClockIcon} title={t("Nothing yet")} body={t("Start with something small, like a glass of water.")} />
      ) : (
        <ul ref={list} className="hx-stagger min-h-0 flex-1 overflow-x-hidden overflow-y-auto pb-[var(--safe-bottom,0px)]">
          {habits.map((habit) => (
            <li key={habit.id} data-habit={habit.id} onContextMenu={(event) => { setChosen(habit); spot.open(event); }} className="flex gap-3 border-b border-line px-4 py-3 @xl:items-center @max-xl:flex-col">
              <div className="min-w-0 flex-1">
                <p dir="auto" className="truncate text-start text-[15px] font-medium text-ink">{habit.name}</p>
                <p className="text-[11px] text-subtle tabular-nums">{plural(streak(habit), "{count} day in a row", "{count} days in a row")}</p>
              </div>
              <div className="grid shrink-0 grid-cols-7 gap-1.5">
                {WEEK.map((back) => {
                  const day = dayKey(back);
                  const done = habit.days.includes(day);
                  return <button key={day} type="button" aria-pressed={done} aria-label={formatDate(`${day}T12:00`, { weekday: "long", day: "numeric", month: "long" })} onClick={(event) => toggle(habit, day, event.currentTarget)} className={cn("cursor-pointer rounded-md @xl:h-8 @xl:w-8 @max-xl:h-11 text-[11px] font-semibold tabular-nums active:scale-[0.96]", done ? "bg-accent text-onaccent" : "bg-hover text-subtle hover:text-ink")}>{Number(day.slice(8))}</button>;
                })}
              </div>
            </li>
          ))}
        </ul>
      )}
      <AnchoredMenu at={spot.menu} title={chosen?.name} onClose={spot.close}>
        <MenuRow icon={<CopyIcon />} label={t("Duplicate")} onPick={() => chosen && copy(chosen)} />
        <MenuLine />
        <MenuRow icon={<TrashIcon />} label={t("Delete")} danger onPick={() => chosen && remove(chosen)} />
      </AnchoredMenu>
    </div>
  );
}
```

## Live data

Shows the last known answer at once, asks again only while somebody looks, says kindly when the network is gone. `useLive` works for any address. If the service needs a key, let the person type in their own and keep it in the `vault`.

**`src/lib/useLive.ts`**

```ts
import { useCallback, useEffect, useState } from "react";
import { safeStorage } from "@hyxra/host";

interface Kept<T> {
  at: number;
  data: T;
}

export interface Live<T> {
  data: T | null;
  at: number;
  error: string;
  loading: boolean;
  reload: () => void;
}

function readKept<T>(key: string): Kept<T> | null {
  try {
    const kept = JSON.parse(safeStorage.getItem(key) ?? "null") as Kept<T> | null;
    return kept && typeof kept.at === "number" ? kept : null;
  } catch {
    return null;
  }
}

export function useLive<T>(key: string, load: (signal: AbortSignal) => Promise<T>, everyMs: number, active: boolean): Live<T> {
  const [state, setState] = useState<{ key: string; kept: Kept<T> | null }>(() => ({ key, kept: readKept<T>(key) }));
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const [turn, setTurn] = useState(0);
  const kept = state.key === key ? state.kept : readKept<T>(key);

  useEffect(() => {
    if (!active) return;
    const stop = new AbortController();
    let timer = 0;
    const run = async () => {
      setLoading(true);
      try {
        const next = { at: Date.now(), data: await load(stop.signal) };
        if (stop.signal.aborted) return;
        safeStorage.setItem(key, JSON.stringify(next));
        setState({ key, kept: next });
        setError("");
      } catch (reason) {
        if (stop.signal.aborted) return;
        setError(reason instanceof Error ? reason.message : String(reason));
      }
      setLoading(false);
      timer = window.setTimeout(() => void run(), everyMs);
    };
    const known = readKept<T>(key);
    const wait = known && turn === 0 ? Math.max(0, known.at + everyMs - Date.now()) : 0;
    timer = window.setTimeout(() => void run(), wait);
    return () => {
      stop.abort();
      window.clearTimeout(timer);
      setLoading(false);
    };
  }, [key, load, everyMs, active, turn]);

  const reload = useCallback(() => setTurn((count) => count + 1), []);
  return { data: kept?.data ?? null, at: kept?.at ?? 0, error, loading, reload };
}
```

**`src/api.ts`**

```ts
import { t } from "./i18n";

export interface Place {
  name: string;
  country: string;
  latitude: number;
  longitude: number;
}

export interface Weather {
  now: number;
  hours: { time: string; temperature: number }[];
}

async function getJson<T>(url: URL, signal: AbortSignal): Promise<T> {
  const response = await fetch(url, { signal }).catch(() => {
    throw new Error(t("No connection. The last known values are shown."));
  });
  if (!response.ok) throw new Error(t("The service answered with {code}", { code: response.status }));
  return (await response.json()) as T;
}

export async function findPlaces(name: string, signal: AbortSignal): Promise<Place[]> {
  const url = new URL("https://geocoding-api.open-meteo.com/v1/search");
  url.search = new URLSearchParams({ name, count: "6" }).toString();
  return (await getJson<{ results?: Place[] }>(url, signal)).results ?? [];
}

export async function loadWeather(place: Place, signal: AbortSignal): Promise<Weather> {
  const url = new URL("https://api.open-meteo.com/v1/forecast");
  url.search = new URLSearchParams({ latitude: String(place.latitude), longitude: String(place.longitude), current: "temperature_2m", hourly: "temperature_2m", forecast_hours: "12", timezone: "auto" }).toString();
  const answer = await getJson<{ current: { temperature_2m: number }; hourly: { time: string[]; temperature_2m: number[] } }>(url, signal);
  return { now: answer.current.temperature_2m, hours: answer.hourly.time.map((time, index) => ({ time: time.slice(11, 16), temperature: answer.hourly.temperature_2m[index] ?? 0 })) };
}
```

**`src/WeatherView.tsx`**

```tsx
import { useCallback, useEffect, useState } from "react";
import { IconButton, Loading, PageHeader, ReloadIcon, SearchIcon, Spinner, formatDate, formatNumber, safeStorage, ui } from "@hyxra/host";
import { cn } from "@/lib/utils";
import { findPlaces, loadWeather, type Place } from "./api";
import { t } from "./i18n";
import { useLive } from "./lib/useLive";

const START: Place = { name: "Reykjavik", country: "Iceland", latitude: 64.147, longitude: -21.942 };
const EVERY_MS = 15 * 60_000;
const TYPING_MS = 300;

function savedPlace(): Place {
  try {
    return (JSON.parse(safeStorage.getItem("place") ?? "null") as Place | null) ?? START;
  } catch {
    return START;
  }
}

export default function WeatherView({ active = true }: { active?: boolean }) {
  const [place, setPlace] = useState(savedPlace);
  const [query, setQuery] = useState("");
  const [found, setFound] = useState<Place[]>([]);
  const load = useCallback((signal: AbortSignal) => loadWeather(place, signal), [place]);
  const { data, at, error, loading, reload } = useLive(`weather ${place.latitude} ${place.longitude}`, load, EVERY_MS, active);

  useEffect(() => {
    const stop = new AbortController();
    const timer = window.setTimeout(() => {
      if (query.trim().length < 2) return setFound([]);
      findPlaces(query.trim(), stop.signal).then(setFound, () => setFound([]));
    }, TYPING_MS);
    return () => {
      window.clearTimeout(timer);
      stop.abort();
    };
  }, [query]);

  const choose = (next: Place) => {
    setPlace(next);
    setQuery("");
    safeStorage.setItem("place", JSON.stringify(next));
  };

  const warmest = data ? Math.max(...data.hours.map((hour) => hour.temperature)) : 0;
  const coldest = data ? Math.min(...data.hours.map((hour) => hour.temperature)) : 0;

  return (
    <div className="@container flex h-full min-h-0 flex-col">
      <PageHeader title={t("Weather")} description={t("The next twelve hours")} icon={SearchIcon} actions={loading ? <Spinner /> : <IconButton icon={ReloadIcon} label={t("Load again")} onClick={reload} />} />
      <div className="relative shrink-0 border-b border-line px-4 py-3">
        <input value={query} onChange={(event) => setQuery(event.target.value)} dir="auto" placeholder={t("Another place")} aria-label={t("Another place")} className={cn(ui.input, "h-10 py-0 text-base")} />
        {found.length > 0 && (
          <ul className="hx-pop absolute inset-x-4 top-full z-10 overflow-hidden rounded-md border border-line bg-surface shadow-[0_12px_32px_rgba(0,0,0,0.35)]">
            {found.map((item) => (
              <li key={`${item.latitude} ${item.longitude}`}>
                <button type="button" onClick={() => choose(item)} className="flex w-full cursor-pointer items-baseline gap-2 px-3 py-2.5 text-start hover:bg-hover">
                  <span className="truncate text-[13px] text-ink">{item.name}</span>
                  <span className="truncate text-[11px] text-subtle">{item.country}</span>
                </button>
              </li>
            ))}
          </ul>
        )}
      </div>
      <div className="flex min-h-0 flex-1 flex-col justify-center gap-10 overflow-x-hidden overflow-y-auto px-6 pt-6 pb-[max(1.5rem,var(--safe-bottom,0px))]">
        {!data && !error && <Loading label={t("Looking outside")} />}
        {data && (
          <div className="min-w-0">
            <p dir="auto" className="truncate text-start text-xl font-semibold text-muted">{place.name}</p>
            <p className="text-8xl font-semibold tracking-tight text-ink tabular-nums">{formatNumber(Math.round(data.now))}°</p>
          </div>
        )}
        {data && (
          <div dir="ltr" className="hx-stagger flex h-36 gap-1">
            {data.hours.map((hour) => (
              <div key={hour.time} title={`${hour.time}  ${hour.temperature}°`} className="flex min-w-0 flex-1 flex-col gap-1.5">
                <div className="flex min-h-0 flex-1 items-end">
                  <div style={{ height: `${18 + 82 * ((hour.temperature - coldest) / Math.max(1, warmest - coldest))}%` }} className="w-full rounded-md bg-accent" />
                </div>
                <span className="truncate text-center text-[11px] text-subtle tabular-nums">{hour.time.slice(0, 2)}</span>
              </div>
            ))}
          </div>
        )}
        <p role="status" className={cn("text-[13px]", error ? "text-red-400" : "text-subtle")}>{error || (at > 0 ? t("From {time}", { time: formatDate(at, { timeStyle: "short" }) }) : "")}</p>
      </div>
    </div>
  );
}
```

## Files

Open by dialog or by dropping, work on it, save where the person says. Permission `fs:any`. This one makes pictures smaller.

**`src/api.ts`**

```ts
import { invoke } from "@tauri-apps/api/core";
import { open, save } from "@tauri-apps/plugin-dialog";
import { t } from "./i18n";

export const PICTURES = ["png", "jpg", "jpeg", "webp", "gif", "bmp"];

export const nameOf = (path: string) => path.replace(/^.*[/\\]/, "");

export async function pickPictures(): Promise<string[]> {
  const chosen = await open({ multiple: true, filters: [{ name: t("Pictures"), extensions: PICTURES }] });
  return chosen === null ? [] : [chosen].flat();
}

export async function readPicture(path: string): Promise<Blob> {
  return new Blob([await invoke<ArrayBuffer>("host_read_bytes_abs_raw", { path })]);
}

export async function savePicture(picture: Blob, name: string): Promise<string | null> {
  const path = await save({ defaultPath: name, filters: [{ name: "JPEG", extensions: ["jpg"] }] });
  if (path) await invoke<void>("host_write_bytes_abs", { path, data: Array.from(new Uint8Array(await picture.arrayBuffer())) });
  return path;
}
```

**`src/lib/shrink.ts`**

```ts
import { t } from "../i18n";

export async function shrink(source: Blob, longest: number, quality: number): Promise<Blob> {
  const image = await createImageBitmap(source);
  const scale = Math.min(1, longest / Math.max(image.width, image.height));
  const canvas = document.createElement("canvas");
  canvas.width = Math.max(1, Math.round(image.width * scale));
  canvas.height = Math.max(1, Math.round(image.height * scale));
  const context = canvas.getContext("2d")!;
  context.fillStyle = "#ffffff";
  context.fillRect(0, 0, canvas.width, canvas.height);
  context.imageSmoothingQuality = "high";
  context.drawImage(image, 0, 0, canvas.width, canvas.height);
  image.close();
  return new Promise((resolve, reject) => canvas.toBlob((result) => (result ? resolve(result) : reject(new Error(t("This picture cannot be saved")))), "image/jpeg", quality));
}
```

**`src/ShrinkView.tsx`**

```tsx
import { useCallback, useEffect, useState } from "react";
import { toast } from "sonner";
import { EmptyState, ImageIcon, PageHeader, PlusIcon, Spinner, formatNumber, registerFileOpener, tossOut, ui } from "@hyxra/host";
import { Slider } from "@/components/ui/slider";
import { cn } from "@/lib/utils";
import { PICTURES, nameOf, pickPictures, readPicture, savePicture } from "./api";
import { t } from "./i18n";
import { shrink } from "./lib/shrink";
import { PLUGIN_ID } from "./paths";

interface Picture {
  path: string;
  before: number;
  result: Blob;
  preview: string;
}

const LONGEST = 1920;
const size = (bytes: number) => `${formatNumber(bytes / 1024, { maximumFractionDigits: 0 })} KB`;
const reasonOf = (reason: unknown) => (reason instanceof Error ? reason.message : String(reason));

export default function ShrinkView({ active = true }: { active?: boolean }) {
  const [pictures, setPictures] = useState<Picture[]>([]);
  const [quality, setQuality] = useState(80);
  const [busy, setBusy] = useState(false);

  const add = useCallback(async (paths: string[]) => {
    setBusy(true);
    for (const path of paths) {
      try {
        const source = await readPicture(path);
        const result = await shrink(source, LONGEST, quality / 100);
        setPictures((all) => [...all.filter((item) => item.path !== path), { path, before: source.size, result, preview: URL.createObjectURL(result) }]);
      } catch (reason) {
        toast.error(t("{name} could not be read", { name: nameOf(path) }), { description: reasonOf(reason) });
      }
    }
    setBusy(false);
  }, [quality]);

  useEffect(() => (active ? registerFileOpener({ pluginId: PLUGIN_ID, label: t("Make smaller"), extensions: PICTURES, open: (paths) => void add(paths) }) : undefined), [active, add]);

  const keep = async (picture: Picture, node: HTMLElement) => {
    try {
      if (!(await savePicture(picture.result, `${nameOf(picture.path).replace(/\.[^.]+$/, "")}-small.jpg`))) return;
      tossOut(node.closest("li"));
      URL.revokeObjectURL(picture.preview);
      setPictures((all) => all.filter((item) => item !== picture));
    } catch (reason) {
      toast.error(t("The picture could not be saved"), { description: reasonOf(reason) });
    }
  };

  const pick = (
    <button type="button" disabled={busy} onClick={() => void pickPictures().then(add)} className={cn(ui.primary, "h-9 px-3 py-0 text-[13px]")}>
      {busy ? <Spinner /> : <PlusIcon className="h-4 w-4" />}
      {t("Pictures")}
    </button>
  );

  return (
    <div className="@container flex h-full min-h-0 flex-col">
      <PageHeader title={t("Smaller pictures")} description={t("Nothing leaves this device")} icon={ImageIcon} actions={pictures.length > 0 && pick} />
      <label className="flex shrink-0 items-center gap-4 border-b border-line px-4 py-3 text-[13px] text-muted">
        {t("Quality")}
        <Slider value={quality} min={30} max={95} step={5} onValueChange={(next) => setQuality(Number(next))} className="flex-1" />
        <span className="w-8 text-end text-ink tabular-nums">{quality}</span>
      </label>
      {pictures.length === 0 ? (
        <EmptyState icon={ImageIcon} title={t("Choose or drop pictures")} body={t("They become JPEG files, at most {size} pixels wide or high.", { size: LONGEST })} actions={pick} />
      ) : (
        <ul className="hx-stagger grid min-h-0 flex-1 auto-rows-min gap-3 overflow-x-hidden overflow-y-auto px-4 pt-4 pb-[max(1rem,var(--safe-bottom,0px))] @3xl:grid-cols-3 @max-3xl:grid-cols-1">
          {pictures.map((picture) => (
            <li key={picture.path} className="overflow-hidden rounded-md border border-line bg-surface">
              <img src={picture.preview} alt="" className="aspect-video w-full bg-editor object-contain" />
              <div className="grid h-12 grid-cols-2 divide-x divide-line border-t border-line text-[13px]">
                <span dir="ltr" className="flex items-center justify-center gap-1.5 text-muted tabular-nums"><s className="text-subtle">{size(picture.before)}</s>{size(picture.result.size)}</span>
                <button type="button" onClick={(event) => void keep(picture, event.currentTarget)} className="cursor-pointer font-medium text-ink hover:bg-hover">{t("Save")}</button>
              </div>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

An editor for files also exports `isBusy` from `register.ts` and returns `true` while something is not saved, and tells Home which file is open (`resume`, see "Continue where you left off" in host-api.md).

## Canvas and games

`Stage` gives any drawing a sharp canvas, the colours of the theme and a loop that sleeps: `frame` returns `false` when nothing moves any more. The example is a pile of balls people can throw around.

**`src/lib/Stage.tsx`**

```tsx
import { useEffect, useRef, type PointerEvent } from "react";

export interface Look {
  ink: string;
  muted: string;
  line: string;
  accent: string;
}

export interface Scene {
  frame: (context: CanvasRenderingContext2D, width: number, height: number, seconds: number, look: Look) => boolean;
  press?: (x: number, y: number) => void;
  drag?: (x: number, y: number) => void;
  release?: () => void;
}

const LONGEST_STEP = 1 / 30;

function readLook(node: Element): Look {
  const style = getComputedStyle(node);
  const read = (name: string) => style.getPropertyValue(`--color-${name}`).trim();
  return { ink: read("ink"), muted: read("muted"), line: read("line"), accent: read("accent") };
}

export function Stage({ scene, active, label }: { scene: Scene; active: boolean; label: string }) {
  const canvas = useRef<HTMLCanvasElement>(null);
  const wake = useRef(() => {});

  useEffect(() => {
    const node = canvas.current;
    const context = node?.getContext("2d");
    if (!node || !context || !active) return;
    let look = readLook(node);
    let frame = 0;
    let last = 0;

    const draw = (now: number) => {
      const seconds = last ? Math.min(LONGEST_STEP, (now - last) / 1000) : 0;
      last = now;
      const scale = window.devicePixelRatio || 1;
      context.setTransform(scale, 0, 0, scale, 0, 0);
      context.clearRect(0, 0, node.clientWidth, node.clientHeight);
      const goesOn = scene.frame(context, node.clientWidth, node.clientHeight, seconds, look);
      frame = goesOn ? requestAnimationFrame(draw) : 0;
    };
    wake.current = () => {
      if (frame) return;
      last = 0;
      frame = requestAnimationFrame(draw);
    };
    const size = new ResizeObserver(() => {
      const scale = window.devicePixelRatio || 1;
      node.width = Math.round(node.clientWidth * scale);
      node.height = Math.round(node.clientHeight * scale);
      wake.current();
    });
    const theme = new MutationObserver(() => {
      look = readLook(node);
      wake.current();
    });
    size.observe(node);
    theme.observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme", "style"] });
    return () => {
      cancelAnimationFrame(frame);
      size.disconnect();
      theme.disconnect();
      wake.current = () => {};
    };
  }, [scene, active]);

  const at = (event: PointerEvent<HTMLCanvasElement>, tell?: (x: number, y: number) => void) => {
    const box = event.currentTarget.getBoundingClientRect();
    tell?.(event.clientX - box.left, event.clientY - box.top);
    wake.current();
  };
  const release = () => {
    scene.release?.();
    wake.current();
  };

  return (
    <canvas
      ref={canvas}
      role="img"
      aria-label={label}
      data-own-drag
      className="block h-full w-full touch-none"
      onPointerDown={(event) => {
        event.currentTarget.setPointerCapture(event.pointerId);
        at(event, scene.press);
      }}
      onPointerMove={(event) => event.buttons > 0 && at(event, scene.drag)}
      onPointerUp={release}
      onPointerCancel={release}
    />
  );
}
```

**`src/lib/balls.ts`**

```ts
import { hapticNotch } from "@hyxra/host";
import { knock } from "./tones";
import type { Look, Scene } from "./Stage";

interface Ball {
  x: number;
  y: number;
  vx: number;
  vy: number;
  size: number;
  gold: boolean;
}

const GRAVITY = 1900;
const BOUNCE = 0.62;
const REST = 14;
const PULL = 16;

export function createBalls(count: number): Scene {
  const balls: Ball[] = Array.from({ length: count }, (_, index) => ({ x: 60 + index * 34, y: -40 - index * 70, vx: 0, vy: 0, size: 18 + (index % 4) * 7, gold: index % 5 === 0 }));
  let held: { ball: Ball; x: number; y: number } | null = null;

  const step = (width: number, height: number, seconds: number) => {
    for (const ball of balls) {
      if (held?.ball === ball) {
        ball.vx = (held.x - ball.x) * PULL;
        ball.vy = (held.y - ball.y) * PULL;
      } else ball.vy += GRAVITY * seconds;
      ball.x += ball.vx * seconds;
      ball.y += ball.vy * seconds;
      const floor = height - ball.size;
      if (ball.y > floor) {
        const speed = ball.vy;
        ball.y = floor;
        ball.vy = Math.abs(speed) > 90 ? -speed * BOUNCE : 0;
        ball.vx *= 0.97;
        if (speed > 500) knock(ball.size, Math.min(1, speed / 2400));
      }
      const side = Math.min(width - ball.size, Math.max(ball.size, ball.x));
      if (side !== ball.x) ball.vx *= -BOUNCE;
      ball.x = side;
    }
    for (const one of balls) {
      for (const two of balls) {
        if (one === two) continue;
        const dx = two.x - one.x;
        const dy = two.y - one.y;
        const away = Math.hypot(dx, dy) || 1;
        const overlap = one.size + two.size - away;
        if (overlap <= 0) continue;
        const nx = dx / away;
        const ny = dy / away;
        const speed = (one.vx - two.vx) * nx + (one.vy - two.vy) * ny;
        two.x += (nx * overlap) / 2;
        two.y += (ny * overlap) / 2;
        one.x -= (nx * overlap) / 2;
        one.y -= (ny * overlap) / 2;
        if (speed <= 0) continue;
        one.vx -= speed * nx * 0.8;
        one.vy -= speed * ny * 0.8;
        two.vx += speed * nx * 0.8;
        two.vy += speed * ny * 0.8;
      }
    }
  };

  const paint = (context: CanvasRenderingContext2D, look: Look) => {
    for (const ball of balls) {
      context.beginPath();
      context.arc(ball.x, ball.y, ball.size, 0, Math.PI * 2);
      context.fillStyle = ball.gold ? look.accent : look.ink;
      context.fill();
    }
  };

  return {
    frame: (context, width, height, seconds, look) => {
      step(width, height, seconds);
      paint(context, look);
      return held !== null || balls.some((ball) => Math.hypot(ball.vx, ball.vy) > REST || ball.y < height - ball.size * 6);
    },
    press: (x, y) => {
      const ball = balls.find((item) => Math.hypot(item.x - x, item.y - y) < item.size + 10);
      if (!ball) return;
      held = { ball, x, y };
      hapticNotch(1);
    },
    drag: (x, y) => {
      if (held) Object.assign(held, { x, y });
    },
    release: () => {
      held = null;
    },
  };
}
```

**`src/lib/tones.ts`**

```ts
let audio: AudioContext | null = null;
let quiet = false;
let lastAt = 0;

export function setQuiet(on: boolean): void {
  quiet = on;
  if (on) void audio?.suspend();
}

export function knock(size: number, strength: number): void {
  if (quiet || !navigator.userActivation?.hasBeenActive) return;
  audio ??= new AudioContext();
  if (audio.state === "suspended") void audio.resume();
  const now = audio.currentTime;
  if (now - lastAt < 0.03) return;
  lastAt = now;
  const tone = new OscillatorNode(audio, { type: "sine", frequency: 5200 / size });
  const volume = new GainNode(audio, { gain: 0 });
  volume.gain.setValueAtTime(0.12 * strength, now);
  volume.gain.exponentialRampToValueAtTime(0.0001, now + 0.16);
  tone.frequency.exponentialRampToValueAtTime(2200 / size, now + 0.12);
  tone.connect(volume).connect(audio.destination);
  tone.start(now);
  tone.stop(now + 0.18);
}
```

**`src/BallsView.tsx`**

```tsx
import { useEffect, useMemo, useState } from "react";
import { PageHeader, PlayIcon, ReloadIcon, Switch, reducedMotion, ui } from "@hyxra/host";
import { cn } from "@/lib/utils";
import { t } from "./i18n";
import { createBalls } from "./lib/balls";
import { Stage } from "./lib/Stage";
import { setQuiet } from "./lib/tones";

export default function BallsView({ active = true }: { active?: boolean }) {
  const [round, setRound] = useState(0);
  const [sounds, setSounds] = useState(true);
  const scene = useMemo(() => createBalls(reducedMotion() ? 6 : 14 + (round % 3)), [round]);
  useEffect(() => setQuiet(!sounds || !active), [sounds, active]);

  return (
    <div className="flex h-full min-h-0 flex-col">
      <PageHeader
        title={t("Marbles")}
        description={t("Grab one and throw it")}
        icon={PlayIcon}
        actions={
          <>
            <Switch checked={sounds} onChange={setSounds} label={t("Sounds")} />
            <button type="button" onClick={() => setRound((count) => count + 1)} className={cn(ui.ghost, "h-8 px-3 py-0 text-[13px]")}>
              <ReloadIcon className="h-4 w-4" />
              {t("Again")}
            </button>
          </>
        }
      />
      <div className="min-h-0 flex-1 pb-[var(--safe-bottom,0px)]">
        <Stage scene={scene} active={active} label={t("Marbles that fall and bounce")} />
      </div>
    </div>
  );
}
```

For a game add: a pause when `active` turns `false`, keys **and** touch, the best result in `safeStorage`, and a start that needs no explanation. Physics in fixed small steps keeps it fair on slow and fast screens. For 3D `bun add three` and load it with `import("three")` when the view opens.

## Background

Work that goes on while another plugin is open: timers, reminders, watchers. The state lives in a module, the view only shows it. Save the moment something **ends**, not a counter: it survives sleep and a restart. Permission `notifications`; add `tray` or `shortcuts` if you use them.

**`src/focus.ts`**

```ts
import { useSyncExternalStore } from "react";
import { invoke } from "@tauri-apps/api/core";
import { openPlugin, registerCommands, safeStorage } from "@hyxra/host";
import { t } from "./i18n";
import { PLUGIN_ID } from "./paths";

export interface Round {
  startsAt: number;
  endsAt: number;
}

const KEY = "round";
const listeners = new Set<() => void>();
let round: Round | null = null;
let timer = 0;
let stopCommands = () => {};

function publish(): void {
  listeners.forEach((listener) => listener());
}

function arm(): void {
  window.clearTimeout(timer);
  if (round) timer = window.setTimeout(ring, Math.max(0, round.endsAt - Date.now()));
}

function ring(): void {
  if (round && round.endsAt > Date.now() + 500) return arm();
  setRound(null);
  void invoke("plugin:notification|notify", { options: { title: t("Time is up"), body: t("Stand up and stretch for a minute.") } }).catch(() => {});
}

function setRound(next: Round | null): void {
  round = next;
  if (next) safeStorage.setItem(KEY, JSON.stringify(next));
  else safeStorage.removeItem(KEY);
  arm();
  publish();
}

export function startRound(minutes: number): void {
  setRound({ startsAt: Date.now(), endsAt: Date.now() + minutes * 60_000 });
}

export function stopRound(): void {
  setRound(null);
}

export function useRound(): Round | null {
  return useSyncExternalStore((listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener);
  }, () => round);
}

export function initBackground(): void {
  try {
    round = JSON.parse(safeStorage.getItem(KEY) ?? "null") as Round | null;
  } catch {
    round = null;
  }
  arm();
  stopCommands = registerCommands(() => [{ id: `${PLUGIN_ID}:start`, title: t("Focus for 25 minutes"), group: t("Focus"), keywords: ["timer"], run: () => void openPlugin(PLUGIN_ID).then(() => startRound(25)) }]);
}

export function disposeBackground(): void {
  window.clearTimeout(timer);
  stopCommands();
}
```

**`src/FocusView.tsx`**

```tsx
import { useEffect, useState } from "react";
import { ui } from "@hyxra/host";
import { cn } from "@/lib/utils";
import { startRound, stopRound, useRound } from "./focus";
import { t } from "./i18n";

const LENGTHS = [15, 25, 50];
const AROUND = 2 * Math.PI * 90;

export default function FocusView({ active = true }: { active?: boolean }) {
  const round = useRound();
  const [now, setNow] = useState(Date.now);

  useEffect(() => {
    if (!round || !active) return;
    setNow(Date.now());
    const timer = window.setInterval(() => setNow(Date.now()), 1000);
    return () => window.clearInterval(timer);
  }, [round, active]);

  const left = round ? Math.max(0, Math.round((round.endsAt - now) / 1000)) : 0;
  const share = round ? Math.min(1, (left * 1000) / (round.endsAt - round.startsAt)) : 1;

  return (
    <div className="flex h-full min-h-0 flex-col items-center justify-center gap-8 px-4 pt-6 pb-[max(1.5rem,var(--safe-bottom,0px))]">
      <div className="relative w-full max-w-72">
        <svg viewBox="0 0 200 200" className="-rotate-90">
          <circle cx="100" cy="100" r="90" fill="none" stroke="var(--color-line)" strokeWidth="10" />
          <circle cx="100" cy="100" r="90" fill="none" stroke="var(--color-accent)" strokeWidth="10" strokeDasharray={AROUND} strokeDashoffset={AROUND * (1 - share)} className="transition-[stroke-dashoffset] duration-1000 ease-linear motion-reduce:transition-none" />
        </svg>
        <span dir="ltr" className="absolute inset-0 flex items-center justify-center text-5xl font-semibold tracking-tight text-ink tabular-nums">
          {round ? `${String(Math.floor(left / 60)).padStart(2, "0")}:${String(left % 60).padStart(2, "0")}` : "–"}
        </span>
      </div>
      {round ? (
        <button type="button" onClick={stopRound} className={cn(ui.ghost, "h-11 px-6 py-0")}>{t("Stop")}</button>
      ) : (
        <div className="grid grid-cols-3 gap-2">
          {LENGTHS.map((minutes) => (
            <button key={minutes} type="button" onClick={() => startRound(minutes)} className={cn(minutes === 25 ? ui.primary : ui.ghost, "h-11 px-5 py-0 tabular-nums")}>{t("{minutes} min", { minutes })}</button>
          ))}
        </div>
      )}
    </div>
  );
}
```

In `src/register.ts`: `export { disposeBackground, initBackground } from "./focus";`. Do not set `"lazy"` in the manifest, otherwise the background starts only when the plugin is opened.

## Extra windows

A small window that stays on top. It has its own page and only your plugin's styles, so it wears the theme itself. Permission `windows`, `platforms` without phones.

**`src/mini.ts`**

```ts
import { WebviewWindow } from "@tauri-apps/api/webviewWindow";
import { t } from "./i18n";
import { PLUGIN_ID } from "./paths";

const LABEL = `pw-${PLUGIN_ID}-mini`;

export async function closeMini(): Promise<void> {
  await (await WebviewWindow.getByLabel(LABEL))?.close();
}

export async function toggleMini(): Promise<void> {
  if (await WebviewWindow.getByLabel(LABEL)) return closeMini();
  const mini = new WebviewWindow(LABEL, { url: `plugin-window.html?plugin=${PLUGIN_ID}&view=mini`, title: t("Counter"), width: 220, height: 84, decorations: false, alwaysOnTop: true, skipTaskbar: true, resizable: false });
  await new Promise<void>((resolve, reject) => {
    void mini.once("tauri://created", () => resolve());
    void mini.once("tauri://error", () => reject(new Error(t("The window could not be opened"))));
  });
}
```

**`src/lib/useAppTheme.ts`**

```ts
import { useLayoutEffect } from "react";

const KEY = "hyxra.settings";

function wear(): void {
  let look: { theme?: string; accent?: string } = {};
  try {
    look = JSON.parse(localStorage.getItem(KEY) ?? "{}") as typeof look;
  } catch {}
  const dark = look.theme !== "light";
  const root = document.documentElement;
  root.dataset.theme = dark ? "dark" : "light";
  root.classList.toggle("dark", dark);
  const colors = dark ? { app: "#000000", surface: "#101010", line: "#252525", hover: "#1b1b1b", ink: "#f2f2f2", muted: "#a8a8a8" } : { app: "#f5f5f5", surface: "#ffffff", line: "#dedede", hover: "#f0f0f0", ink: "#161616", muted: "#585858" };
  Object.entries({ ...colors, accent: look.accent ?? "#ce9427" }).forEach(([name, color]) => root.style.setProperty(`--color-${name}`, color));
}

export function useAppTheme(): void {
  useLayoutEffect(() => {
    wear();
    const follow = (event: StorageEvent) => event.key === KEY && wear();
    window.addEventListener("storage", follow);
    return () => window.removeEventListener("storage", follow);
  }, []);
}
```

**`src/counter.ts`**

```ts
import { useSyncExternalStore } from "react";
import { safeStorage } from "@hyxra/host";

const KEY = "count";
const listeners = new Set<() => void>();
const publish = () => listeners.forEach((listener) => listener());

safeStorage.watch((key) => key === KEY && publish());

export function setCount(value: number): void {
  safeStorage.setItem(KEY, String(value));
  publish();
}

export function useCount(): number {
  return useSyncExternalStore((listener) => {
    listeners.add(listener);
    return () => listeners.delete(listener);
  }, () => Number(safeStorage.getItem(KEY) ?? 0));
}
```

**`src/MiniWindow.tsx`**

```tsx
import { getCurrentWindow } from "@tauri-apps/api/window";
import { haptic, useLanguage } from "@hyxra/host";
import { setCount, useCount } from "./counter";
import { t } from "./i18n";
import { useAppTheme } from "./lib/useAppTheme";

export function MiniWindow() {
  useAppTheme();
  useLanguage();
  const count = useCount();
  const add = () => {
    haptic("selection");
    setCount(count + 1);
  };

  return (
    <div data-tauri-drag-region className="flex h-screen items-stretch border border-line bg-surface font-sans text-ink select-none">
      <span data-tauri-drag-region className="flex flex-1 items-center justify-center text-4xl font-semibold tabular-nums">{count}</span>
      <button type="button" onClick={add} className="w-20 cursor-pointer bg-accent text-2xl font-semibold text-onaccent active:brightness-90">+</button>
      <button type="button" aria-label={t("Close")} onClick={() => void getCurrentWindow().close()} className="w-9 cursor-pointer text-muted hover:bg-hover hover:text-ink">×</button>
    </div>
  );
}
```

**`src/CounterView.tsx`**

```tsx
import { toast } from "sonner";
import { ui } from "@hyxra/host";
import { setCount, useCount } from "./counter";
import { t } from "./i18n";
import { toggleMini } from "./mini";

export default function CounterView() {
  const count = useCount();
  return (
    <div className="flex h-full flex-col items-center justify-center gap-6">
      <span className="text-8xl font-semibold tracking-tight text-ink tabular-nums">{count}</span>
      <div className="grid grid-cols-2 gap-2">
        <button type="button" className={ui.primary} onClick={() => void toggleMini().catch((reason: Error) => toast.error(reason.message))}>{t("Small window")}</button>
        <button type="button" className={ui.ghost} onClick={() => setCount(0)}>{t("Back to zero")}</button>
      </div>
    </div>
  );
}
```

**`src/register.ts`**

```ts
import manifest from "../manifest.json";
import { closeMini } from "./mini";
import { MiniWindow } from "./MiniWindow";

export { manifest };
export { default as View } from "./CounterView";
export const windows = { mini: MiniWindow };

export function disposeBackground() {
  void closeMini().catch(() => {});
}
```

## Other programs

A friendly face for a command line program the person already has. Check for it, show what happens live, let them stop. Permissions `process` and, for the file dialog's results, `fs:any` only if you read the files yourself.

**`src/api.ts`**

```ts
import { invoke } from "@tauri-apps/api/core";

interface Result {
  code: number;
  stdout: string;
  stderr: string;
}

interface Poll {
  running: boolean;
  stdout: string;
  stderr: string;
  code: number | null;
}

const LOOK_MS = 150;

export async function versionOf(program: string): Promise<string | null> {
  try {
    const { code, stdout } = await invoke<Result>("host_run_process", { program, args: ["-version"] });
    return code === 0 ? (stdout.split("\n")[0] ?? "").trim() : null;
  } catch {
    return null;
  }
}

export async function runLive(program: string, args: string[], onText: (text: string) => void, signal: AbortSignal): Promise<number | null> {
  const id = await invoke<string>("host_process_start", { program, args });
  for (;;) {
    if (signal.aborted) {
      await invoke<void>("host_process_kill", { id }).catch(() => {});
      return null;
    }
    const poll = await invoke<Poll>("host_process_poll", { id });
    if (poll.stdout || poll.stderr) onText(poll.stdout + poll.stderr);
    if (!poll.running) return poll.code;
    await new Promise((resolve) => setTimeout(resolve, LOOK_MS));
  }
}
```

**`src/SoundView.tsx`**

```tsx
import { useEffect, useRef, useState } from "react";
import { toast } from "sonner";
import { open } from "@tauri-apps/plugin-dialog";
import { EmptyState, Loading, PageHeader, PlayIcon, haptic, ui } from "@hyxra/host";
import { runLive, versionOf } from "./api";
import { t } from "./i18n";

const LINES = 200;

export default function SoundView() {
  const [version, setVersion] = useState<string | null | undefined>(undefined);
  const [log, setLog] = useState<string[]>([]);
  const [busy, setBusy] = useState(false);
  const stop = useRef<AbortController | null>(null);

  useEffect(() => {
    void versionOf("ffmpeg").then(setVersion);
    return () => stop.current?.abort();
  }, []);

  const start = async () => {
    const video = await open({ multiple: false, filters: [{ name: t("Videos"), extensions: ["mp4", "mov", "mkv", "webm"] }] });
    if (typeof video !== "string") return;
    const target = video.replace(/\.[^.]+$/, ".mp3");
    stop.current = new AbortController();
    setLog([]);
    setBusy(true);
    try {
      const code = await runLive("ffmpeg", ["-n", "-i", video, "-vn", "-q:a", "2", target], (text) => setLog((lines) => [...lines, ...text.split(/[\r\n]+/).filter(Boolean)].slice(-LINES)), stop.current.signal);
      if (code === 0) haptic("success");
      else if (code !== null) toast.error(t("ffmpeg could not do it"), { description: t("The last lines say why. A file with that name may already exist.") });
    } catch (reason) {
      toast.error(String(reason));
    }
    setBusy(false);
  };

  if (!version) return <div className="flex h-full flex-col">{version === undefined ? <Loading label={t("Looking for ffmpeg")} /> : <EmptyState icon={PlayIcon} title={t("ffmpeg is missing")} body={t("Install it from ffmpeg.org, then open this page again.")} />}</div>;

  return (
    <div className="flex h-full min-h-0 flex-col">
      <PageHeader title={t("Sound from a video")} description={version} icon={PlayIcon} actions={busy ? <button type="button" className={ui.ghost} onClick={() => stop.current?.abort()}>{t("Stop")}</button> : <button type="button" className={ui.primary} onClick={() => void start()}>{t("Choose a video")}</button>} />
      <pre dir="ltr" className="min-h-0 flex-1 overflow-auto bg-editor px-5 py-4 font-mono text-[12px] leading-relaxed whitespace-pre-wrap text-muted">{log.join("\n")}</pre>
    </div>
  );
}
```

Give files to a program as separate arguments, never overwrite silently (`-n` here), and name the file that came out.

## Native backend

For what JavaScript cannot do well: walking through thousands of files, databases, hardware. Made with `--backend`, which sets the permission `native` and shows a complete round trip in `src/tools/EchoTool.tsx`. This one finds files that exist twice.

**`backend/src/main.rs`**: keep `Request`, `respond` and `main` from the template, replace `echo` and `dispatch`:

```rust
use std::collections::HashMap;
use std::fs;
use std::hash::{DefaultHasher, Hasher};
use std::path::{Path, PathBuf};

const MOST_FILES: usize = 200_000;

fn walk(folder: &Path, found: &mut Vec<(u64, PathBuf)>) {
    let Ok(entries) = fs::read_dir(folder) else { return };
    for entry in entries.flatten() {
        let Ok(kind) = entry.file_type() else { continue };
        if found.len() >= MOST_FILES {
            return;
        }
        if kind.is_dir() {
            walk(&entry.path(), found);
        } else if kind.is_file() {
            let size = entry.metadata().map(|data| data.len()).unwrap_or(0);
            if size > 0 {
                found.push((size, entry.path()));
            }
        }
    }
}

fn fingerprint(path: &Path) -> Option<u64> {
    let mut file = fs::File::open(path).ok()?;
    let mut hasher = DefaultHasher::new();
    let mut buffer = vec![0u8; 1 << 20];
    loop {
        let read = file.read(&mut buffer).ok()?;
        if read == 0 {
            return Some(hasher.finish());
        }
        hasher.write(&buffer[..read]);
    }
}

fn twins(params: &Value) -> Result<Value, String> {
    let folder = params.get("folder").and_then(Value::as_str).ok_or("Choose a folder first.")?;
    let mut files = Vec::new();
    walk(Path::new(folder), &mut files);
    let mut sizes: HashMap<u64, Vec<PathBuf>> = HashMap::new();
    for (size, path) in files {
        sizes.entry(size).or_default().push(path);
    }
    let mut same: HashMap<(u64, u64), Vec<String>> = HashMap::new();
    for (size, paths) in sizes.into_iter().filter(|(_, paths)| paths.len() > 1) {
        for path in paths {
            if let Some(print) = fingerprint(&path) {
                same.entry((size, print)).or_default().push(path.to_string_lossy().into_owned());
            }
        }
    }
    let mut groups: Vec<Value> = same.into_iter().filter(|(_, paths)| paths.len() > 1).map(|((size, _), paths)| json!({ "size": size, "paths": paths })).collect();
    groups.sort_by_key(|group| std::cmp::Reverse(group["size"].as_u64()));
    Ok(json!(groups))
}

fn dispatch(request: &Request) -> Result<Value, String> {
    match request.method.as_str() {
        "twins" => twins(&request.params),
        other => Err(format!("Unknown method \"{other}\".")),
    }
}
```

In `src/api.ts`: `export const findTwins = (folder: string) => backend<{ size: number; paths: string[] }[]>("twins", { folder });`

Work longer than 60 seconds is cut off: split it (one folder per call) and show progress in between. Before anything is deleted, show the list and ask.

## Media

What is playing on the computer, with controls. Permission `media`, `platforms` without phones.

**`src/api.ts`**

```ts
import { invoke } from "@tauri-apps/api/core";
import { listen } from "@tauri-apps/api/event";

export interface Song {
  hasMedia: boolean;
  title: string;
  artist: string;
  artDataUrl: string | null;
  isPlaying: boolean;
  positionMs: number;
  durationMs: number;
}

export function followSong(onSong: (song: Song | null) => void): () => void {
  let gone = false;
  const look = async () => {
    const song = await invoke<Song | null>("host_media_get_now_playing").catch(() => null);
    if (!gone) onSong(song?.hasMedia ? song : null);
  };
  const listening = listen("hyxra://media/now-playing", () => void look());
  void invoke("host_media_start", { levels: false }).catch(() => {});
  void look();
  return () => {
    gone = true;
    void listening.then((unlisten) => unlisten());
  };
}

export const control = (action: "playpause" | "next" | "prev") => invoke<void>("host_media_control", { action }).catch(() => {});
```

**`src/SongView.tsx`**

```tsx
import { useEffect, useState } from "react";
import { EmptyState, PlayIcon, ui } from "@hyxra/host";
import { control, followSong, type Song } from "./api";
import { t } from "./i18n";

export default function SongView({ active = true }: { active?: boolean }) {
  const [song, setSong] = useState<Song | null>(null);
  useEffect(() => (active ? followSong(setSong) : undefined), [active]);
  if (!song) return <div className="flex h-full flex-col"><EmptyState icon={PlayIcon} title={t("It is quiet")} body={t("Start a song in any app and it appears here.")} /></div>;

  return (
    <div className="flex h-full flex-col items-center justify-center gap-6 px-6">
      {song.artDataUrl && <img key={song.title} src={song.artDataUrl} alt="" className="hx-pop aspect-square w-full max-w-72 rounded-md object-cover" />}
      <div className="w-full min-w-0 text-center">
        <p dir="auto" className="truncate text-2xl font-semibold text-ink">{song.title}</p>
        <p dir="auto" className="truncate text-[13px] text-muted">{song.artist}</p>
      </div>
      <div className="grid grid-cols-3 gap-2">
        <button type="button" className={ui.ghost} onClick={() => void control("prev")}>{t("Back")}</button>
        <button type="button" className={ui.primary} onClick={() => void control("playpause")}>{song.isPlaying ? t("Pause") : t("Play")}</button>
        <button type="button" className={ui.ghost} onClick={() => void control("next")}>{t("Next")}</button>
      </div>
    </div>
  );
}
```

Hynamic, another plugin, uses the same listener: do not call `host_media_stop` when your view is only hidden.

## Mixing them

Most good plugins are two recipes and one own idea: a list with a background reminder, a canvas that listens to the music, live data in a small window. Build the first recipe until it works, then add the second. Every permission has to earn its place in the list people see.
