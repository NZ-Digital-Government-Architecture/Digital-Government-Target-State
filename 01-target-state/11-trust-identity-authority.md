# 11. Trust, identity, and authority

## 11.1 Trust as a foundation for joined-up government

Joined-up digital government depends on people, organisations and systems being able to interact securely across organisational boundaries.

Today, identity, consent, delegation and access arrangements are often established separately by individual agencies. This creates friction for customers, duplicates effort across government and makes it harder to deliver services involving multiple organisations.

The Digital Government Target State (DGTS) establishes a more consistent approach: reusable trust mechanisms enable participants to establish and verify identity, relationships and authority, while accountable agencies and providers retain control over access to their information and services.

Trust is not a single credential, authentication event or central platform. It is a combination of governance, verifiable evidence and enforceable controls that establishes whether a participant or interaction can be relied upon for a defined purpose.

The architecture is guided by four expectations:

- **Trust should be reusable.** Participants should be able to rely on recognised identities, credentials and assurance arrangements without unnecessarily repeating verification.

- **Authority must be specific.** A trusted identity or credential does not automatically confer permission to access information, act for another person or invoke a government service.

- **Assurance should be proportionate.** Verification requirements should reflect the sensitivity, consequence and risk of the interaction, with additional assurance introduced where needed.

- **Accountability remains with the service owner.** Shared trust capabilities support verification and authorisation, but do not replace agency responsibility for controlling access, applying business rules or making formal decisions.

> **ACCEPTED**: Establish interoperable trust, identity and authority mechanisms across government, with purpose-specific authorisation and enforceable controls at accountable service boundaries.


## 11.2 Core trust concepts

The architecture distinguishes several related concepts that must work together to enable trusted interactions.

| **Concept** | **Role in the target architecture** |
| :--- | :--- |
| Trust | Justified confidence that a participant, service or piece of evidence can be relied upon for a defined purpose and under stated conditions. |
| Identity | Establishes who or what is participating, including people, organisations, services and automated agents. |
| Relationship | Establishes how an actor is connected to another person, organisation or service, including representative and provider relationships. |
| Authority | Establishes the lawful or otherwise valid basis for accessing information or performing an action. |
| Consent | Records permission provided by a person where consent is the appropriate basis for an interaction. |
| Delegation | Enables an actor to exercise defined authority on behalf of another, subject to specified scope, conditions and duration. |
| Purpose | Defines why information is accessed or an action performed and constrains its permitted use. |
| Assurance | Establishes the confidence required in identity, evidence and authority, proportionate to the risk of the interaction. |
| Revocation | Enables permissions, credentials or delegated authority to be withdrawn or changed, with relevant changes recognised by relying services. |
| Audit and transparency | Provides evidence of what occurred, under whose authority and for what purpose, supporting accountability, explanation and review. |


These concepts are related but not interchangeable. For example, a verified identity establishes who someone is, but does not necessarily establish their authority to act for another person. Similarly, a valid digital credential provides evidence of a particular claim, but does not automatically establish eligibility for a government service.

Consent is not the universal basis for government information access or service delivery. Authority may arise through legislation, consent, delegation or other lawful arrangements. The architecture must support these different bases without conflating them.

## 11.3 Two complementary trust mechanisms

The DGTS supports two complementary approaches to establishing trust across organisational boundaries.

### 11.3.1 Framework-based trust

Framework-based trust establishes the conditions under which participants, services or evidence can be relied upon.

New Zealand's Digital Identity Services Trust Framework (DISTF) provides an established example. It defines legal, regulatory and accreditation arrangements for digital identity services, enabling relying parties to have confidence in accredited providers and services within their approved scope.

Framework-based trust can support:

- Verification of participants, service identities and credential issuers.

- Recognition of accreditation, assurance levels and trust status.

- Consistent credential verification and lifecycle management.

- Interoperability between participants operating under recognised arrangements.

The DGTS should support established trust frameworks and other appropriately governed arrangements. Importantly, accreditation establishes confidence within a defined scope. It does not automatically establish that a particular interaction is authorised or that evidence satisfies an agency's business requirements.

### 11.3.2 Purpose- and authority-bound access

Purpose- and authority-bound access establishes whether a particular actor may access information or invoke a service capability under defined conditions.

For a protected interaction, the architecture must establish, as appropriate:

- **Who is acting:** The identity of the person, organisation, service or automated agent.

- **On whose behalf:** The relationship or representative capacity in which the actor operates.

- **Under what authority:** The lawful or valid basis for the requested access or action.

- **For what purpose:** The specific service outcome or function being supported.

- **What is permitted:** The requested operation, information scope, duration and applicable conditions.

- **What assurance is required:** The confidence appropriate to the sensitivity and risk of the interaction.

These factors are evaluated against applicable policy and current evidence before access or action is permitted.

Authorisation must be enforced at the accountable service boundary, including restrictions on information disclosure, permitted operations and associated obligations.

Permission to access information does not confer authority to make a business decision. For example, authorisation to request an eligibility assessment does not establish that the applicant qualifies. The accountable agency retains responsibility for applying its authoritative rules and recording the formal outcome.

This approach is consistent with zero-trust security principles: protected interactions require appropriate verification and authorisation regardless of where the request originates.

## 11.4 Supporting different forms of participation

Joined-up services must accommodate different ways in which people interact with government. A person may act independently, receive assistance, participate jointly with others or authorise another person or digital agent to act on their behalf.

The architecture should support four broad participation patterns:

| **Participation pattern** | **Description** | **Illustrative example** |
| :--- | :--- | :--- |
| Direct | A person or organisation interacts on its own behalf. | A person applies for a service themselves. |
| Supported | Another person or service assists while the customer retains relevant decision-making authority. | A whānau member helps someone complete an application. |
| Shared | Multiple parties participate, with responsibilities and approvals determined by the applicable arrangements. | A customer and professional jointly contribute to a service assessment. |
| Representative | An authorised person, organisation or digital agent acts on behalf of another within defined limits. | A legal representative or authorised AI agent performs a permitted action. |


These patterns have different implications for identity, relationships, consent, authority and accountability.

For example, an older person may receive assistance from a family member without transferring authority to make every decision. A legally authorised representative may have broader powers, while an AI agent may be permitted to gather information or prepare an application but not submit it without confirmation.

Delegation is therefore one mechanism for representative participation, not a universal model for all assisted or shared interactions.

The architecture must support appropriate verification, approval, revocation and audit, with assurance proportionate to the interaction. Participation arrangements must also accommodate customers who cannot use digital identity, wallets or automated agents.

## 11.5 Logical trust and authorisation responsibilities

The DGTS requires reusable mechanisms for establishing and verifying trust, alongside enforceable controls at the boundaries of accountable services.

The architecture distinguishes three complementary responsibilities.

| **Responsibility** | **Target-state expectation** |
| :--- | :--- |
| Requesting participant or channel | Establishes the requested interaction and provides relevant identity, relationship, authority, purpose and supporting evidence. |
| Shared trust and policy capabilities | Support verification of identities, credentials, relationships and authority; provide reusable policy, context and assurance mechanisms. |
| Accountable agency or provider | Determines and enforces whether the requested access or action is permitted, applies authoritative business rules and retains responsibility for resulting decisions and records. |


Shared capabilities may support the assembly and verification of the context required for an interaction. They may also provide common policy definitions, decision-support mechanisms and audit services.

However, the receiving agency or provider remains accountable for ensuring that the interaction is authorised and that the permitted scope is enforced.

This requires a logical enforcement model that supports:

- verification of identity, relationships and authority;

- evaluation of purpose, scope, context and applicable policy;

- enforcement of permitted operations and minimum information disclosure;

- recognition of expiry, withdrawal or revocation of authority;

- recording of decisions, obligations and relevant audit evidence; and

- consistent handling of refusal, exceptions and review.

These responsibilities may be implemented through agency-operated, shared, sector-based or federated arrangements.

The precise allocation of policy decision, context assembly, identity mapping and enforcement mechanisms requires further design and validation.

## 11.6 Authorising a protected interaction

Trust must be established and maintained throughout a protected interaction, not treated as a one-off authentication event.

The following lifecycle describes how a request to access protected information or invoke an authoritative service is authorised and executed.

![Architecture diagram](./images/dgts-section-11-image-01.png)

**1. Establish the request and context**

The requesting participant identifies:

- The actor and any represented party.

- The requested information or operation.

- The purpose and supporting authority.

- Relevant identity, relationship and evidence references.

- Applicable scope, duration and conditions.

Shared capabilities may help assemble and verify this context, including binding evidence to the requester, intended recipient, permitted scope and validity period.

Where necessary, authorised identity or context mapping may resolve agency-specific identifiers without creating unnecessary cross-government linkage.

Verified identity, assembled context and a declared purpose do not, by themselves, establish permission.

**2. Evaluate authorisation**

At the accountable service boundary, a Policy Enforcement Point (PEP) validates the request and its supporting context.

A Policy Decision Point (PDP) evaluates the requested operation against applicable policy, verified evidence, current authority and relevant conditions.

The resulting decision establishes what is permitted, including information scope, operations and obligations.

**3. Enforce permitted access**

The service boundary and relevant agency components enforce the authorisation decision.

This includes restricting permitted operations, applying mandatory conditions and limiting disclosure to the minimum information required.

Requests must be refused where required controls cannot be satisfied or enforced.

**4. Execute the authorised operation**

The accountable agency or provider performs the authorised business operation.

Authoritative calculations, eligibility assessments, formal decisions and operational records remain with the responsible organisation.

For long-running interactions, authority may need to be checked again before subsequent actions. An earlier approval or valid signature does not necessarily establish continuing authority.

**5. Record and explain the outcome**

The interaction produces appropriate audit evidence linking the request, applicable policy, authorisation decision and resulting disclosure or action.

Where appropriate, the customer or requester receives an intelligible receipt, explanation or outcome.

These records support transparency, accountability, investigation, correction, review and redress.

**Architecture interpretation**

This lifecycle defines logical responsibilities, not a mandated technical implementation.

PEP and PDP responsibilities may be implemented through different arrangements, provided effective enforcement and accountability are maintained.

## 11.7 Illustrative example: authorised income verification

A receiving agency requests income evidence from Inland Revenue to support an eligibility assessment.

Before releasing information, Inland Revenue must establish:

- Who is requesting the information.

- The person to whom the request relates.

- The authority and purpose supporting the request.

- The permitted information scope.

- The assurance and policy requirements that apply.

The accountable service evaluates and enforces these conditions before providing the authorised response. This illustrates the distinction between establishing trust, authorising access and making a business decision.

Section 13 uses the same scenario to explain how the minimum sufficient information can be selected and exchanged.

## 11.8 Architecture implications and further development

The DGTS establishes the direction for interoperable trust across government. Detailed implementation profiles, capability placement and operating arrangements require further development.

| **Priority** | **Further architecture work** |
| :--- | :--- |
| **Trust and authority profiles** | Define interoperable representations of identity, relationships, authority, purpose, assurance, permitted actions and revocation. |
| **Participation patterns** | Develop reusable mechanisms for direct, supported, shared and representative participation, including appropriate consent and delegation arrangements. |
| **Policy enforcement** | Define common policy semantics, decision evidence, enforcement obligations and conformance expectations across different agency technologies. |
| **Identity and relationship resolution** | Establish privacy-preserving matching and verification approaches without unnecessary linkage or a de facto national customer identifier. |
| **Risk-based assurance** | Define proportionate verification and trust-elevation patterns for interactions of differing sensitivity and consequence. |
| **Operational accountability** | Define audit, revocation, incident response, explanation, customer visibility, review and redress expectations. |


These capabilities should be developed through reusable profiles, reference implementations and practical cross-agency service scenarios.

Detailed design must remain aligned with the wider DGTS architecture for DPI, information exchange, the governed agency service boundary and service interoperability.

Once an interaction is authorised, the architecture must determine what information is required, what it means and how it should be obtained. Section 13 establishes the corresponding information and semantic architecture.
