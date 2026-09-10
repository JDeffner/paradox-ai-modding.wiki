# Victoria 3 getting started

## Configure the project

[Install](Installation) the plugin or the independent `vic3-modding` skill. Copy
[templates/vic3/AGENTS.md](https://github.com/JDeffner/paradox-ai-modding/blob/main/templates/vic3/AGENTS.md)
into the mod project and fill in the paths, build, prefix, and dependencies. For Claude Code,
also copy [templates/vic3/CLAUDE.md](https://github.com/JDeffner/paradox-ai-modding/blob/main/templates/vic3/CLAUDE.md)
to import `AGENTS.md`.

| Placeholder | Resolve on your machine |
|---|---|
| `<game>` | Steam library's `steamapps/common/Victoria 3/game` |
| `<docs>` | User `Paradox Interactive/Victoria 3/docs` |
| `<logs>` | User `Paradox Interactive/Victoria 3/logs` |
| `<mods>` | User `Paradox Interactive/Victoria 3/mod` |
| `<tiger>` | Installed `vic3-tiger` executable |

`docs` and `logs` are separate directories. Windows Documents redirection and additional Steam
libraries are common, so inspect the resolved paths before using a dump.

## Generate the documentation

Add `-debug_mode` to the game's launch options. Load a test campaign, open the console, and run:

```text
script_docs
dump_data_types
```

`script_docs` writes six vocabulary files under `<docs>`. `dump_data_types` writes GUI bindings
under `<logs>/data_types/`. Run the helper from this repository's root:

```bash
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py stats
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py find add_modifier
```

`stats` reports paths, the build when available, entry counts, missing dumps, and ages. If
detection fails, give explicit paths before the subcommand:

```bash
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py --game "/path/to/Victoria 3/game" --docs "/path/to/Paradox Interactive/Victoria 3/docs" stats
```

Replace the example paths. `VIC3_GAME` and `VIC3_DOCS` provide persistent overrides. Invalid
explicit paths or environment overrides fail instead of silently selecting another install.
See [Tools](Tools) for all subcommands.

## Create and validate a mod

Victoria 3 identifies mods using `.metadata/metadata.json`, rather than CK3's descriptor format.
Create/register the mod through the launcher and use the
[setup reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/vic3-modding/references/setup.md)
for metadata and layout. Match the installed game's schema and encoding. The existing reference
baseline uses UTF-8 with BOM for script and localization; this is based on observed vanilla
files, not an experiment proving what the engine rejects.

Install [vic3-tiger](https://github.com/amtep/tiger/releases). It takes the mod directory:

```bash
vic3-tiger "/path/to/my_mod"
```

Use the [validation reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/vic3-modding/references/validation.md)
and the installed executable's `--help` for path overrides. Distinguish new diagnostics from
validator/game-version mismatches.

## First task and patch maintenance

> Add a production method to the wheat farm that exchanges construction goods for higher
> output, unlocked by a late-game technology. Use the installed production-method schema,
> verify modifier names, and include localization.

The agent should read a schema and vanilla example, check identifiers with `find`, add prefixed
files, run tiger, then verify the normal in-game entry point and fresh logs.

After each game patch, regenerate dumps, inspect `stats`, check for a compatible validator,
and retest affected features. A dump younger than 30 days can still be stale after a patch;
the helper's age warning is only a reminder. See [Troubleshooting](Troubleshooting).
