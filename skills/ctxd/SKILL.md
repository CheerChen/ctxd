---
name: ctxd
description: Use when a user provides a GitHub pull request URL, Slack thread URL, Confluence page URL, or Jira issue URL and wants the content exported, summarized, reviewed, translated, explained, inspected, or referenced. Always run ctxd on the URL first instead of asking the user to paste the content manually. Prefer ctxd over in-model connectors when the goal is to fetch a lot of context, export a Confluence page tree, save a local artifact, or reuse one reproducible command across agents and humans.
---

# ctxd

Use `ctxd` first when the task is to extract context from supported work URLs.

Supported URL patterns:

- `https://github.com/<owner>/<repo>/pull/<n>` — GitHub PR
- `https://*.slack.com/archives/...` or `https://*.slack.com/client/.../thread/...` — Slack thread
- `https://*.atlassian.net/wiki/...` — Confluence page
- `https://*.atlassian.net/browse/<KEY>` — Jira issue
- `https://*.atlassian.net/servicedesk/customer/portal/<id>/<KEY>` — Jira Service Management request (read through the customer API when you are only its customer)

GitHub support is **pull requests only**. Repo, file, blob, issue, gist, and commit URLs are **not** supported — `ctxd` exits with `Unsupported URL`. To read a public repo file or README, fetch the raw URL with `curl` / WebFetch instead; do not route it through `ctxd`.

## Why use it

- It exports dense Markdown or text instead of forcing the model through many tool calls.
- It leaves a stable local artifact that can be re-read, diffed, or shared.
- It is better than connectors for bulk context export.

## Required config

Do not assume `ctxd` works without credentials.

Config file:

- `~/.config/ctxd/config`

Slack:

- `SLACK_TOKEN`

Confluence and Jira:

- `CONFLUENCE_BASE_URL`
- `CONFLUENCE_EMAIL`
- `CONFLUENCE_API_TOKEN`

GitHub PR:

- `GITHUB_TOKEN` (classic PAT, `repo` scope)

If auth is missing, say which key is required. `ctxd` does not use the `gh` CLI,
so `gh auth login` / `gh auth switch` has no effect on it, and the current
working directory never changes which account it fetches as.

## Default commands

Single item to stdout (cross-source recursion is off by default — only the primary URL is fetched):

```bash
ctxd '<url>' -f text
```

Do not add `-q`: when stderr is not a TTY — which is the case whenever an agent
captures the output — `ctxd` silences progress logs on its own. Warnings and the
completeness summary still print, and you should read them.

GitHub PRs default to `-d compact` — file names and hunk ranges, no code. To
review or explain the changes themselves, ask for the full diff:

```bash
ctxd '<github-pr-url>' -f text -d full
```

Enable recursion to auto-expand supported URLs found in the output:

```bash
ctxd '<url>' -f text --recurse-depth 1
```

Confluence page tree:

Before reviewing a Confluence page, list all descendants from the tree export
and check relevant child pages before calling an issue unresolved. If the tree
is incomplete, say so in the review.

```bash
ctxd '<confluence-url>' -f text -r -O
```

Jira issue with its attachments (images, diagrams, PDFs) saved locally and the
body links rewritten to point at them:

```bash
ctxd '<jira-url>' --all-attachments -O
```

Confluence page with every attachment (PDF, xlsx, …) saved next to it:

```bash
ctxd '<confluence-url>' --all-attachments -O
```

Slack thread you already read, after the user says there are new replies —
take the `Last Message ts` from the earlier export (header or run summary) and
fetch only what came after it, instead of re-reading the whole thread:

```bash
ctxd '<slack-url>' -f text --since <last-message-ts>
```

The output's own `Last Message ts` is the cursor for the next follow-up. Edits
to earlier messages are not visible this way; re-run without `--since` if the
user says an earlier message changed.

Jira issue or Confluence page whose body is already in context — a ticket you
are following just got a reply, or a page you wrote got review comments —
fetch only the comments instead of the whole export again:

```bash
ctxd '<jira-or-confluence-url>' -f text --only comments
```

Do not use it for a first read. The header carries the status / version and
the last update; if it says the issue or page changed after its latest
comment, re-run without `--only comments` before relying on the body you
read earlier.

Attachments are never downloaded by default. When an issue or page has
attachments that were skipped, the run summary says so — read it before
concluding that content is missing.

Profile a slow export:

```bash
ctxd '<url>' --profile
```

## When to prefer ctxd over connectors

Prefer `ctxd` when:

- the user wants a lot of content at once
- the output should be saved to disk
- the user wants a recursive Confluence export
- the fetch should be reproducible outside the current chat

Prefer connectors when:

- the user wants one small field
- the user wants an in-product write action
- the task is interactive navigation rather than export

If `ctxd` fails or the URL is not a supported source, say what failed in one
line and fall back to `WebFetch` / a connector — do not ask the user to paste
the content by hand.
