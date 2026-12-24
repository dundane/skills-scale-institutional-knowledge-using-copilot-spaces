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

## Scrum Master / Delivery Lead

### Role Summary
Scrum Masters and Delivery Leads facilitate the team's delivery process, coach agile practices, and help remove impediments that slow or block progress.

### Responsibilities
- Facilitate ceremonies such as sprint planning, standups, reviews, and retrospectives
- Coach the team on process, flow, and continuous improvement
- Identify and remove delivery impediments
- Help the team negotiate scope and maintain realistic commitments
- Surface capacity, dependency, and flow risks

### Goals
- Improve delivery predictability and flow
- Reduce avoidable process blockers
- Build a self-managing team that learns and improves continuously

### Typical Communication
- Daily standups and delivery ceremonies
- Impediment and dependency discussions
- Retrospective action follow-up

### Interactions with Existing Roles
- Works with the Project Manager on schedules, delivery risks, and escalation needs.
- Partners with Developers on capacity, blockers, and continuous improvement.
- Coordinates with the Product Manager on backlog readiness and scope trade-offs.

---

## Engineering Lead / Technical Lead

### Role Summary
Engineering Leads and Technical Leads provide technical direction and are accountable for architecture, engineering quality, and the resolution of significant technical dependencies.

### Responsibilities
- Establish and review architectural direction
- Guide design decisions and technical standards
- Support estimation and sequencing of complex work
- Identify cross-team technical dependencies and risks
- Coach Developers on maintainable implementation practices

### Goals
- Deliver technically reliable and maintainable solutions
- Reduce avoidable architectural risk and rework
- Create clear technical decisions that support predictable delivery

### Typical Communication
- Technical design and architecture reviews
- Estimation and planning discussions
- Cross-team dependency and risk reviews

### Interactions with Existing Roles
- Partners with Developers on implementation quality, design reviews, and technical decisions.
- Collaborates with the Product Manager on technical trade-offs and feasibility.
- Works with the Project Manager to communicate delivery risks and sequencing dependencies.
- Raises unresolved security or operational concerns to the appropriate specialist role.

---

## UX Designer / User Researcher

### Role Summary
UX Designers and User Researchers translate customer needs into usable flows and validated experiences while representing accessibility and usability throughout delivery.

### Responsibilities
- Conduct or synthesize user research
- Create flows, prototypes, and design recommendations
- Validate assumptions with users or customer evidence
- Define accessibility and usability considerations
- Incorporate feedback into iterative designs

### Goals
- Improve usability, accessibility, and customer understanding
- Reduce rework caused by unvalidated assumptions
- Ensure delivery work reflects customer needs

### Typical Communication
- Discovery and research sessions
- Design reviews and prototype validation
- Acceptance-criteria and usability discussions

### Interactions with Existing Roles
- Collaborates with the Product Manager to define problems, outcomes, and validation evidence.
- Works with Developers on feasible implementation and design intent.
- Partners with QA/Testing to include usability and accessibility checks in acceptance criteria.
- Provides evidence and recommendations to Stakeholders during decisions and reviews.

---

## Release Manager / DevOps Lead

### Role Summary
Release Managers and DevOps Leads coordinate release readiness, deployment activities, rollback planning, observability, and operational communication.

### Responsibilities
- Plan deployment and release windows
- Verify environment and pipeline readiness
- Coordinate rollback and mitigation plans
- Configure or review operational observability
- Organize release announcements and post-deployment checks

### Goals
- Reduce deployment risk and recovery time
- Make release readiness and verification repeatable
- Provide clear operational visibility for each release

### Typical Communication
- Release planning and readiness reviews
- Deployment coordination and post-deployment verification
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Coordinates with the Project Manager and Product Manager on timing and stakeholder communications.
- Works with Developers on build, deployment, and rollback readiness.
- Partners with QA/Testing on smoke-test results and acceptance before release.
- Escalates unresolved operational or delivery risks to the Project Manager and Sponsor.

---

## Security Lead

### Role Summary
Security Leads define and guide security requirements, risk reviews, security validation, and incident-response decisions for project work.

### Responsibilities
- Define security requirements and controls
- Support threat modeling and security risk reviews
- Coordinate security testing and remediation
- Advise on secure design and implementation practices
- Guide security incident communication and escalation

### Goals
- Reduce security risk in delivered features
- Improve early detection of security concerns
- Ensure security obligations and incident paths are clear

### Typical Communication
- Threat modeling and security review sessions
- Security findings and remediation tracking
- Security incident updates and escalations

### Interactions with Existing Roles
- Advises Developers and Engineering Leads during design and implementation.
- Partners with QA/Testing on security testing and acceptance.
- Works with the Project Manager to track remediation and escalate material risks.
- Coordinates with the Sponsor and Stakeholders on business-impacting security decisions.

---

## Support / Customer Success Lead

### Role Summary
Support and Customer Success Leads represent customer and operational needs, prepare teams for adoption, and carry customer impact back into planning and delivery.

### Responsibilities
- Prepare support documentation and operational readiness
- Identify recurring customer issues and themes
- Communicate customer impact and priority
- Coordinate known-workaround and support information
- Share post-release feedback and adoption signals

### Goals
- Improve customer adoption and support readiness
- Reduce avoidable customer impact and resolution time
- Ensure customer evidence informs product and delivery decisions

### Typical Communication
- Release readiness and support-readiness reviews
- Customer-impact updates
- Recurring issue and feedback reviews

### Interactions with Existing Roles
- Shares customer evidence and priority themes with the Product Manager.
- Alerts the Project Manager and Product Manager to high-impact risks or dependencies.
- Coordinates with Developers on support fixes and known issues.
- Helps Stakeholders and affected customer teams understand releases and operational changes.

---

## Sponsor / Executive Stakeholder

### Role Summary
Sponsors and Executive Stakeholders provide strategic direction, approve material scope or investment decisions, and resolve organization-level blockers that affect project outcomes.

### Responsibilities
- Confirm alignment with strategic priorities
- Approve major scope, investment, or trade-off decisions
- Remove organization-level constraints
- Review business-impacting risks and outcomes
- Support successful adoption across the organization

### Goals
- Keep delivery aligned with strategic and business outcomes
- Resolve escalations that the delivery team cannot address
- Maintain accountable sponsorship for project success

### Typical Communication
- Executive milestone and stakeholder updates
- Decision forums and formal approvals
- Escalation reviews for business-impacting issues

### Interactions with Existing Roles
- Receives decision-ready updates from the Project Manager and Product Manager.
- Provides priorities, approvals, and business trade-off decisions to the delivery team.
- Participates in escalations with the Project Manager and security or release leads.
- Reviews outcomes with Product Managers and Stakeholders after launch or during retrospectives.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

