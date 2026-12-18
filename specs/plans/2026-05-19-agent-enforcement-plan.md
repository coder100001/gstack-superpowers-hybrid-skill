# Agent Enforcement Governance System — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add executable process-level governance to hybrid workflow — state machine, gate checks, CI guard, audit journal.

**Architecture:** New `governance/` layer parallel to existing three layers. `transition.sh` is the single entry point, driven by `machine.json` and `gates.json`. CI guards in `scripts/` run in PR pipeline.

**Tech Stack:** bash + JSON, zero external dependencies.

---

### Task 1: State Machine + Gate Definitions

**Dependencies:** None | **Estimate:** ~10min

**Files:**
- Create: `governance/machine.json`
- Create: `governance/gates.json`

- [ ] **Step 1: Create machine.json**

```json
{
  "version": "4.0",
  "states": {
    "IDEA": { "entry_gate": null },
    "DISCOVERY": { "entry_gate": null },
    "REQUIREMENT_LOCK": { "entry_gate": "requirement-lock" },
    "ARCH_REVIEW": { "entry_gate": null },
    "TASK_DECOMPOSITION": { "entry_gate": null },
    "CONTEXT_HYDRATION": { "entry_gate": "context-hydration" },
    "IMPLEMENTATION": { "entry_gate": "decision-freeze" },
    "SELF_REVIEW": { "entry_gate": "test-presence" },
    "QA": { "entry_gate": null },
    "SHIP_REVIEW": { "entry_gate": null },
    "RETRO": { "entry_gate": null },
    "ABORTED": { "entry_gate": null }
  },
  "transitions": [
    { "from": "IDEA", "to": "DISCOVERY" },
    { "from": "DISCOVERY", "to": "REQUIREMENT_LOCK" },
    { "from": "REQUIREMENT_LOCK", "to": "ARCH_REVIEW" },
    { "from": "ARCH_REVIEW", "to": "TASK_DECOMPOSITION" },
    { "from": "TASK_DECOMPOSITION", "to": "CONTEXT_HYDRATION" },
    { "from": "CONTEXT_HYDRATION", "to": "IMPLEMENTATION" },
    { "from": "IMPLEMENTATION", "to": "SELF_REVIEW" },
    { "from": "SELF_REVIEW", "to": "QA" },
    { "from": "QA", "to": "SHIP_REVIEW" },
    { "from": "SHIP_REVIEW", "to": "RETRO" },
    { "from": "*", "to": "ABORTED" },
    { "from": "*", "to": "IDEA", "reason": "decision_freeze_rollback" }
  ]
}
```

- [ ] **Step 2: Create gates.json**

```json
{
  "version": "4.1",
  "gates": [
    {
      "name": "requirement-lock",
      "script": "governance/gates/requirement-lock.sh",
      "applies_to": ["REQUIREMENT_LOCK"],
      "check": "Has the user explicitly confirmed the requirements list?",
      "fail_message": "REQUIREMENT_LOCK failed: the user has not confirmed requirements"
    },
    {
      "name": "context-hydration",
      "script": "governance/gates/context-hydration.sh",
      "applies_to": ["CONTEXT_HYDRATION"],
      "check": "Do all P0 spec files exist?",
      "fail_message": "CONTEXT_HYDRATION failed: context contract files are missing"
    },
    {
      "name": "decision-freeze",
      "script": "governance/gates/decision-freeze.sh",
      "applies_to": ["IMPLEMENTATION"],
      "check": "Have ADRs/specs remained unchanged since the last ARCH_REVIEW?",
      "fail_message": "Decision-freeze violation: ADRs and specs must not change during IMPLEMENTATION"
    },
    {
      "name": "test-presence",
      "script": "governance/gates/test-presence.sh",
      "applies_to": ["SELF_REVIEW"],
      "check": "Does this change include corresponding test files?",
      "fail_message": "Code without corresponding tests cannot enter SELF_REVIEW"
    }
  ]
}
```

- [ ] **Step 3: Commit**

```bash
git add governance/machine.json governance/gates.json
git commit -m "feat(governance): add state machine and gate definitions"
```

---

### Task 2: requirement-lock Gate

**Dependencies:** Task 1 | **Estimate:** ~5min

**Files:**
- Create: `governance/gates/requirement-lock.sh`

- [ ] **Step 1: Create requirement-lock.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# requirement-lock.sh — check whether REQUIREMENT_LOCK has passed
# Condition: a same-day spec file exists in context-layer/specs/ and contains an ## Approval section

SPEC_DIR="context-layer/specs"
today=$(date +%Y-%m-%d)

specs=$(ls "$SPEC_DIR"/"$today"-*-spec.md 2>/dev/null || true)
if [[ -z "$specs" ]]; then
  echo "REQUIREMENT_LOCK failed: no spec file found ($SPEC_DIR/$today-*-spec.md)"
  exit 1
fi

latest=$(echo "$specs" | tail -1)
if grep -q "^##.*Approval\|^##.*approved\|^##.*confirmed" "$latest" 2>/dev/null; then
  exit 0
else
  echo "REQUIREMENT_LOCK failed: $latest is missing a confirmation marker"
  exit 1
fi
```

- [ ] **Step 2: Make executable**

```bash
chmod +x governance/gates/requirement-lock.sh
```

- [ ] **Step 3: Commit**

```bash
git add governance/gates/requirement-lock.sh
git commit -m "feat(governance): add requirement-lock gate"
```

---

### Task 3: context-hydration Gate

**Dependencies:** Task 1 | **Estimate:** ~5min

**Files:**
- Create: `governance/gates/context-hydration.sh`

- [ ] **Step 1: Create context-hydration.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# context-hydration.sh — check whether CONTEXT_HYDRATION has passed
# Condition: all P0 context contract files exist

required=("project-spec" "architecture-spec" "constraints-spec" "domain-boundaries")
missing=()

for asset in "${required[@]}"; do
  if [[ ! -f "context-layer/specs/$asset.md" ]]; then
    missing+=("context-layer/specs/$asset.md")
  fi
done

if [[ ${#missing[@]} -gt 0 ]]; then
  echo "CONTEXT_HYDRATION failed: context contract files are missing"
  printf '  - %s\n' "${missing[@]}"
  exit 1
fi

exit 0
```

- [ ] **Step 2: Make executable**

```bash
chmod +x governance/gates/context-hydration.sh
```

- [ ] **Step 3: Commit**

```bash
git add governance/gates/context-hydration.sh
git commit -m "feat(governance): add context-hydration gate"
```

---

### Task 4: decision-freeze Gate

**Dependencies:** Task 1 | **Estimate:** ~8min

**Files:**
- Create: `governance/gates/decision-freeze.sh`

- [ ] **Step 1: Create decision-freeze.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# decision-freeze.sh — check decision freeze during IMPLEMENTATION
# Condition: ADRs and specs have not changed since entering IMPLEMENTATION
# Detect frozen-area changes with git diff against HEAD~1

FROZEN_PATTERNS="^decision-layer/adr/|^context-layer/specs/"

if ! git rev-parse --git-dir &>/dev/null; then
  exit 0
fi

if git diff HEAD~1 --name-only 2>/dev/null | grep -qE "$FROZEN_PATTERNS"; then
  echo "Decision-freeze violation: the following frozen files changed during IMPLEMENTATION:"
  git diff HEAD~1 --name-only | grep -E "$FROZEN_PATTERNS" | sed 's/^/  - /'
  echo ""
  echo "Fix: return to Decision Layer for review before modifying frozen files"
  exit 1
fi

exit 0
```

- [ ] **Step 2: Make executable**

```bash
chmod +x governance/gates/decision-freeze.sh
```

- [ ] **Step 3: Commit**

```bash
git add governance/gates/decision-freeze.sh
git commit -m "feat(governance): add decision-freeze gate"
```

---

### Task 5: test-presence Gate

**Dependencies:** Task 1 | **Estimate:** ~8min

**Files:**
- Create: `governance/gates/test-presence.sh`

- [ ] **Step 1: Create test-presence.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# test-presence.sh — check for test files before SELF_REVIEW
# Condition: added/modified implementation files have corresponding tests

if ! git rev-parse --git-dir &>/dev/null; then
  exit 0
fi

src_files=$(git diff --name-only --diff-filter=AM HEAD~1 -- \
  '*.py' '*.js' '*.ts' '*.go' '*.rs' '*.sh' 2>/dev/null || true)

if [[ -z "$src_files" ]]; then
  exit 0
fi

missing=()
while IFS= read -r src; do
  base="${src%.*}"
  ext="${src##*.}"
  # Look for a test file
  test_found=false
  for test_ext in py js ts go rs sh; do
    if ls "${base}_test.${test_ext}" "${base}.test.${test_ext}" 2>/dev/null | grep -q .; then
      test_found=true
      break
    fi
  done
  # Also check for a corresponding file under tests/
  test_path="tests/${src}"
  for test_ext in py js ts go rs sh; do
    if ls "${test_path%.*}_test.${test_ext}" "${test_path%.*}.test.${test_ext}" 2>/dev/null | grep -q .; then
      test_found=true
      break
    fi
  done
  if [[ "$test_found" == false ]]; then
    missing+=("$src")
  fi
done < <(echo "$src_files")

if [[ ${#missing[@]} -gt 0 ]]; then
  echo "test-presence failed: the following files are missing tests:"
  printf '  - %s\n' "${missing[@]}"
  exit 1
fi

exit 0
```

- [ ] **Step 2: Make executable**

```bash
chmod +x governance/gates/test-presence.sh
```

- [ ] **Step 3: Commit**

```bash
git add governance/gates/test-presence.sh
git commit -m "feat(governance): add test-presence gate"
```

---

### Task 6: transition.sh Entry Point

**Dependencies:** Task 1-5 | **Estimate:** ~15min

**Files:**
- Create: `governance/transition.sh`

- [ ] **Step 1: Create transition.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# transition.sh — state-transition entry point
# Usage: ./governance/transition.sh <from> <to> [--level L3] [--reason string]
# Example: ./governance/transition.sh IDEA DISCOVERY --level L3 --reason "new feature"

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
MACHINE_FILE="$SCRIPT_DIR/machine.json"
GATES_FILE="$SCRIPT_DIR/gates.json"
JOURNAL_DIR="$SCRIPT_DIR/state-journal"
PROJECT_ROOT="$(cd "$SCRIPT_DIR/.." && pwd)"

if [[ $# -lt 2 ]]; then
  echo "Usage: transition.sh <from> <to> [--level L1|L2|L3] [--reason <reason>]"
  exit 1
fi

FROM="$1"; shift
TO="$1"; shift
LEVEL="L3"
REASON=""

while [[ $# -gt 0 ]]; do
  case "$1" in
    --level) LEVEL="$2"; shift 2 ;;
    --reason) REASON="$2"; shift 2 ;;
    *) echo "Unknown argument: $1"; exit 1 ;;
  esac
done

# 1. Validate transition legality
if [[ ! -f "$MACHINE_FILE" ]]; then
  echo "Error: machine.json does not exist"
  exit 1
fi

is_valid=false
while IFS= read -r line; do
  f=$(echo "$line" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('from',''))" 2>/dev/null || echo "")
  t=$(echo "$line" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('to',''))" 2>/dev/null || echo "")
  if { [[ "$f" == "$FROM" ]] || [[ "$f" == "*" ]]; } && [[ "$t" == "$TO" ]]; then
    is_valid=true
    break
  fi
done < <(python3 -c "
import json
with open('$MACHINE_FILE') as f:
    m = json.load(f)
for t in m['transitions']:
    print(json.dumps(t))
" 2>/dev/null)

if [[ "$is_valid" != true ]]; then
  echo "Invalid transition: $FROM → $TO"
  echo "Valid transitions:"
  python3 -c "
import json
with open('$MACHINE_FILE') as f:
    m = json.load(f)
for t in m['transitions']:
    f = t['from'] if t['from'] != '*' else 'ANY'
    print(f'  {f} → {t[\"to\"]} ${t.get(\"reason\",\"\")}')
" 2>/dev/null || echo "  (unable to read machine.json)"
  exit 1
fi

# 2. Check whether the target state has a gate
gate_name=""
if [[ -f "$GATES_FILE" ]]; then
  gate_name=$(python3 -c "
import json
with open('$GATES_FILE') as f:
    g = json.load(f)
target = '$TO'
for gate in g['gates']:
    if target in gate['applies_to']:
        print(gate['name'])
        break
" 2>/dev/null || echo "")
fi

# 3. If a gate exists, run its script
if [[ -n "$gate_name" ]]; then
  gate_script="$SCRIPT_DIR/gates/$gate_name.sh"
  if [[ -f "$gate_script" ]]; then
    echo "Gate: $gate_name"
    if ! bash "$gate_script"; then
      echo "Transition blocked: $FROM → $TO (gate: $gate_name)"
      exit 1
    fi
    echo "Gate passed: $gate_name"
    gates_passed="$gate_name"
  else
    echo "Gate script does not exist: $gate_script (skipped)"
    gates_passed=""
  fi
else
  gates_passed=""
fi

# 4. Write to the journal
mkdir -p "$JOURNAL_DIR"
journal_file="$JOURNAL_DIR/$(date +%Y-%m-%d).json"
entry=$(cat <<EOF
{"timestamp":"$(date -Iseconds)","from":"$FROM","to":"$TO","level":"$LEVEL","gates_passed":${gates_passed:+["$gates_passed"]},"reason":"$REASON","session":"agent-enforcement"}
EOF
)
echo "$entry" >> "$journal_file"

# 5. Print the summary
echo ""
echo "=== State Transition Complete ==="
echo "Transition: $FROM → $TO"
echo "Level: $LEVEL"
echo "Gate: ${gates_passed:-none}"
echo "Journal: $journal_file"
```

- [ ] **Step 2: Make executable**

```bash
chmod +x governance/transition.sh
```

- [ ] **Step 3: Commit**

```bash
git add governance/transition.sh
git commit -m "feat(governance): add transition.sh entry point"
```

---

### Task 7: CI Guard Scripts

**Dependencies:** None | **Estimate:** ~12min

**Files:**
- Create: `scripts/guard-decision-freeze.sh`
- Create: `scripts/guard-test-presence.sh`

- [ ] **Step 1: Create guard-decision-freeze.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# guard-decision-freeze.sh — CI hard guard
# Runs in the PR pipeline to detect decision-freeze violations
# Violation condition: the same PR changes ADRs/specs and implementation code

BASE="${1:-main}"

changed=$(git diff --name-only HEAD "$(git merge-base HEAD "$BASE" 2>/dev/null)" 2>/dev/null || \
         git diff --name-only HEAD~1 2>/dev/null || true)

if [[ -z "$changed" ]]; then
  echo "✅ No changes detected"
  exit 0
fi

adr_count=$(echo "$changed" | grep -cE "^decision-layer/adr/|^context-layer/specs/" || true)
impl_count=$(echo "$changed" | grep -cE "^skills/hybrid/|^skills/superpowers/|^scripts/" || true)

if [[ $adr_count -gt 0 && $impl_count -gt 0 ]]; then
  echo "❌ Decision-freeze violation: both frozen and execution areas changed"
  echo ""
  echo "Frozen-area files ($adr_count):"
  echo "$changed" | grep -E "^decision-layer/adr/|^context-layer/specs/" | sed 's/^/  /'
  echo ""
  echo "Execution-area files ($impl_count):"
  echo "$changed" | grep -E "^skills/hybrid/|^skills/superpowers/|^scripts/" | sed 's/^/  /'
  echo ""
  echo "Fix: split frozen changes into a separate PR or use the change flow to return to Decision Layer"
  exit 1
fi

echo "✅ Decision-freeze check passed"
```

- [ ] **Step 2: Create guard-test-presence.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# guard-test-presence.sh — CI soft check
# Runs in the PR pipeline and warns about code changes without tests
# Warnings do not block; they are recorded only

BASE="${1:-main}"

src_count=$(git diff --name-only --diff-filter=AM HEAD "$(git merge-base HEAD "$BASE" 2>/dev/null)" 2>/dev/null | \
  grep -cP '\.(py|js|ts|go|rs|sh)$' || true)

test_count=$(git diff --name-only --diff-filter=A HEAD "$(git merge-base HEAD "$BASE" 2>/dev/null)" 2>/dev/null | \
  grep -cP '_test\.(py|js|ts|go|rs|sh)$' || true)

if [[ $src_count -gt 0 && $test_count -eq 0 ]]; then
  echo "⚠️  $src_count files changed without adding tests"
  echo "   Add tests before merging"
fi

echo "✅ Test-presence check complete"
```

- [ ] **Step 3: Make both executable**

```bash
chmod +x scripts/guard-decision-freeze.sh scripts/guard-test-presence.sh
```

- [ ] **Step 4: Commit**

```bash
git add scripts/guard-decision-freeze.sh scripts/guard-test-presence.sh
git commit -m "feat(governance): add CI guard scripts"
```

---

### Task 8: aggregate-journal.sh

**Dependencies:** None | **Estimate:** ~5min

**Files:**
- Create: `scripts/aggregate-journal.sh`

- [ ] **Step 1: Create aggregate-journal.sh**

```bash
#!/bin/bash
set -euo pipefail
IFS=$'\n\t'

# aggregate-journal.sh — aggregate all journal files into a process timeline

JOURNAL_DIR="governance/state-journal"

if [[ ! -d "$JOURNAL_DIR" ]]; then
  echo "No journal files found"
  exit 0
fi

echo "=== State Transition Timeline ==="
echo ""

for f in "$JOURNAL_DIR"/*.json; do
  [[ -f "$f" ]] || continue
  while IFS= read -r line; do
    ts=$(echo "$line" | python3 -c "import sys,json; print(json.loads(sys.stdin.read()).get('timestamp',''))" 2>/dev/null || echo "?")
    from=$(echo "$line" | python3 -c "import sys,json; print(json.loads(sys.stdin.read()).get('from',''))" 2>/dev/null || echo "?")
    to=$(echo "$line" | python3 -c "import sys,json; print(json.loads(sys.stdin.read()).get('to',''))" 2>/dev/null || echo "?")
    gates=$(echo "$line" | python3 -c "import sys,json; g=json.loads(sys.stdin.read()).get('gates_passed',[]); print(','.join(g) if g else 'none')" 2>/dev/null || echo "?")
    printf "  %s  %-20s → %-20s [gate: %s]\n" "$ts" "$from" "$to" "$gates"
  done < "$f"
done

echo ""
echo "=== Aggregation Complete ==="
```

- [ ] **Step 2: Make executable**

```bash
chmod +x scripts/aggregate-journal.sh
```

- [ ] **Step 3: Commit**

```bash
git add scripts/aggregate-journal.sh
git commit -m "feat(governance): add journal aggregation script"
```

---

### Task 9: CI Integration

**Dependencies:** Task 7 | **Estimate:** ~8min

**Files:**
- Modify: `.github/workflows/ci.yml`

- [ ] **Step 1: Read current CI file**

```bash
cat .github/workflows/ci.yml
```

- [ ] **Step 2: Add guard steps to validate job**

In the `validate` job, after the "Project integrity validation" step, add:

```yaml
      - name: Decision freeze guard
        run: |
          bash scripts/guard-decision-freeze.sh

      - name: Test presence check
        run: |
          bash scripts/guard-test-presence.sh
```

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/ci.yml
git commit -m "ci(governance): add decision freeze and test presence guards"
```

---

## gs-hybrid Enhancements

### A. Risk Assessment

| Risk | Likelihood | Impact | Mitigation | Related Task |
|------|------|------|---------|:---------:|
| CI guard falsely blocks a valid PR | Low | Medium | guard-test-presence.sh only warns and does not block | Task 7 |
| python3 call fails in transition.sh | Low | Medium | Fall back to an error message when JSON parsing fails | Task 6 |
| test-presence.sh matching rules are inaccurate | Medium | Low | Use loose matching (multiple suffixes and paths) | Task 5 |

### B. Boundary Conditions

| Scenario | Expected Behavior | Handling | Task |
|-----|------|---------|:----:|
| machine.json does not exist | transition.sh exits with an error | File-existence check | Task 6 |
| gates.json has invalid format | transition.sh skips gates | python3 json.load fallback | Task 6 |
| Gate runs outside a Git repository | Gate skips detection | git rev-parse check | Task 4, 5 |
| journal directory does not exist | Create automatically | mkdir -p | Task 6 |
| Multiple journal entries on the same day | Append to the same file | >> append | Task 6 |

### C. Rollback Strategy

- [ ] All files are newly added and do not affect the existing structure.
- [ ] Rollback plan: delete the `governance/` directory, delete the 3 guard/aggregate scripts, and revert CI changes.
- [ ] Commit task by task in order; if one task fails, revert its commit directly.

### D. Change History

| Date | Change | Source |
|------|---------|------|
| 2026-05-19 | Initial version | TASK_DECOMPOSITION writing-plans |
