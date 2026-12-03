
# 2 AI-assisted Customer Journeys

## 2.1 From agency conversations to joined-up government journeys

AI creates an opportunity for government to provide a more cohesive and consistent customer experience, whether customers engage through an agency or a cross-government service. It can enable a “meet the customer where they are” experience, where a conversation can start with the customer expressing one need and naturally expanding to address their broader set of needs that may cross agency boundaries.

Agency AI doesn’t have to equate to agency-specific AI infrastructure. Agencies can provide their own branded conversational channel while consuming shared government AI capabilities and exposing agency-specific semantics, knowledge and executable capabilities into the shared ecosystem.

In the architecture described below:

- Channels are federated. That means, the customer’s context can start at any agency and either remain completely within the domain of that agency or it can expand as the conversation progresses. The shared service catalogue will provide the capability to look up meaning, knowledge and tools needed to support the customer as their context expands across agency boundaries.
- Intelligence and orchestration are shared.
- Knowledge and transactions remain authoritative at agencies.
- Trust and policy govern interactions between them.

In this architecture, agency autonomy and all-of-government consistency are not mutually exclusive. The frontend provides federation of the customer experience. The backend provides federation of agency capabilities. Both aim to drive modularity in order to keep investment costs down through reuse and repetition of delivery.

Agencies retain their existing websites, branding, customer relationships, authoritative knowledge, transaction capabilities and policy authority. As organisational structures change there is also the opportunity to consolidate or re-orient the frontend channels as well as backend capabilities.

Across agencies there are common conversational components, common AI infrastructure, common journey orchestration that can either provide agency-centric journeys or multi-agency journeys, cross-agency capability discovery, common trust mechanisms and common guardrails.

![Federated AI Capabilities](images/federated-ai-capability.png)

## 2.2 Federated AI architecture

There are four layers to the federated architecture:

1. **Common customer conversational experience**, where people interact through government or public AI channels.
   - Agencies can still deliver their own branded AI chat interface, but should be able to leverage common technology enablers, e.g. embedding a web component or iframe within their web site, using SDKs to build a front end, etc.
   - Public AI chat software should have access via an AI capability gateway to selected parts of government AI stack that will initially allow discovery, understanding, planning and navigation of government services.
2. **Shared Government AI Assistant**, where customer context is maintained and interactions are planned and orchestrated.
3. **Digital Public Infrastructure**, which provides common AI, discovery and trust capabilities.
4. **Agency capabilities**, where authoritative government information, rules, decisions and transactions remain under agency control.

![AI Layers](images/ai-layers.png)

This separation of concerns into these layers is important. It reinforces a federated target state in which agencies remain authoritative for operational information, service rules, formal decisions and records, while common architecture provides the mechanisms for trust, discovery, policy, interoperability and coordination. The architecture therefore does not imply that a central government AI becomes the decision-maker or a new system of record.

At the bottom of the architecture agencies expose semantics, knowledge and actions. There is a distinction between semantics and knowledge.

![Semantics Knowledge Action](images/semantics-knowledge-action.png)

### 2.2.1 Customer layer

Using AI, a customer should be able to explain what they are trying to achieve using plain dialogue and their own voice, rather than needing to understand which agency owns each part of the service and navigating the idiosyncrasies of agency forms, language and structures. The DGTS architecture expresses this as a customer being able to start through a suitable channel, explain the desired outcome, authorise information access where required, and have government services work together behind that experience.

An ambition of the architecture is to "meet the customer where they are". Customers may interact through government channels, agency channels, personal AI agents or trusted intermediaries, with consistency of authoritative information and service hand-offs being more important than forcing everyone through a single user interface. The architecture must allow a customer to begin the conversation in an agency channel and continue the conversation there even when it broadens to a cross-agency situation.

#### 2.2.1.1 Shared Govt AI Capabilities and Orchestration

The Shared Govt AI Capabilities and Orchestration provides a common reasoning and orchestration plane. It is responsible for:

- Conversation management
- Journey planning and orchestration
- Agent / Tool orchestration
- Guardrails / Policy / Observability / Human handoff

This means a conversation initiated via an agency’s AI chat interface isn’t limited to the agency boundary. For example, a customer interacting via the IRD website could ask – “I'm retiring next month. What do I need to do?"

The IRD-hosted assistant could:

1. Answer IRD-specific questions.
2. Query IRD knowledge.
3. Recognise this as a broader retirement life event.
4. Discover NZ Super and other relevant services.
5. Invoke MSD capabilities.
6. Potentially execute IRD and MSD actions, subject to identity, consent, delegation and policy.

> The channel context might be IRD, but the journey context can be cross-government.

### 2.2.2 DPI shared AI infrastructure

The DPI layer provides common technology capabilities that will support the customer layer above. It is a pivotal place in the architecture for supporting both frontend and backend federation. It is not concerned with customer-specific content/data or logic but provides all the necessary components to allow both agency and cross-agency journeys. These technical capabilities include:

- Large language models / Model gateway
- Knowledge graph / GraphRAG
- RAG
- Agent runtime

The Service Catalogue is used by the orchestration layer to discover what government capabilities exist. The diagram above shows the catalogue containing three types of entry for each agency.

![Service Catalogue](images/service-catalogue.png)

These correspond roughly to three fundamentally different things that AI needs:

1. Reasoning / delegation

   "There is an IR agent capable of handling taxation matters."

2. Actions

   "There is an IR tool capable of updating a person’s bank account details."

3. Knowledge / semantics

   "There is an authoritative IR information source explaining tax residency."

### 2.2.3 NZ Government Agency Services

The bottom layer of the architecture is extremely important. There won’t be an AI data swamp in the DPI, rather:

> Agencies expose authoritative, machine-consumable knowledge, semantics and executable capabilities that can be discovered and orchestrated through shared AI infrastructure.

#### 2.2.3.1 Exposing knowledge held in GraphRAG

There are any number of options for how a GraphRAG database can be realised within agencies. Specific implementation is less important than exposing consistent, interoperable knowledge and semantic capabilities. This will include:

- A set of common operations required across all agencies:
  - `searchKnowledge`
  - `getConcept`
  - `getRelationships`
  - `getServiceInformation`
  - `getSource`
  - `getProvenance`
- An aligned ontology and shared semantic around key concepts, e.g.:
  - Person
  - Organisation
  - Service
  - Benefit
  - Eligibility
  - Life Event
  - Agency
  - Evidence
  - Entitlement

Agencies should expose the meaning of concepts used in the knowledge graph. This is achieved by referencing machine-readable vocabularies, glossaries and ontologies.

## 2.3 Enabling AI technologies

### 2.3.1 Large Language Models

Large language model (LLM) technology will provide several core capabilities across all layers of the architecture, such as:

- The core language and reasoning capability for AI and agent-based solutions.
- Interpreting customer needs and context.
- Reasoning and planning across available capabilities.
- Using authoritative knowledge and semantics to ground understanding.
- Selecting agents and tools to retrieve information or undertake actions.
- Synthesising results into a coherent customer interaction.

LLMs provide probabilistic interpretation and reasoning. They excel at:

- Understanding natural language and intent – interpreting the many ways a customer can express the same underlying need.
- Working with ambiguity and context – relating “Who ***runs*** NZ Super?” to concepts such as “***administered by***” or recognising that “I'm retiring” implies a broader set of government needs.
- Synthesising information – combining relevant material from multiple sources into a coherent explanation.
- Reasoning and planning – decomposing an open-ended customer need into questions, steps and potentially multiple government services.
- Semantic bridging – connecting customer terminology with government terminology, vocabularies and concepts.
- Tool/agent selection – deciding which specialised agent, knowledge source or executable capability is relevant to the task.
- Conversation – maintaining context through a multi-step interaction and explaining complex government concepts in accessible language.

LLMs are less suited to activities requiring deterministic and assured outcomes. These are better delegated to rules engines, calculation services and other authoritative systems, although advances in AI reasoning continue to expand the range of tasks LLMs can reliably support. Where results need to be repeatable, auditable and authoritative, the LLM should generally orchestrate an appropriate deterministic tool or component rather than being the final decision maker.

LLM components in the architecture will require support from several other technologies:

- Knowledge – provided from agencies and across agencies/government in the form of RAG and GraphRAG.
- Semantics – the meaning and definitions of terms and concepts provided through glossaries, ontologies and making use of technologies such as Resource Description Framework (RDF), Simple Knowledge Organization System (SKOS) and Web Ontology Language (OWL).
- Tools – services, tools and agents that can be invoked via APIs, e.g. Model Context Protocol (MCP) and Agent-to-Agent protocol (A2A).

![Language Reasoning Planning Synthesis](images/language-reasoning-planning-synthesis.png)

Agencies remain authoritative for the meaning of concepts within their domains. DGTS provides standards and mechanisms through which those semantics can be discovered, referenced and related across government.

### 2.3.2 Exposing “Meaning” – RDF, SKOS, OWL, etc.

Shared ***meaning*** is required to support both agency and cross-agency AI customer journeys. For example, cross government AI may need to understand:

- What is a Benefit?
- What is a Person?
- What does *eligibleFor* mean?
- Is NZ Super a Service, Entitlement or Payment?
- How is Retirement related to services?

Knowledge will be retrieved from agencies using standard interfaces. The payload returned is the semantic model or ontology that agencies author and manage. The ontology can be represented using RDF, SKOS, OWL or some other canonical semantic representation.

Agencies won’t just expose *knowledge content*. They will also expose the meaning of the concepts used in that knowledge, ideally by referring to machine-readable vocabularies, glossaries and ontologies.

| Need | Standard | Role |
| --- | --- | --- |
| Give a concept a globally unique identifiable meaning. | RDF | RDF identifies concepts and expresses statements about them. It is specifically designed for exchanging and merging data even where underlying schemas differ. [w3.org](https://www.w3.org/RDF/) |
| Publish a glossary / controlled vocabulary | SKOS | Preferred labels, alternative labels, definitions/notes, broader/narrower/related concepts, concept schemes and mappings between schemes. SKOS was specifically designed for thesauri, taxonomies and classification schemes. [w3.org](https://www.w3.org/TR/skos-reference/) |
| Define a formal domain model | OWL 2 | Defines classes, properties, relationships and formal semantics that machines/reasoners can interpret. [w3.org](https://www.w3.org/TR/owl2-overview/) |
| Define data expectations/constraints | SHACL | Describes and validates the shape of RDF graphs, including properties, types, cardinalities and other constraints. [w3.org](https://www.w3.org/TR/shacl/) |
| Describe/catalogue published data and services | DCAT 3 | Standard model for cataloguing datasets and data services so they can be discovered and federated across catalogues. [w3.org](https://www.w3.org/TR/vocab-dcat-3/) |

#### 2.3.2.1 Simple Knowledge Organization System - SKOS

SKOS provides a “common data model for sharing and linking knowledge organization systems via the Web”. For example, if MSD uses a business concept *Dependent Child*, instead of just putting the words "dependent child" into a GraphRAG database, MSD could publish a stable identifier for the concept, with semantic information such as the following.

```text
Concept:
  https://example.govt.nz/msd/concept/dependent-child
Preferred label:
  "Dependent child"
Definition:
  [authoritative agency definition]
Broader concept:
  "Child"
Related concepts:
  "Caregiver"
  "Dependency"
  "Family"
Source:
  [authoritative policy/legislation/source]
```

SKOS also has the mapping properties that allows linking of SKOS concepts across different concept schemas using the following:

- `skos:closeMatch`
- `skos:exactMatch`
- `skos:broadMatch`
- `skos:narrowMatch`
- `skos:relatedMatch`

> “The property skos:closeMatch is used to link two concepts that are sufficiently similar that they can be used interchangeably in **some** information retrieval applications.”

This means that the following type of relationship can be established across agencies. The agencies don't necessarily have to assert that the concepts are identical. They can explicitly say that they are closely related.

![SKOS Close Match](images/skos-close-match.png)

Constructing one enormous all-of-government canonical ontology is likely unrealistic. Rather, each agency retains authoritative definitions for their domains, while DGTS establishes:

- common identifiers.
- minimum semantic publishing conventions.
- shared concepts where genuinely shared.
- mapping mechanisms between agency vocabularies using SKOS or similar technology.
- provenance and authority.
- discovery.

#### 2.3.2.2 Glossary, Vocabulary and Ontology

Glossaries, vocabularies and ontologies play a key role in supporting the AI architecture.

- **Glossary:** What do these words mean?
- **Vocabulary:** What concepts do we use and how are they related?
- **Ontology:** What kinds of things exist in the domain, and what do their relationships formally mean?

| | Glossary | Vocabulary | Ontology |
| --- | --- | --- | --- |
| Purpose | Establishes an agreed **meaning for business terms** | Establishes an agreed set of **concepts and relationships** used to describe a domain | Formally defines **types of things, their properties, relationships and constraints** within a domain |
| Typical content | Term, definition, aliases, owner, authoritative source | Concepts, preferred/alternative labels, definitions, broader/narrower/related concepts and mappings | Classes, properties, relationships, hierarchies, domain/range, equivalence and constraints |
| Example | **Parent:** IRD provides a child-support-specific definition identifying the circumstances under which a person is considered a parent. [ird.govt.nz](https://www.ird.govt.nz/glossary-source) | **Parent** represented as an identifiable concept, with "Parent" as its preferred label and links to related concepts such as **Child**, **Liable Parent**, **Receiving Carer** and **Non-parent Carer**. IRD separately defines liable parent, receiving carer and non-parent carer in its glossary. [ird.govt.nz](https://www.ird.govt.nz/glossary-source) | **Parent** modelled as a type of Person, with formal relationships such as parentOf → Child. Child-support-specific concepts can then describe roles such as LiableParent and ReceivingCarer. *This is an illustrative ontology model, not IRD's published model.* |
| Structure | Relatively lightweight; primarily human-oriented | Structured and machine-readable conceptual model | More formal, explicit and machine-interpretable semantic model |
| Key technologies | Business glossary/catalogue products; potentially **RDF/SKOS** | **RDF + SKOS** are particularly applicable | **RDF/RDFS + OWL**; **SHACL** can define and validate graph constraints |
| AI value | Gives the LLM authoritative **definitions and terminology** | Gives AI identifiable concepts and relationships for **semantic resolution and disambiguation** | Gives AI explicit **domain meaning and relationship semantics**, enabling richer grounding, graph traversal and potentially formal reasoning |

The Web Ontology Language (OWL) is designed for formalised vocabularies, defining terms through their relationships with other terms and providing formally defined semantics. [w3.org](https://www.w3.org/TR/owl2-overview/)

## 2.4 Semantic assets supporting use cases

Exposing semantic assets from agencies must serve a purpose and the type and level of technology used must be driven by the consuming use cases. For example, OWL may only be required for certain types of use cases and customer journeys and not others. An agency should not publish RDF, an ontology or an MCP endpoint simply because those technologies exist. The question is: “*what does an AI or another agent need to understand, discover, decide or do*”? Also, *“how much is required across agencies and how much can remain within the agency boundary”?*

The following table maps the use case types to the technology that is likely to support them.

| AI / integration use case | What the AI needs from an agency | Likely technology / standard |
| --- | --- | --- |
| Understand terminology | Authoritative definitions such as *parent*, *dependent child*, *income*, *resident* | Glossary, **SKOS/RDF**, persistent concept identifiers |
| Relate customer language to government concepts | Labels, synonyms, definitions and concept mappings | **SKOS**, embeddings/vector index, semantic catalogue |
| Understand the service landscape | Services, purposes, administering agency, target population, prerequisites, related services and life events | Shared service vocabulary/ontology, **RDF/SKOS/OWL**, service catalogue |
| Answer questions about a service | Authoritative guidance, legislation, policy and explanatory content | **RAG / GraphRAG**, searchable knowledge service, provenance |
| Discover potentially relevant services | Relationships between circumstances, needs, life events and services | Knowledge graph/GraphRAG + ontology |
| Determine potential eligibility | Eligibility criteria and questions/information needed to evaluate them | Machine-readable eligibility model + deterministic **rules/decision service** |
| Obtain authoritative customer facts | Verified facts such as income, age, residency or existing entitlement | Governed APIs/data products; identity, consent, purpose and authorisation |
| Perform a transaction | Defined actions such as apply, update, submit, check status | **API / MCP tools** exposed through agency trust boundary |
| Delegate to specialist capability | Description of what an agency agent is capable of handling | Agent capability description, **MCP / A2A** or equivalent agent protocol |
| Explain an outcome | Decision result, reasons, rules/evidence used and authoritative sources | Decision/rules output + provenance + LLM explanation |
