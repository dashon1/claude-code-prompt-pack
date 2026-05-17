# Feature Build Prompts

## Strategic Prompt Templates for Building New Features

Use these prompts when you need to implement new functionality in your codebase. Each prompt is designed to produce complete, production-ready code with proper error handling, tests, and documentation.

---

## Prompt 1: New Feature Implementation

**Use When:** You need to build a complete new feature from scratch.

```
# CONTEXT
- Project: [Project name and type]
- Repository: [URL or path]
- Current branch: [branch name]
- Tech stack: [languages, frameworks, key libraries]

# FEATURE REQUIREMENT
I need to build a [feature name] that [brief description of what it does].

## Functional Requirements
1. [Specific functionality requirement]
2. [Specific functionality requirement]
3. [Specific functionality requirement]

## Technical Constraints
- Must integrate with: [existing systems or modules]
- Must follow: [coding standards, patterns, or conventions]
- Performance requirements: [any specific performance needs]
- Security requirements: [authentication, authorization, data handling]

## User Stories
- As a [user type], I want to [action] so that [benefit]
- As a [user type], I want to [action] so that [benefit]

# TASK
1. First, explore the existing codebase to understand the architecture and patterns
2. Identify where this feature should live and how it should be structured
3. Create the feature following the existing patterns and conventions
4. Include proper error handling and edge case management
5. Write unit tests achieving at least 80% coverage
6. Update any relevant documentation

# OUTPUT REQUIREMENTS
- Complete implementation code
- List of files created or modified
- Test files for all new functionality
- Update instructions for any configuration files
- Summary of any breaking changes
```

---

## Prompt 2: Feature with Database Schema

**Use When:** Your feature requires database changes.

```
# CONTEXT
- Database type: [PostgreSQL, MySQL, MongoDB, etc.]
- ORM/ODM: [Sequelize, Prisma, Mongoose, etc.]
- Migration strategy: [existing migration pattern]

# FEATURE: [Feature name]

## Data Model
Describe the data model for this feature:

### Entity: [Entity name]
| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| [field] | [type] | [constraints] | [description] |
| [field] | [type] | [constraints] | [description] |

### Relationships
- [Entity A] has many [Entity B] via [relationship]
- [Entity A] belongs to [Entity C] via [foreign key]

## Required Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/[resource] | List all [resource] |
| GET | /api/[resource]/:id | Get single [resource] |
| POST | /api/[resource] | Create new [resource] |
| PUT | /api/[resource]/:id | Update [resource] |
| DELETE | /api/[resource]/:id | Delete [resource] |

## Validation Rules
- [Field]: [validation rule]
- [Field]: [validation rule]

## Authorization
- [Role] can: [permissions]
- [Role] can: [permissions]

# TASK
1. Design and implement the database schema
2. Create migrations following the project's migration patterns
3. Implement models/entities with proper relationships
4. Build REST endpoints with validation and authorization
5. Write integration tests for all endpoints
6. Update API documentation

# OUTPUT
- Migration files
- Model definitions
- Controller/handler code
- Test files
- API documentation updates
```

---

## Prompt 3: API Feature Development

**Use When:** Building a new API endpoint or set of endpoints.

```
# CONTEXT
- API framework: [Express, FastAPI, NestJS, etc.]
- API style: [REST, GraphQL, gRPC]
- Authentication: [JWT, OAuth, API keys, etc.]
- Documentation: [OpenAPI/Swagger, custom]

# FEATURE: [API feature name]

## Endpoint Specification

### [Endpoint name]
**URL:** [full endpoint path]
**Method:** [GET, POST, PUT, DELETE, etc.]
**Auth required:** [Yes/No]

**Request:**
```json
{
  "field": "description and constraints"
}
```

**Response (Success - 200):**
```json
{
  "data": {},
  "meta": {}
}
```

**Response (Error - 4xx/5xx):**
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message"
  }
}
```

## Business Rules
1. [Rule description]
2. [Rule description]

## Rate Limiting
- Limit: [number] requests per [time period]
- Headers: [X-RateLimit-* headers to include]

## Caching
- Cache response: [Yes/No]
- TTL: [time if applicable]
- Invalidation strategy: [strategy]

# TASK
1. Implement the endpoint following the project's API patterns
2. Add request validation and sanitization
3. Implement business logic with proper error handling
4. Add authentication/authorization checks
5. Set up rate limiting if required
6. Configure caching headers if applicable
7. Write comprehensive tests including edge cases
8. Update API documentation

# OUTPUT
- Endpoint implementation
- Validation logic
- Tests (unit + integration)
- Documentation updates
```

---

## Prompt 4: Frontend Component Feature

**Use When:** Building a new UI component or feature.

```
# CONTEXT
- Framework: [React, Vue, Angular, Svelte, etc.]
- Component library: [Material UI, Ant Design, etc.]
- State management: [Redux, Zustand, Pinia, Context, etc.]
- Styling approach: [CSS modules, Tailwind, styled-components, etc.]

# FEATURE: [Feature name]

## Component Structure

### Main Component: [ComponentName]
**Purpose:** [What the component does]
**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| [prop] | [type] | [yes/no] | [value] | [description] |

**States:**
- Loading state
- Empty state
- Error state
- Success state

### Sub-components
- [Component]: [purpose]
- [Component]: [purpose]

## User Interactions
1. [Interaction 1] triggers [action]
2. [Interaction 2] triggers [action]

## Accessibility Requirements
- Keyboard navigation support
- ARIA labels for screen readers
- Color contrast compliance
- Focus management

## Responsive Behavior
- Desktop: [layout description]
- Tablet: [layout description]
- Mobile: [layout description]

## Animation/Transitions
- [Trigger] causes [animation description]

# TASK
1. Create the component following the project's component patterns
2. Implement all states (loading, empty, error, success)
3. Add proper event handlers and state management
4. Ensure accessibility requirements are met
5. Implement responsive behavior
6. Add appropriate animations
7. Write storybook stories or component tests
8. Document component API

# OUTPUT
- Component files
- Storybook/story file
- Test files
- Documentation
```

---

## Prompt 5: Microservice Feature

**Use When:** Building features that span multiple services.

```
# CONTEXT
- Architecture: [microservices, distributed system]
- Communication: [REST, gRPC, message queue, event bus]
- Service registry: [Consul, etcd, Kubernetes]
- Deployment: [Docker, Kubernetes, serverless]

# FEATURE: [Feature name]

## Service Responsibilities

### Service A: [Name]
- Responsibilities: [list]
- Owns: [data, resources]
- Exposes: [endpoints]

### Service B: [Name]
- Responsibilities: [list]
- Owns: [data, resources]
- Exposes: [endpoints]

## Communication Patterns

### Service A → Service B
- Trigger: [event/action]
- Protocol: [HTTP, gRPC, message]
- Payload: [structure]

### Service B → Service A
- Trigger: [event/action]
- Protocol: [HTTP, gRPC, message]
- Payload: [structure]

## Data Flow
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Consistency Requirements
- [Requirement 1]
- [Requirement 2]

## Fault Tolerance
- Retry strategy: [strategy]
- Circuit breaker: [settings]
- Dead letter handling: [approach]

# TASK
1. Design the service boundaries and interfaces
2. Implement Service A with proper error handling
3. Implement Service B with proper error handling
4. Set up communication channels
5. Implement retry logic and circuit breakers
6. Add distributed tracing
7. Write integration tests
8. Create deployment configurations

# OUTPUT
- Service implementations
- Interface definitions
- Communication setup
- Test files
- Deployment configs
- Infrastructure code
```

---

## Prompt 6: Feature with Authentication

**Use When:** Building features that require user authentication.

```
# CONTEXT
- Auth provider: [Auth0, Firebase, custom JWT, OAuth]
- User roles: [list of roles]
- Permission system: [RBAC, ABAC, custom]

# FEATURE: [Feature name]

## Authentication Flow
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Authorization Matrix

| Role | Create | Read | Update | Delete |
|------|--------|------|--------|--------|
| Admin | ✓ | ✓ | ✓ | ✓ |
| User | - | Own only | Own only | Own only |
| Guest | - | Public only | - | - |

## Required Scopes/Permissions
- [Scope 1]: [description]
- [Scope 2]: [description]

## Security Requirements
- CSRF protection: [required/not required]
- Rate limiting: [limits]
- Input sanitization: [requirements]

# TASK
1. Implement authentication verification
2. Set up authorization checks for each operation
3. Handle token refresh and expiration
4. Implement proper error responses for auth failures
5. Add security headers
6. Log authentication events
7. Write auth-related tests
8. Document auth requirements for API consumers

# OUTPUT
- Auth middleware/guards
- Permission checks
- Test files for auth scenarios
- Security documentation
```

---

## Prompt 7: Feature with External Integration

**Use When:** Building features that integrate with third-party services.

```
# CONTEXT
- External service: [name and purpose]
- Integration type: [API, webhook, SDK]
- API docs: [URL if available]

# FEATURE: [Feature name]

## External Service Details
- Base URL: [API base URL]
- Auth method: [API key, OAuth, etc.]
- Rate limits: [limits]
- Error codes: [list common errors]

## Integration Points

### [Integration point name]
**Purpose:** [What it does]
**Endpoint:** [if applicable]
**Request format:**
```json
{
  "field": "description"
}
```
**Response format:**
```json
{
  "field": "description"
}
```

## Error Handling Strategy
- Retry conditions: [when to retry]
- Retry limits: [max retries]
- Fallback behavior: [what to do when service is unavailable]

## Caching Strategy
- Cache responses: [yes/no]
- Cache duration: [time]
- Invalidation: [strategy]

# TASK
1. Create a client wrapper for the external service
2. Implement authentication with the service
3. Add retry logic and circuit breakers
4. Implement response caching if appropriate
5. Handle rate limiting
6. Add comprehensive error handling
7. Write tests with mocked responses
8. Document the integration

# OUTPUT
- Client wrapper/service
- Error handling code
- Test files with mocks
- Integration documentation
```

---

## Prompt 8: Feature Flag Controlled Feature

**Use When:** Building a feature that will be rolled out gradually.

```
# CONTEXT
- Feature flag system: [LaunchDarkly, Flagsmith, custom]
- Rollout strategy: [percentage, user segment, etc.]

# FEATURE: [Feature name]

## Feature Flag Details
- Flag key: [feature_flag_key]
- Flag type: [boolean, string, percentage]

## Rollout Plan
- Phase 1: [X]% of users, [criteria]
- Phase 2: [X]% of users, [criteria]
- Phase 3: [X]% of users, [criteria]
- Phase 4: 100% rollout

## Fallback Behavior
When flag is disabled:
- [Behavior description]

## Monitoring Requirements
- Metric: [metric to track]
- Alert threshold: [threshold]

## Kill Switch
- Flag key for emergency disable: [key]
- Expected behavior: [description]

# TASK
1. Implement feature flag checks throughout the code
2. Create fallback paths for when flags are disabled
3. Add telemetry for flag evaluation
4. Implement kill switch functionality
5. Write tests for both flag states
6. Document flag configuration

# OUTPUT
- Feature flag integration code
- Fallback implementations
- Test files for both states
- Flag configuration documentation
```

---

## Usage Guidelines

### When to Use Each Prompt

| Scenario | Recommended Prompt |
|----------|-------------------|
| New backend feature | Prompt 1 or 2 |
| New API endpoint | Prompt 3 |
| New UI component | Prompt 4 |
| Cross-service feature | Prompt 5 |
| Auth-protected feature | Prompt 6 |
| Third-party integration | Prompt 7 |
| Gradual rollout | Prompt 8 |

### Customization Tips

1. **Be Specific About Context**: Include relevant tech stack, conventions, and constraints
2. **Define Clear Outputs**: Specify what files and artifacts you need
3. **Include Acceptance Criteria**: Define what "done" looks like
4. **Mention Non-Functional Requirements**: Performance, security, scalability

### Common Mistakes to Avoid

- ❌ Being too vague about requirements
- ❌ Not specifying the tech stack
- ❌ Forgetting to mention existing patterns
- ❌ Not defining what success looks like
- ❌ Over-specifying implementation details

### Best Practices

- ✓ Always start with "explore the codebase" for context
- ✓ Include both happy path and edge cases
- ✓ Specify testing requirements explicitly
- ✓ Define error handling expectations
- ✓ Include documentation requirements