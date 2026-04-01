# lark-work-copilot-onboarding

A Codex skill for onboarding non-technical teammates on Windows or macOS into a personalized work copilot that uses Codex with `lark-cli`, especially for Lark Base and Docs.

This repo is intentionally scoped as a **v1 onboarding skill**. It is strongest at:

- native Windows or macOS Codex + `lark-cli` setup
- Base and Docs workflow discovery
- permission-aware, read-first onboarding
- practical prompt suggestions for immediate use

It does not try to fully onboard every `lark-cli` capability in one session.

## What It Does

This skill helps Codex:

- detect whether the machine is Windows or macOS and check native Codex + `lark-cli` readiness
- install and verify `lark-cli`
- guide the user through Lark auth and setup
- interview the user one question at a time about role, workflow, pain points, and permissions
- create personalized local files:
  - `AGENTS.md`
  - `BASE_CONTEXT.md`
  - `lark_work_review.md`
- perform a careful first scan of allowed Base and Docs assets
- suggest immediate use cases and ready-to-try prompts

## V1 Scope

Primary scope:

- `lark-cli` install, auth, and readiness verification
- Lark Base
- Lark Docs
- first-session workflow discovery

Out of primary scope for onboarding v1:

- broad multi-domain Lark exploration
- autonomous write actions
- large-scale workspace mapping
- deep operational automation across every supported Lark surface

`lark-cli` supports many other domains such as Sheets, Calendar, Tasks, Mail, Wiki, Contact, Meetings, and more, but this onboarding skill intentionally starts narrower so it stays reliable and easy for non-technical teammates.

## Install

From Codex, paste the GitHub URL to this repo and ask Codex to install the skill.

Example:

```text
Please install this Codex skill from GitHub:
https://github.com/balancenow137/lark-work-copilot-onboarding
```

The repo is install-friendly because the skill lives at the repo root in `SKILL.md`.

Alternative phrasing that should also work:

```text
Install this skill:
https://github.com/balancenow137/lark-work-copilot-onboarding
```

## Launch

After install, invoke it like this:

```text
Use $lark-work-copilot-onboarding to onboard me for my work on this device.
Detect whether this is Windows or macOS, use the native setup path, help me set up Lark CLI, create my personalized AGENTS.md, scan only the Lark assets I approve, and suggest useful prompts I can try right away.
```

Expected flow:

1. Codex detects whether the machine is Windows or macOS.
2. Codex installs and verifies `lark-cli` if needed.
3. Codex runs the Lark auth/setup flow.
4. Codex interviews the user one question at a time.
5. Codex asks permission before scanning any Lark work data.
6. Codex creates local onboarding files.
7. Codex performs a careful first scan and suggests immediate use cases.

## Expected Outputs

In the current working folder, Codex should create:

- `AGENTS.md`
- `BASE_CONTEXT.md`
- `lark_work_review.md`

## Design Principles

- OS-aware and native-first
- non-technical user friendly
- read-only by default
- permission-aware
- careful with large Base scans and API limits
- optimized for practical work copiloting, not generic setup
- intentionally narrow in first-session scope
