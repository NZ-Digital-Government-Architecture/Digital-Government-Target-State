# 15. Joined-up coordination and compound services

## 15.1 Coordinating services around customer outcomes

Joined-up services require more than interoperability. They also require coordination when customer outcomes depend on multiple organisations.

Consider an older person who needs medical assessment, income assistance, home modifications and community support. Each service has its own eligibility requirements, decisions, delivery arrangements and accountable organisation.

Without coordination, the customer or frontline provider must manage referrals, dependencies, progress and exceptions across those organisations.

The DGTS enables these services to be composed around a shared customer outcome while preserving their individual responsibilities.

**Service composition** identifies relevant services, requirements and dependencies.

**Service coordination** manages the interactions needed to progress them, including referrals, status, outstanding actions, exceptions and follow-through.

The appropriate coordination model depends on journey complexity and customer needs. Simple journeys may require only effective hand-offs or shared status. More complex situations may justify active coordination or sustained case management.

Coordination must have explicit ownership and operational responsibilities. It must also preserve the distinction between cross-service coordination information and authoritative agency records.

The architecture therefore supports orchestration, participant-to-participant choreography and hybrid approaches without mandating a universal central coordinator.

> **DIRECTION**: The DGTS enables services to be composed and coordinated around customer outcomes without transferring authority for domain rules, formal decisions, service fulfilment or operational records away from accountable agencies and providers. Coordination must be proportionate to the customer's needs, service complexity, dependencies and risk. It must not require every interaction to pass through a central orchestrator or create an unnecessary central customer record.


## 15.2 Service composition and coordination

Service composition and coordination are related but distinct architectural responsibilities.

**Service composition** determines which services may contribute to a customer outcome, how they relate to one another and what prerequisites or dependencies apply.

**Service coordination** manages the interactions required to progress those services, including sequencing, referrals, status, exceptions and follow-through.

The DGTS supports both predefined and dynamically assembled combinations of services. For example, a life-event service may provide a predefined set of relevant government services. An AI-assisted channel or authorised coordinator may then identify additional services based on the customer's circumstances.

However, identifying a relevant service does not establish eligibility or authority to invoke it. Each participating service retains its own requirements, decision rights and accountability.

Effective composition depends on the governed service catalogue and interoperability contracts described in Section 14. These must make available:

- Service purpose, outcomes and accountable providers.

- Eligibility conditions and authoritative rules.

- Required evidence, assurance and permitted alternatives.

- Available operations and interaction conditions.

- Dependencies, triggering events and lifecycle states.

- Referral, status, exception and escalation mechanisms.

The architecture should support the incremental development of service compositions around priority customer journeys and life events, rather than attempting to define every possible combination of government services in advance.

### 15.2.1 Coordination patterns

The DGTS supports four complementary approaches to coordinating services.

| **Pattern** | **Description** | **Appropriate use** | **Principal trade-off** |
| :--- | :--- | :--- | :--- |
| Customer-led composition | Customers or authorised representatives discover and progress related services, supported by common information and effective hand-offs. | Simple, short or loosely connected journeys. | Minimal coordination infrastructure, but greater responsibility remains with the customer. |
| Participant choreography | Agencies and providers coordinate directly through governed service contracts, events and status exchanges. | Services with clear responsibilities and limited cross-service dependencies. | Preserves autonomy and avoids central bottlenecks, but requires dependable interoperability and exception handling. |
| Explicit coordination or orchestration | An identified coordinator manages dependencies, progress, exceptions and next actions across participating services. | Long-running, interdependent or higher-support journeys. | Improves continuity but introduces coordination ownership, state, support and resilience obligations. |
| Hybrid coordination | A coordinator manages selected milestones or dependencies while agencies and providers continue to interact directly. | Journeys requiring some central visibility or intervention without central control of every interaction. | Balances coordination and autonomy, but requires clear responsibility boundaries. |


These patterns are not mutually exclusive. A single customer journey may begin with customer-led discovery, progress through direct agency interactions and introduce explicit coordination when dependencies or support needs increase.

The appropriate pattern must be selected according to the customer outcome and operational requirements, rather than the availability of a particular platform or technology.

> **DIRECTION**: The DGTS supports orchestration, participant-to-participant choreography and hybrid coordination. No single interaction model is mandated across government.


## 15.3 Proportionate coordination

Not every joined-up service requires persistent coordination or case management.

A simple interaction may need only an effective hand-off between agencies. A more complex journey may require visibility of several applications, dependencies and outstanding actions. Some customers may need ongoing support from a named coordinator.

The architecture therefore distinguishes three levels of coordination.

### 15.3.1 Coordination tiers

| **Tier** | **Capability** | **Illustrative state** | **Appropriate use** |
| :--- | :--- | :--- | :--- |
| 1. Joined-up status | Provides a coherent view of progress across separately managed services. | Service references, participating organisations, milestones, current status and next actions. | Customers need visibility of related services but do not require active cross-agency management. |
| 2. Lightweight coordination | Manages dependencies, referrals, outstanding actions and exceptions across services. | Status, dependencies, due dates, acknowledgements, exceptions, escalation and coordination ownership. | Services require active follow-through to achieve a shared outcome. |
| 3. Cross-agency case management | Provides sustained coordination of complex needs, including human support and management of a shared plan. | Coordinated plans, tasks, assessments, responsibilities, review points and support activities. | Complex or vulnerable circumstances justify a named coordinator and a fuller operating model. |


These tiers describe increasing coordination responsibilities, not mandatory stages through which every customer must progress. The architecture should use the least extensive coordination model capable of reliably meeting the customer's needs.

Moving to a higher tier must be justified by factors such as:

- The number and complexity of service dependencies.

- The duration of the customer journey.

- The consequences of missed, delayed or inconsistent actions.

- The customer's need for assistance or ongoing support.

- The extent of cross-organisational intervention required.

- The cost, operational obligations and risks of additional coordination.

A joined-up status view must not be presented as full case management if no organisation is responsible for resolving cross-service problems. Similarly, establishing a coordination capability does not automatically justify centralising detailed assessments, professional notes or agency case records.

> **DIRECTION**: Coordination capability and persistent state should increase only where the customer outcome, service dependencies, risk or support needs justify the additional complexity and operational obligations.


## 15.4 Coordination responsibilities and accountability

Joined-up services require explicit responsibilities across the organisations involved. The architecture distinguishes four complementary roles.

| **Role** | **Primary responsibility** |
| :--- | :--- |
| Accountable agency or service owner | Applies authoritative rules, makes formal decisions, fulfils or commissions services, maintains operational records and provides review and redress. |
| Authorised service provider | Performs an assigned service or professional role, supplies relevant evidence and reports delivery progress and outcomes. |
| Journey coordinator | Where assigned, manages cross-service dependencies, progress, exceptions, communications and escalation. |
| DPI and shared capability operator | Provides reusable trust, discovery, information exchange, event, status, correlation and interoperability mechanisms. |


An organisation may perform more than one role. However, its responsibilities and authority must remain explicit.

For example, a lead agency may coordinate a compound service while other agencies retain responsibility for their individual eligibility decisions and service delivery.

Alternatively, an all-of-government channel may provide customer-facing status without assuming responsibility for managing the underlying services.

### 15.4.1 Frontline providers as participants

Frontline and community-based providers are important participants in joined-up service delivery. A GP, social worker, community organisation or other trusted professional may identify a customer's needs before the customer approaches a government agency.

These interactions create opportunities to:

- Identify potentially relevant services across organisations.

- Explain available support and evidence requirements.

- Capture reusable evidence with appropriate authority.

- Initiate structured referrals.

- Receive acknowledgement and progress information.

- Identify delays, gaps or unmet needs.

- Support customers who cannot independently navigate digital services.

The DGTS should therefore support provider-facing service discovery, guidance, referrals and status mechanisms. Participation requirements must reflect the different capabilities of providers. Some may integrate directly through governed interfaces, while others may require managed services, lightweight portals or assisted arrangements.

Providers remain accountable for their assigned professional or contractual responsibilities. Participation in a coordinated journey does not automatically expand their authority to access information or make decisions.

## 15.5 Coordination state and information boundaries

Long-running compound services require some persistent information to maintain continuity. Without this, the system cannot reliably determine which services are involved, what has been completed, what remains outstanding or who must act next.

However, maintaining coordination state must not result in the unnecessary centralisation of operational customer information.

The architecture distinguishes three forms of state.

| **State category** | **Purpose** | **Architecture expectation** |
| :--- | :--- | :--- |
| Agency or provider operational state | Records assessments, evidence, decisions, case history and service delivery. | Remains with the accountable agency or authorised provider. |
| Cross-service coordination state | Tracks participating services, dependencies, progress, exceptions and next actions. | Held by an explicitly accountable coordinator or service owner, with scope and retention proportionate to the journey. |
| DPI interaction state | Supports reliable exchange, correlation, acknowledgements, retries and audit. | Limited to the bounded information required for the DPI capability's defined role, consistent with Section 10. |


Cross-service coordination state may include:

- A bounded journey or coordination reference.

- Participating services and accountable organisations.

- References to relevant service transactions.

- Dependencies and required next actions.

- Authoritative status and milestone information.

- Exceptions, escalation and review triggers.

- Relevant authority or evidence-status references.

It should not routinely duplicate detailed case histories, clinical notes, assessment evidence or other operational records.

Where customer-specific coordination information is retained, the architecture must establish:

- **Purpose:** Why the state is required and which customer outcome it supports.

- **Accountability:** Which organisation owns and operates the coordination capability.

- **Information scope:** What information is necessary and what remains at source.

- **Authority:** Who may access, update or act upon the state, and for what purpose.

- **Lifecycle:** How information is created, updated, corrected, retained and disposed of.

- **Continuity:** How the journey can be recovered following failures, interruptions or changes in provider.

- **Customer protection:** How customers obtain explanations, assistance, correction, review and redress.

Correlation mechanisms must avoid unnecessary exposure of agency identifiers, uncontrolled linkage between records or the creation of a de facto cross-government customer identifier.

### 15.5.1 Placement of coordination state

The precise placement of customer-specific coordination state remains an open architecture decision.

Potential arrangements include:

- **Lead-agency coordination:** A designated agency maintains the coordination record.

- **Channel-associated coordination:** An all-of-government or other authorised channel operates a separately governed coordination capability.

- **Distributed coordination:** Participants maintain their own state and exchange governed events and status.

- **Hybrid coordination:** A bounded shared coordination record complements authoritative agency and provider records.

Selection should follow the capability-placement criteria in Section 9, including accountability, service requirements, information sensitivity, resilience, whole-of-system economics and sustainable operation.

> **OPEN**: The appropriate placement, scope and operating model for customer-specific cross-agency coordination state require further design and validation. The architecture does not assume that this capability belongs within DPI or that one placement model will suit every compound service.


## 15.6 Events, referrals and service continuity

Joined-up coordination depends on participating organisations communicating meaningful progress and outcomes. This is particularly important for long-running services where activities may occur asynchronously, involve professional judgement or depend on external providers.

The DGTS requires common event and status contracts to support these interactions. For example, a referral may progress through:

**Submitted → Received → Accepted → Scheduled → Delivered → Completed**

Alternative states may include declined, delayed, cancelled, awaiting evidence or escalated. These events must be meaningful to the receiving organisation and sufficiently consistent to support cross-service coordination.

### 15.6.1 Closed-loop referrals

A referral should not be considered complete merely because it has been sent. Where the customer outcome depends on subsequent action, the architecture should support:

- Acknowledgement that the referral was received.

- Acceptance, rejection or redirection.

- Visibility of scheduling, waiting or delivery status.

- Notification of completion or non-completion.

- Escalation when expected actions do not occur.

- Reconciliation where events are missing, duplicated or inconsistent.

For provider-delivered services, status would normally originate from the provider responsible for delivery and be made available to the commissioning agency. Relevant status may then be shared with an authorised coordinator or customer channel.

The precise exchange arrangement may vary, but accountability for reporting and acting on material events must remain clear.

### 15.6.2 Managing dependencies and exceptions

Compound services may involve dependencies that cannot be completed through a single synchronous transaction. For example, one service may require professional evidence before an agency can make an eligibility decision. Another service may depend on that decision before equipment or support can be provided.

The architecture must support:

- Explicit service dependencies and prerequisites.

- Asynchronous processing and resumable journeys.

- Acknowledgement and durable references where required.

- Timeouts, retries and duplicate prevention.

- Reconciliation of uncertain or inconsistent outcomes.

- Exception handling and human intervention.

- Customer-visible progress and next steps.

- Named operational ownership for unresolved issues.

A coordination capability must not assume that every participating organisation can be controlled through a single workflow or transaction. Instead, it must operate through the governed service contracts and operational behaviours defined in Section 14.

## 15.7 Illustrative example: coordinated support to remain living at home

Consider an older person requiring medical assessment, income assistance, home modifications and community support following a deterioration in mobility.

The services are delivered by different agencies and providers, each retaining responsibility for its own eligibility decisions, professional judgements and operational records.

A joined-up service could provide:

- **Service discovery:** Identifying relevant support, eligibility requirements and dependencies.

- **Governed referrals:** Initiating services through authorised interfaces and receiving acknowledgements.

- **Shared progress visibility:** Using authoritative events and status updates to show what has been accepted, delayed or completed.

- **Proportionate coordination:** Managing outstanding actions and exceptions through an explicitly accountable coordinator where required.

- **Bounded information:** Retaining only the coordination information necessary for continuity, while detailed records remain with the responsible organisations.

The example demonstrates that joined-up delivery requires shared understanding and operational coordination, not central ownership of every participating service. Section 18 provides the complete illustrative customer journey.

## 15.8 Architecture implications and further development

The architecture establishes a clear direction for joined-up coordination, while recognising that the placement and operating model for more extensive compound-service capabilities remain unresolved.

The immediate priority is to develop reusable coordination patterns that can be demonstrated through practical cross-agency service journeys.

| **Priority** | **Further architecture work** |
| :--- | :--- |
| Coordination pattern selection | Define criteria for customer-led composition, choreography, explicit orchestration and hybrid coordination. |
| Coordination tiers | Establish requirements and qualifying conditions for status visibility, lightweight coordination and cross-agency case management. |
| Coordination state | Define a bounded state model, permitted information, ownership, placement, retention and recovery requirements. |
| Service composition | Develop reusable compound-service definitions, dependency models and life-event catalogue patterns. |
| Events and referrals | Establish common referral, lifecycle, status, acknowledgement, exception and escalation contracts. |
| Provider participation | Define provider-facing discovery, referral, evidence and status profiles, including lightweight participation options. |
| Operating responsibilities | Clarify journey ownership, customer support, cross-organisational incident management, review and redress. |
| Practical validation | Test a bounded multi-agency journey involving agencies and providers, including delays, partial failures and changes in circumstances. |


Initial implementation should focus on a sufficiently complex but manageable customer journey that demonstrates the value of coordination while testing the most consequential architectural uncertainties.

This should include:

- At least two independently accountable services.

- A meaningful service dependency.

- An authorised referral or hand-off.

- Asynchronous progress and status reporting.

- An exception requiring intervention.

- Customer-visible progress.

- Demonstrable separation of coordination state from authoritative operational records.

The resulting implementation should produce reusable service contracts, event profiles, coordination patterns, conformance tests and operating-model evidence.
