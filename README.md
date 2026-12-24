<div align="center">
  <img src="./app_icon.png" alt="The One app icon" width="96" />

  <h1>The Zeroth Docs</h1>

  <p>
    <strong>The public bilingual documentation repository for The One Desktop.</strong>
  </p>

  <p>
    <strong>English</strong>
    |
    <a href="./README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://the-zeroth.com">Website</a>
    |
    <a href="https://github.com/the-zeroth/the-zeroth-docs/releases">Releases</a>
  </p>
</div>

---

## Purpose

This repository maintains the public bilingual documentation for The One Desktop on The Zeroth website.

It contains user-facing documentation, release notes, screenshots, and demo videos. It does not contain product source code, private infrastructure, internal implementation details, secrets, or deployment-only configuration.

## Documentation Structure

The canonical documentation lives under `content/docs/en` and `content/docs/zh`. Both languages use the same slugs so the website can switch languages without route drift.

```text
content/docs
+-- en/                              English documentation
|   +-- meta.json                    The sidebar: its sections and the order of pages
|   +-- index.mdx                    Welcome
|   +-- start/                       Quick start, models and pricing, Linux server,
|   |   |                            when something goes wrong
|   |   `-- release-notes/           One page per release line
|   +-- the-one-app/                 Using The One
|   |   +-- main-assistant.mdx …     Main assistant, matters, needs you, working groups,
|   |   |                            Panorama, triggers, phone channel, browser, weekly
|   |   |                            report, action log
|   |   +-- your-own-group.mdx       Making a group of your own, step by step
|   |   +-- evolution.mdx            The nightly review and the lab
|   |   +-- official-groups/         One page for each official working group
|   |   +-- capabilities/            Models, roles, Skills and prompts, MCP, Plugins,
|   |   |                            templates, adding and sharing groups, Atlas, Spaces,
|   |   |                            memory
|   |   `-- settings/                Settings, Model connections, All runs
|   `-- multi-agent-architecture/    The ideas behind it
|       +-- single-agent/            How one Agent works
|       +-- evolution/               When another Agent is worth it
|       +-- a-genetic-engineering/   A team written down in full
|       `-- prolifera-engineering/   A team that grows while it works
`-- zh/                              Chinese documentation, same slugs
```

The sidebar follows what a reader wants to do, not the folders: `meta.json` at the root of each language lists pages by path. A page that no `meta.json` lists stays reachable at its address but is left out of the sidebar, the sitemap and `llms.txt`; the release notes before 0.5 are kept that way. When a page moves or merges into another, add its old address to the redirects of the website.

## Drafts and Assets

- `docs_md`: local source drafts for new documentation. This directory is ignored by Git.
- `resources`: earlier 0.1.0 demo videos kept for reference; no page uses them.
- `public/docs-assets/images`: screenshots used by documentation pages.
- `public/docs-assets/videos`: demo videos used by documentation pages.

## Editing

Pages are written directly in `content/docs/en` and `content/docs/zh`; update both languages together. Screenshots of the current app live in `public/docs-assets/images/<version>/<locale>/`, captured from the app in that language. The website syncs `content/docs` and `public/docs-assets` from this repository.

`scripts/migrate_docs_md.py`, which generated the first version of these pages from `docs_md`, has been removed. It deleted `content/docs` before regenerating it and no longer matched the published pages. It remains in the Git history.

## Maintenance Rules

- English and Chinese documents must keep matching slugs so language switching stays stable.
- User-facing content belongs in `content/docs`; raw drafts belong in local `docs_md`.
- Screenshots and videos must be served from `public/docs-assets`; pages should not reference local draft paths.
- Do not commit product source code, secrets, internal architecture details, or deployment-only configuration to this repository.

## Scope

The One is a desktop app in which one main assistant takes every request and hands the work to working groups of AI agents running on the user's own computer.

This repository is only responsible for public documentation. The desktop implementation, backend services, account system, model-call implementation, and internal orchestration logic are outside this repository.
