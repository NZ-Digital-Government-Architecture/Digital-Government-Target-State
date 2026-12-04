# 17. Reference service patterns

Reference service patterns describe reusable ways in which customers, channels, agencies and authorised providers interact to deliver government services.

They translate the Digital Government Target State (DGTS) architecture into practical approaches that can be applied across different services, organisations and customer journeys.

Rather than prescribing complete end-to-end processes, the patterns define common interaction behaviours, responsibilities and architectural requirements. They help agencies design services that are interoperable, trustworthy and reusable, while retaining flexibility in how those services are implemented.

The patterns are organised into two complementary groups:

- **Customer-facing patterns** describe what the customer is trying to achieve and how they interact with government.

- **Supporting interaction patterns** describe how participating services discover information, exchange evidence, perform authorised actions and communicate outcomes.

A customer journey may combine several patterns, with the level of identity assurance, authority, information access and coordination increasing according to the nature and risk of the interaction.

> **DIRECTION**: Reference service patterns provide reusable approaches to joined-up service delivery. They standardise the interactions and behaviours required across organisational boundaries without prescribing a single channel, technology platform or implementation model. Accountable agencies and providers retain responsibility for their authoritative rules, decisions, service fulfilment and operational records.


## 17.1 Customer-facing patterns

Customer-facing patterns describe recurring ways in which people and businesses discover, understand, access and progress government services.

They provide a common vocabulary for designing customer journeys around needs and outcomes rather than agency structures.

| **Service Pattern** | **Customer intent and outcome** | **Key architecture requirements** |
| :--- | :--- | :--- |
| DISCOVER | Find relevant services, understand available options and identify the appropriate next step. | Governed service catalogue, authoritative service descriptions, semantic interoperability and accessible discovery across channels. |
| ENQUIRE | Obtain trustworthy information and guidance about government services without necessarily identifying themselves. | Authoritative content and rules, provenance, clear distinction between guidance and formal decisions, AI safeguards and escalation. |
| PERSONALISED ENQUIRY | Receive guidance or preliminary assessment informed by personal circumstances and authorised information. | Progressive identity assurance, customer context, purpose-bound information access, minimum disclosure and clear boundaries between advice and authoritative assessment. |
| APPLY USING VERIFIED EVIDENCE | Apply for a service using reusable evidence, such as verified digital credentials, rather than repeatedly supplying information. | Credential and issuer trust, evidence binding, validity and revocation checks, risk-based assurance, alternative evidence pathways and authoritative agency decisions. |
| APPLY USING AUTHORISED ACCESS | Apply for a service by allowing required information or evidence to be obtained from authoritative sources. | Identity, authority and purpose verification, policy enforcement, least-intrusive information access, provenance, audit and agency decision accountability. |
| COORDINATE | Progress a customer outcome requiring several related services, potentially across multiple agencies and providers. | Service composition, dependencies, governed referrals, event and status exchange, bounded coordination state, clear ownership and exception management. |
| ANTICIPATE | Receive a timely offer or notification of a potentially relevant service based on an authorised event or change in circumstances. | Lawful purpose, authoritative event triggers, transparency, proportionate information use, customer choice, false-positive controls and appropriate safeguards. |


### 17.1.1 Applying customer-facing patterns

These patterns are complementary rather than mutually exclusive.

For example, a person approaching retirement may initially **DISCOVER** relevant services, **ENQUIRE** about eligibility and then move to **PERSONALISED ENQUIRY** using information about their circumstances.

If they decide to apply, the journey may use **APPLY USING VERIFIED EVIDENCE** or **APPLY USING AUTHORISED ACCESS**, depending on the information required, its currency and the available evidence mechanisms.

Where the outcome involves several organisations, **COORDINATE** may support dependencies, progress and follow-through.

**ANTICIPATE** provides an alternative way to initiate a journey, where an authorised event creates an opportunity to offer relevant support.

The architecture does not require every journey to follow this sequence or use every pattern. Patterns should be selected and combined according to the customer outcome, service requirements, risk and available capabilities.

The distinction between guidance and formal decisions is particularly important. ENQUIRE and PERSONALISED ENQUIRY may help customers understand potential eligibility, but an authoritative calculation, assessment or determination must be performed by the accountable service.

Similarly, applying for a service does not transfer decision-making authority to the channel, AI agent or coordination capability facilitating the interaction.

## 17.2 Supporting interaction patterns

Customer-facing patterns depend on consistent interactions between independently accountable services. Section 14 establishes four logical interaction classes: DISCOVER, READ / QUERY, ACT / TRANSACT and NOTIFY / EVENT.

The supporting patterns below apply those interaction classes to reusable service behaviours.

| **Interaction pattern** | **Purpose** | **Key architecture requirements** |
| :--- | :--- | :--- |
| DISCOVER | Identify available authoritative services, capabilities, requirements and supported operations. | Governed service descriptions, accountable ownership, semantic definitions, service contracts, versions and discoverable endpoints. |
| READ / QUERY | Obtain authorised information, evidence or an existing authoritative result without initiating a new business operation. | Verified authority and purpose, policy enforcement, minimum disclosure, information currency, provenance and audit. |
| ACT / TRANSACT | Request an accountable service to perform an authorised business operation, such as submitting an application or undertaking an assessment. | Explicit authority, business validation, transactional integrity, duplicate prevention, acknowledgement, authoritative outcomes and recovery. |
| NOTIFY / EVENT | Communicate a material change, service status or outcome to authorised participants. | Authoritative event source, common status semantics, permitted recipients, correlation, acknowledgement, retry, reconciliation and escalation. |


### 17.2.1 How the interaction patterns work together

The supporting patterns establish a consistent way for services to participate in the wider government ecosystem.

For example, an authorised application process may:

- **DISCOVER** an agency capability and its evidence requirements.

- **READ / QUERY** a permitted fact or existing determination from an authoritative source.

- **ACT / TRANSACT** to request an assessment or submit an application.

- **NOTIFY / EVENT** to communicate acknowledgement, progress, decisions or completion.

These interactions may occur synchronously, asynchronously or through event-driven exchanges, depending on the service requirements.

They do not need to pass through a single central integration platform. Agencies may interact directly, through shared Digital Public Infrastructure (DPI) capabilities or through an authorised coordinator, provided the applicable contracts and controls are satisfied.

The distinction between READ and ACT is fundamental. Retrieving an existing result is different from requesting a new assessment or changing an authoritative record. Each interaction requires the appropriate authority and controls, with additional transactional safeguards for business actions.

> **DIRECTION**: Supporting interaction patterns must preserve the authority, meaning and operational responsibilities of participating services. Common contracts define how services interact; they do not transfer accountability for the underlying business operation or outcome.


## 17.3 Standard pattern template

Each reference pattern should be developed using a consistent architecture template. The template provides a common basis for designing, implementing, testing and reusing patterns across government.

| **Pattern element** | **Required description** |
| :--- | :--- |
| Purpose and outcome | The customer or service outcome the pattern supports and the circumstances in which it applies. |
| Participants and responsibilities | The channels, agencies, providers, intermediaries and shared capabilities involved, including accountable owners. |
| Trigger and prerequisites | What initiates the interaction and what conditions must be satisfied before it proceeds. |
| Trust and authority | Required identity, relationships, authority, purpose, assurance and approval conditions. |
| Information and evidence | Authoritative sources, required evidence, semantic meaning, provenance, currency and minimum-disclosure requirements. |
| Service interactions | Applicable DISCOVER, READ / QUERY, ACT / TRANSACT and NOTIFY / EVENT interactions, including their sequence and dependencies. |
| Decisions and accountability | Which participant performs authoritative calculations, decisions and protected actions, and who retains the resulting records. |
| State and persistence | What interaction or coordination state is required, where it is held, who owns it and how its lifecycle is managed. |
| Operational behaviour | Expected responses, acknowledgements, status, errors, retries, duplicate handling, recovery and support arrangements. |
| Customer protection | Accessibility, assisted pathways, transparency, explanation, escalation, correction, review and redress. |
| Conformance and assurance | Applicable DGTS architecture decisions, standards, service contracts, quality requirements and testable conformance evidence. |


- Patterns should be documented at a logical level, with sufficient detail to support consistent implementation without prescribing particular products, technologies or hosting arrangements.

- Over time, priority patterns should be supported by reusable implementation assets, including:

- Machine-understandable service and interaction contracts.

- Reference architectures and example interaction sequences.

- Common semantic, trust and evidence profiles.

- Reusable adapters and implementation components.

- Automated contract and conformance tests.

- Operational and exception-handling guidance.

- These assets should be developed and validated progressively through practical cross-agency implementations.

## 17.4 Applying the patterns in practice

- Agencies and delivery teams should use the reference patterns when designing new services, modernising existing capabilities or enabling participation in cross-government journeys.

- For each priority service, teams should:

- Identify the customer outcome and relevant customer-facing patterns.

- Determine the supporting interactions required between participants.

- Establish authoritative service ownership, decision rights and information responsibilities.

- Apply the relevant trust, information, interoperability and coordination requirements.

- Reuse existing DGTS profiles, contracts and implementation assets where available.

- Identify gaps, variations or exceptions requiring further design or governance.

- Demonstrate conformance through practical implementation and testing.

- The reference patterns will mature as implementation evidence becomes available. Initial development should prioritise patterns that support high-value customer journeys and can be reused across multiple agencies.

The worked customer journeys in Section 19 illustrate how these patterns can be combined to deliver progressively more complex services while preserving the federated responsibilities established by the target architecture.
