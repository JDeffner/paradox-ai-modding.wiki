# Workflows

## Ask for a complete behavior

A useful request names the game, mod project, entry point, expected behavior, and limits.
For example: "In my CK3 mod, make this decision available only to independent rulers, charge
100 prestige on success, and show the correct reason when it is disabled."

The agent should resolve project instructions and paths, inspect relevant schemas and vanilla
examples, make the smallest complete change, validate it, and test what needs the engine.
It should include localization, AI paths, and failure states when those belong to the feature.

## Select the workflow

| Task | Skill | Expected result |
|---|---|---|
| CK3 scripts, history, localization, or compatibility | `ck3-modding` | Grounded implementation and static validation |
| CK3 windows, HUD, layout, or bindings | `ck3-gui` | Working interface with visual and interaction checks |
| CK3 live checklist or retest | `ck3-playtest` | Evidence for each scenario and unresolved checks |
| Victoria 3 content, GUI, or vocabulary lookup | `vic3-modding` | Game-specific sources and validation |

A task can load multiple references without becoming several separate projects. A GUI button
that changes game state needs both the binding and the underlying behavior checked.

## Separate three kinds of evidence

1. **Source inspection:** the identifier, field, or pattern exists in a named installed file
   or fresh dump. Record the game build and relevant path when making a durable claim.
2. **Static validation:** the appropriate helper or tiger run passes, or its remaining
   diagnostics are explained. A parser result does not prove runtime behavior.
3. **Runtime verification:** the edited feature loads and works through its actual entry point
   in the intended playset. Record the save/scenario, observed result, and fresh log evidence.

If a live check could not run, report it as pending with exact reproduction steps. Do not
turn an unrun check into a pass because a script or screenshot looks plausible.

## Runtime testing

Use a separate test campaign and preserve a baseline save before state-changing setup. Check
the active playset, running build, and whether edits require a reload or restart. Exercise
normal navigation, enabled and disabled states, success and failure outcomes, and relevant
AI behavior.

Where available and authorized, the agent may operate the game through connected control
tools. Otherwise it supplies the precise missing manual steps and reads the resulting logs
itself. Put project-specific controls and scenarios in the mod's instructions.

## Compatibility review

Run the [CK3 compatibility helper](Tools) to identify potential collisions, then inspect what
those collisions mean for the actual load order and merge rules. Intentional overrides and
on_action merging need judgment. A clean report is not a runtime compatibility guarantee.

Use `database_conflicts.log` from a fresh launch to identify winning overrides and retest the
actual combined playset. See the
[compatibility reference](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/compat.md).
