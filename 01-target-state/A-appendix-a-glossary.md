# Appendix A. Glossary

## A.1 Purpose

This glossary defines the principal terms used throughout the Digital Government Target State (DGTS) architecture.

Definitions reflect their meaning within this architecture and are intended to support consistent interpretation by agencies, system leads, delivery partners and other readers.

Where terms also have established legislative, regulatory or technical definitions, those authoritative definitions take precedence within their applicable context.

## A.2 Architecture and ecosystem concepts

| **Term** | **Definition** |
| :--- | :--- |
| Digital Government Target State (DGTS) | The rolling five-year direction for a more joined-up, interoperable and sustainable government digital ecosystem, guiding agency investment, architecture and delivery. |
| Federated architecture | An architecture in which independently accountable organisations retain authority over their services and information while participating through common standards, contracts and trust arrangements. |
| Authoritative | Recognised as having responsibility for a particular information source, rule, calculation, decision or service outcome within a defined domain. |
| Accountable domain | The organisational or service boundary within which an agency or authorised provider exercises responsibility for its rules, decisions, operations and records. |
| Digital Public Infrastructure (DPI) | Reusable digital foundations that enable trusted, interoperable interaction across government and the wider service ecosystem, supported by common standards and enduring stewardship. |
| Shared capability | A capability used by multiple organisations. Shared capabilities may be centrally, sectorally, commercially or federatively provided and are not necessarily DPI. |
| System asset | A digital capability, platform, service or other reusable asset available to support multiple government organisations. |
| Capability placement | The architectural decision about where a capability should be owned, operated or provided, considering accountability, reuse, economics, risk and system value. |
| Governed service boundary | The externally accessible contracts and controls through which an accountable organisation makes selected authoritative capabilities available to approved participants. |
| DPI–agency seam | The logical architectural boundary connecting reusable DPI mechanisms with authoritative agency services, including trust, information, semantic, policy, service and operational contracts. |
| Conformance profile | A defined, testable set of requirements that a service, participant, interface or capability must satisfy for a particular role or interaction. |
| Architecture decision | A documented position establishing a significant architectural choice, responsibility boundary, requirement or constraint. |
| Reference pattern | A reusable architecture approach describing how participants, capabilities and interactions address a recurring service or technical requirement. |
| Thin slice | A bounded end-to-end implementation designed to demonstrate a customer outcome, validate important assumptions and produce reusable architecture assets. |


## A.3 Customer and service concepts

| **Term** | **Definition** |
| :--- | :--- |
| Customer outcome | The result a person or business seeks to achieve, potentially involving several independently delivered services. |
| Customer journey | The interactions through which a customer progresses towards an outcome across one or more services, organisations and channels. |
| No wrong door | A service direction in which customers can begin through an appropriate channel and receive consistent discovery, authoritative information, effective hand-offs and support. |
| Channel | An approved interaction pathway through which customers, representatives or authorised actors access government services. |
| Service composition | The discovery and combination of independently accountable services that contribute to a customer outcome. |
| Compound service | A coordinated set of separately accountable services assembled around a shared customer outcome. |
| Service coordination | The management of interactions, dependencies, progress, exceptions and next actions across participating services. |
| Orchestration | An interaction pattern in which an explicitly identified coordinator manages selected activities, dependencies or progress across services. |
| Choreography | An interaction pattern in which participants coordinate directly through common contracts, events and status exchanges without one mandatory central controller. |
| Hybrid coordination | An approach combining explicit coordination of selected activities with direct participant-to-participant interactions. |
| Coordination state | The bounded information needed to track participating services, dependencies, progress, exceptions and next actions across a joined-up journey. |
| Case management | Sustained management of a customer's circumstances, assessments, plans, tasks and service activities under an accountable operating model. |
| Closed-loop referral | A referral process that includes acknowledgement, acceptance or rejection, progress, completion and appropriate exception or escalation handling. |
| Authoritative service | A service operated by an accountable organisation that provides an authoritative result, calculation, determination or business operation. |
| Service catalogue | A governed collection of discoverable service descriptions, including purpose, outcomes, accountable providers, requirements, evidence and supported interactions. |


## A.4 Trust, identity and authority

| **Term** | **Definition** |
| :--- | :--- |
| Trust | Justified confidence that a participant, service or piece of evidence can be relied upon for a defined purpose and under specified conditions. |
| Digital identity | Information and mechanisms used to establish and verify the identity of a person, organisation, service or automated actor. |
| Verified credential | Digitally verifiable evidence issued by an accountable party that supports verification of a particular claim or attribute. |
| Digital wallet | A capability enabling a holder to securely manage and present digital credentials or other supported digital artefacts. |
| Identity binding | Establishing a sufficiently reliable relationship between an identity, account, credential, person or transaction. |
| Relationship | A recognised connection between participants, such as a person representing an organisation or supporting another person. |
| Authority | The lawful or otherwise valid basis for accessing information or performing an action. |
| Consent | Permission provided by a person where consent is the appropriate basis for an interaction or information use. |
| Delegation | An arrangement through which an actor exercises defined authority on behalf of another, subject to applicable scope, conditions and duration. |
| Purpose-bound access | Access limited to information or operations justified by a defined, authorised purpose. |
| Assurance | The level of confidence required in identity, evidence, authority or an interaction, proportionate to its sensitivity and risk. |
| Trust elevation | Increasing verification or assurance requirements when the sensitivity or consequences of an interaction increase. |
| Revocation | Withdrawal or invalidation of a credential, permission or delegated authority, with the change recognised by relevant relying services. |
| Policy Enforcement Point (PEP) | The logical component responsible for enforcing an authorisation decision at a protected service boundary. |
| Policy Decision Point (PDP) | The logical component responsible for evaluating an access request against applicable policy, authority, context and evidence. |
| Digital Identity Services Trust Framework (DISTF) | New Zealand's established framework for regulating and accrediting digital identity services within defined scopes. |


## A.5 Information and interoperability

| **Term** | **Definition** |
| :--- | :--- |
| Authoritative source | The recognised source responsible for maintaining or providing a particular fact, information item or domain result. |
| Semantic interoperability | The ability of participants to exchange and interpret information consistently while preserving its authoritative meaning and context. |
| Shared concept | A commonly understood information or service concept used to support discovery and interoperability across domains. |
| Semantic mapping | A governed relationship between concepts or definitions used by different organisations or systems. |
| Provenance | Information describing the origin, authority, derivation and relevant history of information, evidence or an outcome. |
| Minimum disclosure | Limiting information released to what is necessary for an authorised purpose. |
| Purpose-bound query | A request to an authoritative service for specified information or a result, subject to defined authority, purpose and scope. |
| Service contract | A governed description of a service's purpose, meaning, prerequisites, permitted interactions, results and operational behaviour. |
| DISCOVER | An interaction used to identify available services, capabilities, requirements and supported operations. |
| READ / QUERY | An interaction used to obtain authorised information, evidence or an existing authoritative result. |
| ACT / TRANSACT | An interaction requesting an accountable service to perform an authorised business operation. |
| NOTIFY / EVENT | An interaction communicating a material change, progress state or outcome to authorised participants. |
| Event-driven interaction | An approach in which participants communicate relevant changes through governed events rather than relying solely on synchronous requests. |
| Correlation identifier | A reference used to associate related interactions or events, subject to appropriate controls against unnecessary linkage. |
| Idempotency | A property ensuring that repeated execution of the same request does not unintentionally create duplicate business effects. |


## A.6 AI and automation

| **Term** | **Definition** |
| :--- | :--- |
| Artificial intelligence (AI) | Computational capabilities that perform tasks such as interpreting information, generating content, identifying patterns, making recommendations or supporting decisions. |
| Generative AI | AI capable of producing new content, including natural language, based on learned patterns and supplied context. |
| AI agent | An automated system capable of interpreting goals, planning activities and interacting with tools or services within defined constraints. |
| Agentic interaction | An interaction in which an AI agent plans or undertakes activities, potentially involving multiple services or tools. |
| AI-assisted service composition | The use of AI to identify, plan or coordinate relevant services around a customer outcome, subject to authoritative service contracts. |
| Authoritative grounding | Connecting AI-generated information or guidance to current, identifiable and appropriately governed authoritative sources. |
| Deterministic rules | Explicit, repeatable rules that produce defined outcomes for specified inputs and conditions. |
| Human oversight | Appropriate human review, approval, intervention or escalation where judgement, uncertainty, risk or accountability requires it. |


## A.7 Common abbreviations

| **Abbreviation** | **Meaning** |
| :--- | :--- |
| AoG | All-of-government |
| DGTS | Digital Government Target State |
| DPI | Digital Public Infrastructure |
| GDDA | Government Digital Delivery Agency |
| GCDO | Government Chief Digital Officer |
| GEAG | Government Enterprise Architecture Group |
| DISTF | Digital Identity Services Trust Framework |
| API | Application Programming Interface |
| AI | Artificial Intelligence |
| LLM | Large Language Model |
| MCP | Model Context Protocol |
| PEP | Policy Enforcement Point |
| PDP | Policy Decision Point |
