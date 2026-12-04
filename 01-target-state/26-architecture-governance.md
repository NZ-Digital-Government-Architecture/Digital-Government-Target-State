# 26. Architecture governance

## 26.1 Coordinated architecture governance

The DGTS requires coordinated architecture governance to maintain system-wide coherence while preserving appropriate agency autonomy.

Governance should focus on decisions that affect shared responsibilities, interoperability, common capabilities or other participants, rather than unnecessarily centralising routine agency design choices.

GDDA is accountable for maintaining the published architecture baseline, supported by GEAG and relevant system and domain leads.

Architecture decisions should be managed at the appropriate level:

- **Agency decisions:** Managed within agency governance where they conform to established DGTS requirements.

- **Shared capability decisions:** Led by the accountable capability owner, with appropriate cross-agency consultation and assurance.

- **System-wide architecture decisions:** Coordinated through DGTS architecture stewardship, with advice from GEAG and relevant system leads and approval through the appropriate mandated authority.

- **Material exceptions:** Explicitly assessed, approved, recorded and reviewed.

- **Strategic and investment decisions:** Escalated through established executive, investment or government decision-making arrangements.

The architecture baseline must remain versioned and traceable, with significant decisions recording their rationale, evidence, implications, dependencies and status.

Implementation evidence, agency feedback and emerging requirements should inform controlled updates to the architecture, standards and reusable implementation assets.

> **DIRECTION**: The DGTS will be maintained through coordinated system-wide architecture stewardship, supported by cross-agency participation, documented decisions, reusable conformance evidence and controlled change.<br>Governance must preserve the agreed architecture direction while enabling justified implementation flexibility, progressive adoption and evidence-led evolution.


## 26.2 Architecture stewardship and responsibilities

The Government Digital Delivery Agency (GDDA) is the accountable owner of the published DGTS architecture, with architecture stewardship supported by the Government Enterprise Architecture Group (GEAG).

The architecture also depends on the responsibilities and expertise of agencies, system leads, capability operators and assurance functions.

The following model describes the principal architecture governance responsibilities.

| **Role** | **Primary responsibility** |
| :--- | :--- |
| **GDDA accountable owner** | Maintain the overall DGTS architecture direction and its alignment with government digital strategy, investment priorities and system outcomes. |
| **DGTS architecture stewardship** | Maintain the architecture baseline, decisions, standards backlog, reference patterns, roadmap, change records and exception register. |
| **GEAG** | Provide cross-agency architecture expertise, challenge, consultation and recommendations on significant architecture questions and proposed changes. |
| **Relevant system and domain leads** | Provide authoritative direction within their mandates, including applicable information, data, identity, privacy, security, accessibility and other specialist requirements. |
| **Agency architecture authorities** | Apply the DGTS within agency strategies, investments and solutions; demonstrate alignment; identify dependencies; and raise material departures or unresolved questions. |
| **Agency and service owners** | Retain accountability for authoritative information, business rules, decisions, service delivery and operational records. |
| **Shared capability and product owners** | Ensure reusable capabilities are designed, operated, assured and evolved consistently with the DGTS and applicable service obligations. |
| **Assurance and conformance functions** | Assess applicable architecture requirements, implementation evidence, operational risks and proposed remediation or exceptions. |
| **Cross-government investment and delivery governance** | Use DGTS alignment and architecture assurance evidence to inform investment, procurement, prioritisation and delivery decisions within established mandates. |


These responsibilities are complementary.

Architecture stewardship does not transfer statutory authority, domain accountability or operational ownership from agencies and providers.

Similarly, GEAG provides a mechanism for cross-agency architectural collaboration and challenge. Its participation does not, by itself, confer formal approval authority over agency investments, statutory decisions or system-wide standards.

The precise allocation of formal decision and approval rights must reflect the applicable mandates and established governance arrangements.

## 26.3 Architecture decision-making

The DGTS establishes enduring architecture direction through its principles and core architecture decisions.

However, implementation will continue to raise questions that require further design, evidence and explicit decisions.

These may include:

- Placement of common, shared, federated or agency-specific capabilities.

- Boundaries between DPI, customer channels and authoritative agency services.

- Permitted information and state within shared infrastructure.

- Trust, identity, relationship and authority mechanisms.

- Information-access and semantic interoperability requirements.

- Cross-agency coordination responsibilities and state placement.

- AI capability placement and automated interaction safeguards.

- Participation, conformance and operational assurance requirements.

Architecture decisions should be made at the appropriate level.

**Decision categories**

| **Decision category** | **Scope** | **Recommended governance approach** |
| :--- | :--- | :--- |
| **Agency implementation decisions** | Technology and design choices within an agency's accountable domain that conform to DGTS requirements. | Managed through agency architecture governance, with relevant conformance evidence. |
| **Shared capability decisions** | Design, operation or evolution of a reusable capability affecting multiple participants. | Led by the accountable capability owner, with consultation and assurance proportionate to cross-agency impact. |
| **Cross-government architecture decisions** | Changes to common standards, responsibility boundaries, interaction contracts or system-wide architecture positions. | Coordinated through DGTS architecture stewardship, with GEAG and relevant system-lead advice and approval through the appropriate mandated authority. |
| **Material architecture exceptions** | Proposed departures from applicable DGTS requirements that may affect interoperability, security, accountability or system outcomes. | Formally assessed and recorded, with approval through the relevant authorised governance process. |
| **Strategic or investment decisions** | Choices affecting significant funding, mandates, delivery commitments or government policy. | Escalated through the applicable investment, executive, ministerial or other established decision-making arrangements. |


This approach avoids unnecessarily centralising routine agency design decisions while ensuring that choices with wider system consequences receive appropriate scrutiny.

The key distinction is between implementation freedom within agreed boundaries and decisions that change those boundaries for other participants.

## 26.4 Maintaining the architecture baseline

The DGTS should be maintained as a controlled, versioned architecture baseline.

The baseline should include:

- Architecture principles and core decisions.

- Logical architecture views and responsibility boundaries.

- Approved standards and implementation profiles.

- Reference service and interaction patterns.

- Conformance requirements and reusable assurance assets.

- Significant architecture decision records.

- Open questions, assumptions and dependencies.

- Approved exceptions and their conditions.

- The architecture development backlog and rolling roadmap.

Each significant architecture asset should identify its owner, status, version, dependencies and applicable implementation guidance.

The architecture status model established in Section 1 continues to apply. The status of an architecture position must not be confused with the approval status of an individual project or investment.

A proposed implementation may conform to an Accepted architecture position while still requiring normal funding, operational, privacy, security or other approvals.

Similarly, an Open architecture decision does not authorise an implementation to disregard established principles or requirements.

## 26.5 Change and exception management

The architecture must be able to evolve without allowing unmanaged divergence.

Changes may arise from new evidence, technology developments, legislation, policy, implementation experience or identified limitations in existing architecture positions.

Exceptions may also be justified where an agency's statutory responsibilities, service requirements, risk or existing investments make a standard approach inappropriate.

The architecture should distinguish between:

- **Architecture change:** A proposed amendment to the common architecture baseline, potentially affecting multiple participants.

- **Implementation variation:** A different technical or operating approach that remains consistent with applicable DGTS requirements.

- **Architecture exception:** A justified departure from an applicable requirement or approved position.

Implementation variation does not require an exception merely because an agency uses a different technology or operating model.

**Change and exception process**

The following process should apply to material architecture changes and exceptions.

**1. Record the proposal**

Document the proposed change or departure, its purpose, affected architecture decisions or profiles, and the organisations involved.

**2. Assess the implications**

Evaluate:

- Customer and system outcomes.

- Statutory and operational accountability.

- Interoperability and reuse.

- Privacy, security, resilience and sovereignty.

- Information ownership, persistence and lifecycle.

- Whole-of-system cost and investment implications.

- Dependencies and transition requirements.

**3. Consult affected parties**

Seek input from relevant agencies, capability owners, system leads and assurance functions.

GEAG should provide cross-agency architectural challenge where the proposal has material system-wide implications.

**4. Determine the appropriate decision pathway**

Identify the authorised decision-maker according to the nature, significance and mandate of the issue.

Escalate matters requiring changes to government policy, investment commitments or statutory responsibilities through the appropriate established arrangements.

**5. Record the decision and conditions**

Document the outcome, rationale, supporting evidence, affected participants and any conditions.

Approved exceptions should have an accountable owner, review or expiry date, and remediation or transition requirements where appropriate.

**6. Update and communicate**

Update the relevant architecture baseline, standards, reference patterns, conformance tests and implementation guidance.

Communicate material changes to affected agencies and capability operators, including compatibility and transition implications.

**Exception principles**

Exceptions should be:

- **Justified:** Based on demonstrable service, legal, operational or system requirements.

- **Proportionate:** Limited to the scope necessary to address the identified need.

- **Transparent:** Recorded with a clear rationale, owner and applicable conditions.

- **Time-bound where appropriate:** Reviewed as circumstances, standards or available capabilities change.

- **Managed:** Supported by compensating controls, remediation or transition arrangements where required.

Exceptions must not become an informal mechanism for avoiding common interoperability requirements or duplicating capabilities without justification.

## 26.6 Cross-agency architecture collaboration

The DGTS has been shaped through cross-agency engagement, including the GEAG architecture workshops.

That collaboration should continue as the architecture moves from logical definition into practical implementation.

Cross-agency architecture collaboration is particularly valuable where:

- Multiple agencies depend on a common capability or service pattern.

- Existing standards or domain definitions are inconsistent.

- An architecture decision affects the responsibilities of several organisations.

- A proposed shared capability creates significant operational or concentration risks.

- Implementation evidence challenges an established assumption.

- An emerging standard or technology could materially affect the architecture direction.

GEAG can provide a forum for testing proposals, identifying trade-offs, sharing implementation evidence and developing recommendations.

More focused working groups may be appropriate for specific architecture domains or implementation questions, drawing on the relevant agencies, system leads and specialist expertise.

The objective is not to require every design decision to be debated collectively.

It is to ensure that decisions with system-wide consequences benefit from the expertise and experience of the organisations that must implement and operate them.

## 26.7 Governance through delivery and assurance

Architecture governance should operate throughout the investment and delivery lifecycle rather than solely through periodic document reviews.

The DGTS should inform:

- **Strategy and investment:** Assessing alignment with target-state outcomes, architecture decisions, reuse opportunities and capability placement.

- **Architecture and design:** Applying common standards, patterns and responsibility boundaries.

- **Procurement:** Incorporating interoperability, portability, assurance and lifecycle requirements into commercial arrangements.

- **Implementation:** Validating conformance through practical testing and reusable assurance evidence.

- **Operational use:** Ensuring shared and agency capabilities maintain required service quality, security, resilience and compatibility.

- **Change and retirement:** Managing material changes, dependencies, migration and deprecation without disrupting participating services.

Governance should make use of existing agency and system assurance processes wherever possible.

The aim is to identify material architecture issues early, support consistent decisions and reduce repeated assurance effort.

The conformance approach in Section 21 provides the evidence needed to demonstrate alignment. Architecture governance determines how significant departures, unresolved questions and changes to the common baseline are considered and resolved.

## 26.8 Continuous improvement and architecture evolution

The DGTS is intended to remain a living architecture.

Its enduring principles and core responsibility boundaries should provide stability, while detailed profiles, patterns and implementation guidance evolve as government gains experience.

Architecture stewardship should therefore establish a regular process for:

- Reviewing feedback from agencies and delivery partners.

- Assessing evidence from thin slices and operational implementations.

- Resolving or refining Open and Proposed architecture positions.

- Reviewing significant decisions, exceptions and recurring implementation issues.

- Updating the standards and patterns backlog.

- Maintaining compatibility and lifecycle arrangements for published assets.

- Aligning the rolling roadmap with investment and delivery priorities.

- Publishing updated architecture releases and communicating material changes.

The next planned architecture release provides an opportunity to incorporate agency feedback on the December 2026 baseline and progress priority areas requiring further definition.

Subsequent releases should increasingly provide reusable, testable implementation assets rather than expanding the logical architecture indefinitely.

The objective is to maintain a coherent and authoritative architecture that agencies can rely on, while ensuring it continues to improve through evidence, collaboration and practical delivery.
