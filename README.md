# Enslinje
A framework for human–AI collaboration, combining critical dialogue, persistent working memory and purpose-driven reasoning while keeping decisions in human hands.

## The idea behind Enslinje

At Grynge, a small fishing village on the eastern coast of Gotland, two old stone beacons still stand. As darkness fell, fires were lit to guide the fishermen home.

When the two flames appeared one above the other, they formed what is known in Swedish as an enslinje — a leading line through the treacherous waters of Grynghällar. If the flames drifted apart, the fisherman knew it was time to adjust his course.

The beacons gave him his bearings. The helm remained in his hands.

That is the idea behind Enslinje.

## Getting started

**Version 1.4.1 — release with bundled fallback copies of principles 2.0 and ways of working 1.5.0; core 1.4.0 unchanged; acceptance tests pending.**

Enslinje supports critical review, requirements, prioritisation and decision-making. Its principles are defaults for exercising judgement, not a mandatory process. Persistent working memory is optional.

Enslinje keeps three kinds of knowledge apart:

| Kind | Where | Status |
|---|---|---|
| Principles and ways of working | This repository, `main` | Normative |
| Shared experience | [`erfarenheter.md`](skills/enslinje/references/erfarenheter.md) in this repository | Approved by the owner, not normative |
| Project memory | Each project's own repository (or a separate private repository) | The project's own, never shared between projects |

The installed plugin is a bootstrap: on activation it fetches the current principles, ways of working and shared experience from `main`, so knowledge can evolve without reinstalling. Its small core (sources, access, mandate, fallback) also works offline, using bundled copies that are reported as fallback.

## User guide

Each step works in any supported client. No step requires an account or action in another AI client: a Claude-only or ChatGPT-only user can follow the whole guide. Skill, principles and configuration format are shared in Git; installation and GitHub authentication are client-specific (see [Client notes](#client-notes)).

### 1. Install or load the skill

Install the plugin for your client, or ask your AI to read the [Enslinje skill](skills/enslinje/SKILL.md) and follow it. The skill, principles and ways of working are currently written in Swedish.

### 2. Activate

> Activate Enslinje. Fetch the current principles and ways of working from GitHub and report the versions and actual sources read.

Without a project, Enslinje works standalone in the current conversation. It says so in one line and does not claim persistent memory.

### 3. Choose or create a project

The agent identifies the active project in this order: your explicit choice, an unambiguous project in the conversation or task, the repository of the issue or PR in question, and finally the working directory's repository. If the signals conflict, it asks instead of guessing. To choose explicitly:

> Enslinje: active project is `owner/project-repo`.

To work without a project, say so (`Enslinje: work standalone`); the agent will not keep offering setup.

To create a new project: add an `enslinje.json` (below) to the project's repository and a project memory folder, for example `enslinje/`, copied from [the template](templates/projektminne/).

### 4. Configure project memory (optional)

1. Copy the [project memory template](templates/projektminne/) into a folder in the project's own repository, for example `enslinje/`. If the project repository is public, or more people can read it than the memory should reach, use a **separate private repository** instead. Never put private project information in this public repository. Folders do not separate read access.
2. Copy [enslinje.example.json](enslinje.example.json) as `enslinje.json` into the project repository and fill in:

| Field | Meaning |
|---|---|
| `version` | Configuration format, currently `2`. |
| `working_memory.enabled` | `true` to use persistent project memory. |
| `working_memory.repository` | `owner/name` of a separate memory repository, or `null` for the project's own repository. |
| `working_memory.ref` | Branch, normally `main`. |
| `working_memory.project_path` | The project memory folder, e.g. `enslinje`. Older files without it still work, but the agent only uses a folder that is unambiguously documented and otherwise asks. |
| `agents` | Agents explicitly authorised to take part in this project. |

There are no alternative sources for Enslinje's principles. The former field `principles_path` is no longer used; the agent reports it and suggests moving project-specific rules to `forutsattningar.md` in the project memory. Project rules complement the principles and never replace them; a conflict is reported for you to decide.

Configuration is interpreted by the skill. It does not grant access, create a repository, give write mandate or start another agent. You can also give the same settings directly in the conversation.

### 5. Share what you learn

When a lesson about *how* to do development work (requirements, AI, analysis, workshops, decisions) could help other projects, the agent may suggest sharing it. Lessons *from* a particular organisation are not shared. Because issues in this repository are public, publication rights are assessed **before** anything is submitted. Submit with the issue template *Lärdom*. A lesson becomes shared experience only when the owner merges it into `erfarenheter.md`; other agents then find and apply it when its conditions match, without needing to know the originating project.

### 6. Check status

> Enslinje status.

The agent reports active project, project memory repository and folder, Enslinje knowledge version (fetched from `main` or bundled fallback) and plugin version, read access and write access separately, and any obstacle. Technical write access (for example `push`) is not a write mandate.

## Client notes

Verified status is tracked in the [acceptance tests](skills/enslinje/references/acceptance-tests.md); notes below marked *unverified* have not been observed in that client.

- **Claude Code:** `/plugin marketplace add gUUnnar/Enslinje`, then `/plugin install enslinje@enslinje`. Updates are not automatic: update the marketplace and plugin after a release. GitHub access uses your local `gh` login (`gh auth login`) or git credentials. The working directory's repository is a project signal.
- **claude.ai:** upload the contents of `skills/enslinje/` as a skill where custom skills are supported. Current knowledge is fetched with web access to `raw.githubusercontent.com` or a GitHub connection. GitHub access depends on the GitHub integration available to your account; without it, name the project and paste or attach the needed files, and the agent reports that access was not verified. *Unverified.*
- **ChatGPT:** install with the supported custom plugin method or use the activation prompt in step 2. GitHub access uses the ChatGPT GitHub connector. *Unverified.*
- **Codex:** the [Codex manifest](.codex-plugin/plugin.json) bundles the common skill. GitHub access follows the Codex environment's repository and credentials. *Unverified.*

## Repository structure

| Path | Purpose |
|---|---|
| [skills/enslinje/](skills/enslinje/) | Plugin core (`SKILL.md`), principles, ways of working, shared experience and acceptance tests |
| [plugin.json](plugin.json) | Common plugin manifest with OpenAI extension |
| [.codex-plugin/](.codex-plugin/) | Codex manifest |
| [.claude-plugin/](.claude-plugin/) | Claude manifest and marketplace |
| [templates/projektminne/](templates/projektminne/) | Project memory template |
| [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/) | Issue template for submitting lessons |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

The [acceptance tests](skills/enslinje/references/acceptance-tests.md) define the remaining client and behavioural verification. Publishing source code does not automatically install or update any client.

## Licence

Enslinje is released under the [MIT License](LICENSE).
