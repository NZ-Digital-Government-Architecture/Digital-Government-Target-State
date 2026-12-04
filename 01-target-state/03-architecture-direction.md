# 3. Architecture Direction

## 3.1 The architecture direction

The DGTS establishes a governed federation in which independently accountable organisations work together to deliver joined-up services.

The architecture separates three responsibilities:

- **Domain accountability:** Agencies and authorised providers retain authority for their information, rules, formal decisions, service delivery and operational records.

- **System interoperability:** Common standards, DPI and governed service contracts enable independently operated capabilities to interact safely and consistently.

- **Customer coordination:** Services can be discovered, combined and coordinated around customer needs without transferring underlying accountability.

This approach standardises how government works together, rather than requiring every organisation to operate identical systems or platforms.

It also establishes an important distinction: common requirements do not necessarily require centrally operated capabilities. Implementation may be national, sector-based, shared, federated or agency-specific, depending on authority, system value, risk and operational responsibility.

The twelve core architecture decisions that follow establish the responsibilities, boundaries and behaviours required to implement this direction.

## 3.2 What this means in practice

The architecture direction establishes six practical expectations.

**1. Standardise how agencies interact, not their internal architectures.**

Agencies may retain different technologies, data models and operating processes. What must become consistent is how relevant services are discovered, trusted, understood, accessed, invoked and assured.

The governed DPI–agency boundary is fundamental to achieving this interoperability.

**2. Preserve authority and accountability.**

Shared channels, DPI and coordination capabilities may support service discovery, information exchange and joined-up customer journeys.

They do not automatically assume responsibility for agency rules, statutory decisions, service outcomes or operational records.

**3. Reuse and share capabilities where this ****creates**** system value.**

Common capabilities should be established where they improve interoperability, reuse, resilience, participation or whole-of-government economics.

However, a common requirement does not necessarily justify a single centrally operated platform. Capability placement must reflect the nature of the service and its responsibilities.

**4. Coordinate services around customer outcomes.**

Customers should be able to experience government as a coherent journey, even when multiple organisations remain responsible for different services.

Coordination may be lightweight or extensive, using direct interactions, orchestration or hybrid approaches according to customer needs and service complexity.

**5. Keep information authoritative and minimise unnecessary duplication.**

The target state favours reusable evidence, verified proofs and purpose-bound access to authoritative information over unnecessary copying.

DPI must not become a central repository of operational customer data. Any shared interaction or coordination state requires explicit boundaries, ownership and governance.

**6. Make interoperability demonstrable.**

Common standards must be supported by practical implementation assets, including service contracts, semantic definitions, reference patterns and executable conformance tests.

The objective is consistent, dependable participation without requiring technological uniformity.

## 3.3 Important distinctions

These expectations do not imply that:

- **Federated means fragmented:** Independent organisations must still meet common participation requirements.

- **Joined up means centralised:** Coherent customer journeys do not require central ownership of underlying services.

- **Standardised means identical:** Common contracts can support different implementations.

- **Shared means centrally operated:** Common capabilities may be provided nationally, by sectors or clusters, through managed services or federated arrangements.

- **DPI means a central integration hub:** Direct agency interactions and distributed coordination remain valid.

- **No wrong door means every channel does everything:** Channels should provide appropriate discovery, authoritative information, hand-offs and support within their capabilities and authority.

- **Agency autonomy removes system obligations:** Agencies retain domain accountability while contributing to common interoperability and conformance requirements.

These distinctions are important safeguards against interpreting the target state as either unrestricted agency independence or wholesale centralisation.

## 3.4 Core architecture decisions

The architecture direction is established through twelve core decisions.

These decisions define the fundamental responsibilities, boundaries and behaviours required for the target state. They establish what must be true of the architecture without prescribing every physical implementation.

They are organised into four complementary groups.

**A. Government operates as a governed federation**

**AD-01. Federated edge, standard centre**

Agencies and authorised providers retain accountability for their domain services, rules, decisions and operational information. Government standardises the contracts, semantics, trust mechanisms, policies and conformance requirements needed for those domains to work together consistently.

**AD-02. The DPI–agency interface is a governed architectural seam**

The boundary between DPI and participating agencies is more than an integration gateway. It establishes responsibilities for discovery, trust, identity, authority, purpose, policy enforcement, semantics, provenance, events, audit, versioning and service behaviour.

**AD-03. DPI does not become a central store of operational customer data**

Detailed operational records, formal decisions and domain evidence remain with accountable agencies and providers. DPI may retain the metadata, audit, trust, policy, catalogue, correlation and other bounded state required for its defined responsibilities, subject to explicit purpose, retention and governance.

**B. Trust and information use are purpose-bound**

**AD-04. Trust, authority and delegation are reusable system capabilities**

Identity alone is insufficient for joined-up services. Participants must establish who or what is acting, the relationship represented, the authority held, the purpose of the interaction, its scope and duration, and how that authority can be revoked and audited.

**AD-05. Use the least-intrusive information mechanism sufficient for the outcome**

Information access should minimise disclosure and persistence. Prefer reusable proofs or verified evidence where sufficient; use scoped attributes or purpose-bound source queries where current information is needed; transfer broader records only where necessary and justified.

**AD-06. Credentials are reusable evidence, not a golden record**

Customer-held credentials provide a privacy-preserving way to prove facts and reduce repeated information collection. They do not replace authoritative agency records, current-status checks, identity binding or legitimate alternative evidence pathways.

**C. Services join up without transferring accountability**

**AD-07. Meet the customer where they are**

Customers should be able to begin through an appropriate government, agency, assisted or approved non-government channel and receive consistent authoritative information, discovery and effective hand-offs. This does not require every channel to provide every service.

**AD-08. AI assists; accountable services decide**

AI can interpret intent, discover services, explain information and assist customers and staff. Formal eligibility, entitlement, statutory decisions and protected actions remain with accountable services, assured rules or authorised people.

**AD-09. Support both orchestration and choreography**

Joined-up services may use central coordination, direct participant-to-participant interaction or a hybrid of both. The appropriate pattern should reflect journey complexity, state, accountability and operational characteristics rather than requiring every interaction to pass through a central hub.

**AD-10. Cross-agency coordination state is bounded and explicitly owned**

Long-running or compound services require sufficient state to maintain continuity, dependencies, progress and exceptions. That state must have an explicit owner, purpose, lifecycle, retention model and recovery behaviour. It does not replace detailed agency case records.

**D. Interoperability must be operational, not merely documented**

**AD-11. Governed service catalogue and semantics**

Participants publish authoritative service descriptions, rules, evidence requirements, interfaces, events and semantic mappings through governed catalogues and registries. Shared concepts support discovery and interoperability while preserving legitimate domain meaning.

**AD-12. Conformance is executable and reusable**

Standards must be supported by machine-testable profiles, contract tests, reference implementations, adapters and reusable implementation assets. Agencies and providers should demonstrate conformance through evidence rather than interpretation of prose standards alone.

These twelve decisions retain the architecture positions established in the current draft. Their individual maturity statuses and further-development requirements remain recorded in the significant architecture decision register later in the document.

## 3.5 Applying the architecture direction

The DGTS establishes a hierarchy for guiding architecture and investment decisions.

- **Architecture direction** defines the overall model for how government works together.

- **Architecture principles** provide enduring guardrails for evaluating options and making choices.

- **Core architecture decisions** establish the fundamental responsibilities, boundaries and behaviours of the target state.

- **Architecture patterns and standards** translate these positions into reusable implementation requirements

Together, these provide a consistent basis for deciding what should be common, what should remain within accountable domains and how independently operated services should interact.

The following sections progressively develop this direction into the logical target architecture, with unresolved implementation choices explicitly identified for further design and validation.
