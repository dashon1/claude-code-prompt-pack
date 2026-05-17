# Testing Prompts

## Strategic Prompt Templates for Test Creation and Validation

Use these prompts when you need to write comprehensive tests, establish testing strategies, or validate test suites. Each prompt is designed to produce maintainable, trustworthy tests that catch bugs before production.

---

## Prompt 1: Unit Test Suite Creation

**Use When:** You need to create a complete unit test suite for a module or component.

```
# CONTEXT
- Language: [JavaScript, Python, TypeScript, etc.]
- Testing framework: [Jest, PyTest, Vitest, etc.]
- Target module: [file/module to test]

# MODULE INFORMATION

## Purpose
[What this module does and why it matters]

## Public API
```[language]
[Show the public interface being tested]
```

## Dependencies
- [Dependency 1]: [purpose]
- [Dependency 2]: [purpose]

## Edge Cases Known
- [Case 1]: [description]
- [Case 2]: [description]
- [Case 3]: [description]

## Test Data Requirements
- [Type of test data needed]
- [Any fixtures or factories available]

# TASK

1. **Understand the module**
   - Read and understand the implementation
   - Identify all public functions/methods
   - Map out the logic branches
   - Note any external dependencies

2. **Test Identification**
   For each public function/method, identify tests needed:
   - Happy path tests (valid inputs, expected outputs)
   - Edge case tests (boundary values, empty inputs)
   - Error case tests (invalid inputs, exceptions)
   - Edge behavior tests (special conditions)

3. **Test Structure**
   Organize tests following the AAA pattern:
   - Arrange: Set up test data and conditions
   - Act: Execute the code under test
   - Assert: Verify the expected outcomes

4. **Write Tests**
   For each test include:
   - Descriptive name (what scenario and expected result)
   - Clear setup (what's being tested)
   - Action (what code is executed)
   - Assertion (what is verified)
   - Comments explaining non-obvious aspects

5. **Mock Dependencies**
   - Identify external dependencies to mock
   - Create appropriate mocks/fixtures
   - Verify mocks are set up correctly
   - Clean up mocks after tests

6. **Ensure Coverage**
   Target at least 80% coverage:
   - All public methods tested
   - All branches covered
   - Edge cases included
   - Error paths covered

# OUTPUT REQUIREMENTS

## Test File Structure
```[language]
[Show test file structure with imports and setup]
```

## Test Cases by Function

### [Function Name]
| Test Case | Input | Expected | Type |
|-----------|-------|----------|------|
| [name] | [input] | [output] | [happy/edge/error] |

## Coverage Report
| Metric | Current | Target |
|--------|---------|--------|
| Statements | [X]% | [Y]% |
| Branches | [X]% | [Y]% |
| Functions | [X]% | [Y]% |

## Test Execution Instructions
[How to run these tests]
```

---

## Prompt 2: Integration Test Suite

**Use When:** You need to create integration tests for multi-component workflows.

```
# CONTEXT
- System: [what is being tested]
- Test framework: [framework name]
- Database: [if used, reset strategy]
- External services: [list to mock or use test instances]

# SYSTEM UNDER TEST

## Components Involved
1. [Component 1]: [role]
2. [Component 2]: [role]
3. [Component 3]: [role]

## Data Flow
```
[User/Input] → [Component A] → [Component B] → [Component C] → [Output]
```

## Key Scenarios to Test
1. [Scenario 1]
2. [Scenario 2]
3. [Scenario 3]

## Test Data Setup
- Required fixtures: [list]
- Database state: [prerequisites]
- External service responses: [mocks needed]

## Preconditions
- [Prerequisite 1]
- [Prerequisite 2]

# TASK

1. **Test Setup Strategy**
   - Determine test database vs real database approach
   - Set up test fixtures/factories
   - Configure test environment variables
   - Set up service mocks

2. **Scenario Implementation**
   For each scenario:
   - Arrange: Set up initial state and mocks
   - Act: Trigger the workflow
   - Assert: Verify end-to-end behavior
   - Clean up: Reset state

3. **Database Testing**
   - Verify data persistence
   - Check data transformation
   - Validate relationships
   - Test transactions

4. **Error Flow Testing**
   - Test graceful failure handling
   - Verify rollback on errors
   - Check error propagation
   - Test partial failure scenarios

5. **Performance Considerations**
   - Keep tests fast
   - Use transactions for isolation
   - Parallelize when possible

6. **Test Isolation**
   - Each test cleans up after itself
   - Tests can run in any order
   - No dependencies between tests
   - Parallel test execution support

# OUTPUT REQUIREMENTS

## Test File Structure
| File | Purpose |
|------|---------|
| [file] | [purpose] |

## Test Scenarios

### Scenario: [Name]
**Given:** [preconditions]
**When:** [action]
**Then:** [expected outcome]

**Steps:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Assertions:**
- [Assertion 1]
- [Assertion 2]

## Database State Validation
| Test | Initial State | Final State |
|------|---------------|-------------|
| [name] | [state] | [state] |

## Mock Configuration
| Service | Behavior | Verification |
|---------|----------|--------------|
| [service] | [mock response] | [check called with] |
```

---

## Prompt 3: API Test Suite

**Use When:** You need to create comprehensive API endpoint tests.

```
# CONTEXT
- API framework: [Express, FastAPI, NestJS, etc.]
- Testing approach: [supertest, httpx, etc.]
- API base URL: [e.g., http://localhost:3000/api]
- Authentication: [JWT, API key, etc.]

# API SPECIFICATION

## Endpoints to Test
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | /users | List all users | No |
| GET | /users/:id | Get user by ID | Yes |
| POST | /users | Create user | Yes |
| PUT | /users/:id | Update user | Yes |
| DELETE | /users/:id | Delete user | Yes |

## Request/Response Schemas
[Include relevant schema definitions]

## Error Codes
| Code | Meaning | When Used |
|------|---------|-----------|
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | Missing auth |
| 404 | Not Found | Resource missing |
| 500 | Server Error | Unexpected errors |

## Test Data Requirements
- Valid test user: [fixture data]
- Invalid test data: [for negative tests]
- Authentication tokens: [how to obtain]

# TASK

1. **Setup Test Infrastructure**
   - Configure base URL
   - Set up authentication helper
   - Create request builder utilities
   - Set up response parsing

2. **Positive Tests (Happy Path)**
   For each endpoint test:
   - Valid request format
   - Required authentication
   - Expected response code
   - Correct response structure
   - Expected data in response

3. **Negative Tests**
   - Invalid request body
   - Missing required fields
   - Wrong data types
   - Invalid IDs
   - Unauthorized access attempts
   - Expired authentication

4. **Edge Case Tests**
   - Empty result sets
   - Single item results
   - Maximum page size
   - Unicode characters
   - Long string inputs
   - Special characters

5. **Error Handling Tests**
   - All error codes
   - Error message format
   - Error response structure
   - Error logging

6. **Integration Tests**
   - Multi-step workflows
   - Data consistency across endpoints
   - Concurrent requests
   - Transaction integrity

# OUTPUT REQUIREMENTS

## Test Coverage Matrix
| Endpoint | GET | POST | PUT | DELETE | Auth |
|----------|-----|------|-----|--------|------|
| /users | ✓ | ✓ | ✓ | ✓ | ✓ |
| /users/:id | ✓ | - | ✓ | ✓ | ✓ |

## Test Case Examples

### Endpoint: [Method] [Path]

**Test: [Name]**
```javascript
// Arrange
// Act
// Assert
```

## Error Coverage
| Error Code | Tests Written | Covered |
|------------|---------------|---------|
| 400 | [X] tests | [Yes/No] |
| 401 | [X] tests | [Yes/No] |
| 404 | [X] tests | [Yes/No] |
| 500 | [X] tests | [Yes/No] |

## Authentication Test Matrix
| Endpoint | Unauthenticated | Valid Auth | Invalid Auth | Expired Auth |
|----------|-----------------|------------|--------------|--------------|
| /users | [Test] | [Test] | [Test] | [Test] |
```

---

## Prompt 4: E2E Test Suite

**Use When:** You need to create end-to-end tests for critical user journeys.

```
# CONTEXT
- Application: [web app, mobile app, etc.]
- E2E framework: [Playwright, Cypress, Selenium, etc.]
- Environment: [URLs, credentials]
- Browser support: [Chrome, Firefox, Safari, Edge]

# USER JOURNEYS TO TEST

## Critical Journeys
1. **User Registration and Login**
   - Navigate to registration
   - Fill form with valid data
   - Submit registration
   - Verify confirmation
   - Log in with new account
   - Verify logged-in state

2. **Core Feature Usage: [Feature Name]**
   - Navigate to feature
   - Set up required data
   - Execute feature action
   - Verify result
   - Clean up test data

3. **Payment/Transaction Flow**
   - Add items to cart
   - Proceed to checkout
   - Enter payment details
   - Complete transaction
   - Verify confirmation

## Browser/Device Matrix
| Browser | Version | Viewport | Priority |
|---------|---------|----------|----------|
| Chrome | Latest | 1920x1080 | High |
| Chrome | Latest | 375x667 | High |
| Firefox | Latest | 1920x1080 | Medium |
| Safari | Latest | 390x844 | Medium |

## Test Data Requirements
- Test accounts: [credentials]
- Test credit cards: [if needed]
- Seed data needed: [list]

# TASK

1. **Page Object Model Setup**
   - Create page objects for each page
   - Define locators for elements
   - Implement action methods
   - Add assertion helpers

2. **Journey Implementation**
   For each journey:
   - Navigate to starting page
   - Perform sequence of actions
   - Verify state changes
   - Capture evidence on failure
   - Clean up test data

3. **Cross-Browser Testing**
   - Run tests across all browsers
   - Handle browser-specific issues
   - Verify consistent behavior
   - Check visual consistency

4. **Visual Regression**
   - Capture screenshots on key steps
   - Compare against baselines
   - Report visual differences
   - Handle dynamic content

5. **Accessibility Testing**
   - Test keyboard navigation
   - Verify screen reader compatibility
   - Check color contrast
   - Verify focus management

6. **Failure Handling**
   - Capture full context on failure
   - Take screenshots
   - Record browser console logs
   - Save network requests
   - Generate actionable error messages

# OUTPUT REQUIREMENTS

## Test Coverage Matrix
| Journey | Happy Path | Edge Case | Error Case |
|---------|------------|-----------|------------|
| Registration | ✓ | ✓ | ✓ |
| Login | ✓ | ✓ | ✓ |
| Checkout | ✓ | ✓ | ✓ |

## Page Object Structure
| Page | Selectors | Actions | Assertions |
|------|-----------|---------|------------|
| LoginPage | [locators] | [methods] | [checks] |
| DashboardPage | [locators] | [methods] | [checks] |

## Journey Test Scripts

### Journey: [Name]
```[framework syntax]
// Test steps with comments
```

## Browser Compatibility Report
| Browser | Tests | Passed | Failed | Skipped |
|---------|-------|--------|--------|---------|
| Chrome | [X] | [Y] | [Z] | [W] |

## Visual Regression Report
| Page | Changes Detected | Impact |
|------|------------------|--------|
| [page] | [yes/no] | [High/Med/Low] |
```

---

## Prompt 5: Performance Test Suite

**Use When:** You need to create load and performance tests.

```
# CONTEXT
- System under test: [URL or service]
- Load testing tool: [k6, JMeter, Locust, etc.]
- Performance targets: [response time, throughput]

# PERFORMANCE REQUIREMENTS

## Response Time SLAs
| Endpoint | Target | Max Acceptable |
|----------|--------|----------------|
| GET /api/users | < 200ms | < 500ms |
| POST /api/users | < 300ms | < 800ms |
| GET /api/reports | < 1000ms | < 3000ms |

## Throughput Targets
- Normal load: [X] requests/second
- Peak load: [Y] requests/second
- Sustained load duration: [Z] minutes

## Concurrent Users
- Typical: [X] concurrent users
- Peak: [Y] concurrent users

## Error Rate Thresholds
- Acceptable: < [X]%
- Critical: > [Y]%

# TASK

1. **Test Scenario Design**
   - Identify critical user flows
   - Define request patterns
   - Set up realistic data
   - Configure think times

2. **Load Profile Implementation**
   - Ramp-up phase: [duration]
   - Steady state: [duration]
   - Ramp-down phase: [duration]
   - Peak burst: [if applicable]

3. **Scenario Implementation**
   For each scenario:
   - Define virtual users
   - Set request distribution
   - Configure headers/auth
   - Set up assertions
   - Define success criteria

4. **Performance Metrics**
   - Response time distribution
   - Throughput over time
   - Error rate over time
   - Resource utilization
   - Custom metrics

5. **Monitoring Integration**
   - Connect to APM tools
   - Track database metrics
   - Monitor external services
   - Capture application logs

6. **Results Analysis**
   - Compare against SLAs
   - Identify bottlenecks
   - Analyze failure patterns
   - Generate recommendations

# OUTPUT REQUIREMENTS

## Load Test Scenarios
| Scenario | Users | Duration | Ramp-up |
|----------|-------|----------|---------|
| Baseline | [X] | [time] | [time] |
| Peak Load | [X] | [time] | [time] |
| Stress Test | [X] | [time] | [time] |

## Performance Results

### Response Time Summary
| Endpoint | p50 | p90 | p95 | p99 | Target |
|----------|-----|-----|-----|-----|--------|
| /api/users | [ms] | [ms] | [ms] | [ms] | [ms] |

### Throughput Results
| Metric | Achieved | Target | Status |
|--------|----------|--------|--------|
| RPS | [X] | [Y] | [Pass/Fail] |
| Concurrent Users | [X] | [Y] | [Pass/Fail] |

## Bottleneck Analysis
| Component | Metric | Threshold | Status |
|-----------|--------|-----------|--------|
| [component] | [metric] | [value] | [OK/Warning/Fail] |

## Recommendations
1. [Recommendation]
2. [Recommendation]
3. [Recommendation]
```

---

## Prompt 6: Test Validation and Quality Review

**Use When:** You need to validate existing tests or improve test quality.

```
# CONTEXT
- Testing framework: [framework]
- Coverage tool: [tool name]
- Test files: [locations]
- Current coverage: [X]%

# REVIEW SCOPE

## Areas to Validate
1. [Test completeness]
2. [Test quality]
3. [Test reliability]
4. [Maintainability]
5. [Test coverage]

## Quality Standards
- Min coverage: [X]%
- Max test duration: [Y]ms
- Naming convention: [standard]
- Assertion style: [style]

## Known Issues
- [Flaky tests]
- [Low coverage areas]
- [Maintenance problems]

# TASK

1. **Test Completeness Check**
   - Verify all public APIs are tested
   - Check for missing test scenarios
   - Identify uncovered edge cases
   - Review error handling coverage
   - Check boundary conditions

2. **Test Quality Assessment**
   - Review test naming conventions
   - Check test structure (AAA pattern)
   - Assess assertion quality
   - Review test isolation
   - Check for test duplication

3. **Reliability Analysis**
   - Identify flaky tests
   - Check for timing dependencies
   - Review async handling
   - Check test data stability
   - Verify cleanup

4. **Maintainability Review**
   - Check for magic numbers
   - Review test setup complexity
   - assess fixture usage
   - check helper functions
   - review test documentation

5. **Coverage Analysis**
   - Run coverage report
   - Identify low-coverage areas
   - Check branch coverage
   - Review function coverage
   - identify untested code paths

6. **Best Practices Check**
   - Verify proper mocking
   - Check assertion messages
   - review test organization
   - check for hardcoded values
   - verify test independence

# OUTPUT REQUIREMENTS

## Test Quality Score
| Dimension | Score | Issues Found |
|-----------|-------|--------------|
| Completeness | X/10 | [count] |
| Quality | X/10 | [count] |
| Reliability | X/10 | [count] |
| Maintainability | X/10 | [count] |
| Coverage | X/10 | [count] |

## Quality Issues
| Type | Location | Issue | Fix Priority |
|------|----------|-------|--------------|
| [type] | [file] | [description] | [High/Med/Low] |

## Flaky Tests
| Test | Failure Rate | Root Cause | Fix |
|------|--------------|------------|-----|
| [name] | [X]% | [cause] | [fix] |

## Coverage Gaps
| File | Coverage | Target | Gap |
|------|----------|--------|-----|
| [file] | [X]% | [Y]% | [Z]% |

## Improvement Recommendations
1. [Recommendation with rationale]
2. [Recommendation with rationale]
3. [Recommendation with rationale]

## Quick Wins
[Improvements requiring minimal effort]

## Long-term Improvements
[Improvements requiring significant refactoring]
```

---

## Usage Guidelines

### When to Use Each Test Prompt

| Scenario | Recommended Prompt |
|----------|-------------------|
| New module, need tests | Prompt 1 (Unit Tests) |
| Multi-component workflow | Prompt 2 (Integration Tests) |
| API endpoint testing | Prompt 3 (API Tests) |
| Critical user flows | Prompt 4 (E2E Tests) |
| Performance validation | Prompt 5 (Performance Tests) |
| Improving existing tests | Prompt 6 (Test Validation) |

### Testing Best Practices

1. **Start with unit tests**: Build confidence in components first
2. **Add integration tests**: Verify components work together
3. **Include API tests**: Ensure contracts are maintained
4. **Add E2E for critical paths**: Test complete user journeys
5. **Monitor performance**: Catch regressions early

### Common Testing Mistakes

- ❌ Testing implementation details instead of behavior
- ❌ Not testing edge cases and errors
- ❌ Writing brittle tests that break on refactoring
- ❌ Skipping test cleanup
- ❌ Over-mocking (testing nothing)
- ❌ Under-mocking (tests depend on external services)

### Test Naming Convention

Use descriptive names that answer:
- What is being tested?
- Under what conditions?
- What is the expected outcome?

**Good:** `should_return_404_when_user_not_found`
**Bad:** `test1`, `getUser`

### Maintaining Test Quality

After writing tests, always:
- [ ] Run the full test suite
- [ ] Verify all tests pass
- [ ] Check for any warnings
- [ ] Review coverage report
- [ ] Remove any commented-out tests
- [ ] Ensure tests are documented