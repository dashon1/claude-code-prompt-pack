# Acceptance Criteria Checklist

## Pre-Deployment Verification Framework

Use this checklist to systematically verify that feature implementations meet all requirements before deployment.

---

## Prompt Template

```
# ACCEPTANCE CRITERIA VERIFICATION

## Project Information
- Feature: [name]
- PR/Branch: [reference]
- Developer: [name]
- Reviewer: [name]
- Verification date: [date]

## Scope of Verification
- Files changed: [list]
- New files: [list]
- Deleted files: [list]

---

## SECTION 1: FUNCTIONAL REQUIREMENTS

### 1.1 Core Functionality

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | All user stories are implemented | ☐ | |
| [ ] | All acceptance criteria are met | ☐ | |
| [ ] | All happy path scenarios work | ☐ | |
| [ ] | Primary user flow is complete | ☐ | |

### 1.2 User Interactions

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | All buttons/links are functional | ☐ | |
| [ ] | All forms accept valid input | ☐ | |
| [ ] | All forms reject invalid input | ☐ | |
| [ ] | User feedback is provided | ☐ | |
| [ ] | Loading states are implemented | ☐ | |

### 1.3 Data Handling

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Data saves correctly | ☐ | |
| [ ] | Data retrieves correctly | ☐ | |
| [ ] | Data updates correctly | ☐ | |
| [ ] | Data deletes correctly | ☐ | |
| [ ] | Edge cases for empty data work | ☐ | |

---

## SECTION 2: ERROR HANDLING

### 2.1 Input Validation

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Required fields are enforced | ☐ | |
| [ ] | Field format is validated | ☐ | |
| [ ] | Length limits are enforced | ☐ | |
| [ ] | Invalid input shows clear errors | ☐ | |
| [ ] | Edge cases are handled | ☐ | |

### 2.2 Error Responses

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | API errors return proper status codes | ☐ | |
| [ ] | Error messages are user-friendly | ☐ | |
| [ ] | Error states display correctly | ☐ | |
| [ ] | Network failures are handled | ☐ | |
| [ ] | Timeout scenarios are handled | ☐ | |

### 2.3 Recovery Mechanisms

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Retry logic works correctly | ☐ | |
| [ ] | Fallback behavior is appropriate | ☐ | |
| [ ] | User can recover from errors | ☐ | |
| [ ] | No data loss on failures | ☐ | |
| [ ] | Logging captures errors | ☐ | |

---

## SECTION 3: SECURITY REQUIREMENTS

### 3.1 Authentication & Authorization

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Authenticated routes are protected | ☐ | |
| [ ] | Role-based access is enforced | ☐ | |
| [ ] | Unauthorized access is blocked | ☐ | |
| [ ] | Session management works | ☐ | |
| [ ] | Token refresh works | ☐ | |

### 3.2 Data Protection

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Sensitive data is not logged | ☐ | |
| [ ] | Passwords are properly hashed | ☐ | |
| [ ] | API keys are not exposed | ☐ | |
| [ ] | Data encryption is implemented | ☐ | |
| [ ] | HTTPS is enforced | ☐ | |

### 3.3 Input Security

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | XSS prevention is in place | ☐ | |
| [ ] | SQL injection prevention | ☐ | |
| [ ] | CSRF tokens are implemented | ☐ | |
| [ ] | Input is sanitized | ☐ | |
| [ ] | File uploads are validated | ☐ | |

---

## SECTION 4: PERFORMANCE REQUIREMENTS

### 4.1 Response Times

| # | Criterion | Target | Actual | Verified |
|---|-----------|--------|--------|----------|
| [ ] | Page load time | < Xs | Ys | ☐ |
| [ ] | API response time | < Xms | Yms | ☐ |
| [ ] | User action response | < Xms | Yms | ☐ |
| [ ] | Database queries | < Xms | Yms | ☐ |

### 4.2 Resource Usage

| # | Criterion | Target | Actual | Verified |
|---|-----------|--------|--------|----------|
| [ ] | Memory usage | < X MB | Y MB | ☐ |
| [ ] | CPU usage | < X% | Y% | ☐ |
| [ ] | Bundle size | < X KB | Y KB | ☐ |
| [ ] | Initial load | < X KB | Y KB | ☐ |

### 4.3 Scalability

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Handles concurrent users | ☐ | |
| [ ] | Database indexes are used | ☐ | |
| [ ] | Caching is implemented | ☐ | |
| [ ] | Pagination works correctly | ☐ | |

---

## SECTION 5: COMPATIBILITY

### 5.1 Browser Support

| Browser | Version | Tested | Verified |
|---------|---------|--------|----------|
| Chrome | latest | ☐ | ☐ |
| Firefox | latest | ☐ | ☐ |
| Safari | latest | ☐ | ☐ |
| Edge | latest | ☐ | ☐ |

### 5.2 Device Support

| Device | Tested | Verified |
|--------|--------|----------|
| Desktop | ☐ | ☐ |
| Tablet | ☐ | ☐ |
| Mobile | ☐ | ☐ |

### 5.3 Screen Sizes

| Breakpoint | Tested | Verified |
|------------|--------|----------|
| Desktop (>1024px) | ☐ | ☐ |
| Tablet (768-1024px) | ☐ | ☐ |
| Mobile (<768px) | ☐ | ☐ |

---

## SECTION 6: ACCESSIBILITY

### 6.1 Keyboard Navigation

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | All interactive elements reachable | ☐ | |
| [ ] | Focus order is logical | ☐ | |
| [ ] | Tab navigation works | ☐ | |
| [ ] | Escape key closes modals | ☐ | |
| [ ] | Enter activates buttons | ☐ | |

### 6.2 Screen Reader Support

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Alt text for images | ☐ | |
| [ ] | ARIA labels present | ☐ | |
| [ ] | Form labels present | ☐ | |
| [ ] | Error announcements | ☐ | |
| [ ] | Page structure correct | ☐ | |

### 6.3 Visual Accessibility

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Color contrast 4.5:1 minimum | ☐ | |
| [ ] | Text resizable to 200% | ☐ | |
| [ ] | No seizure-inducing content | ☐ | |
| [ ] | Focus indicators visible | ☐ | |

---

## SECTION 7: USER INTERFACE

### 7.1 Layout & Design

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Matches design specifications | ☐ | |
| [ ] | Consistent spacing | ☐ | |
| [ ] | Consistent typography | ☐ | |
| [ ] | Consistent colors | ☐ | |
| [ ] | Responsive layout works | ☐ | |

### 7.2 Components

| Component | States | Verified | Notes |
|-----------|--------|----------|-------|
| Buttons | Default, Hover, Active, Disabled | ☐ | |
| Forms | Default, Error, Success, Disabled | ☐ | |
| Modals | Open, Close, Loading | ☐ | |
| Tables | Default, Empty, Loading, Error | ☐ | |
| Navigation | Default, Active, Hover | ☐ | |

### 7.3 Animations & Transitions

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Transitions are smooth | ☐ | |
| [ ] | Animations respect preferences | ☐ | |
| [ ] | No motion if reduced-motion set | ☐ | |
| [ ] | Loading indicators present | ☐ | |

---

## SECTION 8: TESTING

### 8.1 Unit Tests

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Core logic tested | ☐ | |
| [ ] | Edge cases tested | ☐ | |
| [ ] | Error scenarios tested | ☐ | |
| [ ] | All tests passing | ☐ | |
| [ ] | Coverage meets threshold | ☐ | |

### 8.2 Integration Tests

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | API endpoints tested | ☐ | |
| [ ] | Database operations tested | ☐ | |
| [ ] | Error handling tested | ☐ | |
| [ ] | All tests passing | ☐ | |

### 8.3 E2E Tests

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Critical paths tested | ☐ | |
| [ ] | User flows tested | ☐ | |
| [ ] | All tests passing | ☐ | |

---

## SECTION 9: DOCUMENTATION

### 9.1 Code Documentation

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Functions documented | ☐ | |
| [ ] | Complex logic explained | ☐ | |
| [ ] | Type definitions complete | ☐ | |
| [ ] | Comments are helpful | ☐ | |

### 9.2 User Documentation

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Help text provided | ☐ | |
| [ ] | Error messages actionable | ☐ | |
| [ ] | onboarding complete | ☐ | |

### 9.3 Technical Documentation

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | API documentation updated | ☐ | |
| [ ] | README updated | ☐ | |
| [ ] | Deployment docs updated | ☐ | |

---

## SECTION 10: DEPLOYMENT READINESS

### 10.1 Configuration

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Environment variables set | ☐ | |
| [ ] | Secrets configured | ☐ | |
| [ ] | Feature flags set | ☐ | |
| [ ] | Feature flags configured | ☐ | |

### 10.2 Monitoring

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Logging configured | ☐ | |
| [ ] | Metrics set up | ☐ | |
| [ ] | Alerts configured | ☐ | |
| [ ] | Dashboards available | ☐ | |

### 10.3 Rollback Plan

| # | Criterion | Verified | Notes |
|---|-----------|----------|-------|
| [ ] | Rollback procedure documented | ☐ | |
| [ ] | Rollback tested | ☐ | |
| [ ] | Data migration rollback tested | ☐ | |

---

## VERIFICATION SUMMARY

### Sections Completed
| Section | Progress | Blockers |
|---------|----------|----------|
| 1. Functional Requirements | X/Y | [list] |
| 2. Error Handling | X/Y | [list] |
| 3. Security | X/Y | [list] |
| 4. Performance | X/Y | [list] |
| 5. Compatibility | X/Y | [list] |
| 6. Accessibility | X/Y | [list] |
| 7. User Interface | X/Y | [list] |
| 8. Testing | X/Y | [list] |
| 9. Documentation | X/Y | [list] |
| 10. Deployment Readiness | X/Y | [list] |

### Overall Status
- [ ] **READY FOR DEPLOYMENT**: All criteria met
- [ ] **BLOCKED**: Critical issues found
- [ ] **CONDITIONAL**: Minor issues, approval needed

### Sign-off
- Developer: _________________ Date: _____
- Reviewer: _________________ Date: _____
- Product Owner: _________________ Date: _____

---

## ISSUE TRACKING

### Critical Issues (Must Fix)
| Issue | Location | Description | Assigned To | Status |
|-------|----------|-------------|-------------|--------|
| [issue] | [file] | [description] | [name] | [Open/In Progress/Done] |

### High Priority Issues
| Issue | Location | Description | Assigned To | Status |
|-------|----------|-------------|-------------|--------|
| [issue] | [file] | [description] | [name] | [Open/In Progress/Done] |

### Medium/Low Priority Issues
| Issue | Location | Description | Notes |
|-------|----------|-------------|-------|
| [issue] | [file] | [description] | [can defer?] |

---

## POST-DEPLOYMENT CHECKLIST

### Immediate (First Hour)
- [ ] Monitor error rates
- [ ] Check performance metrics
- [ ] Verify critical features
- [ ] Watch monitoring dashboards

### Short-term (First Day)
- [ ] Review user feedback
- [ ] Check support tickets
- [ ] Verify analytics data
- [ ] Monitor database metrics

### Long-term (First Week)
- [ ] Conduct user research
- [ ] Review success metrics
- [ ] Plan optimizations
- [ ] Schedule retrospective
```

---

## Usage Instructions

### Pre-Verification Setup

1. **Gather Required Materials**
   - Feature implementation branch
   - Original requirements document
   - Design specifications
   - Test coverage reports
   - Performance benchmarks

2. **Set Up Testing Environment**
   - Deploy to staging environment
   - Set up test accounts
   - Prepare test data
   - Configure monitoring

3. **Assign Reviewers**
   - Developer (self-review)
   - Peer developer
   - QA engineer
   - Product owner (for business criteria)

### Verification Process

1. **Systematic Section Review**
   - Work through sections in order
   - Mark each criterion as verified or not
   - Document any issues found
   - Take screenshots or recordings as evidence

2. **Issue Documentation**
   - Log all issues in the tracking section
   - Prioritize based on impact
   - Assign to team members
   - Set remediation deadlines

3. **Sign-off Process**
   - All critical issues must be resolved
   - High-priority issues should be resolved or accepted
   - All reviewers must sign off
   - Document any accepted technical debt

### Deployment Decision

Make deployment decision based on:

- **Ready**: All critical and high-priority issues resolved
- **Conditional**: Major issues resolved, minor issues documented and tracked
- **Blocked**: Critical issues remain unresolved

---

## Quick Reference: Common Issues Found

### Functional Issues
- Missing validation on edge cases
- Incomplete error handling
- Incorrect data persistence
- Race conditions in concurrent operations

### Performance Issues
- N+1 query problems
- Missing database indexes
- Unoptimized images/assets
- Memory leaks in long sessions

### Security Issues
- Insufficient input validation
- Missing authorization checks
- Insecure direct object references
- Exposed sensitive data

### Accessibility Issues
- Missing alt text
- Insufficient color contrast
- Keyboard trap scenarios
- Missing form labels