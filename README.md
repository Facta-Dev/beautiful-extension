<p align="center">
  <img src="assets/icon.png" alt="Beautiful Extension: a Chrome-style four-color circle" width="160">
</p>

# Beautiful Extension

Three standard [Agent Skills](https://agentskills.io) and a lints config that
teach coding agents to write, review, port, and enforce idiomatic Chrome
extensions on **Manifest V3 + TypeScript**:

- **`extension-best-practices`** loads whenever an agent writes or changes an
  extension, and steers it toward an event-driven worker, sender-validated
  messaging, typed storage and a least-privilege manifest.
- **`extension-review`** reviews existing code — a worker, content script,
  popup, manifest, message contract, or diff — and writes a prioritized report
  where every finding cites the rule it breaks and shows the fix.
- **`extension-port`** ports MV2 background pages, Firefox/Edge extensions, or
  a web app to MV3 with the same behavior, porting the original tests first.
- **`lints/`** is a drop-in ESLint 9 flat config whose layer walls and
  no-remote-code rules run in CI.

They work with Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI,
and any other agent that reads the Agent Skills format.

### Changelog

Every change to this repository is recorded in [CHANGELOG.md](CHANGELOG.md) —
Keep a Changelog format, dated entries, newest first (see CLAUDE.md for the
convention). Latest, in one line: the sibling registry sweep updated the
README and the playbooks rule to the twenty-one-implementations series
(`beautiful-devops-cli`, `-extension` and `-mobile` joined), matching the
companion packs published for the DEVOPS plays, and a new
`design-critique-reviewer` agent joined the client layer — a Facta-Dev
customization of the ei2 `specialist-design` methodology that critiques UI
surfaces against the handbook's §3, §7.3 and §10 contract.

## The playbooks

These skills are the runnable, machine-checked enforcement of the
[facta playbooks](https://github.com/Facta-Dev/ai-coding-playbook). Start with
[`PLAYBOOK_MASTER.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER.md) — the catalog, precedence and
cross-playbook invariants — then read
[`PLAYBOOK_CHROME_EXTENSION.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_CHROME_EXTENSION.md) for this stack, and use this repository as
the worked example. The set has the master plus the platform playbooks indexed in the playbook set's README §3,
split into `_PART<n>` files where needed; the repository also ships thirteen
runnable kits (Go, Rust, Node.js, Python, Java, extension, desktop, desktop-electron, React
Native, Android, iOS, frontend, CLI), the model-routing guide and the
instruction-budget tooling. The shared contracts (`PLAYBOOK_URLS.md`,
`PLAYBOOK_TESTS.md`, `PLAYBOOK_SECURITY.md`, `PLAYBOOK_AUDIT.md`,
`PLAYBOOK_CLAUDE_CODE.md`) apply across the series.

This repository is one of the twenty-one implementations of the single playbook
set (the **1:n** series: `ai-coding-playbook` is the 1, the Beautiful
repositories are the n). It implements `PLAYBOOK_CHROME_EXTENSION.md`; the playbook governs this
repository, and implementation gaps are reported upstream. The rule is in
[`PLAYBOOK_MASTER_PART3.md` §12](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_MASTER_PART3.md).

Before this repository's build, review or port skills run, a system or change is designed under [`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md): the user-scope `blueprint` skill interviews, locks the stack, and hands off a self-contained bundle naming this repository as the implementation.


## Why

Chrome extensions fail in ways a web app does not: the service worker dies
between events, a content script runs next to hostile page code, a permission
is a store-review question, and a token in the wrong context is a
privilege-escalation path. The expensive bugs are structural:

- State in a module global, lost when Chrome terminates the worker.
- A listener registered after an `await`, so the event that woke the worker is
  never handled.
- An `onMessage` handler that trusts the sender.
- A token in `storage.local` or, worse, in a page.
- A broad host permission that makes the store review (and the enterprise
  admin) reject the build.

Beautiful Extension is the contract that catches those before review.

## Agent kit (Claude Code)

This repo carries the `extension` kit plane from
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):
`.claude/agents`, `.claude/skills`, `.claude/commands`, and the
`model-routing:ollama` block in `CLAUDE.md`.
Some agents in this pack are Facta-Dev customizations of ei2 methodology
agents (https://facta.dev/products/ei2), used under their MIT license.

Verify or repair the wiring from the playbook checkout:

```
bash ai-coding-playbook/scripts/claude-kit/configure-repo.sh . --kit=extension --check
```

`configure-repo.sh` is idempotent, never deletes, and backs up
`.claude/settings.json` under `.claude/backups/` before any merge.

## Toolchain

The repository is built and maintained with the same code-intelligence and
token stack as the Beautiful series, installed and wired by
[`ai-coding-playbook`](https://github.com/Facta-Dev/ai-coding-playbook):

| Tool | Role in this repository |
| --- | --- |
| [Archify](https://github.com/tt-a1i/archify) | Generates the repository diagrams in `docs/architecture/` as explorable HTML, typed JSON and SVG exports. |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Builds the queryable knowledge graph at `graphify-out/graph.json`; `/graphify` and `graphify query` answer cross-file questions. |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Indexes symbols into `.codegraph/`; `codegraph explore`, `impact` and `affected` answer structural questions before grep. |
| [RTK](https://github.com/rtk-ai/rtk) | Token-optimized shell proxy: a `PreToolUse` hook rewrites commands and `rtk gain` reports the savings. |
| [Open Code Review](https://github.com/Facta-Dev/open-code-review) | Runs the deterministic review pre-pass: `ocr delegate` selects the reviewable files and rules, and `ocr review` adds line-level findings with a per-run model tier. |
| [claudectx](https://github.com/Horilla/claudectx) | Audits what the context loads and what it costs; `npx claudectx analyze` is read-only. |
| [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) | Optional second code graph over MCP, with the startup timeouts its large binary needs. |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | Codebase-comprehension plugin: layers, guided tours and the knowledge-graph dashboard. |
| [claude-code-cli-cost-tracker](https://github.com/Facta-Dev/claude-code-cli-cost-tracker) | Stop-hook accounting: per-model token totals, with USD, land in `.claude/costs.json`. |

`scripts/hooks/knowledge-sync.sh` runs `codegraph sync` and `graphify update`
after an edit and when a response ends; `scripts/hooks/cost-sync.sh` bills the
session. The `memory-ops` rule in `.claude/rules/memory-ops.md` makes the order
explicit: CodeGraph and Graphify before grep, the repository `MEMORY.md` before
re-deriving history. The indexes and the cost file are local to the checkout and
gitignored; nothing here is imported by the product build.

Install reference and the verified versions: [`PLAYBOOK_INSTALL.md` §4.2](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_INSTALL.md#42-code-intelligence-and-token-tools) and the [playbook README §4.4](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/README.md#44-the-ai-toolchain).

## Install

### Claude Code

```bash
/plugin marketplace add Facta-Dev/beautiful-extension
/plugin install beautiful-extension@beautiful-extension
```

### OpenAI Codex and ChatGPT

The repository ships a portable `plugin.json` with the `com.openai` interface
block. Point Codex at the repository, or package it with:

```bash
python3 scripts/package-openai-plugin.py --out beautiful-extension.zip
```

### Any agent

Copy `skills/extension-best-practices`, `skills/extension-review`, and
`skills/extension-port` into your agent's skills directory. Each skill is a
`SKILL.md` plus a `references/` digest; no runtime, no network.

## A worked example

Without the skill, an agent writes an MV2-shaped worker that happens to load:

```tsx
// Without the skill: state in a global, a timer, and an unvalidated message.
let session = null;
setInterval(refreshSession, 60_000);

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === "session.get") {
    sendResponse({ token: session.token });
  }
});
```

Problems: the global dies with the worker; `setInterval` dies with it too; the
handler answers any sender, including a content script; the token is handed
to whoever asked.

With the skill, the worker is event-driven, validates the sender, and the UI
asks through a typed RPC:

```tsx
// With the skill: top-level listeners, sender validation, typed storage.
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  void handleMessage(message, sender).then(sendResponse);
  return true; // keep the channel open for the async response
});

chrome.alarms.onAlarm.addListener((alarm) => {
  void drainJobs(alarm);
});

async function handleMessage(
  raw: unknown,
  sender: chrome.runtime.MessageSender,
): Promise<RpcResult<unknown>> {
  const request = RpcRequestSchema.safeParse(raw);
  if (!request.success) return forbidden("VALIDATION");
  const senderClass = classify(sender);
  if (senderClass === null) return forbidden("FORBIDDEN");
  if (!allowed[senderClass].has(request.data.type)) return forbidden("FORBIDDEN");
  return runUseCase(request.data, senderClass);
}
```

The layer contract, the sender table and the storage rules are in
[`skills/extension-best-practices/references/extension-architecture.md`](skills/extension-best-practices/references/extension-architecture.md).

## The architecture contract

```text
popup / side panel / options  ──►  typed RPC  ──►  service worker
content script                ──►  typed RPC  ──►  service worker
service worker:  adapters  ──►  application  ──►  domain
```

| Layer | Owns | Must not import |
|---|---|---|
| **domain** | Entities, rules, ports | `chrome.*`, DOM, React, the SDK |
| **application** | Use cases, orchestration, policy | `chrome.*`, DOM, React |
| **adapters** | Storage, messaging, SDK, alarms, identity | UI components |
| **ui** | Render, forward events, a11y | the SDK, `chrome.*` directly |
| **content** | Read/augment the page | the SDK, tokens, session |
| **core** | Ports and pure types | everything else |

The unbreakable rules:

1. Only the worker holds the session and calls the `@/sdk`.
2. `domain` and `application` never touch `chrome.*` or the DOM.
3. The page never receives a token.
4. Every message is authenticated by sender, authorized by a message
   permission table, and parsed by a schema.
5. Every permission is registered and tested.

## The lints config

[`lints/eslint.config.mjs`](lints/eslint.config.mjs) is a copy-in ESLint 9
flat config. It pins:

- **Layer walls:** `no-restricted-imports` for the UI, content scripts and the
  SDK; `no-restricted-globals` for `chrome` in domain/application.
- **No remote code:** `no-eval`, `no-new-func`, `no-debugger`, `no-alert`.
- **Type discipline:** `ban-ts-comment`, `consistent-type-imports`,
  `explicit-module-boundary-types`, `no-unnecessary-type-assertion`,
  `switch-exhaustiveness-check`.
- **Async discipline:** `no-floating-promises`, `no-misused-promises`.
- **Silencing:** eslint-comments requires a description and rejects an
  unlimited disable.
- **One logger:** `no-console`.

[`lints/check/`](lints/README.md) is the violation harness: one deliberate
file per rule with a `// expect:<rule>` marker, plus a clean control.
[`scripts/check-lints.sh`](scripts/check-lints.sh) fails if a marked rule stays
quiet, if anything unmarked fires, or if `tsc --noEmit` fails on the same
files.

## Architecture diagrams

The repo ships eight [Archify](https://github.com/tt-a1i/archify) diagrams under
[`docs/architecture/`](docs/architecture/README.md), each one a standalone HTML page
(inline SVG, dark/light themes, live motion) next to the JSON it was rendered from and an
exported SVG for embedding.

<p align="center">
  <img src="docs/architecture/c4-containers.svg" alt="C4 container diagram of the Beautiful Extension runtime: the popup, side panel, options and content script as thin clients around one event-driven service worker, the chrome.storage areas as the only persistence, and the product API the worker alone calls">
</p>

| Diagram | SVG | What it shows |
|---|---|---|
| [c4-containers](docs/architecture/c4-containers.html) | [svg](docs/architecture/c4-containers.svg) | The extension runtime: popup, side panel, options and content script as thin clients of one service worker, the chrome.storage areas, and the product API the worker alone calls |
| [services-slices](docs/architecture/services-slices.architecture.html) | [svg](docs/architecture/services-slices.architecture.svg) | The layer contract (domain, application, adapters, ui, content, core) and the dependency walls the lints enforce |
| [auth-algorithm](docs/architecture/auth-algorithm.workflow.html) | [svg](docs/architecture/auth-algorithm.workflow.svg) | The trust algorithm: classify the sender, check the message permission table, parse the schema, read the token from storage.session |
| [outbox-algorithm](docs/architecture/outbox-algorithm.workflow.html) | [svg](docs/architecture/outbox-algorithm.workflow.svg) | The async path: a persisted job queue drained by one chrome.alarms tick, with backoff, dead-lettering and idempotency |
| [auth-sequence](docs/architecture/auth-sequence.sequence.html) | [svg](docs/architecture/auth-sequence.sequence.svg) | The message trace from a UI or content script through the gate stack to the token and the API |
| [outbox-sequence](docs/architecture/outbox-sequence.sequence.html) | [svg](docs/architecture/outbox-sequence.sequence.svg) | The alarm drain: claim, run, deliver, ack, and what a retryable or terminal failure does |
| [database-dataflow](docs/architecture/database-dataflow.dataflow.html) | [svg](docs/architecture/database-dataflow.dataflow.svg) | Where the state goes: chrome.storage.local/session/managed and the HTTPS calls the worker alone makes |
| [runtime-lifecycle](docs/architecture/runtime-lifecycle.lifecycle.html) | [svg](docs/architecture/runtime-lifecycle.lifecycle.svg) | The worker lifecycle: start, register the listeners, idle, wake, handle, respond, plus the rejection, enqueue and drain branches |

## What it does not do

- The skills contain instructions and reference text only. They make no
  network calls and collect no data ([PRIVACY.md](PRIVACY.md)).
- When a Node.js toolchain is available, the skills run `tsc`, `eslint`, and
  `vitest` on your project; without one, they work from the code alone.
- The lint config is a copy-in unit, not a dependency.
- The skills do not replace the Web Store policies or a security review; they
  encode the parts a reviewer would otherwise repeat.

## Repository layout

```text
skills/
  extension-best-practices/  SKILL.md + references/ (MV3 platform, patterns,
                             architecture, strict TypeScript)
  extension-review/          SKILL.md (report format, ranking, waived gates)
  extension-port/            SKILL.md (MV2/web → MV3)
lints/
  eslint.config.mjs          the drop-in
  check/                     the violation harness + byte-identical config
scripts/
  check-skill.py             frontmatter, links, evals, manifests
  check-lints.sh             every pinned rule fires
  check-examples.py          TypeScript blocks compile
  examples.json              the ledger of deliberately skipped blocks
  package-openai-plugin.py
tests/                       unit, contracts, integration, e2e
examples/
  review-extension.md        a full worked review
docs/
  architecture/              eight Archify diagrams (C4, slices, auth,
                             outbox, dataflow, lifecycle) with their SVG
                             exports + the index
```

## Sources

- Chrome's Manifest V3 documentation (service workers, storage, messaging,
  permissions, CSP, identity).
- The Chrome Web Store program policies (remote code, permissions, data use).
- The facta extension handbook (`PLAYBOOK_CHROME_EXTENSION.md`): contexts,
  worker lifetime, sender validation, storage migrations, enterprise policy.

## Contributing

Rule proposals are welcome; open an issue with the
[rule template](.github/ISSUE_TEMPLATE/propose-a-rule.yml) and a source. A
rule without a source and a failing example is a preference, not a rule. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## Siblings

Beautiful Extension is part of the Beautiful series for the facta playbooks, the
21 implementations of [ai-coding-playbook](https://github.com/Facta-Dev/ai-coding-playbook):
[beautiful-android](https://github.com/Facta-Dev/beautiful-android),
[beautiful-cli](https://github.com/Facta-Dev/beautiful-cli),
[beautiful-cli-rust](https://github.com/Facta-Dev/beautiful-cli-rust),
[beautiful-desktop-gpui](https://github.com/Facta-Dev/beautiful-desktop-gpui),
[beautiful-devops](https://github.com/Facta-Dev/beautiful-devops),
[beautiful-devops-cli](https://github.com/Facta-Dev/beautiful-devops-cli),
[beautiful-devops-extension](https://github.com/Facta-Dev/beautiful-devops-extension),
[beautiful-devops-frontend](https://github.com/Facta-Dev/beautiful-devops-frontend),
[beautiful-devops-mobile](https://github.com/Facta-Dev/beautiful-devops-mobile),
[beautiful-electron](https://github.com/Facta-Dev/beautiful-electron),
[beautiful-go](https://github.com/Facta-Dev/beautiful-go),
[beautiful-ios](https://github.com/Facta-Dev/beautiful-ios),
[beautiful-j2ee](https://github.com/Facta-Dev/beautiful-j2ee),
[beautiful-mcp](https://github.com/Facta-Dev/beautiful-mcp),
[beautiful-nodejs](https://github.com/Facta-Dev/beautiful-nodejs),
[beautiful-python](https://github.com/Facta-Dev/beautiful-python),
[beautiful-qt](https://github.com/Facta-Dev/beautiful-qt),
[beautiful-react](https://github.com/Facta-Dev/beautiful-react),
[beautiful-react-native](https://github.com/Facta-Dev/beautiful-react-native),
[beautiful-rust](https://github.com/Facta-Dev/beautiful-rust).

The playbook is the normative 1 in the 1:n series; this repository is one of the
21 implementations, and every sibling ships the same three-skill shape.

## License

MIT — see [LICENSE](LICENSE).
