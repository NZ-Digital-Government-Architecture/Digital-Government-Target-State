# 14. AI and automated interaction

## 14.1 AI-enabled interaction and service composition

AI creates opportunities for government services to become more adaptive, personalised and responsive to customer needs.

Rather than relying exclusively on predefined agency journeys, AI-enabled interactions can help interpret customer intent, discover relevant services, explain requirements and propose coordinated actions.

This requires government information, rules and service capabilities to be discoverable, machine-understandable and accessible through governed interfaces.

The architecture separates three responsibilities:

- **AI-assisted interaction:** Interpreting needs, discovering services, explaining information and proposing actions.

- **Governed authorisation:** Establishing the identity, authority, purpose and permitted scope of protected interactions.

- **Authoritative execution:** Applying approved rules, performing business operations and recording formal outcomes within accountable services.

AI may assist with planning and coordination, but it cannot independently acquire authority to access protected information, make statutory decisions or perform restricted actions.

These boundaries must be enforced through service contracts and access controls, not simply through instructions to AI systems.

The DGTS supports shared, agency-specific and federated AI capabilities. Their placement should reflect reuse opportunities, domain requirements, risk, assurance and whole-of-system value rather than assuming a single government AI platform.

> **ACCEPTED**: AI may interpret customer intent, discover services, assemble information, explain outcomes and assist with planning or coordination. Formal eligibility, entitlement and other authoritative decisions remain with accountable services, assured rules or authorised people.


## 14.2 How AI participates in the target architecture

The DGTS distinguishes three complementary roles for AI within the government digital ecosystem.

**AI-assisted customer interaction**

AI can help people and businesses express their needs, understand available services, identify requirements and navigate government without needing to understand agency structures. For example, a person approaching retirement could ask an AI assistant what support may be available. The assistant could discover relevant government services, explain requirements using authoritative information and help identify the next steps.

As the interaction becomes more personalised, the assistant may help obtain permitted evidence or prepare an application. However, any protected information access or business action must be separately authorised and executed through the relevant accountable service.

AI-assisted interaction may be provided through agency channels, all-of-government channels or appropriately governed third-party and customer-selected agents.

**AI-assisted service discovery and composition**

AI can help interpret customer intent and identify combinations of services that contribute to an outcome.

This depends on a governed service catalogue containing machine-understandable descriptions of:

- service purpose, outcomes and accountable providers;

- relevant eligibility conditions and authoritative rules;

- required information, evidence and assurance;

- available operations and their permitted use;

- service dependencies, status and events; and

- operational constraints and exception pathways.

Using these descriptions, an AI-enabled coordinator may propose a sequence of interactions, identify missing evidence or adapt a journey as circumstances change. AI can assist with planning and composition, but each interaction must remain governed by the authoritative service contract.

The architecture supports explicit orchestration, participant-to-participant choreography and hybrid coordination. AI does not require every interaction to pass through a central agent or orchestration platform.

**AI-assisted agency operations and capability development**

Within agencies, AI can support both the development of reusable government capabilities and their operational use.

During development, AI may assist with analysing legislation, policy and operational guidance, identifying information concepts, proposing semantic mappings and preparing candidate machine-readable rules. These outputs require appropriate domain-owner review, validation, testing and approval before they become authoritative information or executable business rules.

During service delivery, AI may support staff and authorised systems with information retrieval, evidence preparation, workflow assistance and recommendations. Where a formal calculation, determination or protected business action is required, the relevant accountable service or authorised person remains responsible for execution and the resulting outcome.

## 14.3 Illustrative AI capability architecture

The following diagram provides a more detailed illustration of the AI capabilities that could support the Digital Government Target State. It shows how shared AI platform services, models, agents, gateways and safeguards may work together to enable AI-assisted government services.

The diagram is illustrative rather than prescriptive. The placement, ownership and implementation of individual capabilities will be refined as the architecture evolves, recognising that AI capabilities may be delivered centrally, by agencies or through federated arrangements.

![Architecture diagram](./images/dgts-section-14-image-03.png)

Figure 4 - Illustrative AI platform capabilities and supporting services

Within this architecture:

- Agency and all-of-government channels can use shared conversation management, journey planning and tool orchestration, allowing a conversation to broaden across agencies without necessarily changing channel.

- Public AI channels have a separately governed access path through the Public AI Capability Gateway.  As shown in the diagram the public AI channels can perform discovery, explanation, planning and navigation rather than equivalent transaction access.  This position can be taken until use of AI through public channels is well understood, controlled and trusted.

- The service catalogue connects orchestration to agency-published knowledge, tools and agents.

- Each agency retains its authoritative capabilities behind its Digital Trust Gateway.

- Shared capabilities do not require every interaction to use one centrally operated coordinator, and any stored customer or journey information must have a clear owner and rules for what is kept, how it is used and when it is deleted.

![Architecture diagram](./images/dgts-section-14-image-04.png)

Figure 5 – Illustrative AI capabilities supporting agency

As shown in the diagram:

- AI assists with extracting and structuring knowledge, mapping concepts and proposing executable rules, with agency review, semantic modelling and testing before publication or operational use.

- The resulting capabilities serve different purposes:

- The knowledge graph describes services, requirements and meaning

- The deterministic rules engine executes authoritative calculations, validations and decisions.

- During service delivery, orchestration reads published knowledge to plan the journey and invokes agency business services when an authoritative result or action is needed.

- The Digital Trust Gateway governs those interactions. This separates AI-assisted preparation and planning from accountable execution.

## 14.4 Separating AI reasoning from authoritative execution

AI introduces greater flexibility in how government services are discovered, explained and coordinated. It does not change where authority for government decisions resides.

AI may interpret intent, propose actions and coordinate permitted interactions. Accountable services remain responsible for authoritative calculations, decisions and protected business operations.

This requires three distinct architectural responsibilities:

- **Interpretation and planning:** AI identifies relevant services, explains requirements and proposes interactions.

- **Trust and authorisation:** Governed mechanisms establish the actor, authority, purpose and permitted scope of each protected interaction.

- **Authoritative execution:** Accountable agencies, providers or authorised people apply approved rules, perform business operations and record outcomes.

For example, an AI assistant may identify that income verification is required and initiate an authorised request. It cannot independently determine statutory eligibility or bypass the receiving agency's rules.

These boundaries must be enforced through service contracts and access controls, rather than relying solely on the behaviour of the AI system.

## 14.5 Making agency capabilities usable by AI

AI-enabled service composition depends on government capabilities being accessible beyond the applications and channels for which they were originally developed.

Many existing agency software products combine customer interfaces, identity, business rules, workflow and operational processing within tightly integrated applications. The target architecture progressively separates externally reusable business capabilities from their original presentation interfaces.

For priority services, agencies should provide:

- **Authoritative information and knowledge**, with clear ownership, meaning, provenance, currency and lifecycle.

- **Machine-understandable service descriptions**, identifying what capabilities do, their prerequisites, supported operations and expected outcomes.

- **Governed service interfaces**, through which approved consumers can obtain information or invoke authorised business operations.

- **Explicit trust and invocation conditions**, including identity, authority, purpose, permitted actions, assurance and approval requirements.

- **Dependable operational behaviour**, including status, errors, versioning, audit, recovery and support.

These requirements enable the same authoritative capability to support agency applications, all-of-government services and appropriately authorised AI-enabled channels.

The architecture does not require every agency to replace existing software or adopt AI-native platforms. Legacy systems, commercial products and existing agency services may participate through supported interfaces, adapters, managed services or progressive platform modernisation.

The essential requirement is that externally available capabilities become discoverable, understandable, governable and safely invokable, independently of the technology used to implement them.

## 14.6 Shared and federated AI capabilities

The DGTS supports a federated approach to AI capability, consistent with the wider architecture direction of standardising system interactions while preserving domain accountability.

Some AI capabilities may provide greater value when shared across government, particularly where common provision reduces duplication, improves assurance or enables smaller agencies to participate.

Potential shared capabilities include:

- access to approved AI models and supporting infrastructure;

- common AI security, privacy and assurance controls;

- authoritative knowledge discovery and retrieval;

- reusable agent and tool interface standards;

- model and agent monitoring, evaluation and operational support;

- shared development, testing and experimentation environments; and

- reusable components for conversation management, planning and service orchestration.

Other capabilities will appropriately remain within agencies or sectors, particularly where they depend on specialist domain knowledge, sensitive information, statutory functions or established operational systems.

The target architecture does not prescribe a single government AI platform, model, agent framework or orchestration service.

Common AI capabilities may be provided through national infrastructure, sector services, managed shared platforms, accredited providers or federated implementations. Capability placement should follow the criteria established in Section 9, including authority, reuse, whole-of-system economics, security, sovereignty, resilience and sustainable operation.

> **DIRECTION**: Government should establish reusable AI capabilities, standards and assurance mechanisms where they create demonstrable system value, while allowing agencies and authorised providers to retain domain-specific AI capabilities and operational control where appropriate.


## 14.7 Trusted AI agents and automated actions

AI agents introduce additional architectural considerations because they may act with varying degrees of autonomy, interact with multiple services and perform activities on behalf of people or organisations.

The architecture must distinguish between:

- **AI-assisted interaction**, where an agent provides information, guidance or recommendations;

- **AI-supported preparation**, where an agent assembles information or prepares a proposed action for review;

- **Delegated action**, where an agent invokes an authorised service within an explicitly defined scope; and

- **Autonomous coordination**, where an agent may plan and coordinate multiple permitted interactions within established constraints.

Increasing autonomy must be accompanied by appropriate authority, assurance and operational controls.

For protected interactions, the architecture must establish:

- the identity and trust status of the acting agent;

- the person, organisation or service it represents;

- the lawful or otherwise valid basis for its authority;

- the permitted purpose, operations, information scope and duration;

- required customer or human approval checkpoints;

- mechanisms for expiry, revocation and suspension; and

- traceability of the actions requested and performed.

These controls must be enforced at the receiving service boundary. They cannot depend solely on the AI agent correctly interpreting instructions or voluntarily observing restrictions.

AI-generated instructions and retrieved content must also be treated as potentially untrusted inputs. Implementations need safeguards against unauthorised tool use, manipulation of agent behaviour, inappropriate disclosure and unintended actions.

Customer-selected and third-party AI agents may participate through governed discovery and interaction mechanisms, subject to applicable trust and assurance requirements. The precise scope of protected interactions available to different categories of agents remains subject to further design and validation.

## 14.8 AI assurance, transparency and human oversight

AI-enabled government services must maintain public confidence, accountability and operational resilience.

The architecture requires assurance proportionate to the sensitivity, autonomy and consequences of the interaction.

| **Architecture concern** | **Target state expectation** |
| :--- | :--- |
| Authoritative grounding | AI uses current, attributable and appropriately governed information and service descriptions. |
| Accuracy and semantic integrity | Outputs are evaluated for correctness, consistency and appropriate interpretation of domain meaning. |
| Decision accountability | Formal decisions and protected actions remain attributable to accountable services or authorised people. |
| Agent identity and authority | Protected interactions establish the acting agent, represented party, purpose, authority and permitted scope. |
| Information protection | Information use follows minimum-disclosure, purpose, privacy, security and retention requirements. |
| Action safeguards | Tool invocation and business actions are constrained by enforceable permissions, validation and appropriate approval checkpoints. |
| Transparency and explanation | Customers can understand when AI is involved, the authoritative basis for material outcomes and how to obtain assistance or review. |
| Monitoring and assurance | Implementations monitor incorrect or inconsistent outputs, unsupported actions, security threats, misuse and changes in behaviour. |
| Human oversight and escalation | Appropriate human intervention remains available where judgement, uncertainty, vulnerability or consequence requires it. |
| Resilience and inclusion | Services retain appropriate fallback, assisted and non-AI pathways when AI is unavailable, unsuitable or unwanted. |


AI assurance must operate throughout the capability lifecycle, from design and testing through deployment, monitoring, change management and retirement.

Shared assurance mechanisms can reduce duplicated effort, but the organisation accountable for an AI-enabled service remains responsible for ensuring its use is appropriate, safe and consistent with its obligations.

## 14.9 Architecture implications and further development

AI-enabled service composition is an emerging capability of the DGTS. The enduring architecture direction is established, but several implementation choices require further evidence and design.

Priority areas for development include:

| **Priority** | **Further architecture work** |
| :--- | :--- |
| AI-ready service contracts | Define how AI agents discover, understand and invoke authoritative government capabilities using the service contracts established in Section 14. |
| Agent identity and authority | Develop interoperable mechanisms for identifying agents, establishing delegated authority, constraining actions and managing revocation. |
| AI capability placement | Determine which AI capabilities warrant shared, sector, agency or accredited market provision. |
| AI interaction and tool standards | Evaluate appropriate open protocols and interface profiles without prematurely prescribing particular technologies. |
| Authoritative knowledge and rules | Establish reusable approaches for publishing, validating and maintaining AI-consumable government knowledge and machine-executable rules. |
| AI assurance and conformance | Define proportionate testing, monitoring, audit, human oversight and operational requirements for AI-enabled interactions. |
| Third-party AI participation | Determine the trust, access and assurance requirements for customer-selected and public AI agents. |
| Practical validation | Test AI-assisted discovery, planning and governed service invocation through bounded cross-agency scenarios. |


Initial implementations should prioritise grounded information and service discovery, followed by assisted preparation and tightly controlled service invocation. More adaptive, multi-agency AI coordination should be introduced progressively as the underlying service contracts, trust mechanisms, authoritative information and operational assurance mature.

The intended benefits include reduced customer effort, faster service adaptation, greater reuse of agency capabilities and less repeated engineering of customer journeys and integrations. These benefits must be demonstrated through measurable delivery outcomes, rather than assumed from AI adoption.

The central architectural proposition is that government becomes more adaptable by making its authoritative capabilities reusable, while AI helps customers and services discover, understand and combine them safely.
