# Installation

## Requirements

Use Codex or Claude Code with local file and shell access, a local checkout of this repository,
and the game you intend to mod. Python 3.11 or newer is the tested baseline for the Victoria 3
helper; it needs no pip packages. The CK3 compatibility helper needs Bash, awk, grep, sed, and
standard Unix utilities, available through Git Bash on Windows. Game validation uses a
separately installed [tiger](https://github.com/amtep/tiger). Computer control is optional.

```bash
git clone https://github.com/JDeffner/paradox-ai-modding.git
cd paradox-ai-modding
```

All installation commands below run from this checkout. Install once per client using one
method. Preserve local additions before removing an old copy.

## Codex plugin

```bash
codex plugin marketplace add .
codex plugin add paradox-ai-modding@personal
```

The included `.agents/plugins/marketplace.json` names the catalog `personal`. Start a new thread
in your mod project after installation. Select the relevant plugin skill by name or describe
the task and game. If the CLI lacks `plugin`, check your client version and its supported
installation flow, or use direct skills below.

These commands are grounded in this repository's catalog and local `codex plugin --help`
(checked 2026-09-10). Client interfaces can change. The
[official plugin documentation](https://developers.openai.com/plugins) explains the packaging model.

## Claude Code plugin

```bash
claude plugin marketplace add .
claude plugin install paradox-ai-modding@paradox-ai-modding
```

The Claude marketplace is named `paradox-ai-modding`. Start a new session. Explicit skill
invocation uses the plugin namespace, for example `/paradox-ai-modding:ck3-gui`.

For development, launch from your mod project and point directly at the plugin source:

```bash
claude --plugin-dir /absolute/path/to/paradox-ai-modding/plugins/paradox-ai-modding
```

This loads the source without relying on the installed plugin cache. See
[Claude's plugin documentation](https://code.claude.com/docs/en/plugins) for client-specific behavior.

## Direct skills

Copy or link the directories inside `plugins/paradox-ai-modding/skills/` into your client's
skill discovery directory: `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code.
Keep the directory names intact. Install `ck3-modding`, `ck3-gui`, and `ck3-playtest` together
because they link to shared references. `vic3-modding` is independent.

For example, in a POSIX shell, after creating the destination directory:

```bash
mkdir -p ~/.agents/skills
ln -s /absolute/path/to/paradox-ai-modding/plugins/paradox-ai-modding/skills/vic3-modding ~/.agents/skills/vic3-modding
```

On Windows, directory copies work without symlink privileges. Do not nest the plugin root in
the discovery directory; the entries should be skill directories containing `SKILL.md`.
Restart the session after changing installed instructions. See the
[official skill documentation](https://learn.chatgpt.com/docs/build-skills) for discovery details.

Use either the plugin or direct copies within each client. Duplicate discoveries can select
stale instructions. Keep backups outside discovery directories.

## Configure the mod project

The plugin does not create a mod, install a game, or grant filesystem access. Follow
[CK3 setup](CK3-Getting-Started) or [Victoria 3 setup](Victoria-3-Getting-Started) to supply paths
and conventions. In clients without skill discovery, supply the relevant skill and its
references as context, plus the project instructions.

For updates and source ownership, see [Maintenance](Maintenance).
