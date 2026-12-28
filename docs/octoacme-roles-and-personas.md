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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator improves the team's flow and strengthens delivery practices. They help the team inspect and adapt, facilitate ceremonies, and remove or escalate team-level impediments.

### Responsibilities and Authority
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies.
- Identify recurring blockers and coach the team toward sustainable delivery practices.
- Remove team-level impediments; escalate cross-team or resource blockers to the Project Manager.
- Maintain no authority to reprioritize backlog items or commit scope on behalf of the Product Manager.

### Goals and Success Measures
- Improve predictability, team health, and cycle time.
- Reduce recurring blockers and meeting waste.
- Increase transparency in flow and delivery commitments.

### Typical Communication and Artifacts
- Daily team ceremonies and facilitation notes.
- Flow, velocity, or cycle-time trends.
- Impediment logs and retrospective actions.

### Interactions and Escalation
Partners with the Project Manager on dependencies and delivery risks, with Developers on flow and technical blockers, and with the Product Manager on ceremony readiness and backlog clarity. Escalates unresolved team capacity or cross-team dependency decisions to the Project Manager and role-specific Product or Engineering leadership.

---

## QA Lead / Test Lead

### Role Summary
The QA Lead or Test Lead owns the test strategy and makes quality risks visible. They define quality gates and determine release readiness in partnership with delivery and product roles.

### Responsibilities and Authority
- Define test scope, quality gates, test plans, and automation strategy.
- Coordinate exploratory, integration, performance, accessibility, and release testing as appropriate.
- Report quality risks and can recommend delaying release until agreed acceptance and quality conditions are met.
- Does not replace Developers' responsibility for unit tests or the Product Manager's authority to accept product behavior.

### Goals and Success Measures
- Reduce escaped defects and rework.
- Maintain useful automated coverage and fast feedback.
- Produce consistent evidence of release readiness.

### Typical Communication and Artifacts
- Test strategy, test plans, defect reports, and quality dashboards.
- Acceptance test scenarios and automation status.
- Go/no-go readiness recommendations.

### Interactions and Escalation
Works with Developers on testability and defect resolution, the Product Manager and Business Analyst on acceptance criteria, and the Release Manager on release gates. Escalates unresolved product-risk trade-offs to the Product Manager and schedule or deployment risk to the Project Manager.

---

## UX Researcher / UX Designer

### Role Summary
The UX Researcher or UX Designer represents user needs in discovery and delivery. They turn research and usability evidence into validated information architecture, flows, and designs.

### Responsibilities and Authority
- Plan and conduct user research, usability testing, and accessibility review.
- Create or validate user flows, prototypes, and design specifications.
- Identify usability and inclusive-design risks; recommend changes before and after implementation.
- Does not independently approve scope or reallocate delivery capacity.

### Goals and Success Measures
- Improve usability, accessibility, and task completion.
- Increase confidence that solutions address a validated user need.
- Reduce design rework through early validation.

### Typical Communication and Artifacts
- Research plans, findings, personas or journey maps, prototypes, and design specifications.
- Usability and accessibility reviews.
- Design critiques and feedback summaries.

### Interactions and Escalation
Partners with the Product Manager on problem validation and prioritization, the Business Analyst on translating needs into requirements, and Developers on implementation feasibility. Escalates conflicting user and business needs to the Product Manager and unresolved delivery constraints to the Project Manager or Engineering Lead.

---

## Engineering Lead / Technical Lead

### Role Summary
The Engineering Lead or Technical Lead provides technical direction and owns architectural trade-off decisions within agreed product and delivery constraints.

### Responsibilities and Authority
- Guide system design, implementation approach, technical standards, and design reviews.
- Identify and mitigate architectural, reliability, scalability, security, and maintenance risks.
- Coordinate technical spikes and support delivery sequencing.
- May set engineering decisions within established standards; scope, priority, and business trade-offs remain with the Product Manager.

### Goals and Success Measures
- Maintain a reliable, secure, maintainable, and scalable solution.
- Reduce high-impact technical and operational risk.
- Improve engineering consistency and review quality.

### Typical Communication and Artifacts
- Technical designs, architecture decisions, risk assessments, and code-review guidance.
- Delivery estimates and technical dependency plans.
- Incident or reliability reviews.

### Interactions and Escalation
Aligns Developers on implementation plans and standards, the Product Manager on technical feasibility and trade-offs, and the Project Manager on technical dependencies and risk. Consults Security/Compliance specialists and works with Release and Operations owners on production readiness. Escalates scope or priority conflicts to the Product Manager and schedule or cross-team blockers to the Project Manager.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager or Release Coordinator owns release planning and execution, including readiness, deployment, rollback, and stakeholder communication.

### Responsibilities and Authority
- Maintain the release plan, runbook, rollback plan, approvals, and release calendar.
- Coordinate deployment windows and verification activities.
- Confirm that quality, security, operational, and support prerequisites are complete.
- Can recommend a go/no-go decision; final release authority follows the team's approved governance.

### Goals and Success Measures
- Deliver releases with low deployment risk and minimal customer disruption.
- Maintain clear rollback and recovery readiness.
- Improve release predictability and communication.

### Typical Communication and Artifacts
- Release checklist, runbook, deployment plan, and rollback plan.
- Readiness reports and release communications.
- Post-release verification and recovery notes.

### Interactions and Escalation
Coordinates with Developers and the Engineering Lead on deployment readiness, the QA Lead on quality gates, the Project Manager on schedule and dependencies, and Support/Operations on rollout and incident response. Escalates unresolved go/no-go concerns to accountable Product, Engineering, or executive stakeholders as defined by the project.

---

## Business Analyst

### Role Summary
The Business Analyst clarifies business needs and turns approved requirements into precise, actionable backlog information.

### Responsibilities and Authority
- Elicit and document business rules, assumptions, process flows, requirements, and edge cases.
- Trace requirements to implementation and validation evidence.
- Facilitate decision and requirement gaps among stakeholders.
- Does not approve backlog priority or change product strategy.

### Goals and Success Measures
- Reduce ambiguity and requirement rework.
- Improve traceability from stakeholder need to delivered outcome.
- Increase completeness and consistency of acceptance criteria.

### Typical Communication and Artifacts
- Requirements, process maps, decision logs, and traceability matrices.
- Workshop notes and backlog-ready specifications.
- Gap and impact assessments.

### Interactions and Escalation
Connects Stakeholders to the Product Manager and backlog, works with UX on validated user needs, Developers on feasibility, and QA on acceptance evidence. Escalates conflicting requirements or unresolved business priorities to the Product Manager and Stakeholder representatives.

---

## Data / Security / Compliance Specialist

### Role Summary
The Data, Security, or Compliance Specialist provides domain guidance for data handling, privacy, security controls, and regulatory obligations.

### Responsibilities and Authority
- Identify applicable requirements and review designs, controls, evidence, and exceptions.
- Advise on threat, privacy, data-retention, and compliance risks.
- Approve or reject work only when that authority is granted by organizational policy.
- Can block or require remediation for non-compliant work where policy defines that responsibility.

### Goals and Success Measures
- Reduce security, privacy, data, and compliance exposure.
- Produce complete and timely evidence for reviews.
- Resolve requirements before they become release blockers.

### Typical Communication and Artifacts
- Risk assessments, control mappings, privacy or threat reviews, and audit evidence.
- Remediation plans and approved exceptions.
- Security and compliance sign-off records.

### Interactions and Escalation
Partners with Developers and the Engineering Lead on controls and secure implementation, the Project Manager on risk and evidence schedules, and the Release Manager on release gates. Escalates policy exceptions or unresolved high-risk findings through designated Security, Compliance, or executive authorities.

---

## Customer Support / Operations Owner

### Role Summary
The Customer Support or Operations Owner represents operational readiness and customer impact. They prepare support teams for rollout and provide real-world feedback to delivery teams.

### Responsibilities and Authority
- Document support procedures, known issues, escalation paths, and customer communications.
- Validate support readiness and operational monitoring or response coverage.
- Gather recurring issues and adoption feedback for prioritization.
- Can recommend operational launch hold status; final release authority follows project governance.

### Goals and Success Measures
- Improve customer readiness and resolution time.
- Reduce avoidable support volume and operational incidents.
- Increase adoption and close the feedback loop.

### Typical Communication and Artifacts
- Support scripts, FAQs, runbooks, escalation trees, and known-issue reports.
- Operational readiness reviews and customer-impact summaries.
- Feedback trends and incident retrospectives.

### Interactions and Escalation
Works with Product Managers on customer feedback and backlog priority, Release Managers on launch communications and rollback awareness, Developers and the Engineering Lead on known issues, and Stakeholders on customer impact. Escalates severe or emerging incidents through operational incident procedures and unresolved launch readiness gaps to the Project Manager and release authorities.

---

## Responsibility and Interaction Matrix

| Area | Primary owner | Partners / approvers | Escalation point |
|---|---|---|---|
| Product direction and priorities | Product Manager | UX, Business Analyst, Stakeholders, Developers | Executive or governance stakeholder as defined |
| Project schedule, risks, and dependencies | Project Manager | Delivery Facilitator, Engineering Lead, Release Manager | Sponsor or accountable project governance |
| Team flow and ceremonies | Scrum Master / Delivery Facilitator | Project Manager, Developers, Product Manager | Project Manager or team leadership |
| Architecture and engineering trade-offs | Engineering Lead | Developers, Product Manager, Security/Compliance | Engineering leadership |
| Test strategy and quality gates | QA Lead | Developers, Business Analyst, Product Manager | Product Manager for product risk; Project Manager for delivery risk |
| User research and UX validation | UX Researcher / Designer | Product Manager, Business Analyst, Developers | Product Manager |
| Requirements and business rules | Business Analyst | Stakeholders, Product Manager, QA, Developers | Product Manager and Stakeholder representatives |
| Release readiness and execution | Release Manager | Engineering, QA, Project Manager, Operations | Release authority or project governance |
| Data, security, privacy, and compliance | Data / Security / Compliance Specialist | Engineering, Project Manager, Release Manager | Security, Compliance, or executive authority |
| Operational readiness and customer feedback | Support / Operations Owner | Product Manager, Release Manager, Engineering | Operations incident process or Project Manager |

Responsibilities may be assigned to one person or shared by a team when capacity is limited. Role names do not change the underlying decision boundaries: Product Managers own product priority, Project Managers own delivery coordination, Engineering/QA leaders own technical and quality recommendations, and governance or policy owners retain approval authority where applicable.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

