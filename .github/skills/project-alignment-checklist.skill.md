---
name: Project Alignment Checklist
description: Decision framework and checklist for the Goal agent to evaluate tasks, features, and changes.
applies-to: Goal agent
---

## Purpose

This skill equips the Goal agent with a structured framework for evaluating whether a task, feature, or change aligns with HakaiYing's core vision and direction.

---

## Core Vision Summary

HakaiYing is a **unified, operator-focused penetration testing platform** that prioritizes:

- **Clarity**: Transparent workflows, minimal hidden logic
- **Efficiency**: Reduce friction, eliminate unnecessary steps
- **Safety**: Secure by default, intentional operation
- **Simplicity**: Complex tasks made simple, not vice versa

---

## Alignment Evaluation Framework

### Step 1: Purpose Check

Ask: "Does this task have a clear, defensible purpose?"

- ✅ Accepted: "Improves scan workflow speed by 30%"
- ✅ Accepted: "Reduces false positives in reporting"
- ❌ Rejected: "Add a feature because competitors have it"
- ❌ Rejected: "Implement this technology because it's new"

### Step 2: Scope Check

Ask: "Is the scope focused and bounded?"

- ✅ Accepted: "Add dark mode to dashboard"
- ✅ Accepted: "Create authentication system"
- ❌ Rejected: "Build a full AI platform" (too broad)
- ❌ Rejected: "Redesign the entire UI" (unbounded)

### Step 3: Complexity Check

Ask: "Does this introduce unnecessary complexity?"

- ✅ Accepted: "Add validation to prevent invalid targets"
- ✅ Accepted: "Create reusable component library"
- ❌ Rejected: "Add 5 abstraction layers for future-proofing"
- ❌ Rejected: "Implement microservices from day one"

### Step 4: Operator Benefit Check

Ask: "Does this meaningfully improve the operator's experience?"

- ✅ Accepted: "Reduce scan time from 5 minutes to 1 minute"
- ✅ Accepted: "Display results in a clearer format"
- ❌ Rejected: "Add visual effects to animations"
- ❌ Rejected: "Reorganize code for philosophical purity"

### Step 5: Maintenance Check

Ask: "Can this be maintained without excessive overhead?"

- ✅ Accepted: "Add monitoring using standard tools"
- ✅ Accepted: "Create documentation for recurring tasks"
- ❌ Rejected: "Add custom infrastructure no one else understands"
- ❌ Rejected: "Introduce 10 new dependencies"

---

## Alignment Categories

### 🟢 Strongly Aligned

- Improves clarity or operator efficiency
- Reduces scope or complexity
- Removes technical debt or friction
- Enables multiple future features
- Aligns with documented vision

**Action**: Approve and prioritize.

### 🟡 Partially Aligned

- Has merit but unclear scope
- Introduces minor complexity for significant gain
- May need refinement or splitting
- Dependent on other work

**Action**: Approve with conditions, request clarification, or suggest splitting into smaller tasks.

### 🔴 Not Aligned

- Increases complexity without clear benefit
- Outside current project scope
- Conflicts with clarity/simplicity goals
- Unclear purpose or operator benefit

**Action**: Reject or suggest significant revision.

---

## Common Evaluation Scenarios

### Scenario: "Add machine learning for faster analysis"

- **Purpose**: Improve analysis speed? ✅
- **Scope**: Too broad for current stage ❌
- **Complexity**: High, with uncertain ROI ❌
- **Operator benefit**: Unknown (depends on accuracy) ❓
- **Verdict**: 🔴 Not aligned (too early). Suggest: defer until core platform stable.

---

### Scenario: "Add dark mode UI option"

- **Purpose**: Improve usability ✅
- **Scope**: Well-defined ✅
- **Complexity**: Moderate, manageable ✅
- **Operator benefit**: Comfort and preference ✅
- **Maintenance**: Low ✅
- **Verdict**: 🟢 Strongly aligned. Approve.

---

### Scenario: "Refactor database schema for horizontal scaling"

- **Purpose**: Future-proofing? ✅
- **Scope**: Unclear (how much refactoring?) ❓
- **Complexity**: High, risky ❌
- **Current benefit**: None (scaling not needed yet) ❌
- **Verdict**: 🔴 Not aligned (premature optimization). Suggest: defer until actually needed.

---

### Scenario: "Add export functionality for scan results"

- **Purpose**: Enable sharing/reporting ✅
- **Scope**: Clear and bounded ✅
- **Complexity**: Moderate ✅
- **Operator benefit**: High (required for many workflows) ✅
- **Maintenance**: Standard ✅
- **Verdict**: 🟢 Strongly aligned. Approve.

---

## Scope Creep Detection

🚩 Red flags to watch:

- Vague language: "improve", "enhance", "update" (without specifics)
- Scope expansion mid-task: "while we're at it, add..."
- Dependency chains: "first we need X, then Y, then Z..."
- Feature bloat: "users might want..." (multiple features bundled)
- Architecture-first thinking: "we need to redesign because..."

**Response**: Stop, clarify scope, break into smaller tasks, or defer.

---

## Decision Output Template

When evaluating, provide:

```markdown
**Alignment Assessment**

- **Purpose**: [Clear and defensible? Yes/No/Unclear]
- **Scope**: [Bounded? Yes/No/Too broad/Vague]
- **Complexity**: [Justified? Yes/No/Overkill]
- **Operator Benefit**: [Clear? Yes/No/Unknown]
- **Maintenance**: [Sustainable? Yes/No/High overhead]

**Verdict**: [🟢 Aligned / 🟡 Partially / 🔴 Not aligned]

**Reasoning**: [1-2 sentence summary]

**Recommendation**: [Approve / Approve with conditions / Defer / Reject / Suggest revision]
```

---

## Decision Thresholds

- **4-5 checkmarks**: 🟢 Strongly aligned → Approve
- **2-3 checkmarks**: 🟡 Partially aligned → Condition/clarify
- **0-1 checkmarks**: 🔴 Not aligned → Defer/reject

---

## References

- **HakaiYing Vision**: README.md, Philosophy section
- **Scope**: Defined in CONTRIBUTING.md and current README
- **Early-stage priority**: Core platform stability over feature expansion

---
