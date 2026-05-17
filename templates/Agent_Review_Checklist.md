# Agent Review Checklist

## Output Quality Verification Framework

Use this checklist to systematically verify that outputs from Claude Code, Codex, or other coding agents meet quality standards before accepting or deploying the changes.

---

## Prompt Template

```
# AGENT OUTPUT REVIEW

## Submission Information
- Agent: [Claude Code / Codex / Copilot]
- Task: [description]
- Submission date: [date]
- Files changed: [list]

## Scope of Review
- Files to review: [list]
- Complexity: [Low/Medium/High]
- Risk level: [Low/Medium/High]

---

## SECTION 1: CORRECTNESS VERIFICATION

### 1.1 Functionality

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Code compiles without errors | ☐ | |
| [ ] | All imports resolve correctly | ☐ | |
| [ ] | Function signatures match requirements | ☐ | |
| [ ] | Return values are correct | ☐ | |
| [ ] | Edge cases handled | ☐ | |
| [ ] | Error cases handled | ☐ | |

### 1.2 Logic Verification

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Algorithm logic is sound | ☐ | |
| [ ] | Loop termination is guaranteed | ☐ | |
| [ ] | Recursion has base case | ☐ | |
| [ ] | No infinite loops | ☐ | |
| [ ] | No obvious logic errors | ☐ | |
| [ ] | Conditions are complete | ☐ | |

### 1.3 Data Handling

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Data types are correct | ☐ | |
| [ ] | Type conversions are safe | ☐ | |
| [ ] | Null/undefined handling exists | ☐ | |
| [ ] | Array bounds are checked | ☐ | |
| [ ] | Object property access is safe | ☐ | |
| [ ] | String operations are correct | ☐ | |

---

## SECTION 2: CODE QUALITY

### 2.1 Readability

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Variable names are descriptive | ☐ | |
| [ ] | Function names are clear | ☐ | |
| [ ] | Complex logic has comments | ☐ | |
| [ ] | Code structure is logical | ☐ | |
| [ ] | Indentation is consistent | ☐ | |
| [ ] | No overly long functions | ☐ | |

### 2.2 Maintainability

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | No code duplication | ☐ | |
| [ ] | Functions are single-purpose | ☐ | |
| [ ] | Magic numbers have constants | ☐ | |
| [ ] | Configuration is externalized | ☐ | |
| [ ] | Dependencies are minimized | ☐ | |
| [ ] | No commented-out code | ☐ | |

### 2.3 Best Practices

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Follows language conventions | ☐ | |
| [ ] | Uses standard library features | ☐ | |
| [ ] | Error handling is consistent | ☐ | |
| [ ] | Logging is appropriate | ☐ | |
| [ ] | Security considerations addressed | ☐ | |
| [ ] | Performance considerations addressed | ☐ | |

---

## SECTION 3: SECURITY REVIEW

### 3.1 Input Validation

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | User input is validated | ☐ | |
| [ ] | SQL injection prevention | ☐ | |
| [ ] | XSS prevention | ☐ | |
| [ ] | Input sanitization present | ☐ | |
| [ ] | File path validation | ☐ | |
| [ ] | Command injection prevention | ☐ | |

### 3.2 Authentication & Authorization

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Authentication checks present | ☐ | |
| [ ] | Authorization checks present | ☐ | |
| [ ] | Sensitive data not exposed | ☐ | |
| [ ] | Tokens/secrets handled securely | ☐ | |
| [ ] | Sessions managed properly | ☐ | |
| [ ] | RBAC properly implemented | ☐ | |

### 3.2 Data Security

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Passwords hashed properly | ☐ | |
| [ ] | Sensitive data not logged | ☐ | |
| [ ] | Encryption implemented where needed | ☐ | |
| [ ] | HTTPS enforced where needed | ☐ | |
| [ ] | API keys not hardcoded | ☐ | |
| [ ] | Environment variables used | ☐ | |

---

## SECTION 4: TESTING REQUIREMENTS

### 4.1 Unit Test Coverage

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | New functions have tests | ☐ | |
| [ ] | Happy path tested | ☐ | |
| [ ] | Error cases tested | ☐ | |
| [ ] | Edge cases tested | ☐ | |
| [ ] | Test coverage meets threshold | ☐ | |
| [ ] | Tests are deterministic | ☐ | |

### 4.2 Test Quality

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Test names are descriptive | ☐ | |
| [ ] | Tests are independent | ☐ | |
| [ ] | Tests clean up after themselves | ☐ | |
| [ ] | Assertions are clear | ☐ | |
| [ ] | No test code smells | ☐ | |
| [ ] | Mocks are appropriate | ☐ | |

### 4.3 Integration Testing

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | API endpoints tested | ☐ | |
| [ ] | Database operations tested | ☐ | |
| [ ] | External integrations tested | ☐ | |
| [ ] | End-to-end flows tested | ☐ | |
| [ ] | Error scenarios tested | ☐ | |

---

## SECTION 5: DOCUMENTATION

### 5.1 Code Documentation

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Functions have docstrings | ☐ | |
| [ ] | Complex logic is explained | ☐ | |
| [ ] | Types are documented | ☐ | |
| [ ] | Public APIs documented | ☐ | |
| [ ] | README is updated | ☐ | |
| [ ] | Examples provided | ☐ | |

### 5.2 Technical Documentation

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | API documentation updated | ☐ | |
| [ ] | Architecture docs updated | ☐ | |
| [ ] | Deployment docs updated | ☐ | |
| [ ] | Configuration documented | ☐ | |
| [ ] | Dependencies documented | ☐ | |

### 5.3 User Documentation

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | User-facing text is clear | ☐ | |
| [ ] | Help text provided | ☐ | |
| [ ] | Error messages are helpful | ☐ | |
| [ ] | Examples are provided | ☐ | |

---

## SECTION 6: PERFORMANCE

### 6.1 Algorithm Efficiency

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | No obvious inefficiencies | ☐ | |
| [ ] | Appropriate data structures used | ☐ | |
| [ ] | No N+1 queries | ☐ | |
| [ ] | Caching where appropriate | ☐ | |
| [ ] | Lazy loading implemented | ☐ | |
| [ ] | Pagination implemented | ☐ | |

### 6.2 Resource Usage

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Memory usage reasonable | ☐ | |
| [ ] | Connection pooling used | ☐ | |
| [ ] | Resources cleaned up | ☐ | |
| [ ] | No memory leaks | ☐ | |
| [ ] | File handles closed | ☐ | |
| [ ] | Streams properly closed | ☐ | |

### 6.3 Scalability

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Designed for scale | ☐ | |
| [ ] | Stateless where possible | ☐ | |
| [ ] | Database indexes considered | ☐ | |
| [ ] | Load balancing supported | ☐ | |

---

## SECTION 7: ACCESSIBILITY

### 7.1 Web Accessibility (if applicable)

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Semantic HTML used | ☐ | |
| [ ] | ARIA attributes present | ☐ | |
| [ ] | Keyboard navigation works | ☐ | |
| [ ] | Focus indicators visible | ☐ | |
| [ ] | Alt text for images | ☐ | |
| [ ] | Color contrast sufficient | ☐ | |

### 7.2 API Accessibility

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Clear error responses | ☐ | |
| [ ] | Proper HTTP status codes | ☐ | |
| [ ] | Consistent response format | ☐ | |
| [ ] | Documentation available | ☐ | |

---

## SECTION 8: DEPLOYMENT READINESS

### 8.1 Configuration

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Environment variables used | ☐ | |
| [ ] | No hardcoded credentials | ☐ | |
| [ ] | Feature flags configured | ☐ | |
| [ ] | Feature flags documented | ☐ | |
| [ ] | Secrets not in code | ☐ | |
| [ ] | Configuration documented | ☐ | |

### 8.2 Build & Deployment

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Builds successfully | ☐ | |
| [ ] | No build warnings | ☐ | |
| [ ] | Dependencies resolved | ☐ | |
| [ ] | Version updated | ☐ | |
| [ ] | Migration scripts ready | ☐ | |
| [ ] | Rollback plan exists | ☐ | |

### 8.3 Monitoring

| # | Check | Verified | Notes |
|---|-------|----------|-------|
| [ ] | Logging implemented | ☐ | |
| [ ] | Metrics captured | ☐ | |
| [ ] | Alerts configured | ☐ | |
| [ ] | Dashboards available | ☐ | |

---

## REVIEW SUMMARY

### Sections Completed
| Section | Score | Issues |
|---------|-------|--------|
| 1. Correctness | X/Y checks | [count] |
| 2. Code Quality | X/Y checks | [count] |
| 3. Security | X/Y checks | [count] |
| 4. Testing | X/Y checks | [count] |
| 5. Documentation | X/Y checks | [count] |
| 6. Performance | X/Y checks | [count] |
| 7. Accessibility | X/Y checks | [count] |
| 8. Deployment | X/Y checks | [count] |

### Overall Assessment
- Total checks: [X]
- Passed: [Y]
- Failed: [Z]
- **Overall Score**: [X]%

### Decision
- [ ] **APPROVED**: Ready to merge/deploy
- [ ] **REVISION NEEDED**: Fix issues before approval
- [ ] **REJECTED**: Major problems found

---

## ISSUES FOUND

### Critical Issues (Must Fix)
| # | Issue | File | Line | Fix Required |
|---|-------|------|------|--------------|
| 1 | [issue] | [file] | [line] | [fix] |

### High Priority Issues
| # | Issue | File | Line | Fix Required |
|---|-------|------|------|--------------|
| 1 | [issue] | [file] | [line] | [fix] |

### Medium/Low Priority Issues
| # | Issue | File | Line | Suggested Fix |
|---|-------|------|------|--------------|
| 1 | [issue] | [file] | [line] | [fix] |

---

## SIGN-OFF

### Reviewer Checklist
- [ ] I have reviewed all sections
- [ ] I have tested the code
- [ ] I have verified security considerations
- [ ] I approve or request changes

### Decision
- [ ] **APPROVED**: By [name] on [date]
- [ ] **REVISION REQUESTED**: By [name] on [date]

### Next Steps
1. [ ] Address critical issues
2. [ ] Re-submit for review
3. [ ] Merge to branch
4. [ ] Deploy to [environment]
```

---

## Quick Review Checkpoint

For fast reviews, use this abbreviated checklist:

### Minimum Viable Review
- [ ] Code compiles/runs
- [ ] Tests pass
- [ ] No obvious bugs
- [ ] No security issues
- [ ] Code is readable
- [ ] Documentation updated

### Thorough Review Additions
- [ ] Performance acceptable
- [ ] Edge cases handled
- [ ] Error handling complete
- [ ] Best practices followed
- [ ] Maintainable design

### Full Review Additions
- [ ] Accessibility verified
- [ ] Scalability considered
- [ ] Monitoring in place
- [ ] Rollback possible

---

## Common Issues Found During Review

### Correctness Issues
- Logic errors in conditions
- Off-by-one errors in loops
- Incorrect data type usage
- Missing null checks
- Incorrect return values

### Quality Issues
- Unclear variable names
- Overly complex functions
- Duplicated code blocks
- Magic numbers
- Poor error handling

### Security Issues
- Unvalidated user input
- Hardcoded credentials
- SQL concatenation
- Missing authentication checks
- Sensitive data in logs

### Testing Issues
- No test coverage
- Brittle tests
- Untested edge cases
- Incomplete assertions
- Order-dependent tests

---

## Review Session Tips

### Before Starting
1. Understand the task context
2. Know what "done" looks like
3. Identify risk areas
4. Gather testing data

### During Review
1. Start with correctness
2. Move to quality
3. Check security
4. Verify tests
5. Review documentation

### After Review
1. Document all issues
2. Prioritize findings
3. Provide specific feedback
4. Suggest fixes
5. Set timeline for revisions