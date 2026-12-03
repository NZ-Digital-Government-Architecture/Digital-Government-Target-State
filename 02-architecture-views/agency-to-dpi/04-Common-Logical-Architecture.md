
## 4 Common logical architecture

This section gives the common logical architecture an authoritative home, separating it from individual use-case narratives and product-specific realisation.  It defines purpose and authority, the access information model, component responsibilities and context assembly, authorisation interoperability, correlation, service contracts and the agency-managed Data Edge.  Agency business execution remains behind the trusted boundary; section 3.4 illustrates its invocation lifecycle, and section 3.1 illustrates knowledge publication and deterministic rule execution.

### 4.1 Purpose, scope and governing principles

Purpose- and authority-bound access (the access model) governs not only who can access agency information, but why they are accessing it and what information they may receive for a given purpose under what authority.  At the agency-to-DPI seam, it enables an agency to make information available for an authorised customer journey without granting the requesting service unrestricted access to the customer’s records.

Each request must establish a trusted connection between the authenticated caller/client, the permitted business purpose, the authority relied upon, the customer concerned, and the specific information and operation requested.  A caller simply declaring a purpose is not sufficient.  The authority must also be validated and cover the requested access.  The architecture still must determine:

- Which client may assert a particular purpose.
- Whether that purpose is valid for the requested operation.
- Whether the purpose is bound to a particular transaction or case.
- Which trusted sources establish the appliable legal basis and, where required, consent or delegated authority, and how their scope and validity are verified.
- What obligations must be enforced following a Permit decision.

Purpose explains why the access is sought and authority establishes whether the requester is entitled to undertake it.

Purpose- and authority-bound access follows a common lifecycle.  The client prepares the context needed to substantiate its request, using shared services from the DPI where appropriate.  The receiving enforcement point validates that context and asks the PDP to evaluate the actual operation against current authority and applicable policy.  A permitted operation proceeds only within the approved scope and with mandatory obligations enforced.  The resulting disclosure or action is recorded for audit.  Where processing or delivery occurs later, authority is checked again at the relevant execution or disclosure point.

![Purpose and Authority Bound Access Lifecycle](images/purpose-and-authority-bound-access.png)

### 4.2 Access information model

The components of the architecture supporting this access model will pass and work with contextual information associated with a request to ensure all requirement for purpose- and authority-bound access are met.  The key business objects involved in the access model are shown in the following diagram and table.  A more detailed view of the relationships at play is captured in the Appendix.

![Authorisation Request Information Model](images/authorisation-request-information-model.png)

| Object | What it represents | Main relationships |
| --- | --- | --- |
| **Authorisation Request** | The specific request for a policy decision on whether an actor may perform an action on a resource in the given context. Distinct from the business request itself | Binds the **Actor**, **Capacity**, **Client**, **Purpose** and **Authority** to the requested **Action** and **Resource**, with relevant **Customer**, **Case** and **Evidence** references. Is evaluated under **Policy** to produce a **Decision** conveyed in a **Response** and linked to an **Audit record**. |
| **Actor** | The person or workload performing the activity | Uses an authorised **Client**, may act for a **Customer**, and has permission to work for a **Purpose**. |
| **Capacity** | The role in which the actor acts for this request, such as self, representative or agency officer | The **Actor** acts in a request-specific **Capacity**, which informs the authority and supporting **Evidence** that must be validated. |
| **Client** | The application or technical workload making the request | Operates for an **Agency/Organisation** and may assert particular **Purposes**. |
| **Agency / Organisation** | The organisation responsible for, or represented by, the client | Establishes the client’s organisational legitimacy. |
| **Customer** | The person whom the activity and information concern | Has a relationship with the **Actor**, is the subject of a **Case**, and is the person whom the **Resource** concerns. |
| **Service / Government function** | The recognised business service or function | Gives the **Purpose** its business meaning and identifies what the **Case** is for. |
| **Purpose** | The recognised reason for undertaking the activity | Constrains the **Action**, information category, data elements, source and recipient, subject to applicable authority and conditions. |
| **Authority** | The legal or administrative basis and applicable entitlement permitting the requested activity, including consent or delegation, where required. Its scope, validity and status must be established | Is relied upon by the **Authorisation Request** for the **Actor** acting in a particular **Capacity** through the **Client**. Must cover the **Purpose**, **Action**, **Resource** and relevant **Customer** or **Case**; is substantiated by trusted **Evidence** and assessed under **Policy**. It is not itself the resulting **Decision**. |
| **Transaction / Case** | The specific instance of business activity | Concerns a **Customer**, relates to a **Service**, and has a **State** that makes the requested access appropriate. |
| **Action** | The operation requested, such as read, update or submit | Must fit both the **Purpose** and the **Resource**. |
| **Resource** | The information or other target of the action | Concerns the correct **Customer** and has a **Classification** that affects permitted use. |
| **Evidence** | Supporting information whose issuer, subject, validity and status must be verified | Is referenced by the **Authorisation Request** to support claims, including the authority relied upon, and is assessed under the applicable **Policy**. |
| **Policy** | The authoritative version of the rules governing the access decision | Governs evaluation of the **Authorisation Request**, including its **Purpose**, authority, **Action**, **Resource** and **Evidence**, to produce a **Decision**. |
| **Decision** | The permit or deny outcome for the specific authorisation request | Applies to the **Authorisation Request**, is evaluated under a **Policy**, carries any applicable **Obligations**, and is captured in an **Audit record**. |
| **Response** | The authorisation result returned to the enforcement point, containing the decision and any applicable obligations or permitted-scope information; distinct from the agency data or business result returned to the caller | Corresponds to the **Authorisation Request**, conveys the **Decision** and applicable **Obligations** for enforcement, and is linked to the **Audit record**. |
| **Obligation** | A mandatory control or condition associated with the decision | Is carried by the **Decision** and enforced by the responsible components, for example to constrain disclosure, retention or onward use of the **Resource**. |
| **Audit record** | The trace of the access decision and any resulting disclosure or action | Links the **Authorisation Request** and **Decision** to the **Policy** version, evidence references, applicable **Obligations** and enforcement outcome. |

A significant architectural property of this model is that authorisation based on purpose and authority don’t only mean “may the client reach/access this resource?”  It can determine the shape that may cross the agency boundary.

### 4.3 Logical access architecture

#### 4.3.1 Component responsibilities and trust boundaries

The lifecycle shown above separates preparation of the request from the decision to permit it and enforcement of that decision.  Shared DPI services help clients construct verifiable context, while the receiving agency’s enforcement boundary remains responsible for ensuring that the actual operation is permitted under current authority.  Each component has a defined responsibility and role and must not treat another component’s output as evidence of more than it establishes.

| Component | Primary responsibility | Important boundary |
| --- | --- | --- |
| **Client** | Express business intent and supply the required context and evidence references. | Declaring a purpose does not establish entitlement. |
| **Authorisation Context Assembly Service** | Assemble context and resolve supporting information through trusted sources. | An integrity-protected context is not an unconditional access permit. |
| **Context Mapping Service** | Resolve permitted destination-specific customer and case identifiers or references. | Identifier mapping does not confer access rights. |
| **Authority and evidence sources** | Maintain or substantiate consent, delegation, entitlements and other relevant facts. | Authentic evidence may be expired, revoked or outside the requested scope. |
| **Policy Enforcement Point (PEP)** | Bind verified context to the actual request and enforce the decision and mandatory obligations. | A request must not proceed if required controls cannot be enforced. |
| **Policy Decision Point (PDP)** | Evaluate the specific operation against policy, verified context and current authority. | Its decision applies to the evaluated scope and validity conditions. |
| **Agency information/business capability** | Supply authoritative information or execute the permitted business operation. | Agency ownership and authoritative business responsibility remain unchanged. |
| **Minimisation and audit components** | Shape the permitted disclosure and record the decision and enforcement outcome. | Minimisation must not expand permission; a decision record alone does not prove successful enforcement. |

#### 4.3.2 End-to-end request flow and context assembly

The following diagram shows how a request moves through the components of the logical access architecture.  The requesting client supplies its identity and the purpose, authority, customer and operation context needed for evaluation.  At the Digital Trust Gateway, the policy enforcement point (PEP) establishes trusted request context and asks the policy decision point (PDP) to evaluate access against applicable policy and supporting evidence.  A denied request is stopped and a permitted request proceeds to the agency’s published information or capability through the appropriate interface or adapter.  The Data Edge and enforcement components apply the permitted scope and any data-minimisation obligations before information is returned to the client.  The decision and resulting disclosure or action are recorded for audit, while authoritative information and business execution remain under agency control.

![PEP and PDP model](images/pep-and-pdp-model.png)

This interaction has two complementary sides.  The client is responsible for constructing a request containing the information and supporting evidence references needed to evaluate purpose- and authority-bound access, including the requester, customer, purpose, authority and requested operation.  The server side is responsible for validating that information, establishing its trusted relationship to the actual request, and using the PEP/PDP to decide whether access is permitted.  It then either refuses the request or proceeds within the approved scope, enforcing data minimisation and other obligations.  Supplying a complete request does not, by itself, establish entitlement to access.

![Client constructing authorisation context](images/client-constructing-authorisation-context.png)

Conceptually, the client can call a component playing the role of an *Authorisation Context Assembly Service* before invoking an agency capability.  This role could be a component built within the client software, or it could be a component in the DPI independently assembling every aspect of the access context – the latter is likely to have more merit and is shown in the diagram above.  The client supplies its business intent, target service, customer and case context, together with the available evidence.  The service resolves and verifies supporting information through trusted sources and returns an integrity-protected context object or reference bound to the client, intended recipient, purpose, authority and requested scope, with an appropriate validity period.  The client attaches this to its subsequent request.  Context assembly supports the access decision, but it does not replace the receiving server’s validation or the PDP’s evaluation of current authority.

One responsibility of the Authorisation Context Assembly Service can be to invoke a Context Mapping Service to obtain the permitted customer identifiers or references needed for the destination agency, without requiring the client to know that agency’s internal identifier.  Mapping is itself subject to appropriate authority and privacy controls.  Linking identifiers establishes who the request concerns, not permission to access their information.  Both services are proposed as shared DPI capabilities, with Context Mapping within the common identity capability and agencies retaining ownership of their local identifiers and authoritative records.

The client must construct a trustworthy *request context* containing the facts needed for a policy decision.  Depending on the transaction, it could include:

- **Client identity** - which system/workload is making the request.
- **Acting identity/Actor** - person, organisation, agent, or service on whose behalf it is acting.
- **Authority** - mandate, delegation, statutory power, consent, role, credential, etc.
- **Purpose** - why the information is being requested.
- **Business function** - the recognised function/process that will consume or act on the returned information.
- **Transaction/case context** - identifiers and other transaction-specific facts where relevant.
- **Requested operation/data** - the action the client wants to perform or data it wants to receive.
- **Supporting evidence** - tokens, attestations or references needed to substantiate those claims.

The client must also use mechanisms that prevent another party from simply changing those assertions in transit.  For example, workload identity through mTLS/SPIFFE, signed JWT/JWS claims, OAuth client authentication, etc. could make claims independently verifiable.  Authentication establishes the caller’s identity, while protected context preserves the integrity and provenance of its assertions. Supporting evidence must still be verified, and current authority evaluated, before access is permitted.

#### 4.3.3 Client-managed context assembly vs mediated pass-through

Constructing the client-side context has implications for the architecture in terms of security as well as fit into various technology products and platforms.  An option, rather than every application coordinating the construction of the client-side purpose- and authority-bound context, could be a pass-through service.  The two principal integration patterns for clients using an authority-context assembly service would then be:

1. Client-managed.
2. Mediated pass-through.

A client-managed model would be analogous to obtaining an OAuth token. (Note: [RFC 9396](https://www.rfc-editor.org/info/rfc9396/): OAuth 2.0 Rich Authorization Requests are addressing the static nature of scopes and the need to convey fine-grained authorisation requirements.  This may have a place in the authority-context assembly service interaction.)

- Call the Context Assembly Service.
- Supply the required information/evidence.
- Receive an integrity-protected context object or reference.
- Attach it to the subsequent cross-agency request.

![Client invoking service with auth context](images/client-invoking-service-with-auth-context.png)

The proposed DGTS profile uses the following common HTTPS context binding for protected request–response APIs and HTTPS deployments of MCP and A2A.  Client-managed and mediated pass-through patterns use the same binding:

```http
GET /customer-income
Authorization: Bearer <access-token>
Purpose-Authority-Context: <signed-context-or-protected-reference>
X-Correlation-Id: <correlation-id>
```

Authorization carries the access token for the intended resource server.  Purpose-Authority-Context carries the integrity-protected business-access context, or a securely resolvable reference to it, including purpose, authority, capacity, customer and case context and supporting evidence references as applicable.  X-Correlation-Id supports tracing and does not establish authority.  Purpose-Authority-Context is a proposed DGTS profile convention, not a native MCP, A2A or AuthZEN header.  The profile must define issuance, validation, request binding and trusted forwarding.  A protected reference is not merely an opaque identifier: resolution must be authorised, and the resolved context must be verified and bound to the authenticated client, intended recipient and actual operation.  A signature establishes provenance and integrity, not current entitlement; supporting evidence and current authority must still be evaluated.

This is the cleanest protocol model, because the client becomes consciously purpose/authority-aware.

In the mediated pass-through model the context assembly sits in the request path.  This may be suitable where the client is not easily changed.

![Client invoking service through mediated auth context](images/client-invoking-service-with-mediated-auth-context.png)

In the mediated model, an intermediary obtains the required business context from the client or trusted workflow state, invokes context assembly and forwards the context-bound request.  It cannot infer legitimate purpose or authority merely from the destination or operation.  Both client patterns remain subject to the same server-side validation and enforcement.

#### 4.3.4 Applying the access model across integration mechanisms

The access model is independent of the integration mechanism.  Whether an interaction uses an API, a queued message, an event subscription, a file or a shared dataset, it must establish the requester, purpose, authority and permitted scope, then enforce the resulting decision at the point of disclosure or action.  Agencies retain control of their authoritative information and business capabilities.  Technology-specific PEPs and adapters implement these responsibilities through a common authorisation interface and agreed semantics for context, decisions and obligations.  The protected context model has transport- and lifecycle-specific bindings, not different meanings for each protocol.  HTTPS interactions use the common binding defined in section 4.3.3; stored messages and subscriptions preserve the corresponding context association for later checks.  A common model does not require a single physical gateway or identical agency platforms.

| Mechanism | Example technologies / standards | Typical cross-agency use |
| --- | --- | --- |
| **Request–response APIs** | REST/HTTPS, GraphQL, SOAP, gRPC | Retrieve specific records, attributes, derived facts or assessment results on demand. |
| **Asynchronous messaging** | AMQP, Azure Service Bus, RabbitMQ, IBM MQ | Reliably exchange information without requiring both agencies’ systems to be available at the same time. |
| **Event publication and streaming** | Apache Kafka, Azure Event Hubs; CloudEvents for a common event envelope | Notify authorised consumers of changes, such as an application status update or change of circumstances. |
| **Bulk and file-based exchange** | SFTP, managed file transfer, HTTPS downloads, controlled cloud object-storage exchange | Transfer scheduled extracts, large datasets, documents or reconciliation files. |
| **Data-platform sharing** | Snowflake Secure Data Sharing, Delta Sharing / OpenSharing | Make governed datasets or views available through data-platform sharing capabilities rather than bespoke record APIs. |
| **Federated query and data virtualisation** | Trino, Starburst, Denodo; SQL interfaces over governed views | Query information across agency-managed sources without first consolidating everything into one database. |
| **AI-oriented interfaces** | MCP for tools and resources; A2A for agent collaboration | Allow authorised AI services to retrieve information, invoke defined capabilities or exchange task results. |

The Digital Trust Gateway provides the enforcement boundary (i.e. policy enforcement point / PEP), working with a policy decision point (PDP) to permit or refuse the request and constrain disclosure to the information allowed by both the validated authority and permitted purpose.  Decisions and disclosures are recorded for audit, with any applicable obligations passed to the components responsible for enforcing them.

> The architectural goal is to bind each access decision to a verified requester, an authorised purpose and valid authority.  Only the permitted information is released, under enforceable conditions.

#### 4.3.5 Digital Trust Gateway – composition, zero-trust and operational containment

The Digital Trust Gateway is a logical enforcement capability at the agency-to-DPI seam, rather than necessarily a single vendor product or appliance.  Its composition brings together protocol-aware ingress and egress policy enforcement, identity and protected-context validation, integration with the PDP and trusted evidence sources, disclosure controls, traffic protection, and audit and security telemetry.

Developing the Digital Trust Gateway as a common utility product for deployment across government agencies could reduce duplicated design, integration, assurance and support costs, while pooling specialist security expertise around a consistently hardened and tested implementation with reusable controls, coordinated vulnerability remediation and interoperable monitoring and containment procedures.  These benefits depend on sustained product ownership and secure operation.  A common component can also create shared vulnerability and supply-chain risks, so agency deployments must remain appropriately isolated, with staged updates and independent containment controls to limit the impact of a common failure.

The logical gateway is likely to contain, or work with, a set of common services and sub-components rather than implement every responsibility within one product.  These include:

- Protocol-specific PEPs and adapters
- The PDP and policy-management services
- Identity, token and protected-context validation
- Context assembly and authorised identifier mapping
- Data minimisation and derived-disclosure controls (section 4.10)
- Auditing, correlation and evidence-brokering capabilities that support the reconstruction models in section 3.9.

Security monitoring, trusted service-status information and coordinated containment controls would support its operational role.  Some components may be packaged within each agency deployment, while others are independently operated shared DPI services accessed through governed interfaces.  Common service contracts allow these capabilities to be reused and evolved without forcing every agency to adopt an identical internal platform.

It supports a zero-trust architecture by requiring explicit, resource- and operation-specific authorisation.  However, government affiliation, network location or an earlier Permit decision must not confer implicit trust.  Verified purpose and authority establish the business justification for an interaction, while current security posture can still require that it be refused.  Consistent enforcement can reduce direct exposure of agency systems, constrain disclosure and improve visibility, while providing control points for selectively ringfencing a compromised workload, service or agency relationship.  Such containment must cover new requests and relevant ongoing sessions, queued deliveries, event subscriptions and agent-task results, preserving unaffected services where safe.  Defined operating procedures must establish who can impose restrictions, how they propagate, how customer journeys are paused or redirected, and the assurance and renewed authorisation required for reinstatement.

The gateway complements internal workload security, segmentation and backend controls.  It is not a complete zero-trust architecture by itself and cannot recall information already disclosed.  If the gateway itself is compromised, independent controls outside it must support containment.  These are proposed architectural responsibilities whose implementation and effectiveness require design and testing.

#### 4.3.6 Digital Trust Gateway on an X-Roads-like foundation

At a foundation level, trusted connections could be provided by an X-Road-like data-exchange infrastructure, with participant registration, certificate-based authentication, secure channels, message signing, time-stamping and local [exchange logs](https://www.niis.org/blog/2021/9/29/message-logging-in-x-road-7).  This establishes trusted participants and protects exchanges, however, it does not, by itself, establish that a particular customer’s information may be disclosed or an agency action performed for the stated purpose.  The Digital Trust Gateway’s purpose- and authority-bound controls will build on that foundation to authorise the specific interaction and enforce its permitted scope.  Exchange logs likewise complement, rather than replace, records of access decisions, disclosure and authoritative business outcomes. The architecture must define the boundaries between these layers, their deployment and ownership, and their behaviour when shared dependencies are unavailable, so required controls cannot be bypassed.

### 4.4 Authorisation interface and interoperability

To support this separation between technology-specific enforcement and policy decision-making, the architecture needs a common authorisation interface.  The OpenID Foundation’s AuthZEN work provides a standards-based basis for communication between policy enforcement points (PEPs) and policy decision points (PDPs), without requiring either to understand the other’s internal implementation.  A target state profile would define how purpose, authority, capacity and supporting evidence are represented within that interface, alongside agreed semantics for any enforcement obligations.  The following section maps the access information model to the AuthZEN request and response envelopes.

#### 4.4.1 AuthZEN

The AuthZEN specification from the OpenID foundation aims to provide a standard approach to communicate authorisation information between components within one organisation or across organisations.  It is looking to standardise existing architectures for authorisation to make solutions easier to implement and deploy.  It includes the following objective for fine-grained authorisation:

> “Be the OAuth2/OIDC/SAML of authZ” by:
>
> **Increase interoperability** between existing standards and approaches to authorization – examples include [ALFA](https://alfa.guide/), [Cedar](https://cedarpolicy.com/en), [OPA](https://www.openpolicyagent.org/), [IDQL](https://hexaorchestration.org/), [Graph-based](https://en.wikipedia.org/wiki/Graph-based_access_control) and [Zanzibar](https://www.zanzibar.academy/)-inspired systems such as [OpenFGA](https://openfga.dev/), [Topaz](https://www.topaz.sh/docs/intro), [SpiceDB](https://authzed.com/spicedb).

The “[Authorization API 1.0](https://openid.net/specs/authorization-api-1_0.html) – the Authorization API enables Policy Decision Points (PDPs) and Policy Enforcement Points (PEPs) to communicate authorization requests and decisions to each other without requiring knowledge of each other’s inner workings”.  The PDP provides the Authorization API for the PEP to consume as a client.  The standard is new and support within vendor products is uneven.  Adopting a common protocol for this part of the target state architecture avoids implementation details being exposed to the PEP.

![AuthZEN](images/authzen.png)

The AuthZEN authorisation request model is essentially:

```text
Subject   = who?
Action    = doing what?
Resource  = to what?
Context   = under what circumstances?
```

The following table proposes how the access information model maps to the AuthZEN request and response envelopes.  The core envelope provides the standard structure; fields representing capacity, client, purpose, authority, case and evidence require an agreed target state profile.  This is the PEP-to-PDP representation, distinct from the protected context carried by the business request.  The PEP validates that context, binds it to the actual operation and projects the verified information into the agreed AuthZEN mapping.  The mapping describes how information is represented, not how its validity is established.

| Access-model object | Proposed AuthZEN location | Mapping and qualification |
| --- | --- | --- |
| **Authorisation Request** | Entire evaluation request | The request asks whether this subject may perform this action on this resource in the supplied context. |
| **Actor** | `subject.type`, `subject.id`; optionally `subject.properties` | Use the person or workload whose authority is being evaluated as the subject.  Define this convention consistently and do not silently substitute the customer represented. |
| **Capacity** | `context.capacity` | Request-specific role, such as self, representative or agency officer.  Context is preferable to a permanent subject attribute because capacity can vary between requests. |
| **Client** | `context.client` | Identifies the originating application separately from the actor. |
| **Agency / Organisation** | `context.client.organisation_id`; relevant subject properties where needed | Identify the organisation operating the client, separately from an organisation the actor represents.  Those relationships may differ. |
| **Customer** | `resource.properties.customer_id` | Identifies the person whom the target information or operation concerns.  For self-service, actor and customer may refer to the same person.  This identifier will likely be some cross agency value, such as a federated logon tag (FLT) from a context mapping service. |
| **Service / Government function** | `context.service_id` | Identifies the recognised business function associated with the request.  Its relationship to purpose and case must be validated. |
| **Purpose** | `context.purpose_id` | A controlled identifier, not arbitrary free text.  AuthZEN carries it but the target state defines its meaning and permitted relationships. |
| **Authority** | `context.authority`, with supporting references in `context.evidence` | Proposed profile structure identifying the legal or administrative basis and applicable entitlement relied upon.  An authority reference links to trusted details of scope, validity and status; evidence references substantiate it.  Consent and delegation are included where required.  These are not standard AuthZEN authority fields or an unconditional permit; the PDP evaluates current authority for the actual request. |
| **Transaction / Case** | `context.case` | Case identifier and, where needed, trusted state or a reference through which state can be resolved.  If the case itself is the target, it belongs in resource instead. |
| **Action** | `action.name`; optionally `action.properties` | The operation being authorised, such as read or submit.  The target state must define consistent action meanings and granularity. |
| **Resource** | `resource.type`, `resource.id`, `resource.properties` | The target record, dataset, capability or other resource.  Properties can describe its customer, source, classification and requested data elements. |
| **Evidence** | `context.evidence` and/or trusted attributes resolved by the PDP | Carry selected verified claims, verification metadata or resolvable references—not necessarily full credentials or source documents.  AuthZEN does not itself verify the evidence. |
| **Policy** | Normally PDP-managed; optional response `context.policy_version` | Policy selection and execution remain with the PDP.  The requester should not be able to choose a weaker policy by supplying an identifier.  Policy-version reporting would be a profile convention. |
| **Decision** | Response `decision` | Standard Boolean: true means permit; false means deny.  Protocol or service errors must be handled separately and must not be treated as permission. |
| **Obligation** | Proposed response `context.obligations` | The core envelope can carry additional context but does not by itself standardise your obligation vocabulary or enforcement behaviour.  A shared profile is needed. |

### 4.5 Correlation across agencies

There are at least two correlation topics that need to be addressed by the overall target state architecture to support cross-agency integration.

1. Subject/customer correlation - “Who is this person in the destination agency’s identity domain?”
2. Journey/case correlation – “Which local case or transaction does this interaction relate to?”

As mentioned in the table above, the customer identifier and corresponding `resource.properties.customer_id` are likely to require a cross-agency value such as a federated logon tag (FLT) or context-mapping service value.  The case/transaction identifier and corresponding `context.case` identifier from one agency operational process domain will not/should not have any intrinsic meaning in the other agency’s operational process domain.

A general pattern for addressing these concerns is the use of a mapping service that maintains relationships between the agency-specific domain identifiers.  This context-mapping service will live within the *common identity* capability area within the DPI.  Context mapping provides a strong precedent for privacy-preserving customer identifier translation.

### 4.6 Semantic publication and capability contracts

Agencies publish a conformed external view of services, concepts, evidence and capabilities while retaining agency-specific internal knowledge models and implementations.  Publication must distinguish the business capability and intended outcome, the technical interface describing how to invoke it, and the semantic/service contract describing meaning, required inputs, acceptable evidence and invocation conditions.  A technical endpoint alone is not sufficient for safe discovery and composition.

Published definitions, mappings, rule versions, effective dates and provenance allow consumers to recognise concepts that are related but not interchangeable.  The orchestrator plans within the contract; authoritative calculations, validations and business decisions remain agency capabilities.  Section 3.1.4 presents the worked knowledge-transformation and income example, while section 3.2.3 applies the publication model to credential evidence and a rates-rebate service.  Section 3.4 describes invocation of the resulting business capability.

### 4.7 Operational System to Data Edge

The **Data Edge** is not necessarily the operational database simply exposed through an API.  It is an agency-managed capability that makes operational information safely, consistently and efficiently available for consumption.

#### 4.7.1 Operational Systems / Systems of Record

> **Own and maintain the authoritative operational state required to deliver agency services.**

Operational systems and systems of record remain under agency control and are responsible for executing agency processes, maintaining authoritative records and enforcing the transactional integrity of those records.  These may include purpose-built applications as well as COTS platforms for case management, CRM, grants, licensing, payments or other agency functions.

These systems should not necessarily be directly exposed to cross-agency consumers.  Their primary responsibility is operational service delivery rather than supporting arbitrary external information access.

The important target state architectural implication is that it should not be assumed that cross-agency information access means querying operational systems directly.  This will mean that certain non-functional requirements, such as data currency or real-time data access need a certain sort of attention when developing services.

An agency could satisfy the Data Edge contract from:

- The operational system itself.
- A read replica. Some vendor products provide real replicas that can be used for such purposes.
- An operational data store.
- An agency data lake / data platform.
- A cache or materialised view.
- A purpose-built read model for target state use cases.
- An existing API/data integration layer.

### 4.8 Operational Systems to Data Edge Integration

The integration between the operational systems and the data edge will have architectural qualities that will impact on the target state.

#### 4.8.1 Operational data propagation

Meeting non-functional requirements of consuming services will mean changes to operational data will require certain qualities, e.g. timeliness, completeness, accuracy, etc.

Agencies may need to create and maintain read-optimised copies or projections of information held within operational systems.  The mechanism used will depend on the capabilities of the source system and the freshness, volume and availability requirements of the consuming use cases.

There is a useful continuum of technical approaches that can be used to suit different non-functional requirements:

- Batch extract / ETL
- Incremental replication
- Change data capture
- Event-driven update

A use-case requiring information to reflect operational changes within seconds may require change data capture, event-driven propagation or a comparable near-real-time mechanism, whereas information with lower freshness requirements may be adequately supported through periodic replication.  This is an important design consideration for each distinct service and should not result in "near real time" accidentally becoming understood as a universal DGTS requirement.  This would impose significant costs on agencies unnecessarily.

### 4.9 Data Edge

> **Provides an agency-controlled, read-optimised boundary for trusted access to agency information.**

The Data Edge separates external information consumption from the internal implementation of operational systems.  It provides information in forms suited to reuse across channels and agencies while protecting operational systems from unnecessary coupling, query load and technology dependencies.

It has the following responsibilities:

- exposing authoritative or appropriately derived information
- providing stable information models independent of internal physical schemas
- supporting efficient read/query access
- controlling which information is externally available
- applying appropriate security and information-access controls (apart from the Digital Trust Gateway)
- providing provenance and currency information where required
- supporting different access patterns, potentially including APIs, queries, data sharing and events
- isolating consumers from changes to underlying operational implementations.

There is a subtle but important distinction here:

> **System of Record owns the authoritative state. Data Edge makes a trusted representation of that state consumable.**

### 4.10 Data minimisation and derived disclosure

API gateway filtering and data minimisation are valuable for defence in depth, but other minimisation controls are possible.  For example, a reusable Data Minimisation Service could be available for use and inclusion within the Digital Trust Gateway as well as backend systems.

There is potential to reuse the semantic information published about services and data to support dynamic data minimisation.  The Data Minimisation Service could use AI to reason over the stated purpose, policy, service definitions and semantic metadata to determine the minimum information required to satisfy a request.

For example, rather than disclose an underlying tax record, the service may determine that the consumer needs only evidence of assessable income for a specified period.  An AI orchestrator could then discover an authorised calculation, rules or verification capability capable of deriving that fact from authoritative source data.  The derived fact, rather than the underlying record, is returned to the consumer.

A strong architectural benefit of this approach is removing burden from Systems of Record to support varied knowledge and implementation of cross-agency use cases.  General responses are returned from Systems of Record and transformed/translated by the Data Edge and Digital Trust Gateway that are essentially mediating between general data assets and use-case specific semantics.  This decouples policy from operational systems allowing somewhat independent changes to take place.  For example, if the policy changes from “MSD may receive annual income” to “MSD only requires income below threshold”, the change can be accommodated outside the System or Record making policy change less invasive.

> **Systems of Record should not need to implement bespoke response variants for every combination of consumer, purpose and authority.  Agencies can expose reusable authoritative information and capabilities from Systems of Record, while the Data Edge and Digital Trust Gateway apply runtime access decisions and data-minimisation controls to produce the minimum sufficient disclosure for the authorised interaction.  Agency-specific business calculations remain the responsibility of the authoritative agency and may be invoked as governed capabilities where a derived fact is preferable to disclosure of underlying data.**

The request–response example in section 5.1 illustrates scoped disclosure.  This shared minimisation capability applies across integration patterns and must not expand the permission established by the access decision.
