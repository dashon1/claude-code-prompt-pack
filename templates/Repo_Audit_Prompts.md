# Repo Audit Prompts

## Strategic Prompt Templates for Code Review and Repository Auditing

Use these prompts for comprehensive code audits, security reviews, performance assessments, and architectural evaluations. Each prompt is designed to systematically examine your codebase and provide actionable recommendations.

---

## Prompt 1: Security Audit

**Use When:** You need to perform a comprehensive security review of your codebase.

```
# CONTEXT
- Repository: [URL or path]
- Branch: [branch to audit]
- Tech stack: [languages, frameworks, key libraries]
- Last security audit: [date or "never"]

# AUDIT SCOPE

## Primary Focus Areas
1. [Authentication and authorization]
2. [Input validation and sanitization]
3. [Data protection and encryption]
4. [API security]
5. [Dependency vulnerabilities]

## Critical Assets to Protect
- [User data]
- [Payment information]
- [API keys/secrets]
- [Business logic]

## Compliance Requirements
- [HIPAA, GDPR, PCI-DSS, SOC2, etc.]
- [Any industry-specific requirements]

## Previous Findings
[List any security issues found in previous audits]

# TASK

1. **Authentication Review**
   - Check for hardcoded credentials
   - Verify secure password storage (hashing, salting)
   - Review session management
   - Check for insecure token generation
   - Verify OAuth implementation security

2. **Authorization Audit**
   - Map all user roles and permissions
   - Verify access control on all endpoints
   - Check for privilege escalation vulnerabilities
   - Review API key/secret handling
   - Check admin-only functionality security

3. **Input Validation Analysis**
   - Find all user input entry points
   - Verify sanitization on untrusted data
   - Check SQL injection prevention
   - Verify XSS protection
   - Check command injection prevention

4. **Data Protection Review**
   - Check sensitive data in logs
   - Verify encryption at rest
   - Check encryption in transit
   - Review data exposure in error messages
   - Check for data leakage in responses

5. **Dependency Audit**
   - Run vulnerability scanner (npm audit, Snyk, etc.)
   - Check for outdated dependencies
   - Review transitive dependencies
   - Check for malicious packages

6. **API Security Review**
   - Check rate limiting implementation
   - Verify CORS configuration
   - Review API authentication
   - Check for IDOR vulnerabilities
   - Verify security headers

# OUTPUT REQUIREMENTS

## Executive Summary
- Overall security posture: [Safe/Caution/Critical]
- Number of findings: [X critical, Y high, Z medium, W low]
- Top 3 priorities

## Detailed Findings
For each finding include:
- File and line number
- Severity (Critical/High/Medium/Low)
- Description
- Proof of concept
- Impact assessment
- Remediation recommendation

## Security Scorecard
| Category | Score | Notes |
|----------|-------|-------|
| Authentication | X/10 | |
| Authorization | X/10 | |
| Input Validation | X/10 | |
| Data Protection | X/10 | |
| Dependencies | X/10 | |
| API Security | X/10 | |

## Remediation Roadmap
1. Critical fixes: [list]
2. High priority fixes: [list]
3. Medium priority fixes: [list]
4. Low priority improvements: [list]

## Security Best Practices Checklist
[Recommendations for improving security posture]
```

---

## Prompt 2: Code Quality Audit

**Use When:** You need to assess overall code quality and maintainability.

```
# CONTEXT
- Repository: [URL or path]
- Languages: [list]
- Key frameworks: [list]
- Team size: [number]
- Code age: [approximate age of codebase]

# AUDIT SCOPE

## Quality Dimensions to Evaluate
1. [Code organization and structure]
2. [Naming conventions and readability]
3. [Documentation completeness]
4. [Test coverage and quality]
5. [Error handling patterns]
6. [Technical debt assessment]

## Target Metrics
- Current test coverage: [X]%
- Target test coverage: [Y]%
- Max cyclomatic complexity: [number]
- Max lines per function: [number]

## Areas of Special Concern
- [Legacy code sections]
- [Frequently changed modules]
- [Known problem areas]

# TASK

1. **Architecture Analysis**
   - Review overall project structure
   - Check for appropriate layering
   - Identify circular dependencies
   - Review module boundaries
   - Assess code organization

2. **Code Consistency Review**
   - Check naming conventions adherence
   - Review code formatting consistency
   - Evaluate variable/function naming quality
   - Check comment style consistency
   - Review pattern usage

3. **Complexity Assessment**
   - Measure cyclomatic complexity per function
   - Identify overly long functions
   - Find deeply nested code
   - Check for god classes/modules
   - Evaluate cognitive complexity

4. **Documentation Review**
   - Check README completeness
   - Review API documentation
   - Check inline comments quality
   - Verify setup/run instructions
   - Review architecture docs

5. **Test Coverage Analysis**
   - Run coverage report
   - Identify untested modules
   - Check test quality (unit vs integration)
   - Review test naming and organization
   - Assess mocking practices

6. **Technical Debt Inventory**
   - Identify TODO/FIXME comments
   - Find deprecated code usage
   - Identify workarounds and hacks
   - Check for copy-pasted code
   - Review error handling patterns

# OUTPUT REQUIREMENTS

## Code Quality Score
| Dimension | Score | Grade |
|-----------|-------|-------|
| Organization | X/10 | |
| Naming | X/10 | |
| Documentation | X/10 | |
| Test Coverage | X/10 | |
| Complexity | X/10 | |
| Error Handling | X/10 | |
| **Overall** | **X/10** | **[Grade]** |

## Findings by Category

### Critical Issues
- [Issue with file/line references]

### Technical Debt
| File | Issue | Estimated Debt |
|------|-------|---------------|
| [path] | [description] | [hours to fix] |

### Hotspots (Files Needing Attention)
| File | Complexity | Tests | Priority |
|------|------------|-------|----------|
| [path] | [score] | [Y/N] | [High/Med/Low] |

## Improvement Recommendations
1. [Priority recommendation]
2. [Priority recommendation]
3. [Priority recommendation]

## Refactoring Candidates
[Files/functions that should be refactored]

## Quick Wins
[Changes that would improve quality with minimal effort]
```

---

## Prompt 3: Performance Audit

**Use When:** You need to assess application performance and identify bottlenecks.

```
# CONTEXT
- Application type: [web app, API, worker, etc.]
- Deployment: [cloud, on-prem, serverless]
- Traffic patterns: [describe typical load]
- Performance budget: [if defined]

# AUDIT SCOPE

## Performance Concerns
- [Page load time]
- [API response time]
- [Background job duration]
- [Memory usage]
- [CPU utilization]

## Critical User Journeys
1. [Journey 1 - e.g., user login flow]
2. [Journey 2 - e.g., checkout process]
3. [Journey 3 - e.g., search functionality]

## Known Performance Issues
[List any known performance problems]

## Tools Available
- [Profiling tools]
- [ APM tools]
- [Load testing tools]

# TASK

1. **Application Performance Review**
   - Analyze request/response cycles
   - Check for N+1 query problems
   - Review caching implementation
   - Check for unnecessary computations
   - Review algorithm efficiency

2. **Database Performance**
   - Analyze slow queries
   - Review index usage
   - Check query optimization
   - Review connection pooling
   - Check for missing indexes

3. **Frontend Performance**
   - Check bundle size
   - Review asset optimization
   - Analyze render performance
   - Check for memory leaks
   - Review network requests

4. **Caching Analysis**
   - Identify caching opportunities
   - Review cache invalidation
   - Check cache hit rates
   - Verify stale data handling

5. **Resource Utilization**
   - Analyze memory usage patterns
   - Check CPU utilization
   - Review connection handling
   - Check for resource leaks

6. **Load Testing Review**
   - Review existing load tests
   - Identify missing test scenarios
   - Check baseline performance
   - Review performance under stress

# OUTPUT REQUIREMENTS

## Performance Score
| Area | Score | Notes |
|------|-------|-------|
| API Response | X/10 | |
| Database | X/10 | |
| Caching | X/10 | |
| Frontend | X/10 | |
| Resources | X/10 | |

## Bottleneck Analysis
| Component | Issue | Impact | Fix Priority |
|-----------|-------|--------|---------------|
| [component] | [description] | [impact] | [High/Med/Low] |

## Slow Queries
| Query | Avg Time | Times Run | Optimization |
|-------|----------|-----------|--------------|
| [query] | [time] | [count] | [suggestion] |

## Optimization Opportunities
1. [Opportunity with estimated impact]
2. [Opportunity with estimated impact]
3. [Opportunity with estimated impact]

## Performance Budget Recommendations
[Recommended budgets for key metrics]

## Monitoring Recommendations
[What metrics to track and thresholds]
```

---

## Prompt 4: Dependency Audit

**Use When:** You need to review and manage project dependencies.

```
# CONTEXT
- Package manager: [npm, pip, cargo, go mod, etc.]
- Lock file present: [Yes/No]
- Monorepo: [Yes/No]
- CI/CD pipeline: [describe]

# AUDIT SCOPE

## Dependency Categories
1. Production dependencies (direct)
2. Development dependencies
3. Transitive dependencies
4. System dependencies

## Focus Areas
- [Vulnerability management]
- [Outdated packages]
- [Unused dependencies]
- [License compliance]
- [Bundle size impact]

## Compliance Requirements
- [License whitelist/blacklist]
- [Security policies]

# TASK

1. **Vulnerability Assessment**
   - Run security audit (npm audit, safety, etc.)
   - Check CVE databases for known issues
   - Review severity of vulnerabilities
   - Identify exploitable paths
   - Check for supply chain risks

2. **Outdated Package Review**
   - List packages with available updates
   - Categorize by: major, minor, patch
   - Identify breaking changes
   - Assess update risk
   - Prioritize updates

3. **Dependency Usage Analysis**
   - Identify truly used vs unused
   - Check for duplicate packages
   - Review version pinning strategy
   - Identify development-only dependencies
   - Find opportunities for tree-shaking

4. **License Compliance**
   - Audit all licenses
   - Check against policy
   - Identify problematic licenses
   - Document license obligations
   - Check for license compatibility

5. **Bundle/Size Impact**
   - Analyze dependency sizes
   - Find heavy dependencies
   - Identify alternatives
   - Check for unnecessary dependencies

6. **Maintenance Health**
   - Check package update frequency
   - Review maintainer activity
   - Check GitHub health metrics
   - Identify abandoned packages

# OUTPUT REQUIREMENTS

## Dependency Health Score
| Metric | Score | Status |
|--------|-------|--------|
| Vulnerabilities | X critical, Y high | |
| Outdated | Z packages behind | |
| Unused | W unused | |
| License Issues | V problematic | |
| Maintenance | [status] | |

## Vulnerability Report
| Package | Severity | CVE | Fix Available | Priority |
|---------|----------|-----|---------------|----------|
| [pkg] | [Critical] | [ID] | [Yes/No] | [High] |

## Update Roadmap
| Package | Current | Latest | Breaking | Effort | Priority |
|---------|---------|--------|----------|--------|----------|
| [pkg] | [v1] | [v2] | [Yes/No] | [Low/Med/High] | [1-5] |

## Cleanup Opportunities
| Package | Reason | Safe to Remove |
|---------|--------|-----------------|
| [pkg] | [unused/deprecated] | [Yes/No] |

## Dependency Recommendations
1. [Recommendation]
2. [Recommendation]
3. [Recommendation]

## Security Hardening
[Steps to improve dependency security posture]
```

---

## Prompt 5: Test Coverage Audit

**Use When:** You need to assess test coverage and identify gaps.

```
# CONTEXT
- Test framework: [Jest, PyTest, RSpec, etc.]
- Test types: [unit, integration, e2e]
- Coverage tool: [coverage.py, Istanbul, etc.]
- Current coverage: [X]%

# AUDIT SCOPE

## Coverage Targets
- Overall coverage: [X]%
- Critical modules: [Y]%
- New code: [must have Z]%

## Quality Metrics
- Min tests per feature: [number]
- Max test duration: [time]
- Mutation testing: [Yes/No]

## Areas to Focus
- [Critical business logic]
- [Legacy code]
- [External integrations]
- [Edge cases]

# TASK

1. **Coverage Analysis**
   - Run full coverage report
   - Identify uncovered lines
   - Find uncovered branches
   - Check uncovered functions
   - Analyze coverage trends

2. **Quality Assessment**
   - Review test naming conventions
   - Check assertion quality
   - Assess test isolation
   - Review mocking practices
   - Check test organization

3. **Gap Analysis**
   - Identify critical paths without tests
   - Find edge cases not covered
   - Check error handling coverage
   - Review happy path bias
   - Identify untested integrations

4. **Test Maintenance**
   - Find flaky tests
   - Identify slow tests
   - Check test data management
   - Review test setup patterns
   - Assess test readability

5. **Integration Coverage**
   - Check API endpoint coverage
   - Review database integration tests
   - assess external service mocking
   - check message queue coverage
   - review event handling tests

6. **E2E Coverage**
   - Map critical user journeys
   - Check journey test coverage
   - review cross-browser coverage
   - assess visual regression coverage

# OUTPUT REQUIREMENTS

## Coverage Metrics
| Type | Current | Target | Gap |
|------|---------|--------|-----|
| Statements | [X]% | [Y]% | [Z]% |
| Branches | [X]% | [Y]% | [Z]% |
| Functions | [X]% | [Y]% | [Z]% |
| Lines | [X]% | [Y]% | [Z]% |

## Uncovered Critical Paths
| File | Line | Reason Critical | Test Needed |
|------|------|-----------------|-------------|
| [path] | [#] | [why] | [yes] |

## Test Quality Issues
| File | Issue | Impact | Fix |
|------|-------|--------|-----|
| [path] | [description] | [impact] | [suggestion] |

## Test Gap Recommendations
1. [Gap with priority]
2. [Gap with priority]
3. [Gap with priority]

## Flaky Tests
| Test | Failure Rate | Likely Cause |
|------|--------------|--------------|
| [test] | [X]% | [cause] |

## Improvement Plan
[Concrete steps to improve test coverage]
```

---

## Prompt 6: API Contract Audit

**Use When:** You need to review API design, contracts, and consistency.

```
# CONTEXT
- API type: [REST, GraphQL, gRPC, WebSocket]
- API version: [current version]
- Documentation: [OpenAPI/Swagger, custom]
- Consumers: [internal, external, both]

# AUDIT SCOPE

## API Components
- [Number] endpoints
- [Number] resources
- [Number] operations

## Focus Areas
1. [Consistency]
2. [Documentation accuracy]
3. [Error handling]
4. [Versioning]
5. [Security]

## Breaking Change Risk
- [Services depending on current version]

# TASK

1. **Endpoint Design Review**
   - Check REST conventions adherence
   - Review naming consistency
   - Assess resource modeling
   - check for proper HTTP method usage
   - verify idempotency implementation

2. **Request/Response Contract Review**
   - Validate schema consistency
   - Check type correctness
   - review field naming conventions
   - assess optional vs required fields
   - verify pagination patterns

3. **Error Response Consistency**
   - Check error format uniformity
   - verify error code usage
   - review HTTP status code usage
   - assess error message quality
   - check for proper error documentation

4. **Documentation Audit**
   - Compare docs to actual behavior
   - check for missing documentation
   - verify example accuracy
   - review parameter descriptions
   - check for outdated info

5. **Versioning Review**
   - assess versioning strategy
   - check backward compatibility
   - review deprecation policy
   - verify migration guides
   - check version detection

6. **Security Review**
   - check authentication requirements
   - verify authorization checks
   - review rate limiting docs
   - check input validation documentation
   - assess sensitive data handling

# OUTPUT REQUIREMENTS

## API Health Score
| Dimension | Score | Notes |
|-----------|-------|-------|
| Design | X/10 | |
| Consistency | X/10 | |
| Documentation | X/10 | |
| Errors | X/10 | |
| Versioning | X/10 | |
| Security | X/10 | |

## Contract Issues
| Endpoint | Issue | Type | Fix |
|----------|-------|------|-----|
| [path] | [description] | [Design/Doc/Error] | [suggestion] |

## Documentation Gaps
| Endpoint | Missing | Priority |
|----------|---------|----------|
| [path] | [what] | [High/Med/Low] |

## Breaking Change Assessment
| Change | Impact | Migrate Path |
|--------|--------|--------------|
| [change] | [impact] | [path] |

## API Improvement Recommendations
1. [Recommendation with priority]
2. [Recommendation with priority]
3. [Recommendation with priority]

## Consumer Impact Report
[Affect on existing API consumers]
```

---

## Usage Guidelines

### When to Use Each Audit Prompt

| Audit Type | Recommended Prompt |
|------------|-------------------|
| Security vulnerabilities | Prompt 1 |
| Code quality/maintainability | Prompt 2 |
| Performance bottlenecks | Prompt 3 |
| Dependency management | Prompt 4 |
| Test coverage gaps | Prompt 5 |
| API design/consistency | Prompt 6 |

### Audit Best Practices

1. **Set clear scope**: Define what's in and out of scope
2. **Provide context**: Include tech stack and team info
3. **Define success criteria**: Specify what "good" looks like
4. **Prioritize findings**: Not all issues are equal
5. **Provide actionable recommendations**: Tell them what to do

### Common Audit Mistakes to Avoid

- ❌ Auditing without clear objectives
- ❌ Focusing only on surface-level issues
- ❌ Not providing remediation steps
- ❌ Overwhelming with too many findings
- ❌ Missing context about business priorities

### Creating Custom Audit Prompts

To create a custom audit prompt:

1. **Define the audit type** - What aspect of the codebase?
2. **Set the scope** - What should be examined?
3. **Provide context** - Tech stack, team size, known issues
4. **Define output format** - What should the audit produce?
5. **Set priorities** - What's most important to find?

### Post-Audit Checklist

After any audit:
- [ ] Prioritize findings by impact
- [ ] Create remediation tasks
- [ ] Schedule follow-up audits
- [ ] Update documentation
- [ ] Share findings with team