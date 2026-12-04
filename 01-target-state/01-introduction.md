# 1. Introduction

The Digital Government Target State (DGTS) sets the direction for a more joined-up, customer-centred, and sustainable digital government in New Zealand.

It responds to two connected challenges. People and businesses still experience government through organisational boundaries, while agencies continue to invest independently in many similar technologies, platforms and capabilities. This fragmentation increases customer effort, limits interoperability and reuse, and contributes to a digital footprint that is increasingly costly and complex.

Cabinet established the Target State to change this trajectory. It seeks both simpler, joined-up digital services and a smaller, more sustainable government digital footprint, with agency digital investment, procurement and delivery expected to align towards it.

This publication translates that strategic direction into a system-wide architecture. It defines the enduring principles, responsibilities, boundaries, capabilities and interaction patterns needed for government organisations and trusted partners to operate as a coherent digital ecosystem.

The architecture guides decisions rather than prescribing a single implementation. It establishes the outcomes and system conditions government must achieve collectively, while recognising that implementation will vary according to mandate, legislation, risk, maturity, service context and existing technology.

## 1.1 Purpose

The purpose of this architecture is to provide a common basis for agencies and cross-government initiatives to design, invest and deliver towards the DGTS.

It enables agencies, system leaders and delivery teams to:

- **align strategies, roadmaps and investments** with the DGTS;
- **design around customer outcomes**, including journeys that cross organisational boundaries;
- **preserve clear authority and accountability**, for statutory functions, domain rules, formal decisions, service fulfilment and operational records;
- **reuse common capabilities, Digital Public Infrastructure (DPI) and existing system assets** where these provide greater system value than repeated agency-specific solutions;
- **design for interoperability** through common trust, service, information, semantic, event and interface contracts;
- **determine appropriate capability placement**, including common, shared, clustered, federated and agency-specific provision;
- **apply consistent architecture governance, investment and conformance expectations**; and
- **support progressive transition**, recognising that agencies start from different levels of maturity and capability.

## 1.2 Scope and audience

This architecture takes an all-of-government, ecosystem view. It focuses on the architecture required where customers, agencies, shared government capabilities and authorised providers interact to deliver digital public services.

It covers:

- customer and service experience across agency, all-of-government, assisted and approved non-government channels;
- Digital Public Infrastructure as reusable foundations for trust, discovery, interoperability, exchange and selected common services;
- agency domain responsibilities for authoritative information, rules, decisions, services and operational records;
- the governed interfaces through which channels, DPI, agencies and providers interact;
- trust, identity, relationships, authority, consent, delegation and reusable evidence;
- common and reusable capabilities where coordinated provision creates demonstrable public value;
- architecture principles, patterns and decision criteria for investment and implementation; and
- participation, conformance and transition expectations.

The primary audience is agency Chief Digital and Information Officers, Chief Architects and enterprise architects, digital investment and governance bodies, cross-government service delivery leaders, delivery partners and suppliers.

The DGTS architecture does not:

- prescribe a single technology stack or product;
- require wholesale replacement of agency systems;
- transfer agencies' statutory responsibilities or accountability;
- require every reusable capability to be centrally built, hosted or operated; or
- prevent justified agency or sector variation.

Agency implementation may remain federated where appropriate, provided that required system-level outcomes, contracts, standards and conformance obligations are met.

## 1.3 Architecture status and how to interpret it

This publication is a directional target architecture with progressively maturing detail.

It distinguishes settled architecture direction from areas requiring further evidence, design or decision. This allows the architecture to guide investment and delivery now without presenting emerging implementation choices as settled commitments.

| Status | Meaning | How it should be used |
|:---|:---|:---|
| **Accepted** | A core architecture position supported by the available evidence and endorsed as part of the target state. | Treat as a target-state requirement or guardrail. |
| **Direction** | An agreed direction for the target state, although aspects of scope, sequencing or implementation remain to be resolved. | Use to shape strategies, investments and solution boundaries. |
| **Proposed** | A recommended architecture response requiring further validation, evidence or endorsement. | Test through thin slices, targeted design and review. |
| **Open** | A material architecture question for which more than one viable option remains. | Do not assume a universal solution until a decision is recorded. |

Accepted and Direction positions should guide decisions now. Proposed and Open positions identify where further work is required; they do not make the surrounding architecture optional.

Status applies to the architecture position, not necessarily to a particular technology or delivery model. For example, the architecture may require interoperable trust or governed service interfaces while leaving the product, hosting arrangement and physical implementation open.

## 1.4 Release notes

>[!CAUTION]
>**Working Draft | Open for feedback**
>This December 2026 release is an Working Draft, published to support agency engagement, consultation and feedback.
>It represents an evolving architectural direction, not approved government policy or a formally endorsed product. Further refinement is expected as agencies review the architecture and contribute their perspectives.

This release develops the February 2026 conceptual architecture into a more substantive definition of the logical Digital Government Target State.

It retains the original intent of simpler, joined-up services and greater reuse across government, while refining how those outcomes should be achieved. In particular, it strengthens the federated architecture model:

- agencies and authorised providers remain accountable for their domain services, rules, decisions and operational records;
- common trust, discovery, semantic, policy, service and event contracts enable dependable interaction across organisational boundaries; and
- reusable DPI supports those interactions without requiring all services, information, processing or coordination to be centralised.

The architecture has been materially informed by the GEAG architecture workshop series. The workshops tested the emerging architecture against progressively more complex customer journeys, from anonymous enquiry and personalised advice through credential-based application, agency information access and complex multi-agency coordination. They were used to test proposed design decisions, expose gaps and trade-offs, identify reusable patterns and inform implementation priorities.

The findings support a shift away from binary "centralised or federated" choices towards deliberate, capability-by-capability placement within a governed federation.

This release supersedes the February 2026 conceptual architecture where the two differ. It is the current architecture baseline, subject to the status assigned to each architecture position.

It defines logical responsibilities, boundaries and participation expectations. It is not a detailed solution design, a procurement specification for one platform, or a commitment that every reusable capability will be centrally built or operated.

## 1.5 Future releases

The DGTS is a living architecture. Its enduring direction should remain stable, while detailed architecture evolves through delivery evidence, policy and legal work, agency implementation, changing technology and emerging standards. This is consistent with the Cabinet-endorsed approach: the Target State is intended to evolve as technology and opportunities change and be maintained as a rolling five-year direction.

This release establishes the core logical architecture and its principal responsibility boundaries. Subsequent releases should progressively convert that direction into more detailed, testable and reusable architecture assets rather than attempting to resolve every issue through documentation alone.

Priority areas for further development include:

- security and resilience architecture, in partnership with the Government Security Lead (NCSC);
- trust, identity, authority and participation profiles;
- DPI information and state architecture;
- service, information and semantic interoperability;
- reusable DPI-to-agency interaction profiles;
- cross-agency coordination patterns and operating responsibilities; and
- agency participation, conformance tests, reference implementations and managed exception.

Future refinement does not make the current architecture optional. Accepted and Direction positions should continue to guide decisions while further work resolves Proposed and Open positions.

## 1.6 How agencies should use this architecture

Agencies should use the DGTS architecture as a reference point throughout strategy, investment, procurement, architecture, delivery and assurance.

Alignment means demonstrating how an initiative contributes to the Target State and complies with relevant architecture positions. It does not require every agency to use identical technologies or delivery models.

- **Strategy and roadmaps:** Identify how agency direction contributes to DGTS outcomes, where it depends on common capabilities or other participants, and where material conflicts or exceptions need to be resolved.

- **Investment:** Assess customer outcomes, reuse, interoperability and capability placement before committing to bespoke capability. Prefer existing or planned system assets where they meet the required outcome.

- **Architecture and design:** Apply the architecture principles, responsibility boundaries, patterns and participation requirements to new or materially changed services.

- **Procurement:** Translate DGTS requirements into commercial obligations, including open interfaces, interoperability, portability, conformance evidence, sustainable operation and credible exit arrangements.

- **Assurance:** Demonstrate alignment through evidence. Show conformance with Accepted and Direction positions, identify material departures explicitly and manage exceptions through the agreed governance process.

- **Delivery and transition:** Bring services and platforms progressively into alignment as they are changed, renewed or connected. Agencies do not need to replace existing systems before participating; governed interfaces, adapters and managed enablement can support transition.

- **Reuse and contribution:** Reuse proven government assets and patterns where appropriate, and contribute reusable interfaces, mappings, tests and implementation assets back to the shared architecture baseline.

Legitimate variation may be required because of legislation, risk, domain needs, service context or existing investment. Material departures should be explicit, evidence-based and managed through the architecture exception process rather than becoming unexamined divergence.
