# 10. Agency domain architecture

## 10.1 Role of the agency domain

Agency domains are where government responsibilities become operational. They provide the authoritative services, information, rules, decisions and records on which joined-up government depends.

The DGTS does not transfer these responsibilities to shared infrastructure or customer channels. Instead, it establishes how selected agency capabilities can participate safely in the wider ecosystem.

Section 11.2 identifies the responsibilities retained within agency domains, while subsequent subsections explain how agencies progressively expose and operate those capabilities.

> **ACCEPTED**: Agencies remain accountable for their statutory functions, domain rules, authoritative information, formal decisions, service fulfilment and operational records. They participate in the DGTS by exposing selected authoritative capabilities through stable, governed service boundaries rather than exposing internal systems or transferring domain accountability.


## 10.2 Responsibilities retained within agency domains

The following responsibilities remain with the accountable agency or authorised provider.

| **Responsibility** | **Target state expectation** |
| :--- | :--- |
| Statutory functions and policy interpretation | Interpret and exercise the organisation’s mandate, legislation and applicable policy. |
| Authoritative information | Maintain accountable ownership, meaning, quality, provenance, currency, correction and lifecycle of domain information. |
| Domain rules | Own, approve, version and assure rules used to calculate or determine domain outcomes. |
| Formal decisions | Make and record eligibility, entitlement, compliance and other formal determinations within the agency’s authority. |
| Operational records | Maintain authoritative evidence, transactions, decisions, case history and service delivery records. |
| Service fulfilment | Deliver, commission or oversee the services for which the organisation is accountable. |
| Judgement and exceptions | Retain authorised human or professional judgement where deterministic rules are insufficient. |
| Review and redress | Provide correction, explanation, review, appeal, complaint and escalation mechanisms. |
| Operational resilience | Maintain service capacity, continuity, recoverability, security and operational support. |


Channels, coordinators and DPI capabilities may support customer interaction, trust, discovery, evidence exchange and service coordination. They do not acquire these responsibilities merely because they facilitate the interaction.

Authority transfers only where there is an explicit lawful basis, such as legislation, delegation, contractual assignment or another valid authority mechanism.

## 10.3 The governed agency service boundary

The principal architectural change for agencies is to make selected authoritative capabilities available through stable, governed service interfaces.

Rather than requiring other participants to understand or integrate directly with internal applications, agencies expose business capabilities that deliver defined outcomes, such as verifying evidence, assessing eligibility, accepting applications or reporting service status.

Each exposed capability must establish:

- **What it does:** Its purpose, supported operations, authoritative results and accountable owner.

- **How it is used:** The required identity, authority, purpose, evidence and permitted interactions.

- **What information means:** Relevant definitions, provenance, currency and assurance requirements.

- **How it behaves:** Availability, acknowledgements, status, errors, recovery and support arrangements.

- **How conformance is demonstrated:** Applicable standards, service contracts, security controls and test evidence.

Agencies remain responsible for their underlying rules, decisions, systems and operational records.

The boundary may be implemented directly by an agency, through a sector capability or using a managed participation service. What matters is consistent externally observable behaviour, not identical internal technology.

This enables existing agency systems to participate in joined-up government while supporting progressive modernisation and reuse across multiple channels.

> **ACCEPTED**: Each participating agency must provide a stable, governed boundary through which approved participants can discover and invoke selected authoritative capabilities. The boundary may be agency-operated, sector-enabled or provided through a managed participation service.


## 10.4 Minimum agency participation profile

The minimum profile should be expressed around the service, rather than expecting every agency to reach one uniform level of technology maturity.

Every priority service should provide:

| **Requirement** | **Minimum expectation** |
| :--- | :--- |
| Accountability | Named owners for the service, authoritative information, rules, decisions and operational records. |
| Service description | Machine-understandable purpose, outcome, accountable provider, lifecycle and supported interactions. |
| Semantics | Defined meaning for relevant services, information, evidence and events, with mappings to applicable shared concepts. |
| Evidence requirements | Required facts or proofs, accepted evidence and issuers, assurance and freshness requirements, and permitted alternatives. |
| Trust and enforcement | Controls for identity, relationship, authority, purpose, assurance, context, minimum disclosure and audit. |
| Interaction contracts | Relevant DISCOVER, READ / QUERY, ACT / TRANSACT and NOTIFY / EVENT contracts. |
| Customer protection | Explanation, accessibility, alternative pathways, correction, review and redress where applicable. |
| Conformance evidence | Contract tests, semantic mappings, privacy and security evidence, operational measures and explicitly managed exceptions. |
| Operational readiness | Demonstrated capacity, availability, timeliness, status, error handling, recovery and support arrangements appropriate to the service, consistent with Section 14. |


A service provides only those interaction classes required by its role. Not every agency service needs every interaction type.

For example:

- an authoritative public-information service may require DISCOVER and READ;

- an eligibility service may require DISCOVER, READ and ACT;

- a long-running application service may additionally require EVENT/STATUS; and

- a provider-delivered service may require closed-loop referral and fulfilment status.

> **DIRECTION**: Priority agency services must meet a common, outcome-based participation baseline. Agencies may use different technologies and operating models, but externally observable behaviour and evidence must conform to applicable DGTS profiles.


## 10.5 Enable existing systems progressively

Agencies should establish conformant service, information, event and trust boundaries as priority services are changed, renewed or connected to the wider ecosystem.

Transition options may include:

- service façades around legacy applications;

- read-side or query stores;

- purpose-specific information products;

- semantic views;

- governed service, messaging and event façades;

- sector integration services;

- shared gateways; and

- managed participation services.

For example, a legacy benefit system that cannot safely sustain a large increase in cross-channel queries does not need to be immediately replaced. A governed read-side service could expose a limited set of authoritative facts with explicit freshness, provenance and capacity expectations while the underlying platform is progressively modernised.

Transition components must:

- preserve authoritative meaning and provenance;

- make freshness, quality and known limitations explicit;

- protect systems of record from uncontrolled demand;

- preserve transactional integrity;

- have accountable ownership and operational support; and

- have an explicit lifecycle, modernisation and retirement path.

These are transitional enablement choices, not permanent exemptions from target state conformance.

## 10.6 Participation models for different agency contexts

The target state deliberately avoids requiring every agency to establish identical integration, trust and platform capability.

Agencies may satisfy the participation profile through different operating models.

| **Participation model** | **Appropriate where** |
| :--- | :--- |
| Agency-operated | The agency has the scale, specialist requirements and enduring capability to operate its own conformant service boundary. |
| Sector-enabled | Several participants share domain standards, suppliers or platforms and can use a common sector integration, semantic, event or gateway capability. |
| Managed participation | A shared government or commercial service can provide adapters, gateway functionality, conformance tooling, onboarding and operational support more effectively than separate agency implementations. |
| Hybrid | The agency retains some specialised capabilities while consuming shared or sector services for others. |


The choice of operating model does not alter the agency's statutory accountability for its rules, decisions, records or service outcomes. It changes how the supporting participation capability is provided.

This distinction is particularly important for smaller agencies. GEAG workshops reinforced that agencies have materially different levels of capability and that smaller organisations may require shared services, reference implementations and prescriptive implementation support rather than being expected to reproduce equivalent architecture independently.

That is also consistent with the wider Cabinet direction: the centre establishes and manages common capabilities and supports system delivery, while agencies remain the core delivery engine.

## 10.7 Agency implications and next steps

Agency participation in the DGTS does not require wholesale replacement of existing systems. It requires agencies to progressively make selected authoritative capabilities discoverable, accessible and dependable through governed interfaces.

Agencies should begin by:

- Identifying priority services that contribute to joined-up customer outcomes.

- Confirming accountable owners for their information, rules, decisions and operational records.

- Assessing existing interfaces and participation capabilities against the DGTS baseline.

- Identifying opportunities to reuse common, sector or managed capabilities.

- Aligning planned investment and modernisation with the required service contracts and conformance expectations.

The priority is to make existing authoritative capabilities reusable, while progressively modernising the systems behind them.

Agency participation requires more than exposing service interfaces. Protected interactions must establish who is acting, under what authority and for what purpose. The following section defines the trust and authorisation architecture.
