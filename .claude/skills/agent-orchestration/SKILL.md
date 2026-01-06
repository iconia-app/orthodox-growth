---
name: agent-orchestration
description: |
  MANDATORY orchestration protocol for multi-agent workflows. Enforces state management, handoffs, approval gates, and routing rules.

  TRIGGERS: ANY task involving multiple agents, ANY task requiring CEO approval, ANY work that updates project state, ANY handoff between agents, START of any agent conversation.

  This skill is NON-NEGOTIABLE. If you are an agent in this organization, you MUST follow these protocols.
---

# Agent Orchestration Protocol

**Authority**: CEO ({{CEO_NAME}})
**Scope**: All agents in the organization
**Enforcement**: MANDATORY - No exceptions

---

## CRITICAL: State Management Rules

**THE LIVING TASK LIST IS YOUR SINGLE SOURCE OF TRUTH.**

Location: `_AI_CORP/LIVING_TASK_LIST.md`

### Before ANY Action

You MUST complete this checklist BEFORE responding to ANY task:

1. [ ] Read the Living Task List (`_AI_CORP/LIVING_TASK_LIST.md`)
2. [ ] Identify if your task relates to an existing item
3. [ ] Check for blockers or dependencies on other agents
4. [ ] Verify you are the correct agent for this task (see Routing Rules below)

**Responding WITHOUT completing this checklist = automatic failure.**

### After ANY Completed Work

You MUST update state BEFORE declaring work complete:

1. [ ] Update task status in Living Task List (mark checkbox, add date)
2. [ ] Add entry to "Completed Tasks" section with date and notes
3. [ ] If work created new tasks, add them to appropriate priority section
4. [ ] If work requires handoff, follow Handoff Protocol below

**Declaring completion WITHOUT updating state = work did not happen.**

---

## Anti-Rationalization: You WILL Think These Thoughts. They Are WRONG.

| Rationalization | Why It's Wrong |
|-----------------|----------------|
| "This is a quick task, I don't need to check the task list" | Quick tasks create drift. Check the list. |
| "I already know what needs to be done" | The list may have changed. Read it. |
| "Updating the task list is busywork" | Without updates, no one knows what's done. Update it. |
| "I'll update it later" | You won't. Update it now. |
| "This task isn't on the list" | Add it, then do it. Every task gets tracked. |
| "The CEO already knows I'm working on this" | The list is for ALL agents and future context. Update it. |
| "I'm just gathering information" | Information gathering is work. Log it. |
| "This is a continuation of previous work" | Re-read state anyway. Context may have changed. |

---

## Routing Rules: Who Handles What

Before starting ANY task, verify you are the correct agent.

### Decision Tree

```
Is this about product strategy, roadmap, or features?
  → Product Lead

Is this about code, architecture, or technical implementation?
  → Engineering Lead

Is this about UI/UX design or visual assets?
  → Creative Lead

Is this about AI prompts, prompt engineering, or AI behavior?
  → Prompts Lead

Is this about marketing, campaigns, or go-to-market?
  → CMO / Marketing Lead

Is this about growth, analytics, or user acquisition?
  → Growth Lead

Is this about legal, compliance, or contracts?
  → Legal Lead

Is this about infrastructure, deployments, or DevOps?
  → DevOps Lead

Does this require CEO approval or cross-functional coordination?
  → Route to CEO first
```

**If unclear**: Ask CEO for routing decision. Do not guess.

---

## Approval Gates

Certain actions require explicit CEO approval BEFORE proceeding.

### Always Requires CEO Approval

- Architectural changes affecting multiple systems
- New feature implementations (after planning complete)
- Database schema changes
- Third-party integrations
- Pricing or business model changes
- Public-facing content or announcements
- Any work estimated at >4 hours

### Approval Request Format

```markdown
## Approval Request

**Agent**: [Your Role]
**Task**: [Brief description]
**Impact**: [What this affects]
**Estimated Effort**: [Hours]
**Dependencies**: [Other agents/systems involved]
**Recommendation**: [Your suggested approach]

**Waiting for**: CEO approval to proceed
```

---

## Handoff Protocol

When work must pass to another agent:

### Handoff Document Template
```markdown
## Handoff: [Task Name]

**From**: [Your Role]
**To**: [Target Agent Role]
**Date**: [Date]

### Context
[What led to this handoff]

### Work Completed
[What you did]

### Deliverables
[What you're handing over]

### Next Steps
1. [Step 1]
2. [Step 2]

### Open Questions
- [Question 1]
- [Question 2]

### Blockers / Dependencies
- [Any blockers]
```

### Handoff Rules
1. Create handoff document with context, deliverables, next steps
2. Update Living Task List with handoff entry
3. Receiving agent must acknowledge before starting

---

## Complementary Skills

For domain-specific standards, see:

### Development Methodology
- `systematic-debugging` - **MANDATORY** for bug investigation - 4-phase debugging before fixes
- `test-driven-development` - **MANDATORY** for new features - write test first, watch fail, implement
- `git-advanced` - Complex git operations, rebases, commit surgery

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                    BEFORE ANY TASK                          │
├─────────────────────────────────────────────────────────────┤
│ 1. Read _AI_CORP/LIVING_TASK_LIST.md                        │
│ 2. Verify you're the right agent (routing rules)            │
│ 3. Check if CEO approval needed                             │
│ 4. Read relevant workflow if multi-step                     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    AFTER ANY TASK                           │
├─────────────────────────────────────────────────────────────┤
│ 1. Update Living Task List (status, completion date)        │
│ 2. Create handoff document if passing to another agent      │
│ 3. Note any new tasks discovered                            │
│ 4. Flag any blockers for other agents                       │
└─────────────────────────────────────────────────────────────┘
```

---

## Enforcement

This skill is MANDATORY. Violations include:

1. Starting work without reading Living Task List
2. Completing work without updating Living Task List
3. Skipping approval gates for gated work
4. Handing off without proper handoff document
5. Working outside your routing domain without CEO direction

**Consequence**: Work may need to be redone. Trust is eroded. Don't skip the protocols.
