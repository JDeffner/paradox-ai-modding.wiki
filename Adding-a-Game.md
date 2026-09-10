# Adding another Paradox game

Add a game-specific skill to the existing plugin, backed by that game's installed files and
a small verified workflow. The package already distributes every skill under `./skills/`;
there is no game registry, server, or build step to extend.

This guide applies to possible additions such as Stellaris, Hearts of Iron IV, or Europa
Universalis. It does not assert their folder layouts, console commands, or validator support.
Discover those from the target game rather than copying CK3 or Victoria 3 facts.

## 1. Establish evidence and a bounded first release

Choose one concrete feature you can implement and test, such as a small event with a normal
entry point and localization. Record the exact build, verification date, DLC/dependencies,
platform, and the paths that support each technical claim.

Before writing reusable instructions, answer these questions from the install:

| Area | Evidence to collect |
|---|---|
| Environment | Game data root, user data, logs, mod directory, extra Steam libraries |
| Packaging | Launcher-generated mod metadata and a working registered mod |
| Schemas | Shipped schema/help files, if any, and working vanilla definitions |
| Vocabulary | Supported way to obtain current effects/triggers/scopes, if available |
| Encoding | Byte inspection of representative script and localization files |
| Overrides | Verified rules for each database you intend to modify |
| Validation | A validator that actually supports the game/build, or explicit fallback checks |
| Runtime | How to load/reload changes, reach the feature, and capture fresh errors |

Do not claim an encoding is required merely because vanilla uses it. Separate observed
conventions from controlled engine tests. If a system is not verified, mark it unsupported
or incomplete rather than inventing a recipe.

## 2. Add the files

Use a short stable slug, shown here as `<slug>`. Start with:

```text
plugins/paradox-ai-modding/skills/<slug>-modding/
  SKILL.md
  references/
    environment.md
    setup.md
    scripting.md
    localization.md
    validation.md
  scripts/                      Only if a repeatable helper is needed
templates/<slug>/
  AGENTS.md
  CLAUDE.md                     Imports @AGENTS.md for Claude Code
```

This is a suggested structure, not a requirement to create empty files. Start with the
references your verified workflow needs. Do not copy every CK3 recipe or create a new plugin
for each game. Split GUI or playtesting into another skill only when it has a distinct
trigger, procedure, and result.

## 3. Write a precise skill router

Replace every placeholder in this starter before committing:

```markdown
---
name: <slug>-modding
description: Create, change, and debug <Full Game Name> mods. Use for <verified systems and game-specific file context>. Does not cover other Paradox games.
---

# <Full Game Name> Modding

## Establish the environment

Read the mod project's instructions and confirmed paths. Resolve missing locations
using references/environment.md. Confirm the installed build and source freshness.
Treat installed game files and subscribed mods as read-only reference material.

## Author and validate

1. Identify the actual entry point and affected state.
2. Read the relevant installed documentation and a working vanilla example.
3. Implement the requested behavior using verified names, paths, and encoding.
4. Add localization and cover eligibility, failure, and relevant AI paths.
5. Run the verified static checks for this game and report their limits.
6. Exercise the normal runtime entry point and inspect fresh logs.

## References

Route each supported task to its actual reference file here.
```

Keep `SKILL.md` under 500 lines and link to depth in `references/`. The description should
identify the target game and avoid claiming generic "Paradox modding." Review neighboring
skills for overlapping descriptions when introducing a new trigger.

Use portable placeholders and explain how to resolve them. Commands should work from the
loaded skill location, with quoted paths and no client-specific variable assumed by another
client. Local paths, project lore, save names, and tool permissions belong in the mod project.

## 4. Add tools only when they solve a repeatable problem

A lookup helper is useful if generated docs have several grammars or need reliable indexing.
Read files locally, accept explicit path overrides, fail clearly for invalid overrides, and
distinguish missing data from an unknown identifier. Avoid downloaded identifier catalogs
that become stale after a patch.

Use Python's standard library where practical. For every parser or resolver behavior, add
small representative fixtures and regression tests under `tests/`. Keep fixtures minimal,
record format provenance, and do not commit full game data, saves, or proprietary dumps.
The existing `vic3_docs.py` is an example of an approach, not a parser to relabel blindly.

If introducing third-party dependencies, declare and pin them appropriately, document their
installation, and extend `.github/dependabot.yaml` for the new ecosystem. A Markdown-only
skill needs no invented package manifest.

## 5. Connect packaging, templates, and documentation

Update these existing files as appropriate:

- `plugins/paradox-ai-modding/.codex-plugin/plugin.json`: description and relevant interface
  text/prompts so the new game is discoverable.
- `plugins/paradox-ai-modding/.claude-plugin/plugin.json`: matching description and release version.
- `.agents/plugins/marketplace.json` and `.claude-plugin/marketplace.json`: any text describing
  game coverage. Keep source paths pointing at the existing plugin.
- `README.md`: one skill-table row and a link to the new wiki setup page.
- `templates/<slug>/AGENTS.md`: project facts and paths for the target game. Add a `CLAUDE.md`
  containing `@AGENTS.md` when supporting Claude Code.
- This wiki: a game setup page, Home coverage, sidebar navigation, and any tool instructions.
- `.github/workflows/checks.yml`: commands for new helper languages or checks not already discovered.

Both manifests currently use `"skills": "./skills/"`; no per-skill enumeration is needed.
Keep the two release versions aligned and retain the bundled license. Main-repo Python tests
are discovered automatically from `tests/test_*.py`; shell suites need a CI invocation.

## 6. Validate the complete addition

Run the [offline checks and client validators](Maintenance). Then test fresh sessions in each
client you claim to support:

| Request | Expected behavior |
|---|---|
| Implement the new game's sample feature | Loads its skill, opens local evidence, validates changes |
| Look up an intentionally nonexistent identifier | Reports absence or missing evidence without inventing a name |
| Diagnose a wrong source path | Gives a clear error and does not silently use another build |
| Ask for a CK3 feature | Still uses CK3 guidance |
| Ask for a Victoria 3 feature | Still uses Victoria 3 guidance |

Finally load the sample mod in the target game, use its normal entry point, verify visible
localization and outcomes, and inspect fresh logs. Check at least one blocked or failure path.
If you cannot perform that runtime test, label the addition experimental and state exactly
what remains unverified. A manifest or unit-test pass is not game support evidence.

## 7. Submit a reviewable change

Explain the supported first workflow, source build/date, file-path evidence, changed package
metadata, tests run, and open limits. Follow the repository's
[contribution rules](https://github.com/JDeffner/paradox-ai-modding/blob/main/CONTRIBUTING.md).
Publish the matching wiki page when the source change lands, using the separate wiki Git
repository described in [Maintenance](Maintenance).

A useful request to an agent is:

> Add initial support for `<game>` using my installed build `<version>`. Start with
> `<one feature>`. Inspect local schemas and examples, establish paths and packaging, add a
> portable skill and project templates, test any helpers, and document the evidence and
> remaining limits. Follow the wiki's Adding a Game guide. Do not infer this game's rules
> from CK3 or Victoria 3.
