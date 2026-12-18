---
hydration:
  asset: "test-spec"
  version: "1.0.0"
  updated: "2026-05-19"
  adr_ref: "ADR-001"
---

# Test Constraints

> **Layer**: Context Layer · **Responsibility**: Runtime constraints for test contracts
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review
> **Relationship to execution-layer/testing.md**: This file defines "what standards must be met" (contract layer), while testing.md defines "how to execute tests" (execution layer). The single source of truth for coverage metrics is this file.

---

## 1. Test Layer Requirements

### 1.1 Layer Definitions

| Layer | Scope | Isolation | Execution Speed | Trigger Condition |
|:-----|:-----|:-------|:---------|:---------|
| Unit tests | Single function/class/module | Fully isolated, no external dependencies | < 10ms/test | All changes |
| Integration tests | Inter-module interactions/API contracts | Minimize external dependencies (mock/stub) | < 100ms/test | L2+ changes |
| E2E tests | Complete user flows | Use a test environment | Run on demand | L3 changes |

### 1.2 Test Requirements by Complexity Level

| Test Type | L1 | L2 | L3 |
|:---------|:---|:---|:---|
| Unit tests | Required | Required | Required |
| Integration tests | Optional | Required | Required |
| E2E tests | Not required | Optional | Required |
| Performance tests | Not required | When performance-sensitive | Required |
| Security tests | Not required | When security-related | Required |

---

## 2. Hard Coverage Targets

> **Single Source of Truth**: The coverage metrics defined in this section are the only standard for the entire project. execution-layer/testing.md and other files reference this section.

### 2.1 Unit Test Coverage

| Metric | Minimum Threshold | Target | Measurement Tool |
|:-----|:---------|:-------|:---------|
| Line coverage | ≥ 80% | ≥ 90% | Coverage tool (defined in project configuration) |
| Branch coverage | ≥ 70% | ≥ 80% | Coverage tool |
| Function coverage | ≥ 90% | ≥ 95% | Coverage tool |

### 2.2 Integration Test Coverage

| Metric | Minimum Threshold | Target | Measurement Tool |
|:-----|:---------|:-------|:---------|
| Line coverage | ≥ 60% | ≥ 70% | Coverage tool |
| Branch coverage | ≥ 50% | ≥ 60% | Coverage tool |
| Function coverage | ≥ 70% | ≥ 80% | Coverage tool |

### 2.3 E2E Test Coverage

| Metric | Minimum Threshold | Measurement Method |
|:-----|:---------|:---------|
| Core user path coverage | 100% function coverage | Manually defined list of core paths |
| Key business flows | 100% scenario coverage | Mapping from business requirements documents |

### 2.4 Coverage Enforcement Rules

- **Code below the minimum threshold must not be merged** — this is a hard block, not a suggestion
- Coverage is measured on the combined full result, not per individual PR
- Exclusions (such as third-party adapters or generated code) must be explicitly declared in the configuration file; implicit exclusions are prohibited
- PRs that reduce coverage must explain why in the PR description

---

## 3. Test Naming Conventions

### 3.1 File Naming

| Test Type | Naming Rule | Example |
|:---------|:---------|:-----|
| Unit tests | `{source}.test.{ext}` | `user-service.test.ts`, `handler_test.go` |
| Integration tests | `{source}.integration.test.{ext}` | `api.integration.test.ts` |
| E2E tests | `{feature}.e2e.test.{ext}` | `login.e2e.test.ts` |

### 3.2 Test Function Naming

| Style | Format | Example |
|:-----|:-----|:-----|
| Behavior description | `should{Action}When{Condition}` | `shouldReturnUserWhenValidId` |
| Go style | `Test{Feature}_{Condition}_{Expectation}` | `TestUserService_ValidId_ReturnsUser` |
| BDD style | nested `describe/it` | `describe('UserService') → it('should return user when valid id')` |

### 3.3 Naming Constraints

- Test names must describe the expected behavior; meaningless names (`test1`, `testFunction`) are prohibited
- Do not use "not" double negatives in test names (`shouldNotFailWhenValid` → `shouldSucceedWhenValid`)
- Test name length must not exceed 80 characters

---

## 4. Directory Structure

### 4.1 Recommended Structure

```
project-root/
├── src/                          # Source code
│   ├── module-a/
│   │   ├── index.ts              # Module entry point
│   │   ├── service.ts            # Business logic
│   │   └── service.test.ts       # Unit tests (same directory)
│   └── module-b/
│       ├── index.ts
│       ├── handler.ts
│       └── handler.test.ts
├── tests/                        # Test root
│   ├── integration/              # Integration tests
│   │   ├── api.integration.test.ts
│   │   └── db.integration.test.ts
│   ├── e2e/                      # E2E tests
│   │   ├── login.e2e.test.ts
│   │   └── checkout.e2e.test.ts
│   └── fixtures/                 # Test data
│       ├── mock-data.json
│       └── seed.sql
├── coverage/                     # Coverage report (gitignored)
└── test-config/                  # Test configuration
    ├── jest.config.ts
    └── setup.ts
```

### 4.2 Go Project Structure

```
project-root/
├── internal/
│   ├── service/
│   │   ├── user.go
│   │   └── user_test.go          # Unit tests (same package)
│   └── handler/
│       ├── handler.go
│       └── handler_test.go
├── tests/
│   ├── integration/              # Integration tests
│   │   └── api_test.go
│   └── e2e/                      # E2E tests
│       └── login_test.go
└── testdata/                     # Test data (Go convention)
    └── fixture.json
```

### 4.3 Directory Constraints

- Unit tests must be in the same directory (or package) as the source file
- Integration tests and E2E tests must be placed in separate directories
- Test data must be placed in `fixtures/` or `testdata/`; hardcoding is prohibited
- The coverage report directory must be added to `.gitignore`

---

## 5. Mock/Stub Strategy

### 5.1 Mock Usage Principles

| Principle | Description |
|:-----|:-----|
| Mock at boundaries, not internals | Mock only external dependencies (database, API, filesystem); do not mock functions internal to the same module |
| Mock interfaces, not implementations | Mock the dependency's interface definition, not its concrete implementation class |
| Minimize mock scope | Each mock should simulate only the necessary behavior; "universal mocks" are prohibited |
| Verify interactions with mocks | For critical calls, verify call count and arguments, not just return values |

### 5.2 Mock Placement Rules

| Mock Type | Location | Naming |
|:----------|:---------|:-----|
| Common Mock | `tests/fixtures/mocks/` | `mock-{dependency}.ts` |
| Test-Specific Mock | Inside the test file | `createMock{Dependency}()` factory function |
| Go Mock | Same package or `mock/` subdirectory | `mock_{interface}.go` (generated by mockgen) |

### 5.3 Prohibited Mock Patterns

- Do not mock the function under test itself (this provides no real test)
- Do not have mocks return real database query results (use fixed test data)
- Do not use mocks in E2E tests (E2E tests must use real or containerized dependencies)
- Do not mock chains deeper than 2 levels (`a.b().c()` — indicates overly deep dependencies)

---

## 6. Test Data Management

### 6.1 Data Sources

| Data Type | Source | Example |
|:---------|:-----|:-----|
| Fixed test data | `fixtures/` or `testdata/` directory | `users.json`, `orders.sql` |
| Dynamic test data | Generated by factory functions | `createTestUser(overrides)` |
| Boundary value data | Explicitly defined in test cases | `{ value: 0 }`, `{ value: MAX_INT }` |
| Random data | Only for stress testing, not functional testing | `fuzz testing` |

### 6.2 Data Management Constraints

- Test data must be reproducible (the same input must produce the same result)
- Do not depend on live data from external services
- Data between tests must be isolated (each test prepares and cleans up independently)
- Sensitive data (passwords, tokens) must use obviously fake values (`test-password-123`, not real passwords)

---

## 7. CI Integration Commands

### 7.1 Command Templates

> The following is a general template; each project must configure its actual commands in `project-config.yml`.

```yaml
# Example test configuration in project-config.yml
test:
  unit:
    command: "npm test"                    # or go test ./...
    coverage_command: "npm run test:coverage"  # or go test -coverprofile=coverage.out ./...
    coverage_threshold:
      lines: 80
      branches: 70
      functions: 90
  integration:
    command: "npm run test:integration"
    trigger: "L2+"
  e2e:
    command: "npm run test:e2e"
    trigger: "L3"
  lint:
    command: "npm run lint"                # or golangci-lint run
  security:
    command: "npm audit"                   # or gosec ./...
    trigger: "security-related changes"
```

### 7.2 CI Execution Rules

| Trigger Condition | Execution Content | Blocking Rule |
|:---------|:---------|:---------|
| Every commit | Unit tests + coverage check | Coverage < minimum threshold → block |
| PR creation | Full test suite + lint | Any test failure → block |
| Merge to main | Full test suite + security scan | Critical security vulnerability → block |
| Pre-release | E2E tests + performance tests | E2E failure → block |

### 7.3 CI Command Constraints

- Test commands must be defined in `project-config.yml`; hardcoding them in CI configuration is prohibited
- Coverage checks must run as an independent CI step and must not be skipped
- Test timeouts must be explicitly configured (unit tests 5 minutes, integration tests 15 minutes, E2E 30 minutes)
- CI failures must produce a readable report; outputting only an exit code is prohibited

---

## 8. Prohibited Patterns

### Test Writing Prohibitions

- Do not couple tests too tightly to the implementation (test internal implementation details rather than public behavior)
- Do not ignore edge cases (nulls, boundary values, error paths)
- Tests must not depend on execution order
- Do not hardcode test data inside test functions (data longer than 3 lines must be extracted to fixtures)
- Do not fake test coverage (empty assertions or tests that verify no behavior)
- Do not leave `skip` or `xit` in commits (unless annotated with an issue number and expected fix date)

### Test Management Prohibitions

- Do not delete failing tests to "fix" CI
- Do not lower coverage thresholds to pass CI
- Do not disable tests on the main branch
- Do not commit `only`/`focus` markers (`describe.only`, `it.only`, `FIt`, etc.)

---

## 9. Project Adaptation Guide

> The constraints in this file are based on general testing best practices. When using gs-hybrid-v3 to govern other projects, adapt it according to the following process.

### Adaptation Process

1. **Copy this file** as the project-specific `test-spec.md`
2. **Replace the following sections** to match the target project:
   - §2 Coverage Targets — adjust thresholds according to project maturity (new projects may lower them by 10%, but this must be marked as temporary)
   - §3 Naming Conventions — replace with the target language's idiomatic naming
   - §4 Directory Structure — replace with the project's directory layout
   - §7 CI Commands — fill in the actual test/coverage/lint commands
3. **Retain §5 Mock Strategy and §8 Prohibited Patterns** — these are general constraints
4. **Confirm the adapted spec through Decision Layer review**

### General Constraints That Must Be Retained

Regardless of project differences, the following constraints must not be removed:
- Unit test minimum coverage thresholds (lines ≥ 80%, branches ≥ 70%, functions ≥ 90%)
- Test data must be reproducible
- Do not fake test coverage
- Do not delete failing tests to "fix" CI
- Changes to write operations must have corresponding tests

---

## 10. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-19 | Initial creation | AI | ADR-001 |

---

**Related Files**: [project-spec](./project-spec.md) · [architecture-spec](./architecture-spec.md) · [constraints-spec](./constraints-spec.md) · [domain-boundaries](./domain-boundaries.md)
