# CK3 getting started

## Configure the project

[Install](Installation) the plugin or all three CK3 skills. Copy
[templates/ck3/AGENTS.md](https://github.com/JDeffner/paradox-ai-modding/blob/main/templates/ck3/AGENTS.md)
into the mod project, then replace the placeholders. For Claude Code, also copy the
[CLAUDE.md adapter](https://github.com/JDeffner/paradox-ai-modding/blob/main/templates/ck3/CLAUDE.md),
which imports the same project instructions.

| Project fact | What to record |
|---|---|
| Game | Installed `Crusader Kings III/game` directory and verified build |
| Logs | Actual user `Paradox Interactive/Crusader Kings III/logs` directory |
| Mod | Source directory and launcher `.mod` descriptor |
| Validator | Installed `ck3-tiger` executable and project configuration |
| Conventions | Filename/key prefix, supported build, dependencies, intended load order |
| Optional sources | Subscribed Workshop mod directories used as references |

Steam may use extra libraries and Documents may be redirected. Resolve these paths on the
machine; do not copy someone else's drive letters. Keep game and Workshop files read-only.
The [environment reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/environment.md)
contains discovery details.

For a new mod, create/register it through the launcher and verify its descriptor points at
the actual source directory. Use the
[setup reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/setup.md)
for descriptor fields and override rules.

## Generate local documentation

Launch CK3 with `-debug_mode`, start a separate non-Ironman test campaign, and open the console.
Run:

```text
script_docs
dump_data_types
```

CK3 writes script vocabulary to its logs directory. GUI bindings are dumped under
`logs/data_types/`. Confirm timestamps and regenerate after a patch. The installed `_*.info`
schemas and vanilla examples supply the structure around those identifiers.

## First task

Start the agent in your mod project and ask for a small complete feature:

> Add a decision for independent rulers with at least 1000 prestige. It starts a hunting
> society event and costs 100 prestige. Include localization and test both eligibility paths.

The agent should inspect the decision schema and a vanilla example, implement the linked
decision and event, add localization, and run ck3-tiger using the project's descriptor/config.
See the [validator reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/validation.md)
for supported flags and configuration.

Verify the feature through the decision in-game. Firing its event directly checks the event
body but does not prove the decision is visible, eligible, or charges the correct cost.
The agent should read fresh logs and report static and runtime outcomes separately.

## GUI and playtesting

Use `ck3-gui` for windows, HUD integration, layout, and data bindings. Use `ck3-playtest` for
checklist runs and retests. Put project-specific navigation, saves, scenarios, and authorized
control tools in the mod project. Available authorized controls can operate the game; otherwise
the agent gives precise manual steps and reads the resulting evidence itself.

Keep a baseline save before state-changing debug setup. A running game may need a reload or
restart before it uses edited files. See [Workflows](Workflows) and [Troubleshooting](Troubleshooting).
