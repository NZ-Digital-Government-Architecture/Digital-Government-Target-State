# 9. Digital Public Infrastructure

## 9.1 What is Digital Public Infrastructure?

Digital Public Infrastructure (DPI) comprises the reusable foundations that enable independently accountable organisations to interact safely and consistently across the government service ecosystem.

A capability qualifies as DPI because of the interoperability and system-wide participation it enables, not simply because it is shared, centrally operated or used by multiple agencies.

DPI has three defining characteristics:

- **Ecosystem enablement:** It supports trusted interactions between independently accountable participants.

- **Governed interoperability:** Eligible participants can connect through published standards, contracts and participation requirements without bespoke arrangements.

- **Enduring stewardship:** It has sustainable ownership, funding, support, assurance and lifecycle arrangements.

DPI may include mechanisms for identity and authority verification, service discovery, semantic interoperability, information exchange and event handling.

Other shared government capabilities, including common corporate platforms, may deliver significant value without necessarily qualifying as DPI.

DPI enables the ecosystem; it does not replace the authoritative services, decisions or operational records of participating organisations.

Nor does DPI require every interaction to pass through a single central platform. Its capabilities may be implemented through different operating models where the required interoperability, trust and assurance outcomes are maintained.

## 9.2 DPI capability model

The logical DPI capability model consists of six enduring capability groups.

| **Capability group** | **System responsibility** | **Illustrative capabilities** |
| :--- | :--- | :--- |
| Trust and authority | Establish justified and interoperable trust for participants, evidence and protected actions | Identity and credential verification; relationship and representation evidence; consent and delegation; authority status; revocation |
| Discovery and semantics | Make services, authoritative sources and their meaning discoverable and understandable | Service catalogue; authoritative-source registry; schemas; vocabularies; service concepts and mappings |
| Policy and access | Enable permitted interactions to be expressed, evaluated, enforced and evidenced consistently | Purpose and authority profiles; policy semantics; decision evidence; disclosure obligations |
| Exchange and events | Support dependable interaction among independently operated services | Service and API profiles; secure messaging; events; status; correlation; provenance; retry and reconciliation |
| Common service rails | Provide reusable operational services where common provision creates clear system value | Notifications; secure messaging; credential services; payment initiation or collection services |
| Assurance and conformance | Make participation observable, trustworthy and testable | Conformance suites; accreditation evidence; provenance; audit; service health; operational assurance |


These capability groups are logical and deliberately technology- and vendor-neutral. They describe the responsibilities the system requires. They do not predetermine a product, hosting arrangement, supplier or single physical platform.

Trust and authority capabilities concern defined and evidenced relationships, such as a person representing an organisation, a caregiver acting for another person, or a provider performing an authorised service role. They do not create or maintain a general-purpose register of personal relationships.

## 9.3 Information and state in DPI

> **DIRECTION**: DPI must not become a central repository of customer operational data. It should only retain the information and state needed to perform and assure its explicitly assigned system responsibilities.


Information held or processed by DPI falls into four classes.

**A. Common reference and discovery information**

Examples include:

- service, capability and endpoint metadata;

- schemas and semantic definitions;

- authoritative-source references;

- published policy and rule metadata; and

- trust-framework and participant metadata.

**Posture:** appropriate within DPI, with accountable ownership, provenance, currency, freshness and lifecycle controls.

**B. Governance, assurance and service-operation**** information**

Examples include:

- participant accreditation and conformance evidence;

- policy and profile versions;

- trust or credential status;

- service health;

- audit and provenance metadata; and

- non-personal operational telemetry.

**Posture:** may be retained where required to govern, operate, support and assure ecosystem participation. Collection and retention must remain proportionate to the capability’s role.

**C. Bounded interaction state**

Examples may include:

- transaction and correlation identifiers;

- idempotency keys;

- receipts and acknowledgements;

- endpoint references;

- delivery and status signals;

- retry or reconciliation state; and

- time-limited transaction metadata.

**Posture:** conditional. It may be retained only where necessary to make a defined interaction reliable, observable or recoverable.

Before retaining bounded interaction state, the DPI capability owner must establish:

- its specific purpose and accountable owner;

- whether correlation can be achieved without exposing agency-specific identifiers;

- the minimum required attributes;

- controls against linkage and secondary use;

- whether the design could create a de facto cross-government identifier;

- access and disclosure restrictions;

- retention and disposal periods; and

- alternative designs involving less central state.

Customer or agency identifiers should not automatically flow into common infrastructure simply because doing so is technically convenient.

**D. Customer-specific operational and domain information**

Examples include:

- detailed application or case records;

- application evidence;

- assessment histories;

- entitlement or statutory decisions;

- clinical or professional notes;

- detailed customer profiles;

- agency workflow state; and

- long-running service delivery records.

**Posture:** remains with the accountable agency, authorised provider or explicitly designated service owner. Persistence within DPI is prohibited by default. An exception requires clear architecture, privacy, legal, security, sovereignty, operational, retention and redress justification.

## 9.4 Cross-agency coordination state

Joined-up services may require persistent information about dependencies, progress, exceptions and next actions across participating organisations.

Customer-specific coordination state is not DPI by default. Its placement must reflect the service's purpose, accountability, operational requirements and customer support needs.

DPI may provide common event, status, discovery and interoperability mechanisms without becoming the authoritative owner of the coordination record. The detailed coordination patterns, state requirements and placement options are addressed in Section 16.

> **OPEN**: Customer-specific coordination state is not DPI by default. Its placement depends on the service, operating model and accountable owner.


## 9.5 Supporting different interaction patterns

DPI must support different forms of interaction between independently accountable participants, including direct service invocation, event-driven exchange and coordinated multi-agency journeys.

It does not require all interactions to pass through a central integration hub or orchestrator. The applicable service contracts are defined in Section 14, while Section 16 describes how coordination patterns are selected according to customer needs, service complexity and accountability.

> **DIRECTION**: DPI provides common trust, discovery, policy, semantic, event and interoperability foundations. It does not require every interaction to pass through a central orchestrator, API gateway or integration hub.


## 9.6 Operating DPI as enduring infrastructure

> **ACCEPTED**: Operational DPI capabilities must be managed as enduring system products and services on which participants can safely depend.


Every operational DPI capability must have:

- accountable product, service and operational ownership;

- sustainable funding covering operation, adoption, assurance and evolution;

- clearly defined consumers and participation conditions;

- capacity, availability, performance and support expectations;

- privacy, security, resilience and sovereignty controls proportionate to risk;

- cross-organisational incident, escalation and recovery arrangements;

- versioning, compatibility and deprecation policies;

- conformance tests and measurable assurance evidence;

- adoption support, reference implementations and adapters where needed;

- data and state placement, retention and disposal controls;

- an explicit introduction and migration plan; and

- an orderly evolution, replacement and retirement process.

A capability must not be retired, materially changed or made incompatible without understanding downstream dependencies and providing appropriate notice, transition support and a credible alternative. This is necessary if agencies and customer services are expected to trust DPI as infrastructure rather than treat it as a temporary programme asset.

DPI provides common foundations, but joined-up services depend equally on the authoritative capabilities of participating agencies and providers. The following section explains how those organisations participate in the target state.
