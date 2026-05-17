# Refactor Prompt Template

## Code Improvement and Modernization Framework

Use these prompts when you need to refactor existing code for better maintainability, performance, readability, or architectural improvement.

---

## Prompt 1: General Code Refactoring

**Use When:** You need to improve code quality without changing functionality.

```
# REFACTORING TASK

## Context
- Repository: [URL or path]
- Branch: [branch name]
- Target code: [files/modules to refactor]
- Refactoring goal: [maintainability, performance, readability]

## Current State Analysis

### Code Under Review
```[language]
[Include or reference the code to be refactored]
```

### Current Issues
- [Issue 1]: [description]
- [Issue 2]: [description]
- [Issue 3]: [description]

### Dependencies
- Called by: [files/functions]
- Calls: [files/functions]
- Shared state: [if any]

## Refactoring Goals

### Primary Goal
[Main objective of the refactoring]

### Secondary Goals
1. [Goal 1]
2. [Goal 2]
3. [Goal 3]

### Constraints
- Must maintain: [backward compatibility, API contract, behavior]
- Cannot change: [specific elements]
- Performance budget: [if applicable]

## Requirements

### Functionality Preservation
- All existing tests must pass
- No breaking changes to public API
- Behavior must remain identical
- Edge cases must continue to work

### Quality Targets
- Reduce complexity score: [target]
- Improve readability score: [target]
- Maintain test coverage: [X]%

### Documentation
- Update inline comments
- Update function documentation
- Update README if needed

## TASK

1. **Analyze Current Code**
   - Measure current complexity
   - Identify code smells
   - Map dependencies
   - Review test coverage

2. **Plan Refactoring Approach**
   - Break into small steps
   - Order changes to minimize risk
   - Identify rollback points
   - Plan test strategy

3. **Execute Refactoring**
   - Make one change at a time
   - Run tests after each change
   - Document significant decisions
   - Review intermediate results

4. **Verify Results**
   - All tests pass
   - No regression in behavior
   - Metrics improved
   - Documentation updated

## OUTPUT REQUIREMENTS

### Changes Made
| File | Change Type | Description |
|------|-------------|-------------|
| [file] | [type] | [description] |

### Metrics Comparison
| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Cyclomatic complexity | [X] | [Y] | [+/-] |
| Lines of code | [X] | [Y] | [+/-] |
| Test coverage | [X]% | [Y]% | [+/-] |

### Test Results
- Tests passing: [X]/[Y]
- New tests added: [number]
- Tests modified: [number]

### Documentation Updates
- Files updated: [list]
- Comments added: [number]
- Functions documented: [number]
```

---

## Prompt 2: Performance Optimization

**Use When:** You need to optimize code for better performance.

```
# PERFORMANCE OPTIMIZATION TASK

## Context
- Application: [name/type]
- Current performance: [description]
- Target performance: [SLAs, benchmarks]
- Profiling data: [attach or reference]

## Performance Issues Identified

### Issue 1: [Name]
- Location: [file, function, line]
- Current performance: [measurement]
- Target performance: [goal]
- Impact: [user impact if not fixed]

### Issue 2: [Name]
- Location: [file, function, line]
- Current performance: [measurement]
- Target performance: [goal]
- Impact: [user impact if not fixed]

## Profiling Data

```
[Attach flame graphs, traces, or performance measurements]
```

## Optimization Constraints
- Maximum latency increase: [Xms]
- Memory budget: [limit]
- CPU budget: [limit]
- Backward compatibility: [requirements]

## Requirements

### Performance Targets
| Metric | Current | Target | Priority |
|--------|---------|--------|----------|
| [Metric 1] | [X] | [Y] | High |
| [Metric 2] | [X] | [Y] | Medium |
| [Metric 3] | [X] | [Y] | Low |

### Non-Functional Requirements
- Maintain functionality: [Yes/No]
- Keep API compatible: [Yes/No]
- Zero downtime: [Yes/No]

## TASK

1. **Analyze Performance Bottleneck**
   - Profile to confirm root cause
   - Identify hot paths
   - Measure impact of different approaches
   - Consider trade-offs

2. **Design Optimization**
   - Evaluate multiple approaches
   - Consider complexity vs benefit
   - Plan implementation steps
   - Identify risks

3. **Implement Optimization**
   - Apply optimizations systematically
   - Measure after each change
   - Verify no regression
   - Document decisions

4. **Validate and Benchmark**
   - Run performance tests
   - Compare to baseline
   - Verify targets met
   - Check for side effects

## OUTPUT REQUIREMENTS

### Optimization Summary
| Change | Before | After | Improvement |
|--------|--------|-------|-------------|
| [change] | [Xms] | [Yms] | [Z%] |

### Benchmark Results
```
[Before/after comparison data]
```

### Test Results
- Functional tests: [pass/fail]
- Performance tests: [pass/fail]
- Load tests: [pass/fail]

### Trade-offs Documented
| Optimization | Benefit | Cost |
|--------------|---------|------|
| [opt] | [benefit] | [cost] |
```

---

## Prompt 3: Technical Debt Reduction

**Use When:** You need to systematically reduce accumulated technical debt.

```
# TECHNICAL DEBT REDUCTION

## Context
- Repository: [URL]
- Total technical debt: [estimated hours or $]
- Priority focus areas: [list]
- Timeline: [constraints]

## Technical Debt Inventory

### High Priority Debt
| Item | Location | Type | Est. Hours | Impact |
|------|----------|------|------------|--------|
| [item] | [file] | [type] | [hours] | [impact] |

### Medium Priority Debt
| Item | Location | Type | Est. Hours | Impact |
|------|----------|------|------------|--------|
| [item] | [file] | [type] | [hours] | [impact] |

### Low Priority Debt
| Item | Location | Type | Est. Hours | Impact |
|------|----------|------|------------|--------|
| [item] | [file] | [type] | [hours] | [impact] |

## Debt Categories

### Code Quality Debt
- [ ] Duplicated code
- [ ] Complex functions
- [ ] Magic numbers/strings
- [ ] Poor naming
- [ ] Missing documentation

### Architecture Debt
- [ ] Tight coupling
- [ ] God classes/modules
- [ ] Circular dependencies
- [ ] Missing abstractions
- [ ] Inappropriate responsibilities

### Testing Debt
- [ ] Missing tests
- [ ] Brittle tests
- [ ] Slow tests
- [ ] Poor test coverage
- [ ] Flaky tests

### Infrastructure Debt
- [ ] Outdated dependencies
- [ ] Missing monitoring
- [ ] Complex deployment
- [ ] Configuration issues
- [ ] Security vulnerabilities

## Reduction Strategy

### Phase 1: Quick Wins (Week 1-2)
Focus on: [items]
- Remove: [X] items
- Expected impact: [improvement]
- Risk: [level]

### Phase 2: High Impact (Week 3-6)
Focus on: [items]
- Remove: [X] items
- Expected impact: [improvement]
- Risk: [level]

### Phase 3: Foundation (Week 7-12)
Focus on: [items]
- Remove: [X] items
- Expected impact: [improvement]
- Risk: [level]

## Constraints
- Cannot break: [contracts, features]
- Must maintain: [compatibility, tests]
- Resources: [available capacity]

## TASK

1. **Prioritize Debt Items**
   - Assess impact vs effort
   - Consider dependencies
   - Plan safe order
   - Identify blockers

2. **Implement Systematic Changes**
   - Work in small batches
   - Maintain tests
   - Document decisions
   - Review regularly

3. **Track Progress**
   - Measure debt reduction
   - Track velocity
   - Adjust plan as needed
   - Report to stakeholders

4. **Prevent New Debt**
   - Update guidelines
   - Add code review checks
   - Set quality gates
   - Educate team

## OUTPUT REQUIREMENTS

### Debt Reduction Report
| Item | Status | Hours Used | Impact |
|------|--------|------------|--------|
| [item] | [Done/In Progress/TODO] | [X] | [Y] |

### Remaining Debt
| Category | Original | Reduced | Remaining |
|----------|----------|---------|-----------|
| Code Quality | [X] hrs | [Y] hrs | [Z] hrs |
| Architecture | [X] hrs | [Y] hrs | [Z] hrs |
| Testing | [X] hrs | [Y] hrs | [Z] hrs |
| Infrastructure | [X] hrs | [Y] hrs | [Z] hrs |
| **Total** | **[X] hrs** | **[Y] hrs** | **[Z] hrs** |

### Quality Improvements
| Metric | Before | After | Target |
|--------|--------|-------|--------|
| Test coverage | [X]% | [Y]% | [Z]% |
| Code complexity | [X] | [Y] | [Z] |
| Build time | [X]min | [Y]min | [Z]min |

### Prevention Measures
[Actions to prevent future debt accumulation]
```

---

## Prompt 4: Legacy Code Modernization

**Use When:** You need to update legacy code to modern standards.

```
# LEGACY CODE MODERNIZATION

## Context
- Code age: [years]
- Last major update: [date]
- Current tech stack: [versions]
- Target tech stack: [versions]

## Legacy System Analysis

### Technology Stack
| Component | Current | Target | Priority |
|-----------|---------|--------|----------|
| Language | [vX] | [vY] | High |
| Framework | [vX] | [vY] | High |
| Dependencies | [list] | [list] | Medium |
| Infrastructure | [type] | [type] | Low |

### Risk Assessment
| Area | Risk Level | Mitigation |
|------|------------|------------|
| Compatibility | [High/Med/Low] | [strategy] |
| Performance | [High/Med/Low] | [strategy] |
| Security | [High/Med/Low] | [strategy] |
| Testing | [High/Med/Low] | [strategy] |

## Modernization Goals

### Primary Objectives
1. [Objective 1]
2. [Objective 2]
3. [Objective 3]

### Secondary Objectives
1. [Objective 1]
2. [Objective 2]

## Scope

### In Scope
- [Component/file 1]
- [Component/file 2]

### Out of Scope
- [Component/file 1]
- [Component/file 2]

## Migration Strategy

### Approach: [Parallel/Incremental/Big Bang]

### Phase 1: Analysis & Planning
- Document current state
- Identify dependencies
- Plan migration order
- Set up testing infrastructure

### Phase 2: Foundation
- Update build system
- Set up modern tooling
- Create compatibility layers
- Establish patterns

### Phase 3: Core Migration
- Migrate critical components
- Update dependencies
- Implement new patterns
- Maintain compatibility

### Phase 4: Polish
- Remove legacy code
- Update documentation
- Optimize performance
- Clean up technical debt

## TASK

1. **Understand Current System**
   - Document architecture
   - Map all dependencies
   - Identify integration points
   - Review test coverage

2. **Plan Migration Path**
   - Choose approach
   - Define milestones
   - Set up checkpoints
   - Plan rollback

3. **Execute Migration**
   - Work incrementally
   - Maintain tests
   - Verify compatibility
   - Document changes

4. **Validate Results**
   - Run all tests
   - Performance benchmarks
   - Security scan
   - User acceptance testing

## OUTPUT REQUIREMENTS

### Migration Progress
| Phase | Status | Completion | Blockers |
|-------|--------|-------------|----------|
| Phase 1 | [Done/In Progress/TODO] | [X]% | [list] |
| Phase 2 | [Done/In Progress/TODO] | [X]% | [list] |
| Phase 3 | [Done/In Progress/TODO] | [X]% | [list] |
| Phase 4 | [Done/In Progress/TODO] | [X]% | [list] |

### Code Changes
| File | Old | New | Status |
|------|-----|-----|--------|
| [file] | [technology] | [technology] | [Done/Migration/Queued] |

### Test Coverage
| Area | Before | After | Target |
|------|--------|-------|--------|
| Unit tests | [X]% | [Y]% | [Z]% |
| Integration tests | [X]% | [Y]% | [Z]% |

### Lessons Learned
[Document challenges and solutions for future migrations]
```

---

## Prompt 5: Design Pattern Implementation

**Use When:** You need to refactor code to use established design patterns.

```
# DESIGN PATTERN IMPLEMENTATION

## Context
- Current design: [description]
- Target pattern: [pattern name]
- Application: [scope]

## Current Code Structure

### Problem Areas
```[language]
[Show code with design issues]
```

### Identified Issues
- [Issue 1]: [description]
- [Issue 2]: [description]

## Target Design Pattern

### Pattern: [Name]
**Purpose:** [What problem it solves]
**Applicability:** [When to use]

### Pattern Structure
```
[Diagram or description of pattern]
```

### Benefits
1. [Benefit 1]
2. [Benefit 2]
3. [Benefit 3]

## Implementation Plan

### Step 1: Identify Refactoring Targets
- [Component 1]: [reason]
- [Component 2]: [reason]

### Step 2: Extract Interfaces
- [Interface]: [purpose]
- [Interface]: [purpose]

### Step 3: Implement Pattern
- [Step with details]

### Step 4: Update Dependencies
- [Changes needed]

## TASK

1. **Analyze Current Code**
   - Identify violation points
   - Understand relationships
   - Map dependencies

2. **Design Solution**
   - Apply pattern structure
   - Define interfaces
   - Plan implementation order

3. **Implement Pattern**
   - Create new structure
   - Move code incrementally
   - Update references
   - Maintain functionality

4. **Verify and Test**
   - Ensure tests pass
   - Verify behavior unchanged
   - Check performance impact

## OUTPUT REQUIREMENTS

### Pattern Implementation
| Element | Type | Purpose |
|---------|------|---------|
| [name] | [Interface/Class/etc] | [purpose] |

### Code Changes
| Before | After | Files |
|--------|-------|-------|
| [old code] | [new code] | [files] |

### Test Results
- All tests passing: [Yes/No]
- New tests added: [number]
- Coverage: [percentage]
```

---

## Usage Guidelines

### When to Use Each Refactor Prompt

| Scenario | Recommended Prompt |
|----------|-------------------|
| General code quality improvement | Prompt 1 (General) |
| Performance optimization | Prompt 2 (Performance) |
| Reducing technical debt | Prompt 3 (Tech Debt) |
| Updating legacy code | Prompt 4 (Legacy) |
| Implementing design patterns | Prompt 5 (Design Patterns) |

### Refactoring Best Practices

1. **Start Small**: Begin with isolated, low-risk changes
2. **Maintain Tests**: Ensure all tests pass throughout
3. **Take Incremental Steps**: Make one change at a time
4. **Document Decisions**: Record why and how you refactored
5. **Measure Impact**: Track metrics before and after

### Common Mistakes to Avoid

- ❌ Refactoring without tests
- ❌ Making multiple changes at once
- ❌ Changing behavior while claiming refactoring
- ❌ Not documenting the "why"
- ❌ Skipping performance verification

### Pre-Refactoring Checklist

- [ ] Current code is tested
- [ ] You understand the code
- [ ] You have a rollback plan
- [ ] Dependencies are mapped
- [ ] Success criteria are defined