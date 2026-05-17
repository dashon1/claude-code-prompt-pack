# PRD Handoff Template

## Complete PRD to Agent Instructions Conversion

Use this prompt to transform any Product Requirements Document into detailed, agent-ready instructions that will produce high-quality implementation.

---

## Prompt Template

```
# PRODUCT REQUIREMENTS DOCUMENT: [Project Name]

## Source Document Reference
- Original PRD: [link or attached]
- Last updated: [date]
- Stakeholders: [names/roles]

# CONTEXT FOR AGENT

## Project Background
[2-3 sentences explaining what this product does and why it matters]

## Business Objectives
1. [Primary business goal]
2. [Secondary business goal]
3. [Success metrics]

## Target Users
- Primary user: [description with demographics if relevant]
- Secondary user: [description]
- User count: [approximate]

## Technical Environment

### Current Architecture
```
[Describe current system architecture or provide diagram]
```

### Tech Stack
- Frontend: [framework, version]
- Backend: [language, framework, version]
- Database: [type, version]
- Infrastructure: [cloud, services]
- Key dependencies: [list]

### Constraints
- Budget: [constraints]
- Timeline: [deadline]
- Compliance: [requirements]
- Performance: [SLAs]

## FEATURE SPECIFICATIONS

### Feature 1: [Name]

#### User Story
**As a** [user type], **I want** [action], **so that** [benefit].

#### Acceptance Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

#### Functional Requirements
| Requirement | Priority | Notes |
|-------------|----------|-------|
| [REQ-001] | Must have | [notes] |
| [REQ-002] | Should have | [notes] |
| [REQ-003] | Nice to have | [notes] |

#### Non-Functional Requirements
- Performance: [requirements]
- Scalability: [requirements]
- Security: [requirements]
- Accessibility: [requirements]

#### Edge Cases
1. [Edge case 1]
2. [Edge case 2]
3. [Edge case 3]

#### Dependencies
- [ ] Internal: [dependencies]
- [ ] External: [dependencies]

#### Out of Scope
- [Item explicitly excluded]
- [Item explicitly excluded]

#### UI/UX Specifications

**Wireframes/Designs:**
[Links to Figma, Zeplin, or attached files]

**Layout Requirements:**
- Desktop: [description]
- Mobile: [description]
- Responsive breakpoints: [list]

**Component Inventory:**
| Component | States | Notes |
|-----------|--------|-------|
| [Component] | Default, Hover, Active, Disabled | [notes] |

#### API Specifications

**Endpoints Required:**
| Method | Path | Purpose |
|--------|------|---------|
| GET | /api/[resource] | [description] |
| POST | /api/[resource] | [description] |

**Request/Response Schemas:**
```json
{
  "schema": "definition"
}
```

#### Data Model

**Entities:**
| Entity | Fields | Relationships |
|--------|--------|---------------|
| [Entity] | [fields] | [relationships] |

**Database Changes:**
- Tables to create: [list]
- Tables to modify: [list]
- Migrations needed: [list]

#### Error Handling

**Error Codes:**
| Code | Message | When |
|------|---------|------|
| [CODE] | [message] | [condition] |

**User-Facing Messages:**
| Scenario | Message |
|----------|---------|
| [scenario] | [message] |

#### Monitoring Requirements

**Metrics to track:**
- [Metric 1]
- [Metric 2]

**Alerts:**
- [Alert condition] → [action]

---

### Feature 2: [Name]

[Repeat structure from Feature 1]

---

## DESIGN SYSTEM COMPLIANCE

### Brand Guidelines
- Primary color: [hex]
- Secondary color: [hex]
- Typography: [fonts]
- Spacing: [system]

### Component Library
- Use existing: [library name]
- Custom components: [list]

### Accessibility Standards
- WCAG level: [A/AA/AAA]
- Keyboard navigation: [requirements]
- Screen reader: [requirements]

---

## IMPLEMENTATION INSTRUCTIONS

## Phase 1: Foundation

1. **Database Changes**
   - Create migration: [name]
   - Seed data if needed: [details]

2. **Backend Implementation**
   - Models: [files to create/modify]
   - API endpoints: [endpoints to implement]
   - Business logic: [services to create]

3. **Frontend Implementation**
   - Components: [list]
   - Pages: [list]
   - State management: [approach]

## Phase 2: Integration

1. **Connect frontend to backend**
2. **Implement error handling**
3. **Add loading states**
4. **Implement caching if needed**

## Phase 3: Polish

1. **Animations and transitions**
2. **Error messages and validation**
3. **Accessibility improvements**
4. **Performance optimization**

## Phase 4: Testing

1. **Unit tests**: [coverage target]
2. **Integration tests**: [scenarios]
3. **E2E tests**: [user journeys]
4. **Performance tests**: [benchmarks]

---

## DEFINITION OF DONE

### Functional Criteria
- [ ] All acceptance criteria met
- [ ] All user stories verified
- [ ] Error states handled
- [ ] Edge cases covered

### Technical Criteria
- [ ] Code review approved
- [ ] Tests passing
- [ ] Coverage meets threshold
- [ ] No security vulnerabilities
- [ ] Documentation updated

### Quality Criteria
- [ ] No breaking changes
- [ ] Performance acceptable
- [ ] Accessibility verified
- [ ] Cross-browser tested

---

## HANDOFF CHECKLIST

### For Agent
- [ ] All wireframes/designs reviewed
- [ ] Questions clarified with stakeholders
- [ ] Dependencies identified
- [ ] Edge cases documented
- [ ] Success metrics defined

### For Stakeholders
- [ ] PRD review completed
- [ ] Priority confirmed
- [ ] Timeline agreed
- [ ] Review process established
- [ ] Escalation path defined

---

## COMMUNICATION PROTOCOL

### When to Ask for Clarification
- Requirements are ambiguous
- Design conflicts with technical constraints
- Timeline cannot accommodate all requirements
- Dependencies block progress

### How to Report Issues
- Use issue tracker with labels
- Include reproduction steps
- Tag appropriate stakeholders
- Set priority appropriately

### Review Cadence
- Daily standups: [time]
- Sprint reviews: [frequency]
- Stakeholder updates: [frequency]

---

## SUCCESS METRICS

### Primary KPIs
| Metric | Target | Measurement |
|--------|--------|-------------|
| [KPI] | [target] | [method] |

### Secondary KPIs
| Metric | Target | Measurement |
|--------|--------|-------------|
| [KPI] | [target] | [method] |

---

## APPENDIX

### Related Documentation
- [Doc 1]: [link]
- [Doc 2]: [link]

### Previous Implementations
- [Reference 1]: [lessons learned]
- [Reference 2]: [lessons learned]

### Glossary
| Term | Definition |
|------|------------|
| [term] | [definition] |

### Contact Information
| Role | Name | Contact |
|------|------|---------|
| Product Owner | [name] | [email] |
| Tech Lead | [name] | [email] |
| Designer | [name] | [email] |
```

---

## Usage Instructions

### Step 1: Gather PRD Materials

Before using this template, collect:

1. The original PRD document
2. Wireframes, mockups, or design files
3. API specifications or contracts
4. Data models or database schemas
5. Stakeholder contact information

### Step 2: Review and Fill Template

Work through the template section by section:

1. **Context Section**: Provide enough background for an agent to understand the project
2. **Feature Specifications**: Be exhaustive—include everything from the PRD
3. **Design System**: Reference existing standards to maintain consistency
4. **Implementation Instructions**: Break down into logical phases
5. **Definition of Done**: Define what "complete" means
6. **Handoff Checklist**: Ensure nothing is missed

### Step 3: Review with Stakeholders

Before handing off to an agent:

1. Review the completed template with product owner
2. Confirm all requirements are captured
3. Verify timeline and priorities
4. Establish communication protocols
5. Set up review cadence

### Step 4: Agent Execution

When providing to an agent:

1. Provide the complete template as context
2. Reference additional files (wireframes, schemas)
3. Clarify any ambiguities before starting
4. Establish check-in points

### Step 5: Validate Output

After agent completes work:

1. Verify against acceptance criteria
2. Check against original PRD
3. Test all user stories
4. Review code quality
5. Confirm documentation is updated

---

## Example: Converting a Simple PRD

### Original PRD Snippet

```
Feature: User Profile Page
- Users can view their profile
- Users can edit their name and bio
- Profile picture uploaded separately
```

### Converted Handoff

```
## Feature: User Profile Page

#### User Story
As a registered user, I want to view and edit my profile information so that I can keep my details up to date.

#### Acceptance Criteria
- [ ] User can view their current profile
- [ ] User can edit their display name (max 50 chars)
- [ ] User can edit their bio (max 500 chars)
- [ ] Changes save automatically
- [ ] User sees success confirmation

#### API Endpoints
| Method | Path | Purpose |
|--------|------|---------|
| GET | /api/users/me | Get current user profile |
| PUT | /api/users/me | Update profile |

#### Component States
- Loading: Skeleton placeholders
- Empty: "No bio yet" message with edit prompt
- Editing: Inline form with save/cancel
- Saved: Success toast notification

[Continue with full template structure]
```

---

## Premium Features

This template is part of the Premium Edition and includes:

- Complete Phase 1-4 implementation guidance
- Definition of Done framework
- Communication protocol templates
- Success metrics framework
- Review checklists

For the complete set of templates and quick-reference cards, upgrade to Premium.