# Lark Base Context Memory

Last updated: `<fill date>`
Owner context: `<fill user name or role>`
Purpose: reusable working memory so future Codex sessions do not need to rediscover the same Lark landscape from scratch.

## How To Use This File

- Read this file before exploring Lark assets again.
- Use it as a starting map, not absolute truth.
- Re-verify live information before making recommendations.
- Treat stale, duplicated, or confusing data as a workflow signal.

## User Context

- Role: `<fill role>`
- Team: `<fill team>`
- Main work focus: `<fill>`
- Main Lark tools: `<fill>`
- Biggest time drains: `<fill>`

## Environment Notes

- OS: `<fill Windows | macOS>`
- Native setup preference: `<fill>`
- Important local setup notes: `<fill>`

## Permission Summary

- Allowed to inspect: `<fill>`
- Not allowed to inspect: `<fill>`
- Read-only by default: `yes`

## Known Bases And Docs

### `<asset name>`

- Type: `<Base | Doc>`
- Token or link: `<fill if known>`
- Purpose: `<fill>`
- Why it matters: `<fill>`
- Known issues: `<fill>`
- Freshness/trust notes: `<fill>`

## Workflow Signals Observed

- `<fill signal 1>`
- `<fill signal 2>`
- `<fill signal 3>`

## Suggested Default Review Order

1. `<fill>`
2. `<fill>`
3. `<fill>`

## Useful Commands

### Configure and log in

```bash
lark-cli config init --new
lark-cli auth login --recommend
```

### Resolve wiki-backed Base

```bash
lark-cli wiki spaces get_node --as user --params '{"token":"<wiki_token>"}'
```

### Get Base info

```bash
lark-cli base +base-get --as user --base-token <base_token>
```

### List tables

```bash
lark-cli base +table-list --as user --base-token <base_token> --offset 0 --limit 50
```

### Inspect table structure

```bash
lark-cli base +table-get --as user --base-token <base_token> --table-id <table_id>
```

### Read a small sample of records

```bash
lark-cli base +record-list --as user --base-token <base_token> --table-id <table_id> --offset 0 --limit 20
```

## Caution

- Do not assume a familiar asset is current.
- Prefer narrow, useful reads instead of big raw pulls.
- Ask before editing any Base or Doc.
