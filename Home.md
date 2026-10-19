# Aurora Studio Wiki

**English** · [Русский](RU-Home)

A knowledge base about Aurora itself: short pages that each answer one question in a screen or two and point to the
full document in [`docs/`](https://github.com/VVG-web/aurora-studio/blob/master/docs/README.md) when you need depth. Read it on GitHub as it is — every link works in the
repository view.

> **One sentence.** Aurora turns the documents a project piles up (Confluence, Jira, contracts, meetings) into a base of
> Markdown cards where every card says how far it can be trusted, and produces analyst artifacts from that base
> without letting a model invent facts.

```mermaid
flowchart LR
  A["Sources"] --> B["Cards"] --> C{"Trust"} --> D["Context"] --> E["Artifacts"] --> F["Delivered,<br>frozen"]
  C -.->|"draft: not yet<br>to be believed"| G["What is left<br>for a human"]
```

## Start here

| I want to… | Read |
|---|---|
| install it and see it work | [Getting started](Getting-Started) |
| understand the idea in five minutes | [The cycle](The-Cycle) → [The card](The-Card) → [Trust](Trust) |
| know which command to run | [Daily work](Daily-Work) |
| find out why something broke | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |
| look up a word | [Glossary](Glossary) |

## Concepts

| Page | Answers |
|---|---|
| [The cycle](The-Cycle) | What happens from a source to a delivered document, and which two buttons drive it |
| [The card](The-Card) | What a card is, its kinds and statuses, what is allowed to rewrite it |
| [Trust](Trust) | How a card becomes `knowledge` or `draft`, and why nobody approves anything |
| [Sources and mirrors](Sources-and-Mirrors) | How Confluence, Jira, sites and `Raw/` get into the project |
| [The agent](The-Agent) | The built-in agent: gateways, roles, Momus, limits |

## Using it

| Page | Answers |
|---|---|
| [Asking the base](Asking-the-Base) | Questions in your own words, context packs, search |
| [Assistants, MCP and skills](Assistants-MCP-and-Skills) | Giving the base to Claude Code, Cursor, OpenCode |
| [Artifacts and deliverables](Artifacts-and-Deliverables) | Writing, reviewing, exporting, publishing, freezing |
| [The control panel](The-Control-Panel) | A tour of the local web panel |
| [Daily work](Daily-Work) | The working rhythm and the situation → command map |

## Practicalities

| Page | Answers |
|---|---|
| [Connection check](Connection-Check) | What is available now, and what the kit does when something is not |
| [Troubleshooting](Troubleshooting) | Typical errors and what to do |
| [Windows and macOS](Windows-and-macOS) | What behaves differently, file names, launch files |
| [FAQ](FAQ) | Short answers |
| [Glossary](Glossary) | The words Aurora uses |
| [Contributing](Contributing) | Tests, releases, how to add a command, a skin, a language |

## About this wiki

The pages live in [`wiki/`](https://github.com/VVG-web/aurora-studio/tree/master/wiki) of the repository and are reviewed like code: a change that alters behaviour updates its
page in the same pull request. Russian pages are in [`wiki/ru/`](RU-Home) and cover the same set. The test suite
checks that every link resolves, that both languages have the same pages, and that every page is reachable from here.
When the repository's GitHub Wiki is switched on, the workflow
[`wiki-sync`](https://github.com/VVG-web/aurora-studio/blob/master/.github/workflows/wiki-sync.yml) publishes these pages there as well — the repository stays the single
source of truth.

Full documentation: [docs/README.md](https://github.com/VVG-web/aurora-studio/blob/master/docs/README.md) · command reference: [commands.md](https://github.com/VVG-web/aurora-studio/blob/master/docs/en/commands.md).

---
_This wiki is generated from the [`wiki/`](https://github.com/VVG-web/aurora-studio/tree/master/wiki) folder of the repository — edit the pages there, changes made here are overwritten._ · [RU-Home](RU-Home)
