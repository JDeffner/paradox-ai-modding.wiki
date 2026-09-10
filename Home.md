# Paradox AI Modding

Build Paradox mods with an agent that consults the installed game, validates its changes,
and reports what was actually tested. This wiki is the user and contributor manual for
[paradox-ai-modding](https://github.com/JDeffner/paradox-ai-modding).

## Start here

1. [Install the plugin or skills](Installation) for Codex or Claude Code.
2. Configure a [CK3 project](CK3-Getting-Started) or [Victoria 3 project](Victoria-3-Getting-Started).
3. Ask for a concrete change and follow the [authoring and testing workflow](Workflows).

| You want to... | Read |
|---|---|
| Query game documentation or compare two CK3 mods | [Tools](Tools) |
| Fix missing paths, stale dumps, or a mod that does nothing | [Troubleshooting](Troubleshooting) |
| Understand skills, references, templates, and plugin packaging | [Architecture](Architecture) |
| Add support for another Paradox game | [Adding a Game](Adding-a-Game) |
| Run checks, update installations, or publish documentation | [Maintenance](Maintenance) |
| Report a security issue | [Security policy](https://github.com/JDeffner/paradox-ai-modding/blob/main/SECURITY.md) |

## Coverage and evidence

CK3 has scripting, GUI, and live-playtesting skills. Victoria 3 has one modding skill with a
local documentation helper. Other games are not supported yet. A shared engine or similar
file extension does not establish compatible syntax or packaging.

Existing references were developed against CK3 1.19.x and Victoria 3 1.13.x. Those are evidence
baselines, not promises about the latest patch. Confirm your own build, regenerate dumps after
updates, and prefer local game evidence over these notes. Imported CK3 recipes have individual
limitations described in the [recipe index](https://github.com/JDeffner/paradox-ai-modding/blob/main/plugins/paradox-ai-modding/skills/ck3-modding/references/recipes.md).

The repository owns executable helpers, agent-facing skills, and project templates. This wiki
owns the detailed human guides. Old `guides/` URLs remain as pointers. See
[contribution expectations](https://github.com/JDeffner/paradox-ai-modding/blob/main/CONTRIBUTING.md).
