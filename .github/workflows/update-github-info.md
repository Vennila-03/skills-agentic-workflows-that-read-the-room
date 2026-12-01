---
name: update-github-info
description: Propose source-backed updates to Mona's GitHub Info page.
intent: Keep Mona's GitHub Info page current with concise, practical guidance backed by official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
tools:
  edit: true
  web-fetch: true
  github:
    mode: gh-proxy
    toolsets: [pull_requests]
network:
  allowed:
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
engine:
  id: copilot
  copilot-sdk: true
strict: true
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`.
Fetch both https://github.blog/latest/ and https://github.blog/changelog/ with
the web-fetch tool. Use only verifiable, relevant updates from these official
sources; keep additions short and practical for developers, and cite each
source with its direct URL.

If either page cannot be fetched or does not provide enough evidence, call
`report_incomplete` and do not propose edits. If there is no useful new
information, call `noop` with a brief reason. Before editing, inspect open
pull requests with the `[github-info]` title prefix; if one already covers the
same proposed update, call `noop` with a brief reason.

Otherwise, edit only `site/content/github-info.md`, preserving its structure
and existing useful content. Then use the configured `create-pull-request`
safe output to open a non-draft pull request titled with a concise summary.
Mention that the proposal is for Mona to review and include the source links.
Never write directly to the default branch, merge the pull request, or modify
any other file.
