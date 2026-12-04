# 28. Risks, assumptions and dependencies

## 28.1 Purpose and approach

The Digital Government Target State establishes a coherent architecture direction, but its successful implementation depends on several technical, organisational, legal and operational conditions.

The federated architecture introduces important opportunities for reuse and joined-up delivery. It also creates dependencies between independently accountable organisations, shared infrastructure, common standards and operating arrangements.

These dependencies must be actively managed.

The GEAG workshops identified recurring concerns about agency capability and readiness, identity and authority, information semantics, persistent state, cross-agency coordination, funding and sustainable operation.

This section identifies the principal architecture risks, assumptions and dependencies requiring attention as the DGTS moves towards implementation.

It is not a complete programme risk register. Individual initiatives and capability owners will need more detailed assessments appropriate to their scope and circumstances.

## 28.2 Key architecture risks

| **Risk** | **Potential consequence** | **Architecture response** |
| :--- | :--- | :--- |
| 1. Shared infrastructure develops without corresponding agency participation | DPI capabilities are delivered but cannot support meaningful joined-up services because authoritative agency capabilities remain inaccessible. | Coordinate shared infrastructure and agency service-boundary development through agreed cross-agency delivery priorities. |
| 2. Unnecessary centralisation of information or coordination | Shared capabilities accumulate sensitive operational information, increasing privacy, sovereignty, accountability and resilience risks. | Apply explicit information and state boundaries, capability-placement criteria and exception governance. |
| 3. Inconsistent trust and authorisation | Participants cannot reliably establish identity, relationships, authority, purpose or permitted actions across organisational boundaries. | Develop reusable trust profiles, service-boundary enforcement and auditable authorisation contracts. |
| 4. Inconsistent information meaning and quality | Services exchange information successfully but interpret it incorrectly, potentially affecting customer outcomes or formal decisions. | Establish authoritative-source stewardship, governed semantics, provenance, quality and conformance requirements. |
| 5. AI produces unreliable or unauthorised outcomes | Incorrect guidance, inappropriate information access or automated actions undermine customer trust and accountability. | Separate AI reasoning from authoritative execution, with enforceable agent permissions, grounding, monitoring and human oversight. |
| 6. Cross-agency coordination lacks clear ownership | Customers encounter unresolved dependencies, failed referrals or unclear responsibility for progressing complex journeys. | Define proportionate coordination patterns, accountable owners, bounded state and operational escalation. |
| 7. Common capabilities create concentration or supplier risks | Outages, commercial dependency or incompatibility affect multiple services and organisations simultaneously. | Apply resilience, portability, supplier diversification, lifecycle and exit requirements. |
| 8. Agencies cannot afford or sustain participation | Adoption becomes uneven, increasing fragmentation and limiting system-wide benefits. | Provide shared enablement, managed participation options, reusable assets and coordinated investment support. |
| 9. Standards are published without practical adoption mechanisms | Agencies interpret requirements differently or repeatedly develop bespoke implementations. | Provide machine-testable contracts, reference implementations, adapters, conformance suites and onboarding guidance. |
| 10. Shared capabilities increase rather than reduce system cost | New platforms add operating costs while duplicated agency capabilities remain in place. | Require whole-of-system economic assessment, adoption measures and credible rationalisation and retirement pathways. |
| 11. Legal or policy settings constrain intended interactions | Services cannot lawfully exchange information, recognise authority or automate particular actions as designed. | Involve policy, legal, privacy and domain authorities early in architecture design and validation. |
| 12. Organisational change and adoption are insufficient | Agencies continue planning, investing and delivering independently despite the availability of common infrastructure and standards. | Establish deliberate system-level change and adoption arrangements, with clear leadership, incentives, capability development and agency commitments. |


The risks are interconnected. For example, inadequate agency participation may reduce the value of shared infrastructure, while insufficient operational funding may undermine its reliability. Similarly, weak semantic governance may compromise AI-assisted services even when technical interoperability is functioning correctly.

Risk treatment must therefore consider the complete ecosystem rather than individual components in isolation.

## 28.3 Key architecture assumptions

The target architecture depends on assumptions that require validation through implementation.

| **Assumption** | **Why it matters** | **Proposed validation** |
| :--- | :--- | :--- |
| Agencies can progressively expose authoritative capabilities | Joined-up services depend on reliable agency information and business services. | Test governed service boundaries across agencies with different technology environments and capabilities. |
| Common contracts can support different implementations | Federation requires interoperability without imposing identical technology. | Validate profiles across multiple agency platforms, suppliers and channels. |
| Reusable trust mechanisms can operate across organisations | Customers should not repeatedly establish equivalent identity and authority. | Test identity, credential, relationship and authorisation patterns across multiple relying services. |
| Purpose-specific information access can reduce unnecessary disclosure | The architecture favours proofs, scoped attributes and authoritative queries over broad copying. | Compare alternative information-access patterns against real service requirements. |
| DPI can provide useful common capabilities without centralising operational records | This is fundamental to the proposed responsibility and information boundaries. | Model and test the information and state required by representative cross-agency journeys. |
| Meaningful coordination can operate across independently accountable services | Complex customer journeys require progress, dependencies and exceptions to be managed. | Test common status, referral and coordination patterns, including failures and recovery. |
| Reusable architecture assets will reduce implementation effort | The system value proposition depends on reuse rather than repeated bespoke integration. | Measure onboarding, integration and assurance effort across successive implementations. |
| Shared capabilities can deliver whole-of-system value | Reuse and rationalisation must justify the cost and risk of common provision. | Assess whole-of-life costs, adoption, concentration risks and actual retirement opportunities. |


Assumptions should be treated as hypotheses to validate, not as established implementation facts.

Where an assumption proves incorrect, the architecture should be refined through the governance process rather than forcing an unsuitable solution.

## 28.4 Critical system dependencies

Successful implementation requires coordinated progress across several areas.

| **Dependency** | **Required contribution** |
| :--- | :--- |
| Agency participation | Agencies identify priority authoritative services, provide delivery capacity and establish governed interfaces and operational support. |
| Shared capability delivery | DPI and other common capabilities are developed and operated with sustainable ownership, funding and assurance. |
| Trust and identity ecosystem | Relevant system leads, issuers, verifiers and service owners establish interoperable trust and authority arrangements. |
| Information and semantic stewardship | Domain authorities and government data stewardship functions establish authoritative definitions, sources and mappings. |
| Security, privacy and sovereignty | Specialist system leads and accountable organisations establish applicable requirements and assurance arrangements. |
| Policy and legal settings | Relevant authorities confirm the lawful basis for information access, automated actions and cross-agency service delivery. |
| Investment and procurement alignment | Agency and system investment processes prioritise reuse, interoperability and coordinated capability development. |
| Organisational change and adoption | System leadership and agencies establish the practices, skills, responsibilities and behavioural changes required for sustained participation. |
| Cross-agency governance | Architecture, delivery and investment decisions are coordinated where dependencies cross organisational boundaries. |


These dependencies should be reflected in the rolling architecture roadmap and the implementation plans of participating organisations. In particular, agency participation should not be treated as an assumed consequence of delivering central technology.

Agencies must have the capacity, incentives, support and investment pathways needed to become active participants in the target architecture.

## 28.5 Managing risks and dependencies through implementation

Architecture risks, assumptions and dependencies should be reviewed at significant investment and delivery points.

For priority thin slices and shared capabilities, teams should:

- Identify the most consequential assumptions and dependencies.

- Confirm accountable owners and participating organisations.

- Assess the customer, operational and system-wide consequences of failure.

- Establish appropriate mitigations and assurance requirements.

- Test critical assumptions through representative implementations.

- Record findings and update architecture decisions, profiles and patterns.

- Escalate unresolved system-wide issues through the appropriate governance arrangements.

The architecture risk and dependency register should be maintained alongside the decision register and rolling roadmap. The objective is to reduce uncertainty progressively through evidence, while ensuring material risks are understood before solutions are scaled across government.
