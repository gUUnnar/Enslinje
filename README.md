# Enslinje
A framework for human–AI collaboration, combining critical dialogue, persistent working memory and purpose-driven reasoning while keeping decisions in human hands.

## The idea behind Enslinje

At Grynge, a small fishing village on the eastern coast of Gotland, two old stone beacons still stand. As darkness fell, fires were lit to guide the fishermen home.

When the two flames appeared one above the other, they formed what is known in Swedish as an enslinje — a leading line through the treacherous waters of Grynghällar. If the flames drifted apart, the fisherman knew it was time to adjust his course.

The beacons gave him his bearings. The helm remained in his hands.

That is the idea behind Enslinje.

## Getting started

**Version 1.3.0 — project anchoring and client-independent setup; client acceptance tests pending.**

Enslinje supports critical review, requirements, prioritisation and decision-making. Its principles are defaults for exercising judgement, not a mandatory process. Persistent working memory is optional.

## User guide

Each step works in any supported client. No step requires an account or action in another AI client: a Claude-only or ChatGPT-only user can follow the whole guide. Skill, principles and configuration format are shared in Git; installation and GitHub authentication are client-specific (see [Client notes](#client-notes)).

### 1. Install or load the skill

Install the plugin for your client, or ask your AI to read the full [Enslinje skill](skills/enslinje/SKILL.md) and [working principles](skills/enslinje/references/principer.md). The skill and principles are currently written in Swedish.

### 2. Activate

> Activate Enslinje. Read the skill and principles in full and report the versions and actual sources read.

Without a project, Enslinje works standalone in the current conversation. It says so in one line and does not claim persistent memory.

### 3. Choose or create a project

The agent identifies the active project in this order: your explicit choice, an unambiguous project in the conversation or task, the repository of the issue or PR in question, and finally the working directory's repository. If the signals conflict, it asks instead of guessing. To choose explicitly:

> Enslinje: active project is `owner/project-repo`.

To work without a project, say so (`Enslinje: work standalone`); the agent will not keep offering setup.

To create a new project: add an `enslinje.json` (below) to the project's repository and a folder `projekt/<name>/` in your working memory repository, copied from [the template](templates/arbetsminne/projekt/_mall/).

### 4. Configure working memory (optional)

1. Create a **separate private repository** for working memory from the [template](templates/arbetsminne/README.md). Never put personal or private project history in this public product repository. Projects with different access requirements need separate repositories; folders do not separate read access.
2. Copy [enslinje.example.json](enslinje.example.json) as `enslinje.json` into the project repository and fill in:

| Field | Meaning |
|---|---|
| `working_memory.enabled` | `true` to use persistent working memory. |
| `working_memory.repository` | `owner/name` of the private working memory repository. |
| `working_memory.ref` | Branch, normally `main`. |
| `working_memory.principles_path` | Optional alternative normative principles in the working memory; `null` uses the bundled principles. |
| `working_memory.project_path` | This project's folder in the working memory, e.g. `projekt/<name>`. New in 1.3.0; older files without it still work, but the agent only uses a folder that is unambiguously documented and otherwise asks. |
| `agents` | Agents explicitly authorised to take part in this project. |

Configuration is interpreted by the skill. It does not grant access, create a repository, give write mandate or start another agent. You can also give the same settings directly in the conversation.

### 5. Check status

> Enslinje status.

The agent reports active project, working memory and project folder, principles source with version and blob SHA or commit where possible, read access and write access separately, and any obstacle. Technical write access (for example `push`) is not a write mandate.

## Client notes

Verified status is tracked in the [acceptance tests](skills/enslinje/references/acceptance-tests.md); notes below marked *unverified* have not been observed in that client.

- **Claude Code:** `/plugin marketplace add gUUnnar/Enslinje`, then `/plugin install enslinje@enslinje`. Updates are not automatic: update the marketplace and plugin after a release. GitHub access uses your local `gh` login (`gh auth login`) or git credentials. The working directory's repository is a project signal.
- **claude.ai:** upload the contents of `skills/enslinje/` as a skill where custom skills are supported. GitHub access depends on the GitHub integration available to your account; without it, name the project and paste or attach the needed files, and the agent reports that access was not verified. *Unverified.*
- **ChatGPT:** install with the supported custom plugin method or use the activation prompt in step 2. GitHub access uses the ChatGPT GitHub connector. *Unverified.*
- **Codex:** the [Codex manifest](.codex-plugin/plugin.json) bundles the common skill. GitHub access follows the Codex environment's repository and credentials. *Unverified.*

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

Enslinje is released under the [MIT License](LICENSE).
