# Atlas Method

> **v2 is being built in the open.** The method core on `master` is v2 machinery (constitutions, JSONL+CLI, session hook, adapters, watchdog, installer). The v1 method docs below remain current for v1 users until the rename-swap. The plan is in [ROADMAP.md](ROADMAP.md).

*Lean-by-design methodology for running your life through Claude Code.*

![Version](https://img.shields.io/github/v/release/DamianBuilds-ai/atlas-method)
![License](https://img.shields.io/badge/license-MIT-green)
![Templates](https://img.shields.io/badge/templates-7%20archetypes-orange)
![Agents](https://img.shields.io/badge/agents-9%20tiers-purple)
![Status](https://img.shields.io/badge/status-stable-brightgreen)

A forest of skills (your slash commands), each rooted in its own small domain and governed by one set of behavioural rules. Kept lean so context - the scarcest resource in any AI session - is never wasted. Agents do the work.

Install the plugin, run the init skill, and you have a working personal operating system on Claude Code in under 20 minutes.

<div align="center">
  <img src="assets/forest-model.svg" alt="Forest model diagram: CLAUDE.md is the always-loaded soil at the top, feeding three domains (A, B, C). Domain A expands into its trunk (DOMAIN.md), which branches into a QUEUE and HANDOFF plus two specialised leaf docs. A legend maps colours to soil, domain, trunk, branch and leaf." width="800" />
</div>

> **Long chats losing what you said early on?** [save-chat](https://github.com/DamianBuilds-ai/save-chat) saves your exact words and checked notes before `/compact`. It works on its own, with or without Atlas Method.

---

## Install

```bash
claude plugin marketplace add DamianBuilds-ai/atlas-method
claude plugin install atlas-method@damianbuilds
```

Then run `/atlas-method:atlas-init` from your project directory to scaffold the starter files.

[INSTALL.md](plugins/atlas-method/INSTALL.md) covers everything else: sparse checkout (recommended), trying without installing, migrating from a hand-installed setup, hooks that need manual wiring, updating, and uninstalling.

For Windows or plugin-averse setups, a manual clone fallback is also documented there.

**Version note.** `VERSION` is the methodology version and single source of truth - currently `1.1.4`. The `versions/` directory holds milestone snapshots; its newest entry is `v1.1.0`. The manual install path installs from that snapshot, not from `VERSION`. See [CHANGELOG.md](CHANGELOG.md) for what changed between them.

---

## What is Atlas Method?

Most people who try to run their life through an AI assistant hit the same wall: the context window. Pour everything into one giant file and the assistant reads slower, reasons worse, and eventually cannot hold it all. Split everything into a thousand files and it cannot find anything. Atlas Method resolves this with a forest of small trees, each one opened by a skill.

**Soil.** `CLAUDE.md` is the soil. Always loaded. Holds the behavioural rules - domain isolation, scout-first dispatch, wrap protocol, agent delegation - that every session inherits. Rules, not content. The soil never changes shape.

**Tree (skill).** A slash command (`/treasury`, `/atrium`, `/sora`) is a tree. The skill is the entry point that calls the domain into being - typing `/treasury` opens the treasury tree, loading its trunk, branches, and the reading discipline that keeps the session lean. Skills are how you enter the forest.

**Trunk.** Each tree's main reference doc (`DOMAIN.md`). The stable facts. The map of the territory. Kept under 500 lines so a session can read it whole without burning context. The trunk lives inside the tree; the skill is what calls it.

**Branches.** `DOMAIN_QUEUE.md` (what's active), `DOMAIN_HANDOFF.md` (continuity to the next session), `DOMAIN_LOG.md` (history). These are the load-bearing branches that hang from the trunk.

**Leaves.** Specialised sub-docs (`DOMAIN-TOPIC.md`). Loaded only when needed. Capped at ~300 lines. When a leaf outgrows its cap, it splits. Growth is sideways, never upward.

A new domain is a new tree, opened by a new skill. A new sub-topic is a new leaf. The forest grows around the soil.

---

## What actually broke

This method has been running daily for months, which means it has failed in ways a fresh repository has not had time to. [FIELD-NOTES.md](docs/FIELD-NOTES.md) is the honest postmortem: six rules that were real, ratified, written down, and not in force, all found in a single week.

They turned out to be the same bug six times. A ratified model pin that prose elsewhere in the same file silently overrode. A guard whose match list could never match. Two documents stating different size caps, so neither was enforced. A formatting hook with no file-type scope. A validator that passed while checking the wrong object. Install instructions for a command that does not exist.

The lesson that shaped most of the rules below: **if you cannot point at the code, hook, or check that enforces a rule, you do not have that rule. You have a note about it.**

---

## Agents do the work

Main session orchestrates. Tiered agents do the work. Output flows back through `agent-outputs/` so context stays lean.

| Tier | Model | Role |
|------|-------|------|
| Explorer | Haiku | Wide discovery in unknown territory |
| Scout | Haiku | Targeted retrieval, quick lookups |
| Setter | Haiku | Deterministic apply (insert row, set value) |
| Analyst | Sonnet | Research, pattern finding, comparison |
| Builder | Sonnet | Mechanical execution with verification |
| Scribe | Sonnet | Documentation, transcription |
| Engineer | Sonnet | Execution with local judgment calls |
| Researcher | Sonnet | Deep multi-source investigation |
| Architect | Sonnet | Design, ADR-level decisions |

<div align="center">
  <img src="assets/agent-dispatch.svg" alt="Agent dispatch diagram: the Main Session orchestrates and decides, dispatching to four agent tiers - Scout/Explorer and Setter on Haiku, Builder/Engineer and Analyst/Architect on Sonnet - labelled by job (cheap retrieval, deterministic apply, execution plus judgment, deep work). Each tier writes to a dated agent-outputs file, which feeds back to the Main Session." width="820" />
</div>

---

## Scaffold a domain

`/atlas-method:newbot` asks 4 questions and scaffolds a new domain in 2 minutes.

<div align="center">
  <img src="assets/newbot-flow.svg" alt="Newbot flow diagram: running /newbot walks through four questions (domain name, archetype from seven options, one-line description, confirm scaffold), then generates the domain from a template (DOMAIN.md trunk, QUEUE/HANDOFF/IDEAS, slash command), outputs a routing snippet for CLAUDE.md, and finishes with the domain ready in about two minutes." width="520" />
</div>

**Seven archetypes** ship with v1.1.0:

- `single-purpose` - one scope, no persona (Hermes / Drake shape)
- `companion` - persona-led, verbatim protocol, status + handoff + personality
- `learning-system` - topic + coursework + progress (Feynman shape)
- `business` - product or commercial domains
- `bot-product` - Telegram bots with Meridian framework hooks
- `game` - game-state tracking (Warframe / EVE / OSRS shape)
- `job-search` - opportunity dossiers + applications

Pick the shape that fits, answer four questions, get a working domain with the right four-document skeleton and a wired slash command.

---

## What's new in v1.1.4

- **Persistent scratchpad primitive** - `{DOMAIN}_SCRATCHPAD.md` closes the gap between session baton (HANDOFF) and tasks (QUEUE). Complex/stateful domains now have a structured home for cross-session decisions and open design loops.
- **Cross-domain shared-doc primitive** - `{A}_{B}_SHARED.md` lets two domains coordinate vocabulary and lane ownership without either domain hosting the file alone.
- **Context-rich Stage 1 mode** - information-dense opening prompts (80+ words, 2+ named topics, forwarded context) now trigger up to 2 extra targeted scouts before the first reply. Long prompts are a signal to fetch more, not skip Stage 1.
- **Two new templates** - `DOMAIN_SCRATCHPAD.md.template` and `A_B_SHARED.md.template` ship in `templates/`. Fixes the missing scratchpad template gap.
- **Windows setup doc** - `docs/WINDOWS-SETUP.md` covers the four root causes of Windows failures: wrong surface, symlinks, missing bash, and jq not on PATH.

Full changes: [CHANGELOG.md](CHANGELOG.md).

## What's new in v1.1.0

- **`/newbot`** - interactive scaffolder, 7 archetypes, 2 minutes per new domain
- **Wrap protocol** - 8 steps with `wrap` / `checkpoint` / `sync` cookies
- **4 hooks** - em-dash guard, scratchpad nudge, wrap-push reminder, task-output verify
- **Audit-only `/atlas`** - methodology turned back on itself (no auto-fixes, only neutral prompts)
- **Tier-named agents** - Explorer / Scout / Setter / Analyst / Builder / Scribe / Engineer / Researcher / Architect

Full migration guide: [MIGRATION_v1.0.0_TO_v1.1.0.md](versions/v1.1.0/MIGRATION_v1.0.0_TO_v1.1.0.md).
Detailed changes: [CHANGELOG.md](CHANGELOG.md).

---

## Repo layout

<div align="center">
  <img src="assets/repo-layout.svg" width="800" alt="Atlas Method repository layout: a file tree showing atlas-method/ at the root, with README.md, LICENSE, and versions/ beneath it; versions/ contains v1.0.0/ and v1.1.0/; v1.1.0/ holds QUICKSTART.md, MIGRATION and CHANGELOG files, plus bin/, commands/, docs/, hooks/, procedures/, skeleton/, templates/, and examples/ directories, each annotated with a short comment." />
</div>

---

## Philosophy

**Small trees.** Context is finite. A 2,000-line document is a liability; the assistant reads it slowly and reasons over it poorly. A 200-line document is an asset. Every tree is kept small on purpose. Leaves cap at ~300 lines, trunks at ~500. When something outgrows its cap, it splits. Growth is sideways, into more small trees, never upward into one big one.

**Context discipline.** The most expensive mistake an AI session can make is reading a file it did not need. Every irrelevant token spent is a relevant token it cannot spend later. Domain isolation is the law: read only what this domain needs, ask before crossing domains, and never explore to "understand the system" - the map already exists.

**Scout-first.** The main conversation is the scarcest real estate in the system. Protect it. Delegate retrieval to cheap scout agents, mechanical work to builders, design to architects. Keep the main session for what only it can do: talk to you, synthesise, and decide.

---

## Contributing + feedback

Atlas Method evolves through real use. If a rule earns its place by preventing a real failure, it belongs. If it is decoration, it does not.

What is planned is in [ROADMAP.md](ROADMAP.md). Issues are for bugs and for jobs being worked on now.

Open an issue to report a bug or propose a methodology change, or a pull request against the skeleton, the docs, the templates, or the slash commands. Keep the lean-by-design spirit - every addition should pay for the context it costs.

---

## License + version

MIT licensed. Current public release: **v1.1.4**. See [CHANGELOG.md](CHANGELOG.md) for full history. Maintainer: [DamianBuilds-ai](https://github.com/DamianBuilds-ai).

**Windows?** See [docs/WINDOWS-SETUP.md](versions/v1.1.0/docs/WINDOWS-SETUP.md) for the four common failure points and a quick checklist.

> **Note:** Atlas Method is the methodology, published on its own. It is intentionally separate from any individual's personal operating system or portfolio. This repo contains clean, generic templates - no personal data, no private domains. Fill it with your own.

*Built for Claude Code.*
