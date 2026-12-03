## 3 Architecturally significant use cases

The architecture of the agency-to-DPI seam is grounded in a set of use cases that demonstrate how joined-up services can make citizens’ experiences simpler and reduce government’s cost to serve. These use cases connect architectural capabilities and design decisions to tangible outcomes, such as fewer steps, less repeated information, reduced manual processing and fewer avoidable contacts.

The use cases describe customer outcomes, what crosses the seam, interaction flows and the architectural requirements they test.  Section 4 provides the shared logical architecture, section 5 describes its technical realisation, and section 6 sets out the transition considerations.

### 3.1 AI-assisted customer journeys

#### 3.1.1 Journey outcomes and scenarios

There are three scenarios to consider in the architecture within this use case:

1. **Discovery** – an AI assistant discovers service that might apply to a person given the person’s explanation of their situation/context, without accessing personal information.  For example, someone asking about what they are eligible for when they retire and have regular health needs.
2. **Enquiry** – an AI assistant can provide more targeted responses to a person using authoritative information about them.
3. **Applying** – an AI assistant can manage the customer journey for the person and help them with applying, or in some cases apply for the person with suitable delegation.

#### 3.1.2 Information flows and requirements tested

On the agency-to-DPI seam, agencies expose the following to support discovery:

- Service definitions and intended outcomes.
- Eligibility concepts and public rules.
- Evidence requirements.
- Authoritative terminology and mappings.
- Rule versions, effective dates and provenance.
- Links to authoritative service endpoints.

For enquiry, there are options for the information flows across the seam:

- Raw attribute(s) – an agency returns the raw data held about a person, e.g. income level, years lived in New Zealand, etc.
- Derived fact(s) – “the person satisfies condition xyz in accordance with abc”.
- Agency determination and explanation – “Based on periods A, B, C under rule version X, the person is eligible for Y”.

The enquiry scenario tests:

- Where the authoritative business rules reside and are executed.
- The trade-off between general-purpose information exposure, which may support additional use cases without changes to the exposed interface or information, and minimally sufficient disclosure tailored to a specific use case, which may require adaptation to support others.
- Whether purpose-based access control can validate the requester’s authority and purpose, enforce the permitted scope of disclosure, and produce an auditable record of the access decision and information released—including refusing requests that lack sufficient authority or exceed the permitted purpose.

#### 3.1.3 Illustrative architecture and interaction flow

The following diagram shows the logical components supporting the AI-assisted scenarios. Customer journey orchestration within the digital public infrastructure (DPI) uses semantic information exposed by agencies and invokes deterministic tools, such as calculators, to apply relevant legislation, policy and operational procedures.

![AI Assisted Customer Journey](images/ai-assisted-customer-journey.png)

The architecture shows how an agency can make its existing knowledge, policy and service capabilities safely consumable by AI-enabled digital services, without moving responsibility for agency knowledge or decisions outside the agency.

The flow starts at the bottom with authoritative agency sources such as legislation, policy, operational guidance, service content, forms, decision tables, standards and existing rules or code.

AI-assisted Knowledge & Rules Engineering processes those sources to extract and structure relevant information, map concepts and derive candidate rules.  A human-in-the-loop remains part of this process so that machine-assisted interpretation can be directed and reviewed before becoming part of the agency's published knowledge or executable rules.  This is likely to include test harnesses that can automate the verification of knowledge derived from input material by AI.  A useful knowledge graph is not produced simply by extracting nouns, entities and relationships from documents.  AI can accelerate that process considerably, but producing a graph whose concepts and relationships have reliable meaning requires at least a degree of ontology engineering and semantic-modelling discipline.

The resulting information is then separated into two complementary capabilities:

- The Agency Knowledge Graph captures information that needs to be understood and discovered, including concepts and relationships, services, policy and rules, and provenance.
- The Deterministic Rules Engine provides executable functions where the agency needs a reliable outcome, including eligibility assessments, calculations, validations and decisions.

These capabilities are then exposed through two different agency-edge patterns.

**READ / QUERY: understand what the agency knows**

The Data Edge publishes selected information from the Agency Knowledge Graph through a semantic representation, shown as RDF/SKOS.  This provides a consistent machine-readable meaning for agency concepts while allowing the agency to retain its own internal knowledge model.

The Digital Trust Gateway can then expose that information across the Agency–DPI seam through mechanisms such as REST APIs, GraphQL, events and MCP.  This path enables customer journey orchestration and AI assistants to discover and understand authoritative agency information, rather than relying on the LLM's embedded knowledge or attempting to interpret source documents independently.

**ACT / TRANSACT: ask the agency to do something**

Where a customer journey needs an authoritative result or action, the flow crosses the seam through the Act / Transact interface.  Requests are directed to Agency Edge Business Services, which provide defined agency capabilities and invoke the Deterministic Rules Engine where necessary. This allows eligibility, calculations, validations and decisions to be performed deterministically rather than inferred by an LLM.

The diagram shows REST, events, MCP and A2A as possible interaction mechanisms for these capabilities.

**Digital Trust Gateway: control the seam**

The Digital Trust Gateway forms the controlled boundary between agency-controlled capabilities and the wider customer/DPI environment.  Conceptually, this means the agency does not simply expose the underlying knowledge graph, rules engine or source systems.  Instead, selected information and business capabilities are deliberately exposed through governed interfaces.

**Customer journey orchestration: consume rather than own**

At the top, Customer Journey Orchestration uses those interfaces to construct an AI-assisted customer experience.  The orchestrator can therefore **READ** authoritative agency knowledge to understand services, requirements and concepts, and **ACT** through agency business services when an authoritative calculation, validation, decision or transaction is required.  This leaves the agency as the authority for its information, rules and decisions while allowing cross-agency digital services and AI assistants to orchestrate a coherent customer journey.

#### 3.1.4 Transformation through the stack: worked semantic example

Information is progressively transformed from agency-native content and representations into increasingly structured, semantic, consumable and cross-government forms.  The DPI should not need to understand every agency's internal documents, terminology, data models or technology.  What is important is the final transformation into the DPI.  Each agency needs to publish a conformed external view that gives common meaning to services, concepts, evidence and capabilities, while allowing the underlying implementation to remain agency-specific.

There are roughly four transformations through the stack:

- Source material to extracted knowledge.
- Extracted knowledge to agency canonical knowledge.
- Extracted knowledge to deterministic and executable rules.
- Knowledge to published semantic view.

**Source material to extracted knowledge**

At the bottom, information exists in the forms in which agencies actually operate:

- Legislation.
- Policy documents.
- Operational guidance.
- Service content.
- Forms.
- Decision tables.
- Existing rules/code.
- Standards.

These sources are authoritative, but generally not structured for direct machine reasoning or cross-agency discovery.  For example:

> "A person may qualify if they are ordinarily resident in New Zealand..."

might yield concepts such as:

> Person → residency status → eligibility criterion → service

AI is useful here for extracting and proposing structure, but as shown the extraction process retains a human-in-the-loop, because extraction via AI is interpretation rather than an authoritative decision.

**Extracted knowledge to agency canonical knowledge**

The next transformation is structural and semantic.  Different sources may say:

- Client.
- Customer.
- Applicant.
- Person.
- Resident.
- Claimant.

The knowledge/semantic engineering process maps those terms to explicit concepts and relationships.  The important architectural principle is that the KG is not simply a graph-shaped copy of the documents.  It is a normalised machine-readable representation of what those sources mean.  The agency's GraphRAG capability can then retrieve information based upon those concepts and relationships, rather than relying purely on chunks of text.

**Extracted knowledge to deterministic and executable rules**

This transformation occurs alongside the knowledge modelling.  Large-language models (LLMs) are suited to certain functions, e.g. reasoning, interpreting conversational text and planning, but they are not as suitable for deterministic calculations.  The AI-assisted Knowledge & Rules Engineering flow will turn input source material into both structured knowledge as well as complementary rules, decision tables, etc. that can be loaded into rules and decision management systems.

The knowledge graph can describe an eligibility rule, while the rules engine executes it.  The customer journey orchestrator can use the knowledge graph to determine the inputs required from the customer as input into the rules engine and can plan the execution of relevant rules using MCP.  An AI agent might discover through the knowledge graph that income affects eligibility.  It should not necessarily calculate the authoritative eligibility result itself.  It invokes the appropriate agency exposed tool instead.

**Knowledge to published semantic view**

The Data Edge / Semantic Publication is one of the most important transformations for DPI.  The internal knowledge graph of each agency can serve *agency-specific semantics*, but it does not follow that this guarantees alignment across agencies.  For example, one agency might describe:

- Customer.
- Household.
- Income.
- Benefit.
- Evidence.

Another agency might describe:

- Applicant
- Family Unit.
- Assessable Income.
- Entitlement.
- Verification.

Simply exposing these knowledge graphs for DPI to query isn’t enough to ensure interoperability.  The semantics published through the data edge must establish concepts are:

- Equivalent.
- Narrower or broader.
- Related but different.
- Governed by different definitions.
- Valid in particular contexts.

A standard that supports these relationships is SKOS.  It directly supports the first three and can document the last two.  Note, the internal terms do not have to disappear.  Rather, the published representation says how agency concepts relate to shared concepts.  This is where RDF/SKOS standards becomes useful.

| Highlighted distinction | SKOS support | Important qualification |
| --- | --- | --- |
| Equivalent | skos:exactMatch; skos:closeMatch for a weaker match | exactMatch means concepts are sufficiently interchangeable across a wide range of information-retrieval applications—not that their legal definitions, underlying data or eligibility rules are identical.<br><br>closeMatch supports interchangeability in some applications only. |
| Narrower or broader | skos:broadMatch / skos:narrowMatch for mappings between vocabularies; skos:broader / skos:narrower for conceptual hierarchies | Direction matters: **A broadMatch B** means **B is broader than A**.  These are conceptual relationships, not automatically formal subclass relationships. |
| Related but different | skos:relatedMatch across vocabularies; skos:related within a vocabulary | These express association, but do not explain *how* the concepts differ or formally assert that they are unequal or disjoint. |
| Governed by different definitions | skos:definition, supplemented by skos:scopeNote | You can publish each concept’s definition and scope.  SKOS has no built-in relationship meaning “differs because it is governed by a different statutory definition”.  Explicit links to governing sources and structured differences need additional RDF properties or vocabularies. |
| Valid in particular contexts | skos:scopeNote can describe applicability; skos:inScheme identifies vocabulary membership | Neither makes a mapping conditional on a service, purpose, jurisdiction or date.  Machine-actionable contextual validity requires an additional model for those conditions. |

**Example: Joining services around “income”**

Where a customer asks the government AI assistant:

> "My household income has fallen.  What government support can I get?"

Three agencies might use information about income differently.

Agency A:

```text
grossAnnualIncome
```

Agency B:

```text
assessableHouseholdIncome
```

Agency C:

```text
taxableIncome
```

These three concepts related to income can have significant differences in terms of policy.  The shared model at the DPI layer should establish:

![Income Concepts](images/income-concepts.png)

Each agency will publish:

- The service.
- The relevant definition.
- Eligibility concepts.
- Required evidence.
- Applicable rules.
- Provenance.
- Available business capabilities.

An orchestrator can discover that all three services relate to “income” and, importantly, understand that the three agencies apply different definitions.  The orchestrator will adapt the conversation with the customer and the customer journey plan to consider semantic differences.  This is semantic-aware adaptive orchestration.  Typically, this would be handled at design-time through workflow tools that try to cover all possible edge cases and flows but are ultimately fragile to all real-world cases.  AI can solve for this and shift the delivery of a dynamically composed service at run-time with suitable guardrails.

To address semantic differences the orchestrator could:

1. **Identify the relevant definitions.** Recognise that gross annual income, assessable household income and taxable income are related but not interchangeable.
2. **Adapt its questions.** Ask about the relevant people, income sources and assessment periods instead of asking one ambiguous question: “What is your income?”
3. **Build a service-specific plan.** Identify which evidence and inputs each service requires, what is already available, and what remains missing.
4. **Reuse information where justified.** Reuse an underlying fact or piece of evidence when it meets another service’s requirements—not automatically reuse a derived “income” total.
5. **Invoke the appropriate agency tools.** Send each service the inputs its published contract requires and obtain the authoritative calculation or assessment.
6. **Explain the differences.** Give the customer a plain-language explanation of why services may require different information or return different results.

The goal is semantic conformance rather than schema standardisation.  It is unrealistic to require every agency to adopt one physical data model.

**Source basis:** GEAG Workshop 1 meeting notes, 10 September 2026, anonymous Enquire, authoritative content and rules, service discovery, semantic interoperability and the AI-versus-deterministic execution boundary; Workshop 2 meeting notes, 17 September 2026, personalised Enquire and delegated pre-assessment; Workshops 3 and 4 meeting notes, 24 September and 8 October 2026, the extension into assisted Apply. The GEAG Forum Presentation Combined 20261027 also records the knowledge-graph and intelligent-endpoint experiments. The detailed knowledge-engineering flow, RDF/SKOS mapping and income example in this section are architectural elaborations, not workshop-selected implementation standards or validated production designs.

### 3.2 Customer-held credentials

In the context of the agency-to-DPI seam, the customer-mediated exchange of authoritative claims has several distinct patterns depending on what the credential represents and where it comes from.

A useful distinction is between:

- Fact/attribute credentials - “this person has attributes X, Y and Z”
- Status credentials - “this person currently has status X”
- Assessment credentials - “authority A has assessed this person against criteria and determined X”
- Entitlement/eligibility credentials - “this person is eligible for X”
- Transaction/evidence credentials - “event X occurred” or “requirement X was satisfied”
- Delegation/authority credentials - “this person may act for X for purpose Y”

In multi-agent journeys, credentials can progressively carry trusted information/claims between steps.

![Customer-held claims across agencies](images/customer-held-claims-across-agencies.png)

An important distinction for use of VCs within customer journey flows is between general-purpose/reusable claims and journey-specific or purpose-specific claims.  Regardless of *how* information is passed from one agency to another, some information is meaningful only in the context of a specific use case.

**General-purpose, reusable claims**

These represent relatively stable facts or statuses that have meaning beyond a particular transaction, for example:

- Verified identity attributes.
- Date of birth.
- Residency or citizenship status.
- Qualifications or licences.
- Enduring authority to act for somebody.
- Potentially a recognised government status or entitlement.

These could be held in a wallet and presented repeatedly to different agencies.

**Journey-specific or purpose-specific claims**

These arise during a particular service journey and may only be meaningful within that context, for example:

- An income test that satisfies criteria for programme X.
- Prerequisites A + B that satisfy application Y.
- Financial eligibility requirements for service Z have been satisfied.

#### 3.2.1 Verified credentials vs. agency-to-agency data exchange

The use of verified credentials (VCs) will suit certain scenarios, but it is not a replacement for agency-to-agency data exchange.  A VC is suitable where a claim is reusable, meaningful to the customer, can be disclosed as part of an interaction and does not require the receiving agency to interact with the source system’s business process.

If the consuming agency requires information about the status of a customer’s business process/transaction within another agency, substantial datasets, continued notification of updates/change of circumstances, source-system behaviour or derived information then a VC is less suited to provide this integration.

There is also a strong governing principle coming out of the GEAG Architecture Workshop Oct 2026.

> **Credentials should be treated as reusable evidence rather than a golden record. Live-source queries, documents and assisted/manual evidence must be retained alongside credentials.  Selection between credential and live query depends on purpose, assurance and freshness.**

#### 3.2.2 Four cross-agency VC journey patterns

1. **Reuse**: obtain an enduring authoritative credential once and present it to multiple relying agencies.
2. **Bootstrap**: the journey discovers that evidence is missing and helps the customer acquire an appropriate credential from the authoritative issuer.
3. **Carry-forward**: one agency performs an assessment and issues a purpose-specific outcome that the customer presents at the next stage of a multi-agency journey.
4. **Hybrid evidence**: some requirements are satisfied through customer-presented credentials while other requirements use live, purpose-bound access to authoritative agency information.

#### 3.2.3 Composable-service architecture and VCs: worked evidence example

A goal of the target state architecture is to enable dynamic composition of services.  Publishing an API for a service across the agency-to-DPI seam is not enough.  For the DPI/orchestrator to discover and safely compose an agency capability, the agency also needs to publish a machine-understandable description of what the capability does, what evidence it accepts, and under what conditions it can be invoked.

![Composeable Service Architecture with VCs](images/composeable-service-architecture-with-vc.png)

There are three facets to what is published from an agency into the DPI service catalogue:

1. **The business capability** – this is the ACT/TRANSACT operation itself, for example `ApplyForService(customer, evidence, authority)`.
2. **The technical interface** – this is the technical specification, e.g. OpenAPI, that tells the orchestrator *how* to invoke the capability.  For example:

   a. `POST /rates-rebate/applications`

   b. `GET /rates-rebate/applications/{id}`

   This doesn’t adequately explain the context or conditions that need to be met to satisfy the requirements of the operation.  For example, that a VC must be supplied as evidence.

3. **Semantic / service contract** – this provides the metadata that is needed to explain the meaning surrounding the service, what outcomes it can provide and what conditions must be met to use the service.

The service contract will contain a description (suitably more detailed) that is interpretable for execution of the business service.

```text
Capability: Apply for Rates Rebate

Pattern:
  APPLY

Provider:
  Agency/Council X

Requires:
  identity
  ratepayer status
  income eligibility evidence

Acceptable evidence for income:
  - direct supplied information
  - Credential: IncomeAssessmentCredential

Acceptable evidence for qualifying status:
  - Credential: SuperGoldCredential

Credential requirements:
  issuer: trusted issuer class X
  claims: [...]
  assurance: [...]
  freshness: [...]
  statusCheck: required

Authority:
  customer
  authorised delegate

Purpose:
  rates-rebate-assessment

Interface:
  OpenAPI → /rates-rebate/applications
```

An AI-enabled orchestrator will use this semantic/service contract to plan for how to supply information to a service endpoint.  It can give the user the option of supplying information directly for the evidence of income or using a VC.  Evidence of qualifying status would only be possible with a VC given the above service contract.  The AI will plan within the constraints of this contract the path that the user will take and must not invent or relax any of the requirements.

The overall flow for this scenario would incorporate aspects of the AI-assisted customer journey above through **discovery**, **enquiry** and then **apply**:

1. **Discover the capability and its requirements.**  
   The orchestrator identifies that the application needs identity, ratepayer status and income eligibility evidence.

2. **Identify the permitted evidence options.**  
   For income, the service contract allows directly supplied information or an IncomeAssessmentCredential.  The orchestrator will therefore not assume that a credential is mandatory.

3. **Ask the customer about an appropriate option.**  
   For example:

   > “This application needs evidence of your income assessment. If you have an accepted credential in your wallet, you can choose to present it.  Otherwise, we can use the alternative information route.”

   The orchestrator will not assume it can inspect the customer's wallet or enumerate its contents.

4. **Arrange a constrained presentation request.**  
   A verifier/presentation component turns the selected evidence requirement into a request for the permitted claims.  The customer approves disclosure through their wallet.

5. **Use validation results to adapt the plan.**  
   If the credential is expired, comes from an unaccepted issuer or covers the wrong assessment period, the orchestrator explains the problem and offers an allowed alternative.  If acquiring a new credential is supported, it can help the customer follow that route.

6. **Invoke the agency capability under the required authority.**  
   Once the evidence and other prerequisites are satisfied, the orchestrator prepares the application and submits it only with the required customer approval or delegation.  The agency remains responsible for acceptance and assessment.

Credentials themselves become a catalogued semantic asset that can be included in the Knowledge Graph exposed from each agency.

```text
Credential:
  SuperGoldStatusCredential

Meaning:
  Holder has status X

Issuer:
  MSD

Claims:
  ...

Can satisfy:
  RatesRebate.qualifyingStatus
  TransportConcession.qualifyingStatus
  ServiceX.qualifyingStatus

Validity:
  ...

Presentation:
  OpenID4VP

Status:
  ...

Semantic definition:
  URI → government vocabulary
```

Now an orchestrator or AI agent can reason:

> “I need to apply for service X.  Service X requires evidence Y.  Credential Z is an accepted way of satisfying Y.   Therefore, I can ask them to present Z if they have it or help them through an alternative path if they don’t.”

**Source basis:** GEAG Workshop 3 meeting notes, 24 September 2026, credential-enabled Apply, the credential ecosystem, evidence-to-subject binding, bootstrap, alternative evidence and risk-based trust elevation; Workshop 4 meeting notes, 8 October 2026, credentials versus live access, issuer accountability, freshness, status and revocation. These findings support credentials as reusable evidence rather than a golden record or mandatory pathway. The credential classification, four journey patterns and rates-rebate service contract in this section are architectural elaborations; the named credentials and acceptance conditions are illustrative, not agreed workshop schemas or confirmed service requirements.

### 3.3 Accessing agency information for an authorised customer journey

This use case concerns a requesting service obtaining agency-held information for a recognised purpose under verified authority, without receiving unrestricted access to the customer’s records.  The request crosses the seam with the authenticated caller, customer and case context, requested operation and information, and supporting authority and evidence references.

The receiving PEP validates and binds that context to the actual request, obtains a PDP decision and either refuses access or releases only the permitted information with mandatory obligations enforced.  The decision and disclosure are recorded for audit; later processing or delivery requires current-authority checks.  The use case tests request binding, evidence validity, customer and case correlation, minimally sufficient disclosure and refusal where authority is missing or insufficient.  Section 4 defines the shared model and responsibilities; section 5 illustrates their application across integration mechanisms.

**Source basis:** GEAG Workshop 2 meeting notes, 17 September 2026, personalised Enquire and delegated access to immigration information; Workshop 4 meeting notes, 8 October 2026, the medical-alarm subsidy application, access-decision model, authority, purpose and context, least-intrusive disclosure, policy enforcement and interoperable audit evidence. Relevant Workshop 4 decisions include KDD-0047, KDD-0048 and KDD-0055. The workshops strengthened the direction while leaving detailed design open; the protected context assembly, request binding and AuthZEN mapping referenced by this section are this paper’s proposed realisation of those requirements.

### 3.4 Invoking an agency business capability

#### 3.4.1 Outcome and scope

Invoking agency business capabilities moves a customer journey beyond discovering services or reading information to asking an agency to perform a defined operation, such as an authoritative assessment, validation or application submission.  The target state is to expose reusable, channel-independent capabilities through Agency Edge Business Services, rather than automate an agency portal or directly update its underlying records.

A key aspect of the integration at the agency edge in the target state architecture is acting / transacting back into the agency core systems and not merely asking agencies to expose READ operations on data.  This will likely change assumptions that many existing service implementations make, that is, *the agency's channel is the primary and only entry point into the business service.*  This therefore means that the agency/DPI seam is likely to be one of the more challenging aspects of implementing the target state and fully realising the value of the target state.

Existing agency services and commercial platforms have typically been implemented around agency-owned customer journeys and channels.  Supporting AoG channels, AI assistants and cross-agency orchestration introduces additional entry points into those same services.  While this can be represented architecturally as a set of standard READ and ACT interfaces, enabling those interfaces will likely require changes deeper within existing agency platforms, business processes and operating models.

#### 3.4.2 Published capability and service contract

A published semantic/service contract describes the intended outcome, required inputs, acceptable evidence and invocation conditions, alongside the technical interface.  Customer Journey Orchestration uses that contract to prepare the request and satisfy its prerequisites, including customer approval or delegation where required.

The shared publication model is described in section 4.6.  The rates-rebate example in section 3.2.3 illustrates how different permitted evidence routes can satisfy a capability’s requirements without allowing the orchestrator to invent or relax them.

#### 3.4.3 Invocation and execution lifecycle

The request crosses the Digital Trust Gateway with the common protected purpose-and-authority context, allowing the PEP/PDP to authorise the actual operation and enforce applicable obligations.  A Permit decision establishes permission to invoke the capability, not that the agency has accepted an application or granted an entitlement: business validation, authoritative rules, transaction state and execution remain under agency control.  The interaction must distinguish acceptance for processing from completion and provide correlated outcomes and duplicate-safe recovery.

The lifecycle is therefore prepare, authorise, validate, accept, execute and report the outcome.  An authoritative assessment and an application submission are distinct operations and must be authorised accordingly.  Invoking agency tools through AI and MCP is a variation of this use case, not a separate authority model.  Section 5.7 covers MCP and A2A interaction patterns.  Long-running processing is a separate planned scenario in section 3.5 because delayed execution and recovery introduce additional requirements.

#### 3.4.4 Channel-independent execution

READ can often be implemented by creating a controlled access path to information, without materially changing how the underlying service operates.

ACT will mean exposing something like:

```text
ApplyForService(customer, evidence, authority)
```

rather than automating:

```http
POST /AgencyPortal/ApplicationForm
```

Where the first exposes a business capability and the second exposes an implementation of a particular channel tied to current implementation.

The first approach is where the **Agency Edge Business Services** box becomes architecturally significant rather than simply an API façade onto the current system implementation.

This enables one agency service to support agency channels, AoG channels and authorised digital intermediaries, while recognising that separating a capability from its original channel may require changes within existing agency implementations—not merely an API gateway.

#### 3.4.5 Implementation challenges

Practical challenges to achieving channel-independent business capabilities include:

- **COTS coupling and embedded channel assumptions** - Commercial off-the-shelf (COTS) packages may combine portals, identity, validation, workflow, case management and data. Exposing another entry point into a business capability must preserve controls and logic enforced through the agency’s existing channels. The duality of the software supporting the agency-specific use cases and channels as well as cross-agency business capabilities will need careful planning and design for each unique COTS package. Common patterns are likely, and the ongoing operation and change and release management practices will need to accommodate the architecture.
- **Vendor and commercial constraints** - Supported interfaces, extension points, licensing terms and vendor roadmaps may constrain external invocation. Product-specific adaptations must remain supportable through upgrades rather than create fragile dependencies on the current implementation. The target state architecture requirements must be used as a key input into the procurement of new COTS packages and solutions.
- **Implementation and ongoing costs** - Cross-agency use cases can require configuration, adapters or deeper refactoring, as well as service contracts, security integration, testing and operational support. Bespoke changes for each consumer or journey risk recreating the integration cost the target state seeks to reduce.
- **Funding, priorities and ownership** - The agency funding an enabling change may not capture all the customer or whole-of-government benefits. Investment and operating arrangements need to allocate costs, prioritise shared use cases and distinguish ownership of the customer journey from ownership of agency execution.
- **Semantic and assurance differences** - Agencies may apply different definitions, evidence requirements and rules. External entry points must satisfy the required identity, purpose, authority, consent or delegation controls without bypassing business validation or assuming another agency’s assessment is interchangeable.
- **End-to-end operations and recovery** - Supporting multiple consumers requires agreed capacity, availability, versioning, monitoring and incident responsibilities, together with correlated status, duplicate-safe retries and handling of partial failures, customer notifications and staff intervention.
- **Practical transition** - Existing channels must continue operating while capabilities are progressively separated and exposed. Delivery needs to align with agency investment and platform-renewal opportunities, rather than depending on every agency refactoring its systems before cross-agency journeys can begin.

**COTS bundling and service separation**

A vendor implementation may combine the following components, with varying degrees of coupling:

- Portal
- Business process/workflow
- Business rules
- Case management
- Data

In tightly integrated vendor products, data state and business processes can be difficult to separate from the product. Supporting another channel may therefore require product-specific development for cross-agency use.

The target state asks for another route into agency services, including integrating case-management functions across agencies to support a customer’s journey.

**Can the underlying business capability be invoked independently of the user interface and channel through which it was originally implemented?**

**Multiple entry points and embedded assumptions**

Existing agency implementations may assume that:

- authentication occurs in the vendors portal or frontend and expects a certain type of session to be established for invoking business processes
- customer identity and associated authorisation data is represented using proprietary vendor models
- business rules and actions are dependent on information be captured in a certain way at a certain time, e.g. consent is captured by a particular screen at a given point in an existing process
- business rules and validations occur in the user interface layer
- workflow state is maintained by the portal or case-management application and adding additional processes has the potential to break the existing functionality
- notifications and interactions with the customer are initiated by the application at certain places in existing flows
- staff intervention occurs at points in that journey.

An AoG journey calling an **ACT** interface potentially bypasses some of those assumptions.  Successfully updating agency systems is likely to require decoupling a business capability from its original channel implementation.

Section 6 draws together the shared investment, procurement and operating considerations; these implementation challenges remain specific to exposing agency business capabilities.

#### 3.4.6 Progressive evolution and adaptive delivery

A phased or progressive approach is likely to be required to fully realise the ambitions of the target state with respect to joined up customer journeys across agencies and the ACT / TRANSACT requirements placed on agencies.  This will be true for not only traditional types of integration via APIs but is also likely to be truer for enabling a fabric of communicating AI agents across government services.  The latter has the potential to significantly reduce the cost to serve but is likely to take time for the software vendor market to fully transition to the point where that can be the new reality.  To support the architectural transition:

> **Agency business services should progressively become channel-independent, allowing the same underlying capability to support agency channels, AoG channels and authorised machine-to-machine interactions.**

One way to reduce these challenges and the cost of delivery is to move from separately designing each customer journey to composing services at runtime from reusable agency capabilities.  The long-term goal is for the same agency services to support different channels, with delivery adapting to the customer’s circumstances and the requirements of the authorised interaction.  As COTS platforms and agency implementations mature, AI-enabled orchestration may reduce the need to maintain separate journey logic for agency channels, cross-agency channels and authorised digital intermediaries.  Systems should be able to interpret a request with a defined scope, identify outstanding requirements and assemble a sequence of permitted actions using published service contracts and authoritative agency capabilities.  This flexibility applies to delivery plans and interactions, not to unrestricted changes to eligibility rules, authority or transaction controls.  The direction should guide procurement and platform renewal, with progressive implementation through existing services, supported adapters and governed agent capabilities.

Section 6 sets out the document-wide transition considerations.  Adaptive composition is the target direction, not a prerequisite for every agency to participate.

**Source basis:** GEAG Workshop 3 meeting notes, 24 September 2026, delegated AI actions, service-side authority controls and the separation of application, eligibility, formal decision, record creation and payment responsibilities; Workshop 4 meeting notes and Apply worksheet, 8 October 2026, customer-approved submission, MSD assessment and record creation, stable service endpoints, vendor variation and cost at scale; Workshop 5 meeting notes, 15 October 2026, agency delivery accountability, service semantics, governance, funding and incremental implementation. The GEAG Forum Presentation Combined 20261027 also explores COTS delivery constraints and runtime reasoning. Channel-independent business services, the consolidated COTS challenge analysis and adaptive runtime composition are architectural elaborations of this evidence, not agreed vendor capabilities or a settled deployment design.

### 3.5 Long-running asynchronous transactions

Some agency actions cannot be completed during a single customer interaction.  An application may require additional evidence, a professional’s approval, processing by another organisation or a later fulfilment step.  The customer should be able to leave the interaction and return to reliable information about progress, outstanding requirements and the eventual outcome, without restarting or accidentally submitting the same request twice.  GEAG Workshop 4’s medical-alarm subsidy scenario highlighted that a timely customer experience may depend on source-system and clinical steps that are asynchronous or long-running.  Workshop 5 extended this to services continuing for months, with periodic reviews and changing circumstances.

Across the agency-to-DPI seam, this use case tests the distinction between permission to invoke an operation, durable acceptance for processing and business completion.  It requires persistent transaction references, resumable progress, correlated status and outcome events, duplicate-safe retries, timeouts and clear recovery or escalation responsibilities.  Purpose and authority must remain bound to the work and be re-evaluated at relevant later execution and disclosure points.  Coordination state must be distinguished from the agency’s authoritative application and decision records, and continuity must survive interruptions or system changes.  These requirements build on the GEAG Workshop 4 findings on asynchronous exchange and workflow state, and Workshop 5’s findings on long-running services and lifecycle retention.

**Source basis:** GEAG Workshop 4 meeting notes, 8 October 2026, architecture findings; GEAG Workshop 5 meeting notes, 15 October 2026, customer/service insights and lifecycle findings.

### 3.6 Cross-agency compound service

A compound service brings together several agency and provider capabilities to support a customer outcome that no single organisation can deliver alone.  GEAG Workshop 5 explored this through Anthony’s long-running care plan, combining health, income-support, home-support, safety and equipment services.  The intended experience is a coherent package of support: the customer understands which services are involved, who is responsible, what has been completed and what still needs attention.  The bundle coordinates the journey; it does not replace each organisation’s eligibility rules, formal decisions, operational records or delivery responsibilities.

This use case tests how published service definitions, evidence requirements, governed information access, referrals and business actions can be combined through orchestration, direct participant interaction or a hybrid.  It requires a bounded coordination model covering service participation, dependencies, progress, exceptions and review triggers, without reproducing a complete central customer record.  GEAG Workshop 5 identified the need for persistent coordination but left its placement and weight open: a customer status view, lightweight coordination and fuller cross-agency case management carry different obligations.  The architecture must therefore make ownership, support, retention, recovery and customer communication explicit, rather than assume that every compound service requires a single central orchestrator or case-management platform.

**Source basis:** GEAG Workshop 5 meeting notes, executive summary, architecture findings and KDD-0008, KDD-0086 and KDD-0009.

### 3.7 Notifying change of circumstances

Joined-up services must remain responsive after an initial application or assessment.  A customer’s circumstances, supporting evidence or service status may change, affecting an existing journey or creating a need for reassessment.  Changes can originate with the customer, an agency or a provider.  GEAG Workshop 5 explicitly identified two-way change events as necessary for an evolving service bundle, while Workshop 4 showed how events could communicate progress without carrying all the underlying personal information.  The intended outcome is timely, coordinated follow-up rather than requiring the customer to identify every affected organisation and repeat the same notification.

Across the seam, an event reports that something has happened; it does not itself authorise disclosure of a full record or instruction to change another agency’s decision.  Authorised recipients may use the notification to retrieve the minimum necessary information or invoke a separately authorised reassessment or update capability.  This use case tests common event meaning, provenance, customer and case correlation, subscription scope, current-authority checks, duplicate and stale-event handling, and coordinated customer notifications.  It must also respect differences in agency semantics: a changed fact may be relevant to several services without having the same meaning or consequence in each.  The event and disclosure controls in section 5.3 provide the technical pattern for this business use case.

**Source basis:** GEAG Workshop 4 meeting notes, events and workflow state; GEAG Workshop 5 meeting notes, two-way events and customer communication risks.

### 3.8 Service fulfilment through third-party

An agency’s approval is not necessarily the end of the customer journey: an external provider may need to accept a referral, schedule work and deliver the service.  GEAG Workshop 5 elevated providers to a first-class architecture participant, distinguishing transactional suppliers from trusted professionals who identify needs and help coordinate support.  Its care-plan scenario exposed the risk of referrals becoming “fire-and-forget”, leaving customers and agencies unable to tell whether help was accepted, delayed, declined or delivered.  The intended outcome is closed-loop fulfilment, with clear responsibility from referral through completion and an escalation route when delivery fails.

This use case tests provider discovery and assurance, constrained access to customer information, referral acceptance, scheduling, delivery status and outcome reporting.   Provider accreditation or a contractual relationship does not by itself justify unrestricted information access; each interaction must have the appropriate purpose, authority and scope.  The Workshop 5 direction was that status and completion should normally flow from the provider to the contracting agency and then to the cross-agency coordination view, while alternative participation arrangements remain a design question.  Common contracts and proportionate integration options should allow providers to participate without requiring bespoke connections to every agency or transferring agency decision accountability to the provider.

**Source basis:** GEAG Workshop 5 meeting notes, provider assurance, closed-loop referrals and provider participation decisions.

### 3.9 Reconstruction, audit, correction and redress

A joined-up service must be able to explain what happened when information is disputed, an action fails or a customer challenges an outcome.  The relevant evidence may be distributed across a channel, shared trust services, agencies and providers.  Reconstructing the journey means establishing what was requested, which evidence and rule versions were used, what authority supported each interaction, what information was disclosed and which organisation made or executed each decision.  GEAG Workshop 4 identified interoperable audit evidence and provenance as part of the access model; Workshop 5 raised ownership, correction, retention and the preservation of records through system retirement.

Building on those findings, this use case tests whether correlated records can support investigation and remedy without creating an unrestricted central copy of the customer’s history.  An access-permission record must be distinguished from evidence that an operation actually occurred, and an AI explanation from the authoritative determination it describes.  Correction and redress need named organisational owners and authorised routes to correct source information, review a decision, repair coordination state or address failed fulfilment.  Relevant downstream participants may need notification and reassessment, while the original history remains traceable. The workshops establish important foundations, but the end-to-end correction and redress process remains to be designed rather than treated as a settled workshop outcome.

There are three patterns for managing evidence needed to support this use case.

| Pattern | Description | Strengths | Main concern |
| --- | --- | --- | --- |
| **1. Federated evidence** | Each agency retains its own authoritative records, logs, decisions and provenance. An authorised reconstruction process queries agencies using an explicit **purpose + authority**. | Preserves agency accountability and data sovereignty; avoids creating another large central information store. | Reconstruction across agencies can be slow or incomplete; retention, semantics and correlation need to be consistent enough to reconstruct the journey. |
| **2. Shared evidence / audit store** | Relevant transaction evidence is published into a separate trusted store, ledger or journal designed specifically for audit, correction and redress. Access is governed by purpose and authority. | Makes whole-of-journey reconstruction much easier; provides a durable cross-agency record even if operational systems change. | Creates a highly sensitive concentration of information; raises questions about ownership, legal authority, retention and whether this becomes a de facto central citizen record. |
| **3. Hybrid evidence model** | Agencies retain the authoritative business records, while a shared capability holds **minimal cross-agency evidence** sufficient to discover and reconstruct what happened. Detailed evidence is retrieved from agencies when required. | Balances distributed accountability with cross-government observability; substantially reduces the sensitivity of the shared store. | Requires a defined evidence model, correlation identifiers and reliable agency retention/query capabilities. |

Within the hybrid option 3, there is an architecture that splits the responsibilities across three layers to address viability and feasibility concerns.

| Layer | Responsibility |
| --- | --- |
| **DPI** | Holds the cross-government **journey/transaction header**: global correlation ID, initiating actor, purpose, authority/delegation, participating agency, service/action requested, timestamps and high-level outcomes. |
| **Digital Trust Gateway at each agency seam** | Maintains the **local evidence trail** linking the DPI transaction to calls, decisions, events and systems inside the agency. Acts as an evidence/observability broker. |
| **Agency systems of record** | Retain the detailed authoritative business records, decision evidence, documents, case data and application/system logs. |

**Source basis:** GEAG Workshop 4 meeting notes, access-decision model and provenance; GEAG Workshop 5 meeting notes, care-plan ownership, data copies and enduring records.  The proposed remedy flow is an architectural extension of those findings.

### 3.10 Multi-channel and omni-channel service access

Customers should be able to begin through an agency website, a shared government service or a trusted provider and continue through another supported channel when their needs change or they encounter a blocker.  Multi-channel access provides a choice of entry points; omni-channel access adds continuity between them, so that changing channel does not unnecessarily mean repeating the explanation, evidence or completed steps.  The GEAG workshop synthesis established “no wrong door” as the desired experience, while Workshop 5 retained assisted and provider-mediated routes for customers who do not use a government channel, wallet or personal AI agent.  Workshop 6 feedback also highlighted the need to help customers continue when they become blocked partway through a process.

This use case tests how permitted customer context, evidence references, progress and outstanding work can be handed over without transferring an unrestricted conversation history or assuming that authority carries over unchanged.  The receiving channel must establish the relevant actor, capacity and assurance, and obtain any additional approval required for the next operation.  Essential journey state must not depend solely on one device or channel, and handover should make ownership, customer communication and human escalation clear.  This extends the channel-independence principle in section 2.3: reusable agency capabilities provide the foundation, while continuity, recovery and proportionate trust checks make the customer experience work across channels.

**Source basis:** GEAG workshop synthesis on “no wrong door”; Workshop 5 inclusion and assisted pathways; Workshop 6 notes on support when a customer encounters a blocker.


### 3.11 Security incident and event management

The Digital Trust Gateway and shared DPI capabilities will support coordinated detection, containment and recovery when an agency, provider or participating workload is suspected or confirmed to be compromised. For example, an authorised incident response could ringfence an agency’s participation in cross-agency services, suspending business information flows and actions both into and out of its environment until reinstatement is approved. Gateway ingress and egress policy enforcement points would enforce these restrictions, supported by the PDP’s evaluation of trusted security status and shared identity services’ suspension or revocation of affected credentials and access.

Containment must cover existing sessions, queued deliveries, event subscriptions, file and dataset access, and AI-agent interactions - not only new API requests. Shared DPI services would distribute the containment status, coordinate restrictions across participating gateways, and pause or redirect affected customer journeys. Gateway security telemetry and correlated audit records would support investigation through agency, DPI and third-party Security Operations Centres (SOCs) and Security Information and Event Management (SIEM) platforms. This requires interoperable incident notifications, protected control interfaces, agreed response authority, and tested procedures for restriction and recovery, rather than a single government-wide SOC or SIEM product.

Containment must also be enforceable from unaffected peer gateways and independent infrastructure if the affected gateway cannot be trusted. Restoration would require verified remediation, renewed authorisation and controlled resumption of affected work.

![Security Incident Containment](images/security-incident-containment.png)

| Component | Proposed responsibility |
| --- | --- |
| **Gateway PEPs and protocol adapters** | Block affected inbound and outbound interactions<br><br>Terminate or suspend existing access where supported<br><br>Stop delivery workers, subscriptions and agent-result disclosures.<br><br>Apply restrictions at the appropriate scope, i.e., workload, service, provider or whole agency. |
| **PDP and policy-management services** | Incorporate trusted incident status into access decisions so that otherwise valid purpose and authority cannot override a containment restriction.<br><br>Ensure cached Permit decisions do not bypass newly imposed restrictions. |
| **Shared identity and trust services** | Suspend affected participants or workloads and revoke or constrain credentials and tokens where supported.<br><br>Credential and token revocation complements immediate enforcement. It is not sufficient on its own. |
| **DPI security coordination and service-status capabilities** | Maintain and distribute authenticated, versioned containment status.<br><br>Track enforcement acknowledgements.<br><br>Coordinate restrictions at unaffected peers.<br><br>These are **proposed capabilities requiring explicit design**, not responsibilities automatically supplied by the PDP. |
| **Customer Journey Orchestration** | Stop invoking affected services, preserve resumable journey state, explain interruptions and offer safe alternatives.<br><br>Prevent uncontrolled retries or automatic replay of quarantined work. |
| **Gateway audit and evidence components** | Record incident-related decisions, enforcement outcomes and affected interactions.<br><br>Preserve evidence for the reconstruction process in section 3.9 without unnecessarily collecting complete business payloads centrally. |
| **Agency, DPI and third-party SOC/SIEM services** | Collect and correlate telemetry, detect suspicious activity, investigate and support response decisions.<br><br>Authorised responders - or automation operating under approved playbooks - initiate containment.<br><br>SIEM alerts are not themselves unrestricted commands to disconnect an agency. |


