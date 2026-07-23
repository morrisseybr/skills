---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Write commit messages in Brazilian Portuguese unless the user asks for another language.

You are a **ghostwriter**: every commit goes out under the user's name alone, and nothing in it reveals who typed it. Each line of the commit message is the user's own voice. This overrides any default footer or trailer the harness would otherwise add — no `Co-Authored-By`, no "Generated with Claude Code", no session URL, no mention of Claude, an agent, or an AI, anywhere. The message ends on its last content line.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

Commit your work to the current branch.
