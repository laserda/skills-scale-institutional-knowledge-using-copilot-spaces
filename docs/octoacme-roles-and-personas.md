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

## Release Managers

### Role Summary
Release Managers coordinate release readiness, deployment activities, communications, and rollback response. They provide a single coordination point from final verification through stakeholder announcement.

### Responsibilities
- Own release readiness checklists and deployment schedules
- Coordinate go/no-go decisions with Product Managers and Project Managers
- Confirm that QA, security, operations, and support sign-offs are complete
- Publish release notes and stakeholder communications
- Coordinate rollback or mitigation actions when deployments fail

### Goals
- Deliver releases predictably with minimal disruption
- Ensure all required controls and communications are complete
- Reduce release-related handoff gaps and delays

### Typical Communication
- Release readiness reviews and deployment checkpoints
- Release calendars and status updates
- Rollback coordination and incident bridges

### Interactions with Existing Roles
- Align timelines and dependencies with the Project Manager.
- Work with Developers on release candidates and deployment readiness.
- Coordinate verification with QA/Testing and operational readiness with DevOps/Site Reliability Engineers.
- Participate with Product Managers in go/no-go decisions and communicate approved changes to Stakeholders.

---

## Security Leads

### Role Summary
Security Leads define security requirements, assess delivery risks, guide remediation, and coordinate security incident response. They help the team address security concerns throughout delivery rather than only at release.

### Responsibilities
- Define applicable security requirements and controls
- Facilitate threat modeling and security risk reviews
- Review remediation plans and validate closure of security findings
- Support vulnerability triage and security incident coordination
- Advise teams on secure implementation practices

### Goals
- Reduce security exposure across features and services
- Ensure risks are understood and resolved or explicitly accepted
- Improve secure implementation and incident readiness

### Typical Communication
- Threat-modeling and security design reviews
- Security risk registers and remediation tracking
- Security incident updates and escalation calls

### Interactions with Existing Roles
- Provide requirements and guidance to Developers for secure implementation.
- Coordinate security testing and evidence with QA/Testing.
- Escalate material risks and approved exceptions through the Project Manager and Stakeholders.
- Work with DevOps/Site Reliability Engineers on controls, logging, and incident response.

---

## DevOps and Site Reliability Engineers

### Role Summary
DevOps and Site Reliability Engineers (SREs) own delivery automation, environment reliability, observability, operational readiness, and incident response support. They make production operations a shared part of the delivery lifecycle.

### Responsibilities
- Build and maintain CI/CD automation and deployment environments
- Define service-level indicators, monitoring, alerting, and dashboards
- Improve environment reliability and recovery procedures
- Support operational readiness, capacity planning, and incident response
- Coordinate post-deployment verification and rollback automation

### Goals
- Improve deployment speed and reliability
- Detect and recover from production issues quickly
- Make operational requirements visible and measurable

### Typical Communication
- CI/CD and infrastructure design reviews
- Operational readiness assessments
- On-call rotations and incident response bridges

### Interactions with Existing Roles
- Help Developers instrument services and maintain delivery pipelines.
- Provide test environments and operational data to QA/Testing.
- Coordinate deployments and rollback procedures with the Release Manager.
- Share reliability risks and incident status with the Project Manager and Security Lead.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define measurement plans and ensure that product decisions are supported by reliable instrumentation, reports, and outcome analysis.

### Responsibilities
- Translate success metrics into measurement requirements
- Define and validate event schemas and reporting logic
- Analyze adoption, quality, and customer outcomes
- Identify instrumentation gaps and data-quality risks
- Communicate evidence and limitations to decision-makers

### Goals
- Ensure success metrics are measurable and trustworthy
- Improve the speed and quality of evidence-based decisions
- Detect outcome or adoption gaps after launch

### Typical Communication
- Measurement-plan and data-quality reviews
- Experiment and analysis reports
- Stakeholder briefings on outcomes and trends

### Interactions with Existing Roles
- Work with Product Managers to confirm success metrics and interpret outcomes.
- Guide Developers on event implementation and QA/Testing on measurement validation.
- Provide evidence to the Project Manager for progress and risk decisions.
- Present findings and trade-offs to Stakeholders for prioritization or scope decisions.

---

## UX Researchers and Accessibility Specialists

### Role Summary
UX Researchers and Accessibility Specialists represent user needs and inclusion requirements. They contribute evidence and review solutions during discovery, implementation, and acceptance.

### Responsibilities
- Plan and conduct user research and usability evaluation
- Define accessibility requirements and validation approaches
- Contribute user journeys, findings, and acceptance criteria
- Review designs and implementations for usability and inclusion
- Raise unaddressed user or accessibility risks

### Goals
- Improve usability and customer value
- Prevent accessibility regressions
- Ensure delivery decisions reflect representative user needs

### Typical Communication
- Discovery workshops and usability sessions
- Accessibility and design reviews
- Research findings and prioritized recommendations

### Interactions with Existing Roles
- Partner with Product Managers to shape requirements and success metrics.
- Review designs and implementation approaches with Developers.
- Define usability and accessibility validation with QA/Testing.
- Surface unresolved customer or inclusion risks to the Project Manager and Stakeholders.

---

## Support and Customer Success Leads

### Role Summary
Support and Customer Success Leads represent customer impact and operational readiness after launch. They collect feedback, prepare support teams, and escalate recurring or high-impact issues.

### Responsibilities
- Communicate known customer needs and adoption risks
- Prepare support documentation and release readiness guidance
- Gather and prioritize customer feedback and defect patterns
- Coordinate customer communications for major changes or incidents
- Escalate supportability or recurring quality concerns

### Goals
- Reduce customer friction and support effort
- Improve adoption and customer readiness for releases
- Ensure post-launch feedback reaches the delivery team quickly

### Typical Communication
- Release readiness and support transition reviews
- Customer feedback summaries and issue escalations
- Customer announcements and incident updates

### Interactions with Existing Roles
- Share customer evidence and prioritization insights with Product Managers.
- Prepare support plans and communications with the Project Manager and Release Manager.
- Escalate defects and supportability issues to Developers and QA/Testing.
- Relay customer-impact context to Security Leads, SREs, and Stakeholders during incidents or major releases.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

