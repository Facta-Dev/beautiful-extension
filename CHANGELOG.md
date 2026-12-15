# Changelog

All notable changes to this project are listed here. Versions follow
[Semantic Versioning](https://semver.org/), and the version lives in
`.claude-plugin/plugin.json`.

## 2026-12-14

### Changed

- The sibling registry sweep: the series registry now reads twenty-one
  implementations, and this repository's counts follow it — the README's
  1:n paragraph and Siblings list and the playbooks routing rule were updated
  from fifteen/eighteen to twenty-one, with
  [`beautiful-devops-cli`](https://github.com/Facta-Dev/beautiful-devops-cli),
  [`beautiful-devops-extension`](https://github.com/Facta-Dev/beautiful-devops-extension)
  and [`beautiful-devops-mobile`](https://github.com/Facta-Dev/beautiful-devops-mobile)
  added, so pack installs and routing resolve against the full companion set.
- Established the changelog convention: every change to this repository ships
  a dated entry here in the same change; README.md carries the synthesis and
  link.
- Added [`design-critique-reviewer`](.claude/agents/client/design-critique-reviewer.md)
  to `.claude/agents/client/`: a Facta-Dev customization of the ei2
  `specialist-design` methodology (MIT) that critiques popup, side panel and
  options surfaces against `PLAYBOOK_CHROME_EXTENSION.md` §3, §7.3 and §10 —
  the eight ViewModel statuses, MVVM off the RPC client, message-key i18n,
  WCAG 2.2 AA keyboard-first accessibility, `prefers-color-scheme` theming and
  per-surface error boundaries — classified `Present / Fabricated / Absent`
  and reported as severity-ranked, line-anchored findings; provenance recorded
  in [CREDITS.md](CREDITS.md).

## [Unreleased]

## [0.1.2] - 2026-12-14

Released with this date's content: see the details below.


- Added an Open Code Review (`ocr`) pre-pass to the `review` skill: `ocr delegate preview|rule` selects the reviewable files and seeds the rule set, and a native `ocr review --model <tier>` pass can fold its line-level findings into the verdict.
- Added [`beautiful-devops`](https://github.com/Facta-Dev/beautiful-devops) as the fifteenth implementation; the series now reads fifteen implementations in the README and routing rule. The kit count stays thirteen.

- Added [`beautiful-mcp`](https://github.com/Facta-Dev/beautiful-mcp) as the fourteenth implementation; the series now reads fourteen implementations in the README and routing rule. The kit count stays thirteen.

- Documented the pre-code design contract ([`PLAYBOOK_BLUEPRINT.md`](https://github.com/Facta-Dev/ai-coding-playbook/blob/main/PLAYBOOK_BLUEPRINT.md)) in the routing rule and README; corrected the series count to thirteen.

### Added

- **Three skills for Manifest V3 + TypeScript.** `extension-best-practices`
  steers new code toward the event-driven worker, top-level listener
  registration, sender-validated messaging, typed storage with migrations,
  least-privilege permissions, a strict CSP and the unbreakable layer
  contract. `extension-review` reviews a worker, content script, popup,
  manifest, message contract, or diff, and ranks architecture and sender
  validation first. `extension-port` ports MV2 background pages, other
  browsers, or a web app to MV3 with the same behavior.
- **A drop-in ESLint config.** `lints/eslint.config.mjs` (ESLint 9 flat
  config + typescript-eslint 8, strictTypeChecked) turns the layer contract
  into red-on-save output: `no-restricted-imports` keeps the UI off the SDK
  and content scripts off the session; `no-restricted-globals` keeps
  `chrome` out of domain/application; `no-eval`/`no-new-func` enforce the
  no-remote-code rule.
- **Proof that every rule fires.** `lints/check/` holds one deliberate
  violation per rule plus a clean file, and `scripts/check-lints.sh` runs
  eslint and tsc over both, bounded and with stderr surfaced.
- **A skill validator, an example compiler, and a test suite.**
  `scripts/check-skill.py` checks frontmatter, links, eval cases and the
  plugin manifests; `scripts/check-examples.py` compiles every `ts` block;
  `tests/` covers the unit, contract, integration and CI-gate layers.
- **A worked review.** `examples/review-extension.md` shows the report shape
  and the architecture-first ranking on a small MV3 extension.

[Unreleased]: https://github.com/Facta-Dev/beautiful-extension/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Facta-Dev/beautiful-extension/compare/v0.1.1...v0.1.2
