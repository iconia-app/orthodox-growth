---
name: systematic-debugging
description: |
  Structured debugging methodology that enforces root cause investigation before fixes.
  Based on obra's superpowers skills (9.6k GitHub stars).

  TRIGGERS: Bug investigation, test failures, unexpected behavior, debugging sessions, error analysis.

  MANDATORY when: Encountering ANY bug, test failure, or unexpected behavior - BEFORE proposing fixes.
---

# Systematic Debugging Framework

**Source**: [obra/superpowers](https://github.com/obra/superpowers) - 9.6k stars
**Philosophy**: NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST

---

## The Iron Law

Symptom fixes mask underlying issues and create additional problems. You MUST complete each phase before proceeding to the next. If you haven't completed Phase 1, you CANNOT propose fixes.

---

## Phase 1: Root Cause Investigation

**Required before ANY fix attempt:**

1. **Read error messages completely** - Every word matters
2. **Reproduce the issue consistently** - Document exact steps
3. **Review recent changes** - What changed since it last worked?
4. **Gather diagnostic evidence** - Logs, stack traces, network requests
5. **Trace data flow backward** - Start from symptom, work back to source

### Investigation Template
```markdown
## Bug Investigation: [Brief Description]

### Symptom
- What exactly is happening?
- When does it happen?
- What should happen instead?

### Reproduction Steps
1. [Step 1]
2. [Step 2]
3. [Error occurs at step N]

### Recent Changes
- [ ] New code added?
- [ ] Dependencies updated?
- [ ] Configuration changed?
- [ ] Environment changed?

### Diagnostic Evidence
- Error message:
- Stack trace:
- Relevant logs:
- Network requests:
```

---

## Phase 2: Pattern Analysis

**Required before forming hypotheses:**

1. **Locate working similar code** - Find reference implementations
2. **Study reference implementations thoroughly** - Don't skim
3. **Identify ALL differences** - Between working and broken
4. **Understand required dependencies** - What does this code need?

### Pattern Analysis Questions
- Is there similar code that works? Where?
- What's different about this case?
- What dependencies or state does this require?
- Are there any timing/ordering issues?

---

## Phase 3: Hypothesis Testing

**Apply scientific method:**

1. **Form specific, testable hypothesis**
   - BAD: "Maybe it's a timing issue"
   - GOOD: "The callback fires before the state update completes"

2. **Make ONE minimal change** to test hypothesis

3. **Verify result** before proceeding

4. **If hypothesis fails**, form NEW hypothesis based on evidence

### Hypothesis Template
```markdown
## Hypothesis #N

### Theory
[Specific, testable statement]

### Test Method
[How to verify this hypothesis]

### Expected Result
[What would confirm/deny this]

### Actual Result
[What happened]

### Conclusion
[Confirmed / Denied / Needs more investigation]
```

---

## Phase 4: Implementation

**Only after root cause is confirmed:**

1. **Create failing test case** - Proves the bug exists
2. **Implement targeted fix** - Address root cause ONLY
3. **Verify test passes** - Bug is actually fixed
4. **Check for regressions** - No new issues introduced

### Fix Checklist
- [ ] Root cause identified and documented
- [ ] Failing test created
- [ ] Fix addresses root cause (not symptoms)
- [ ] All existing tests still pass
- [ ] No new warnings or errors
- [ ] Change is minimal and focused

---

## Critical Red Flags

**STOP and return to Phase 1 if you find yourself:**

- Proposing fixes without investigation
- Attempting multiple simultaneous changes
- Assuming understanding without verification
- Making "one more fix attempt" after previous failures
- Saying "let me try..." without a specific hypothesis

---

## Escalation Rule

**When THREE or more fix attempts fail:**

1. **STOP** - Do not make another fix attempt
2. **Document** all attempts and their failures
3. **Question architectural soundness** - Is the design fundamentally broken?
4. **Escalate** - Get fresh eyes on the problem

### Escalation Template
```markdown
## Debugging Escalation

### Bug Description
[Brief description]

### Root Cause Investigation
[What was found]

### Fix Attempts
1. [Attempt 1] - [Result]
2. [Attempt 2] - [Result]
3. [Attempt 3] - [Result]

### Current Hypothesis
[Best guess at this point]

### Questions for Review
- [ ] Is the architecture sound?
- [ ] Is this the right place to fix?
- [ ] Are we missing context?
```

---

## Integration with Other Skills

- Use **test-driven-development** when implementing fixes
- Document fixes appropriately
