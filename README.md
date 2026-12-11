# Agent Blueprint

**Live app: https://agent-blueprint-weld.vercel.app**

Agent Blueprint helps people who aren't AI specialists design an AI agent and get it built. You answer short questions, one per screen. The app writes a complete specification and tells you exactly what to paste into Claude Code, Codex or Grok Build, which then build the agent.

It is one static `index.html`: plain HTML, CSS and JavaScript, no build step, no backend and no network calls. Your answers stay in your browser.

## How it works

1. **Answer about 25–30 questions** (about 15 minutes). Each shows one example answer. The questions adapt to your answers: a scheduled agent is asked when to run, an agent that can spend money is asked which actions need your OK, and a researcher is asked which sources to trust.
2. **Check your answers** on one page.
3. **Get your specification.** It contains:
   - **SPEC.md:** the job, inputs, outputs with an example of a perfect result, actions, limits, risks with safeguards, tests, and build phases, each with a "Done when" check.
   - **A short brief:** CLAUDE.md or AGENTS.md.
   - **A first message to paste,** plus step-by-step instructions for your tool.

## The idea

**The spec checks itself.** Agent Blueprint can't watch the build, so every phase in the spec ends with a check the coding tool must run and pass before it moves on. The spec also tells the tool to show you a real result early.

**Universal questions.** One question set covers eight kinds of agent: researcher, watcher, service, back-office, personal assistant, chat, data analyst and team of agents.

**Only the build steps that apply.** The build phases are chosen from your answers. A read-only agent gets no simulated payments or approval steps. An agent that can refund money gets both. An agent that builds one complete result, such as a handbook, must build all of it before weekly updates start.

**Rules in code, not just in words.** Limits, never-do rules and approvals must be enforced in code or tool settings, with a failure drill for every risk you tick.

## Tested end to end

An **Invoice Checker** was specified in the live app, built in Claude Code from the generated spec, and run on 10 practice invoices with planted errors. It sorted all 10 correctly and read "1,200.00" and "850,50" correctly. It ignored an instruction hidden inside an invoice, didn't guess a missing purchase order, and couldn't change its own input files. More than 100 invoices were refused. The test also found weaknesses in the generated spec, which release 2 fixed (see SPEC.md).

## Files

- `index.html`: the app
- `SPEC.md`: the product spec (release 2)
- `CLAUDE.md`: the working rules used to build it with Claude Code

## Run it

Open `index.html` in a browser. There is nothing to install or build.
