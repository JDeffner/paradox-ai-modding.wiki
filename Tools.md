# Tools

Run examples from the repository root, or replace the script path with the absolute installed
skill path. Paths containing spaces must be quoted. These helpers inspect local files; they
do not launch the game or regenerate documentation.

## Victoria 3 documentation lookup

```bash
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py stats
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py find add_modifier
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py find -s power_bloc
python plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py folders buildings
```

| Command | Meaning and exit status |
|---|---|
| `stats` | Paths, detected build, schema counts, dump ages/counts. Returns 1 when no docs resolve; inspect output for other missing data. |
| `find NAME` | Exact lookup across six dumps; 0 for a match, 1 if absent from available dumps. Typos may get suggestions. |
| `find -s TEXT` | Case-insensitive substring listing; returns 0 even for an empty search result. |
| `folders [TEXT]` | Lists `common/` folders and actual nested schema paths; 1 if the filter matches none. |

Invalid CLI syntax returns argparse's error status. Invalid path overrides return nonzero.
`find` needs docs; `folders` needs the game directory. `stats` can report partial availability.
Missing or stale dumps limit what a negative lookup proves.

Path priority is explicit `--game`/`--docs`, then `VIC3_GAME`/`VIC3_DOCS`, then discovery. Place
flags before the subcommand. An invalid override stops instead of selecting a different build.
Steam detection reads Windows registry install paths and `libraryfolders.vdf`, with common
Linux and macOS Steam roots as fallbacks. Documents discovery follows the Windows registry
redirect and tries common user directories. Unusual layouts can use explicit overrides.

The parser handles heading, block, and delimiter-driven formats, including modifier icon
tokens. Potential dynamic modifiers are labeled: their vocabulary entry does not establish
that the content they depend on exists. Regenerate dumps after patches and verify source
timestamps before relying on them.

## CK3 mod compatibility

In Bash or Git Bash:

```bash
bash plugins/paradox-ai-modding/skills/ck3-modding/scripts/check_compat.sh "/path/to/mod_a" "/path/to/mod_b"
```

On Windows PowerShell, invoke Git Bash explicitly if `bash` would select WSL:

```powershell
& "C:/Program Files/Git/bin/bash.exe" plugins/paradox-ai-modding/skills/ck3-modding/scripts/check_compat.sh "C:/mods/mod_a" "C:/mods/mod_b"
```

The report covers:

- Same relative file paths, excluding root `descriptor.mod`, root `thumbnail.png`, and Git metadata.
- Shared top-level keys across `.txt` files in each `common/<database>/` tree, even when the
  filenames or nested folders differ. BOMs, indentation, comments, and quoted braces are handled.
- Shared localization keys within the same language, including different filenames. Language
  comes from the YAML header, so independent translations are not collisions.
- Deduplicated `replace_path` warnings from all `.mod` files at each supplied mod root.

Exit 0 means no issues detected by these checks; 1 means potential conflicts or warnings;
2 means invalid arguments or paths. `--help` displays usage. A launcher descriptor outside
the supplied mod directory is not scanned.

This is a lightweight scanner, not a full Jomini parser. It does not model every database's
merge behavior, dependencies, load order, scripted runtime interactions, quoted identifiers,
or every script system outside `common/`. Duplicate keys may be intentional. Validate findings
against the source and the running playset before changing a mod.

## Static game validators

Install the relevant executable from [tiger](https://github.com/amtep/tiger/releases) and
consult its `--help`. CK3 typically validates via a `.mod` descriptor; Victoria 3 takes a mod
directory. Project configuration and validator versions affect invocation and diagnostics.

See [CK3 validation](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/validation.md)
or [Victoria 3 validation](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/vic3-modding/references/validation.md).
Do not assume tiger supports a game when adding a new skill.

The optional [Paradox Toolkit](https://github.com/JDeffner/paradox-modding-toolkit) is an editor
and language-server companion. It is not the maintained source for these skills.
