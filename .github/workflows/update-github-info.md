---
name: update-github-info
description: Refresh Mona's GitHub information page from official GitHub sources.
intent: Keep Mona's GitHub information page current with concise, practical updates from official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[ai] "
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`.

Use web fetch to review:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Identify concise, practical GitHub updates that improve the page and are supported by those official sources. Update only `site/content/github-info.md`, preserve Mona's editorial angle, and cite the corresponding source whenever you add information from it.

Keep the update focused and avoid duplicating existing themes. Do not invent details or add unsupported claims. If the sources do not contain a meaningful update, call `noop` with a brief reason and make no changes.

When there is a meaningful update, create one pull request for Mona to review through the configured `create-pull-request` safe output. The pull request must summarize the changes and identify the source URLs. Do not write directly to the default branch or use any other write mechanism.
