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

## Release Manager

### Role Summary
Release Managers coordinate release readiness and ensure that deployments are scheduled, executed, and communicated consistently.

### Responsibilities
- Coordinate release scope, scheduling, and deployment windows
- Confirm release prerequisites, rollback plans, and post-deployment verification
- Facilitate go/no-go decisions with delivery and stakeholder leads
- Coordinate release notes and communications to support and stakeholder audiences

### Goals
- Reduce release risk and operational surprises
- Provide consistent, well-understood release processes
- Ensure teams can detect and recover from deployment problems quickly

### Typical Communication
- Release readiness reviews with QA and Developers
- Timeline and risk updates with the Project Manager
- Scope, customer impact, and rollout communications with the Product Manager and stakeholders

### Interactions with Existing Roles
- Developers provide deployable, reviewed changes and operational context.
- Product Managers confirm release scope and customer impact.
- QA/Testing confirms acceptance and smoke-test readiness.
- Project Managers track release milestones, dependencies, and communications.

---

## Quality Assurance Lead

### Role Summary
Quality Assurance Leads define and coordinate the test strategy that verifies delivered work against product and technical quality expectations.

### Responsibilities
- Define test approaches, quality gates, and acceptance-testing ownership
- Coordinate test planning, environment readiness, and defect triage
- Confirm that acceptance criteria are measurable and testable
- Report quality risks and readiness throughout delivery

### Goals
- Detect defects before release
- Maintain consistent quality standards
- Improve the testability of planned work

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance criteria reviews with Product Managers
- Quality risks and readiness updates with Project Managers

### Interactions with Existing Roles
- Developers work with the Quality Assurance Lead on test coverage and defect resolution.
- Product Managers align acceptance criteria with customer and business outcomes.
- Project Managers use quality status to assess schedule and release risk.
- Release Managers rely on QA confirmation before deployment.

---

## Business Analyst

### Role Summary
Business Analysts clarify stakeholder needs and convert them into unambiguous, actionable requirements for delivery teams.

### Responsibilities
- Gather and refine requirements, assumptions, and business rules
- Map current and future workflows
- Improve backlog-item descriptions and traceability
- Support requirement validation and change analysis

### Goals
- Reduce ambiguity and rework
- Ensure delivered features address agreed stakeholder needs
- Maintain a clear relationship between requirements and outcomes

### Typical Communication
- Discovery and backlog refinement with Product Managers and stakeholders
- Feasibility and implementation clarifications with Developers
- Acceptance-scenario and test-data discussions with QA/Testing

### Interactions with Existing Roles
- Product Managers retain outcome and prioritization ownership while the Business Analyst helps define the supporting detail.
- Developers use refined requirements and workflow analysis during design and estimation.
- QA/Testing translates clarified requirements into acceptance scenarios.
- Project Managers track requirement changes, dependencies, and impacts on the delivery plan.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators support healthy team flow, facilitate delivery ceremonies, and help remove impediments without taking over delivery ownership.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Identify and help remove team or process impediments
- Coach the team on incremental delivery and collaboration
- Track actionable improvement items and follow through

### Goals
- Improve team flow and predictability
- Increase psychological safety and participation
- Make impediments and continuous-improvement work visible

### Typical Communication
- Daily facilitation and blocker discussions with Developers and QA
- Backlog and planning readiness discussions with Product Managers
- Delivery risks and dependency updates with Project Managers

### Interactions with Existing Roles
- The Delivery Facilitator works with Developers and QA to improve flow and resolve team-level impediments.
- Product Managers use facilitated ceremonies to clarify priorities and backlog readiness.
- Project Managers coordinate escalated dependencies and cross-team risks.
- Stakeholders participate in reviews and provide timely decisions or feedback.

---

## Security Lead

### Role Summary
Security Leads provide security guidance and coordinate risk treatment across design, implementation, release, and incident response.

### Responsibilities
- Define relevant security requirements and threat considerations
- Review high-risk designs and critical changes
- Coordinate security testing and remediation
- Support release and incident escalation decisions

### Goals
- Prevent avoidable security risks
- Ensure controls and findings are addressed before release
- Improve security readiness and incident response

### Typical Communication
- Design and remediation reviews with Developers
- Security test planning with QA/Testing
- Risk treatment and release decisions with Project Managers and stakeholders

### Interactions with Existing Roles
- Developers engage the Security Lead for design guidance and remediation.
- QA/Testing validates security requirements and findings.
- Project Managers include security actions and risks in plans and status reporting.
- Product Managers evaluate user impact and prioritization for security work.
- Release Managers confirm security prerequisites and incident readiness.

---

## Customer / Support Representative

### Role Summary
Customer and Support Representatives bring operational and customer experience information into planning and delivery decisions.

### Responsibilities
- Represent customer and support-impact concerns
- Share recurring issues, feedback themes, and urgent needs
- Help validate operational readiness and communication needs
- Support release feedback, rollout observation, and follow-up

### Goals
- Improve customer readiness and experience
- Surface support risks before they become escalations
- Provide fast feedback on delivered outcomes

### Typical Communication
- Customer feedback and priority discussions with Product Managers
- Defect and usability triage with Developers and QA
- Rollout readiness and communications with Project Managers and Release Managers

### Interactions with Existing Roles
- Product Managers use support data to refine outcomes and prioritize work.
- Developers and QA receive feedback on defects, usability, and real-world scenarios.
- Project Managers track customer or support readiness as delivery work.
- Release Managers coordinate announcements, support enablement, and post-release monitoring.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

