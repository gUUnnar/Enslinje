# Enslinje
A framework for human–AI collaboration, combining critical dialogue, persistent working memory and purpose-driven reasoning while keeping decisions in human hands.

## The idea behind Enslinje

At Grynge, a small fishing village on the eastern coast of Gotland, two old stone beacons still stand. As darkness fell, fires were lit to guide the fishermen home.

When the two flames appeared one above the other, they formed what is known in Swedish as an enslinje — a leading line through the treacherous waters of Grynghällar. If the flames drifted apart, the fisherman knew it was time to adjust his course.

The beacons gave him his bearings. The helm remained in his hands.

That is the idea behind Enslinje.

## Getting started

**Version 1.2.0 — first standalone distribution; client acceptance tests pending.**

Enslinje supports critical review, requirements, prioritisation and decision-making. Its principles are defaults for exercising judgement, not a mandatory process. Persistent working memory is optional.

### Use Enslinje in any compatible AI

Ask your AI to read the full [Enslinje skill](skills/enslinje/SKILL.md) and [working principles](skills/enslinje/references/principer.md), then activate Enslinje. Verify that both documents have actually been read. The skill and principles are currently written in Swedish.

Suggested initial prompt:

> Activate Enslinje from https://github.com/gUUnnar/Enslinje. Read skills/enslinje/SKILL.md and skills/enslinje/references/principer.md in full. Report the versions and actual sources read. Start without persistent working memory unless I explicitly configure one.

### Installation

- **Claude Code:** the repository includes a marketplace and plugin manifest. Try `/plugin marketplace add gUUnnar/Enslinje`, then `/plugin install enslinje@enslinje`. Independent installation verification is pending.
- **Claude.ai:** package the contents of `skills/enslinje/` as a skill and upload it in a client that supports custom skills.
- **ChatGPT and Codex:** plugin manifests and the common skill are provided. Use the supported custom plugin installation method for your client, or the manual activation prompt above. Installation and client-specific capabilities must be verified.

### Optional persistent working memory

Create a separate private repository for your own projects using the [working memory template](templates/arbetsminne/README.md).

[enslinje.example.json](enslinje.example.json) is an example of a configuration file, not active configuration. Copy it as `enslinje.json` into an authorised project or provide the settings directly to your agent. Enable working memory and specify your own repository, branch and optional alternative principles path. Register participating agents only for explicitly authorised projects. Configuration is interpreted by the skill; it does not itself grant access, create a repository or start another agent.

Never put personal or private project history in this public product repository.

## Repository structure

| Path | Purpose |
|---|---|
| [skills/enslinje/](skills/enslinje/) | Shared skill, working principles and acceptance tests |
| [plugin.json](plugin.json) | Common plugin manifest with OpenAI extension |
| [.codex-plugin/](.codex-plugin/) | Codex manifest |
| [.claude-plugin/](.claude-plugin/) | Claude manifest and marketplace |
| [templates/arbetsminne/](templates/arbetsminne/) | Optional private working memory templates |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

The [acceptance tests](skills/enslinje/references/acceptance-tests.md) define the remaining client and behavioural verification. Publishing source code does not automatically install or update any client.

## Licence

A licence has not yet been selected. Public visibility alone does not grant an open-source licence.
