# Appendix B. GEAG architecture evidence and traceability

## B.1 Purpose and evidence basis

The Digital Government Target State architecture has been materially informed by the Government Enterprise Architecture Group (GEAG) architecture workshop series undertaken during September and October 2026.

The workshops used progressively more complex customer journeys to test the emerging architecture, challenge assumptions, explore alternative approaches and identify the decisions and capabilities required for joined-up government.

The series examined anonymous enquiry, personalised advice, credential-based applications, authorised agency information access and complex multi-agency service coordination.

The workshops were intended to inform architecture development, rather than formally approve every design decision.

This appendix provides traceability between:

- The customer scenarios and architecture questions explored.

- The principal findings and architectural implications.

- The core architecture decisions consolidated in Section 27.

- The sections of this publication where those findings have been incorporated.

- The outstanding questions requiring further development.

The appendix is a summary of the evidence base, not a replacement for the detailed workshop records. Workshop findings distinguish between directional agreement, proposed approaches and unresolved decisions.

The architecture positions recorded in this publication represent the subsequent synthesis and interpretation of that evidence. They should not be read as implying unanimous workshop agreement or formal endorsement of every implementation choice.

## B.2 Workshop summary and architecture contributions

| **Workshop** | **Scenario and focus** | **Principal architecture findings** | **Relevant DGTS sections** |
| :--- | :--- | :--- | :--- |
| 1. Anonymous Enquire | A person approaching retirement asks an AI assistant about NZ Super eligibility without identifying themselves. | No-wrong-door access; authoritative content and rules; provenance; separation of AI guidance from formal decisions; federated ownership; minimum persistence. | 7, 10, 12–14, 17–18 |
| 2. Personalised Enquire | A trusted AI agent seeks authorised immigration information to support a personalised NZ Super pre-assessment. | Identity and relationship resolution; consent and delegation; purpose-bound access; governed DPI–agency boundary; agency participation and conformance. | 10–14, 17–18 |
| 3. Credential-enabled Apply | A person affected by flooding applies for emergency assistance using verified address and bank-account credentials. | Credentials as evidence; subject and event binding; address semantics; progressive assurance; alternative pathways; separation of eligibility, decision and payment. | 9, 11–13, 17–18 |
| 4. Authorised agency information access | A medical alarm subsidy application uses income information from Inland Revenue and professional evidence from a GP. | Authority, purpose and context; least-intrusive access; agency policy enforcement; stable service boundaries; asynchronous processing and operational interoperability. | 10–13, 15, 17–18 |
| 5. Compound services | An older person requires coordinated health, income, home-support and community services over time. | Orchestration and choreography; bounded coordination state; frontline providers; service catalogues; closed-loop referrals; explicit operational accountability. | 7, 9, 13, 15, 17–18 |
| 6. Consolidation and next steps | Consolidation of the workshop findings and consideration of the emerging architecture direction and priorities. | Synthesis of the architecture direction, significant decisions and priority areas for further development. | 3, 23–25, 27–29 |


## B.3 Traceability to core architecture decisions

The following matrix links the twelve core architecture decisions in Section 28 to the principal workshop evidence that informed them.

The relationships indicate where a decision was explored, supported, challenged or refined. They do not imply that every workshop formally approved the resulting architecture position.

| **Decision** | **Architecture position** | **Principal workshop evidence** | **Main architecture sections** |
| :--- | :--- | :--- | :--- |
| AD-01 | Federated edge, standard centre | Workshops 1, 2, 4 and 5 | 3, 6, 8, 10 |
| AD-02 | Governed DPI–agency interface | Workshops 1, 2 and 4 | 8, 10–13 |
| AD-03 | No central operational customer store in DPI | Workshops 1, 3, 4 and 5 | 9, 12, 15 |
| AD-04 | Reusable trust, authority and participation | Workshops 2, 3 and 4 | 11, 13-14 |
| AD-05 | Least-intrusive information access | Workshops 2, 3 and 4 | 11-13 |
| AD-06 | Credentials are reusable evidence | Workshops 2, 3 and 4 | 11-12,18 |
| AD-07 | Meet customers where they are | Workshops 1, 2, 3 and 5 | 7, 17-18 |
| AD-08 | AI assists; accountable services decide | Workshops 1, 2, 3 and 4 | 11, 13-14 |
| AD-09 | Support orchestration and choreography | Workshops 1, 2 and 5 | 7, 13, 15 |
| AD-10 | Bounded cross-agency coordination state | Workshops 1, 3, 4 and 5 | 9, 15 |
| AD-11 | Governed service catalogue and semantics | Workshops 1, 2 and 5 | 12-15 |
| AD-12 | Executable conformance and reusable assets | Workshops 2, 3 and 4 | 10, 13, 20, 24 |


The decisions should be read together. In particular, the workshop evidence supports a federated architecture in which common mechanisms enable trusted interaction while agencies retain authority over their domain information, rules and decisions.

The strongest recurring architectural finding is that interoperability depends on governed responsibilities, meaning, trust and operational behaviour, not simply technical connectivity.

## B.4 Traceability to cross-cutting workshop findings

Several findings emerged repeatedly across the workshops and have shaped the architecture as a whole.

| **Cross-cutting finding** | **Architecture implication** | **Where addressed** |
| :--- | :--- | :--- |
| Customer outcomes must lead architectural choices. | Design around customer needs, including different channels, assisted pathways and effective hand-offs. | Sections 2, 4, 7, 18 |
| Agency authority and system interoperability must coexist. | Preserve authoritative services and records while standardising the contracts through which participants interact. | Sections 3, 8, 10 and 13 |
| Trust must extend beyond identity. | Establish relationships, authority, purpose, assurance and permitted actions for protected interactions. | Section 11 |
| Information meaning matters as much as information exchange. | Govern authoritative definitions, semantic mappings, provenance, currency and evidence requirements. | Sections 12-13 |
| DPI must not become an uncontrolled operational customer store. | Establish explicit information and state boundaries, including retention, correlation and exception requirements. | Sections 9, 15 |
| AI must remain subject to accountable execution. | Separate AI interpretation, planning and guidance from authoritative decisions and protected actions. | Section 14 |
| Joined-up services require operational coordination. | Support status, referrals, dependencies, recovery and proportionate coordination without mandating central orchestration. | Sections 13 and 15 |
| Agency capability and readiness vary significantly. | Provide progressive participation, shared enablement, reusable implementation assets and proportionate conformance. | Sections 10, 19-20, 22 |
| Architecture must be tested through implementation. | Use bounded thin slices to validate assumptions and develop reusable standards, profiles and conformance tests. | Sections 22–25 |


## B.5 Significant unresolved questions

The workshop series established substantial architectural direction, but did not settle every implementation choice.

The following questions remain important to subsequent architecture development.

| **Unresolved question** | **Why it matters** | **Proposed validation** |
| :--- | :--- | :--- |
| DPI capability placement | Determines which capabilities should be common, shared, federated or agency-specific. | Apply the capability-placement framework to priority implementations. |
| Permitted DPI information and state | Prevents unnecessary centralisation while allowing reliable cross-agency interactions. | Develop the DPI information and state profile. |
| Identity, relationship and authority resolution | Enables safe participation by customers, representatives, providers and AI agents. | Test interoperable trust and participation profiles. |
| Authoritative information and semantic governance | Ensures information remains understandable and reliable across domains. | Develop service discovery and semantic profiles with authoritative owners. |
| Cross-agency coordination ownership and placement | Determines who manages persistent journey state, dependencies, exceptions and customer support. | Compare lead-agency, channel-associated, distributed and hybrid coordination patterns. |
| AI participation and protected actions | Establishes what automated actors may discover, access or perform under defined authority. | Develop AI interaction and assurance profiles. |
| Agency participation and conformance | Determines how agencies with different capabilities can participate consistently and affordably. | Validate common participation profiles and reusable conformance tests. |
| Funding, adoption and operating responsibilities | Ensures shared capabilities and agency participation can be sustained beyond initial implementation. | Test operating models and cross-agency commitments through priority thin slices. |


These questions should be resolved progressively through targeted architecture work, cross-agency consultation and practical implementation evidence.

These questions are reflected in the priority architecture development backlog in Section 24, the transition and realisation approach in Sections 22–25, and the significant architecture decisions in Section 27.

## B.6 Maintaining evidence traceability

The DGTS architecture should maintain a traceable relationship between workshop evidence, architecture decisions and subsequent implementation learning.

As the architecture evolves, material changes should record:

- The original evidence or problem being addressed.

- The relevant architecture decision and its status.

- Additional evidence obtained through design or implementation.

- Options considered and significant trade-offs.

- The resulting decision or refinement.

- Implications for affected agencies, standards and implementation profiles.

The detailed GEAG workshop records should remain available in the supporting architecture repository, subject to their information classifications and applicable access arrangements.

This appendix should be updated when material new evidence changes an architecture decision or resolves an outstanding question.

The objective is not to preserve every workshop discussion within the published architecture. It is to ensure that significant architectural choices remain explainable, evidence-grounded and open to refinement as practical experience develops.

Traceability should be maintained using stable architecture decision identifiers (AD-01 to AD-12), supported by references to the relevant architecture sections and underlying workshop evidence. Where section numbering changes, references should be updated without altering the established decision identifiers or losing the connection to the original evidence.
