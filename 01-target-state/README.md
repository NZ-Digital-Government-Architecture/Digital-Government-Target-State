## Executive summary

New Zealanders should not have to understand how government is organised to access the services they need. Yet fragmented services, repeated information requests and disconnected processes continue to place the burden of integration on customers. At the same time, duplicated digital investment increases cost and complexity across government.

The Digital Government Target State (DGTS) addresses these challenges through a federated architecture that enables government services to work together around customer needs, while preserving the statutory responsibilities and accountability of individual agencies.

The architecture establishes three complementary directions:

- **Authoritative at the edge:** Agencies and authorised providers retain accountability for their services, information, rules, decisions and operational records.
- **Standardised at the centre:** Common standards, Digital Public Infrastructure (DPI) and reusable capabilities enable trusted, interoperable interactions across government.
- **Joined up around customer outcomes:** Services can be discovered, accessed and coordinated across organisational boundaries, reducing the effort required of customers.

The fundamental shift is from connecting agency systems through bespoke arrangements to exposing authoritative government capabilities through common, governed service interfaces.

For agencies, this means progressively making priority services and information available for reuse, adopting common interoperability and trust standards, and aligning investment and modernisation with the wider government direction.

This publication establishes the logical architecture and its principal decisions, responsibilities and boundaries. It provides a common foundation for agency planning and investment, while identifying the implementation choices that will be resolved through further cross-agency design and practical delivery.

![DGTS High Level Logical Architecture](images/dgts-high-level-logical-architecture.png)

*Figure 1: High-level DGTS logical architecture*

## Document status and authority

| Attribute | Description |
|---|---|
| **Release** | December 2026 |
| **Status** | Publication draft for agency review and feedback |
| **Architecture horizon** | Rolling five-year target state |
| **Intended audience** | Public service agencies, delivery partners, suppliers and interested members of the public |
| **Accountable owner** | Government Digital Delivery Agency |
| **Architecture stewardship** | GDDA with the Government Enterprise Architecture Group |
| **Supersedes** | February 2026 DGTS conceptual architecture |
| **Proposed next release** | March 2027 |
| **Classification** | Working draft prepared for external publication |

>[!CAUTION]
>**Working Draft | Open for feedback**
>This December 2026 release is an Working Draft, published to support agency engagement, consultation and feedback.
>It represents an evolving architectural direction, not approved government policy or a formally endorsed product. Further refinement is expected as agencies review the architecture and contribute their perspectives.

## Contents

- [1. Introduction](01-introduction.md)
  - [1.1 Purpose](01-introduction.md#11-purpose)
  - [1.2 Scope and audience](01-introduction.md#12-scope-and-audience)
  - [1.3 Architecture status and how to interpret it](01-introduction.md#13-architecture-status-and-how-to-interpret-it)
  - [1.4 Release notes](01-introduction.md#14-release-notes)
  - [1.5 Future releases](01-introduction.md#15-future-releases)
  - [1.6 How agencies should use this architecture](01-introduction.md#16-how-agencies-should-use-this-architecture)

- [2. Why this matters for New Zealand](02-why-this-matters.md)
  - [2.1 The case for change](02-why-this-matters.md#21-the-case-for-change)
  - [2.2 What better looks like for people and businesses](02-why-this-matters.md#22-what-better-looks-like-for-people-and-businesses)
  - [2.3 What better looks like for agencies and service providers](02-why-this-matters.md#23-what-better-looks-like-for-agencies-and-service-providers)
  - [2.4 What better looks like for the government system](02-why-this-matters.md#24-what-better-looks-like-for-the-government-system)
  - [2.5 What fundamentally changes](02-why-this-matters.md#25-what-fundamentally-changes)
  - [2.6 Outcomes and measures](02-why-this-matters.md#26-outcomes-and-measures)

- [3. Architecture Direction](03-architecture-direction.md)
  - [3.1 The architecture direction](03-architecture-direction.md#31-the-architecture-direction)
  - [3.2 What this means in practice](03-architecture-direction.md#32-what-this-means-in-practice)
  - [3.3 Important distinctions](03-architecture-direction.md#33-important-distinctions)
  - [3.4 Core architecture decisions](03-architecture-direction.md#34-core-architecture-decisions)
  - [3.5 Applying the architecture direction](03-architecture-direction.md#35-applying-the-architecture-direction)

- [4. Architecture Principles](04-architecture-principles.md)
  - [4.1 Purpose and application](04-architecture-principles.md#41-purpose-and-application)
  - [4.2 Principles](04-architecture-principles.md#42-principles)
  - [4.3 Applying the principles to decisions](04-architecture-principles.md#43-applying-the-principles-to-decisions)

- [5. How to read the target architecture](05-reading-the-architecture.md)
  - [5.1 Purpose of this part](05-reading-the-architecture.md#51-purpose-of-this-part)
  - [5.2 Logical architecture and physical implementation](05-reading-the-architecture.md#52-logical-architecture-and-physical-implementation)
  - [5.3 How status statements should be interpreted](05-reading-the-architecture.md#53-how-status-statements-should-be-interpreted)

- [6. Target architecture](06-target-architecture.md)
  - [6.1 How the target architecture works](06-target-architecture.md#61-how-the-target-architecture-works)
  - [6.2 Architecture layers](06-target-architecture.md#62-architecture-layers)
  - [6.3 Participants in the ecosystem](06-target-architecture.md#63-participants-in-the-ecosystem)
  - [6.4 Governed interaction boundaries](06-target-architecture.md#64-governed-interaction-boundaries)
  - [6.5 Cross-cutting architecture concerns](06-target-architecture.md#65-cross-cutting-architecture-concerns)

- [7. Customer and service architecture](07-customer-service-architecture.md)
  - [7.1 Introduction](07-customer-service-architecture.md#71-introduction)
  - [7.2 Core concepts](07-customer-service-architecture.md#72-core-concepts)
  - [7.3 Service composition](07-customer-service-architecture.md#73-service-composition)
  - [7.4 Meeting the customer where they are](07-customer-service-architecture.md#74-meeting-the-customer-where-they-are)
  - [7.5 Continuity without excessive transfer](07-customer-service-architecture.md#75-continuity-without-excessive-transfer)
  - [7.6 Inclusion and assisted participation](07-customer-service-architecture.md#76-inclusion-and-assisted-participation)
  - [7.7 Customer control and transparency](07-customer-service-architecture.md#77-customer-control-and-transparency)

- [8. Federated responsibilities and capability placement](08-federated-responsibilities.md)
  - [8.1 Allocation of responsibilities](08-federated-responsibilities.md#81-allocation-of-responsibilities)
  - [8.2 Federation creates reciprocal obligations](08-federated-responsibilities.md#82-federation-creates-reciprocal-obligations)
  - [8.3 Capability placement](08-federated-responsibilities.md#83-capability-placement)
  - [8.4 Placement options](08-federated-responsibilities.md#84-placement-options)
  - [8.5 Decision rule](08-federated-responsibilities.md#85-decision-rule)

- [9. Digital Public Infrastructure](09-digital-public-infrastructure.md)
  - [9.1 What is Digital Public Infrastructure?](09-digital-public-infrastructure.md#91-what-is-digital-public-infrastructure)
  - [9.2 DPI capability model](09-digital-public-infrastructure.md#92-dpi-capability-model)
  - [9.3 Information and state in DPI](09-digital-public-infrastructure.md#93-information-and-state-in-dpi)
  - [9.4 Cross-agency coordination state](09-digital-public-infrastructure.md#94-cross-agency-coordination-state)
  - [9.5 Supporting different interaction patterns](09-digital-public-infrastructure.md#95-supporting-different-interaction-patterns)
  - [9.6 Operating DPI as enduring infrastructure](09-digital-public-infrastructure.md#96-operating-dpi-as-enduring-infrastructure)

- [10. Agency domain architecture](10-agency-domain-architecture.md)
  - [10.1 Role of the agency domain](10-agency-domain-architecture.md#101-role-of-the-agency-domain)
  - [10.2 Responsibilities retained within agency domains](10-agency-domain-architecture.md#102-responsibilities-retained-within-agency-domains)
  - [10.3 The governed agency service boundary](10-agency-domain-architecture.md#103-the-governed-agency-service-boundary)
  - [10.4 Minimum agency participation profile](10-agency-domain-architecture.md#104-minimum-agency-participation-profile)
  - [10.5 Enable existing systems progressively](10-agency-domain-architecture.md#105-enable-existing-systems-progressively)
  - [10.6 Participation models for different agency contexts](10-agency-domain-architecture.md#106-participation-models-for-different-agency-contexts)
  - [10.7 Agency implications and next steps](10-agency-domain-architecture.md#107-agency-implications-and-next-steps)

- [11. Trust, identity, and authority](11-trust-identity-authority.md)
  - [11.1 Trust as a foundation for joined-up government](11-trust-identity-authority.md#111-trust-as-a-foundation-for-joined-up-government)
  - [11.2 Core trust concepts](11-trust-identity-authority.md#112-core-trust-concepts)
  - [11.3 Two complementary trust mechanisms](11-trust-identity-authority.md#113-two-complementary-trust-mechanisms)
    - [11.3.1 Framework-based trust](11-trust-identity-authority.md#1131-framework-based-trust)
    - [11.3.2 Purpose- and authority-bound access](11-trust-identity-authority.md#1132-purpose--and-authority-bound-access)
  - [11.4 Supporting different forms of participation](11-trust-identity-authority.md#114-supporting-different-forms-of-participation)
  - [11.5 Logical trust and authorisation responsibilities](11-trust-identity-authority.md#115-logical-trust-and-authorisation-responsibilities)
  - [11.6 Authorising a protected interaction](11-trust-identity-authority.md#116-authorising-a-protected-interaction)
  - [11.7 Illustrative example: authorised income verification](11-trust-identity-authority.md#117-illustrative-example-authorised-income-verification)
  - [11.8 Architecture implications and further development](11-trust-identity-authority.md#118-architecture-implications-and-further-development)

- [12. Information, data and semantics](12-information-data-semantics.md)
  - [12.1 Information in a federated government](12-information-data-semantics.md#121-information-in-a-federated-government)
  - [12.2 Purpose-specific information access and exchange](12-information-data-semantics.md#122-purpose-specific-information-access-and-exchange)
    - [12.2.1 Selecting the least-intrusive mechanism](12-information-data-semantics.md#1221-selecting-the-least-intrusive-mechanism)
    - [12.2.2 Illustrative example: authoritative income verification](12-information-data-semantics.md#1222-illustrative-example-authoritative-income-verification)
  - [12.3 Semantic interoperability](12-information-data-semantics.md#123-semantic-interoperability)
    - [12.3.1 Authoritative meaning and shared concepts](12-information-data-semantics.md#1231-authoritative-meaning-and-shared-concepts)
    - [12.3.2 Semantic governance and stewardship](12-information-data-semantics.md#1232-semantic-governance-and-stewardship)
  - [12.4 Information quality, provenance and lifecycle](12-information-data-semantics.md#124-information-quality-provenance-and-lifecycle)
  - [12.5 Information persistence, transfer and accountability](12-information-data-semantics.md#125-information-persistence-transfer-and-accountability)
  - [12.6 Architecture implications and further development](12-information-data-semantics.md#126-architecture-implications-and-further-development)

- [13. Service interoperability and the DPI-agency seam](13-service-interoperability.md)
  - [13.1 Making federation operational](13-service-interoperability.md#131-making-federation-operational)
  - [13.2 The logical interoperability boundary](13-service-interoperability.md#132-the-logical-interoperability-boundary)
  - [13.3 Outcome-oriented service capabilities](13-service-interoperability.md#133-outcome-oriented-service-capabilities)
  - [13.4 Four classes of service interaction](13-service-interoperability.md#134-four-classes-of-service-interaction)
    - [13.4.1 Reading information versus invoking an action](13-service-interoperability.md#1341-reading-information-versus-invoking-an-action)
    - [13.4.2 Events and service status](13-service-interoperability.md#1342-events-and-service-status)
  - [13.5 Common contracts make interoperability dependable](13-service-interoperability.md#135-common-contracts-make-interoperability-dependable)
    - [13.5.1 Service contract model](13-service-interoperability.md#1351-service-contract-model)
    - [13.5.2 Machine-understandable service descriptions](13-service-interoperability.md#1352-machine-understandable-service-descriptions)
    - [13.5.3 Evidence and invocation conditions](13-service-interoperability.md#1353-evidence-and-invocation-conditions)
  - [13.6 Operational interoperability across organisational boundaries](13-service-interoperability.md#136-operational-interoperability-across-organisational-boundaries)
    - [13.6.1 Timely outcomes do not always require real-time integration](13-service-interoperability.md#1361-timely-outcomes-do-not-always-require-real-time-integration)
    - [13.6.2 Managing failures across agencies](13-service-interoperability.md#1362-managing-failures-across-agencies)
  - [13.7 Interoperability assurance and further development](13-service-interoperability.md#137-interoperability-assurance-and-further-development)

- [14. AI and automated interaction](14-ai-automated-interaction.md)
  - [14.1 AI-enabled interaction and service composition](14-ai-automated-interaction.md#141-ai-enabled-interaction-and-service-composition)
  - [14.2 How AI participates in the target architecture](14-ai-automated-interaction.md#142-how-ai-participates-in-the-target-architecture)
  - [14.3 Illustrative AI capability architecture](14-ai-automated-interaction.md#143-illustrative-ai-capability-architecture)
  - [14.4 Separating AI reasoning from authoritative execution](14-ai-automated-interaction.md#144-separating-ai-reasoning-from-authoritative-execution)
  - [14.5 Making agency capabilities usable by AI](14-ai-automated-interaction.md#145-making-agency-capabilities-usable-by-ai)
  - [14.6 Shared and federated AI capabilities](14-ai-automated-interaction.md#146-shared-and-federated-ai-capabilities)
  - [14.7 Trusted AI agents and automated actions](14-ai-automated-interaction.md#147-trusted-ai-agents-and-automated-actions)
  - [14.8 AI assurance, transparency and human oversight](14-ai-automated-interaction.md#148-ai-assurance-transparency-and-human-oversight)
  - [14.9 Architecture implications and further development](14-ai-automated-interaction.md#149-architecture-implications-and-further-development)

- [15. Joined-up coordination and compound services](15-joined-up-coordination.md)
  - [15.1 Coordinating services around customer outcomes](15-joined-up-coordination.md#151-coordinating-services-around-customer-outcomes)
  - [15.2 Service composition and coordination](15-joined-up-coordination.md#152-service-composition-and-coordination)
    - [15.2.1 Coordination patterns](15-joined-up-coordination.md#1521-coordination-patterns)
  - [15.3 Proportionate coordination](15-joined-up-coordination.md#153-proportionate-coordination)
    - [15.3.1 Coordination tiers](15-joined-up-coordination.md#1531-coordination-tiers)
  - [15.4 Coordination responsibilities and accountability](15-joined-up-coordination.md#154-coordination-responsibilities-and-accountability)
    - [15.4.1 Frontline providers as participants](15-joined-up-coordination.md#1541-frontline-providers-as-participants)
  - [15.5 Coordination state and information boundaries](15-joined-up-coordination.md#155-coordination-state-and-information-boundaries)
    - [15.5.1 Placement of coordination state](15-joined-up-coordination.md#1551-placement-of-coordination-state)
  - [15.6 Events, referrals and service continuity](15-joined-up-coordination.md#156-events-referrals-and-service-continuity)
    - [15.6.1 Closed-loop referrals](15-joined-up-coordination.md#1561-closed-loop-referrals)
    - [15.6.2 Managing dependencies and exceptions](15-joined-up-coordination.md#1562-managing-dependencies-and-exceptions)
  - [15.7 Illustrative example: coordinated support to remain living at home](15-joined-up-coordination.md#157-illustrative-example-coordinated-support-to-remain-living-at-home)
  - [15.8 Architecture implications and further development](15-joined-up-coordination.md#158-architecture-implications-and-further-development)

- [16. Quality attributes](16-quality-attributes.md)
  - [16.1 Purpose and application](16-quality-attributes.md#161-purpose-and-application)
  - [16.2 Core quality attributes](16-quality-attributes.md#162-core-quality-attributes)
  - [16.3 Quality across organisational boundaries](16-quality-attributes.md#163-quality-across-organisational-boundaries)
  - [16.4 Applying and assuring quality attributes](16-quality-attributes.md#164-applying-and-assuring-quality-attributes)
  - [16.5 Further architecture development](16-quality-attributes.md#165-further-architecture-development)

- [17. Reference service patterns](17-reference-service-patterns.md)
  - [17.1 Customer-facing patterns](17-reference-service-patterns.md#171-customer-facing-patterns)
    - [17.1.1 Applying customer-facing patterns](17-reference-service-patterns.md#1711-applying-customer-facing-patterns)
  - [17.2 Supporting interaction patterns](17-reference-service-patterns.md#172-supporting-interaction-patterns)
    - [17.2.1 How the interaction patterns work together](17-reference-service-patterns.md#1721-how-the-interaction-patterns-work-together)
  - [17.3 Standard pattern template](17-reference-service-patterns.md#173-standard-pattern-template)
  - [17.4 Applying the patterns in practice](17-reference-service-patterns.md#174-applying-the-patterns-in-practice)

- [18. Worked customer journeys](18-worked-customer-journeys.md)
  - [18.1 Introduction](18-worked-customer-journeys.md#181-introduction)
  - [18.2 Summary of customer journeys](18-worked-customer-journeys.md#182-summary-of-customer-journeys)
  - [18.3 Journey 1: Approaching retirement](18-worked-customer-journeys.md#183-journey-1-approaching-retirement)
  - [18.4 Journey 2: Emergency recovery support](18-worked-customer-journeys.md#184-journey-2-emergency-recovery-support)
  - [18.5 Journey 3: Application using authorised agency access](18-worked-customer-journeys.md#185-journey-3-application-using-authorised-agency-access)
  - [18.6 Journey 4: Complex, multi-agency support](18-worked-customer-journeys.md#186-journey-4-complex-multi-agency-support)
  - [18.7 Journey 5: Proactive service opportunity](18-worked-customer-journeys.md#187-journey-5-proactive-service-opportunity)
  - [18.8 What the journeys demonstrate](18-worked-customer-journeys.md#188-what-the-journeys-demonstrate)
  - [18.9 Implications for implementation](18-worked-customer-journeys.md#189-implications-for-implementation)

- [19. Agency participation model](19-agency-participation.md)
  - [19.1 Agency participation and adoption](19-agency-participation.md#191-agency-participation-and-adoption)
  - [19.2 Progressive participation](19-agency-participation.md#192-progressive-participation)

- [20. Conformance and assurance](20-conformance-assurance.md)
  - [20.1 Purpose and approach](20-conformance-assurance.md#201-purpose-and-approach)
  - [20.2 Conformance requirements](20-conformance-assurance.md#202-conformance-requirements)
  - [20.3 Scope of conformance](20-conformance-assurance.md#203-scope-of-conformance)
  - [20.4 Demonstrating conformance](20-conformance-assurance.md#204-demonstrating-conformance)
  - [20.5 Conformance through the delivery lifecycle](20-conformance-assurance.md#205-conformance-through-the-delivery-lifecycle)
  - [20.6 Managing variation and exceptions](20-conformance-assurance.md#206-managing-variation-and-exceptions)
  - [20.7 Further development](20-conformance-assurance.md#207-further-development)

- [21. Planning, investment and procurement](21-planning-investment-procurement.md)
  - [21.1 Aligning investment with the Digital Government Target State](21-planning-investment-procurement.md#211-aligning-investment-with-the-digital-government-target-state)
  - [21.2 Applying the architecture to investment decisions](21-planning-investment-procurement.md#212-applying-the-architecture-to-investment-decisions)
  - [21.3 Procurement that enables interoperability and reuse](21-planning-investment-procurement.md#213-procurement-that-enables-interoperability-and-reuse)
  - [21.4 Funding and sustaining shared capabilities](21-planning-investment-procurement.md#214-funding-and-sustaining-shared-capabilities)
  - [21.5 Demonstrating alignment through planning and assurance](21-planning-investment-procurement.md#215-demonstrating-alignment-through-planning-and-assurance)
  - [21.6 Implications for agencies and further development](21-planning-investment-procurement.md#216-implications-for-agencies-and-further-development)

- [22. Transition approach](22-transition-approach.md)
  - [22.1 From architecture direction to delivery](22-transition-approach.md#221-from-architecture-direction-to-delivery)
  - [22.2 An iterative, evidence-led delivery approach](22-transition-approach.md#222-an-iterative-evidence-led-delivery-approach)
  - [22.3 Transitioning existing agency capabilities](22-transition-approach.md#223-transitioning-existing-agency-capabilities)
  - [22.4 Coordinating shared and agency delivery](22-transition-approach.md#224-coordinating-shared-and-agency-delivery)
  - [22.5 Managing adoption and organisational change](22-transition-approach.md#225-managing-adoption-and-organisational-change)
  - [22.6 Scaling, rationalisation and retirement](22-transition-approach.md#226-scaling-rationalisation-and-retirement)
  - [22.7 Transition priorities and measures](22-transition-approach.md#227-transition-priorities-and-measures)

- [23. Priority thin slices](23-priority-thin-slices.md)
  - [23.1 Purpose and approach](23-priority-thin-slices.md#231-purpose-and-approach)
  - [23.2 Selecting and prioritising thin slices](23-priority-thin-slices.md#232-selecting-and-prioritising-thin-slices)
  - [23.3 Proposed initial priorities](23-priority-thin-slices.md#233-proposed-initial-priorities)
  - [23.4 Thin slice 1: Authoritative joined-up Enquire](23-priority-thin-slices.md#234-thin-slice-1-authoritative-joined-up-enquire)
  - [23.5 Thin slice 2: Reusable identity and verified evidence](23-priority-thin-slices.md#235-thin-slice-2-reusable-identity-and-verified-evidence)
  - [23.6 Thin slice 3: Governed agency information access](23-priority-thin-slices.md#236-thin-slice-3-governed-agency-information-access)
  - [23.7 Thin slice 4: Cross-agency status and coordination](23-priority-thin-slices.md#237-thin-slice-4-cross-agency-status-and-coordination)
  - [23.8 From thin slices to reusable government capabilities](23-priority-thin-slices.md#238-from-thin-slices-to-reusable-government-capabilities)
  - [23.9 Sequencing and next steps](23-priority-thin-slices.md#239-sequencing-and-next-steps)

- [24. Standards, patterns and reusable architecture assets](24-standards-patterns-assets.md)
  - [24.1 From architecture direction to reusable implementation](24-standards-patterns-assets.md#241-from-architecture-direction-to-reusable-implementation)
  - [24.2 Priority architecture development backlog](24-standards-patterns-assets.md#242-priority-architecture-development-backlog)
  - [24.3 Developing the assets through practical implementation](24-standards-patterns-assets.md#243-developing-the-assets-through-practical-implementation)
  - [24.4 Packaging architecture assets for agency reuse](24-standards-patterns-assets.md#244-packaging-architecture-assets-for-agency-reuse)
  - [24.5 Stewardship and cross-agency participation](24-standards-patterns-assets.md#245-stewardship-and-cross-agency-participation)
  - [24.6 Prioritisation and ongoing management](24-standards-patterns-assets.md#246-prioritisation-and-ongoing-management)
  - [24.7 Immediate development priorities](24-standards-patterns-assets.md#247-immediate-development-priorities)

- [25. Transition to realisation and delivery](25-transition-to-realisation.md)
  - [25.1 25.1            From architecture to viable services](25-transition-to-realisation.md#251-251-from-architecture-to-viable-services)
  - [25.2 25.2            Confirming direction through architecture review](25-transition-to-realisation.md#252-252-confirming-direction-through-architecture-review)
  - [25.3 25.3            Agreeing what to fund and build](25-transition-to-realisation.md#253-253-agreeing-what-to-fund-and-build)
  - [25.4 25.4            Delivering, testing and scaling](25-transition-to-realisation.md#254-254-delivering-testing-and-scaling)
  - [25.5 25.5            Feeding delivery evidence back into the architecture](25-transition-to-realisation.md#255-255-feeding-delivery-evidence-back-into-the-architecture)

- [26. Architecture governance](26-architecture-governance.md)
  - [26.1 Coordinated architecture governance](26-architecture-governance.md#261-coordinated-architecture-governance)
  - [26.2 Architecture stewardship and responsibilities](26-architecture-governance.md#262-architecture-stewardship-and-responsibilities)
  - [26.3 Architecture decision-making](26-architecture-governance.md#263-architecture-decision-making)
  - [26.4 Maintaining the architecture baseline](26-architecture-governance.md#264-maintaining-the-architecture-baseline)
  - [26.5 Change and exception management](26-architecture-governance.md#265-change-and-exception-management)
  - [26.6 Cross-agency architecture collaboration](26-architecture-governance.md#266-cross-agency-architecture-collaboration)
  - [26.7 Governance through delivery and assurance](26-architecture-governance.md#267-governance-through-delivery-and-assurance)
  - [26.8 Continuous improvement and architecture evolution](26-architecture-governance.md#268-continuous-improvement-and-architecture-evolution)

- [27. Significant architecture decisions](27-significant-architecture-decisions.md)
  - [27.1 Purpose and interpretation](27-significant-architecture-decisions.md#271-purpose-and-interpretation)
  - [27.2 Core architecture decisions](27-significant-architecture-decisions.md#272-core-architecture-decisions)
  - [27.3 Priority decisions requiring further resolution](27-significant-architecture-decisions.md#273-priority-decisions-requiring-further-resolution)
  - [27.4 Decision traceability and maintenance](27-significant-architecture-decisions.md#274-decision-traceability-and-maintenance)

- [28. Risks, assumptions and dependencies](28-risks-assumptions-dependencies.md)
  - [28.1 Purpose and approach](28-risks-assumptions-dependencies.md#281-purpose-and-approach)
  - [28.2 Key architecture risks](28-risks-assumptions-dependencies.md#282-key-architecture-risks)
  - [28.3 Key architecture assumptions](28-risks-assumptions-dependencies.md#283-key-architecture-assumptions)
  - [28.4 Critical system dependencies](28-risks-assumptions-dependencies.md#284-critical-system-dependencies)
  - [28.5 Managing risks and dependencies through implementation](28-risks-assumptions-dependencies.md#285-managing-risks-and-dependencies-through-implementation)

- [29. Turning the target state into reality](29-turning-target-state-into-reality.md)

- [Appendix A. Glossary](A-appendix-a-glossary.md)
  - [A.1 Purpose](A-appendix-a-glossary.md#a1-a1-purpose)
  - [A.2 Architecture and ecosystem concepts](A-appendix-a-glossary.md#a2-a2-architecture-and-ecosystem-concepts)
  - [A.3 Customer and service concepts](A-appendix-a-glossary.md#a3-a3-customer-and-service-concepts)
  - [A.4 Trust, identity and authority](A-appendix-a-glossary.md#a4-a4-trust-identity-and-authority)
  - [A.5 Information and interoperability](A-appendix-a-glossary.md#a5-a5-information-and-interoperability)
  - [A.6 AI and automation](A-appendix-a-glossary.md#a6-a6-ai-and-automation)
  - [A.7 Common abbreviations](A-appendix-a-glossary.md#a7-a7-common-abbreviations)

- [Appendix B. GEAG architecture evidence and traceability](B-appendix-b-geag-evidence-traceability.md)
  - [B.1 Purpose and evidence basis](B-appendix-b-geag-evidence-traceability.md#b1-b1-purpose-and-evidence-basis)
  - [B.2 Workshop summary and architecture contributions](B-appendix-b-geag-evidence-traceability.md#b2-b2-workshop-summary-and-architecture-contributions)
  - [B.3 Traceability to core architecture decisions](B-appendix-b-geag-evidence-traceability.md#b3-b3-traceability-to-core-architecture-decisions)
  - [B.4 Traceability to cross-cutting workshop findings](B-appendix-b-geag-evidence-traceability.md#b4-b4-traceability-to-cross-cutting-workshop-findings)
  - [B.5 Significant unresolved questions](B-appendix-b-geag-evidence-traceability.md#b5-b5-significant-unresolved-questions)
  - [B.6 Maintaining evidence traceability](B-appendix-b-geag-evidence-traceability.md#b6-b6-maintaining-evidence-traceability)
