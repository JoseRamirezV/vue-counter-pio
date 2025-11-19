**Project Overview**

- **Name:** Vue 3 + TypeScript counter example (Vite)
- **Purpose:** Minimal example demonstrating a Pinia-backed counter and how to structure simple components in a Vue 3 + TypeScript + Vite project. The UI exposes increment, decrement and reset controls and shows both the raw and doubled count values.

**Quick Start**

- **Install dependencies:**

```batch
npm install
```

- **Run dev server:**

```batch
npm run dev
```

- Open the app in your browser (usually http://localhost:5173).

**What’s included (important files)**

- `src/main.ts`: app bootstrap. Pinia is registered here (`app.use(createPinia())`) and the router is applied.
- `src/App.vue`: root component which imports and renders the counter components.
- `src/stores/counter.ts`: the Pinia store that holds the counter state and actions (see API below).
- `src/components/CounterDisplay.vue`: reads the store and displays `count` and `doubleCount`.
- `src/components/CounterControls.vue`: buttons to `increment`, `decrement`, and `reset` the store value.

**Pinia store API (`src/stores/counter.ts`)**

- `count` (ref<number>) — current counter value.
- `doubleCount` (computed<number>) — derived value: `count * 2`.
- `increment()` — increments `count` by 1.
- `decrement()` — decrements `count` by 1.
- `reset()` — sets `count` to `0`.
- `set(value: number)` — set `count` to an arbitrary number.

Usage notes: components import the store via `useCounterStore()` and call its methods or read `count` and `doubleCount` directly.

**Component responsibilities**

- `CounterDisplay.vue`: display-only — shows the current `count` and the `doubleCount`.
- `CounterControls.vue`: user actions — calls `increment`, `decrement`, and `reset` on the store.

**Development Notes**

- This project uses Vite for fast development with Vue 3 + TypeScript.
- No persistence is implemented by default; to persist the counter between reloads, consider adding a small plugin that syncs `count` to `localStorage`.
- To add tests, you can integrate Vitest and write unit tests for the store and components.

**Troubleshooting**

- If Pinia is not working, confirm `src/main.ts` contains `app.use(createPinia())` and the app is mounting the correct root component.
- If the app doesn’t start, run `npm install` then `npm run dev` and check the terminal output for errors.

**Potential next steps**

- Add persistence (localStorage) for `count`.
- Add keyboard shortcuts for increment/decrement.
- Add unit tests for the Pinia store.
- Add more example components (e.g., step-size input, history list).