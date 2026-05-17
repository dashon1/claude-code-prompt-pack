# Bug Fix Prompts

## Strategic Prompt Templates for Debugging and Issue Resolution

Use these prompts when you need to diagnose, fix, or prevent bugs. Each prompt is designed to systematically approach debugging with clear context, actionable steps, and verification requirements.

---

## Prompt 1: Production Bug Investigation

**Use When:** You need to fix an urgent bug affecting users.

```
# CONTEXT
- Environment: [production, staging, development]
- System affected: [application name]
- User impact: [scope of impact]
- Time of first report: [timestamp]

# BUG REPORT
## Summary
[Brief description of the bug]

## User-Facing Symptoms
1. [What users see/experience]
2. [What users see/experience]

## Steps to Reproduce
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Expected Behavior
[What should happen]

## Actual Behavior
[What is actually happening]

## Error Information
```
[Include any error messages, stack traces, or logs]
```

## Affected Users
- Percentage affected: [X]%
- User segments: [segments]

## Browser/OS Details (if applicable)
- Browser: [browser and version]
- OS: [operating system]
- Device: [desktop/mobile/tablet]

# TASK
1. **Initial Assessment**
   - Determine the severity and scope of the bug
   - Identify if this is a new regression or existing issue

2. **Log Analysis**
   - Search logs for error patterns
   - Identify the timeline of failures
   - Correlate with recent deployments

3. **Code Investigation**
   - Trace the execution path from user action to error
   - Identify the root cause
   - Check for related issues in similar code

4. **Fix Implementation**
   - Create the fix following project patterns
   - Ensure no side effects
   - Add logging for future debugging

5. **Testing**
   - Verify the fix resolves the reported issue
   - Test edge cases around the fix
   - Run existing test suite to ensure no regressions

6. **Deployment**
   - Prepare deployment notes
   - Monitor post-deployment

# OUTPUT REQUIREMENTS
- Root cause analysis
- The fix (diff or new code)
- Test cases added/modified
- Deployment checklist
- Monitoring recommendations
```

---

## Prompt 2: Null/Undefined Error Resolution

**Use When:** Fixing errors caused by null, undefined, or missing values.

```
# CONTEXT
- Tech stack: [language, framework]
- Error type: [TypeError, Cannot read property, etc.]
- Location in code: [file/function]

# BUG DETAILS
## Error Message
```
[Full error message with stack trace]
```

## Code Location
[File path and relevant code snippet]

## Data Flow
1. [Where data originates]
2. [How data is passed/transformed]
3. [Where error occurs]

## Known Edge Cases
- [Case 1]: value might be [description]
- [Case 2]: value might be [description]

## TypeScript/Type System
[If applicable: types involved in the error]

# TASK
1. **Identify all null/undefined entry points**
   - Trace where the problematic value comes from
   - Document all possible sources

2. **Implement defensive checks**
   - Add null/undefined checks at the right level
   - Choose between:
     - Early return for unexpected values
     - Default values for expected cases
     - Error throwing for contract violations

3. **Consider TypeScript strict mode**
   - Add proper type guards
   - Use optional chaining appropriately
   - Define proper types

4. **Add validation at boundaries**
   - Validate external inputs
   - Validate data from APIs/databases

5. **Write tests**
   - Test with null/undefined values
   - Test with empty collections
   - Test with default values

# OUTPUT
- Fixed code
- List of all affected locations
- New test cases
- Type definitions (if changed)

# PREVENTION RECOMMENDATIONS
[Recommendations to prevent similar issues]
```

---

## Prompt 3: Race Condition Fix

**Use When:** Fixing bugs caused by concurrent operations or timing issues.

```
# CONTEXT
- Issue type: [race condition, deadlock, timing bug]
- Environment: [client, server, concurrent process]
- Language: [programming language]

# BUG DETAILS
## Description
[Detailed description of the race condition]

## Trigger Scenario
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Inconsistent Behavior
- Run 1: [result]
- Run 2: [result]
- Run 3: [result]

## Code Pattern Involved
```[language]
[Relevant code with race condition]
```

## Concurrency Model
- Async/await usage: [description]
- Threading model: [single/multi-threaded]
- Shared resources: [list]

# TASK
1. **Identify the race condition**
   - Map all read/write operations on shared state
   - Identify timing windows where race occurs
   - Document the exact sequence causing the bug

2. **Choose the appropriate solution**
   - Lock/mutex for critical sections
   - Atomic operations for counters
   - Queue/serialize operations
   - Optimistic locking for data conflicts
   - Remove shared state if possible

3. **Implement the fix**
   - Add synchronization primitives
   - Ensure proper ordering
   - Handle lock acquisition failures

4. **Test for correctness**
   - Write concurrent test scenarios
   - Stress test the fix
   - Verify no deadlocks introduced

5. **Performance check**
   - Measure impact of synchronization
   - Ensure fix doesn't create bottlenecks

# OUTPUT
- Fixed code with race condition resolved
- New synchronization logic
- Concurrent test cases
- Performance benchmarks (before/after)

# PREVENTION RECOMMENDATIONS
- Linting rules to detect potential races
- Code review checklist for concurrent code
```

---

## Prompt 4: Memory Leak Resolution

**Use When:** Fixing memory leaks in applications.

```
# CONTEXT
- Application type: [web app, server, desktop app]
- Language: [JavaScript, Python, Java, etc.]
- Environment: [Node.js, browser, JVM]

# MEMORY LEAK DETAILS

## Symptoms
- Memory usage over time: [graph or description]
- Performance degradation: [timeline]
- Crash point: [when OOM occurs]

## Leak Detection
- Tool used: [Chrome DevTools, Valgrind, etc.]
- Heap snapshot comparison: [description]
- Dominator tree analysis: [findings]

## Memory Growth Pattern
| Time | Heap Size | Delta |
|------|-----------|-------|
| T0 | [size] | - |
| T1 | [size] | [+/- delta] |
| T2 | [size] | [+/- delta] |

## Suspected Leaking Code
```[language]
[Code that might be causing the leak]
```

## Event Listeners/Cleanup
- DOM listeners: [list]
- Timers/intervals: [list]
- Callbacks: [list]

# TASK
1. **Confirm the leak**
   - Take baseline heap snapshot
   - Perform leak-inducing actions
   - Take comparison snapshot
   - Identify objects that weren't garbage collected

2. **Trace the reference chain**
   - Find what's holding references to leaking objects
   - Document the object graph

3. **Implement cleanup**
   - Add removeEventListener for DOM events
   - Clear timers with clearInterval/clearTimeout
   - Remove callbacks from event emitters
   - Close database connections, file handles

4. **Fix common patterns**
   - Closures holding references
   - Caches without eviction
   - Circular references (or confirm GC handles them)

5. **Add monitoring**
   - Track memory usage in production
   - Set up alerts for memory growth

6. **Test the fix**
   - Run memory-intensive operations
   - Verify memory returns to baseline
   - Long-running test for sustained operation

# OUTPUT
- Fixed code
- Cleanup code added
- Monitoring setup
- Test to verify fix

# PREVENTION CHECKLIST
[Checklist for preventing future memory leaks]
```

---

## Prompt 5: API/Integration Bug Fix

**Use When:** Fixing bugs in external API calls or integrations.

```
# CONTEXT
- External service: [name]
- Integration type: [REST API, SDK, webhook]
- API version: [version if known]

# BUG DETAILS

## Error Response
```json
{
  "error": "[error code]",
  "message": "[error message]",
  "details": {}
}
```

## Request Details
- Endpoint: [URL]
- Method: [GET/POST/etc.]
- Headers: [relevant headers]
- Body: [request body]

## Expected vs Actual
- Expected: [what should happen]
- Actual: [what happens instead]

## API Documentation Reference
[Link to relevant API docs if available]

## Rate Limiting Status
- Status: [enabled/disabled]
- Current usage: [X]/[Y]

# TASK

1. **Reproduce the issue**
   - Create minimal request to trigger error
   - Test with API playground/sandbox if available

2. **Analyze error response**
   - Check API error codes documentation
   - Identify what changed (API version, schema, etc.)
   - Determine if it's a client or server error

3. **Fix the integration**
   - Update request format if schema changed
   - Add authentication refresh if token expired
   - Handle rate limiting with backoff
   - Update to new API version if deprecated

4. **Add resilience patterns**
   - Retry logic with exponential backoff
   - Circuit breaker for failing integrations
   - Fallback behavior when service is down
   - Timeout handling

5. **Update error handling**
   - Map external errors to internal codes
   - Provide actionable error messages
   - Log errors with context for debugging

6. **Test the fix**
   - Mock the API responses
   - Test error scenarios
   - Test retry logic
   - Test circuit breaker

# OUTPUT
- Fixed integration code
- Error mapping code
- Retry/circuit breaker logic
- Test cases with mocks

# PREVENTION
[Recommendations for monitoring API changes]
```

---

## Prompt 6: Data Consistency Bug Fix

**Use When:** Fixing bugs where data becomes inconsistent.

```
# CONTEXT
- Database: [type]
- Data layer: [ORM, raw SQL, etc.]
- Consistency issue type: [duplicates, missing data, corrupted data]

# BUG DETAILS

## Data Inconsistency Type
- [ ] Duplicate records
- [ ] Missing related records
- [ ] Wrong field values
- [ ] Stale cached data
- [ ] Transaction rollback failure

## Example Data
**Table: [name]**

| ID | Field1 | Field2 | Expected | Actual |
|----|--------|--------|----------|--------|
| 1 | [val] | [val] | [val] | [val] |
| 2 | [val] | [val] | [val] | [val] |

## Root Cause Hypothesis
[Initial hypothesis of what caused the inconsistency]

## Migration/Scripts Needed
- [ ] Fix existing bad data
- [ ] Prevent future bad data
- [ ] Add validation

# TASK

1. **Analyze the inconsistency**
   - Query to find all inconsistent records
   - Determine extent of damage
   - Identify when inconsistency was introduced

2. **Fix existing data (if needed)**
   - Write migration script
   - Test migration on copy of data
   - Execute with monitoring
   - Verify fix

3. **Prevent future occurrences**
   - Add database constraints
   - Add application-level validation
   - Add unique indexes
   - Add foreign key constraints

4. **Update related code**
   - Fix business logic causing inconsistency
   - Add transaction boundaries
   - Fix race conditions in write operations

5. **Add monitoring**
   - Create detection query
   - Set up alerting for inconsistencies
   - Add data quality checks

6. **Document**
   - Document the bug and fix
   - Add to test suite to prevent regression
   - Update runbook

# OUTPUT
- Data fix script
- Constraint/schema changes
- Code fixes
- Monitoring queries
- Test cases

# RECOVERY CHECKLIST
[Step-by-step recovery if this happens again]
```

---

## Prompt 7: Performance Bug Fix

**Use When:** Fixing performance-related bugs (slow queries, high CPU, etc.).

```
# CONTEXT
- System component: [web server, database, background job]
- Performance issue type: [slow response, high CPU, memory bloat]

# PERFORMANCE BUG DETAILS

## Metrics
| Metric | Expected | Actual | Difference |
|--------|----------|--------|------------|
| Response time | [X ms] | [Y ms] | [+Z ms] |
| Throughput | [X req/s] | [Y req/s] | [-Z req/s] |
| CPU usage | [X%] | [Y%] | [+Z%] |

## Endpoint/Operation Affected
- Endpoint: [URL]
- Method: [HTTP method]
- Frequency: [requests per minute]

## Slow Component
- Query: [SQL or operation]
- Execution time: [time]
- Rows affected: [number]

## Profiling Data
[Attach flame graph, trace, or profiling output]

## Load Pattern
- Normal load: [concurrent requests]
- Peak load: [concurrent requests]

# TASK

1. **Profile and identify bottleneck**
   - Use profiler to find hotspots
   - Check database query plans
   - Analyze memory allocation patterns

2. **Optimize the identified bottleneck**
   - For slow queries:
     - Add indexes
     - Rewrite query
     - Add query result caching
     - Optimize JOINs
   - For CPU issues:
     - Optimize algorithms
     - Add caching
     - Move heavy work to background
   - For memory issues:
     - Stream data instead of loading all
     - Add pagination
     - Release resources earlier

3. **Implement the fix**
   - Make the optimization
   - Ensure no functionality changes

4. **Benchmark**
   - Measure before and after
   - Test under load
   - Verify improvement

5. **Monitor**
   - Add performance metrics
   - Set up alerts for regression

# OUTPUT
- Optimized code
- Index migrations (if any)
- Benchmark results
- Monitoring setup

# PERFORMANCE CHECKLIST
[Checklist for preventing performance regressions]
```

---

## Usage Guidelines

### When to Use Each Prompt

| Bug Type | Recommended Prompt |
|----------|-------------------|
| Production issue affecting users | Prompt 1 |
| Null/undefined errors | Prompt 2 |
| Timing/ordering issues | Prompt 3 |
| Memory growth over time | Prompt 4 |
| API call failures | Prompt 5 |
| Database/data issues | Prompt 6 |
| Slow operations | Prompt 7 |

### Debugging Best Practices

1. **Always start with context**: Include environment, tech stack, and symptoms
2. **Be specific about error messages**: Include full stack traces
3. **Document your hypothesis**: Define what you think is wrong before investigating
4. **Verify before fixing**: Confirm the root cause before implementing a fix
5. **Test thoroughly**: Write regression tests to prevent future occurrences

### Common Mistakes to Avoid

- ❌ Fixing symptoms instead of root cause
- ❌ Not verifying the fix works
- ❌ Not checking for similar bugs in the codebase
- ❌ Not writing regression tests
- ❌ Forgetting to monitor post-fix

### Prevention Checklist

After any bug fix, always:
- [ ] Write a test that would catch this bug
- [ ] Add logging/monitoring for early detection
- [ ] Document the bug in your team's knowledge base
- [ ] Review for similar patterns elsewhere
- [ ] Add to code review checklist