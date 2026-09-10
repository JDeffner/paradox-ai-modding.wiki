# Troubleshooting

## The skill is missing or the wrong one runs

Start a new session after installation or updates. Check the catalog name: Codex uses
`paradox-ai-modding@personal`; Claude Code uses `paradox-ai-modding@paradox-ai-modding`.
Confirm that direct installations contain `SKILL.md` in each skill directory, and install
all three CK3 directories together.

Look for old standalone copies alongside the plugin. Back up local additions outside skill
discovery directories and retain one active copy. State the game explicitly if a task could
match multiple games. For Claude project instructions, use a `CLAUDE.md` file importing
`@AGENTS.md`; do not assume every client automatically loads `AGENTS.md`.

## Paths do not resolve

Run the Victoria 3 helper's `stats` command or inspect the CK3 environment reference. Check
Steam's library list and the actual redirected Documents directory. The Victoria 3 game path
must contain a `common` directory; the docs path must contain an `effects.log` file.

An old `VIC3_GAME` or `VIC3_DOCS` override now fails deliberately. Correct or unset it rather
than silently using a different install. Give `--game` and `--docs` before the subcommand.
Use [Tools](Tools) for complete command examples.

## A lookup says an identifier is absent

Inspect warnings for missing dumps and compare dump timestamps with the last game patch.
Regenerate `script_docs` in the intended build, then retry the exact identifier or a substring
search. A suggestion is another real name to inspect, not an instruction to substitute it
without checking its meaning and scopes.

CK3 dumps are under logs; Victoria 3 vocabulary dumps are under docs. Both keep GUI data types
under `logs/data_types/` in the documented baseline. Confirm actual output on your install.

## The mod does nothing

1. Confirm the active playset, mod registration, and actual source path.
2. Check the correct game-specific metadata and exact folder spelling. CK3 uses
   `common/on_action`; Victoria 3 uses `common/on_actions`.
3. Inspect encoding, braces, parser errors, identifiers, scopes, and localization headers.
4. Run the game-specific validator and distinguish new diagnostics from existing ones.
5. Reload or restart as needed, reproduce through the normal entry point, and inspect fresh
   `error.log` and `database_conflicts.log`.

For UI failures, verify widget registration, data contexts, scope passing, visibility gates,
and the latest GUI warnings. A direct console effect does not prove a button binding works.
Use the game-specific skill's references instead of transferring assumptions between games.

## The validator or compatibility report disagrees with the game

Check validator/game-version compatibility and reproduce with the active playset. The
compatibility script reports potential collisions, including intentional overrides and
`replace_path` warnings, without deciding which merge strategy applies. A tiger pass does
not prove a screen rendered or a runtime branch executed.

Record source findings, static results, and runtime observations separately. If reporting a
bug, include the repository commit, operating system, game build, command, minimal fixture,
and expected versus actual result. Avoid full proprietary dumps and private saves.

Security-impacting bugs should use the
[private reporting route](https://github.com/JDeffner/paradox-ai-modding/blob/main/SECURITY.md).
