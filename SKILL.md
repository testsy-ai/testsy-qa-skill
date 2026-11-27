---
name: testsy-qa
description: Run plain-language end-to-end tests of a website, iPhone, iPad or Android app from Claude Code, Cursor or Codex through the Testsy MCP server, and get back each check's result, the value it saw, and a video as proof.
license: MIT
version: 1.0.0
author: testsy-ai
tags: [ai-testing, e2e, mobile-testing, mcp, plain-english]
testingTypes: [e2e, regression, smoke]
languages: [typescript, javascript, python, swift, kotlin]
domains: [web, mobile]
agents: [claude-code, cursor, codex]
---

# Testsy QA: let your coding agent check its own work

Use this skill when you (the coding agent) have just built or changed a user-facing flow and need evidence that it works the way a user would see it: sign-up and email confirmation, sign-in, password reset, checkout, onboarding, a form, a mobile first launch. Use it before telling the user a task is "done".

Do not use it for unit tests, type checks or API-only checks with no screen; run those with the project's own tools.

## Connect

1. Add the Testsy MCP server to your agent (setup for Claude Code, Cursor and Codex: https://testsy.dev/docs/mcp/).
2. The first tool call asks for a Testsy sign-in (OAuth) or a workspace API key. New accounts get 10 free tests, no card.

## Workflow

1. `list_projects`: find the project for this site or app (or `create_project` with its URL).
2. `plan_test`: describe the flow in one plain sentence, for example "sign up with a new email, open the confirmation email and land on the dashboard". Show the plan to the user, answer its questions, and revise it (pass the plan back with your change) until it matches what was asked.
3. `create_test` with the confirmed plan (or reuse one from `list_tests`).
   - Sign-in details: store them with `add_credential`. Never put a password in the test text.
   - Files the flow uploads: `add_test_file`.
   - Mobile apps: `list_builds` shows uploaded builds; pass `platform` and `appId`. For a new build, call `find_build` first (by sha256) and only then `create_build_upload`, running the command it returns in a shell. Never pass file bytes as tool arguments.
4. `run_test`: hand the user the `watchUrl` so they can watch it live.
5. `wait_run`: repeat until `final` is true (each call waits up to 55 s). Do not poll `get_run` every few seconds.
6. Read every check: its result and its reason, including the actual value it saw. A failed or uncertain check means the work is not done: fix the cause and run again.
7. `create_share_link`: send the user the proof (video and checks) with your summary.

## Good test sentences

- One user goal per test, written the way a user would describe it.
- Name what must be true at the end: "the order total shows $24.00", "the item is still there after relaunching the app".
- For sign-up with email verification, include it in the sentence: the run can follow the journey from the form to the verified account (https://testsy.dev/docs/).

## Keep it running

- `create_schedule` runs a test nightly against production.
- Run the same tests on every preview deploy (GitHub Action and CLI: https://testsy.dev/docs/).
