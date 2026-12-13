# How NemesisMods fits together

This page covers how the site, the tools and the shared packages connect. The rules for working on them are in [CONTRIBUTING.md](CONTRIBUTING.md).

## The site

```
nemesismods.com ──► NemesisModsCore site Worker (the shell and its router)
                     ├─ /home/    ──► Home
                     ├─ /lab/     ──► ImperfectLab
                     ├─ /builder/ ──► LabBuilder
                     └─ /arena/   ──► ArenaLab

TurlinEngine ──► GitHub Releases (a zip players install into the port)
```

- **The shell.** NemesisModsCore's `site/` serves the tab bar at `/`. It shows each tool in a same-origin iframe, so a tool keeps its state while you switch tabs, and the open tab goes in the URL hash (`#builder`).
- **Separate deploys.** Each tool is its own Cloudflare Worker, so one can ship without touching the others. The site Worker reaches them through service bindings, and the routing is a pure function in `site/src/router.ts`. A path without the trailing slash, such as `/lab`, redirects (308) to `/lab/`.
- **What every tool must keep so the shell can frame it:**
  - relative asset paths (`base: './'` in its Vite config);
  - `frame-ancestors 'self'` and `X-Frame-Options: SAMEORIGIN` in `public/_headers`, inside a strict Content Security Policy with no inline scripts.
- **Themes.** The shell, LabBuilder and ArenaLab follow the theme picked in ImperfectLab, through a `public/theme-init.js` in each.

## Shared packages

```
@nemesismods/workspace          ◄── ImperfectLab, LabBuilder, ArenaLab
@nemesismods/imperfectlab-core  ◄── LabBuilder, TurlinEngine
```

Dependencies only go one way: the packages never know about the apps, and nothing depends on LabBuilder, ArenaLab or TurlinEngine.

### `@nemesismods/imperfectlab-core`

The Lab's own pipeline, built from ImperfectLab's `src/core` and `src/web`.
- `npm run build:core` builds it into `dist-core/`.
- Import paths mirror `src/core`, for example `@nemesismods/imperfectlab-core/build/batch` or `/xbox/shpx`, plus `/web` for the browser-only helpers.
- Consumers need `moduleResolution: "bundler"`.
- The version is `1.<N>.0`, where N is the number of first-parent commits on ImperfectLab's `main`: the same number as the Lab's own version. It only goes up, and is published from `main` only.
- TurlinEngine bundles it into its installer's `menus.cjs`, so players need only Node.js.

### `@nemesismods/workspace`

Browser storage shared by the tools, built from NemesisModsCore's `workspace/`.
- It's an IndexedDB database named `nemesismods`, holding:
  - **lists:** `lab-characters` (ImperfectLab's Multi-Character Patch list), `builder-characters` and `arenas`;
  - **file handles:** `gamecube-disc` and `recomp-port`.
- `subscribe()` uses a `BroadcastChannel`, so other tabs and iframes see changes as they happen.
- A stored `SCHEMA_VERSION` newer than the code knows throws an error instead of being misread. Changing what's stored means raising it, plus a minor version of the package, and then updating every tool together.

## Build targets

ImperfectLab's pipeline builds a character for a `BuildTarget` (`src/core/build/target.ts`).
- The target is always passed in explicitly, as the last argument, and defaults to `GAMECUBE`. Nothing is set globally, so two builds can't affect each other.
- `GAMECUBE` patches `main.dol`.
- LabBuilder's `RECOMP` (`src/recomp/target.ts`) doesn't patch `main.dol`. The build returns the tables instead, and LabBuilder turns them into files for TurlinEngine.

For Xbox Recomp (15Cyber), a character goes:
1. from the player's GameCube disc, through the core build with `RECOMP`;
2. into the Xbox formats (core `xbox/`);
3. into self-contained pieces in the port's `mods/characters` (LabBuilder);
4. into the game, joined by TurlinEngine at every start.

`dolFeatures()` (`src/core/build/features.ts`) lists the `main.dol` features a character needs. LabBuilder compares that list with `SUPPORTED`, the features TurlinEngine provides.
- Missing features are shown under the character as "Left out (not on Xbox Recomp yet)".
- Supported features that behave differently on the port are shown as "On Xbox Recomp: …" (`limits()`).

## Code boundaries in ImperfectLab

ESLint enforces these:
- **`src/core`** reads and writes game and character data. It has no DOM, React, browser globals, bundler `?` queries or `import.meta`. That's what lets it publish as a plain package and run under Node in TurlinEngine's installer.
- **`src/web`** holds browser-only helpers for worker code: disc and image reading.
- **`src/io`** holds file pickers, downloads and storage. It and `src/web` never import `src/ui` or `src/worker`.
- **`src/worker`** holds the opened disc and runs the core; **`src/ui`** is the React app.

## Tests

CI runs on every pull request:

| Repo | Checks |
|---|---|
| ImperfectLab, LabBuilder, ArenaLab | `npm test` |
| TurlinEngine | lint, typecheck, test |
| NemesisModsCore | lint, build, test |

CI has no game files, so tests that need them skip themselves there. Run them locally with your own copy:

| Variable | Points at | Used in |
|---|---|---|
| `IMPERFECTLAB_ISO` | An unmodified GameCube disc (USA, `GVLE69`) as `.iso`, `.gcm` or `.ciso` | ImperfectLab, LabBuilder |
| `IMPERFECTLAB_XBOX` | The Xbox image of 15Cyber's port (its `assets/*.iso`) | ImperfectLab, LabBuilder, TurlinEngine (builds the menus from the disc) |
| `LABBUILDER_CHARACTER` | A `.imperfect` file | LabBuilder |

ImperfectLab's `tests/golden.test.ts` keeps GameCube output identical, byte for byte. A failure there means a change altered what existing characters build.

## Local development

`cd NemesisModsCore/site && npm run dev:suite` runs every tool on one origin, as in production. The shell is on 5180 and the tools on 5181 to 5184. Each tool gets `SUITE_BASE=/<app>/`. The folder layout it expects is in the [README](README.md#working-on-the-whole-site).

Each tool also runs on its own with `npm run dev`.

## Releases

| What | How |
|---|---|
| LabBuilder, ArenaLab | Merging to `main` deploys them (Cloudflare Workers Builds) |
| ImperfectLab, NemesisModsCore, Home | The maintainer merges and deploys |
| `@nemesismods/imperfectlab-core`, `@nemesismods/workspace` | Published by the maintainer only, from `main` |
| TurlinEngine | Pushing a `v<version>` tag makes CI test, pack and attach `TurlinEngine_V<version>.zip` to a GitHub Release |

Releasing TurlinEngine:
1. Bump `version` in `package.json`. When the engine itself changes, also bump the `roster extension v<N>` log line in `engine/roster_ext.cpp`.
2. Push the `v<version>` tag.
3. If the engine number changed, update LabBuilder's `ENGINE_VERSION` (`src/recomp/install.ts`). LabBuilder refuses engines older than that, so release TurlinEngine first.
4. If the install steps changed, update LabBuilder's `src/ui/TurlinGuide.tsx` to match `release/README.txt`.
