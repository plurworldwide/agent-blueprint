# Agent Blueprint

Agent Blueprint is a single-page static web app.

The full specification is in SPEC.md.

## Hard constraints

- One `index.html` file.
- Plain HTML, CSS and JavaScript only.
- No build step.
- No network calls.
- No backend.

## Working rules

- Before each task, read only the section of SPEC.md named in my prompt.
- Do one step at a time.
- Stop after each step and tell me how to check it.
- Never start the next step on your own.
- Ask before adding any new file.
