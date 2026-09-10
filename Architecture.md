# Architecture

The project is a collection of portable agent workflows, packaged once for two clients.
There is no application server, generated game database, or required editor extension.

```text
paradox-ai-modding/
  .agents/plugins/marketplace.json       Codex catalog
  .claude-plugin/marketplace.json        Claude Code catalog
  .github/workflows/checks.yml           Offline CI
  .github/dependabot.yaml                Actions dependency updates
  plugins/paradox-ai-modding/
    .codex-plugin/plugin.json            Codex manifest
    .claude-plugin/plugin.json           Claude Code manifest
    LICENSE
    skills/
      ck3-modding/                      Scripting router + shared references
      ck3-gui/                          Interface workflow
      ck3-playtest/                     Runtime workflow
      vic3-modding/                     Victoria 3 workflow + lookup helper
  templates/<game>/                     Mod-project instructions
  tests/                               Offline fixtures and checks
  guides/                              Links to this wiki
```

## Put information in the right place

| Layer | Owns | Example |
|---|---|---|
| `SKILL.md` | Task trigger, procedure, source rules, reference routing | When to use CK3 GUI workflow |
| `references/` | Reusable game-specific mechanics and evidence | GUI bindings, localization, overrides |
| `scripts/` | Deterministic local lookup or inspection | Victoria 3 dump parser |
| `templates/<game>/` | Starting structure for mod-project facts | Paths, prefix, game build |
| Actual mod project | Concrete settings, content, permissions, playtest scenarios | A particular save and checklist |
| Wiki | Human onboarding and contributor procedures | Installation, adding a game |

Maintain skills under `plugins/paradox-ai-modding/skills/`. Installed plugin caches and copied
skills are downstream deployments. Fix reusable guidance here and update the installation;
keep personalized paths and project lore in the mod repository.

Both plugin manifests point at `./skills/`. Adding a directory there makes it part of the
shared package; there is no central game registry or runtime dispatcher to edit. Metadata and
human documentation still need to describe the new coverage accurately.

## Why these skill boundaries?

CK3 scripting features often cross events, decisions, traits, and localization, so those
systems stay references under one router. GUI authoring and sustained live testing have
distinct procedures and outcomes, so they have separate skills. The three share references
and must be installed together when using direct skills.

Victoria 3 has different metadata, folder names, vocabulary, and source precedence. Its skill
is independent. A new game's skill should establish its own evidence and workflow rather
than inherit CK3 assumptions. See [Adding a Game](Adding-a-Game).

## Evidence belongs to the installed build

Fresh generated dumps answer whether an identifier exists and what scopes it accepts. CK3's
installed `_*.info` files describe schemas. Victoria 3's shipped Markdown schemas are useful,
but live vanilla definitions take precedence where those docs disagree. Both games' working
examples matter more than a model's memory or an undated wiki claim.

The repository keeps lookup procedures and bounded examples instead of copied identifier
catalogs. Offline package checks prove files and links are coherent; they do not prove an
agent chose the right workflow or a game feature works.
