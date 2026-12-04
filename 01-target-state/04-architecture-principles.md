# 4. Architecture Principles

## 4.1 Purpose and application

The architecture direction and core decisions in Section 3 establish the fundamental positions and boundaries of the Digital Government Target State. The following principles provide enduring guardrails for applying those decisions to strategies, investments, capability placement and implementation choices.

The principles describe how choices should be made. They complement the core architecture decisions, which establish the fundamental positions and boundaries of the target state.

The principles must be considered together. A proposal should not claim alignment because it satisfies one principle while materially weakening another. Where principles create tension, the decision should:

- start with the customer outcome and the authority of accountable participants;

- identify the system-wide value sought;

- assess privacy, security, inclusion, resilience, sovereignty and concentration risks;

- prefer the least intrusive and least centralised option capable of achieving the required outcome;

- make material trade-offs and exceptions explicit; and

- record the evidence supporting the decision.

Principles do not prescribe a particular product, supplier, technology stack or operating model. They establish the outcomes and characteristics that an implementation must demonstrate.

## 4.2 Principles

**1. Design around customer outcomes and preserve customer control**

**Direction**

Design services around the needs, circumstances and outcomes of people and businesses, rather than requiring customers to navigate organisational structures. Preserve meaningful customer choice and control over channels, identity, evidence and delegated authority.

**Why this matters**

Customers should not have to understand how government is organised, repeatedly provide the same information or coordinate several agencies themselves. Joined-up services should reduce that burden without obscuring who is responsible for each decision or action. Workshop evidence consistently supported a “no wrong door” experience, effective hand-offs and customer control over agents and personal information.

**Apply this principle by**

- beginning with the customer’s situation and desired outcome;

- reducing avoidable steps, repeated evidence and retelling;

- supporting continuity across organisational and channel boundaries;

- explaining which organisation is responsible for each service or decision;

- making consent, delegation, information use and status visible; and

- retaining clear routes to assistance, correction, review and redress.

**Decision test**

Does this option make it easier for the customer to achieve the outcome while preserving meaningful control and clear accountability?

**2. Design for inclusive and equitable access**

**Direction**

Design for different needs, circumstances, abilities, locations, languages and levels of digital confidence. Digital participation must not depend exclusively on a particular device, credential, channel or capacity to self-serve.

**Why this matters**

A target state that works only for confident digital users would shift, rather than remove, barriers. The workshop scenarios identified shared devices, limited connectivity, lack of credentials or wallets, accessibility needs and reliance on trusted intermediaries as normal service conditions rather than edge cases.

**Apply this principle by**

- designing assisted and alternative pathways alongside the digital path;

- applying the New Zealand Government Web Accessibility Standard and relevant accessibility requirements;

- supporting interruption, recovery and channel changes without unnecessary restart;

- testing outcomes across different customer circumstances, not only technical conformance;

- enabling authorised representatives and trusted intermediaries where appropriate; and

- providing equivalent access to authoritative decisions through non-digital or alternative evidence routes.

**Decision test**

Who may be excluded or disadvantaged by this design, and what equivalent pathway will remain available?

**3. Preserve authority at the accountable edge**

**Direction**

Keep authority for domain rules, formal decisions, service fulfilment and operational records with the agency or authorised provider accountable for them. Standardise how participants interact without unnecessarily centralising their responsibilities.

**Why this matters**

Joined-up government requires dependable interaction across organisational boundaries, but it does not remove statutory mandates or accountability. The emerging architecture direction is therefore a governed federation: agencies remain authoritative for their domains, while common trust, semantic, policy, service and event contracts create system coherence.

**Apply this principle by**

- identifying the accountable owner of each rule, decision, service and record;

- invoking authoritative agency capabilities rather than reconstructing decisions elsewhere;

- keeping detailed domain records within accountable organisations unless an explicit exception is justified;

- separating customer interaction and coordination from formal decision-making;

- exposing stable, outcome-oriented capabilities rather than internal system structures; and

- ensuring shared capabilities do not acquire authority merely because they facilitate an interaction.

**Decision test**

Does authority remain with the organisation accountable for the outcome, while other participants can interact through dependable governed boundaries?

**4. Treat reusable digital capability as enduring national infrastructure**

**Direction**

Treat reusable Digital Public Infrastructure and other system assets as enduring public capabilities, with sustained ownership, funding, support, assurance and lifecycle management.

**Why this matters**

Common trust, identity, discovery, exchange, messaging, payment and assurance capabilities can create value across many services and organisations. Their value depends not only on technology but on sustained operation, adoption support and confidence that dependent services will remain available. Cabinet’s direction calls for foundational common capabilities and reuse across agencies.

**Apply this principle by**

- establishing accountable product and service ownership;

- funding operation, adoption, assurance and evolution, not only initial build;

- defining availability, capacity, resilience, support and recovery expectations;

- managing compatibility, versioning, deprecation and replacement;

- providing reference implementations, adapters and onboarding support;

- measuring adoption, reuse, service quality and realised system value; and

- planning retirement only when dependencies have been addressed and credible alternatives exist.

**Decision test**

Can participants safely depend on this capability as maintained infrastructure throughout its required life?

**5. Reuse before building, and simplify where system value is clear**

**Direction**

Reuse proven government capabilities, patterns and system assets before creating new ones. Consolidate or share capability where this produces demonstrable whole-of-system value, while preserving justified domain variation.

**Why this matters**

Repeated agency-specific investment increases cost, complexity and barriers to interoperability. However, a shared need does not automatically justify one centrally operated platform. Capability placement should consider authority, commonality, economics, risk concentration, participation, stewardship and legitimate differentiation.

**Apply this principle by**

- checking existing and planned system assets before procuring or building;

- comparing whole-of-life system cost, not only the initiating agency’s cost;

- preferring modular capabilities that can be adopted or replaced independently;

- consolidating commodity capability where the value exceeds migration and concentration risks;

- retaining specialised capability where mandate, risk or customer value justifies it;

- making duplication and exceptions explicit; and

- retiring redundant capability only when replacement, migration and support are credible.

**Decision test**

Is new capability genuinely necessary, or can an existing asset be reused, extended, shared or consolidated with lower system-wide cost and risk?

**6. Make information authoritative, understandable and minimally exposed**

**Direction**

Treat information as a governed strategic asset. Preserve authoritative ownership, publish meaning and provenance, and use the least intrusive information mechanism sufficient for the outcome.

**Why this matters**

Joined-up services depend on participants understanding the meaning, authority, currency and permitted use of information. Technical connectivity alone does not create interoperability. Broad copying or access also creates unnecessary privacy, security, correction and lifecycle obligations.

**Apply this principle by**

- naming accountable owners and authoritative sources;

- publishing definitions, provenance, currency, quality and effective dates;

- using governed semantic concepts and mappings without erasing domain meaning;

- preferring verified evidence, proofs and scoped attributes before broader access;

- using purpose-bound queries where current authoritative information is necessary;

- recording purpose, ownership, retention and onward-use controls for transfers; and

- avoiding unnecessary duplication of operational information.

**Decision test**

Can the outcome be achieved with less information, a narrower purpose or a more authoritative mechanism?

**7. Build trust, privacy, security, resilience and sovereignty in by default**

**Direction**

Embed trust, privacy, cybersecurity, resilience, sovereignty and accountability throughout services, capabilities and cross-organisational interactions.

**Why this matters**

A joined-up ecosystem expands the number of participants, automated interactions and operational dependencies. Trust cannot be inferred merely because an actor belongs to government or uses a shared platform. It must be established for the particular participant, evidence, purpose and action.

**Apply this principle by**

- explicitly establishing identity, relationship, authority, purpose and permitted scope;

- applying least privilege and minimum disclosure;

- enforcing controls at accountable service boundaries;

- providing auditable outcomes and customer-visible explanations where appropriate;

- designing degradation, recovery and cross-organisational incident handling;

- assessing information and service placement, legal jurisdiction and operational dependency;

- addressing Māori data governance and sovereignty considerations early; and

- testing negative paths, compromise, revocation and recovery, not only successful transactions.

**Decision test**

Can the interaction be trusted, explained, recovered and governed under realistic failure and threat conditions?

**8. Use open, interoperable and testable contracts**

**Direction**

Use open standards and vendor-neutral contracts wherever practical. Make participation observable and testable through profiles, conformance suites, reference implementations and operational evidence.

**Why this matters**

Published standards alone do not guarantee interoperability. Participants need common technical, semantic, trust, service, policy and event behaviours, plus evidence that implementations conform. This supports technology choice while reducing bespoke integration and supplier lock-in.

**Apply this principle by**

- publishing machine-understandable service and interface descriptions;

- defining semantics, evidence, authority and operational behaviour as well as interface syntax;

- using versioned and portable contracts;

- providing automated contract, conformance and negative-path tests;

- requiring compatibility, portability and credible exit arrangements in procurement;

- publishing reusable reference implementations and adapters; and

- managing justified exceptions with owners, expiry and remediation.

**Decision test**

Could another conforming participant understand, invoke, replace or support this capability without bespoke knowledge of its internal implementation?

**9. Enable safe ecosystem participation**

**Direction**

Enable agencies, authorised providers, community organisations, iwi, businesses and other trusted participants to contribute to customer outcomes through transparent trust, participation and assurance arrangements.

**Why this matters**

Customers often interact with providers and intermediaries outside traditional agency channels. Those participants can extend access, capability and innovation, but government and non-government services must remain distinguishable and accountability must be clear. The compound-service workshops also identified frontline providers as first-class architecture participants rather than peripheral integration endpoints.

**Apply this principle by**

- defining participant roles, authority and accountability;

- using tiered participation and assurance profiles proportionate to risk;

- providing open interfaces and lightweight participation options;

- distinguishing authorised government delivery from independent non-government services;

- maintaining provider status, accreditation or contract evidence where required;

- designing closed-loop referrals, status and escalation; and

- avoiding commercial or technical arrangements that unnecessarily exclude smaller or specialist participants.

**Decision test**

Can appropriate participants contribute safely and efficiently without weakening public accountability or creating unnecessary barriers to entry?

**10. Design for AI and automation without transferring accountable decisions**

**Direction**

Design services, information and controls so AI and automated actors can participate safely. Use AI to assist interpretation, discovery, explanation and coordination, while retaining authoritative decisions and protected actions within accountable services, assured rules or authorised human roles.

**Why this matters**

AI can make services easier to discover and navigate, but probabilistic output must not silently become a statutory or entitlement decision. Workshop evidence strongly distinguished AI-assisted interaction from deterministic rules and accountable decision-making.

**Apply this principle by**

- grounding AI in authoritative, current and provenance-rich sources;

- identifying the acting agent and the party represented;

- constraining access and action through purpose-bound authority;

- separating planning and explanation from authoritative execution;

- keeping formal calculations and determinations within responsible services;

- monitoring unsupported actions, inconsistent answers, misuse and drift;

- maintaining explanation, human escalation, review and redress; and

- preserving non-AI pathways where AI is inappropriate or unwanted.

**Decision test**

Is AI improving the interaction while authority, controls, evidence and accountability remain explicit and enforceable?

## 4.3 Applying the principles to decisions

A material architecture, investment or procurement decision should record:

- the customer and system outcome being pursued;

- the accountable service and information owners;

- the principles most relevant to the decision;

- material tensions or trade-offs between principles;

- capability-placement options considered;

- privacy, security, inclusion, resilience, sovereignty and concentration risks;

- reuse and interoperability implications;

- the evidence supporting the preferred option;

- conformance requirements; and

- any exception, owner, expiry date and remediation path.

Alignment should be demonstrated through observable evidence, not simply by stating that the principles have been considered.
