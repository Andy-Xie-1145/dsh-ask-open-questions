# dsh-ask-open-questions

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red?style=flat-square)](./LICENSE)
![DSH >=0.4.0-rc.2 <0.5](https://img.shields.io/badge/dsh-%3E%3D0.4.0--rc.2%20%3C0.5-4D6BFE?style=flat-square)

A [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) bundle that turns the
shipped `ask_user_question` tool into a **unified question card**. Two headline upgrades: a batch
**context block** that renders the background material right on the card — Markdown, under a title
the model chooses; no scrolling back through the model's reply to reconstruct what is being asked,
and no fighting with the card UI — and **first-class open-ended questions** with a native floating
`placeholder` hint, explicit question shapes rather than a free-text box bolted onto choice
options. On top of that: choice and open-ended questions mix freely in one call, per-question
`required` flags, and a supplementary note that answers nothing. The shipped tool is shadowed, not
modified — no DSH installation file is touched.

中文说明见 [README.zh-CN.md](./README.zh-CN.md)。

## Shipped tool vs. this bundle

| Capability | Shipped `ask_user_question` | dsh-ask-open-questions |
| --- | --- | --- |
| Card layout | One question at a time, paginated | Single card with every question visible; choice and open-ended questions mixed freely |
| Open-ended input | Free-text box with fixed placeholder text ("Type your answer") | Open-ended questions with a model-authored `placeholder` hint |
| Required semantics | Fixed UI: every question must be answered or explicitly skipped | Per-question `required` flag — an empty answer blocks the agent |
| Supplementary note | — | Batch-level note that belongs to no question, delivered as the top-level `supplement` string |
| Batch context | — (the service has a per-question `detail` field, but the tool cannot set it) | `context` rendered as Markdown under the card title, above the first question, with an optional `context_title` |
| Batch timeout | Optional timed mode (120 s default, per-call override; expiry returns `pending` and the questions stay answerable) | Always waits in the foreground until submitted; aborting the turn cancels the wait |
| Shipped special cards | — (native) | Timed countdown cards, plan-review approvals, and Computer Use cards (first-use notice, app-access and system-input approvals) pass through to their own renderers untouched |

## What you get

- **Batch context on the card.** The model may pass an optional `context` string (background
  information or material); the card renders it between the title and the first question **as
  Markdown** — headings, lists, tables, code fences with a copy button — through the same renderer
  the chat uses, so it follows the theme and its labels follow the user's language. An optional
  `context_title` names the block ("Changes under review", "背景"); without one the card uses a
  generic label. The user sees the full picture at the moment of choice instead of excavating the
  conversation, and the block is part of the card itself, so it never collides with the card UI.
  It belongs to no question and needs no answer.
- **Explicit open-ended questions.** An open question is a first-class question shape with a
  native, agent-authored `placeholder` hint floating in the answer box — not a free-text afterthought
  attached to a choice question.
- **One unified card.** A single batch may contain any mix of choice questions (single- or
  multi-select, with a recommended option) and open-ended questions.
- **Per-question metadata.** `header` (short section label) and `required` (empty answer blocks
  the agent) apply to either shape.
- **Supplementary note.** The card carries an "Add a note" entry; whatever the user types there
  arrives at the model as a top-level `supplement` string — it answers no question.
- **Structured result.** One item per question, in question order:

  ```json
  {
    "answers": [
      { "id": "deploy_env", "selected": ["Staging (Recommended)"], "answer": "", "skipped": false },
      { "id": "rollout_note", "selected": [], "answer": "please avoid Friday evening", "custom": "please avoid Friday evening", "skipped": false }
    ],
    "supplement": "the staging cluster is shared with the docs team"
  }
  ```

- **Bilingual UI.** The card copy follows the browser language (English / 简体中文).
- **Shipped-card compatible.** The client half deliberately yields to specialized takeovers:
  timed countdown cards, plan-review approval cards, and Computer Use cards (the first-use notice
  and the application-access / system-input approvals) keep their official localized presentation
  and fixed actions.

## How it works

The bundle has two halves:

- **Host half (`index.js`)** — registers a same-name `ask_user_question` tool on every live agent's
  own context (and on every future agent via `agent/created`). A scoped registration shadows the
  shipped global tool for presentation, lookup, and execution alike, so the model sees exactly one
  tool: the unified one. The shipped tool stays registered underneath as a fallback for any agent
  the replacement could not be installed on. No DSH installation file is modified.
- **Client half (`client.js`)** — a web client plugin that renders the unified card with theme
  tokens only, appends the supplementary note to the answer batch under the reserved id
  `__supplement__`, and re-opens a closed card from its transcript row. The Host tool lifts that
  item into the top-level `supplement` field.

The tool definition's `guidance` section teaches the model the supplementary-note convention; the
DSH 0.3.0 tool registry renders it only while the scoped replacement resolves for the viewing
agent.

## Install

Clone the repo anywhere, then install the bundle directory into your DSH profile:

- Via the `plugin_manager` tool: `action: "install_bundle"`, `target` = the absolute path of the
  cloned directory. It runs the package installation and bundle selection for you.
- Or via the DSH web plugin page, pointing it at the cloned directory.

Changes to `index.js` / `client.js` take effect on the next DSH restart (the profile links the
directory, it does not copy it).

> After updating the bundle, open a **new conversation** so the refreshed tool definition reaches
> the model; conversations already in flight keep the tool contract they were created with.

## Compatibility

- **Supported DSH range: `>=0.4.0-rc.2 <0.5`** (declared as `engines.dsh`; prereleases participate).
  Adapted to and checked against `0.4.0-rc.2`, the running 0.4.0 release. The range accepts
  later `0.4.x` releases and prereleases; `0.3.x` and earlier and `0.5+` are refused because the 0.4.0
  tool-definition and Client contracts this bundle relies on are not guaranteed there. On an
  out-of-range runtime, DSH blocks activation and offers an explicit version exemption
  (`dsh plugin allow-version`, or the plugin manager) if you accept the risk.
- Built for the DSH 0.4.0 tool registry: scoped-layer shadowing through `agent.ctx.tools.register`,
  `host: 'independent'` so the question tool works under any execution-host selection, and
  definition-owned `guidance` so the supplementary-note section renders only while the replacement
  resolves. The client renders Markdown through `@deepseek-ai/dsh-client-ui-primitives/client`, the
  dynamic-package specifier for the shared `MarkdownText` component.
- The card stays a `conversation.composer` takeover, so the 0.4.0 transcript width-variable reset
  does not affect it: the composer area still inherits `--dsh-chat-content-width` and
  `--dsh-composer-side-clearance`, and the card follows the active theme through `--dsw-*` tokens.
- The client half declares its injections so it composes with
  `@deepseek-ai/dsh-client-ui-user-questions` and `@deepseek-ai/dsh-client-ui-conversation`, and
  leaves Computer Use approvals, the first-use notice, and timed or auto-reject cards to their
  dedicated renderers.
- **Runtime toggles are not persistent.** The loader keeps patch-inserted bundle rows (this bundle
  among them) owned by their patch, so enabling or disabling the bundle from the plugin page at
  runtime does not survive a restart — the profile configuration wins on the next start.

## License

Source-available under the [MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE), SPDX identifier
`LicenseRef-MITNC-1.0`. Not an OSI-approved open-source license.
