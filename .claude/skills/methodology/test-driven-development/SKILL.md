---
name: test-driven-development
description: |
  Enforces strict TDD methodology: write test first, watch it fail, write minimal code to pass.
  Based on obra's superpowers skills (9.6k GitHub stars).

  TRIGGERS: Implementing features, fixing bugs, writing new functions, adding functionality.

  MANDATORY when: Implementing ANY feature or bugfix - BEFORE writing implementation code.
---

# Test-Driven Development (TDD) Framework

**Source**: [obra/superpowers](https://github.com/obra/superpowers) - 9.6k stars
**Philosophy**: Write the test first. Watch it fail. Write minimal code to pass.

---

## The Iron Law

**No production code should exist without a failing test first.**

If code was written before tests, it MUST be deleted completely and rewritten from scratch following the TDD cycle. This is non-negotiable.

---

## Why Tests MUST Come First

| Tests After Code | Tests Before Code |
|-----------------|-------------------|
| Immediately pass | Must fail first |
| No proof they validate anything | Proves test catches problems |
| Verifies "what was built" | Answers "what should be built" |
| Edge cases discovered too late | Edge cases found during design |
| Tests fit implementation | Implementation fits requirements |

---

## The Red-Green-Refactor Cycle

### RED Phase: Write Failing Test

**Goal**: Define desired behavior with a clear, descriptive test

```typescript
// Step 1: Write the test
describe('calculateTotal', () => {
  it('should sum all items and apply discount', () => {
    const items = [{ price: 100 }, { price: 50 }];
    const discount = 0.1;

    const total = calculateTotal(items, discount);

    expect(total).toBe(135); // 150 - 10%
  });
});
```

**Requirements**:
- Test name clearly describes behavior
- Use real code, not mocks (when possible)
- Test MUST fail before proceeding
- Single assertion per test (when practical)

### GREEN Phase: Write Minimal Code

**Goal**: Make the test pass with the simplest possible implementation

```typescript
// Step 2: Minimal implementation
export function calculateTotal(items, discount) {
  const sum = items.reduce((acc, item) => acc + item.price, 0);
  return sum * (1 - discount);
}
```

**Requirements**:
- ONLY write code to make the test pass
- No extra features or "nice to haves"
- No premature optimization
- No "while I'm here" additions

### REFACTOR Phase: Clean Up

**Goal**: Improve code quality while keeping tests green

```typescript
// Step 3: Refactored implementation
interface Item {
  price: number;
}

export function calculateTotal(items: Item[], discount: number): number {
  if (items.length === 0) return 0;
  if (discount < 0 || discount > 1) throw new Error('Invalid discount');

  const sum = items.reduce((acc, item) => acc + item.price, 0);
  return Math.round(sum * (1 - discount) * 100) / 100;
}
```

**Requirements**:
- All tests must still pass
- Remove duplication
- Improve clarity
- Add types if missing

---

## TDD Workflow Checklist

For every new function/feature:

### Before Writing ANY Code
- [ ] Define the expected behavior
- [ ] Write a failing test for that behavior
- [ ] Run test - confirm it FAILS
- [ ] Understand WHY it fails

### Implementation
- [ ] Write MINIMAL code to pass test
- [ ] Run test - confirm it PASSES
- [ ] If test passes, consider edge cases
- [ ] Write tests for edge cases
- [ ] Repeat cycle for each edge case

### Refactoring
- [ ] All tests green? Good to refactor
- [ ] Improve naming
- [ ] Remove duplication
- [ ] Add types
- [ ] Re-run tests after EVERY change

---

## Common Rationalizations (REJECTED)

| Excuse | Why It's Wrong |
|--------|---------------|
| "I'll test later" | You won't. And if you do, you'll test implementation, not behavior |
| "It's too simple to test" | Simple things break too. And they grow complex |
| "I manually tested it" | Manual tests don't catch regressions |
| "Deleting hours of work is wasteful" | Broken untested code is technical debt |
| "TDD is slower" | TDD prevents debugging time, which is 10x longer |
| "I know what I'm building" | Tests are documentation, not just verification |

---

## TDD with Bug Fixes

When fixing a bug:

1. **Write a test that reproduces the bug**
   ```typescript
   it('should handle empty array', () => {
     const items: Item[] = [];
     const discount = 0.1;

     const total = calculateTotal(items, discount);

     expect(total).toBe(0); // Should not throw
   });
   ```

2. **Run test - confirm it FAILS** (reproduces the bug)

3. **Fix the bug with minimal code**

4. **Run test - confirm it PASSES** (bug is fixed)

5. **Run ALL tests** - ensure no regressions

---

## TDD with Existing Code

When adding to code that wasn't TDD'd:

### Option 1: Characterization Tests (Recommended)
1. Write tests that capture CURRENT behavior
2. These tests document what the code does NOW
3. Then refactor with safety net

### Option 2: Rewrite with TDD
1. Identify the interface/contract
2. Write tests for expected behavior
3. Rewrite implementation following TDD
4. Compare results with original

---

## Quick Reference

```
┌─────────────────────────────────────────────┐
│                TDD CYCLE                     │
├─────────────────────────────────────────────┤
│                                              │
│    ┌──────┐                                  │
│    │ RED  │ ← Write failing test             │
│    └──┬───┘                                  │
│       │                                      │
│       ▼                                      │
│    ┌──────┐                                  │
│    │GREEN │ ← Write minimal code             │
│    └──┬───┘                                  │
│       │                                      │
│       ▼                                      │
│    ┌──────────┐                              │
│    │REFACTOR  │ ← Clean up, tests green      │
│    └──┬───────┘                              │
│       │                                      │
│       └──────────────► Repeat                │
│                                              │
└─────────────────────────────────────────────┘
```
