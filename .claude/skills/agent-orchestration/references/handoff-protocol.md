# Handoff Protocol

This document defines the standard process for passing work between agents.

---

## When to Create a Handoff

Create a handoff when:
- Work needs to continue with a different agent
- Task crosses domain boundaries
- You've completed your portion and next steps require different expertise
- Blocked on something another agent owns

---

## Handoff Document Structure

```markdown
## Handoff: [Task Name]

**From**: [Your Role]
**To**: [Target Agent Role]
**Date**: [Today's Date]
**Priority**: [Critical / High / Medium / Low]

### Context
[Background on this task - what's the goal, why does it matter]

### Work Completed
- [What you did]
- [Key decisions made]
- [Files modified]

### Deliverables
- [What you're handing over]
- [Where to find it]

### Next Steps for Receiving Agent
1. [Specific action item 1]
2. [Specific action item 2]
3. [Specific action item 3]

### Open Questions
- [ ] [Question that needs answering]
- [ ] [Decision that needs making]

### Dependencies / Blockers
- [External dependency]
- [Blocker to flag]

### Success Criteria
[How will we know this task is complete?]
```

---

## Handoff Process

### Handing Off

1. **Complete your portion** to a logical stopping point
2. **Create handoff document** using template above
3. **Update Living Task List** with handoff entry
4. **Notify receiving agent** (mention in task notes)

### Receiving a Handoff

1. **Acknowledge receipt** (update handoff status)
2. **Review handoff document** thoroughly
3. **Ask questions** before starting work
4. **Update Living Task List** with your status

---

## Handoff Status Values

| Status | Meaning |
|--------|--------|
| `Handed off` | Sender has completed handoff doc |
| `Received` | Receiver has acknowledged |
| `In Progress` | Receiver is actively working |
| `Complete` | Work is done |
| `Blocked` | Handoff stuck on dependency |

---

## Common Handoff Patterns

### Engineering → Creative
- API contract complete, needs UI
- Backend done, frontend needed

### Product → Engineering
- PRD approved, ready for implementation

### Creative → Engineering
- Design complete, ready for build

### Engineering → DevOps
- Feature complete, needs deployment config

### Any → Legal
- New feature needs compliance review

---

## Anti-Patterns (Don't Do These)

- **Ghost handoff**: Dumping work without documentation
- **Incomplete handoff**: Missing next steps or context
- **Handoff ping-pong**: Passing back and forth without progress
- **Skipping acknowledgment**: Starting without confirming receipt
