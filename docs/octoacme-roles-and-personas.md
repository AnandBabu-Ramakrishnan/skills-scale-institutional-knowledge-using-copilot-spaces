# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## UX and Design

### Role Summary
UX and Design personas understand user needs and turn them into accessible, usable interaction patterns and interface specifications.

### Responsibilities
- Define user needs, journeys, workflows, and accessibility requirements
- Create wireframes, prototypes, and design specifications
- Validate usability through research, testing, and feedback
- Maintain design consistency and document design decisions

### Goals
- Improve usability and customer value
- Ensure accessibility requirements are addressed early
- Reduce rework caused by unclear or impractical interaction designs

### Typical Communication
- Design reviews and usability sessions
- Prototypes and UX specifications
- Feedback in product discovery and implementation planning

### Interactions with Existing Roles
- Partner with Product Managers to translate customer and business outcomes into experience requirements.
- Work with Developers to clarify interaction behavior and resolve implementation constraints.
- Coordinate with Project Managers on design scope, milestones, and dependencies.

---

## QA and Test Lead

### Role Summary
The QA and Test Lead owns the test strategy and provides evidence that implemented work meets its quality and acceptance criteria.

### Responsibilities
- Define unit, integration, regression, and end-to-end test approaches
- Coordinate manual and automated testing
- Track defects, quality risks, and acceptance evidence
- Define and maintain test-related portions of the Definition of Done

### Goals
- Prevent critical defects from reaching production
- Improve test coverage and release confidence
- Make quality status visible and measurable

### Typical Communication
- Test planning and readiness reviews
- Defect reports and quality risk updates
- Release acceptance evidence

### Interactions with Existing Roles
- Collaborate with Developers on testability, test automation, and defect resolution.
- Align with Product Managers on acceptance criteria and scope changes.
- Work with Project Managers to identify quality risks and confirm release readiness.

---

## Security and Compliance Lead

### Role Summary
The Security and Compliance Lead identifies and manages security, privacy, and regulatory requirements throughout the project lifecycle.

### Responsibilities
- Identify threats, control requirements, and compliance obligations
- Review designs, dependencies, and implementations for security risk
- Coordinate security testing and required approvals
- Support incident response planning and remediation

### Goals
- Reduce security and compliance risk
- Ensure required controls are documented and verified
- Enable teams to resolve findings early

### Typical Communication
- Threat reviews and security assessments
- Compliance and approval updates
- Security findings and remediation plans

### Interactions with Existing Roles
- Work with Product Managers to assess risk trade-offs and prioritize required controls.
- Partner with Developers on secure design, implementation, and remediation.
- Coordinate with Project Managers on gates, approvals, blocked work, and escalation.

---

## Release and Deployment Lead

### Role Summary
The Release and Deployment Lead coordinates release readiness and the operational steps required to deliver a change safely.

### Responsibilities
- Plan deployment windows and release sequencing
- Verify backup, rollback, migration, and smoke-test plans
- Coordinate release notes and stakeholder announcements
- Confirm post-deployment verification is complete

### Goals
- Reduce deployment risk and recovery time
- Make release ownership and go/no-go decisions clear
- Ensure deployments are observable and repeatable

### Typical Communication
- Release readiness checks
- Deployment runbooks and status updates
- Post-deployment verification reports

### Interactions with Existing Roles
- Align with Developers on build, migration, and deployment procedures.
- Coordinate with QA and Test Leads on release evidence and acceptance status.
- Work with Project Managers on scheduling, communication, and escalations.

---

## Operations and Customer Support Lead

### Role Summary
The Operations and Customer Support Lead prepares operational teams for production use and represents customer impact in project decisions.

### Responsibilities
- Prepare runbooks, support materials, and escalation contacts
- Validate monitoring, supportability, and operational readiness
- Communicate customer-impacting issues and production trends
- Feed incident and support insights into backlog planning and retrospectives

### Goals
- Improve operational readiness and incident recovery
- Keep customers informed with accurate and timely guidance
- Reduce repeat incidents and support burden

### Typical Communication
- Operational readiness reviews
- Support and incident updates
- Customer-impact summaries and retrospectives

### Interactions with Existing Roles
- Work with Product Managers to represent customer needs and prioritize follow-up improvements.
- Partner with Developers during incident diagnosis and fixes.
- Coordinate with Project Managers on readiness, communications, risks, and follow-up actions.

---

## Data and Analytics Lead

### Role Summary
The Data and Analytics Lead defines how project outcomes are measured and uses evidence to validate whether delivered work achieved its goals.

### Responsibilities
- Define success metrics and measurement plans
- Specify telemetry, events, and data-quality requirements
- Analyze adoption, behavior, and business impact
- Recommend evidence-based improvements

### Goals
- Improve the accuracy and usefulness of project measurements
- Connect delivered work to measurable outcomes
- Support transparent, data-informed decisions

### Typical Communication
- Measurement plans and dashboard reviews
- Experiment and analysis reports
- Outcome updates and retrospective findings

### Interactions with Existing Roles
- Partner with Product Managers to define hypotheses, success metrics, and evaluation results.
- Work with Developers to specify telemetry and validate data quality.
- Coordinate with Project Managers on measurement milestones, reporting, and follow-up actions.

---

## Shared Accountability

Additional personas should not create unclear ownership. For major delivery activities, the team should identify a single accountable role and the roles that provide input or approval. Project Managers maintain the delivery plan and dependency register, Product Managers own outcome and priority decisions, and the relevant specialist persona owns the quality, risk, or operational decision within their area. Escalate unresolved role-specific blockers through the project management escalation path: team triage, Project Manager, Product Lead or Sponsor as required.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
