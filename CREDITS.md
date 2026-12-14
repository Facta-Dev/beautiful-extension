# Credits

| Source | Methodology | License | Use in this repo |
|---|---|---|---|
| [ei2](https://facta.dev/products/ei2) (`specialist-design` package) | Specialist Design — Design-Role Family Archetype: foundation-first systems thinking across the design-role disciplines, the `Present / Fabricated / Absent` audit classification with quoted evidence, the fabrication red flags (bolt-on accessibility, invented UX metrics, fake research), the 1–3 highest-fit selection with named skips, and the accessibility non-negotiable | MIT | [`.claude/agents/client/design-critique-reviewer.md`](.claude/agents/client/design-critique-reviewer.md) |

Facta-Dev customized that methodology — not a text copy: the foundation-first
ordering, the audit classification, the fit scoring and the ethical guardrails
are kept; ei2 plumbing (commands, router, brand/whimsy/image-prompt disciplines
that do not apply to code) is dropped; every check is re-anchored to this
pack's Manifest V3 + TypeScript contract (`PLAYBOOK_CHROME_EXTENSION.md` §3,
§7.3, §10 — the eight ViewModel statuses, MVVM off the RPC client, message-key
i18n, WCAG 2.2 AA keyboard-first accessibility, `prefers-color-scheme` tokens
shared with web, per-surface error boundaries) and to the report shape the
`extension-review` skill already ships (severity-prefixed, file:line-anchored,
smallest fix per finding).
