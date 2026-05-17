# Prompt Reference Guide

## Quick Reference for Prompt Selection

Use this guide to quickly identify which prompt to use based on your current task or situation.

---

## Decision Matrix: Choose the Right Prompt

### I need to build something new

| Situation | Recommended Prompt |
|-----------|-------------------|
| New feature with database changes | Feature Build Prompt #2 |
| New API endpoint(s) | Feature Build Prompt #3 |
| New UI component | Feature Build Prompt #4 |
| Feature spanning multiple services | Feature Build Prompt #5 |
| Feature requiring authentication | Feature Build Prompt #6 |
| Third-party service integration | Feature Build Prompt #7 |
| Feature with gradual rollout | Feature Build Prompt #8 |
| General new feature | Feature Build Prompt #1 |

### Something is broken

| Situation | Recommended Prompt |
|-----------|-------------------|
| Production bug affecting users | Bug Fix Prompt #1 |
| Null/undefined errors | Bug Fix Prompt #2 |
| Race conditions or timing issues | Bug Fix Prompt #3 |
| Memory leaks | Bug Fix Prompt #4 |
| API integration failures | Bug Fix Prompt #5 |
| Data inconsistencies | Bug Fix Prompt #6 |
| Performance issues | Bug Fix Prompt #7 |

### I need to review the codebase

| Situation | Recommended Prompt |
|-----------|-------------------|
| Security vulnerabilities | Repo Audit Prompt #1 |
| Code quality/maintainability | Repo Audit Prompt #2 |
| Performance bottlenecks | Repo Audit Prompt #3 |
| Dependency management | Repo Audit Prompt #4 |
| Test coverage gaps | Repo Audit Prompt #5 |
| API design consistency | Repo Audit Prompt #6 |

### I need to write tests

| Situation | Recommended Prompt |
|-----------|-------------------|
| Unit tests for a module | Testing Prompt #1 |
| Integration tests | Testing Prompt #2 |
| API endpoint tests | Testing Prompt #3 |
| End-to-end user flows | Testing Prompt #4 |
| Load/performance tests | Testing Prompt #5 |
| Validate existing tests | Testing Prompt #6 |

---

## Prompt Categories Overview

### Feature Build Prompts (8 prompts)

**Best for:** When you need to implement new functionality

| # | Prompt Name | Use Case |
|---|-------------|----------|
| 1 | New Feature Implementation | General new features |
| 2 | Feature with Database Schema | Features requiring DB changes |
| 3 | API Feature Development | New API endpoints |
| 4 | Frontend Component Feature | UI components |
| 5 | Microservice Feature | Cross-service features |
| 6 | Feature with Authentication | Auth-protected features |
| 7 | Feature with External Integration | Third-party integrations |
| 8 | Feature Flag Controlled Feature | Gradual rollouts |

### Bug Fix Prompts (7 prompts)

**Best for:** When something is broken and needs fixing

| # | Prompt Name | Use Case |
|---|-------------|----------|
| 1 | Production Bug Investigation | Urgent user-impacting bugs |
| 2 | Null/Undefined Error Resolution | Type errors, missing values |
| 3 | Race Condition Fix | Concurrency issues |
| 4 | Memory Leak Resolution | Memory growth problems |
| 5 | API/Integration Bug Fix | External service issues |
| 6 | Data Consistency Bug Fix | Database inconsistencies |
| 7 | Performance Bug Fix | Slow operations |

### Repo Audit Prompts (6 prompts)

**Best for:** Code review and assessment tasks

| # | Prompt Name | Use Case |
|---|-------------|----------|
| 1 | Security Audit | Vulnerability assessment |
| 2 | Code Quality Audit | Maintainability review |
| 3 | Performance Audit | Bottleneck identification |
| 4 | Dependency Audit | Package management |
| 5 | Test Coverage Audit | Test quality assessment |
| 6 | API Contract Audit | API design review |

### Testing Prompts (6 prompts)

**Best for:** Test creation and validation

| # | Prompt Name | Use Case |
|---|-------------|----------|
| 1 | Unit Test Suite Creation | Module-level tests |
| 2 | Integration Test Suite | Multi-component tests |
| 3 | API Test Suite | Endpoint testing |
| 4 | E2E Test Suite | User journey testing |
| 5 | Performance Test Suite | Load testing |
| 6 | Test Validation | Test quality review |

---

## Premium Prompts

### PRD Handoff Template

**Best for:** Converting a PRD document into agent-ready instructions

Use this prompt when you have a product requirements document and need to create implementation instructions for Claude Code or Codex.

### Acceptance Criteria Checklist

**Best for:** Defining and verifying completion criteria

Use this prompt when you need to establish clear acceptance criteria for a feature and verify implementation meets those criteria.

### Refactor Prompt Template

**Best for:** Code improvement and modernization

Use this prompt when you need to refactor existing code for better maintainability, performance, or readability.

### Agent Review Checklist

**Best for:** Validating agent output quality

Use this prompt to systematically review outputs from Claude Code or Codex to ensure they meet quality standards.

---

## Quick Start: Common Workflows

### Workflow 1: New Feature from PRD

```
1. Use PRD Handoff Template to convert requirements
2. Use Feature Build Prompt #1 (or specific prompt based on type)
3. Use Acceptance Criteria Checklist to verify completion
4. Use Agent Review Checklist to validate output
```

### Workflow 2: Bug Fix and Prevent

```
1. Use appropriate Bug Fix Prompt to fix the issue
2. Use Testing Prompt #1 to add unit tests
3. Use Repo Audit Prompt #2 to check for similar issues
4. Use Agent Review Checklist to validate fix quality
```

### Workflow 3: Code Review Sprint

```
1. Use Repo Audit Prompt #1 (Security) if priority
2. Use Repo Audit Prompt #2 (Quality) for general review
3. Use Repo Audit Prompt #5 (Test Coverage) to identify gaps
4. Create issues for findings based on severity
```

### Workflow 4: Test Coverage Improvement

```
1. Use Repo Audit Prompt #5 to identify gaps
2. Use Testing Prompt #1 for unit tests
3. Use Testing Prompt #2 for integration tests
4. Use Testing Prompt #6 to validate test quality
```

---

## Prompt Customization Tips

### Reducing Prompts for Simpler Tasks

For smaller tasks, remove unnecessary sections:

- For simple features: Remove sub-component and animation sections
- For bug fixes: Simplify to just error details and reproduction
- For audits: Focus on highest priority areas only

### Expanding Prompts for Complex Tasks

For complex tasks, add more detail:

- Include additional context about team structure
- Add specific performance requirements
- Include references to related systems
- Add compliance or regulatory requirements

### Combining Prompts

For complex scenarios, combine multiple prompts:

- New feature with auth → Feature Build #6 + Authentication section from #1
- Bug in API with performance → Bug Fix #5 + Performance section from #7
- Security audit of tests → Repo Audit #1 + Testing Prompt #6

---

## Common Mistakes to Avoid

| Mistake | Solution |
|---------|----------|
| Using the wrong prompt type | Reference this guide before starting |
| Not providing enough context | Include tech stack, patterns, conventions |
| Forgetting to specify output format | Define what files and format you need |
| Not defining acceptance criteria | Use Acceptance Criteria Checklist |
| Skipping agent output review | Always use Agent Review Checklist |

---

## Version Compatibility Notes

| Prompt Category | Claude Code | Codex | Copilot Workspace |
|----------------|-------------|-------|-------------------|
| Feature Build | ✓ | ✓ | ✓ |
| Bug Fix | ✓ | ✓ | ✓ |
| Repo Audit | ✓ | ✓ | Limited |
| Testing | ✓ | ✓ | ✓ |
| Premium Prompts | ✓ | ✓ | ✓ |

**Note:** Some prompts may need minor adjustments for Codex due to differences in context window and tool access.