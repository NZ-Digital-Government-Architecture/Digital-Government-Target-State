# 12. Information, data and semantics

## 12.1 Information in a federated government

Joined-up services depend on participants obtaining information they can understand, trust and lawfully use.

The DGTS adopts a federated information architecture. Agencies and authorised providers remain authoritative for their domain information, while common standards and interoperability mechanisms enable that information to be used across organisational boundaries.

The architectural challenge is not simply moving information between systems. It is ensuring that the receiving service obtains the right information, with the correct meaning, authority, currency and permitted use.

The architecture therefore establishes three requirements:

- **Preserve authoritative meaning:** Information must retain its source, definition, context and provenance.

- **Use information for a defined purpose:** Access must be supported by appropriate authority and limited to the information required.

- **Minimise unnecessary disclosure:** Prefer verified evidence, authoritative results or scoped access where these satisfy the service need.

Different circumstances require different exchange mechanisms. A verified credential may establish a stable fact, while a live query may be necessary where current information is critical. Controlled transfer remains appropriate where information must lawfully be retained for an ongoing function.

The following sections define how these mechanisms are selected and how semantic integrity, information quality and accountability are maintained.

> **DIRECTION**: Government information remains authoritative within accountable domains and is made available through governed, purpose-specific mechanisms. Information exchange minimises unnecessary disclosure, duplication and persistence while supporting legitimate statutory, operational and service-delivery needs.


## 12.2 Purpose-specific information access and exchange

The DGTS supports a progressive shift from broad, default information sharing towards purpose-specific access and exchange.

The access-based policy model establishes the policy and authority conditions under which information may be used. The information-exchange architecture gives effect to those conditions through mechanisms that support authorised, purpose-bound interactions.

This changes the preferred approach to information use, rather than requiring an immediate replacement of information-sharing arrangements. Different service needs will continue to require different mechanisms.

For example:

- A customer-held credential may provide sufficient evidence of a fact.

- An authoritative service may answer a specific eligibility question without disclosing the underlying information.

- A receiving agency may require a particular attribute from an authoritative source.

- A live query may be necessary where current information is critical.

- A controlled transfer may be required where information must be retained for an ongoing statutory or operational function.

The architecture therefore supports multiple information-access patterns, selected according to the purpose, authority, assurance, information currency and operational requirements of the interaction

### 12.2.1 Selecting the least-intrusive mechanism

The architecture favours the least intrusive information mechanism sufficient to achieve the authorised outcome.
![Architecture diagram](./images/dgts-section-12-image-01.png)
Figure 3 - illustrative information-access patterns, from minimal disclosure to broader authorised information exchange

| **Pattern** | **Appropriate use** | **Information and persistence expectations** |
| :--- | :--- | :--- |
| **Public information** | General guidance or service discovery without personal information. | Authoritative, current content with provenance and effective dates. |
| **Verified evidence or proof** | A fact can be established through a trusted credential, attestation or authoritative confirmation. | Disclose only the required claim or result, with appropriate verification evidence. |
| **Scoped attribute** | A receiving service requires a specific information value rather than a complete record. | Return only the permitted attribute, with its meaning, currency and provenance. |
| **Purpose-bound query** | Current authoritative information or a calculation is required from the source. | Return the minimum sufficient response without unnecessary copying or persistence. |
| **Curated transfer** | A defined dataset must be transferred to support an authorised operational or statutory function. | Specify the purpose, recipient, information scope, ownership, retention and onward-use conditions. |
| **Broader record access** | A justified statutory, operational or exceptional need requires more extensive information. | Apply explicit authority, proportionate controls, audit, retention and review. |


These patterns are not a mandatory sequence or a hierarchy that must always be followed. The appropriate mechanism depends on:

- **Purpose and authority:** What information is needed, why, and under what lawful basis?

- **Minimum disclosure:** Can the outcome be achieved through a proof, result or limited attribute?

- **Currency and assurance:** How current and reliable must the information be?

- **Operational requirements:** What latency, availability, volume and recovery characteristics are necessary?

- **Persistence:** Does the receiving organisation need to retain the information, and for how long?

- **Accountability:** Which organisation is responsible for the information and its subsequent use?

A credential may be appropriate for one interaction, while a live query is preferable for another because current information is essential.

Similarly, an authorised transfer may be necessary where the receiving organisation must retain evidence, undertake ongoing case management or meet statutory recordkeeping obligations.

The architectural requirement is to justify the information disclosed and retained, rather than assume that broader access or copying is necessary.

### 12.2.2 Illustrative example: authoritative income verification

Consider an application for assistance where eligibility depends on income information held by Inland Revenue.

The receiving agency may need to establish whether the applicant's assessable income falls below a specified threshold for a defined period.

Rather than transferring detailed income records, Inland Revenue could issue a credential and/or expose an authoritative service that evaluates the relevant income information and returns:

- the requested result;

- the applicable income definition;

- the assessment period;

- the information's currency;

- relevant provenance and assurance; and

- any limitations affecting interpretation.

The receiving agency can then use that result as evidence within its own eligibility assessment.

If a specific income amount is required, a scoped attribute may be appropriate. If the receiving agency must retain detailed information for an authorised statutory function, a controlled transfer may instead be justified.

This demonstrates an important distinction:

The source agency remains authoritative for the information and any calculation it performs. The receiving agency remains accountable for its own business decision.

The trust and authorisation mechanisms described in Section 12 determine whether the interaction is permitted. The service contracts described in Section 14 define how the relevant capability is invoked and how its results are interpreted.

## 12.3 Semantic interoperability

Technical connectivity alone does not establish meaningful interoperability. Government organisations may use different terms, definitions, classifications and business rules for information that appears similar.

For example:,

- Gross annual income, taxable income and assessable household income are related but different concepts.

- Residential address, postal address, property ownership and location during an emergency may represent different facts.

- A person's relationship to another individual may have different meanings depending on the service, legislation or decision being made.

If these differences are not understood, information can be exchanged successfully but interpreted incorrectly.

The DGTS therefore requires information to retain its authoritative meaning and context when used across organisational boundaries.

- Semantic interoperability is established through complementary mechanisms:

- **Authoritative domain definitions:** Agencies maintain the meaning of information within their statutory and operational context.

- **Shared concepts and vocabularies:** Common definitions support discovery and understanding across government.

- **Governed semantic mappings:** Relationships between domain-specific and shared concepts are explicitly defined and maintained.

- **Provenance and context:** Information carries sufficient metadata to establish its source, meaning, period, quality and permitted interpretation.

- **Machine-understandable descriptions:** Services, information, evidence and rules can be discovered and interpreted by conforming systems and authorised automated actors.

- The architecture does not require a single universal data model for all government information. Instead, it establishes shared semantic conventions where interoperability is needed, while preserving legitimate differences between agency domains.

### 12.3.1 Authoritative meaning and shared concepts

A shared concept provides a common point of understanding. It does not replace the authoritative definition used by an agency.

For example, a shared concept of *income* may help a service discover relevant information sources. However, the actual eligibility assessment may depend on a specific statutory definition of *assessable income*.

The receiving service must therefore identify the definition it requires and determine whether the source's information or calculation satisfies that requirement.

Where definitions differ, their relationship must be explicitly mapped or resolved through an authoritative capability. Semantic mappings must not silently change the meaning of information or substitute one agency's interpretation for another.

This is particularly important for AI-enabled services, where automated discovery and composition depend on machine-understandable descriptions. AI may assist with identifying possible relationships between concepts, but authoritative mappings and interpretations must remain governed, testable and traceable.

### 12.3.2 Semantic governance and stewardship

Semantic interoperability requires enduring governance, not simply the publication of a central data dictionary.

- For priority information and service concepts, the architecture should establish:

- accountable owners and stewards;

- authoritative definitions and sources;

- relationships to shared concepts;

- approved mappings and transformations;

- provenance, quality and currency requirements;

- versioning and effective dates;

- processes for resolving conflicting definitions; and

- change notification and compatibility expectations.

Common semantic assets should be discoverable and reusable across agencies. Their stewardship must involve the relevant domain authorities and government data stewardship functions, rather than assuming that a central technical platform can determine authoritative meaning independently.

## 12.4 Information quality, provenance and lifecycle

Information that is authoritative for one purpose is not necessarily suitable for another. A value may be technically valid but inappropriate for a particular service because it is outdated, incomplete, derived using a different definition or lacks sufficient assurance.

The DGTS therefore requires information and evidence exposed across organisational boundaries to carry the metadata necessary to establish whether they can be relied upon:

| **Concern** | **Architecture expectation** |
| :--- | :--- |
| Authority | Identifiable accountable source or issuer. |
| Meaning | Defined information concept, context and applicable interpretation. |
| Provenance | Traceable origin and relevant derivation or transformation. |
| Currency | Relevant effective date, observation period and freshness. |
| Quality | Known limitations and confidence appropriate to the intended use. |
| Assurance | Evidence of verification or validation where required. |
| Lifecycle | Applicable version, expiry, correction, withdrawal or revocation arrangements. |
| Permitted use | Relevant purpose, disclosure, retention and onward-use constraints. |


These requirements should be proportionate to the information and interaction.

For example:

- Public service guidance may require authoritative ownership, publication dates and versioning.

- A verified credential may additionally require issuer assurance, subject binding and revocation status.

- An income calculation may require the applicable definition, assessment period, rule version and information currency.

The receiving organisation remains responsible for determining whether the information is sufficient for its intended purpose. Where information is corrected, withdrawn or superseded, the architecture should support appropriate notification or revalidation where subsequent use depends on its continuing accuracy.

Information interoperability therefore requires more than successful exchange. It requires participants to understand what the information means, where it came from, whether it remains valid and how it may be used.

## 12.5 Information persistence, transfer and accountability

The DGTS seeks to minimise unnecessary duplication of operational information across government. However, minimisation does not mean that information can never be transferred, retained or copied. Some services require information to be retained for statutory, evidential, operational or customer-service purposes.

- Where information is transferred or persisted outside its authoritative source, the receiving organisation must establish:

- the lawful purpose and authority for retaining it;

- the information required and its intended use;

- the accountable owner of the receiving record;

- applicable privacy, security and sovereignty requirements;

- retention, correction and disposal obligations;

- restrictions on onward disclosure or secondary use; and

- how provenance and subsequent changes will be handled.

The receiving organisation becomes responsible for its own use and management of the information, even where the original source remains authoritative for the underlying fact. Authoritative ownership of a fact does not remove another organisation's accountability for information it lawfully receives and retains.

Shared infrastructure should retain only the information and state necessary for its explicitly assigned responsibilities, consistent with the DPI information and state model in Section 10. Information exchange and persistence arrangements must also avoid unnecessary linkage between agency records or the inadvertent creation of cross-government customer identifiers.

The architecture therefore favours access to authoritative sources where practical, while recognising that controlled information transfer remains a legitimate and sometimes necessary pattern.

## 12.6 Architecture implications and further development

The federated information architecture establishes a direction for making government information more accessible, interoperable and reusable without requiring centralised operational records or universal data models.

Further work is required to translate this direction into reusable standards, implementation profiles, and operating arrangements.

| **Priority** | **Further architecture work** |
| :--- | :--- |
| Information-access patterns | Define selection criteria and implementation profiles for proofs, attributes, queries, transfers and broader access. |
| Authoritative-source discovery | Establish consistent registration of information owners, sources, definitions, currency and access mechanisms. |
| Semantic interoperability | Develop shared concepts, domain mappings, semantic contracts and governance arrangements. |
| Information provenance and quality | Define minimum metadata, verification, freshness and lifecycle requirements for reusable evidence. |
| Transfer and persistence | Establish common expectations for retention, onward use, correction, lineage and disposal. |
| Information governance | Clarify stewardship, change management and conformance responsibilities across government data and digital service domains. |


These profiles should be developed and tested through practical cross-agency service scenarios, beginning with information needs that are common, high-value and sufficiently bounded to demonstrate reuse.

Examples include:

- Verified credentials and reusable evidence.

- Authoritative income verification.

- Address and location evidence.

- Business registration and status.

The information architecture determines what information is required, its authoritative meaning and the appropriate mechanism for obtaining it.

Trust and information interoperability are necessary but not sufficient for joined-up services. Participants must also be able to discover, invoke and depend on one another's authoritative capabilities. Section 14 establishes the service contracts and operational behaviours required to make this possible.
