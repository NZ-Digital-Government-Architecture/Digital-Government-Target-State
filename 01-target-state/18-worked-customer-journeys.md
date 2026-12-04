# 18. Worked customer journeys

## 18.1 Introduction

The Digital Government Target State is ultimately about making government easier for people and businesses to deal with.

The architecture described in the preceding sections establishes the capabilities, responsibilities and standards needed to achieve this. The following journeys bring that architecture to life, illustrating how government services could work together around customer needs rather than organisational boundaries.

The journeys build on scenarios explored through the Government Enterprise Architecture Group (GEAG) workshops during September and October 2026. They progress from straightforward enquiries through personalised advice, applications, authorised information access and complex multi-agency support.

Each journey illustrates three perspectives:

- **Customer experience:** What becomes easier, simpler or more joined up for the person?

- **How the architecture works:** How agencies, channels, Digital Public Infrastructure (DPI) and authorised providers interact to support the outcome.

- **What the journey demonstrates:** The key architectural capabilities, responsibilities and boundaries involved.

The journeys are illustrative target-state scenarios, not descriptions of services currently available or approved implementation designs. Some steps extend beyond those directly tested in the workshops.

Across every journey, agencies and authorised providers retain accountability for their rules, decisions, service delivery and operational records. Shared infrastructure enables trusted interaction and coordination without requiring those responsibilities to be centralised.

## 18.2 Summary of customer journeys

| **Journey** | **Customer outcome** | **Architecture demonstrated** |
| :--- | :--- | :--- |
| 1. Approaching retirement | Understand eligibility and prepare for retirement without navigating multiple agencies. | Authoritative information, AI-assisted guidance, progressive personalisation and purpose-bound access. |
| 2. Emergency recovery support | Access urgent assistance quickly using trusted evidence, with alternatives when digital options are unavailable. | Proactive notification, verified credentials, evidence binding, progressive assurance and accountable decisions. |
| 3. Application using authorised agency access | Complete an application without repeatedly collecting information already held by government. | Authorised agency information access, minimum disclosure, professional evidence and governed service boundaries. |
| 4. Complex multi-agency support | Receive coordinated support from several agencies and providers without managing the connections personally. | Service composition, cross-agency coordination, events, status, bounded state and provider participation. |
| 5. Proactive service opportunity | Be informed of potentially relevant support when circumstances change. | Authoritative events, governed proactive engagement, customer choice and accountable service actions. |


These journeys demonstrate progressively more complex interactions, but they do not represent a mandatory sequence. Each uses only the capabilities and controls appropriate to the customer outcome.

## 18.3 Journey 1: Approaching retirement

**Customer scenario**

Lucy is approaching her 65th birthday and wants to understand whether she qualifies for New Zealand Superannuation, what information she needs and how to apply.

Today, this may require her to find the right government information, interpret eligibility requirements and potentially obtain information from different agencies.

In the target state, Lucy can begin with a simple question through her preferred channel and progressively receive more personalised assistance without unnecessarily repeating information or navigating agency boundaries.

**How the journey works**

| **Stage** | **Customer experience** | **How the architecture works** |
| :--- | :--- | :--- |
| 1. Ask a question | Lucy asks an AI assistant, government website or contact centre whether she might qualify for NZ Super. | The channel discovers authoritative service information and eligibility requirements published by the responsible agency. AI can explain this information but does not independently determine eligibility. |
| 2. Receive personalised guidance | Lucy provides additional information about her age and circumstances to receive more relevant advice. | The service uses customer-provided context to identify applicable requirements. Identity verification is introduced only where necessary. |
| 3. Verify relevant information | Lucy wants to check whether her immigration history satisfies the residence requirements. | With appropriate authority, an approved service requests a narrowly scoped response from the authoritative agency. Identity, purpose and permitted access are verified before information is released. |
| 4. Apply for NZ Super | Lucy proceeds with an application, reusing verified information where appropriate. | The application is submitted to the accountable agency through a governed service interface. The agency applies its authoritative eligibility rules and makes the formal decision. |
| 5. Receive an outcome | Lucy receives a decision, explanation and information about what happens next. | The responsible agency records the decision and provides relevant status and notifications. Shared capabilities support communication and continuity without assuming responsibility for the decision. |


**What this journey demonstrates**

This journey illustrates how government can move from generic information to personalised assistance and formal service delivery, with trust and assurance increasing as required.

The architectural distinction is between AI-assisted guidance and authoritative government decisions.

Government information and service requirements become discoverable and reusable across channels, while protected information access and formal decisions remain controlled by accountable agencies.

**Workshop basis:** GEAG Workshops 1 and 2 explored anonymous and personalised NZ Super enquiries. Application, formal decision and fulfilment stages are illustrative extensions of the target architecture.

![Architecture diagram](./images/dgts-section-18-image-05.png)

Figure 6 - Illustrative customer journey for Approaching retirement

## 18.4 Journey 2: Emergency recovery support

**Customer scenario**

Mei lives in an area affected by severe flooding. She may qualify for emergency financial assistance but is dealing with disruption, uncertainty and potentially limited access to normal services.

Traditionally, she might need to identify available assistance, complete an application and provide documents proving her address, identity and eligibility.

In the target state, Mei can be alerted to potentially available support and use trusted digital evidence to simplify her application, without making access dependent on having a digital wallet or suitable device.

**How the journey works**

| **Stage** | **Customer experience** | **How the architecture works** |
| :--- | :--- | :--- |
| 1. Discover available support | Mei receives a notification that assistance may be available, or discovers it through another channel. | An authorised event or location-based trigger identifies a possible service opportunity. The notification explains why Mei was contacted and does not imply that eligibility has been established. |
| 2. Begin an application | Mei chooses to apply and is shown what information or evidence will be required. | The responsible service publishes its requirements through a governed service description. Application progress can be preserved if the journey is interrupted. |
| 3. Provide trusted evidence | Mei presents a verified address credential from her digital wallet. | The receiving service verifies the credential's issuer, validity, assurance and relationship to Mei. It also establishes whether the address represents the relevant residence or location for the emergency assistance rules. |
| 4. Complete necessary checks | Mei provides additional verification only where required. | Identity and evidence assurance are increased according to the risk of the transaction. The accountable agency checks eligibility, including relevant event, household and duplicate-payment conditions. |
| 5. Receive assistance | Mei receives a decision and, if approved, payment information. | The agency makes and records the formal decision. Payment execution may use a shared capability, while entitlement, payment status and authoritative records remain appropriately accounted for. |
| 6. Use another pathway if needed | If Mei has no wallet, credential, connectivity or bank account, she can still seek assistance. | Assisted, documentary, manual and alternative-payment mechanisms provide access to an authoritative decision, with appropriate verification and review. |


**What this journey demonstrates**

This journey shows how reusable digital evidence can reduce customer effort without weakening trust, eligibility controls or inclusion.

A verified credential is useful evidence, but it does not automatically establish eligibility. Its meaning, source, validity and relationship to the particular person and event must be assessed.

The journey also demonstrates why digital-first service design must accommodate people whose circumstances make digital participation difficult or impossible.

**Workshop basis:** GEAG Workshop 3 tested an emergency recovery supplement using verified address and bank-account credentials. It identified evidence binding, address semantics, progressive assurance, alternative pathways and the separation of eligibility from payment as important architectural considerations.

![Architecture diagram](./images/dgts-section-18-image-06.png)

Figure 7 - Illustrative customer journey for Emergency recovery support

## 18.5 Journey 3: Application using authorised agency access

**Customer scenario**

Anthony is an older person who needs a monitored medical alarm to continue living safely at home.

He may qualify for financial assistance, but the application requires information from several sources, including income information held by Inland Revenue and evidence from his GP.

Today, Anthony or someone supporting him may need to obtain and submit this information separately.

In the target state, the required evidence can be assembled through authorised interactions with the organisations that hold or produce it, reducing unnecessary information handling and repeated effort.

**How the journey works**

| **Stage** | **Customer experience** | **How the architecture works** |
| :--- | :--- | :--- |
| 1. Identify available support | Anthony or his GP identifies a potentially relevant subsidy. | A channel or authorised provider discovers the service, its eligibility requirements and accepted evidence through the governed service catalogue. |
| 2. Begin the application | Anthony starts an application himself or receives assistance from a trusted person or digital agent. | The service establishes the relevant identity, relationship, authority and purpose. Assistance does not automatically confer permission to access information or act on Anthony's behalf. |
| 3. Obtain income evidence | Anthony does not need to collect and upload detailed income records unnecessarily. | Where lawful authority exists, a purpose-bound request is made to Inland Revenue. Its governed service boundary verifies the request and returns the minimum sufficient information or authoritative result. |
| 4. Obtain medical evidence | Anthony's GP provides the required professional assessment. | A governed provider interaction enables relevant clinical evidence to be prepared, approved and supplied. Professional judgement and approval remain with the authorised clinician. |
| 5. Assess the application | Anthony receives an eligibility decision based on the required evidence. | The accountable agency applies its own eligibility rules, records the decision and retains the relevant operational evidence. Neither the channel nor an AI agent substitutes its own determination. |
| 6. Communicate the outcome | Anthony receives an explanation, progress information and any required next steps. | Common service and event contracts support notification, status, exception handling and review without transferring ownership of the underlying records. |


**What this journey demonstrates**

This journey illustrates a fundamental shift from moving information between organisations to obtaining the authoritative evidence or result needed for a particular purpose.

Rather than transferring complete records by default, participating services can exchange verified facts, limited attributes or authoritative calculations.

The architecture separates three responsibilities:

- Establishing whether information access is authorised.

- Providing authoritative information or professional evidence.

- Making the final service decision.

This allows information to be reused safely while preserving the responsibilities of the organisations involved.

**Workshop basis:** GEAG Workshop 4 explored a medical alarm subsidy involving agency information access, GP evidence, customer credentials and AI-assisted application preparation. It reinforced purpose-based authorisation, least-intrusive access and agency accountability.

![Architecture diagram](./images/dgts-section-18-image-07.png)

Figure 8 - Illustrative customer journey for Application using authorised agency access

## 18.6 Journey 4: Complex, multi-agency support

**Customer scenario**

Anthony's circumstances become more complex following a fall and a deterioration in his mobility.

He may now need several forms of support, including medical assessment, income assistance, home modifications, mobility equipment and community-based services.

These services involve different agencies, professionals and providers, each with its own responsibilities, eligibility rules and delivery arrangements.

Today, Anthony or his whānau may need to coordinate multiple applications, referrals and appointments, repeatedly explain his circumstances and follow up when services are delayed.

In the target state, relevant services can be brought together around Anthony's needs, with coordinated referrals, visible progress and clearer responsibility for resolving problems.

**How the journey works**

| **Stage** | **Customer experience** | **How the architecture works** |
| :--- | :--- | :--- |
| 1. Identify the broader need | Anthony discusses his circumstances with his GP or another trusted professional. | Provider-facing service discovery identifies potentially relevant services across agencies, including eligibility requirements, evidence and dependencies. |
| 2. Establish a coordinated approach | Anthony and those supporting him can understand which services may help and what needs to happen. | An authorised coordinator or channel composes a proposed service plan using governed service descriptions. The plan identifies participating services and responsibilities without determining eligibility. |
| 3. Initiate services and referrals | Anthony avoids separately initiating every interaction where appropriate assistance and authority are available. | Governed service interfaces support applications, evidence requests and structured referrals. Each agency or provider applies its own rules, authority and acceptance requirements. |
| 4. Coordinate delivery | Anthony can see which services have been accepted, scheduled, delayed or completed. | Participating organisations publish authoritative status and events. A coordination capability maintains the minimum information needed to track dependencies, progress and outstanding actions. |
| 5. Respond to changes | If a service is delayed or Anthony's circumstances change, the appropriate people can respond. | Relevant events trigger reassessment, notification or escalation. A designated coordinator manages cross-service issues where that responsibility has been assigned. |
| 6. Maintain continuity | Anthony and his whānau have a clearer understanding of the overall support arrangement and who to contact. | A bounded coordination record provides continuity without duplicating detailed agency case records, clinical notes or formal decisions. |


**What this journey demonstrates**

This journey illustrates the difference between connecting individual services and genuinely coordinating a customer outcome.

Technical interoperability alone is insufficient. Joined-up delivery also requires:

- A shared understanding of relevant services and their dependencies.

- Clear responsibilities for referrals, decisions and fulfilment.

- Dependable status and event exchange.

- Appropriate coordination of outstanding actions and exceptions.

- Human support where the complexity of the customer's circumstances requires it.

The level of coordination should reflect the need. Some journeys require only a shared status view, while others may justify active coordination or sustained case management.

The architecture does not assume that one central platform should manage every customer journey. The appropriate coordination model, accountable owner and placement of persistent state remain subject to further design.

**Workshop basis:** GEAG Workshop 5 explored long-running compound services and established direction on service composition, provider participation, coordination state, closed-loop referrals and orchestration versus choreography. It did not settle the placement or operating model for cross-agency coordination.

![Architecture diagram](./images/dgts-section-18-image-08.png)

Figure 9 - Illustrative customer journey for Complex, multi-agency support

## 18.7 Journey 5: Proactive service opportunity

**Customer scenario**

A change in someone's circumstances may create an opportunity to offer a government service before they know it is available.

For example, a person approaching retirement may benefit from timely information about relevant services. Similarly, someone affected by an emergency may need assistance before they have had an opportunity to investigate available support.

In the target state, government could use appropriately authorised events to identify potentially relevant services and offer timely assistance, while preserving customer choice, privacy and accountable decision-making.

**How the journey works**

| **Stage** | **Customer experience** | **How the architecture works** |
| :--- | :--- | :--- |
| 1. Recognise an event | A change in circumstances creates a possible need for government support. | An authoritative event is evaluated against an approved purpose and policy to identify potentially relevant services. |
| 2. Identify an opportunity | The person may receive information about support that could be useful. | A governed service catalogue identifies relevant services and conditions. Any matching or assessment uses only information permitted for that purpose. |
| 3. Offer assistance | The person receives a clear explanation of the opportunity and why they were contacted. | An approved communication mechanism provides a transparent, proportionate notification. Sensitive information and inappropriate disclosure risks are considered. |
| 4. Establish authority to proceed | The person can choose whether and how to engage, where that choice is applicable. | Identity, authority, purpose and information-use requirements are established before protected information is accessed or an action is performed. |
| 5. Complete the service interaction | The person receives assistance through an appropriate channel. | The accountable agency performs any required assessment or decision. Relevant audit, explanation, correction and review arrangements apply. |


**What this journey demonstrates**

This journey illustrates how the DGTS could support a shift from government responding only when customers initiate contact to offering relevant assistance when appropriate.

However, proactive engagement is not the same as automatic entitlement or unrestricted use of government information.

Its application must be governed by clear authority, purpose, customer expectations, information sensitivity and appropriate safeguards.

> **PROPOSED**: Proactive service opportunities were raised during the GEAG workshops but were not explored or validated as a complete end-to-end pattern. The architecture supports further exploration rather than establishing proactive delivery as a universal requirement.


## 18.8 What the journeys demonstrate

Taken together, these journeys illustrate how the Digital Government Target State can progressively change the way government services are discovered, accessed and delivered.

The common architectural proposition is straightforward: Government can provide a more joined-up customer experience without centralising the organisations, information and decisions that underpin it.

Across the journeys, six consistent architectural behaviours emerge.

| **Architecture behaviour** | **What it means in practice** |
| :--- | :--- |
| 1. Start with the customer outcome | Services are discovered and combined around what people need, rather than requiring them to understand government structures. |
| 2. Establish trust proportionately | Identity, authority and assurance increase according to the sensitivity and consequences of the interaction. |
| 3. Reuse authoritative information and evidence | Services obtain the minimum sufficient information, proof or result from trusted sources rather than repeatedly collecting or copying records. |
| 4. Preserve agency accountability | Agencies and authorised providers retain responsibility for their rules, formal decisions, service delivery and operational records. |
| 5. Coordinate where it adds value | Shared contracts, events and bounded coordination state enable continuity and follow-through without requiring universal central orchestration. |
| 6. Design for real-world conditions | Assisted pathways, interruptions, exceptions, recovery, human judgement and review are integral to service delivery, not afterthoughts. |


## 18.9 Implications for implementation

These journeys also highlight that the architecture cannot be realised through shared infrastructure alone. Participating agencies and providers must progressively make their authoritative capabilities available through governed service boundaries, including:

- Discoverable and machine-understandable service descriptions.

- Authoritative information, evidence requirements and applicable rules.

- Secure interfaces for permitted information access and business actions.

- Consistent status, event and exception handling.

- Clear operational ownership, support and recovery arrangements.

Shared DPI capabilities, standards and conformance mechanisms provide the common foundations that make these interactions reusable across government.

The next stage is to prove these patterns through bounded, high-value implementations, working with agencies and providers to validate the technical, legal, operational and customer-experience requirements. These implementations should produce reusable architecture assets and evidence that can guide wider adoption, rather than creating another set of isolated digital services.
