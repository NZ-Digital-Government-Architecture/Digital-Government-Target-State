# 8. Federated responsibilities and capability placement

## 8.1 Allocation of responsibilities

The following matrix describes complementary logical responsibilities, not a requirement for a separate organisation or platform to perform each role. An organisation may perform more than one role, but the authority and obligations associated with each remain distinct. Providers exercise authority only within their assigned role and applicable legislation, delegation or contractual arrangements.

| **Concern** | **Accountable agency or provider** | **Channel or coordinator** | **DPI or shared capability operator** | **System governance** |
| :--- | :--- | :--- | :--- | :--- |
| Domain rules | Owns, interprets, approves, versions, publishes and assures the rules. | Uses published representations to guide or explain interactions. | May distribute or execute agreed representations without becoming the rule owner. | Defines metadata, publication, versioning and assurance expectations. |
| Formal decisions | Makes and records the decision and provides reasons, review and redress. | Presents requests and outcomes but does not substitute its own determination. | Supports trust, evidence and interaction without becoming the domain decision-maker. | Assures conformance and accountability arrangements. |
| Service fulfilment | Performs, commissions or oversees the authorised service operation. | Supports submission, hand-off and follow-through within its assigned role. | Provides reusable rails such as messaging or payments without assuming ownership of the service outcome. | Defines common operational and assurance expectations. |
| Operational records | Maintains authoritative evidence, transactions, decisions and case histories. | Retains only justified channel or coordination state. | Retains only information required for its defined system role. | Defines placement, retention and exception requirements. |
| Cross-service status | Supplies authoritative status and events for its service. | Composes and presents customer progress where assigned. | Provides event, correlation and status mechanisms. | Governs common semantics and service-level expectations. |
| Trust and authority | Enforces permitted access and action at its service boundary. | Establishes and presents the authority needed for its role. | Provides reusable identity, credential, delegation, verification and policy-support mechanisms. | Defines participation, trust and assurance profiles. |
| Support and recovery | Resolves failures within its service and maintains review and redress. | Provides customer-facing support and coordinates escalation where assigned. | Resolves failures in the shared capability and supports cross-service diagnosis. | Ensures end-to-end ownership, escalation and incident expectations are explicit. |


This allocation reflects workshop findings that agencies remain authoritative for data, rules and decisions, while shared architecture provides trust, discovery, policy, semantic, audit, event and conformance mechanisms.

## 8.2 Federation creates reciprocal obligations

Federation depends on reciprocal obligations. The wider government system must:

- Establish common standards, contracts and participation requirements.

- Provide reusable trust, discovery, interoperability and assurance mechanisms.

- Support organisations with different levels of capability and maturity.

- Maintain transparent governance, stewardship and exception arrangement.

Participating agencies and providers must:

- Identify accountable owners for their authoritative capabilities.

- Make selected services and information discoverable through governed interfaces.

- Meet applicable trust, semantic, service and operational requirements.

- Provide dependable service behaviour, status and support.

- Demonstrate conformance and manage justified exceptions.

A federated mechanism combines common rules and contracts with independently operated implementations.

The shared architecture defines what participants must be able to rely upon. Each participant remains accountable for fulfilling its assigned responsibilities. The objective is consistent participation, not uniform implementation.

Section 11 defines agency participation requirements, while Section 14 explains the service contracts that make federation operational.

## 8.3 Capability placement

A capability should not be placed centrally merely because several agencies need something similar. Nor should an agency-specific implementation be assumed merely because an agency currently operates it.

For each material capability, assess the following:

| **Decision factor** | **Key question** | **Illustrative example and placement implication** |
| :--- | :--- | :--- |
| Authority | Who is legally and operationally accountable for the outcome? | **Birth registration.** A joined-up new-parent service could help submit a registration and show progress, but the registrar remains responsible for registering the birth and correcting the authoritative record. Keep the decision and record with the registrar; make submission and status available through governed interfaces. |
| System purpose | Does the capability enable trusted interaction across organisational boundaries, or is it mainly an internal business capability? | **Verifying a business representative vs allocating a licence application.** A council and a central agency may both need to establish whether someone can act for a business. How each assigns an application to its own staff is an internal matter. Make representation evidence interoperable; leave internal work allocation to each organisation. |
| Commonality | Is the requirement materially consistent across participants? | **Collecting public-service fees.** Passport and council permit services could reuse payment collection and receipts even though their fees, exemptions and refund decisions differ. Share the collection mechanism where requirements align; keep charging rules and refund authority with each service owner. |
| Interoperability and network effects | Does value depend on common participation, trust or exchange across the ecosystem? | **Reusable proof of business registration.** A business gets more value from a proof as more licensing and permit authorities can verify and accept it for relevant purposes. Agree how to verify the issuer, provenance and currency of the proof; leave each authority to decide whether it is sufficient for the transaction. |
| Economics | Would shared provision materially reduce whole-of-system cost, duplication or scarce capability requirements? | **A shared permit intake service for smaller councils.** Several councils could pool the cost of accessible forms, submission receipts and technical support without pooling permit decisions. Compare a sector-shared service with separate renewals, including integration, migration, ongoing support and whether legacy costs can actually be retired. |
| Risk concentration | Would common provision create unacceptable privacy, security, sovereignty, resilience or vendor-concentration risk? | **A single sign-in dependency for essential public services.** If benefit applications, licence renewals and other services all depend on one sign-in path, an outage could block unrelated services at once. Use common trust arrangements, but test whether critical services can continue through approved alternative or assisted routes without weakening assurance. |
| Adoptability | Can organisations with different levels of maturity participate through adapters, profiles or managed services? | **A council joining a ‘start a business’ journey.** One council could expose permit status directly from its system; another could use a managed adapter or staff portal. Require the same externally visible status meanings, timeliness and escalation behaviour—not the same back-office platform. |
| Stewardship | Is there an enduring owner, funding model, support function and lifecycle? | **A cross-government service directory.** If agency and assisted channels rely on it to route people to the right service, stale entries become a service failure. Fund a named operator to support publishers and manage outages and schema changes; keep each agency accountable for the accuracy and currency of its entries. |
| Differentiation | Does domain-specific variation create legitimate statutory, operational or customer value? | **Local permits for trading in public places.** Councils can share application and status conventions while retaining legitimate local differences in permitted locations, conditions and evidence. Standardise how applicants discover and meet the requirements, not the substantive rules each council applies. |
| Exit and reversibility | Can the capability, provider or operating model be replaced without unacceptable disruption or lock-in? | **Replacing a shared permit intake supplier.** A supplier change should not force applicants to resubmit evidence or leave councils unable to support pending applications. Test whether another operator can take over under the same interface contracts, with open submissions, receipts and required audit records preserved and reconciled. |


## 8.4 Placement options

Capability placement should be selected from a spectrum rather than a central-versus-agency binary.

| **Placement** | **Placement** | **Appropriate where** |
| --- | --- | --- |
| Agency-specific | Authority, specialist context or legitimate differentiation dominates, and system interoperability can be achieved through common contracts. | Authority, specialist context or legitimate differentiation dominates, and system interoperability can be achieved through common contracts. |
| Sector or cluster shared | Several related organisations share domain needs, suppliers, operating processes or support capabilities. | Several related organisations share domain needs, suppliers, operating processes or support capabilities. |
| Federated common capability | Common behaviour and trust are required, but execution remains distributed across conforming participants. | Common behaviour and trust are required, but execution remains distributed across conforming participants. |
| Managed shared service | A common operator can provide technology, people, processes, support and assurance more efficiently than repeated agency implementation. | A common operator can provide technology, people, processes, support and assurance more efficiently than repeated agency implementation. |
| National common capability | Network effects, consistent trust, interoperability or economies of scale create a strong case for one enduring system capability. | Network effects, consistent trust, interoperability or economies of scale create a strong case for one enduring system capability. |
| Accredited market provision | Multiple providers can meet a governed profile while preserving choice, resilience and innovation. | Multiple providers can meet a governed profile while preserving choice, resilience and innovation. |
| Hybrid | Responsibility, operation or data placement must be divided between common and domain-specific components. | Responsibility, operation or data placement must be divided between common and domain-specific components. |


## 8.5 Decision rule

Apply the decision rule established in Section 3.4 using the capability-placement factors and options described above.

Each material placement decision should identify the accountable authority, required common behaviours, preferred operating model, whole-of-system benefits, concentration risks, stewardship arrangements and transition implications.

The selected option and its supporting evidence should be recorded through the architecture governance process.

> **DIRECTION**: Capability placement follows authority, system purpose and demonstrable public value. Shared provision is used where it materially improves interoperability, reuse, resilience, participation or whole-of-system economics, and where concentration and operating risks can be acceptably managed.


These responsibility and placement principles determine which capabilities remain within accountable domains and which warrant common or shared provision. Digital Public Infrastructure provides the foundational capabilities needed for trusted interaction across the wider ecosystem.
