# 6. Target architecture

## 6.1 How the target architecture works

![Architecture diagram](./images/dgts-section-06-image-01.png)
Figure 2 - DGTS logical architecture

The DGTS connects customer interactions with authoritative government services through reusable infrastructure and governed service boundaries.

The logical architecture comprises three complementary layers:

**1. Customer interaction**

People, businesses, representatives and authorised agents discover and access services through agency, all-of-government, assisted and approved non-government channels.

**2. Digital Public Infrastructure**

Reusable capabilities establish trust, enable service discovery, support information exchange and provide common mechanisms for interoperability, policy, events and assurance.

**3. Authoritative service delivery**

Agencies and authorised providers apply domain rules, make formal decisions, fulfil services and maintain operational records.

The governed service boundary connects these layers. It allows channels and authorised participants to discover and invoke agency capabilities without duplicating business logic or transferring accountability.

For example, a customer-facing service may identify that income verification is required and invoke an authorised Inland Revenue capability. Inland Revenue provides the permitted information or result, while the receiving agency remains responsible for its own eligibility decision.

This separation enables services to work together across government while allowing agencies to progressively modernise their underlying systems.

> **DIRECTION**: **The DGTS enables joined-up government through a federated ecosystem of authoritative agencies and providers, connected through common trust, discovery, semantic, policy, event and service contracts.**


## 6.2 Architecture layers

| **Layer** | **Primary role** | **What remains outside its authority** |
| :--- | :--- | :--- |
| **Customer interaction** | Enables people, businesses, representatives and authorised agents to discover, access and progress services through agency, all-of-government, assisted and approved non-government channels. | Channels do not assume authority for agency rules, formal decisions, fulfilment or operational records. |
| **Digital Public Infrastructure** | Provides reusable mechanisms for trust, discovery, semantics, information exchange, policy enforcement, events, selected common services, observability and conformance. | DPI does not become the universal decision-maker, a mandatory central integration hub or the authoritative owner of agency operational information. |
| **Authoritative service delivery** | Applies domain rules, undertakes authorised business operations, makes formal decisions, delivers or commissions services and maintains authoritative records. | Agency authority does not remove obligations to participate through common contracts, standards and assurance requirements. |


## 6.3 Participants in the ecosystem

A participant is an organisation or authorised actor performing a defined role in the digital government ecosystem. Participants include agencies, authorised providers, channel operators, DPI capability operators, representatives and authorised digital agents.

A participant is distinct from the technology it uses. Responsibilities follow the participant’s assigned role, authority and assurance obligations, not the platform through which the interaction occurs.

| **Element** | **Primary role** | **Primary responsibilities** |
| :--- | :--- | :--- |
| **Customers and authorised actors** | Express needs, exercise choices and obtain outcomes. | Provide intent, evidence or authority where required; review and act on information and outcomes. |
| **Agency channels** | Provide direct access to agency services. | Explain services, capture intent, support transactions, present status and provide assisted access and escalation. |
| **All-of-government channels** | Provide joined-up entry points across organisational boundaries. | Discover relevant services, present authoritative information, coordinate governed hand-offs and show cross-service status where appropriate. |
| **Approved non-government channels** | Extend access through trusted intermediaries and customer-preferred environments. | Meet participation requirements, establish authority, use governed interfaces, preserve source and provenance, and escalate appropriately. |
| **DPI capability operators** | Operate reusable mechanisms that support system participation. | Provide dependable capabilities, contracts, support, assurance, versioning, recovery and lifecycle management. |
| **Agencies** | Exercise statutory and domain accountability. | Own rules and authoritative information, make formal decisions, fulfil services, maintain records, and provide review and redress. |
| **Authorised service providers** | Deliver an assigned government service or service role. | Perform the authorised role, retain applicable records, expose required status, and meet assurance and support obligations. |
| **Independent non-government service providers** | Provide services that may contribute to a wider customer outcome but are not government services. | Retain responsibility for their services, terms, decisions and records, while participating through agreed trust and interface arrangements where appropriate. |


## 6.4 Governed interaction boundaries

The DGTS connects independently accountable participants through governed interaction boundaries.

These boundaries establish the common requirements for discovering, trusting, understanding and invoking capabilities across organisational boundaries.

They encompass:

- **Trust and authority:** Establishing who or what is acting and what interactions are permitted.

- **Information and semantics:** Ensuring information is authoritative, understandable and appropriately disclosed.

- **Service interoperability:** Defining how capabilities are discovered, invoked and operated reliably.

- **Assurance:** Demonstrating that participants meet applicable standards, controls and operational obligations.

The DPI–agency seam is a particularly important boundary because it connects reusable system infrastructure with authoritative agency services.

Sections 12–14 define the trust, information and service contracts required at these boundaries.

## 6.5 Cross-cutting architecture concerns

The following concerns apply across all architecture layers and interaction boundaries. They establish system-wide quality expectations rather than separate technology capabilities. Their implementation is addressed through the relevant architecture sections and the quality attributes in Section 17.

| **Concern** | **Target state expectation** |
| :--- | :--- |
| **Privacy and minimum information use** | Information use is purpose-bound, proportionate and minimised. Placement, retention and onward use are explicit. |
| **Security and resilience** | Services and trust mechanisms are protected end to end, with clear degradation, recovery and incident responsibilities. |
| **Digital sovereignty** | Legal jurisdiction, operational control, key dependencies and information placement are understood and appropriately governed. |
| **Accessibility and inclusion** | Digital, assisted and alternative pathways support different abilities, circumstances, devices, credentials and levels of digital confidence. |
| **Semantic integrity** | Services, information, rules and events have governed meaning, provenance, mappings and accountable stewardship. |
| **Observability and audit** | Material interactions can be traced across organisational boundaries without unnecessarily centralising agency operational records. |
| **Support and redress** | Failures have named owners, escalation and recovery paths; customers are not left to resolve cross-agency integration failures themselves. |
| **Conformance and evolution** | Participation is demonstrated through testable profiles and operational evidence, with managed exceptions, compatibility and deprecation. |


The logical architecture establishes the principal participants, layers and boundaries of the target state. The following section explains how these elements support customer journeys that cross organisational and channel boundaries.
