# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may hold more than one role on a small project; the team should still make ownership for each responsibility explicit.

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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the delivery team work effectively, improve its process, and address impediments. This role facilitates team practices; it does not replace the Project Manager's responsibility for project coordination or the Product Manager's responsibility for product priorities.

### Responsibilities
- Facilitate standups, iteration planning, reviews, and retrospectives as agreed by the team
- Surface and help remove team-level impediments, escalating cross-team blockers to the Project Manager when needed
- Coach the team on iterative delivery, continuous improvement, and healthy collaboration
- Help make workflow and delivery bottlenecks visible without taking ownership away from the people doing the work

### Goals
- Improve team flow, predictability, and continuous learning
- Make blockers and process issues visible early
- Support a sustainable pace and effective collaboration

### Typical Communication
- Team ceremonies and working agreements
- Impediment updates with the Project Manager and dependent teams
- Retrospective actions and improvement follow-ups

### Interactions with Existing Roles
- Partners with the Project Manager on delivery cadence, dependencies, and escalation while keeping project accountability with the PM
- Works with the Product Manager to ensure planning and refinement are effective; backlog priority remains with the Product Manager
- Helps Developers coordinate work and raise impediments; technical implementation remains with Developers
- Coordinates with QA/Testing so validation work is included in team flow and surfaced during planning
- Encourages stakeholder participation in reviews without taking over product decisions or stakeholder approvals

---

## UX / Research Leads

### Role Summary
UX and research leads guide user research and experience design so that proposed solutions are usable, accessible, and grounded in user needs.

### Responsibilities
- Plan and conduct appropriate user research and synthesize findings
- Create or guide user journeys, interaction designs, and prototypes
- Validate usability and accessibility considerations throughout delivery
- Share evidence, assumptions, and design decisions with the team

### Goals
- Ensure solutions address validated user needs
- Reduce usability risks and avoid preventable rework
- Make product experiences coherent and accessible

### Typical Communication
- Research readouts and design reviews
- Prototypes, design specifications, and usability findings
- Ongoing collaboration with product and engineering during refinement and implementation

### Interactions with Existing Roles
- Partners with the Product Manager to connect research findings to product goals, success measures, and backlog decisions; prioritization remains with the Product Manager
- Collaborates with Developers to assess feasibility, clarify designs, and make appropriate implementation trade-offs
- Works with QA/Testing to include usability and accessibility checks in validation plans
- Shares findings and design decisions with the Project Manager so dependencies and review needs can be planned
- Engages stakeholders and support/customer-facing teams to gather context and validate relevant assumptions

---

## Release Managers / Release Coordinators

### Role Summary
Release managers or coordinators organize release readiness and execution across teams. The role coordinates the release process; technical deployment ownership follows the team's agreed engineering and operations model.

### Responsibilities
- Maintain the release schedule, readiness checklist, and release communications
- Confirm that acceptance criteria, required reviews, CI, security checks, and smoke-test plans are accounted for
- Coordinate staging and production verification, rollback or mitigation plans, and post-release follow-up
- Track release dependencies and make readiness gaps visible to decision-makers

### Goals
- Make releases predictable, observable, and low-risk
- Ensure teams and stakeholders understand release timing and responsibilities
- Enable prompt response when verification identifies a problem

### Typical Communication
- Release readiness reviews and deployment coordination
- Release notes and stakeholder announcements
- Post-deployment verification updates and follow-up actions

### Interactions with Existing Roles
- Coordinates with the Project Manager on milestones, dependencies, schedule changes, and escalation
- Works with the Product Manager to confirm release scope and customer-facing outcomes
- Partners with Developers and QA/Testing on CI status, smoke tests, deployment steps, and verification; engineering retains technical ownership of deployment unless the team assigns otherwise
- Confirms security readiness with the Security Lead and coordinates customer/support communications with Support or Customer Success
- Shares release status and decisions with stakeholders through the agreed communication channel

---

## Security Leads

### Role Summary
Security leads help teams identify and address security requirements and risks throughout the project lifecycle. They advise on security practices and coordinate specialist review or incident escalation when needed.

### Responsibilities
- Identify applicable security requirements, threat scenarios, and review needs
- Advise on secure design, implementation, testing, and risk mitigation
- Coordinate security reviews and track findings through resolution or an explicitly approved disposition
- Ensure security incidents follow the established security incident runbook and escalation path

### Goals
- Address security risks early and proportionately
- Make security ownership, review outcomes, and unresolved risks visible
- Support delivery of trustworthy products without introducing avoidable late-stage surprises

### Typical Communication
- Security requirements and threat-review notes during planning and design
- Findings and mitigation tracking with Developers and QA/Testing
- Risk and incident escalations through the designated security channels

### Interactions with Existing Roles
- Partners with the Product Manager to clarify security-related customer and product requirements
- Advises Developers on secure design and implementation and coordinates remediation of findings
- Works with QA/Testing to incorporate security checks into the test approach and interpret results
- Keeps the Project Manager informed of security risks, dependencies, and readiness impacts; the PM coordinates project escalation but does not replace security response ownership
- Advises the Release Manager on security readiness and communicates material risks through established stakeholder and incident channels

---

## Support / Customer Success Leads

### Role Summary
Support or Customer Success leads represent customer-facing and operational needs before and after delivery. They help teams prepare for customer impact, support readiness, and feedback-driven improvement.

### Responsibilities
- Share recurring customer questions, needs, and operational feedback with the project team
- Identify support readiness needs, such as knowledge articles, training, known issues, and escalation guidance
- Coordinate customer-facing feedback and help route issues to the appropriate owners
- Contribute to incident and release communication in coordination with the established process

### Goals
- Help customers adopt changes and resolve issues effectively
- Reduce avoidable support friction during releases
- Ensure customer feedback informs future improvements

### Typical Communication
- Customer feedback summaries and support trend reports
- Release briefings, support documentation, and readiness reviews
- Incident updates and feedback loops with product and delivery teams

### Interactions with Existing Roles
- Works with the Product Manager to convey customer needs and assess product outcomes; roadmap and backlog priorities remain with the Product Manager
- Shares customer impact and operational context with the Project Manager for risk tracking and stakeholder updates
- Partners with the Release Manager on support readiness, release notices, and known issues
- Provides Developers and QA/Testing with reproducible customer-reported issues and acceptance feedback
- Coordinates with stakeholders and incident responders using the agreed communication and escalation paths

---

## Data / Analytics Leads

### Role Summary
Data and analytics leads help teams define how project outcomes will be measured and ensure that reliable data is available to evaluate impact.

### Responsibilities
- Translate success metrics into measurement plans, definitions, and reporting needs
- Advise on instrumentation, data quality, privacy, and interpretation
- Analyze adoption, usage, and outcome data and communicate limitations
- Help maintain dashboards or reports for agreed product and project signals

### Goals
- Make outcome measurement actionable and trustworthy
- Help teams detect whether changes deliver intended value
- Support evidence-informed decisions and iteration

### Typical Communication
- Metric definitions and instrumentation requirements during planning
- Dashboard and analysis reviews with product and delivery teams
- Outcome summaries after release or at agreed milestone reviews

### Interactions with Existing Roles
- Partners with the Product Manager to define success measures and interpret results; product decisions remain with the Product Manager
- Works with Developers on feasible telemetry and data quality, including privacy-aware implementation
- Coordinates with QA/Testing to validate measurement events and reporting behavior
- Helps the Project Manager incorporate measurement dependencies and review points into plans
- Shares findings and caveats with stakeholders through the agreed reporting cadence

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign roles according to project size and context; when one person holds multiple roles, explicitly identify the owner for each decision and responsibility.
