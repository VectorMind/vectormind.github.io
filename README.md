# Composable context

How we let AI agents work across many repositories: each repository holds what an agent needs to know about it, and repositories point to each other. This page describes the practice as of **30 December 2026**.

The idea started here in July 2026 as a proposal. Parts of it held and parts were replaced, see [what changed](#what-changed-since-july-2026).

## Repositories point to each other

![Example of the NFC Whale. electro-context holds the specification, the plans and a manifest. The manifest points to the firmware, the app, the model, the CAD tool, the website and a Drive folder. Each has one owner.](diagrams/repositories.svg)

- **One project, one starting point.** A project's `project.yaml` names the repository and path of every part. Here is [the one of the NFC Whale](https://github.com/VectorMind/electro-context/blob/main/projects/nfc-reader/project.yaml).
- **Tools serve any project.** [cad-context](https://github.com/VectorMind/cad-context) builds and checks 3D models. The models live outside it, each with its own manifest.
- **One owner for each fact.** An agent reads other repositories for context. It changes one only under that repository's own rules.
- **No central template.** Each clone is enough to work in. [Rules may differ](https://github.com/VectorMind/electro-context/blob/main/WORKFLOW.md#rules-across-repositories) when the repository says why.

## Agents are not part of the repositories

![A chat, a terminal or a server starts any agent. The agent enters a repository through AGENTS.md. Sign-ins, models and schedules stay on the agent side. Rules, specifications, plans and commands stay in the repository.](diagrams/agents.svg)

[Any computer and any agent can continue the work from a fresh clone](https://github.com/VectorMind/electro-context/blob/main/AGENTS.md#independent-of-machine-and-agent). What starts an agent, and which one, is decided outside. On our home server a separate runner starts Claude Code or Codex, and [the home services work without it](https://github.com/VectorMind/electro-context/blob/main/projects/home-automation/agents-architecture.md).

## What changed since July 2026

| Topic | Proposal in July | Practice in December |
| --- | --- | --- |
| Combining repositories | A manifest imports others and merges them into one surface | Links. Each repository stays separate, and an agent follows them when needed |
| Knowledge | `memory/`, then `knowledge_base/` | Dated plans, then specifications |
| Reusable abilities | Skills bundled in the repository | Documented commands. The shared skills repository is [retired](https://github.com/VectorMind/.agents) |
| Human review | Before every commit of lasting knowledge | When a plan is agreed. A finished plan with passing checks is committed by the agent |
| Agent and repository | Independent of the agent | Kept, and now a written rule |
| Temporary files | `.cache/`, never committed | Kept |
| Original sources | Stay where they are, and are linked | Kept |

## Where to look

| You want | Go to |
| --- | --- |
| The current rules and a real project | [electro-context](https://github.com/VectorMind/electro-context) |
| A tool built this way | [cad-context](https://github.com/VectorMind/cad-context) |
| To comment or ask | [Discussions](https://github.com/orgs/VectorMind/discussions) |
| The July research, kept as a record | [memory/](memory/README.md) |

## License

MIT. See [LICENSE](LICENSE).
