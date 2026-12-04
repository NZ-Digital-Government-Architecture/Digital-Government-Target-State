# 13. Service interoperability and the DPI-agency seam

## 13.1 Making federation operational

A federated government cannot operate effectively through technical connectivity alone. Independently accountable services must be able to discover one another, understand what each service provides, establish permitted interactions and rely on consistent operational behaviour.

The DPI–agency seam establishes the common contracts and controls that make this possible.

It brings together four complementary concerns:

- **Discovery and semantics:** What capabilities exist, what they mean and how they can be used.

- **Trust and authority:** Who may invoke a capability, for what purpose and under which conditions.

- **Service interaction:** How information is obtained, business actions are requested and events are exchanged.

- **Operational assurance:** How participants manage availability, status, errors, recovery, versioning and support.

These requirements apply whether services interact directly, through shared infrastructure or through an authorised coordinator.

The architecture therefore standardises the externally observable behaviour of government services, allowing participants to rely on one another without knowing their internal systems.

The following sections define the interaction classes and service contracts through which this interoperability is achieved.

> **ACCEPTED**: The DPI–agency seam is a governed architectural boundary, not simply a technical integration gateway. It establishes the common contracts, controls and operational behaviours through which authoritative agency capabilities participate in the wider government ecosystem.


## 13.2 The logical interoperability boundary

The DPI–agency seam connects independently operated authoritative services with the wider digital government ecosystem. It comprises three complementary elements:

- **Authoritative agency capabilities:** Information services and business services that provide defined domain results or operations.

- **Governed service boundary:** The externally accessible contracts and controls through which approved participants interact with those capabilities.

- **Reusable interoperability mechanisms:** Common trust, discovery, semantic, policy, exchange, event and assurance capabilities that support consistent participation.

The boundary is logical rather than a prescribed technology or network topology. It may be implemented through agency, sector, shared or managed components, provided that required contracts and controls are satisfied.

The architecture standardises how authoritative capabilities are consumed, without prescribing how they are implemented internally. Section 11 defines agency responsibilities and participation requirements.

![Architecture diagram](./images/dgts-section-13-image-02.png)

Logical agency-to-DPI seam. Multiple channels consume governed agency information and business capabilities, supported by reusable DPI mechanisms. Agencies retain authority for rules, decisions, execution and records. The view shows logical responsibilities, not prescribed products, hosting arrangements or mandatory central routing.

Agency authority determines what a service can legitimately do; interoperability determines how other participants can safely use that capability. Common contracts establish the service's purpose, prerequisites, permitted interactions, results and operational behaviour. They do not transfer accountability for the underlying service to the infrastructure or participants facilitating the interaction.

## 13.3 Outcome-oriented service capabilities

Service interoperability depends on exposing business capabilities rather than internal application structures.

A conforming service should describe what it authoritatively provides or performs, including its purpose, required evidence, permitted operations and resulting outcomes. Examples include verifying an income threshold, assessing eligibility, submitting an application, recording a change of circumstance or obtaining service status.

These capabilities should remain stable as internal systems evolve. This reduces coupling, enables reuse across channels and allows independently operated participants to interact without understanding one another's internal technology.

The service contract describes the business outcome and externally observable behaviour, not the internal implementation. This approach provides several benefits.

- **Preserves accountability.** The agency remains responsible for applying its authoritative rules and producing the result.

- **Reduces coupling.** Consumers depend on a stable business contract rather than internal application structures.

- **Improves reuse.** The same capability can support different channels and customer journeys.

- **Supports modernisation.** Agencies can change underlying platforms while maintaining externally compatible services.

- **Enables safer automation.** AI agents and orchestration services can discover and invoke bounded capabilities without unrestricted access to internal systems.

A conforming authoritative capability may be reused across agency, all-of-government, assisted and approved external channels without requiring separate implementations of its underlying business logic.

## 13.4 Four classes of service interaction

The governed agency service boundary supports four complementary classes of interaction. These describe the business purpose of an interaction, not the technology used to implement it.

| **Interaction** | **Purpose** | **Illustrative examples** |
| :--- | :--- | :--- |
| DISCOVER | Find and understand available services, capabilities and requirements. | Discover eligibility requirements, accepted evidence, service outcomes and supported operations. |
| READ / QUERY | Obtain authorised information, evidence or an existing authoritative result. | Verify a credential, retrieve a permitted attribute, obtain an existing determination. |
| ACT / TRANSACT | Request an accountable service to perform an authorised business operation. | Submit an application, undertake an assessment, update a record, initiate a transaction. |
| NOTIFY / EVENT | Communicate a material change, progress state or outcome to authorised participants. | Application received, decision made, referral accepted, service completed, change of circumstance. |


A service exposes only the interaction classes appropriate to its role.

For example, an authoritative information service may support discovery and read operations, while a transactional service may additionally support business actions and lifecycle events.

### 13.4.1 Reading information versus invoking an action

The distinction between READ and ACT is particularly important.

A READ interaction obtains information or an existing result without requesting a new business operation that changes authoritative state.

An ACT interaction requests the accountable service to perform a business operation. This may include creating or changing records, submitting an application or undertaking a new authoritative assessment.

The distinction depends on the business effect, not whether the interaction uses an API, message, event or agent protocol.

For example:

- **READ:** Retrieve an existing eligibility determination.

- **ACT:** Request a new eligibility assessment using current evidence and applicable rules.

Both require appropriate authority and controls. ACT interactions also require explicit handling of validation, transactional integrity, acknowledgement, duplicate prevention, recovery and resulting operational records.

Permission to obtain information does not confer permission to perform a business action.

### 13.4.2 Events and service status

Events enable participants to communicate relevant changes without requiring continuous polling or centralised control of every interaction. They are particularly important for long-running services where activities may complete asynchronously.

For example, a referral may progress through:

**Submitted → Received → Accepted → Scheduled → Delivered → Completed**

Exceptions may include rejection, cancellation, delay, additional evidence requirements or escalation.

The architecture requires event and status contracts to establish:

- The authoritative event source.

- The meaning of the event or status.

- The relevant service or transaction reference.

- The event time and applicable version.

- Permitted recipients and disclosure conditions.

- Acknowledgement and delivery expectations.

- Duplicate handling, retry and reconciliation.

- Responsibility for subsequent action or escalation.

Events communicate authoritative changes and outcomes. They do not automatically transfer ownership of the underlying service or its operational records.

## 13.5 Common contracts make interoperability dependable

Technical connectivity alone does not establish interoperability. Two systems may successfully exchange messages while disagreeing about their meaning, authority, evidence requirements or operational behaviour.

The DGTS therefore establishes common service contracts that define what participating organisations can reliably expect from one another. These contracts extend beyond API specifications. They describe the business capability, its meaning, prerequisites, permitted interactions and operational obligations.

### 13.5.1 Service contract model

The target architecture identifies seven complementary contract families.

| **Contract family** | **What it establishes** |
| :--- | :--- |
| Discovery | Service purpose, accountable provider, outcomes, supported interactions, versions and endpoints. |
| Semantic | Authoritative meaning, relevant concepts, domain mappings, provenance and compatibility. |
| Trust and authority | Participant identity, relationship, purpose, authority, assurance, permitted scope and revocation. |
| Evidence and information | Required facts or proofs, accepted evidence, freshness, assurance, minimum disclosure and permitted alternatives. |
| Service invocation | Supported operations, inputs, validation, business effects, outputs, reasons and transaction behaviour. |
| Events and status | Lifecycle states, event meaning, correlation, acknowledgement, completion, exceptions and recovery. |
| Conformance and operations | Security, privacy, availability, capacity, resilience, versioning, support, audit and testable compliance. |


These contract families are complementary and may be represented through one or more technical specifications. They do not imply that every service requires seven separate documents or interfaces. A priority service should publish or reference the contract information necessary for its intended consumers and interactions.

### 13.5.2 Machine-understandable service descriptions

To support automated discovery and composition, service descriptions must be understandable by both people and conforming systems.

For each relevant capability, the description should identify:

- **What the service does:** Its purpose, outcome and accountable provider.

- **When it applies:** Relevant eligibility, conditions, prerequisites and triggering circumstances.

- **What evidence it requires:** Accepted information, credentials, proofs and assurance requirements.

- **How it can be invoked:** Supported operations, interfaces, authority and approval requirements.

- **What it returns:** Authoritative results, reasons, status and events.

- **How it behaves:** Availability, latency, freshness, errors, exceptions and recovery.

- **How it evolves:** Versions, compatibility, changes and deprecation arrangements.

These descriptions provide the foundation for a governed service catalogue. The catalogue enables participants to discover capabilities without requiring detailed knowledge of the systems implementing them.

A service catalogue must describe usable business capabilities, not simply list agencies, applications or API endpoints. This is particularly important for AI-enabled service composition, where automated actors need to understand what a service can legitimately do and the conditions under which it may be used.

### 13.5.3 Evidence and invocation conditions

Published service requirements constrain how a capability may be used. For example, a service may accept a verified credential as evidence of an address, but only where:

- The issuer is recognised.

- The credential has the required assurance.

- The relevant address meaning is satisfied.

- The evidence is sufficiently current.

- The credential is bound to the correct person and purpose.

An orchestration service or AI agent may identify these requirements and help the customer satisfy them. It must not assume that a credential is universally acceptable or independently relax the receiving agency's requirements.

Likewise, possession of valid evidence does not automatically authorise a protected operation.

The trust and authority mechanisms described in Section 12 establish whether the interaction is permitted, while the information architecture in Section 13 governs the meaning, provenance and appropriate disclosure of evidence. The service contract brings these requirements together into a dependable, invokable capability.

## 13.6 Operational interoperability across organisational boundaries

A service is not meaningfully interoperable merely because another participant can successfully invoke its interface. It must also behave dependably under realistic operating conditions.

This becomes particularly important when a customer journey spans multiple agencies, providers and channels. The DGTS therefore requires participating services to establish common expectations for:

| **Operational concern** | **Target-state expectation** |
| :--- | :--- |
| Availability and capacity | Services can support agreed demand, including approved cross-channel and automated interactions. |
| Timeliness and freshness | Consumers understand expected response times and the currency of information or results. |
| Acknowledgement | Requesters can determine whether an operation was received, accepted or rejected. |
| Asynchronous processing | Long-running operations provide meaningful status and completion mechanisms. |
| Duplicate handling | Repeated requests do not unintentionally create duplicate transactions or outcomes. |
| Failure and recovery | Timeouts, retries, partial failures and reconciliation have defined behaviour. |
| Versioning and compatibility | Changes are managed without unnecessarily disrupting dependent participants. |
| Observability and audit | Interactions can be traced and diagnosed across organisational boundaries. |
| Support and escalation | Failures have identifiable owners, support pathways and recovery responsibilities. |
| Resilience | Services have appropriate continuity, degradation and recovery arrangements. |


### 13.6.1 Timely outcomes do not always require real-time integration

The architecture distinguishes the customer's need for timely service from the technical method used to deliver it. Some interactions require immediate responses. Others depend on batch processing, professional approval, external providers or long-running agency workflows.

The DGTS therefore supports:

- Synchronous request and response.

- Asynchronous requests with subsequent status or completion.

- Event-driven interaction.

- Scheduled or batch exchange where appropriate.

- Hybrid approaches.

The appropriate pattern depends on business urgency, information currency, service-level requirements, operational constraints and cost. The requirement is dependable service behaviour that meets the customer outcome, not universal real-time integration.

### 13.6.2 Managing failures across agencies

Cross-agency services must account for situations where an interaction is delayed, partially completed or fails. For example, an application may be successfully submitted to one agency while a required evidence request to another agency remains incomplete.

The architecture must support:

- Clear acknowledgement of accepted requests.

- Persistent references where required to resume an interaction.

- Safe retries and duplicate prevention.

- Meaningful status and reason codes.

- Defined timeouts and escalation thresholds.

- Reconciliation of uncertain or inconsistent outcomes.

- Appropriate customer notification and support.

Where a transaction spans independently accountable services, the architecture must not assume that a single database transaction can control all participants. Instead, the relevant service contracts must define how progress, completion, failure and recovery are managed.

Customers should not be left to diagnose or resolve failures between government organisations themselves.

## 13.7 Interoperability assurance and further development

Interoperability must be demonstrated through observable and testable service behaviour.

Conformance should cover applicable service descriptions, semantic and evidence contracts, trust controls, interaction behaviour, operational requirements and failure recovery. Assurance must be proportionate to the service's risk and role.

Common profiles, automated tests, reference implementations and managed exceptions should enable agencies to demonstrate compliance without requiring identical technologies.

The following architecture assets require further development.

| **Priority** | **Further architecture work** |
| :--- | :--- |
| Governed service boundary | Define a vendor-neutral reference model for exposing and protecting authoritative agency capabilities. |
| Service catalogue and discovery | Establish common machine-understandable service descriptions, ownership, lifecycle and publication requirements. |
| Service contract profiles | Define reusable discovery, semantic, evidence, invocation and operational contracts. |
| Event and status interoperability | Establish common lifecycle states, event schemas, correlation, acknowledgement, retry and reconciliation expectations. |
| Operational interoperability | Define service-level, failure, recovery, incident and cross-organisational support requirements. |
| Agency participation | Develop reusable adapters, reference implementations and managed participation options. |
| Conformance and assurance | Establish executable contract tests, negative-path tests and proportionate certification or assurance arrangements. |


These profiles should be developed through practical, high-value cross-agency service scenarios rather than attempting to define every possible interaction in advance.

Initial implementations should test the same authoritative capability across more than one channel or consumer, demonstrating that the service contract can be reused without bespoke integration.
