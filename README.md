# Agent Blueprint

**Live app: https://agent-blueprint-weld.vercel.app**

Agent Blueprint is a single-page web app that helps a team decide **what to build** for an AI task and **how much it may do on its own**. It then walks them through building it with practice tools, one checked step at a time, in Claude Code, Codex or Grok Build.

It is one static `index.html`: plain HTML, CSS and JavaScript, no build step, no backend and no network calls.

| Stage | What you get |
| --- | --- |
| **1. Assess task** | Two separate answers. **Recommended:** a script, a single model call, a fixed workflow with AI steps, or an agent. **Permissions:** from "suggest only" to "acts on its own". Each comes with its reasons. |
| **2. Define behavior** | A six-section spec: Goal, Tools, Permissions, Approvals, Risks and Tests. Instead of a score, it gives a to-do list of missing information, blocking risks and suggestions. |
| **3. Build and test** | A guided build with practice tools: one prompt per step for your coding tool, checks you report on, and honest statuses. |

_Screenshots: one per stage, to be added._

## The problem

Teams reach for agents before asking whether the task needs one. Then they grant the agent authority (paying refunds, sending emails, changing records) without writing down what it may do, who approves what, or how they would know it failed. The result is either an over-built system or an under-controlled one, and usually both.

## Thesis

**Separate what to build from what it may do.** The right approach depends on the task's structure. The right permissions depend on the cost of being wrong. They are different questions and get different answers.

**Permission is a risk budget, not a feature.** More autonomy is not progress; it is spending. The app makes that spending explicit and bounded.

**The method is tool-neutral.** Assess and Define are identical for every coding tool. Only file names, folders and control wording differ:

| Coding tool | Instructions file | How approval is enforced |
| --- | --- | --- |
| Claude Code | `CLAUDE.md` | Permission settings and hooks |
| Codex | `AGENTS.md` | `needs_approval` and guardrails |
| Grok Build | `AGENTS.md` | An approval check around each function call |

These differences live in versioned tool profiles, not in the logic.

## Assess your task: opinions, stated as rules

The questions are written in plain language, and every point on every rating has a meaning. "How bad is a mistake?" runs from *Trivial* through *Recoverable cost* to *Severe financial, legal or reputational harm*. **Not sure** is always a valid answer. The 1–5 scores behind these answers stay internal.

Nothing is pre-filled. An untouched rating is never treated as a reviewed fact. The likely approach appears once the task questions are answered. The permission level waits until every risk question has an answer.

Every rule lives in one versioned configuration object, and every result is labelled a planning estimate, not a safety assessment. The thresholds below are opinions.

**Approach**, evaluated in order:

1. **A "Not sure" structure answer:** a clarification prompt appears. The result is tentative and is never an unqualified "build an agent".
2. **Conflicting answers** (the steps are unknown, yet nothing chooses the next step): a clarification prompt appears, with no recommendation.
3. **Low input variety and little judgment, with no next-step choice:** **a script.** AI would add cost and unpredictability without adding capability.
4. **The next step depends on what it finds:** **an agent.**
5. **The steps are known in advance:** **a single model call** for one step, or **a fixed workflow with AI steps** for several.
6. **The steps are partly known:** a fixed workflow, with "unforeseen steps go to a person" listed as an assumption to review.

**Permissions** come from four risk ratings: whether a mistake can be undone, how bad it would be, how easy the result is to check, and how reliable the information is.

- **Base level:** the average of the four ratings sets it.
  - 1.0 to 1.75 allows level 4, which acts on its own.
  - Up to 2.5 allows level 3.
  - Up to 3.5 allows level 2, which needs approval.
  - Above that, level 1: suggest only.
- **Hard caps** apply afterwards:
  - Can't be undone **and** a serious consequence caps at level 2.
  - Hard to check **and** unreliable data caps at level 1.
  - A regulated decision (credit, financial advice, hiring, health) caps at level 2 and adds a compliance note.
- **The lowest result wins,** and **every** limiting rule is listed, not just the first.
- **"Not sure"** counts as the worst case, and the result is marked provisional.
- **Volume and latency are signals, not gates.** Low value shows a warning; it does not cap permissions.

The result reads as **Recommended** and **Permissions**, with **Why** and **How this was calculated** collapsed underneath. It says what would change the level as a fact, never as a safeguard: for example, "a wrong action could be reversed after it is executed". A delay before sending is not the same as reversibility, and the app says so.

## Define behavior: a to-do list, not a score

There is no readiness score. A score invites people to trade a missing approval for a well-written goal.

Instead, the design is split into six short sections, shown one at a time:

| Section | What it holds |
| --- | --- |
| Goal | The goal and a success metric written as one sentence |
| Tools | Each tool's name, what it does, impact, and whether it acts or only suggests |
| Permissions | The level, budget caps and who can stop it |
| Approvals | Checkpoints and what happens if nobody answers |
| Risks | What could go wrong, how you'd notice, and what you'd do |
| Tests | Tests before launch and monitors after it |

Repeated items collapse into one-line summaries, so you edit one at a time, for example "issue_refund · Irreversible · One person approves · Up to 2000 EUR per action". Approval and limit fields appear only for tools that change something.

A side panel keeps a running to-do list in three groups:

- **Information needed:** each item names its field, for example *Tool “send_reply”: choose who approves it*. Clicking it opens the right section with the cursor in that field.
- **Blocking risks:** written as actions with a link, for example *“issue_refund” can't be undone and has no approval → Set approval*. The underlying rule codes stay under *Details*:
  - **B1:** an irreversible tool with no approval
  - **B4:** a timeout that skips a required approval
  - **B5:** more permission than the assessment allows
  - **B6:** a suggest-only design that can still act
  - **B8:** a consequential tool with no usable limit
- **Suggestions:** for example *Add a prompt-injection risk*, or *Make the success metric measurable*. A metric with a digit in it but no comparison, target or unit doesn't count as measurable.

**Gate:** the button reads **Check design** until every required field is filled and no blocking risk is left. Then it reads **Open build plan**. The panel always carries the line: *"Findings show what the design documents. Clearing them does not establish that the implementation is safe or works correctly."*

## Build with practice tools: one step at a time

The screen is a workspace for the current step: the phase, one progress count ("4 of 16 steps reported complete"), then the step itself.

- **Each step:** one prompt to paste into your coding tool, a short checklist, and a **Mark step complete** button. The full step list sits in a collapsible outline. Later steps can be previewed but not checked.
- **Every prompt ends with** *"Stop after this step. Tell me in plain words exactly how to check it. Do not start the next step."*
- **Practice versions first.** Every tool starts as a mock, and irreversible tools only print `SIMULATED`.
- **Instructions ask, controls enforce.**
  - Goals go into the instructions file.
  - Approvals, limits and the stop are built as controls in code.
  - Every lock step also tests for a side door: can the same action be reached through another tool?
- **Steps follow the design.**
  - A script gets four steps.
  - A suggest-only design drops the approval-checkpoint and stop steps.
  - Failure drills are numbered 10a, 10b and so on, one per Medium or High-impact risk.
- **Step 3 stays locked** until you record the exact engine version. Its check asks you to paste what actually loaded.
- **Results are labelled Reported passed,** never just "passed". The app cannot see your code, so it records your report against the project revision and says so beside the button.

## Change management: dependencies and Needs recheck

Every step declares the design fields it depends on. When one of them changes:

- the step's prompt is regenerated
- its status becomes **Needs recheck**, and steps that build on it follow
- earlier notes are kept as dated history

Edits to permissions, tools, approvals, limits or launch criteria open a short list of exactly which steps are affected. Changing the coding tool shows that list **before** applying it, and you can cancel. Unrelated edits leave statuses alone.

## The example as an architecture decision

The built-in example is *"Refund a customer when the carrier marks their parcel as lost."*

**It is a fixed workflow with AI steps, not an agent.** The steps are known in advance and nothing has to choose the next one. Checking the carrier status and the order value is deterministic code. AI is only needed to read the customer's message, which may be messy or angry, and to draft the reply.

**Permissions come out at level 2: approval required before consequential actions.** Two rules both bind:

- the average of the risk ratings
- the cap for actions that can't be undone and have a serious consequence: a paid refund cannot be taken back, and high-value orders reach €2,000

**The first draft has deliberate flaws:** B1, B5, B8, W2, W3 and W4. Prompt injection matters because customers write the text the AI reads. The tour shows the first draft and the fixed design side by side. Fixing the flaws yields a 16-step build plan.

**The example is one stored fixture;** nothing about it is hand-written into the interface. A development check runs on every page load and asserts the recommendation, findings and step list for all three coding tools, so any rule or profile change that alters the example is caught.

You can take the two-minute read-only tour (**How it works**) or open an editable copy (**Try an example**). The copy never touches your own project.

## Designed after a usability review

A copy, UX and UI review of the live app changed how the same logic is presented:

- **Plain questions and meaningful scales**, replacing abstract labels and bare 1–5 numbers.
- **No pre-filled answers.** An untouched form used to reach "Complete".
- **One decision at a time:**
  - a provisional approach before the risk questions
  - one Define section and one open item at a time
  - one active Build step
- **Action-oriented findings.** Missing information is named by field, and rule codes are tucked away.
- **Labels that predict what happens.** "Request simulation" became **Check design** and **Open build plan**, because nothing runs in the app.
- **An explicit Mark step complete,** instead of moving on as soon as the last box is ticked.
- **A quieter visual system:**
  - one page surface and fewer borders
  - one accent colour, with red for blocking and amber for caution
  - small icons instead of emoji
  - dark mode
  - full keyboard use, with no horizontal scroll at 375 px wide

## Engineering details (planned)

Release 2 adds **Engineering details** to the same project:

- engineering contracts: execution, tool contracts, approval scope and expiry, data identity, context and memory, evaluation, and release
- advanced blockers
- a bounded-pilot gate, where "Not required" is accepted only with a reason

Release 1 ends at a passed simulation and a connection plan, with an entry point to this mode.

## What I cut and why

- **Hosting and accounts:** the app is a static file that saves on your device. Sharing is a download, not a link. The **Project** menu offers a readable spec, a build guide and a restorable backup file.
- **Credentials:** no field asks for one, and downloads warn if text that looks like a key appears. Connecting real services is a written plan, read access first, not something the app does.
- **Automatic verification:** checking someone's code would need their code. Pretending to check it would be worse than not checking it.

## Known limits

- The rules are heuristics, not certification. The thresholds are opinions and are stated as such.
- The app records what you report and verifies nothing.
- Tool profiles age. Each carries a version and a last-checked date (November 2026). They should be re-checked against each vendor's documentation with every release.

## How it was built

With Claude Code, using the same paste-and-check method the app teaches. There was a written spec (`SPEC.md`), a short project brief (`CLAUDE.md`), and then one prompt per step. Each step ended with *"stop and tell me how to check it"*, and nothing moved on until the check had been done. The usability review was then applied the same way, one fix at a time, before the remaining items went in together.

## Run it

Open `index.html` in a browser. There is nothing to install or build.
