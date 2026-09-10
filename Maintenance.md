# Maintenance

## Source ownership

Edit reusable instructions and helpers in `plugins/paradox-ai-modding/skills/`. Both clients
package those same files. Keep local paths, permissions, and feature-specific test scenarios
in the actual mod project. Never make durable fixes in an installed plugin cache or regenerate
these skills from the old Paradox Toolkit repository.

The wiki is the maintained human manual. Repository `guides/` files preserve old links and
point here. Skill references remain in the main repository because agents need them packaged
alongside their workflows.

## Run offline checks

From the main repository root:

```bash
python -m py_compile plugins/paradox-ai-modding/skills/vic3-modding/scripts/vic3_docs.py
python -m unittest discover -s tests -v
bash tests/test_check_compat.sh
shellcheck plugins/paradox-ai-modding/skills/ck3-modding/scripts/check_compat.sh tests/test_check_compat.sh
python tests/check_links.py
```

Use Git Bash for shell commands on Windows. Install ShellCheck separately if unavailable.
Python and shell regression tests need no game install, network, or third-party Python
packages. The link checker verifies relative file targets, not remote websites or heading
anchors. CI runs on pull requests and pushes to `main`, with Python tests on Windows and Linux.

For changed packaging, use installed client/authoring validators:

```bash
claude plugin validate plugins/paradox-ai-modding
claude plugin validate .claude-plugin/marketplace.json
```

For Codex, run the installed plugin-creator skill's `scripts/validate_plugin.py` against the
plugin, and skill-creator's `scripts/quick_validate.py` against changed skills. These authoring
tools are not vendored or required to run the repository's offline tests. Check names, source
paths, both release versions, cross-skill links, and the bundled LICENSE.

Changed parsers need representative fixtures; changed detection needs non-default-path and
bad-override cases. Avoid claiming complete parser correctness from one game-build fixture.
For material workflow changes, exercise a representative request in a fresh agent session.

## Verify against an installed game

Run changed helper operations against local documentation, including a known identifier and
an intentionally unknown one. Record the build and freshness of those dumps. If changing
gameplay or GUI guidance, validate the relevant implementation and run a targeted in-game
check. Separate static evidence from runtime evidence in the change description.

After game patches, regenerate documentation, compare changed schemas, check the validator
version, and retest affected workflows. Counts and imported recipes may also need revision.

## Update an installation

Pull the maintained source first:

```bash
git pull --ff-only
```

Direct links see source changes immediately; copied directories need refreshing. Preserve
local additions before replacing copies, and start a new session to reload instructions.

For Claude Code's installed plugin:

```bash
claude plugin marketplace update paradox-ai-modding
claude plugin update paradox-ai-modding@paradox-ai-modding
```

Start a new session. During development, `claude --plugin-dir` can load the source directly.

For Codex, check `codex plugin marketplace --help` and `codex plugin add --help` for your
installed version. Reinstall from the updated local catalog with
`codex plugin add paradox-ai-modding@personal`. For a local edit whose version is already
cached, follow the installed plugin-creator skill's cache-refresh procedure; its
`scripts/update_plugin_cachebuster.py` may add a local cache suffix. Do not publish that suffix
as a public release or let the two clients' release versions drift.

## Release and dependency maintenance

Keep the two plugin manifests on the same release version and the plugin LICENSE identical
to the root LICENSE. Validate, review the source diff, and publish under the maintainer's
normal authorization. Installation updates do not happen automatically in users' clients.

`.github/dependabot.yaml` checks GitHub Actions weekly on Monday. The current helpers use only
Python's standard library and shell utilities, so there is no pip or npm ecosystem to update.
Review dependency PRs and their checks; this configuration does not enable automatic merges.
CI uses read-only repository permissions. See the
[security policy](https://github.com/JDeffner/paradox-ai-modding/blob/main/SECURITY.md) for private reports.

## Edit and publish this wiki

GitHub stores wiki content in a separate Git repository. Clone it beside the source repository:

```bash
git clone https://github.com/JDeffner/paradox-ai-modding.wiki.git paradox-ai-modding-wiki
cd paradox-ai-modding-wiki
git pull --ff-only
```

Edit Markdown pages and `_Sidebar.md`. Use stable names such as `Adding-a-Game.md`, with wiki
links such as `[Adding a Game](Adding-a-Game)`. Links into the main repository should be full
GitHub URLs; the wiki cannot resolve `../plugins/` into the other repository.

Before publishing, check that every local page target exists, review heading links and code
blocks, and ensure setup commands match the merged source. Keep Home and sidebar navigation
current. Then stage only the intended pages, review the diff, commit, and push:

```bash
git add Home.md Adding-a-Game.md _Sidebar.md
git diff --cached --check
git diff --cached
git commit -m "docs: update game contribution guide"
git push origin master
```

The wiki currently uses `master`; the source repository uses `main`. Adjust staged filenames
to the pages you changed. A main-repository merge does not publish wiki edits, and a wiki
push does not update packaged skills. Coordinate the two when a guide depends on a code change.
