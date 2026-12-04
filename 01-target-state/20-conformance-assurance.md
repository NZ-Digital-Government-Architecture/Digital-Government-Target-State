# 20. Conformance and assurance

## 20.1 Purpose and approach

The Digital Government Target State (DGTS) depends on independently accountable organisations adopting common standards, contracts and operating practices that enable them to work together as a coherent digital ecosystem.

Conformance provides the mechanism for ensuring this consistency. It establishes how agencies, authorised providers and shared capability operators demonstrate that their services meet the architecture requirements necessary for trusted, interoperable and dependable participation.

The objective is consistent system behaviour, not identical technology implementations. Agencies may use different platforms, suppliers and operating models, provided their externally accessible capabilities meet the applicable DGTS requirements.

Conformance should be:

- **Outcome-based:** Focused on the behaviours and capabilities required to deliver joined-up services.

- **Evidence-based:** Demonstrated through testing, operational measures and assurance evidence rather than statements of intent.

- **Proportionate:** Reflecting the service's purpose, criticality, information sensitivity and operational risk.

- **Reusable:** Supported by common profiles, test suites, reference implementations and recognised assurance evidence.

- **Progressive:** Enabling agencies to improve alignment through planned investment and modernisation rather than requiring immediate wholesale replacement.

> **DIRECTION**: Conformance with the DGTS must be demonstrated through observable, testable service behaviour and appropriate assurance evidence. Common requirements apply across the ecosystem while allowing justified differences in implementation, service context and agency capability.


## 20.2 Conformance requirements

The architecture establishes common requirements that apply to participating services and capabilities. Detailed conformance profiles will progressively translate these requirements into measurable obligations.

Requirements use the following terminology:

| **Term** | **Meaning** |
| :--- | :--- |
| Must | A mandatory requirement for DGTS conformance or safe participation. |
| Should | An expected requirement that may be varied where an evidenced and approved exception applies. |
| May | A permitted implementation choice, provided mandatory requirements and intended outcomes are maintained. |


These terms apply to specific requirements within approved architecture profiles and standards.

The architecture also distinguishes between Accepted, Direction, Proposed and Open positions. These describe the maturity and authority of architecture decisions, rather than replacing the requirement terminology above.

Accepted and Direction positions guide agency alignment now. Proposed and Open positions identify areas where further design, validation or formal decisions are required.

## 20.3 Scope of conformance

Conformance applies to the capabilities and interactions through which participants contribute to the wider digital government ecosystem.

For priority services, assurance should address the following dimensions.

| **Conformance dimension** | **What must be demonstrated** |
| :--- | :--- |
| Accountability | Clear ownership of authoritative information, rules, decisions, service delivery and operational records. |
| Service interoperability | Compliance with applicable service descriptions, interface contracts, interaction patterns and operational behaviours. |
| Information and semantics | Consistent interpretation of information, authoritative sources, provenance, currency and governed semantic mappings. |
| Trust and authority | Appropriate identity, relationship, purpose, authorisation, delegation and access controls. |
| Privacy and security | Proportionate safeguards for information access, disclosure, persistence, security and sovereignty. |
| Operational reliability | Defined expectations for availability, capacity, status, errors, recovery, support and cross-organisational dependencies. |
| Accessibility and inclusion | Appropriate accessibility, assisted participation and alternative service pathways. |
| Lifecycle and change | Controlled versioning, compatibility, deprecation, transition and retirement arrangements. |


Not every requirement applies equally to every service.

For example, a public information service may primarily require authoritative content, provenance, discoverability and accessibility. A protected transactional service will additionally require stronger trust, authorisation, transaction integrity and audit controls.

Conformance profiles must therefore be tailored to the role and risk of the capability while maintaining the common behaviours needed for interoperability.

## 20.4 Demonstrating conformance

Agencies and capability operators should demonstrate conformance through evidence appropriate to their service and its role in the ecosystem.

Evidence may include:

- **Architecture evidence:** Documented service responsibilities, information flows, capability placement and alignment with applicable DGTS decisions.

- **Contract and interoperability evidence:** Published interface specifications, semantic mappings, supported interaction profiles and automated contract-test results.

- **Trust and security evidence:** Relevant assurance assessments, authorisation controls, security testing and audit arrangements.

- **Privacy and information evidence:** Information-use assessments, provenance, disclosure controls, persistence and retention arrangements.

- **Operational evidence:** Service-level expectations, monitoring, capacity, incident management, recovery and support arrangements.

- **Customer protection evidence:** Accessibility testing, assisted pathways, explanation, correction, review and redress mechanisms.

- **Exception evidence:** Documented departures from applicable requirements, including justification, approval, ownership and remediation.

Evidence should be reusable wherever practical. Agencies should not be required to repeat equivalent assessments unnecessarily when existing assurance artefacts remain current, relevant and sufficient.

Over time, conformance should increasingly be supported by automated testing and reusable assurance assets, reducing the cost and effort of demonstrating compliance across government.

## 20.5 Conformance through the delivery lifecycle

Conformance is not intended to operate solely as a final approval checkpoint.

It should be incorporated progressively into agency strategy, investment, procurement, architecture, delivery and ongoing service operation.

In practice:

- **During planning and investment:** Identify applicable DGTS requirements, reuse opportunities, material dependencies and any proposed departures.

- **During architecture and design:** Apply relevant profiles, service contracts and architecture patterns, and establish the evidence required to demonstrate alignment.

- **During procurement:** Include applicable interoperability, security, portability, conformance and lifecycle requirements in commercial specifications.

- **During implementation:** Use reference implementations, automated tests and assurance guidance to validate compliance as capabilities are developed.

- **Before operational use:** Demonstrate that the service meets its applicable participation, security, interoperability and operational requirements.

- **During ongoing operation:** Maintain conformance as services, dependencies, standards and technologies evolve.

This approach supports early identification of issues and reduces the risk of discovering material incompatibilities after significant investment has been committed.

## 20.6 Managing variation and exceptions

The DGTS recognises that agencies operate under different legislative mandates, service requirements, technology environments and investment constraints.

Conformance therefore does not require uniform implementation.

Where an agency cannot meet an applicable requirement, or proposes an alternative approach, the departure should be assessed against:

- The customer and system outcomes affected.

- The relevant architecture principles and decisions.

- Interoperability, security, privacy, resilience and operational implications.

- The costs and risks of compliance compared with the proposed alternative.

- Any transitional arrangements or compensating controls.

- The proposed remediation pathway and timeframe.

Material exceptions should be documented, approved through the appropriate architecture governance arrangements and periodically reviewed.

Exceptions should preserve legitimate flexibility without allowing unmanaged divergence to undermine the wider government ecosystem.

## 20.7 Further development

The conformance approach will mature alongside the DGTS architecture.

Priority work includes:

- Developing common participation and service conformance profiles.

- Establishing machine-testable service and interface contracts.

- Creating reusable test suites, reference implementations and implementation guidance.

- Defining proportionate assurance arrangements for different service types and risk levels.

- Establishing common evidence and exception-management processes.

- Integrating DGTS conformance into relevant investment, procurement and delivery assurance activities.

Initial conformance profiles should be developed and validated through practical cross-agency implementations, focusing on the service interactions and capabilities most likely to be reused.

The objective is to establish an assurance approach that makes it easier for agencies to build and operate interoperable services, while providing confidence that independently delivered capabilities can work together as one government system.
