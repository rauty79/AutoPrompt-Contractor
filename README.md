# AutoPrompt

AutoPrompt is a standalone Kilo command for turning a rough request into a strict, reviewable contract before design or implementation begins.

It is intentionally small: one command file, no extra agent extensions, no CLI app, and no dependency on any pipeline framework. AutoPrompt is built for staged projects where each request should describe one exact next step, not an entire program.

## What It Does

AutoPrompt runs a friendly contract interview, writes one Markdown contract artifact, and updates `.autoprompt/project-memory.md` on every request. From an approved contract, the same command can also write one focused design handoff and update the same project memory. It helps the user define:

- the exact next step
- what may change
- what must not change
- acceptance criteria
- minimal verification
- risk level
- open questions
- project memory updates

The command is strict about scope. If the user asks for a simple window, a background color change, or the most basic way to achieve something, the contract must preserve that simplicity. It must not add extra features, polish, architecture, dependencies, or future-stage work unless the user explicitly asks for them.


## Project Memory

AutoPrompt always maintains `.autoprompt/project-memory.md`. The command creates it if missing and updates it on every contract or design handoff run.

This memory is the evolving project understanding: stable project facts, durable user preferences, request history, recurring constraints, protected areas, and open facts to confirm. It should stay concise and must not store raw model transcripts, secrets, speculative guesses as facts, or unapproved architecture ideas.

## Risk-Based Reasoning Audit

Low and medium risk requests skip the reasoning audit.

High-risk requests may trigger a Continue CLI + DeepSeek reasoning-only audit if `cn` is available. The audit is only for scope protection. It may identify ambiguity, missing exact specs, assumptions, scope creep risks, clarifying questions, and the smallest safe implementation boundary.

High-risk requests also use architecture procedure checks. These checks are diagnostic only: they look for architectural constraints, affected boundaries, data/state flow concerns, API/config/schema implications, failure modes, security concerns, migration concerns, and blast radius. They are used to prevent mistakes, not to enlarge the request.

The audit and architecture procedure must not design the feature, add features, expand scope, replace the user's intent, recommend unrelated architecture patterns or dependencies, or override basic/simple/minimal requests.

If Continue CLI is unavailable, AutoPrompt records that the audit was skipped and continues by asking clarifying questions directly.


## Install

Copy this one command file into any project's Kilo commands folder:

```text
.kilo/commands/autoprompt-contract.md
```

You can copy the whole `.kilo/commands/` folder from this repo if the target project does not already have one. AutoPrompt is intentionally one Kilo command file.

## Use

Run this in Kilo:

```text
/autoprompt-contract <rough request or task idea> @<optional_file>
/autoprompt-contract create design handoff @.autoprompt/contracts/<contract-file>.md
```

You can also run it without arguments:

```text
/autoprompt-contract
```

The command will interview you like a careful planning phone call. You can ask for examples, recommendations, or elaboration at any time. You do not need to know every answer up front.

## Output

In contract intake mode, AutoPrompt writes one contract artifact under:

```text
.autoprompt/contracts/
```

The contract includes:

- context summary
- original user request
- exact requested step
- goal and desired outcome
- visible behavior
- allowed scope
- must-not-change / forbidden scope
- minimal implementation principle
- allowed research boundary
- important context
- acceptance criteria
- verification expectations
- risk level
- reasoning audit status or findings
- architecture procedure status or notes
- open questions
- project memory updates
- user review notes

Use the generated contract as the strict scope boundary for a human developer, design agent, implementation agent, or future chat.

In design handoff mode, `/autoprompt-contract` acts as the Qwen3.6-35B design contractor, reads the approved contract and `.autoprompt/project-memory.md`, and writes one focused design artifact under `.autoprompt/designs/`. For high-risk or unclear handoffs, it may call DeepSeek through Cline CLI as a reviewer only. It always updates `.autoprompt/project-memory.md` before stopping.
