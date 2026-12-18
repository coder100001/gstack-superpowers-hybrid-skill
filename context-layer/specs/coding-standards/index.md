# Coding Standards

> **Layer**: Context Layer · **Responsibility**: Coding standards contract that constrains AI coding behavior
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review
> **Current Coverage**: TypeScript / Go
> **Extension Mechanism**: See [extension-guide.md](./extension-guide.md)

---

## Preamble

Code review is not "verification passes." Existing mechanisms (TDD, self-review, multi-role deliberation) verify behavioral correctness — they do not check code readability, maintainability, style consistency, performance traps, or security vulnerabilities.

This system fills that gap. It defines **programmatic rules** that the AI must check itself against during and after coding. These rules are loaded into context via context hydration before any implementation begins, and enforced during SELF_REVIEW and QA.

**Violating a rule in this document is a code review failure.** The implementation cannot proceed until the violation is resolved.

---

## Module Index

| # | Status | Module | File | Rule Count | Scope |
|:--|:-------|:-------|:-----|----------:|:------|
| 1 | ✅ Active | AI Behavior Red Lines | [ai-red-lines.md](./ai-red-lines.md) | 8 | AI behavior red lines (universal across languages) |
| 2 | ✅ Active | TypeScript Standards | [typescript.md](./typescript.md) | 20 | TypeScript coding standards |
| 3 | ✅ Active | Go Standards | [go.md](./go.md) | 16 | Go coding standards |
| 4 | ✅ Active | Common Rules | [common.md](./common.md) | 14 | Cross-language common rules (security/documentation/organization) |
| 5 | | Extension Framework | [extension-guide.md](./extension-guide.md) | — | Extension framework + reserved slots for languages/frameworks |
| 6 | 📌 Reserved | Python Standards | python.md | — | Python coding standards |
| 7 | 📌 Reserved | Rust Standards | rust.md | — | Rust coding standards |
| 8 | 📌 Reserved | Java Standards | java.md | — | Java coding standards |
| 9 | 📌 Reserved | React Standards | fwk-react.md | — | React framework standards |
| 10 | 📌 Reserved | Vue Standards | fwk-vue.md | — | Vue coding standards |

### AI Behavior Red Lines Quick Reference (AI-R001 ~ AI-R008)

> Detailed definitions are in [ai-red-lines.md](./ai-red-lines.md); this section is a quick-reference summary for review.

| ID | Summary | Severity | Keywords |
|:---|:-----|:---------|:-------|
| AI-R001 | Do not redesign architecture during implementation | `error` | `redesign`, `architecture`, `refactor-arch` |
| AI-R002 | Do not add features outside the task decomposition | `error` | `nice-to-have`, `scope-creep`, `extra-feature` |
| AI-R003 | Do not skip tests | `error` | `skip-test`, `no-test`, `untested` |
| AI-R004 | Do not introduce new dependencies without approval | `error` | `new-dep`, `npm-install`, `go-get` |
| AI-R005 | Do not refactor unrelated code | `error` | `unrelated-refactor`, `side-effect` |
| AI-R006 | Do not commit TODO/FIXME/HACK | `warning` | `TODO`, `FIXME`, `HACK` |
| AI-R007 | Do not swallow errors | `error` | `empty-catch`, `ignore-err`, `silence-error` |
| AI-R008 | Do not hardcode configuration values | `error` | `hardcode`, `magic-number`, `config-inline` |

### Common Rules Quick Reference (SEC / DOC / ORG)

> Detailed definitions are in [common.md](./common.md); this section is a quick-reference summary for review.

| ID | Summary | Severity | Keywords |
|:---|:-----|:---------|:-------|
| SEC001 | Do not hardcode secrets/tokens/passwords | `error` | `secret`, `token`, `password`, `api-key` |
| SEC002 | Do not log sensitive data | `error` | `log-password`, `log-token`, `log-PII` |
| SEC003 | Validate external input | `error` | `unvalidated-input`, `injection` |
| SEC004 | Do not use eval/dynamic code execution | `error` | `eval`, `exec`, `dynamic-code` |
| SEC005 | Parameterize database operations | `error` | `raw-query`, `sql-concat` |
| SEC006 | Do not construct paths from user input | `error` | `path-traversal`, `user-path` |
| DOC001 | Public APIs must have documentation comments | `warning` | `undocumented-export` |
| DOC002 | Documentation comments explain "why", not "what" | `info` | `doc-what-not-why` |
| DOC003 | Complex logic must have inline comments | `info` | `uncommented-complex` |
| DOC004 | Do not leave commented-out dead code | `warning` | `dead-code`, `commented-code` |
| ORG001 | One primary concern per file | `info` | `multi-concern` |
| ORG002 | Function length ≤ 50 lines | `warning` | `long-function` |
| ORG003 | File length ≤ 500 lines | `warning` | `large-file` |
| ORG004 | Cyclomatic complexity ≤ 10 | `warning` | `high-complexity` |

> **Adding a New Module**: Create a new file in the directory, write the rules according to the steps in [extension-guide.md](./extension-guide.md), and then register it in index.md.

---

## Rule Check Output Format

During SELF_REVIEW, the AI must generate a rule check summary covering all active modules:

```markdown
## Rule Check Summary

### Errors (must fix)
| Rule ID | Module | File | Line | Description |
|:--------|:-------|:-----|:----:|:------------|

### Warnings (should fix)
| Rule ID | Module | File | Line | Description |
|:--------|:-------|:-----|:----:|:------------|

### AI Behavior Check
| Rule ID | Status | Description |
|:--------|:-------|:------------|
| AI-R001 | ✅ | No architecture redesign |
| AI-R002 | ✅ | No scope creep |
| AI-R003 | ✅ | All code has tests |
| AI-R004 | ✅ | No new dependencies |
| AI-R005 | ✅ | No unrelated refactoring |
| AI-R006 | ✅ | No TODO/FIXME left |
| AI-R007 | ✅ | No silenced errors |
| AI-R008 | ✅ | No hardcoded configs |
```

---

## Change History

| Version | Date | Change | Author |
|:--------|:-----|:-------|:-------|
| 1.0 | 2026-05-17 | Initial creation — AI Red Lines + TS/Go rules | gs-hybrid-v3 |
| 1.1 | 2026-05-17 | Modular restructure — split into per-language files | gs-hybrid-v3 |
