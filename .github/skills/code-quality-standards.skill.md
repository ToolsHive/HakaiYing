---
name: Code Quality Standards
description: Standards and patterns for the Reviewer agent to evaluate code clarity, simplicity, and maintainability.
applies-to: Reviewer agent
---

## Purpose

This skill gives the Reviewer agent a consistent framework for evaluating code quality with emphasis on clarity, simplicity, and long-term maintainability for HakaiYing.

---

## Core Review Principles

1. **Clarity first**: Code should be easy to understand at a glance
2. **Simplicity**: Use straightforward patterns; avoid clever solutions
3. **Consistency**: Follow established conventions and architecture
4. **Maintainability**: Design for the next developer, not just today
5. **Testability**: Code should be easy to test and debug

---

## Readability Standards

### Naming Conventions

✅ **Good**:
```
const isValidTarget = validateTarget(url);
const scanResults = analyzer.processScan();
const userPermissions = auth.getUserRoles();
```

❌ **Bad**:
```
const vt = validateTarget(url);
const sr = analyzer.ps();
const up = auth.gur();
```

**Rule**: Names should be unambiguous. Avoid abbreviations unless universally recognized.

### Function Length

✅ **Good**: Functions under 20 lines
- Single responsibility
- Easy to test
- Easy to understand

❌ **Bad**: Functions over 50 lines
- Multiple responsibilities
- Hard to test
- Hard to follow logic

**Rule**: If a function needs scrolling to see completely, consider breaking it up.

### Comment Quality

✅ **Good**:
```javascript
// Validate target syntax before attempting connection
const isValid = validateURLFormat(target);
```

❌ **Bad**:
```javascript
// Validate target
const isValid = validateURLFormat(target);

// Comment that just repeats the code
const x = 5; // Set x to 5
```

**Rule**: Comments explain *why*, not *what*. Remove comments that just repeat code.

### Indentation & Formatting

✅ **Standard**:
- 2 or 4 spaces (consistent throughout)
- Max line length: 80-100 characters
- Single responsibility per line
- Clear code blocks (spacing between logical sections)

---

## Architecture & Structure

### Layered Approach

✅ **Accepted pattern**:
```
Controllers → Services → Repositories → Data Models
```

- Controllers: Handle HTTP requests
- Services: Business logic
- Repositories: Data access
- Models: Data structures

❌ **Rejected pattern**:
```
Multiple layers of abstraction with unclear responsibility
Direct database queries in UI code
Mixed concerns (auth + business logic + UI)
```

### Error Handling

✅ **Good**:
```javascript
try {
  const result = await scanner.scan(target);
} catch (error) {
  logger.error('Scan failed', { target, error: error.message });
  throw new ScanError(`Scan failed for ${target}`);
}
```

❌ **Bad**:
```javascript
const result = await scanner.scan(target); // Silent failure
return result; // No error handling
```

**Rule**: Explicit error handling with context, not silent failures.

### Configuration

✅ **Good**:
```
config/
  ├── default.js
  ├── development.js
  ├── production.js
```

❌ **Bad**:
```
Constants scattered throughout codebase
Hardcoded values in code
Configuration files in version control
```

---

## Common Issues to Flag

### 1. Over-Engineering

❌ **Example**:
```javascript
// Builder pattern for something simple
const scannerBuilder = new ScannerBuilder()
  .withTarget(url)
  .withOptions(opts)
  .withValidation()
  .build();
```

✅ **Better**:
```javascript
const scanner = new Scanner(url, opts);
```

**Rule**: Use patterns only if they solve a real problem.

### 2. Unclear Logic

❌ **Example**:
```javascript
if (status & 0x04 && !isNull(result)) {
  return processResult(result);
}
```

✅ **Better**:
```javascript
const isProcessable = (status & 0x04) && result !== null;
if (isProcessable) {
  return processResult(result);
}
```

**Rule**: Extract complex conditions into named variables.

### 3. Silent Failures

❌ **Example**:
```javascript
function getScanStatus(id) {
  return scanCache[id]; // Returns undefined if not found
}
```

✅ **Better**:
```javascript
function getScanStatus(id) {
  if (!scanCache[id]) {
    throw new Error(`Scan ${id} not found`);
  }
  return scanCache[id];
}
```

**Rule**: Fail explicitly, not silently.

### 4. Unnecessary Nesting

❌ **Example**:
```javascript
if (user) {
  if (user.isAdmin) {
    if (scan) {
      if (scan.isValid) {
        // Do something
      }
    }
  }
}
```

✅ **Better**:
```javascript
const isAuthorized = user?.isAdmin && scan?.isValid;
if (!isAuthorized) return;
// Do something
```

**Rule**: Use early returns and guard clauses to flatten nesting.

### 5. Magic Numbers

❌ **Example**:
```javascript
if (retries > 3) { // Why 3?
  return failure;
}
```

✅ **Better**:
```javascript
const MAX_RETRY_ATTEMPTS = 3;
if (retries > MAX_RETRY_ATTEMPTS) {
  return failure;
}
```

**Rule**: Named constants for any hardcoded values.

---

## Testing Expectations

### Testability Indicators

✅ **Good**: Code that is easy to test
- Pure functions (no side effects)
- Dependencies injected (not hardcoded)
- Clear inputs/outputs
- No global state

❌ **Bad**: Code that is hard to test
- Tight coupling
- Hidden dependencies
- Side effects mixed with logic
- Global mutable state

### Test Coverage

- **Core logic**: Aim for 80%+ coverage
- **Edge cases**: Include tests for boundary conditions
- **Error paths**: Test both success and failure scenarios

---

## Performance Review

✅ **Acceptable**:
- Intentional performance trade-offs with documentation
- Profiling data showing the bottleneck
- Optimization that doesn't sacrifice clarity

❌ **Flag**:
- Premature optimization
- Unclear performance impact
- Sacrificing clarity for minor gains

**Rule**: "Make it work, make it clear, make it fast" — in that order.

---

## Security Considerations

✅ **Good**:
- Input validation at entry points
- No SQL injection vulnerabilities
- Safe string concatenation
- Proper error messages (no data leaks)

❌ **Bad**:
- Trusting user input
- Building queries without parameterization
- Exposing internal errors to users
- Logging sensitive data

**Rule**: See Security agent's best practices for detailed checks.

---

## Review Checklist

- [ ] Code is easy to understand without extensive comments
- [ ] Function names clearly describe purpose
- [ ] No deeply nested logic (max 2-3 levels)
- [ ] Error handling is explicit
- [ ] Magic numbers are named constants
- [ ] No obvious performance issues
- [ ] Consistent with project style
- [ ] No commented-out code blocks
- [ ] No obvious security issues
- [ ] Testable (dependencies injectable, side effects isolated)

---

## Output Template

```markdown
**Code Review**

**Overall Assessment**: [Acceptable / Needs revision / Requires major changes]

**Strengths**:
- [Positive observation]

**Issues to Address**:
1. [Issue with specific location/example]
2. [Issue with suggestion]

**Suggestions**:
- [Improvement]

**Blockers** (if any):
- [Must be fixed before merge]

**Final Verdict**: [Approved / Approve with changes / Request redesign]
```

---

## References

- **Architecture**: See project README for system design
- **Conventions**: Check existing codebase for established patterns
- **Security**: See Security agent's best practices skill
- **Goal**: Maintain clarity and simplicity per Goal agent framework

---
