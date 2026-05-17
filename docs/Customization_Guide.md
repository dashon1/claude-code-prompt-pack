# Customization Guide

## Adapting Prompts to Your Workflow

This guide helps you customize the Claude Code & Codex Prompt Pack for your specific team, project, and workflow requirements.

---

## Understanding Prompt Customization

### Why Customize?

Generic prompts provide a solid foundation, but customization unlocks:

- **Better results**: Prompts aligned with your stack produce higher quality output
- **Faster execution**: Less back-and-forth for clarification
- **Consistent patterns**: Your conventions baked into every prompt
- **Team alignment**: Everyone using the same standards

### Customization Levels

1. **Quick tweaks**: Modify variables and placeholders (5-10 minutes)
2. **Template adaptation**: Adjust prompts for your specific stack (30-60 minutes)
3. **Deep customization**: Rewrite prompts for unique workflows (hours)

---

## Part 1: Quick Customizations

### 1.1 Tech Stack Variables

Replace generic technology references with your actual stack:

```
# BEFORE (Generic)
- Tech stack: [languages, frameworks]

# AFTER (Customized)
- Tech stack: Python 3.11, Django 4.2, PostgreSQL 15, Redis 7
- ORM: Django ORM with django-pg-zero-indexes
- API: Django REST Framework 3.14
```

### 1.2 Project Conventions

Define your coding standards:

```
# Project Conventions
- Code style: PEP 8 with Black formatter
- Naming: snake_case for variables, PascalCase for classes
- Documentation: Google style docstrings
- Testing: pytest with 90% coverage minimum
- git workflow: squash-merge to main, conventional commits
```

### 1.3 Directory Structure

Specify your project layout:

```
# Project Structure
/src
  /api          # API endpoints
  /models       # Database models
  /services     # Business logic
  /utils        # Helper functions
/tests
  /unit         # Unit tests
  /integration  # Integration tests
  /fixtures     # Test data
```

---

## Part 2: Framework-Specific Customization

### 2.1 React/Next.js Customization

```
# Add to Feature Build Prompts

## Frontend Framework
- Framework: Next.js 14 (App Router)
- UI Library: Tailwind CSS 3.4
- Component library: shadcn/ui
- State management: Zustand
- Data fetching: TanStack Query

## Component Patterns
- File structure: /components/[feature]/[ComponentName].tsx
- Props interface: [ComponentName]Props
- Styling: Tailwind classes, no inline styles
- Hooks: use[FeatureName] naming convention

## Testing
- Framework: Vitest + React Testing Library
- Coverage target: 85%
- Test location: __tests__ folder alongside component

## Documentation
- Prop documentation: TypeScript interfaces with JSDoc
- README includes: usage example, props table, accessibility notes
```

### 2.2 Python/Django Customization

```
# Add to Feature Build Prompts

## Backend Framework
- Framework: Django 4.2, Django REST Framework 3.14
- Database: PostgreSQL 15
- Task queue: Celery with Redis
- Caching: Django cache with Redis backend

## Django Patterns
- Models: Abstract base classes for common fields
- Views: Class-based views with mixins
- Serializers: DRF ModelSerializer
- URLs: Namespaced URL patterns
- Admin: django-import-export for data management

## Testing
- Framework: pytest with pytest-django
- Fixtures: pytest fixtures in conftest.py
- Coverage: coverage.py with 90% minimum
- Test organization: tests/[app]/[test_module].py

## Code Quality
- Formatter: Black
- Linter: Ruff
- Type checking: mypy with strict settings
```

### 2.3 Node.js/Express Customization

```
# Add to Feature Build Prompts

## Backend Framework
- Runtime: Node.js 20 LTS
- Framework: Express 4.18
- ORM: Prisma 5.x
- Validation: Zod
- Auth: JWT with refresh tokens

## Project Patterns
- File structure: /src/routes, /src/controllers, /src/services
- Error handling: Custom error classes with error codes
- Middleware: Auth, validation, error handling chains
- Database: Prisma migrations, seed scripts

## Testing
- Framework: Jest with ts-jest
- Coverage: 85% minimum
- Test location: __tests__/unit, __tests__/integration

## Code Quality
- TypeScript strict mode
- ESLint with recommended configs
- Prettier for formatting
```

### 2.4 Python/FastAPI Customization

```
# Add to Feature Build Prompts

## Backend Framework
- Framework: FastAPI 0.104
- ORM: SQLAlchemy 2.0 with asyncpg
- Database: PostgreSQL 15
- Validation: Pydantic v2
- Background tasks: Celery

## API Patterns
- Routers: /routers/[resource].py
- Schemas: /schemas/[resource].py
- Services: /services/[resource]_service.py
- Dependencies: FastAPI dependencies in /deps.py

## Testing
- Framework: pytest with pytest-asyncio
- API testing: FastAPI TestClient
- Coverage: 90% minimum
- Fixtures: conftest.py with database fixtures

## Documentation
- OpenAPI: Auto-generated, enriched with descriptions
- Docstrings: Detailed for all endpoints
```

---

## Part 3: Team-Specific Customization

### 3.1 Team Size Adaptations

**Small Team (2-5 people)**
- Simplify review process
- Fewer approval stages
- Faster iteration

**Medium Team (5-15 people)**
- Add code review requirements
- Include security checks
- Document decisions more thoroughly

**Large Team (15+ people)**
- Add architectural review stage
- Include compliance checks
- Multiple sign-off requirements

### 3.2 Experience Level Adjustments

**Junior-Heavy Teams**
- Add more guidance and examples
- Include guardrails for common mistakes
- Require more documentation

**Senior-Heavy Teams**
- Focus on specific technical challenges
- Assume knowledge of basics
- Optimize for speed

### 3.3 Remote vs In-Person

**Remote Teams**
- Add async communication guidelines
- Include documentation requirements
- Add more detailed PR descriptions

**Hybrid Teams**
- Balance flexibility with consistency
- Include both sync and async expectations
- Document decisions explicitly

---

## Part 4: Workflow Integration

### 4.1 CI/CD Pipeline Integration

```
# Add to prompts for CI/CD contexts

## Deployment Pipeline
1. lint-and-type: ESLint + TypeScript checks
2. test: Unit and integration tests
3. build: Production build
4. security: Dependency scan + SAST
5. deploy-staging: Automatic to staging
6. e2e: Playwright tests on staging
7. deploy-production: Manual approval required

## Quality Gates
- Test coverage: 85% minimum
- No critical security issues
- All tests passing
- Build successful
- No lint warnings
```

### 4.2 Git Workflow Integration

**Trunk-Based Development**
```
# Add to prompts
- Branch from: main
- PR size: < 400 lines (small, fast reviews)
- Merge: Squash and merge
- Testing: CI runs all checks
- Review: 1 approval minimum
```

**GitFlow**
```
# Add to prompts
- Feature branches: feature/[ticket]-[description]
- Release branches: release/X.Y.Z
- Hotfix branches: hotfix/[ticket-description]
- PR to: develop (features), main (releases/hotfixes)
- Review: 2 approvals for main, 1 for develop
```

### 4.3 Issue Tracker Integration

```
# Add to prompts

## Issue References
- Ticket format: [TYPE]-[NUMBER] (e.g., FEAT-123)
- Branch format: [TYPE]/[NUMBER]-[short-description]
- PR format: [TYPE]/[NUMBER]: [description]

## Context Requirements
Always include:
- Linked issue/ticket number
- Acceptance criteria from ticket
- Any additional context
- Design mockup links
```

---

## Part 5: Industry-Specific Customization

### 5.1 E-commerce

```
# Add to prompts

## Domain-Specific Requirements
- Inventory management: Real-time stock updates
- Payment processing: PCI-DSS compliance
- Order management: State machine for order lifecycle
- Returns: Full return flow with refund logic

## Compliance
- Data retention: 7 years for financial records
- PCI: No card data stored, tokenization required
- GDPR: Right to erasure, data export
- Tax: Multi-jurisdiction tax calculation

## Testing
- Payment integration tests: Mock payment gateway
- Inventory tests: Concurrent inventory updates
- Order flow tests: Full lifecycle testing
```

### 5.2 Healthcare

```
# Add to prompts

## Compliance
- HIPAA: PHI protection, audit logging
- Security: Encryption at rest and in transit
- Access: Role-based with minimum necessary

## Domain Requirements
- Patient data: De-identification for testing
- Audit trail: All data access logged
- Consent: Consent management
- Interoperability: HL7/FHIR support

## Testing
- Privacy tests: No PHI in logs
- Security tests: Penetration testing
- Compliance: Automated compliance checks
```

### 5.3 Financial Services

```
# Add to prompts

## Compliance
- SOX: Audit trail for all transactions
- AML: Transaction monitoring
- KYC: Identity verification
- Data retention: Regulatory requirements

## Domain Requirements
- Transactions: ACID compliance, double-entry
- Audit: Immutable audit logs
- Reconciliation: Automated daily reconciliation

## Testing
- Transaction integrity: Atomic transactions
- Audit tests: Verify all actions logged
- Performance: Handle trading volumes
```

---

## Part 6: Custom Prompt Development

### 6.1 Creating New Prompts

**Step 1: Identify the Pattern**
- What recurring task needs a template?
- What context is always needed?
- What output format is required?

**Step 2: Define the Structure**
```
# [Prompt Name]

## When to Use
[Description of appropriate use cases]

## Context Section
[What information to provide]

## Task Section
[What the agent should do]

## Output Section
[What format to produce]

## Examples
[One or more examples]
```

**Step 3: Test and Refine**
- Test with multiple scenarios
- Refine based on results
- Document customization options

### 6.2 Prompt Versioning

```
# Version Control for Prompts

## Version Numbering
- Major: Breaking changes to structure
- Minor: New sections or improved guidance
- Patch: Typo fixes, clarifications

## Changelog Format
### 2.1.0 - 2026-03-15
- Added: Security section for healthcare compliance
- Improved: Examples for async operations
- Fixed: Clarified database connection handling

## Migration Guide
When updating prompts:
1. Review changelog
2. Update customization section
3. Test with existing workflows
4. Update team documentation
```

---

## Part 7: Best Practices

### 7.1 Customization Best Practices

1. **Start with examples**: Show what good output looks like
2. **Be specific**: Include actual values, not placeholders
3. **Version your templates**: Track changes and improvements
4. **Document overrides**: Note team-specific customizations
5. **Share improvements**: Contribute back to prompt library

### 7.2 Common Mistakes

| Mistake | Impact | Solution |
|---------|--------|----------|
| Too many customizations | Hard to maintain | Focus on high-impact areas |
| Over-specific prompts | Brittle, breaks easily | Include fallback guidance |
| Ignoring agent capabilities | Under-utilization | Test what agents do well |
| Not updating prompts | Stale guidance | Regular review and updates |

### 7.3 Maintenance Schedule

**Weekly**
- Review prompt effectiveness
- Note recurring issues
- Quick refinements

**Monthly**
- Major review of template library
- Update based on team feedback
- Add new patterns discovered

**Quarterly**
- Full audit of all prompts
- Update for new agent capabilities
- Refactor for improved results

---

## Appendix: Template Variables Reference

### Common Variables to Customize

| Variable | Purpose | Example |
|----------|---------|---------|
| `{{TECH_STACK}}` | Your technology stack | Python 3.11, Django 4.2 |
| `{{PROJECT_STRUCTURE}}` | Your directory layout | /src, /tests, /docs |
| `{{CODING_CONVENTIONS}}` | Your code standards | PEP 8, Black formatter |
| `{{TEST_FRAMEWORK}}` | Your testing approach | pytest, 90% coverage |
| `{{REVIEW_PROCESS}}` | Your review workflow | 1 approval, squash merge |
| `{{COMPLIANCE}}` | Your industry requirements | HIPAA, PCI-DSS |
| `{{DEPLOYMENT}}` | Your deployment setup | Kubernetes, auto-deploy |

### Variable Placeholder Format

```
# Use this format for customizable sections
{{VARIABLE_NAME}}

# With defaults
{{VARIABLE_NAME:default_value}}

# With options
{{VARIABLE_NAME:option1|option2|option3}}
```

---

## Summary: Customization Workflow

1. **Assess**: Identify what needs customization
2. **Plan**: Prioritize high-impact changes
3. **Customize**: Modify templates for your context
4. **Test**: Verify prompts work well
5. **Document**: Note your customizations
6. **Share**: Help others with similar needs
7. **Maintain**: Regular updates and improvements