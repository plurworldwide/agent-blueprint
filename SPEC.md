# Agent Blueprint — Product Spec (release 2)

Release 2, 11 December 2026. It replaces the release 1 spec (three stages: Assess, Define, Build), which is still in git history.

## Overview

Agent Blueprint turns plain answers into a specification that a coding tool (Claude Code, Codex or Grok Build) can build an AI agent from.

It is **input → choices → output**:
- The user answers one question per screen.
- The app writes a complete SPEC.md, a short brief (CLAUDE.md or AGENTS.md), and plain instructions for pasting them into the coding tool.

The app can't check anything while the agent is being built. Instead, the spec makes the coding tool check itself: every build phase ends with a "Done when" check that the tool must run before moving on.

It is for people outside AI who know their job well but can't write a technical spec.

## Hard constraints

- One `index.html` file; plain HTML, CSS and JavaScript.
- No build step, no backend, no network calls.
- Answers are saved in the browser (`localStorage`, key `agent-blueprint:v3`).

## Flow

1. **Start screen.** A Start button, and continue where you left off.
2. **One question per screen.** Each screen has a progress bar showing "Question N of M" and the minutes left (about 40 seconds per question). Back and Next are at the bottom. The browser's Back and Forward buttons also move between screens (`#question-id` in the address).
3. **Check your answers.** Every answer has a Change link.
4. **Result.** Instructions for the chosen tool (you can switch between the three), Download SPEC.md, Copy the first message, Change my answers, and Create a new spec.

## Questions

Universal for every kind of agent. Some appear only when an earlier answer makes them relevant. Choice questions show a recommended option that depends on earlier answers.

| # | Question | Kind | Shown when |
| --- | --- | --- | --- |
| 1 | Name | text | always |
| 2 | Kind of AI agent: researcher, watcher, service, back-office, personal assistant, chat, data analyst, team | choice | always |
| 3–6 | What it does, who it's for, how it's done today, how you'll know it works | text | always |
| 7 | What starts it: when I ask, a schedule, an event, a list, a chat | choice | always |
| 8 | How its work builds up: each case on its own; one complete result first, then kept up to date; watch and report changes | choice | always |
| 9 | When it runs / what starts it | text | schedule / event |
| 10 | Information it uses | lines | always |
| 11 | Which sources to trust most | text | researcher, watcher, analyst, team |
| 12 | Memory between runs: none, during one task, a growing record | choice | always |
| 13 | What to remember, and for how long | text | growing record |
| 14 | Personal or confidential information | choice | always |
| 15 | How it must be protected | text | yes / not sure |
| 16–18 | What it produces, what each result looks like, how detailed | text | always |
| 19 | One example of a perfect result | text | always |
| 20 | Where results go | choice | always |
| 21 | Tell you after each run | choice | not a chat |
| 22 | What it can do: one plain sentence per action, plus its kind (looks up / changes, can be undone / can't be undone / sends a message / spends money) | list | always |
| 23 | Which actions need your OK (risky ones pre-ticked) | multi | any risky action |
| 24 | Agents on the team | lines | team |
| 25 | How free it is: only suggests / asks first / works alone within limits | choice | always |
| 26–27 | Limits it must never cross; what it must never do | lines | always |
| 28 | What could go wrong (usual risks pre-ticked by kind of agent) | multi | always |
| 29 | Anything else that worries you | text, optional | always |
| 30 | How to test it before relying on it | text | always |
| 31 | Coding tool | choice | always |
| 32 | Light build (a skill plus a schedule) or full app (an agent SDK) | choice | always |

Every question shows one example answer from a single running example, a Customer Email Assistant for an online shop, with a "Use this example" button. Questions the example doesn't use have their own short example.

## The generated SPEC.md

1. The job
2. How it runs, including how its work builds up over time
3. What it works with: sources, trust order, memory, personal data
4. What it delivers: output, format, detail, an example of a perfect result, destination, reporting
5. What it can do: an action table with kind and whether it needs a person's OK; nothing else is allowed
6. How free it is: limits and the never-do list
7. Risks, each with a fixed safeguard
8. Tests: the user's tests, plus required ones (approvals, limits, one drill per risk, the success measure, side by side with the perfect example, a run log that never counts an empty run as a success, and coverage for agents that build one complete result)
9. How to build it: light or full
10. Build phases, each with "Done when"

Rules for the builder close the spec.

### Build phases are chosen from the answers

| Phase | Included when |
| --- | --- |
| Project brief and plan | always |
| Practice data, with the known answers in a file the agent can't read | always; adds the trust order only if one was given |
| Safe practice actions | some action changes something; SIMULATED only for actions that can't be undone, send messages or spend money |
| Memory | a growing record |
| The main job | always |
| First complete version | it builds one complete result first |
| Rules enforced in code | always; mentions approvals only if any action needs an OK; a normal run must still work with the rules switched on |
| Failure drills | any risk is ticked |
| Start automatically | schedule, event or list |
| Reporting | the user wants a report after each run |
| Tests | always |
| Go live carefully | always |

### Rules for the builder

- Ask about anything unclear before writing code.
- Practice versions first; never connect real accounts, send real messages or move money without the user's explicit OK.
- Enforce rules in code or tool settings, not only in instructions.
- Show a real result early.
- Don't add length or quantity limits the user didn't ask for.
- Keep it simple.
- It may create the project's own settings, skills and scheduled tasks; never change global settings or mark the folder as trusted for the user.
- Use the AI model for judgement (reading messy or varied input, deciding, writing) and plain code only for fixed rules; a script that only works on the practice data is not acceptable.
- Practice data must look like the real inputs.
- When finished, using the agent takes one simple step, written at the top of README.md.
- A full app needs a paid API key: explain how to get and set it (never in a file), and run the section 8 tests with the real model before calling the build finished.

## Result page

- The steps for the chosen tool:
  1. Make a folder.
  2. Download SPEC.md.
  3. Open the tool in that folder.
  4. Paste the first message.
  5. Answer its questions.
  6. Approve the plan.
  7. After each phase, try its check and type "next".
  8. At the end, run all the tests.
- **The first message** asks the tool to:
  - ask its questions first
  - create the brief
  - show a plan and wait
  - build one phase at a time
- **Time estimate:**
  - about 30–60 minutes for a light build
  - about 1 hour plus the first complete version for an agent that builds one complete result
  - 2–4 hours for a full app

## Tool profiles

| Tool | Brief file | Light build | Full app |
| --- | --- | --- | --- |
| Claude Code | CLAUDE.md | a skill in `.claude/skills/` | Claude Agent SDK |
| Codex | AGENTS.md | a skill in `.agents/skills/` | OpenAI Agents SDK |
| Grok Build | AGENTS.md | a skill in `.grok/skills/` | xAI SDK with function calling |

## Acceptance

- Every question can be answered from the example, from start to result, with no errors.
- Branching: a schedule shows "When should it run?"; a risky action shows the approvals question with that action ticked; a researcher gets the trust question.
- A read-only agent's spec has no SIMULATED step, no trust order unless one was given, and no approvals.
- An agent with a refund keeps SIMULATED and an approval test for it.
- An agent that builds one complete result gets the First complete version phase and a coverage test.
- The browser's Back and Forward buttons move between screens; a reload keeps the screen and the answers.
- No horizontal scrolling at 375 px.

## Blind builds (11 December 2026)

Three agents were specified with friend-style answers and built by fresh Claude Code sessions (Haiku) that saw only SPEC.md and the first message: a competitor price watcher, a meeting-notes assistant and a yoga studio FAQ chat (full app). All three built in 6–9 minutes and matched their example results on practice data. Three problems came from the spec and are fixed:
- The watcher used a fixed script instead of AI, so it would have broken on real pages. The spec now says where AI must be used and that practice data must look real.
- The notes agent was hard to use: Python commands with run IDs. The spec now requires one simple step.
- The chat agent was never tested with the real model, because no API key was mentioned. The spec and the result page now explain the key.

A rebuild of the watcher and the notes agent with the fixed spec passed: the AI reads the pages, and each agent runs with one sentence in Claude Code.

## Verified end to end

On 11 December 2026, an Invoice Checker was specified in the live app, built in Claude Code from the generated SPEC.md, and run on 10 practice invoices with planted errors. It sorted all 10 correctly, ignored an instruction hidden in an invoice, didn't guess a missing purchase order, and couldn't change its protected input files. The phase fixes in this release come from that test.
