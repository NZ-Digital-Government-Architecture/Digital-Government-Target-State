# 16. Quality attributes

## 16.1 Purpose and application

The Digital Government Target State (DGTS) must deliver services that are not only connected and reusable, but also secure, dependable, accessible and trusted.

These qualities become particularly important in a federated architecture. A customer journey may depend on several independently operated services, shared Digital Public Infrastructure (DPI) capabilities, external providers and digital channels. The overall experience is only as dependable as the interactions and operational arrangements connecting those participants.

Quality attributes therefore apply across the government digital ecosystem, not solely within individual applications or platforms.

The architecture establishes common quality expectations while recognising that specific requirements will vary according to service criticality, information sensitivity, customer needs, transaction risk and operational context.

Three expectations guide their application:

- **End-to-end quality:** Services must operate dependably across organisational boundaries, including when individual components are unavailable or interactions fail.

- **Proportionate assurance:** Requirements must reflect the risk and consequences of the service, rather than imposing identical controls or performance thresholds on every participant.

- **Demonstrable conformance:** Quality must be evidenced through defined requirements, testing, operational measures and assurance, not simply asserted through architecture documentation.

> **DIRECTION**: Quality attributes must be considered across the complete customer journey and its participating services. Each accountable organisation remains responsible for its own capabilities, while common contracts, standards and operational arrangements establish dependable end-to-end behaviour.


## 16.2 Core quality attributes

The following attributes establish the principal non-functional expectations for the DGTS.

| **Quality attribute** | **Target state expectation** | **Illustrative assurance evidence** |
| :--- | :--- | :--- |
| Security | Services, information and trust mechanisms are protected through proportionate, risk-based controls. Protected interactions establish identity, authority, purpose and permitted scope, with enforcement at accountable service boundaries. | Threat modelling, security assessments, control testing, penetration testing and incident-response exercises. |
| Privacy and information protection | Information collection, access, disclosure and retention are lawful, purpose-bound and minimised. Cross-agency interactions avoid unnecessary duplication, linkage and persistence of customer information. | Privacy impact assessments, information-flow analysis, retention controls, access testing and disclosure audits. |
| Availability and resilience | Critical services and shared capabilities remain dependable under expected demand, disruption and component failure. Recovery and continuity arrangements account for dependencies across organisations. | Service-level objectives, dependency assessments, failover testing, recovery exercises and continuity plans. |
| Performance and scalability | Services provide response times, throughput and capacity appropriate to customer needs and expected demand, including increased use through shared channels and automated agents. | Performance testing, capacity modelling, load testing, latency measures and scalability assessments. |
| Accessibility and inclusion | Services support different abilities, circumstances, devices and levels of digital confidence. Assisted and alternative pathways remain available where digital participation is unsuitable or unavailable. | Accessibility assessments, usability testing, assisted-path testing and evidence of equitable service outcomes. |
| Interoperability and semantic integrity | Participants exchange information and invoke services through governed technical, semantic, trust and operational contracts. Information retains its authoritative meaning, context and provenance. | Interface and contract tests, semantic validation, conformance suites and cross-agency interoperability testing. |
| Explainability, traceability and auditability | Material interactions, information use, automated actions and formal decisions can be attributed to their authority, evidence, applicable rules and outcomes. Customers can obtain appropriate explanations and review. | Provenance records, decision and transaction logs, audit trails, customer receipts and review-path testing. |
| Operational supportability | Services have clear operational ownership, monitoring, incident management, escalation and recovery arrangements, including failures spanning multiple organisations. | Support models, service monitoring, incident exercises, escalation procedures and operational readiness assessments. |
| Modularity and portability | Capabilities can evolve, be replaced or be operated by different providers without unnecessary disruption, duplication or supplier lock-in. Interfaces and information remain portable through governed standards. | Architecture reviews, version compatibility tests, migration assessments, portability demonstrations and exit plans. |
| Digital sovereignty | Information, infrastructure and service dependencies are governed with appropriate consideration of legal jurisdiction, operational control, access, resilience and Māori data sovereignty. | Sovereignty assessments, jurisdictional analysis, supplier dependency reviews, contractual controls and relevant governance evidence. |
| Sustainability and efficiency | Services and shared capabilities are designed for sustainable operation, reuse and whole-of-system value. Cost, complexity and resource consumption remain proportionate to the outcomes delivered. | Whole-of-life cost assessments, unit-cost measures, reuse evidence, capacity utilisation and benefits tracking. |


These attributes are complementary and must be considered together. For example, improving service performance through additional data replication may introduce privacy, sovereignty and information-governance risks. Similarly, centralising a capability may improve consistency and reuse while increasing concentration and resilience risks.

Material trade-offs must therefore be explicitly assessed and justified rather than optimising one quality attribute in isolation.

## 16.3 Quality across organisational boundaries

A defining characteristic of the DGTS is that service quality depends on independently accountable participants working together.

An individual agency service may meet its own security, availability and performance requirements while the wider customer journey still fails because another participant is unavailable, information is interpreted incorrectly, an event is lost or operational responsibilities are unclear.

The architecture must therefore distinguish between:

- **Component quality:** The quality of an individual agency service, DPI capability, channel or provider system.

- **Interaction quality:** The reliability, security, meaning and operational behaviour of interactions between participants.

- **End-to-end service quality:** The customer's ability to achieve the intended outcome across the complete journey.

This distinction has practical implications.

**End-to-end resilience**

A joined-up service must not assume that all participating organisations and shared capabilities will always be available. Designs should support appropriate degradation, asynchronous processing, retries, reconciliation and alternative pathways.

**Cross-organisational accountability**

Where an interaction fails, responsibility for diagnosis, recovery, customer communication and escalation must be clear. Customers should not be expected to resolve integration failures between government organisations themselves.

**Dependable shared infrastructure**

DPI capabilities become operational dependencies for multiple organisations. Their availability, capacity, resilience, support and lifecycle arrangements must reflect their role as enduring infrastructure.

**Consistent service behaviour**

Common service contracts must establish relevant operational expectations, including timeliness, information freshness, acknowledgements, errors, status, versioning and recovery. Participants may use different internal technologies while providing consistent externally observable behaviour.

> **DIRECTION**: Quality requirements for joined-up services must cover both individual participating capabilities and the interactions between them. End-to-end dependencies, failure behaviour, support responsibilities and recovery arrangements must be explicit and proportionate to service criticality.


## 16.4 Applying and assuring quality attributes

The quality attributes provide a common architecture baseline, not a single set of universal technical thresholds. Detailed requirements should be established through service and capability profiles, taking account of:

- The importance and criticality of the service.

- The sensitivity of information and consequences of unauthorised access or disclosure.

- The customer impact of delay, failure or incorrect outcomes.

- Expected demand, transaction volumes and operational dependencies.

- The need for assisted access, continuity and recovery.

- Applicable legislation, standards, policy and assurance requirements.

For priority services and shared capabilities, architecture and delivery teams should:

- **Identify applicable attributes** and the risks or customer outcomes they protect.

- **Define measurable requirements**, including appropriate service levels, performance thresholds, recovery expectations and assurance controls.

- **Allocate responsibilities** across agencies, providers, channels and shared capability operators.

- **Test realistic operating conditions**, including failures, exceptions, high demand, interrupted journeys and cross-agency dependencies.

- **Demonstrate conformance** through technical, operational and customer-outcome evidence.

- **Monitor and improve performance** throughout the service lifecycle, including when dependencies, technology or service arrangements change.

Requirements should be incorporated into architecture profiles, service contracts, procurement specifications and operational agreements. Where common capabilities or service contracts are introduced, their quality expectations should be supported by reusable assurance methods and conformance tests.

The architecture does not prescribe universal availability targets, response times or recovery objectives at this stage. These should be established through subsequent service and capability profiles, informed by service criticality, delivery evidence and cross-agency agreement.

## 16.5 Further architecture development

The quality attributes establish the expectations that future DGTS implementations must satisfy. Further work is required to translate these into consistent, measurable and reusable requirements.

Priority areas include:

| **Priority** | **Further architecture work** |
| :--- | :--- |
| Security and resilience | Develop common security, resilience and operational assurance profiles for shared capabilities and cross-agency interactions. |
| Service-level expectations | Define proportionate availability, performance, capacity, information-freshness and recovery requirements for priority service classes. |
| End-to-end operational assurance | Establish common approaches to monitoring, incident management, dependency mapping, escalation and recovery across participants. |
| Privacy and sovereignty | Develop reusable assessment criteria for information placement, cross-agency access, persistence, jurisdiction and operational dependencies. |
| Accessibility and inclusion | Establish common evidence requirements for accessible digital services, assisted participation and alternative pathways. |
| Conformance and testing | Incorporate quality attributes into reusable service profiles, automated tests, operational readiness assessments and assurance processes. |


These requirements should be developed and validated through practical cross-agency implementations, beginning with priority services and shared capabilities.

The objective is to establish a dependable digital government ecosystem in which quality is designed, demonstrated and maintained across organisational boundaries, rather than assessed separately within each participating system.
