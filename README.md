# Agent Blueprint

**Live app:** _deploying — link added after the first production deploy_

Agent Blueprint is a single-page web app that helps a team decide **what to build** for an AI task and **how much it may do on its own**, then walks them through building it in simulation, one checked step at a time, with Claude Code, Codex or Grok Build.

It is one static `index.html`: plain HTML, CSS and JavaScript, no build step, no backend and no network calls.

| Stage | What you get |
| --- | --- |
| **Validate** | Two separate recommendations: the implementation (script, single model call, fixed workflow, or agent) and the authority level (0 to 4), each with its reasons and binding constraints |
| **Design** | A six-section spec (goal, tools, authority, checkpoints, failure modes, evals) with blockers, warnings and notes instead of a score |
| **Build** | A guided build with practice tools: one prompt per step for your coding tool, checks you report on, and honest statuses |

_Screenshots: one per stage, to be added._

## The problem

Teams reach for agents before asking whether the task needs one. Then they grant the agent authority (paying refunds, sending emails, changing records) without writing down what it may do, who approves what, or how they would know it failed. The result is either an over-built system or an under-controlled one, and usually both.

## Thesis

**Separate what to build from what it may do.** The right implementation depends on the task's structure. The right authority depends on the cost of being wrong. They are different questions and get different answers.

**Authority is a risk budget, not a feature.** More autonomy is not progress; it is spending. The app makes that spend explicit and bounded.

**The method is tool-neutral.** Validate and Design are identical for every coding tool. Only file names, folders and control wording differ between Claude Code (`CLAUDE.md`, permission settings and hooks), Codex (`AGENTS.md`, `needs_approval` and guardrails) and Grok Build (`AGENTS.md`, an approval check around each function call). Those differences live in versioned tool profiles, not in the logic.

## Validate: opinions, stated as rules

Every rule lives in one versioned configuration object, and every result is labelled a *provisional heuristic*. The thresholds below are opinions.

**Implementation**, evaluated in order:

1. Any structure answer is *Unsure* → a clarification prompt; the result is tentative and never an unqualified "build an agent".
2. Conflicting answers (steps unknown, yet nothing chooses the next step) → a clarification prompt and no recommendation.
3. Low input variability **and** low judgment, with no next-step choice → **a script**. AI would add cost and unpredictability without adding capability.
4. The system must choose its next action from intermediate results → **an agent**.
5. Steps known in advance → **a single model call** (one step) or **a fixed workflow containing AI steps** (several).
6. Steps partly known → a fixed workflow, with "unforeseen steps go to a person" listed as an assumption to confirm.

**Authority** comes from four safety scores (reversibility, consequence, verifiability, data reliability):

- The average sets a base level: 1.0–1.75 allows level 4 (autonomous), up to 2.5 level 3, up to 3.5 level 2, above that level 1 (suggest only).
- Hard caps apply afterwards. Irreversible **and** high-consequence caps at 2 (act with approval). Hard to verify **and** unreliable data caps at 1. A regulated decision (credit, financial advice, hiring, health) caps at 2 and adds a compliance note.
- The lowest result wins, and **every** binding constraint is listed, not just the first.
- An *Unknown* safety answer is treated as the worst case, and the status says **Assessment incomplete**.
- Volume and latency are signals, not gates. Low value shows a warning; it does not cap authority.

The verdict also says what would change the level, as a fact rather than a safeguard. For example: "a wrong action could be reversed after it is executed". A delay before sending is not the same thing as reversibility, and the app says so.

## Design: findings, not a score

There is no readiness score. A score invites people to trade a missing approval for a well-written goal. Instead, rules produce **blockers**, **warnings** and **notes**, each with a one-line fix and a link to the field that caused it. For example:

- **B1:** an irreversible tool with no approval
- **B4:** a timeout that proceeds when nobody approves, which bypasses the approval
- **B5:** more authority than Validate allowed
- **B6:** a "suggest only" design whose tools can still act
- **B8:** a consequential tool with no usable limit (number, unit **and** scope)
- **W5:** a metric "with a digit in it" that has no operator, target or unit

**Gates:** *Design complete* needs every required field and no open blocker. Only then does the build unlock. The panel always carries the line: *"Findings show what the design documents. Clearing them does not establish that the implementation is safe or works correctly."*

## Build: one step at a time, practice first

- Each step gives one prompt to paste into the chosen coding tool, ending with *"Stop after this step. Tell me in plain words exactly how to check it. Do not start the next step."*
- Every tool starts as a **practice version (mock)**. Irreversible tools only print `SIMULATED`.
- **Instructions ask, controls enforce.** Goals go into the instructions file. Approvals, limits and the stop mechanism are built as controls in code, and every lock step also tests for a side door: can the same action be reached through another tool?
- Steps are templates filled from the design and the tool profile. Which steps appear depends on the design: a script gets four steps, a suggest-only design drops the checkpoint and stop steps, and failure drills are numbered 10a, 10b… one per Medium or High-impact failure mode.
- Step 3 stays locked until you record the exact engine version, and its check asks you to paste what actually loaded.
- Results are labelled **Reported passed**, never "passed". The app cannot see your code, so it records your report against the project revision and says so on screen.

## Change management: dependencies and Needs recheck

Every step declares the design fields it depends on. When one of them changes, the step's prompt is regenerated, its status becomes **Needs recheck**, steps that build on it follow, and earlier notes are kept as dated history. Changes to authority, tools, approvals, limits, launch criteria or the build tool open a short review listing exactly which steps are affected. Unrelated edits leave statuses alone. Switching coding tool rechecks everything, because files and controls differ.

## The example as an architecture decision

The built-in example is *"Refund a customer when the carrier marks their parcel as lost."* It is a **fixed workflow with AI steps, not an agent**. The steps are known in advance and nothing has to choose the next one. Checking the carrier status and the order value is deterministic code. AI is only needed to read the customer's message, which may be messy or angry, and to draft the reply.

Authority comes out at **level 2, act with approval**, for two reasons that both bind: the safety average, and the cap for irreversible, high-consequence actions. A paid refund cannot be taken back, and high-value orders reach €2,000. The design starts with deliberate flaws (B1, B5, B8, W2, W3, W4). Prompt injection matters because customers write the text the AI reads. Fixing them yields a 16-step build plan.

The example is **one stored fixture**; nothing about it is hand-written into the interface. A development check runs on every page load and asserts the verdict, findings and step list for all three coding tools. Any rule or profile change that alters the example is caught.

## Advanced mode (planned)

Release 2 adds **Engineering details** to the same project:

- engineering contracts (execution, tool contracts, approval scope and expiry, data identity, context and memory, evaluation, release)
- advanced blockers
- a bounded-pilot gate, where "Not required" is accepted only with a reason

Release 1 ends at a passed simulation and a connection plan, with an entry point to this mode.

## What I cut and why

- **Hosting and accounts:** the app is a static file with local autosave. Sharing is an export, not a link.
- **Credentials:** no field asks for one, and exports warn if text resembling a key appears. Connecting real services is a written plan, read access first, not something the app does.
- **Automatic verification:** checking someone's code would need their code. Pretending to check it would be worse than not checking it.

## Known limits

- The rules are heuristics, not certification. The thresholds are opinions and are stated as such.
- The app records what you report and verifies nothing.
- Tool profiles age. Each carries a version and a last-checked date (November 2026) and should be re-checked against each vendor's documentation with every release.

## How it was built

With Claude Code, using the same paste-and-check method the app teaches. A written spec (`SPEC.md`), a short project brief (`CLAUDE.md`), then one prompt per step. Each step ended with *"stop and tell me how to check it"*, and nothing moved on until the check had been done.

## Run it

Open `index.html` in a browser. There is nothing to install or build.
