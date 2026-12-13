# Launchpad

Start here to contribute to NemesisMods.

NemesisMods makes open-source tools for modding *Marvel Nemesis: Rise of the Imperfects*. They run together at [nemesismods.com](https://nemesismods.com). This repo holds the rules that apply to every NemesisMods project, plus a map of how the projects fit together.

| File | What it's for |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | The rules for everyone who contributes, and why they exist |
| [AGENTS.md](AGENTS.md) | The same rules, written as instructions for coding agents |
| [ARCHITECTURE.md](ARCHITECTURE.md) | How the site, the tools and the shared packages connect |
| [CLAUDE.md](CLAUDE.md) | Loads AGENTS.md in Claude Code |
| [LICENSE](LICENSE) | MIT |

## The projects

| Repo | What it is | Owner (merges) | Runs at |
|---|---|---|---|
| [ImperfectLab](https://github.com/Esoteric-Engineer/ImperfectLab) | The character editor and GameCube patcher. Publishes `@nemesismods/imperfectlab-core`. | EsotericEngineer | [nemesismods.com/lab](https://nemesismods.com/#lab) |
| [NemesisModsCore](https://github.com/NemesisMods/NemesisModsCore) | The site shell and router, plus `@nemesismods/workspace` (storage the tools share in the browser) | EsotericEngineer | [nemesismods.com](https://nemesismods.com) |
| [Home](https://github.com/NemesisMods/Home) | The home page | EsotericEngineer | [nemesismods.com](https://nemesismods.com) |
| [LabBuilder](https://github.com/NemesisMods/LabBuilder) | Builds ImperfectLab characters into Xbox Recomp (15Cyber) | sXe_Wolverine | [nemesismods.com/builder](https://nemesismods.com/#builder) |
| [ArenaLab](https://github.com/NemesisMods/ArenaLab) | The arena list, and later arena building | sXe_Wolverine | [nemesismods.com/arena](https://nemesismods.com/#arena) |
| [TurlinEngine](https://github.com/NemesisMods/TurlinEngine) | The mod loader for Xbox Recomp (15Cyber) | sXe_Wolverine | [GitHub Releases](https://github.com/NemesisMods/TurlinEngine/releases) |
| [Launchpad](https://github.com/NemesisMods/Launchpad) | This repo | EsotericEngineer | |
| [.github](https://github.com/NemesisMods/.github) | GitHub's defaults for the org's repos: the Contributing link, the pull request template, the org page | EsotericEngineer | |

Every repo takes pull requests. ImperfectLab and NemesisModsCore have the strictest review, because the other tools are built on them: see [CONTRIBUTING.md](CONTRIBUTING.md).

Related projects outside NemesisMods:
- [mnroi](https://github.com/Esoteric-Engineer/mnroi): the decompilation of the GameCube version. Most of what the tools know about the game comes from it.
- [marvel-nemesis-recomp](https://github.com/15Cyber/marvel-nemesis-recomp): 15Cyber's Windows port of the Xbox version, which LabBuilder and TurlinEngine target.

## Working on the whole site

NemesisModsCore can run every tool together on one local origin, as in production (`cd site && npm run dev:suite`, then open http://localhost:5180). By default it expects this layout:

```
<any folder>/
├── ImperfectLab/
└── NemesisModTools/
    ├── NemesisModsCore/
    ├── NemesisMods-Home/
    ├── LabBuilder/
    ├── ArenaLab/
    ├── TurlinEngine/
    └── Launchpad/
```

Set `LAB_DIR`, `HOME_DIR`, `BUILDER_DIR` or `ARENA_DIR` to use other paths.

## Using an agent

The rules are in [AGENTS.md](AGENTS.md). Make sure your agent reads it in every NemesisMods repo you work in, not just this one.

For Claude Code, add an import line to the `CLAUDE.md` it reads for that repo, with the path to your copy of Launchpad. For example:

```
@../Launchpad/AGENTS.md
```

## License

MIT. Every NemesisMods project is open source, preferably under MIT.

This is a fan project, not affiliated with or endorsed by Marvel, Electronic Arts or Nintendo.
