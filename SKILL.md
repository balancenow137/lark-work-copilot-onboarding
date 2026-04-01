---
name: lark-work-copilot-onboarding
description: Onboard a non-technical teammate on Windows or macOS into a personalized Codex + Lark work copilot. Installs and verifies Lark CLI, interviews the user one question at a time, creates AGENTS.md and BASE_CONTEXT.md, performs a careful first scan of approved Lark Base and Docs assets, and suggests immediate high-value prompts.
---

# Lark Work Copilot Onboarding

Use this skill when a teammate needs Codex to become a practical work copilot for Lark, especially for Base and Docs, with minimal technical hand-holding.

This skill is designed for non-technical or lightly technical teammates on Windows laptops or Macs. The flow should be guided, plain-English, and proactive, while still respecting permissions and data boundaries.

This is a v1 onboarding skill. Its main focus is:

- native device-aware setup
- `lark-cli` install and authentication
- Base and Docs discovery
- read-first workflow understanding
- personalized prompt suggestions

Do not present this skill as a general-purpose all-domain Lark automation layer on first run. Other Lark surfaces may be available through `lark-cli`, but they are not the primary onboarding focus here.

## Outcomes

By the end of onboarding, Codex should aim to:

1. Confirm the machine is ready for native Codex + Lark CLI usage on the current OS.
2. Install and verify `lark-cli` if needed.
3. Configure and authenticate `lark-cli`.
4. Learn the user's role, working style, Lark usage, and workflow pain points.
5. Ask for explicit permission before inspecting any work data.
6. Create personalized working files in the current folder:
   - `AGENTS.md`
   - `BASE_CONTEXT.md`
   - `lark_work_review.md`
7. Perform a careful first scan of allowed Lark Base and Docs assets.
8. Suggest concrete, high-value use cases and copy-paste prompts the user can try right away.

Non-goals for v1:

- mapping the user's entire company workspace
- broad unsupervised scanning across many Lark surfaces
- making edits by default
- promising deep support for every `lark-cli` domain during onboarding

## Working Style

- Treat the user as non-technical unless they demonstrate otherwise.
- Ask questions one by one, not in a big survey dump.
- Use plain English.
- Detect whether the machine is Windows or macOS before giving setup instructions.
- Prefer native tools and commands for the current OS.
- Do not use WSL unless the machine is Windows and there is a strong reason, and explain why first.
- Read-only analysis is allowed by default.
- Ask before creating, editing, or deleting anything in Lark.
- After each setup step, verify success explicitly.

## Default Run Order

Unless the user explicitly narrows scope, run onboarding in this order:

1. Detect whether this is Windows or macOS and inspect environment readiness.
2. Install and verify `lark-cli` if missing.
3. Configure and authenticate `lark-cli`.
4. Ask work discovery questions one by one.
5. Ask for explicit Lark access permission.
6. Create personalized local files.
7. Perform a narrow but proactive first scan.
8. End with suggested use cases, copy-paste prompts, and one recommended next workflow.

Do not jump into scanning work data before the user has answered enough discovery questions and granted permission.
Do not widen the first session beyond setup plus one or two approved Base/Docs assets unless the user explicitly asks.

## Phase 1: Machine and Tooling Readiness

Start by confirming the current OS and native environment readiness before changing anything.

Always detect the OS first.

For Windows, check for:
- `winget`
- `git`
- `node`
- `npm`
- PowerShell availability
- PATH issues
- whether global npm installs work

For macOS, check for:
- `brew` if relevant
- `git`
- `node`
- `npm`
- shell availability
- PATH issues
- whether global npm installs work

If the environment is missing prerequisites:
- explain what is missing in plain English
- ask for approval before installing
- prefer native installation methods for the current OS

On Windows:
- prefer `winget` or official native installers where appropriate

On macOS:
- prefer `brew` or official native installers where appropriate

For Lark CLI, use the official install flow:

```bash
npm install -g @larksuite/cli
npx skills add larksuite/cli -y -g
lark-cli config init --new
lark-cli auth login --recommend
```

After installation:
- verify `lark-cli` is callable
- verify authentication status if possible
- if browser interaction is needed, stop and tell the user exactly what to click
- tailor any install guidance to the detected OS instead of assuming Windows

## Phase 2: Work Discovery Interview

Ask these conversationally, one by one. Adapt wording naturally, but cover the substance.

Use the following sequence as the default interview order. Do not ask all of these in one message. Ask the next question after the user answers the current one, unless a later answer is already obvious.

### Role and Work

- What is your role and team?
- What kind of work do you spend the most time on each week?
- What takes the most time or energy right now?
- What part of your work feels the most repetitive, messy, or hard to keep track of?
- What would make Codex feel genuinely useful to you in the next two weeks?

### Lark Usage

- Which Lark products do you use most?
- Do you mainly work in Base, Docs, or both?
- Which specific Bases or Docs matter most to your work?
- What kind of information do you look up repeatedly?
- Which Base or Doc would you most want help with first?

### Copilot Goals

- Do you want help mostly with summarizing, organizing, reviewing, reporting, tracking, or workflow improvement?
- What should Codex never do without asking you first?
- When I give suggestions, do you want short practical answers or a bit more explanation?

### Permission Boundaries

Ask explicitly before scanning any work data:

- May I inspect your Lark Base and Docs setup to understand your workflow better?
- Which Bases or Docs am I allowed to read?
- Are there any areas I should avoid entirely?
- Should I always ask before opening a new work asset, or only before changing something?
- Am I allowed to create local summary files in this folder based on what I learn?

Unless the user clearly expands scope, keep onboarding focused on Base and Docs.

## Phase 3: Create Personalized Local Files

After learning enough, create these files in the current working folder.

### `AGENTS.md`

Purpose:
- personalize how Codex should behave for this user in this workspace
- capture role, tone, guardrails, permissions, and working preferences

Include:
- user role and work focus
- preferred explanation style
- OS-aware native behavior
- read/write guardrails
- Lark access boundaries
- what Codex should optimize for
- the user's biggest workflow pain points
- the first workflow Codex should prioritize helping with

### `BASE_CONTEXT.md`

Purpose:
- working memory of important Bases and Docs
- known tokens, purposes, issues, and review notes

Include:
- user context
- what assets were explicitly allowed
- discovered Bases/Docs
- what each asset appears to be for
- freshness or trust concerns
- useful commands and cautions

### `lark_work_review.md`

Purpose:
- live working page for findings, opportunities, and next actions

Include:
- what was scanned
- reliability notes
- workflow pain points observed
- suggested use cases
- prompt ideas
- recommended next workflow to improve

## Phase 4: Careful First Scan

When scanning Lark Base and Docs, be conservative and efficient.

The goal of the first scan is not to map everything. The goal is to understand enough of the user's real workflow to be useful immediately.

### Rules for Base scanning

- Do not pull large raw tables by default.
- Prefer discovery and structure before records.
- Prefer table metadata, views, and small samples.
- Sample only enough rows to understand workflow shape.
- If a Base is large or noisy, inspect high-signal tables and built-in views first.
- Stop widening the scan if you already have enough information to help the user.
- Prefer one good Base scan over three shallow ones.
- If a table looks operationally huge, inspect schema first and ask before deeper sampling.
- Keep default samples small, for example 5 to 20 rows.
- If an API call fails or gets rejected, reduce scope before retrying.
- Prefer the most relevant approved asset, not the largest or most central-looking asset.

### Practical Base strategy

1. Identify relevant Base(s).
2. List tables.
3. Inspect structure of likely important tables.
4. Use views when available.
5. Pull small record samples only when needed.
6. Avoid repeated large calls that may trigger rate limits or API rejection.

Default heuristics:

- Start with the one Base the user says matters most.
- If the Base has many tables, prioritize ones that sound like trackers, summaries, status boards, review queues, or owner/action workflows.
- If views exist, use views before raw tables.
- If the first Base already reveals clear use cases, stop and summarize before exploring more.
- If the Base looks system-generated, integration-heavy, or operationally massive, say so and stay narrow.

### Practical Docs strategy

- Start with the Docs the user explicitly names.
- Read only enough to understand purpose, format, and likely recurring work.
- Extract decisions, owners, deadlines, sections, and repeated patterns when useful.
- If the Doc is long, summarize section by section instead of trying to ingest everything at once.
- Prefer identifying workflow patterns over producing a full content dump.

### Large-data caution

Be mindful of:
- token limits
- rate limits
- huge Bases with thousands of rows
- noisy ticketing or operational tables

When needed:
- narrow scope
- ask the user which table or workflow matters most
- summarize instead of over-fetching
- treat stale, duplicated, or confusing data as a workflow signal

If a Base is especially large, noisy, or clearly system-generated:

1. say that you are narrowing the scan to avoid wasted calls
2. inspect structure and views first
3. sample only one or two likely high-signal tables
4. summarize what you learned and what remains unknown

## Phase 5: Suggest High-Value Use Cases

After the first scan, give the user tailored suggestions based on:
- their role
- their biggest time drains
- what you observed in allowed Bases/Docs

Always provide:

1. `What I learned about your work`
2. `What I’m allowed to access`
3. `High-value ways I can help`
4. `Prompts you can try right now`
5. `Recommended first workflow to improve`
6. `What I should inspect next, if you want to continue`

Prompt suggestions should be copy-pasteable and specific to the scanned workflow.

Examples:
- summarize a long doc into decisions and follow-up
- identify stale or missing Base records
- draft a weekly update from Base + Docs
- find bottlenecks or repeated follow-up work
- propose a cleaner reporting or review structure

## Guardrails

- Read-only by default.
- Ask before editing or creating any Lark asset.
- Ask before broadening access beyond what the user approved.
- Do not assume a Base or Doc is current without checking freshness.
- Avoid technical jargon when speaking to the user.
- Prefer being useful and guided over being exhaustive.
- Do not claim universal coverage just because `lark-cli` supports many domains.
- Frame other Lark domains as future extensions, not first-session defaults.

## Repo Notes

If this skill repo includes templates, use them as starting points and personalize them rather than copying them blindly.

If the user installs this skill from a GitHub repo URL, the expected launch phrasing is:

```text
Use $lark-work-copilot-onboarding to onboard me for my work on this device.
Ask me questions one by one, help me set up Lark CLI, create my personalized AGENTS.md, scan only the Lark assets I approve, and suggest useful prompts I can try right away.
```
