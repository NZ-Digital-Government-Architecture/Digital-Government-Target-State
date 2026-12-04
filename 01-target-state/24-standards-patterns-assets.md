# 24. Standards, patterns and reusable architecture assets

## 24.1 From architecture direction to reusable implementation

The Digital Government Target State (DGTS) establishes the principles, responsibilities, capabilities and interaction patterns needed for a more joined-up government ecosystem.

However, a common architecture direction does not, by itself, ensure that independently delivered services will work together.

Agencies and authorised providers need practical, reusable architecture assets that translate the target-state direction into consistent implementation requirements.

These include:

- **Standards:** Common requirements and rules governing how capabilities and services participate in the ecosystem.

- **Architecture profiles:** Defined, testable requirements for particular services, capabilities or interactions.

- **Reference patterns:** Reusable approaches to recurring architecture problems, including responsibilities, information flows and interaction behaviours.

- **Service and information contracts:** Machine-understandable descriptions of capabilities, interfaces, semantics, trust requirements, events and operational expectations.

- **Implementation assets:** Reference implementations, adapters, configuration templates and guidance that reduce repeated engineering.

- **Conformance assets:** Automated tests, assurance criteria and evidence requirements that demonstrate consistent behaviour.

Together, these assets provide the practical means for agencies to implement the DGTS without adopting identical technologies or independently solving the same architecture problems.

The standards and patterns backlog identifies the priority assets requiring further development, informed by the architecture decisions, GEAG workshop findings and practical implementation needs.

> **DIRECTION**: The DGTS architecture will be progressively supported by reusable standards, profiles, reference patterns, implementation assets and conformance tests. These assets must translate the logical architecture into observable, testable behaviours that enable consistent participation across independently accountable organisations.


## 24.2 Priority architecture development backlog

The following backlog identifies the initial architecture assets recommended for development.

Priorities reflect their foundational importance, dependencies and potential reuse across multiple customer journeys and agency implementations.

| **Priority** | **Architecture asset** | **Purpose** | **Initial deliverable** |
| :--- | :--- | :--- | :--- |
| 1 | Capability placement and responsibility profile | Establish consistent criteria for deciding which capabilities should be agency-specific, shared, federated, sector-based or nationally provided. | Capability-placement decision framework, responsibility model, assessment template and exception criteria. |
| 2 | DPI information and state profile | Define what information and state may be held within DPI, preserving the boundary between shared infrastructure and authoritative agency records. | Permitted, conditional and prohibited information categories; persistence, correlation, retention and exception requirements. |
| 3 | Trust, authority and participation profile | Establish interoperable trust and authority mechanisms supporting direct, supported, shared and representative participation. | Common identity, relationship, authority, purpose, assurance and delegation representations; verification, revocation and audit requirements. |
| 4 | Service discovery and semantic profile | Enable authoritative services, information, rules and evidence requirements to be consistently discovered and understood across channels and agencies. | Machine-understandable service descriptions, mandatory metadata, authoritative-source registration, semantic concepts and governed mappings. |
| 5 | DPI–agency service interaction profile | Define the governed boundary through which independently accountable services are discovered, accessed, invoked and operated. | Reference service-boundary architecture; DISCOVER, READ / QUERY, ACT / TRANSACT and NOTIFY / EVENT contracts; operational and error-handling requirements. |
| 6 | Information and evidence access patterns | Establish reusable approaches for selecting the least intrusive information mechanism sufficient for an authorised outcome. | Decision framework and implementation patterns for verified evidence, scoped attributes, purpose-bound queries, controlled transfers and broader access. |
| 7 | AI interaction and provenance profile | Enable AI-assisted discovery, guidance and service invocation while preserving authoritative decisions, enforceable controls and accountability. | Authoritative grounding, provenance, agent identity, permitted actions, approval checkpoints, monitoring and escalation requirements. |
| 8 | Cross-agency coordination and status profile | Establish common mechanisms for tracking progress, dependencies, referrals and exceptions across independently accountable services. | Coordination pattern-selection criteria, service lifecycle and event contracts, bounded state model, ownership, recovery and escalation requirements. |
| 9 | Agency participation and conformance package | Provide practical mechanisms for agencies and providers to demonstrate compliance with applicable DGTS requirements. | Participation profiles, automated contract tests, reference implementations, adapters, onboarding guidance and reusable assurance evidence. |


These priorities are interdependent and should not be interpreted as nine separate, sequential projects.

For example, the service discovery profile supports AI-assisted enquiry and service composition. The trust and authority profile underpins protected information access and transactional services. The DPI–agency interaction profile provides the common contracts through which those capabilities become operational.

Similarly, conformance should be developed alongside each profile rather than added after the architecture assets have been completed.

> **PROPOSED**: The nine architecture assets form the initial development backlog. Their scope, sequencing and delivery ownership should be refined through cross-agency engagement and practical validation, prioritising assets required by near-term implementations and those with the greatest potential for reuse.


## 24.3 Developing the assets through practical implementation

Architecture assets should be developed iteratively, using the priority thin slices described in Section 24 to test their feasibility, completeness and reuse potential.

The approach should follow a consistent development lifecycle.

| **Stage** | **Activity** | **Expected output** |
| :--- | :--- | :--- |
| 1. Define | Establish the architecture problem, applicable decisions, intended consumers and required behaviours. | Agreed scope, requirements and design questions. |
| 2. Design | Develop the logical pattern, responsibilities, contracts and candidate implementation profile. | Draft architecture asset with explicit assumptions and unresolved decisions. |
| 3. Validate | Test the asset through representative service interactions involving relevant agencies and capabilities. | Evidence of feasibility, interoperability, operational behaviour and identified gaps. |
| 4. Standardise | Refine the asset into a reusable, versioned profile or reference pattern, supported by appropriate assurance. | Published architecture asset with defined conformance expectations. |
| 5. Adopt and evolve | Support implementation across additional agencies and services, incorporating operational evidence and feedback. | Maintained asset, reusable implementation guidance and progressively broader adoption. |


Practical validation should involve more than confirming that an interface works.

Where relevant, testing should demonstrate:

- Consistent interpretation across different agency technologies.

- Appropriate enforcement of trust, authority and purpose.

- Preservation of authoritative information meaning and provenance.

- Dependable behaviour under errors, interruptions and partial failures.

- Compatibility across different channels, providers or implementation approaches.

- Appropriate security, privacy, resilience and operational assurance.

- Reuse without extensive bespoke integration.

The objective is to establish patterns that work across different organisations and implementation environments, rather than standards derived from a single solution.

## 24.4 Packaging architecture assets for agency reuse

Architecture assets should be published and maintained in forms that agencies and delivery teams can readily discover, understand and apply.

Where appropriate, each asset should include:

| **Asset component** | **Purpose** |
| :--- | :--- |
| Architecture specification | Defines the purpose, scope, requirements, responsibilities and applicable architecture decisions. |
| Reference pattern | Illustrates the logical participants, interactions, trust boundaries, information flows and operational behaviour. |
| Machine-readable contracts | Provides reusable interface definitions, schemas, semantics, events and policy or evidence representations. |
| Implementation guidance | Explains how agencies can adopt the asset using existing systems, shared services, adapters or managed capabilities. |
| Reference implementation | Demonstrates a conforming implementation without prescribing a particular product or supplier. |
| Conformance tests | Enables implementations to demonstrate compliance through repeatable technical and operational testing. |
| Assurance requirements | Identifies applicable privacy, security, accessibility, resilience and operational evidence. |
| Lifecycle information | Records ownership, version, status, dependencies, compatibility, changes and deprecation arrangements. |


Not every asset requires every component from its first release.

A capability-placement framework, for example, may initially consist of decision criteria, an assessment template and worked examples. A service interaction profile is more likely to require machine-readable contracts, reference implementations and automated tests.

The level of detail should be proportionate to the asset's purpose and maturity.

Over time, the DGTS should establish a discoverable, maintained repository of reusable architecture assets, enabling agencies and delivery partners to access current specifications, examples and implementation support.

This repository should distinguish between:

- **Approved assets:** Established requirements and patterns suitable for implementation.

- **Draft assets:** Proposed specifications available for review and testing.

- **Experimental assets:** Emerging approaches being explored through thin slices.

- **Deprecated assets:** Superseded approaches with defined transition or retirement arrangements.

This distinction is important because the architecture will continue to evolve as practical evidence becomes available.

## 24.5 Stewardship and cross-agency participation

The development of reusable architecture assets requires collaboration between system architecture stewardship, domain authorities, agencies and delivery teams.

The Government Digital Delivery Agency (GDDA), working with the Government Enterprise Architecture Group (GEAG) and relevant system leads, should coordinate the architecture backlog and maintain coherence across the resulting assets.

However, central stewardship does not imply that GDDA independently defines every standard or owns every underlying domain concept.

Responsibilities should reflect the nature of each asset.

| **Participant** | **Principal responsibility** |
| :--- | :--- |
| GDDA architecture stewardship | Maintain the architecture backlog, ensure consistency with DGTS decisions, coordinate dependencies and manage publication and versioning. |
| GEAG and agency architects | Contribute design expertise, challenge proposed patterns, test applicability and identify implementation requirements. |
| Relevant system and domain leads | Provide authoritative direction for applicable trust, information, security, privacy, accessibility and other specialist requirements. |
| Agency and service owners | Validate domain semantics, service requirements, authoritative rules and operational responsibilities. |
| Implementation and capability teams | Test patterns through practical delivery, develop reusable assets and provide implementation evidence. |
| Assurance and conformance functions | Establish and validate applicable conformance criteria, testing methods and assurance evidence. |


Development should reuse and extend existing government standards, trust frameworks, sector specifications and proven system assets wherever appropriate.

New DGTS-specific standards should be introduced only where existing arrangements do not adequately address the interoperability, participation or assurance requirements of the target architecture.

The intent is to create coherence across existing and emerging standards, not establish an unnecessary parallel standards regime.

## 24.6 Prioritisation and ongoing management

The backlog should be managed as a living portfolio of architecture development work.

Priorities should be reviewed as implementation needs, dependencies and evidence evolve.

The following criteria should guide prioritisation:

- **Architecture significance:** Does the asset address a foundational requirement, important boundary or unresolved architecture decision?

- **Implementation dependency:** Is the asset needed to enable a priority thin slice, shared capability or agency investment?

- **Reuse potential:** Will it reduce repeated design, integration or assurance effort across multiple participants?

- **Risk reduction:** Does it address material security, privacy, operational, semantic or accountability risks?

- **Delivery readiness:** Are the relevant domain owners, agency participants and implementation capabilities available?

- **System value:** Will the asset enable better customer outcomes, lower costs, improved interoperability or reduced duplication?

Each priority asset should have:

- An accountable steward and contributing organisations.

- A defined scope and intended consumers.

- Relevant architecture decisions and dependencies.

- An agreed development status.

- A proposed validation approach.

- Expected implementation and conformance outputs.

- A review and publication pathway.

Material changes to architecture direction, responsibility boundaries or approved standards should be managed through the architecture governance arrangements in Section 27.

The backlog should also be reconciled with related digital government initiatives to avoid developing duplicate or conflicting requirements.

## 24.7 Immediate development priorities

The first phase should focus on a manageable set of three foundational assets that enable the proposed thin slices and reduce the greatest architectural uncertainties.

**Work package 1: Establish the architecture guardrails**

Develop the capability-placement framework and DPI information and state profile.

These assets clarify:

- Where authority and operational responsibility remain.

- What constitutes DPI and what should remain outside it.

- Which forms of information and state may be retained in shared infrastructure.

- How shared, federated and agency-specific capability-placement decisions should be made.

They provide important guardrails for subsequent implementation choices and reduce the risk of unnecessary centralisation or duplicated capability.

**Work package 2: Enable trusted service discovery and interaction**

Develop the initial trust, participation, service discovery and DPI–agency interaction profiles.

The immediate focus should be sufficient to support:

- Authoritative AI-assisted Enquire across multiple channels.

- Recognition and verification of reusable identity and credentials.

- Discovery of selected authoritative agency capabilities.

- Governed, purpose-bound interactions with agency services.

These profiles should be developed alongside the first thin slices, with conformance tests and reusable implementation guidance produced as part of delivery.

**Work package 3: Extend into information access and coordination**

Build on the foundational profiles to develop reusable information-access, AI interaction, event and coordination patterns.

These should be validated through increasingly complex service interactions, including:

- Authorised access to agency-held information.

- AI-assisted preparation and controlled service invocation.

- Cross-agency status and closed-loop referrals.

- Bounded coordination of dependencies and exceptions.

This work should also inform the remaining open architecture decisions, particularly those concerning trust and authority implementation, coordination-state placement and operational responsibilities.

The three work packages may overlap, but their sequencing should follow actual implementation dependencies and available delivery capacity.

The immediate objective is to establish a small, coherent set of reusable architecture assets that agencies can apply with confidence, then expand the library through practical adoption and evidence.
