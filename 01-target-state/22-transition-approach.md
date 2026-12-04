# 22. Transition approach

## 22.1 From architecture direction to delivery

The DGTS will be realised through coordinated changes to shared infrastructure, agency services, investment decisions and operating practices.

Delivery must achieve two outcomes together: improve services for customers and establish reusable capabilities that make subsequent government-wide delivery easier, faster and less costly.

The transition will follow five complementary steps:

**1. Confirm the architecture direction**

Validate the principal responsibilities, boundaries and decisions through cross-agency review. Identify unresolved questions requiring further evidence or formal decision.

**2. Select priority customer outcomes**

Identify bounded, high-value service opportunities that test important architecture assumptions and have committed agency participants.

**3. Agree viable delivery increments**

Determine the smallest meaningful service improvement that can be funded, delivered and sustained. Confirm participating organisations, required capabilities, dependencies, ownership and operating arrangements.

**4. Deliver, validate and standardise**

Implement practical thin slices, test customer and operational outcomes, and convert proven approaches into reusable service contracts, standards, reference patterns and conformance tests.

**5. Scale, rationalise and improve**

Extend successful capabilities across additional services and agencies, progressively retire unnecessary duplication and refine the architecture using implementation evidence.

These steps are iterative rather than strictly sequential. Shared capabilities and agency participation must develop together, with investment and delivery decisions reflecting the readiness of the complete service ecosystem.

The priority is not to build a comprehensive central platform before agencies can participate. It is to demonstrate useful joined-up services while progressively establishing the reusable foundations required for wider adoption.

> **DIRECTION**: The DGTS will be implemented progressively through coordinated investment, reusable architecture capabilities and practical cross-agency delivery. Transition should prioritise measurable outcomes, manage dependencies and enable existing agency systems to participate without requiring wholesale replacement.


## 22.2 An iterative, evidence-led delivery approach

The architecture establishes the direction government is working towards, but not every implementation decision has been resolved.

The GEAG architecture workshops demonstrated that many important design questions are best answered through practical service scenarios rather than abstract architecture discussion. These include how trust and authority operate across agencies, how information can be accessed with minimum disclosure, and how complex services can be coordinated without unnecessarily centralising operational information.

The transition should therefore follow an iterative approach:

| **Stage** | **Purpose** | **Expected outcome** |
| :--- | :--- | :--- |
| **1. Select** | Identify a valuable customer outcome and the architecture questions that must be resolved. | A bounded use case with clear objectives, participants and success criteria. |
| **2. Design** | Apply DGTS principles and patterns, identify dependencies and define the minimum capabilities required. | A proposed solution architecture and explicit assumptions to validate. |
| **3. Prove** | Implement a practical end-to-end thin slice involving relevant agencies and capabilities. | Evidence of technical, operational, policy and customer feasibility. |
| **4. Standardise** | Convert successful approaches into reusable contracts, profiles, patterns and implementation assets. | A repeatable architecture capability that other participants can adopt. |
| **5. Scale and improve** | Extend adoption across additional services and agencies, refining the architecture through operational evidence. | Wider reuse, measurable benefits and progressively reduced duplication. |


This approach avoids two common risks: investing heavily in shared infrastructure before its practical value is demonstrated, and delivering isolated pilots that do not create reusable system capabilities.

The objective is not simply to prove that an individual service can work. It is to establish how the same architectural approach can be reused across government.

## 22.3 Transitioning existing agency capabilities

Agencies will enter the transition from different starting points. Some already operate modern, interoperable services, while others depend on legacy applications, specialised platforms, manual processes or constrained integration environments.

The DGTS does not require these environments to be replaced before an agency can participate.

Instead, agencies should progressively establish stable, governed boundaries around selected authoritative capabilities. This may involve:

- Publishing authoritative service information, eligibility requirements and relevant rules.

- Exposing existing information or business capabilities through governed interfaces.

- Introducing service façades, adapters or managed integration services around legacy systems.

- Adopting common trust, semantic, evidence and event contracts.

- Enabling dependable service status, exception handling and operational support.

- Modernising or replacing underlying systems when justified by investment, risk and lifecycle considerations.

The appropriate transition mechanism will depend on the agency's mandate, service requirements, existing investments and operational constraints.

For example, an agency may initially expose an authoritative eligibility service through an adapter around its existing application. The same interface could subsequently be retained when the underlying application is modernised or replaced.

This approach enables progressive interoperability without creating unnecessary dependency on immediate system replacement.

Transition components must nevertheless be treated as managed architecture assets. They require clear ownership, security, support, performance expectations and an eventual modernisation or retirement pathway.

## 22.4 Coordinating shared and agency delivery

The DGTS depends on complementary changes occurring across the government ecosystem.

Shared infrastructure alone cannot deliver joined-up services. Agencies must also make selected authoritative capabilities available, adopt relevant standards and participate in the operating arrangements needed for cross-organisational delivery.

Similarly, agencies cannot be expected to independently establish every common trust, interoperability or assurance capability required by the target state.

Transition planning must therefore coordinate three interdependent areas:

| **Area** | **Primary transition responsibility** |
| :--- | :--- |
| **Shared system capabilities** | Establish and sustain reusable DPI, standards, trust mechanisms, interoperability services, reference implementations and conformance support. |
| **Agency and provider participation** | Make priority authoritative services discoverable and accessible through governed interfaces, with appropriate operational ownership and assurance. |
| **Cross-government coordination** | Align priorities, investments, dependencies, adoption support and benefits across participating organisations. |


Successful delivery requires explicit agreement on:

- The customer outcomes and services being prioritised.

- Which organisations will contribute capabilities, people and delivery capacity.

- The shared capabilities and standards on which agency implementations depend.

- Funding and operational ownership across organisational boundaries.

- The sequencing of agency changes and common infrastructure.

- The governance arrangements for resolving dependencies, risks and competing priorities.

These arrangements should be established for each priority implementation rather than assuming that participation will emerge automatically once shared technology becomes available.

## 22.5 Managing adoption and organisational change

The transition is not solely a technology change.

Agencies will progressively need to change how they plan investments, design services, publish authoritative information, manage interoperability and collaborate with other organisations.

This requires both technical enablement and deliberate organisational adoption.

The transition approach should therefore include:

- **Agency engagement and co-design:** Involve participating agencies and providers in shaping practical implementation requirements.

- **Capability development:** Provide reusable guidance, reference implementations, tools and specialist support to reduce the cost of participation.

- **Operating model alignment:** Establish clear responsibilities for shared capabilities, authoritative services, support, assurance and cross-agency coordination.

- **Investment alignment:** Incorporate DGTS requirements into agency strategies, investment plans, procurement and modernisation programmes.

- **Change and adoption support:** Help organisations adopt new practices, responsibilities and ways of working, including the behavioural changes needed for sustained cross-agency collaboration.

- **Benefits measurement:** Demonstrate improvements in customer outcomes, service performance, reuse and whole-of-system cost.

The required change will vary across agencies. Some may need relatively modest interface and standards changes, while others may require significant changes to processes, workforce capability, governance or technology.

A successful transition requires agencies to become active participants in a shared digital ecosystem, not simply consumers of centrally delivered technology.

## 22.6 Scaling, rationalisation and retirement

The DGTS seeks both improved customer services and a smaller, more sustainable government digital footprint.

These outcomes must be pursued together.

Introducing new shared capabilities without addressing duplicated legacy services and platforms could increase overall system complexity and cost.

Rationalisation should therefore be incorporated into transition planning from the outset.

For each material capability, investment and transition decisions should consider:

- Whether an existing government, sector or agency capability can be reused.

- Whether shared provision creates demonstrable whole-of-system value.

- Which existing capabilities, interfaces or contracts could eventually be consolidated or retired.

- The cost and complexity of migration and organisational change.

- The security, resilience, sovereignty and concentration risks of consolidation.

- Whether the replacement capability has sufficient operational maturity and support.

Existing capabilities should only be retired when replacement arrangements are demonstrably fit for purpose, affected participants can transition safely, and relevant information, records and service continuity are preserved.

Rationalisation may occur through common national capabilities, sector or cluster platforms, managed shared services, federated standards or other justified operating models.

The architecture does not assume that all rationalisation requires centralisation.

## 22.7 Transition priorities and measures

Transition progress should be assessed through both implementation milestones and realised outcomes.

Measures should include:

| **Measure** | **Illustrative examples** |
| :--- | :--- |
| **Customer outcomes** | Reduced customer effort, fewer repeated evidence requests, improved journey completion and continuity. |
| **Interoperability** | Conforming agency services, successful cross-agency interactions, reusable contracts and reduced bespoke integration. |
| **Agency adoption** | Participating agencies and services, onboarding effort, adoption of common profiles and implementation assets. |
| **Operational performance** | Service reliability, event delivery, exception resolution, recovery and end-to-end support. |
| **System efficiency** | Reused capabilities, avoided duplication, reduced integration costs and retired systems or platforms. |
| **Trust and inclusion** | Customer trust, accessibility, privacy and security outcomes, and successful assisted or alternative pathways. |


Baselines and targets should be established for each priority implementation before delivery begins.

Progress should also be assessed against the architecture's intended direction, including whether implementations preserve agency accountability, minimise unnecessary information duplication and establish reusable capabilities.

The following section identifies candidate thin slices through which the transition approach can be tested and progressively scaled.
