# xpi-prototype-design

**English** · [简体中文](./README.zh-CN.md)

**[Pi-Extension] One-Commander turns design discussions into versioned, reviewable prototype artifacts.**
**PI扩展: 一个斜杠命令把设计讨论落成可版本化、可评审的原型产物。**

<!-- TODO: add a LICENSE file (MIT) — the badge below links to it -->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](./LICENSE)

```text
> /xpi-prototype-design
```

## Why

While the design conversation is in the chat it is fine; the moment it ends, nobody can tell which revision was approved. A wireframe gets signed off, the high-fidelity pass quietly drops a CTA, and the only record is scrollback. This extension keeps the loop on disk, inside the project, and versioned: a product map holds stable page ids, structured discovery rounds land in a page's `plan.md`, output goes into its `current/` working copy, and every round is snapshotted to `vN/` with a rollback command recorded in one reverse-chronological `CHANGELOG.md`. Theme tokens come from a `THEMES.md` that the extension scaffolds once and never overwrites.

Every extension in this repository starts from the same four rules:

- **No build step.** Pi loads `./src/index.ts` directly. No `dist/`, no bundler, no committed artifacts.
- **Pi-native UI.** Rendering goes through `ctx.ui.*` and `@earendil-works/pi-tui`. It never hijacks the terminal or pulls in a competing terminal framework.
- **No heavy runtime dependencies.** Host-provided APIs plus strict types; `typebox` for tool schemas, and nothing else unless it earns its place.
- **Strict gates, no exceptions.** TypeScript strict, Biome, and Vitest must all pass before any commit.

It also stays inside its lane: an extension is a plugin loaded into the Pi main process, not a separate service. If a task needs a process boundary, say so in an ADR before adding one.

## Semantic UI Map

**Zero-ambiguity element targeting for vibe-coding.**

When modifying prototypes, vague descriptions ("change that collapse button") force agents to guess or ask repeatedly. The **semantic-ui-map** system assigns every modifiable element a stable dual-code identity:

- **Short code** (user-friendly, page-scoped): `P1-2-B3`
- **Full path** (machine-friendly, globally unique): `chat.composer.send-btn`

Each product maintains one dictionary shared across pages and fidelities (wireframe → hifi): `.pi/prototype-design/<project>/semantic-ui-map.yaml`. Elements in the HTML carry a badge overlay showing their short code, with a button in the top-right corner to toggle the whole page. Users say "change P1-2-B3" and the agent lands on it—no screenshots, no clarification loops.

**Key features:**

- **Dual-code mapping**: Short code for speech, full path for precision
- **Visual badges**: Toggle-able overlays with status colors (proposed/confirmed/locked)
- **Cross-fidelity spine**: IDs stay stable from wireframe to hifi
- **State machine**: proposed → confirmed → locked
- **Parser & validator**: Resolves short codes, aliases, and full paths; detects conflicts and circular references
- **Production mapping**: Once an element is promoted, its `impl` spot (source path) travels with the parse result, so an agent walks straight to the production source
- **Zero dependencies**: Pure Node.js + TypeScript, no external runtime
- **Graceful degradation**: Prototypes preview normally without a dictionary

The dictionary records element metadata (type, status, props contract, parent/children relationships, fidelities anchors, and the `impl` landing spot once an element is promoted to production) and supports both SPA (client-side routes like `#/chat`) and multi-page modes. The validator reports eight classes of problem: missing required fields, duplicate IDs/short codes, alias collisions, circular references, illegal state transitions, malformed fidelity paths, keys outside the closed sets, and malformed `impl` paths. The parser accepts short codes, full paths, or Chinese aliases, returning a unique match (with `impl` when the element has been promoted), a candidate list, or `unregistered`—never a silent guess.

**Using it takes six steps:**

1. `prototype_setup` scaffolds an empty dictionary; the agent fills in pages and elements after digging into the requirements (field reference: [`docs/semantic-ui-map-schema.md`](./docs/semantic-ui-map-schema.md)).
2. Before producing, run `semantic_ui_map_validate { project }` and fix every problem code first. `valid` means clean; `missing` means no dictionary exists yet, **not** a pass.
3. Every modifiable element in the HTML gets an `id` equal to its short code or full path.
4. After producing the HTML, call `semantic_ui_map_annotate { project, pageId, kind }`: it adds `data-semantic-badge` / `data-status` to the elements whose `id` matched, and injects the badge system (CSS + a toggle button). Idempotent, safe to re-run.
5. When the user points at an element in plain language, call `semantic_ui_map_parse { project, input: "折叠按钮", page: "chat" }`. It returns the element (carrying its `impl` production landing spot when one is registered), a candidate list capped at 10 plus the total (then ask the user — never pick one yourself), or `unregistered`.
6. Once an element has been promoted, run `prototype_promotion_check { project, pageId }` — or its CI twin, `node node_modules/@fx-pi/xpi-prototype-design/bin/check-promotion.mjs --project <slug>`, which calls **the same** judging function and the same renderer. It resolves each registered `impl.path` and matches the **full path** value in `data-semantic-id`, in **attribute form only** — never "the value appears somewhere in the file", which is exactly how a constant table fakes a pass. Five classes are reported separately: promoted but absent from source, attribute written as a dynamic expression (invisible to a static check), a container promoted while its `locked` children were not, source ids missing from the dictionary, and matches. Read-only — it never writes, never blocks, and never takes part in the write gate. The CLI exits non-zero for `missing` / `unreadable` as well, so CI cannot go green on a check that never ran.

> **Do not write your own judging script.** A second implementation of the same rule drifts — observed in practice: a hand-rolled `rg`-based script reported `OK: 16` while the tool reported `10 matched, 6 missing` on the same source. Two classes need different fixes and must not be merged: `missing_in_source` means go write the source; `dynamic_attribute` means go confirm what the render point actually emits. If you cannot install this package, copy the criterion exactly — `data-semantic-id` with the **full path** value, attribute form only.

`prototype_snapshot` auto-increments `meta.version` after writing the snapshot. `meta.annotate_default: false` starts with badges hidden (the button reads `OFF`). With no dictionary the annotate tool writes nothing at all and previews keep working—the dictionary is an enhancement, not a blocker. A complete runnable example lives in [`examples/semantic-ui-map/`](./examples/semantic-ui-map/).

## Tech stack

- [Node.js](https://nodejs.org/) + [pnpm](https://pnpm.io/), versions pinned in [`mise.toml`](./mise.toml)
- [Pi Coding Agent](https://github.com/earendil-works/pi) — the host, its extension API, and `@earendil-works/pi-tui`
- TypeScript strict (`target: ES2024`, `module: NodeNext`)
- [Biome](https://biomejs.dev/) for lint and format
- [Vitest](https://vitest.dev/) as the test runner

## Install

Requires Pi **1.0.2 or newer**. Development and tests use Pi **1.10.0**. The package is loaded straight from source, so there is nothing to build first. Pi 1.0 introduced `defaultActive` and tool `exposure`; the extension uses both to keep its twelve tools out of sessions that never run `/xpi-prototype-design`, and an older Pi simply leaves them active in every session.

```bash
pi install git:github.com/Coffelix2023/xpi-prototype-design
```

`pi install` writes to `~/.pi/agent/settings.json`; `-l` writes to the project settings, which Pi installs automatically once the project is trusted. A pinned git ref is not moved by `pi update`.

```bash
pi list                              # installed packages
pi update --extensions               # update packages and reconcile pinned refs
pi remove git:github.com/<owner>/xpi-prototype-design
```

Package-level debugging uses npm or git remote sources on purpose: a local-path install only records a reference to your working copy and leaves a stale entry in settings the moment you forget to `pi remove` it.

## Usage

| Command | Description |
| --- | --- |
| `/xpi-prototype-design [<requirement>]` | The single entry point: starts the orchestration Skill, which walks goal → product → page scope → action → fidelity → scope summary → gate |
| `/xpi-prototype-design help` | Print the usage table (same output as the bare command) |
| `/xpi-prototype-design wireframe <requirement>` | Internal mode, kept for compatibility: start a wireframe directly |
| `/xpi-prototype-design hifi [<requirement>]` | Internal mode: build on an existing wireframe, or go from scratch |
| `/xpi-prototype-design execute` | Internal mode: pick a saved `tasks.md` and continue from its first unfinished task |
| `/xpi-prototype-design update` | Internal mode: revise an existing project — the command layer then asks how big this round is (edit directly / show the change list first) |
| `/xpi-prototype-design archive` | Internal mode: pick a finished project to archive |

Only the bare entry is user-facing. The modes above are an internal compatibility layer: the guided flow never asks you to type `wireframe`, `hifi`, `execute`, `update`, `archive` or any `--*` flag. Migrating legacy assets is one of the goals the orchestrator offers, and it hands off to the `xpi-prototype-migration` Skill instead of the design flow.

Argument completion is fuzzy, so a first letter is enough (`w` → `wireframe`). Typing the command with a trailing space lists all six internal modes and Tab picks one — there is no mode menu, and Enter prints the usage table.

### The unified entry

The bare command starts the orchestration Skill, which asks one structured question per step and never makes you type an internal mode or a `--*` flag:

1. **Goal** — create, continue, advance, review, archive, or migrate an existing prototype.
2. **Product** — read `prototype_status` and pick or confirm the product project; the product map is the source of truth for page identity.
3. **Page scope** (optional) — pick one or more page ids, shown with their name, implementation, fidelity, route and directly affected pages. Unregistered pages cannot become write targets; a single-page product or a legacy project-level stage skips this step.
4. **Action** — read, create, revise, advance, preview, or roll back.
5. **Fidelity transition** — state the current and target `none` / `wireframe` / `prototype` / `hifi`. Changing fidelity never changes a page id or a declared link.
6. **Scope summary** — current state, planned changes, affected pages and exclusions. A shared-navigation or link-contract change must confirm the complete affected set.
7. **Gate** — cancelling writes nothing; save / execute / supplement / resume follow the rules below, and every write is bound to the confirmed page scope.

Choosing "migrate" at step 1 hands off to the migration Skill instead — see [Migration](#migration).

### Product and page model

A product project is the container; a **page** is the thing you actually operate on. Each product keeps a product map at `<cwd>/.pi/prototype-design/<product>/product-map.json`.

| Dimension | Values |
| --- | --- |
| `implementation` | `production` / `prototype` / `external` / `placeholder` |
| `fidelity` | `none` / `wireframe` / `prototype` / `hifi` |

- Every page carries a stable `id` (lowercase kebab-case), a display name, an optional production `route`, the prototype entry file, and declared links. Links address other pages by that stable `id`, so advancing a page from wireframe to hifi breaks nothing.
- Maturity is **mixed by design**: production, wireframe, hifi, external and placeholder pages coexist in one map. A stage directory no longer stands for the whole product.
- Page artifacts live under `<product>/pages/<page-id>/<kind>/` with the same `plan.md` / `tasks.md` / `gate.json` / `current/` / `vN/` layout as a project-level stage. Planning, gates, snapshots, changelog entries and rollback targets are scoped to one page; a single-page operation cannot silently authorize its siblings.
- Preview resolves through a page id (or a product-flow entry). A multi-page product never falls back to "first HTML by file name".
- Changing shared navigation or a link contract must list every affected page up front: `prototype_page_impact` computes that set and reports an incomplete scope instead of guessing.

| Operation | Scope |
| --- | --- |
| `plan.md` / `tasks.md` | one page stage |
| `prototype_gate` + `gate.json` | one page stage, or a project-level stage while no product map exists |
| `prototype_snapshot` + `vN/` + `CHANGELOG.md` + rollback | one page stage |
| `prototype_preview` | one page — a multi-page product requires `pageId` or `flow` |
| shared navigation / link-contract change | every page in `prototype_page_impact`'s affected set |

### Legacy stage-based artifacts

Existing stage-based artifacts (`<project>/<kind>/`) stay readable: `prototype_status` still reports them, historical `vN/` snapshots are untouched, and nothing is migrated or deleted automatically. Migration is the only path that moves legacy assets, and it is read-only on the source.

### Progressive by design: a planning leg and an execution leg

A prototype is not "answer the questions and start drawing". The order is rigid, and it mirrors `xpi-fast-fix`: **show it in chat, ask, and only then write to disk**.

1. When discovery (3 rounds × 3 questions) ends, the agent shows the full `plan.md` content and the `tasks.md` list in chat — that step sends a message and writes nothing;
2. It calls `prototype_gate`, and the **extension** — not the model — raises the card and records your choice in `gate.json` at the stage root: three-way on the first round, two-way on later rounds (start editing now / show me the change list first);
3. It writes to disk according to that choice:

| Option | Outcome |
| --- | --- |
| Save only, execute later (default, listed first) | `plan.md` + `tasks.md` are written and the planning leg ends there; nothing lands in `current/` |
| Save, then execute now | Both files are written, then this round continues into the task list |
| Something still needs filling in | Nothing is written or produced: the agent asks which part is missing, then asks again |

Until `gate.json` holds an `execute` for **this round**, every call that writes under a stage's `current/` — project-level `<product>/<kind>/` or page-level `<product>/pages/<page-id>/<kind>/` — is **blocked outright** by a `tool_call` hook, with the reason handed back to the model. Consent is per round: the record carries the version count at the moment the card was answered, every `prototype_snapshot` expires it, and the next round asks again — the first card approved a plan, which says nothing about how far a later one-line request may expand. The gate is not "remind the model to ask" — it is an executable door, and that is what separates it from the two earlier prompt-only attempts. When no dialog can be raised (print / json modes), the same record is filled through `ask_user_question` plus a `prototype_gate` call that carries the answer.
After choosing "Save only", `/xpi-prototype-design execute` returns to that leg at any time: the picker lists only stages that **have a task list**, with progress attached (e.g. `subscription-page / wireframe · v1 · 3 files · 任务 2/7`), and the agent resumes from the first unfinished task without re-running discovery or asking for the requirement again.

Each line in `tasks.md` is a checkable ledger entry: `- [ ] 1.2 Empty state (acceptance:…;output:…)`, `⏳ in_progress` while underway, and a tick plus one verification sub-line when done. `prototype_status` reports the same progress as `任务 2/7`, plus a gate line (`gate.json`'s answer, or "no snapshot yet, unconfirmed").

Omit the requirement and a multi-line requirement dialog appears: what you type rides along with the command, submitting with an empty buffer starts the round with no requirement, and Esc abandons it. Submit and newline follow your own `tui.input.submit` / `tui.input.newLine` keybindings — including `alt+enter` on terminals that cannot send it as a distinct sequence (Zed, Alacritty, Terminal.app), where Pi's built-in extension editor would turn it into a newline instead. Only the run modes without dialogs (print / json) skip the dialog and send straight away. `execute` is the exception: it resumes a plan already on disk and **never opens the dialog**. See [`docs/memo-terminal-keybindings.md`](./docs/memo-terminal-keybindings.md) for the whole chain.

The command never creates directories: the project slug is decided by the agent after discovery, so a wrong guess cannot leave empty folders behind. `archive` runs entirely in the command layer and never invokes the agent; `execute` lists only stages that already have task lines in `tasks.md`; `update` asks one extra question — how big is this round — after the requirement and **before** the agent starts, writing the answer straight into `gate.json`. That is why "edit directly" costs a single click and zero tokens; modes without a panel (print / json) ask nothing and write nothing, leaving the agent's own gate call as the fallback.

### Tools

| Tool | Reads | Changes | Refuses |
| --- | --- | --- | --- |
| `prototype_setup` | A project-level stage or one page stage (`pageId`), plus `<cwd>/THEMES.md` | Creates missing dirs and doc skeletons; scaffolds an empty semantic dictionary (`<project>/semantic-ui-map.yaml`); copies the bundled `THEMES.md` when absent | Never overwrites an existing document, dictionary, or `THEMES.md`; a shared-contract change must name the complete affected set (`sharedContract` + `affectedPageIds`) |
| `prototype_snapshot` | `current/` of the selected stage, project-level or one `pageId` | Writes `v<N>/` and prepends one `CHANGELOG.md` entry; bumps the dictionary's `meta.version` / `meta.updated`; the returned rollback command targets that page's previous `vN` | Refuses when `current/` is empty; refuses an incomplete affected-page set for a shared-contract change |
| `prototype_status` | One `(project, kind)`, or one page stage with `pageId`; every live stage when `project` is omitted | Nothing | Never writes |
| `prototype_preview` | `current/` of the selected stage or page | Opens the file in the OS default browser | Refuses any path outside `current/`; in a multi-page product it refuses to guess and demands `pageId` or `flow` |
| `prototype_gate` | `gate.json` at the stage root (`pageId` selects a page stage) | Raises the card (three-way on the first round, two-way afterwards) and records both the choice and its baseline, plus the page scope in the summary; `mode: "resume"` unlocks a stage that answered "save only" / "show me the change list" | Ignores a model-supplied `answer` whenever a panel exists; refuses `resume` without a `save` record for the current round |
| `prototype_page_impact` | The product map and its reverse link references | Nothing (read-only) | Reports the missing pages instead of accepting an incomplete scope for a shared-contract change |
| `prototype_migration_scan` | Explicitly selected legacy files or directories **inside** the project root | Nothing (read-only); `href` / `src` are read, never rewritten | Refuses any source outside the project root, and any path traversal |
| `prototype_migration_execute` | The same sources plus user-confirmed `decisions` | Copies into `<product>/pages/<page-id>/<kind>/current/`, registers the pages in the product map, writes a migration report | Writes nothing unless the plan has zero unresolved items **and** `confirm` is true; never overwrites an existing target |
| `semantic_ui_map_annotate` | `current/**/*.html` of the selected page stage, plus the product-level semantic dictionary | Adds `data-semantic-badge` / `data-status` to elements whose `id` matched a short code or full path, and injects the badge system (CSS + toggle button) | Idempotent, re-running never stacks; writes nothing at all when the dictionary is missing and just reports the skip; in `multi-page` mode it skips elements whose anchor points at another file |
| `semantic_ui_map_validate` | The product-level semantic dictionary (`<project>/semantic-ui-map.yaml`) | Nothing (read-only) | Never writes; when the dictionary is absent it reports `status: "missing"` and says explicitly that no validation happened, never an empty problem list posing as a pass |
| `semantic_ui_map_parse` | The same dictionary | Nothing (read-only) | Never writes, and never picks a candidate: an ambiguous alias returns at most 10 candidates plus the total and asks for a short code or a `page` context; a hit that has registered `impl` returns it, so the agent can walk on to the production source |
| `prototype_promotion_check` | The registered production landing spots (`impl.path`) plus those source files | Nothing (read-only) | Never writes, never blocks, and never participates in the write gate. Reports five classes separately: promoted but not found in source, attribute written as a dynamic expression, container promoted while its `locked` children were not, source `data-semantic-id` values missing from the dictionary, and matches. Matches the **full path** value, attribute form only — a short code in source, or the value merely appearing in a constant table, is reported as unregistered rather than as a hit. A missing or unreadable dictionary says explicitly that no check happened |
| `check-promotion` (CLI) | Same inputs as above, from `--project` / `--page` / `--cwd` on the command line | Same output as the tool: **one** judging function and **one** renderer | Never writes. Exit code is fail-closed: `clean` → 0; `issues` → 1; `missing` / `unreadable` → 1; usage or environment error → 2. Package path varies by install — `node node_modules/@fx-pi/xpi-prototype-design/bin/check-promotion.mjs` |

All twelve tools are registered inactive (`defaultActive: false`); `/xpi-prototype-design` activates them — as a union with the session's current set — just before it hands a kickoff to the agent. Running the command twice therefore changes nothing, and host tools are never dropped. A session that never asks for a prototype carries no prototype tool declarations; to declare them from the start, name them in `defaultTools` (e.g. `"+prototype_status"`) or pass `--tools`. `prototype_gate` is `model-only`, so a codemode script cannot approve its own plan.

The write gate is a `tool_call` hook registered in `gate.ts`: when a `write` / `edit` targets a stage's `current/**` — project-level or page-level — and `gate.json` holds no `execute` for **this round** (wrong answer, or a baseline that no longer matches the version count), the call is blocked and the reason is handed back to the model. The stage ledger (`plan.md`, `tasks.md`) sits outside that gate on purpose — its real content is meant to be written only after the user has confirmed (`prototype_setup` lays down empty skeletons).

`project` is a trust boundary: it must match `/^[a-z0-9](?:[a-z0-9-]{0,62}[a-z0-9])?$/`, validated twice (tool schema and `artifacts.ts`). Every path derives from `ctx.cwd`; no tool accepts a filesystem root from the model. Tool output is capped at 2000 characters.

### Artifacts

```text
<cwd>/
├── THEMES.md                          # shadcn oklch tokens — the theme's source of truth
└── .pi/prototype-design/
    ├── <product>/
    │   ├── product-map.json           # stable page ids, implementation, fidelity, routes, links
    │   ├── pages/<page-id>/<kind>/    # page-scoped artifacts, same layout as a stage below
    │   │   ├── plan.md                # requirements; overwritten each round
    │   │   ├── tasks.md               # task list and progress; the execution leg's single source of truth
    │   │   ├── gate.json              # the user's plan-gate answer; current/ stays locked until it says execute
    │   │   ├── principles.md          # hard constraints for the page stage
    │   │   ├── DELTA.md               # hifi only: deviations from the wireframe
    │   │   ├── CHANGELOG.md           # reverse-chronological, newest first
    │   │   ├── current/               # working copy — edit here
    │   │   └── v1/ v2/ ...            # immutable page snapshots
    │   ├── <kind>/                    # legacy project-level stage — still readable, no longer the model
    │   └── migration/                 # migration reports, one file per run
    └── archive/
        ├── CHANGELOG.md               # archive log, with restore commands
        └── 2026-09-13-subscription-page-hifi/
```

Version numbers count per **page stage**, not per product: `wireframe` and `hifi` under one page each keep their own `vN`, and a legacy `<product>/<kind>/` stage keeps counting on its own too. Archiving moves a whole `<kind>/` directory into `archive/` and is reversible via the command recorded in the log. A stage keeps at most **10 live versions**: the 11th snapshot moves the oldest five into that stage's `archive/` (moved, not deleted), so `prototype_status` lists only the live chain and the same `CHANGELOG.md` entry carries the archive directory plus the `mv` command that brings a version back.

### Migration

Migration brings explicitly selected legacy prototypes or wireframes into the page model. It is a separate Skill (`xpi-prototype-migration`) and a separate pair of tools: it never runs discovery and never calls a design skill.

1. `prototype_migration_scan { sources }` — read-only. Reports the mapping plan (pages, links, assets, implementation, fidelity) and every **unresolved** item.
2. You decide each unresolved item: page id, implementation, fidelity, target `<product>/pages/<page-id>/<kind>`, and where each non-HTML asset belongs — or why it is excluded.
3. `prototype_migration_execute { project, sources, decisions, confirm: true }` — copies, registers the pages in the product map, runs link validation and a minimum render check, and writes a report to `<product>/migration/<stamp>-migration-report.md`.

Sources are never modified. An existing target is a reported conflict, never an overwrite. Migration only reports **complete** when there are zero unresolved items, zero conflicts and every check passes; otherwise it says so and hands back an `rm -f` command that removes exactly the files that run created.

## Development

```bash
mise install                         # pinned Node.js and pnpm
pnpm install
```

| Gate | Command |
| --- | --- |
| Types | `pnpm typecheck` — `tsc --noEmit` |
| Lint and format | `pnpm -w run lint` — Biome across the repository |
| Tests | `pnpm test` — Vitest (`vitest run --passWithNoTests`) |

All three must pass before committing. Run `pnpm -w run lint` explicitly at the workspace root; the wrapper occasionally misreads a bare `pnpm run lint` as an unknown recursive command.

Two ways to run the extension while working on it:

```bash
pi -e ./src/index.ts                 # smoke test: load once, current run only
```

```bash
ln -s "$(pwd)" ~/.pi/agent/extensions/xpi-prototype-design   # live loop: /reload inside Pi
```

`pi -e` writes nothing to settings; the symlink is picked up from the extensions directory and is removed with `rm`.

## Directory structure

```text
.
├── mise.toml / package.json / biome.jsonc / tsconfig.json / pnpm-workspace.yaml
├── AGENTS.md / CONTEXT.md / DESIGN.md
├── THEMES.md                  # bundled shadcn token template, copied into target projects
├── docs/                      # Git workflow, repository guardrails, semantic-map schema
├── examples/semantic-ui-map/  # runnable example: SPA + badge toggle
├── skills/
│   ├── xpi-prototype-design/SKILL.md       # unified orchestration flow + which design skills to call
│   └── xpi-prototype-migration/SKILL.md    # scan → confirm → execute → verify, no design skills
└── src/
    ├── index.ts               # Extension entrypoint (register) + command wiring
    ├── contracts.ts           # Kind/Mode sets, directory layout, CHANGELOG format
    ├── templates.ts           # plan / principles / DELTA / CHANGELOG skeletons
    ├── artifacts.ts           # fs: setup, snapshot, state, preview target (project-level stages)
    ├── page-artifacts.ts      # the same operations scoped to one page id
    ├── product-map.ts         # product map, page ids, links, legacy scan/copy primitives
    ├── migration.ts           # migration review plan, execution, checks, report
    ├── preview.ts             # OS-default-browser launcher
    ├── requirement-editor.ts  # requirement dialog: submit key wins over newline
    ├── semantic-ui-map.ts     # semantic dictionary: dual codes, loader, parser, eight checks, version bump
    ├── semantic-ui-map-yaml.ts # minimal YAML parser (this schema's subset)
    ├── badge-template.ts      # badge CSS/JS templates and HTML injection
    ├── semantic-annotate.ts   # semantic_ui_map_annotate: lands the dictionary on current/ HTML
    ├── semantic-tools.ts      # semantic_ui_map_validate / semantic_ui_map_parse: read-only
    ├── promotion-check.ts     # prototype_promotion_check: the Pi tool shell (typebox + schema only)
    ├── promotion-core.ts      # the judging + rendering itself: zero typebox, zero Pi runtime
    ├── semantic-map-io.ts     # readProjectMap: zero typebox, so the core can be reused outside a session
    ├── tools.ts               # the registered read/write tools
    └── gate.ts                # plan gate tool + the current/ write block
```

## Design baseline

This project adopts the [Google Labs DESIGN.md format](https://github.com/google-labs-code/design.md) tailored for terminal TUI interfaces. See [`DESIGN.md`](./DESIGN.md) for the design tokens (colors, monospace typography, spacing, and component definitions).

## Conventions & constraints

- **Glossary** — [`CONTEXT.md`](./CONTEXT.md) defines the repository's unified terminology; terms must not drift in code, docs, or commits.
- **Git discipline** — read [`docs/GIT-WORKFLOW.md`](./docs/GIT-WORKFLOW.md) and [`docs/GITHUB-GUARD.md`](./docs/GITHUB-GUARD.md) before committing or pushing. The default loop commits and pushes **straight to `main`, with no branch**: run the Git hygiene checkpoint (see §3), then write small, granular Conventional Commits. Branches, PRs, and releases happen only when you ask for them.
- **Token safety** — credentials and secret tokens are never written into code, logs, examples, or documentation.
- **Agent contract** — [`AGENTS.md`](./AGENTS.md) is the single source of truth for this repository. When an oral agreement, older code, or this README disagrees with it, `AGENTS.md` wins.

## Credits

- [Pi Coding Agent](https://github.com/earendil-works/pi) by [earendil-works](https://github.com/earendil-works) — the host this extension plugs into. The extension API, the `ctx.ui` contract, and the package manifest format are theirs.
<!-- TODO: credit every third-party repository you adopt or port from: project name, author, link, license, and what you took. -->

## License

MIT
