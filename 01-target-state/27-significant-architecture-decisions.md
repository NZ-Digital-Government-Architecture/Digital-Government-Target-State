# 27. Significant architecture decisions

## 27.1 Purpose and interpretation

The Digital Government Target State (DGTS) is defined by a set of significant architecture decisions that establish how government services, information, shared capabilities and accountable organisations will work together.

These decisions provide the foundation for a coherent, federated government ecosystem. They guide investment, solution design, capability placement, interoperability and conformance.

The architecture decisions have evolved through the GEAG cross-agency architecture workshops and subsequent development of the target architecture.

The workshops strengthened agreement on the overall architectural direction while identifying implementation questions that require further evidence, design and formal resolution.

This section consolidates the twelve core architecture decisions introduced in Section 3.4 and developed throughout the document.

Each decision identifies:

- The established architecture position.

- Its current status.

- Its principal implications for participating organisations.

- The further architecture work required.

The status terminology follows Section 1:

- **Accepted:** An established architecture position or guardrail.

- **Direction:** An agreed target-state direction requiring further implementation detail.

- **Proposed:** A recommended approach requiring validation or endorsement.

- **Open:** A material question where further evidence or decision is required.

These statuses describe the architecture baseline. They do not imply that every implementation profile, operating model or delivery arrangement has been approved.

## 27.2 Core architecture decisions

The following register consolidates the twelve decisions that define the DGTS.

| **ID** | **Architecture decision** | **Status** | **Established position** | **Further architecture work** |
| :--- | :--- | :--- | :--- | :--- |
| AD-01 | Federated edge, standard centre | Accepted | Agencies and authorised providers retain domain authority and accountability. Common standards and contracts enable consistent participation. | Develop capability-placement and responsibility profiles. |
| AD-02 | Governed DPI–agency interface | Accepted | The boundary between shared infrastructure and authoritative services is governed through trust, information, service, semantic and operational contracts. | Develop reference service-boundary architecture and conformance tests. |
| AD-03 | No central operational customer store in DPI | Direction | Detailed operational records remain with accountable domains. DPI retains only bounded information required for its defined responsibilities. | Establish permitted-state taxonomy, retention controls and exception criteria. |
| AD-04 | Reusable trust, authority and participation | Direction | Identity, relationships, authority, purpose and assurance must be established consistently across protected interactions. | Develop trust and participation profiles, including delegation, revocation and policy enforcement. |
| AD-05 | Least-intrusive information access | Accepted | Information exchange uses the minimum sufficient evidence, attribute, query or transfer required for an authorised outcome. | Develop information-access selection profiles and reference implementations. |
| AD-06 | Credentials are reusable evidence | Direction | Verified credentials reduce repeated information collection but do not replace authoritative records, eligibility decisions or alternative evidence pathways. | Define evidence binding, credential lifecycle, recovery and equivalence requirements. |
| AD-07 | Meet customers where they are | Direction | Customers can access services through appropriate government, agency, assisted and approved non-government channels, with consistent information and effective hand-offs. | Develop channel interaction, continuity and hand-off profiles. |
| AD-08 | AI assists; accountable services decide | Accepted | AI may interpret, discover, explain and coordinate, while formal decisions and protected actions remain governed by accountable services and authorised actors. | Develop AI interaction, agent authority, provenance and assurance profiles. |
| AD-09 | Support orchestration and choreography | Accepted | Joined-up services may use explicit orchestration, participant choreography or hybrid coordination according to service requirements. | Establish coordination-pattern selection criteria and operational contracts. |
| AD-10 | Bounded cross-agency coordination state | Direction | Persistent coordination state may support long-running journeys where justified, with explicit ownership, scope, lifecycle and recovery. | Resolve coordination-state placement, service tiers and operating responsibilities. |
| AD-11 | Governed service catalogue and semantics | Direction | Authoritative services, rules, evidence requirements and interfaces must become discoverable and machine-understandable through governed descriptions. | Develop service-discovery, semantic and authoritative-source profiles. |
| AD-12 | Executable conformance and reusable assets | Accepted | Consistent participation must be demonstrated through testable contracts, profiles, implementation assets and assurance evidence. | Develop participation profiles, automated tests, reference implementations and onboarding support. |


These decisions should be interpreted together.

For example, the requirement for joined-up coordination does not override the boundary on operational customer information. Similarly, AI-enabled service composition must operate within the trust, authority and service contracts established elsewhere in the architecture.

> **DIRECTION**: The twelve core architecture decisions establish the current DGTS baseline. Material investments and implementations should demonstrate alignment with applicable decisions, while unresolved implementation choices are progressed through evidence-based architecture development and governance.


## 27.3 Priority decisions requiring further resolution

Although the core architecture direction is established, several consequential implementation decisions remain unresolved.

These should be prioritised according to their significance for near-term delivery, cross-agency dependencies and potential system-wide impact.

| **Priority decision** | **Question requiring resolution** | **Recommended next action** |
| :--- | :--- | :--- |
| Capability placement | Which common capabilities warrant national, sector, managed, federated or agency-specific provision? | Apply the Section 9 placement framework to priority capabilities and record decisions. |
| DPI information boundaries | What information and state may be retained in shared infrastructure, and under what conditions? | Develop and validate the DPI information and state profile. |
| Trust and authority implementation | How should identity, relationships, consent, delegation, purpose and policy enforcement operate across different participants? | Develop interoperable trust profiles and test protected interactions. |
| Identity and evidence binding | How can evidence be reliably associated with the correct person, relationship, purpose and transaction? | Validate through identity and credential thin slices. |
| AI capability placement and access | Which AI capabilities should be shared, and what protected interactions may different categories of agents perform? | Develop AI participation and assurance profiles. |
| Coordination-state placement | Where should persistent cross-agency coordination information reside, and who is accountable for it? | Compare lead-agency, channel-associated, distributed and hybrid approaches. |
| Service and semantic governance | How will authoritative service descriptions, rules, concepts and mappings be published and maintained? | Establish initial service catalogue and semantic stewardship arrangements. |
| Participation and conformance | What minimum requirements and evidence should apply to different service and participant types? | Develop initial participation profiles and reusable conformance tests. |


These decisions should not all be resolved through theoretical architecture work.

The priority thin slices in Section 24 provide practical opportunities to test alternative approaches and generate evidence.

The immediate objective is to resolve the decisions that materially affect implementation, while preserving flexibility where more than one valid architecture pattern can coexist.

## 27.4 Decision traceability and maintenance

Each significant architecture decision should be maintained as a controlled architecture record.

The record should identify:

- Decision identifier and title.

- Current status and accountable steward.

- Relevant architecture principles and requirements.

- Options considered and material trade-offs.

- Evidence and rationale supporting the position.

- Implications for agencies and shared capabilities.

- Dependencies and outstanding questions.

- Applicable standards, profiles and conformance requirements.

- Decision date, version and subsequent changes.

Where decisions are refined or superseded, the architecture should preserve their history and rationale.

This is particularly important where the December 2026 architecture differs from earlier conceptual models.

The decision register should be maintained alongside the architecture baseline through the governance arrangements in Section 27.
