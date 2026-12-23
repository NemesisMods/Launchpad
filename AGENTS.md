# NemesisMods agent rules

These rules apply to coding agents in every NemesisMods repo. They match [CONTRIBUTING.md](CONTRIBUTING.md), which gives the reasons. [ARCHITECTURE.md](ARCHITECTURE.md) explains how the repos connect.

Pass these rules on to any subagent that writes code or docs.

## Which rules apply

- **Every repo:** [Everywhere](#everywhere).
- **ImperfectLab or NemesisModsCore** (package names `imperfectlab` and `nemesismods-core`): also [ImperfectLab and NemesisModsCore](#imperfectlab-and-nemesismodscore). Those two are held to a stricter standard.
- **TurlinEngine, LabBuilder, ArenaLab, Home:** Everywhere, plus that repo's README.

## Everywhere

### Never
- Never add game assets to a repo. This covers discs, extracted files, and anything converted from them (models, textures, sounds, animations, movies, executables, code generated from the game or a port). Assets from other games are banned too. Addresses, offsets, format notes and original patch code are fine.
- Never commit test fixtures made from game files or ripped models. Generate them in code instead, like `makeGlb()` in ImperfectLab's `tests/helpers.ts`.
- Never commit, push, tag, publish to npm or deploy unless the human asks. Merging to `main` deploys LabBuilder and ArenaLab.
- Never commit a `file:` dependency. Use `npm link` for unpublished packages.
- Never upload players' files, add server-side processing of them, or send them, game files or anyone's personal details to an outside service.
- Never add inline `<script>` tags. A new outside origin needs a CSP entry in `public/_headers` and the owner's OK.

### Always
- Use American English in code, comments, docs, UI text and commits. Use British spelling only to match a name the game itself uses, like `GREY_SPRITE` for the game's `GE_PAR_FireSprite_grey`.
- Add tests for new functionality. Game-file tests skip without their environment variables (`IMPERFECTLAB_ISO`, `IMPERFECTLAB_XBOX`, `LABBUILDER_CHARACTER`), so write them anyway, and run them when the variables are set.
- Run `npm run lint && npm test && npm run build` before you call work done. TurlinEngine uses `npm run lint && npm run typecheck && npm test`.
- Make each commit one change, with a subject that says what changed. No unrelated edits, no "wip" commits left in a pull request.
- Keep diffs focused. Match the surrounding code style, and don't reformat or rename code you weren't asked to touch.
- Keep UI text short.
- Read game files only through the environment variables. Built test discs (`*.iso`, `*.ciso`) never go into git: delete them after testing.
- Report exactly what you ran and what you saw. Never claim an in-game result you didn't observe. Say what remains untested.
- When something can't be done, explain exactly why, with the evidence.
- Respect the license: every repo is open source, preferably MIT, with a `LICENSE` file.

## ImperfectLab and NemesisModsCore

- **Comments:** at most one short line, and only what the code can't say (game addresses, event codes, format facts). Never narrate the code. Never wrap a sentence across lines.
- **Dependencies:** ask before adding one.

### ImperfectLab only

- **Commit subjects are the release notes.** `buildInfo.ts` lists every commit subject from a merged pull request in the app.
  - Write one line with no body, usually under 50 characters, in sentence case with no period.
  - Use Add/Fix/Update/Remove for changes players see, and `Maintenance: ` for everything else.
  - Examples: `Add shot timing selector`, `Add fix for Doom lightning bolt shots`, `Maintenance: Update dependencies`.
  - Pull requests with sloppy or verbose commit messages are rejected.
- **GameCube first.**
  - Everything added must be patchable into the GameCube version. Working only for one modded character against unmodded ones is acceptable.
  - Xbox Recomp-only work goes in LabBuilder (`src/recomp/`) or TurlinEngine.
  - Adding Recomp code to ImperfectLab (as with `src/core/xbox/`) is the maintainer's call, case by case. Propose it; don't default to it.
- **One way to do each thing.** Don't add a feature for what a character can already do. For example, no "mute this sound" option: replace the sound with a silent file.
- **Docs ship with the code.** Update them in the same commit, briefly.
  - `docs/FORMAT.md` covers only the `.imperfect` file format: keys, members, rules.
  - `docs/LIMITATIONS.md` covers only real game limits: what can't be done, why, and how it was tested.
- **Don't change what existing characters build.**
  - New behavior is opt-in, through a new optional manifest key.
  - `tests/golden.test.ts` pins GameCube output byte for byte. Never run `vitest -u` to make it pass. If the output must change, stop and tell the human.
- **Respect the boundaries** (ESLint enforces them):
  - `src/core` has no DOM, React, browser globals, bundler `?` queries or `import.meta`.
  - Browser-only helpers go in `src/web`.
  - `src/io` and `src/web` never import `src/ui` or `src/worker`.

### NemesisModsCore only

- Any change to what `@nemesismods/workspace` stores raises `SCHEMA_VERSION` and the package's minor version.

## Where changes go

| Change | Where |
|---|---|
| Reading or writing game or character data | ImperfectLab `src/core` |
| Xbox file formats that more than one tool needs | ImperfectLab `src/core/xbox` (ask first) |
| Anything specific to 15Cyber's port | LabBuilder `src/recomp` |
| The mod loader and its installer | TurlinEngine `engine/`, `installer/` |
| The site shell, routing, shared browser storage | NemesisModsCore `site/`, `workspace/` |
| Rules that apply to every repo | Launchpad |

## Naming

- `recomp` means 15Cyber's port specifically, `xbox` means Xbox format code shared by tools, and `decomp` is reserved for a future Xbox decomp target.
- In the UI, the port is called "Xbox Recomp (15Cyber)".

## Changes that cross repos

- **New core API for LabBuilder or TurlinEngine:** open an ImperfectLab pull request first. Only EsotericEngineer publishes `@nemesismods/imperfectlab-core`. Consumers then raise their `^1.N.0` range.
- **Turlin engine version:** when it changes, update LabBuilder's `ENGINE_VERSION` (`src/recomp/install.ts`) in the same release cycle.
- **Turlin install steps:** when they change, update LabBuilder's `src/ui/TurlinGuide.tsx` to match TurlinEngine's `release/README.txt`.
- **New `main.dol` feature in ImperfectLab:** add it to `dolFeatures()`, so LabBuilder can list it as left out until Turlin supports it.
