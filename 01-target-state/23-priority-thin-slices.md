# 23. Priority thin slices

## 23.1 Purpose and approach

The next stage of DGTS architecture development should focus on translating the target-state direction into practical, reusable capabilities.

The GEAG workshops established a coherent architectural direction, but also identified important questions requiring further validation through real implementations.

These include:

- Whether authoritative government information can support consistent, AI-assisted enquiry across different channels.

- How reusable identity, credentials and authority can operate across independently accountable organisations.

- How agencies can expose information and business capabilities through dependable, governed service interfaces.

- How cross-agency journeys can maintain continuity and status without centralising detailed operational records.

Rather than attempting to resolve all these questions through a large infrastructure programme, the DGTS proposes a small number of priority thin slices.

A thin slice is a bounded, end-to-end implementation involving the minimum participants and capabilities needed to demonstrate a meaningful customer outcome and validate important architectural assumptions.

Each thin slice should produce two complementary outcomes:

- **Demonstrated customer or operational value**, showing how the target state can improve a real service interaction.

- **Reusable architecture assets**, enabling other agencies and services to adopt the same patterns without repeating the original design and integration effort.

The priority is to prove how the architecture works across organisational boundaries, not simply demonstrate individual technologies.

> **PROPOSED**: Initial DGTS implementation should prioritise a small number of cross-agency thin slices that validate the most consequential architecture assumptions, demonstrate measurable value and produce reusable standards, contracts and implementation assets.


## 23.2 Selecting and prioritising thin slices

Candidate thin slices should be assessed against consistent criteria.

| **Criterion** | **Assessment question** |
| :--- | :--- |
| **Customer value** | Does the implementation address a meaningful customer problem or reduce avoidable effort? |
| **Architecture significance** | Does it test an important DGTS decision, boundary or unresolved assumption? |
| **Reuse potential** | Will the resulting capability or pattern be useful across multiple agencies or services? |
| **Delivery feasibility** | Can the scope be bounded and delivered using available capabilities and willing participants? |
| **Agency readiness** | Are authoritative service owners and participating agencies able to commit the necessary people and capabilities? |
| **Risk and dependencies** | Can material legal, privacy, security, policy and operational questions be addressed within the implementation? |
| **System value** | Is there a credible pathway to wider adoption, reduced duplication or lower delivery costs? |


The strongest candidates will balance meaningful architecture validation with achievable delivery.

A thin slice should not be so simple that it proves little about cross-government interoperability, nor so ambitious that it becomes a major transformation programme before the critical assumptions have been tested.

## 23.3 Proposed initial priorities

The following thin slices are recommended as an initial architecture validation portfolio.

They build on the GEAG workshop scenarios and progressively test more demanding forms of interaction.

| **Priority thin slice** | **Proposed scope** | **Critical architecture questions** | **Expected reusable outputs** |
| :--- | :--- | :--- | :--- |
| **1. Authoritative ****joined-up**** Enquire** | An anonymous government service enquiry, progressing from a single-agency question to a multi-agency question through two or more channels. | Can different channels and AI assistants discover the same authoritative information and provide consistent, trustworthy guidance? | Authoritative content and service descriptions; discovery contracts; provenance and freshness profiles; AI grounding and evaluation patterns. |
| **2. Reusable identity and verified evidence** | One recognised identity and selected verified credential used across more than one relying agency or service. | Can agencies establish identity, verify evidence and apply appropriate assurance without unnecessary duplication, disclosure or central customer records? | Trust and credential verification profiles; subject-binding and assurance patterns; credential lifecycle, revocation and recovery requirements; conformance tests. |
| **3. Governed agency information access** | An authorised cross-agency interaction obtaining a narrowly scoped fact, proof or authoritative result from an agency service. | Can authority, purpose and context be enforced at the accountable service boundary while minimising information disclosure and preserving agency accountability? | Agency service-boundary reference architecture; trust and authorisation contracts; information-access patterns; semantic profiles; audit and operational tests. |
| **4. Cross-agency status and coordination** | A bounded customer journey involving at least two independently accountable services, with a dependency, status updates and an exception. | Can participants provide coherent progress and manage exceptions without creating an unnecessary central operational customer record? | Event and status contracts; bounded coordination-state model; responsibility and escalation patterns; operational conformance tests. |


These are proposed architecture validation priorities, not commitments to particular products, delivery programmes or implementation dates. Their sequencing and scope should be confirmed with relevant agency and capability owners.

## 23.4 Thin slice 1: Authoritative joined-up Enquire

**Customer outcome**

A person can ask a question about government services through their preferred channel and receive trustworthy, consistent guidance without needing to identify the responsible agency.

An initial scenario could use an enquiry about New Zealand Superannuation, extending to related information from another government organisation.

**Architecture to validate**

This thin slice should test:

- Publication and discovery of authoritative service information and requirements.

- Consistent interpretation across agency and all-of-government channels.

- AI-assisted enquiry grounded in authoritative sources.

- Provenance, effective dates, freshness and content ownership.

- Separation of general guidance from formal eligibility decisions.

- Appropriate hand-off and escalation when further assistance is needed.

The implementation should deliberately include more than one channel or consumer to demonstrate that the underlying information and discovery contracts are reusable.

**Success measures**

- Accuracy and consistency of responses across channels.

- Completeness and freshness of authoritative information.

- Customer ability to identify the appropriate next step.

- Effort required to publish and maintain reusable content.

- Reduction in duplicated content preparation or bespoke channel integration.

**Expected architecture outputs**

A reusable authoritative-content publication pattern, service discovery profile, AI grounding and evaluation approach, and associated conformance tests.

This is a logical starting point because it tests foundational architecture capabilities without requiring extensive protected information access or complex transactional integration.

## 23.5 Thin slice 2: Reusable identity and verified evidence

**Customer outcome**

A person can establish their identity and present trusted evidence to more than one government service without unnecessarily repeating verification or disclosing more information than required.

An initial implementation could involve an individual identity and a selected verified credential accepted by multiple relying services.

**Architecture to validate**

This thin slice should test:

- Recognition and verification of trusted identity and credential providers.

- Binding evidence to the correct person and purpose.

- Appropriate assurance for different service interactions.

- Credential validity, expiry, revocation and recovery.

- Minimum disclosure and customer control.

- Alternative pathways where digital credentials are unavailable or unsuitable.

- Interoperability across different relying organisations.

The implementation should distinguish verification of evidence from authorisation to perform an action. A valid credential does not automatically establish eligibility or permission to access a protected service.

**Success measures**

- Successful verification across participating services.

- Reduction in repeated identity or evidence collection.

- Information disclosed compared with the minimum required.

- Completion of recovery and alternative-evidence pathways.

- Agency onboarding and integration effort.

**Expected architecture outputs**

Reusable identity and credential verification profiles, evidence-binding patterns, assurance requirements, lifecycle controls and conformance tests.

The implementation should also identify the further requirements for supported, shared and representative participation, without assuming that all forms of assistance can be modelled as one-to-one delegation.

## 23.6 Thin slice 3: Governed agency information access

**Customer outcome**

A person can complete a government service interaction without unnecessarily collecting and supplying information already held by another authoritative organisation.

An illustrative scenario could involve a receiving agency obtaining an income verification result from Inland Revenue to support an eligibility assessment.

**Architecture to validate**

This thin slice should test:

- Discovery and invocation of an authoritative agency capability.

- Establishment of the requesting actor, authority, purpose and context.

- Policy evaluation and enforcement at the accountable agency service boundary.

- Selection between verified evidence, scoped attributes and purpose-bound queries.

- Preservation of information meaning, provenance and currency.

- Auditable authorisation and disclosure decisions.

- Operational behaviour, including errors, timeouts, retries and recovery.

The implementation should demonstrate that the receiving agency can obtain the information or result it needs without requiring unrestricted access to the source agency's underlying records.

**Success measures**

- Successful authorised interactions.

- Information disclosed relative to the minimum necessary.

- Correct enforcement of access and purpose restrictions.

- Accuracy and interpretability of returned results.

- Reliability, latency and recovery performance.

- Effort required to onboard an additional authorised consumer.

**Expected architecture outputs**

A reusable governed agency service-boundary pattern, trust and authorisation profile, information-access selection model, service contracts and conformance tests.

This thin slice is particularly important because it tests the DPI-to-agency seam, one of the central architectural boundaries identified through the GEAG work.

## 23.7 Thin slice 4: Cross-agency status and coordination

**Customer outcome**

A person receiving services from multiple organisations can understand what has happened, what remains outstanding and who is responsible for the next action, without personally managing every organisational hand-off.

An initial implementation should involve at least two independently accountable services and a meaningful dependency between them.

**Architecture to validate**

This thin slice should test:

- Common service lifecycle and status definitions.

- Authoritative event publication and consumption.

- Acknowledgement, duplicate handling, retries and reconciliation.

- Customer-visible progress across independently managed services.

- Bounded cross-service coordination state.

- Explicit ownership of dependencies, exceptions and escalation.

- Separation of coordination information from detailed agency operational records.

- Continuity when an interaction is delayed, interrupted or fails.

The initial implementation should focus on joined-up status and lightweight coordination, rather than assuming that a full cross-government case-management capability is required.

It should deliberately include an exception or incomplete service interaction to test whether the system can identify and resolve problems rather than merely display successful transactions.

**Success measures**

- Completeness and timeliness of status information.

- Reliability of event delivery and reconciliation.

- Time taken to identify and resolve exceptions.

- Customer understanding of progress and next steps.

- Clarity of operational ownership and escalation.

- Amount and sensitivity of coordination information retained.

**Expected architecture outputs**

Reusable event and status profiles, coordination-state boundaries, responsibility and escalation patterns, operational assurance requirements and conformance tests.

The implementation should inform, rather than prematurely settle, the open architecture decision about where customer-specific coordination state should reside.

## 23.8 From thin slices to reusable government capabilities

The value of thin slices depends on what government can reuse after each implementation.

A successful pilot should not remain an isolated solution dependent on the original delivery team, agency or supplier.

Each thin slice should therefore produce a reusable implementation package containing, as appropriate:

- **Architecture decisions:** Confirmed positions, remaining questions and evidence supporting the selected approach.

- **Reference patterns:** Logical responsibilities, service interactions, information flows and trust boundaries.

- **Service and information contracts:** Machine-understandable interfaces, semantics, evidence requirements, events and operational behaviour.

- **Reusable implementation assets:** Reference implementations, adapters, configuration templates and guidance.

- **Conformance evidence:** Automated tests, assurance requirements and documented exceptions.

- **Operating model evidence:** Ownership, support, funding, incident management, onboarding and lifecycle requirements.

- **Benefits evidence:** Measured customer outcomes, implementation effort, reuse potential and whole-of-system value.

These assets should become part of the maintained DGTS architecture baseline and be made available to other agencies and authorised participants.

A thin slice is complete only when it has demonstrated the intended outcome and produced sufficient evidence and reusable assets to inform wider adoption.

## 23.9 Sequencing and next steps

The initial thin slices should be treated as a coordinated portfolio rather than independent experiments.

Some architecture capabilities are foundational to others. For example, authoritative service descriptions support both AI-assisted enquiry and more advanced service composition. Reusable trust and service-boundary patterns underpin protected information access and cross-agency transactions.

A proposed sequencing approach is:

- **Begin with authoritative Enquire and reusable identity/evidence**, establishing early customer value and testing foundational trust, discovery and information capabilities.

- **Develop governed agency information access**, building on the trust and service-contract foundations to demonstrate protected interactions across agency boundaries.

- **Extend into cross-agency status and coordination**, testing dependable service interactions, bounded state and operational responsibilities across a more complex journey.

These activities may overlap where dependencies, agency readiness and delivery capacity allow.

Before initiating each thin slice, the participating organisations should confirm:

- The customer outcome and architecture questions being tested.

- The accountable service, capability and delivery owners.

- The participating agencies and their resource commitments.

- Relevant legal, policy, privacy, security and operational dependencies.

- The minimum implementation scope and success measures.

- The reusable assets expected.

- The criteria for deciding whether to refine, extend, scale or discontinue the approach.

The results should directly inform the standards and patterns backlog in Section 25 and the progressive architecture roadmap in Section 26.

The objective is to establish a repeatable delivery approach through which each implementation strengthens the shared architecture, reduces uncertainty and makes subsequent cross-government delivery easier and less costly.
