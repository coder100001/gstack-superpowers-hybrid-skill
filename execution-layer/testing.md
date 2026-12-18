# Testing Rules

> **Layer**: Execution Layer · **Responsibility**: Validate implementation quality
> **Prerequisites**: Code implementation complete (see [implementation.md](./implementation.md))
> **Prohibited**: Skipping tests, falsifying test coverage, separating tests from implementation

---

## 1. Test Layers

### 1.1 Unit Tests
- **Scope**: A single function, class, or module
- **Goal**: Verify internal logic correctness
- **Coverage**: 100% of public APIs, 90%+ of core logic
- **Execution speed**: < 10ms/test
- **Isolation**: Fully independent, with no external dependencies

### 1.2 Integration Tests
- **Scope**: Interactions between modules, API contracts
- **Goal**: Verify component collaboration
- **Coverage**: 100% of critical integration paths
- **Execution speed**: < 100ms/test
- **Isolation**: Minimize external dependencies (use mocks/stubs)

### 1.3 E2E Tests
- **Scope**: Complete user flows
- **Goal**: Verify end-to-end functionality
- **Coverage**: 100% of critical user paths
- **Execution speed**: Run on demand
- **Isolation**: Use a test environment

---

## 2. Coverage Requirements

> **Single Source of Truth**: The authoritative definition of coverage metrics is in [test-spec.md](../context-layer/specs/test-spec.md) §2. This section only references it and does not redefine it. If this section conflicts with test-spec.md, test-spec.md takes precedence.

| Layer | Line Coverage | Branch Coverage | Function Coverage | Source |
|:-----|:-------|:---------|:---------|:-----|
| Unit tests | ≥ 80% | ≥ 70% | ≥ 90% | test-spec §2.1 |
| Integration tests | ≥ 60% | ≥ 50% | ≥ 70% | test-spec §2.2 |
| E2E tests | - | - | ≥ 80% (critical paths) | test-spec §2.3 |

**Red Line**: Code that does not meet the threshold must not be merged (see test-spec §2.4 enforcement rules).

---

## 3. Test Strategy

### 3.1 TDD Process
```
Red → Green → Refactor
  ↓        ↓         ↓
Failing tests  Minimal implementation  Optimization within the contract
```

### 3.2 Test File Structure
```
src/
  ├── module.ts
  └── module.test.ts
tests/
  ├── integration/
  └── e2e/
```

### 3.3 Test Naming Convention
- `should{Behavior}When{Condition}`
- Example: `shouldReturnUserWhenValidId`

---

## 4. Prohibited Testing Anti-Patterns

### 4.1 Strictly Prohibited
- ❌ Tests are too tightly coupled to the implementation
- ❌ Edge cases are ignored
- ❌ Tests depend on execution order
- ❌ Test data is hardcoded
- ❌ Test coverage is falsified

### 4.2 Not Recommended
- ⚠️ Excessive use of mocks
- ⚠️ Duplicated test code
- ⚠️ Slow tests (> 1s)
- ⚠️ Tests without assertions

---

## 5. Test Execution

### 5.1 Local Execution
```bash
# Unit tests
npm test -- --watch

# Integration tests
npm run test:integration

# Full test suite
npm run test:all
```

### 5.2 CI/CD Execution
- On every commit: unit tests + coverage check
- On PR: full test suite
- Before release: E2E tests

---

## Related Files

[implementation.md](./implementation.md) · [review.md](./review.md) · [validation.md](./validation.md)
