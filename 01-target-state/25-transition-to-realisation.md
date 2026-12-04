# 25. Transition to realisation and delivery

## 25.1 From architecture to viable services

Moving from the DGTS architecture to delivery requires three complementary considerations: customer desirability, architectural feasibility and delivery viability.

The architecture establishes how government capabilities should work together. Realisation planning determines which customer outcomes to prioritise, which capabilities are needed and how implementation can be funded, delivered and sustained.

The transition begins by confirming the architecture direction through cross-agency review. This establishes the responsibilities, boundaries and decisions that should guide subsequent investment and delivery planning, while identifying questions requiring further validation.

Architecture, investment and delivery teams can then identify the first viable service increments, drawing on the priority thin slices and reusable architecture assets described earlier.

Each increment should demonstrate meaningful customer or operational value, validate consequential architecture assumptions and establish reusable capabilities that support wider adoption.

The objective is not simply to deliver individual services, but to progressively establish a repeatable approach to joined-up government delivery. Funding, delivery ownership, sequencing and operating commitments remain subject to the appropriate investment and governance decisions.

This work builds on the agency transition approach in Section 22, the priority thin slices in Section 23 and the reusable architecture assets in Section 24.

> **DIRECTION**: Confirm the architecture direction through review before planning realisation. Use customer, architecture and operational evidence to decide what to fund, deliver and scale.


The architecture review confirms the direction for delivery planning, but it does not approve funding or commit teams to a build.

![Architecture diagram](./images/dgts-section-25-image-01.png)

## 25.2 Confirming direction through architecture review

Architects from across agencies and the Government Enterprise Architecture Group (GEAG) will review the target-state architecture to sense-check its overall direction. The review aims to test whether the principles, decisions and responsibility boundaries are coherent and can be applied across agencies with different mandates, capabilities and operating contexts.

Record the outcome of the review for the architecture, investment and delivery teams: which architecture positions are confirmed, which need clarification or revision, and which decisions remain open. For each unresolved decision, record who will take it forward and what evidence is needed. “Accepted” and “Direction” positions guide subsequent planning. “Proposed” and “Open” positions should not be treated as settled implementation choices.

The purpose of the review is to confirm the architecture direction, not to assess readiness for delivery or approve a build. Where reviewers identify challenges that could affect delivery or the viability of a service or shared capability, these findings will be captured and passed on to the architecture, investment and delivery teams for consideration in subsequent delivery planning.

## 25.3 Agreeing what to fund and build

After the review, architecture, investment and delivery teams should agree the first viable service increment. The smallest end-to-end change that can produce a meaningful customer outcome and be operated reliably. This is a funding and delivery decision, not just a technical demonstration.

Define the customers and service scope, the participating organisations and their responsibilities, and the capabilities needed to support the journey. Identify what can be reused, what must be built or changed, and who will fund, operate and support each capability, including any DPI dependencies.

Sequence the work around the dependencies of the whole service, not the readiness of any one platform. The following checks should inform the delivery and investment decision.

| **Architecture dependency** | **Why it matters** | **Implication for sequencing** |
| :--- | :--- | :--- |
| **Authoritative service information** | Channels and AI assistants require trustworthy descriptions of services, rules and evidence requirements. | Prioritise authoritative publishing, discovery and provenance before more advanced service composition. |
| **Trust and authority** | Protected interactions require reliable identity, relationship, purpose, authorisation and assurance mechanisms. | Establish reusable trust profiles alongside credential and information-access implementations. |
| **Governed agency service boundaries** | Joined-up services depend on agencies exposing authoritative capabilities through dependable interfaces. | Develop agency participation and service-interaction profiles alongside shared DPI capabilities. |
| **Information and semantic interoperability** | Information exchanged between organisations must retain its authoritative meaning and context. | Develop relevant semantic definitions and mappings as part of each priority implementation. |
| **Events and operational interoperability** | Long-running services require status, acknowledgements, recovery and exception handling. | Establish operational contracts before scaling complex cross-agency coordination. |
| **Agency adoption and delivery capacity** | Shared capabilities create value only when agencies can participate and sustain their responsibilities. | Coordinate agency investment, specialist capability, resources and delivery commitments. |
| **Architecture assurance and stewardship** | Common standards must remain consistent as different organisations implement and evolve them. | Establish decision, conformance, change and exception arrangements from the outset. |


Record the proposed scope, funding and ownership, unresolved dependencies, outcome measures and the evidence needed for the next decision. Where a dependency or operating commitment is not yet credible, narrow the scope or commission further validation before committing to delivery.

## 25.4 Delivering, testing and scaling

Deliver in increments. Use thin slices to test the riskiest assumptions and turn proven interfaces, mappings and operational practices into reusable profiles, reference implementations and conformance tests. Shared foundations and agency enablement should be progressed alongside customer-facing improvements to keep the work grounded.  Neither needs to be complete across government before the first service can deliver value.

Before expanding to more services, agencies or channels, check that:

- The service improves a defined customer outcome against a baseline, including for people who use assisted or alternative pathways.

- More than one approved participant can reuse the governed interfaces and contracts without extensive redesign, where reuse is part of the case for investment.

- Participants have tested conformance, failure and recovery and agreed who handles support, escalation and exceptions.

- The service and its shared dependencies have sustainable ownership, funding and lifecycle support, and there is evidence that wider adoption would reduce effort, duplication or cost.

Use that evidence to decide whether to scale, pivot, adapt or stop. Retire duplicated capabilities or integrations only when a credible replacement is in use and transition risks are managed.

## 25.5 Feeding delivery evidence back into the architecture

Use evidence from delivery and live operation to refine the architecture and investment priorities. Keep the target direction stable while adapting delivery scope and sequencing as policy, technology, agency readiness and customer needs change.

At each review, participants should:

- Compare results with customer, service and system measures.

- Capture lessons from thin slices, live operation and agency onboarding.

- Update dependencies and identify decisions that need to be resolved before further investment.

- Feed proven patterns, conformance tests and adoption guidance into the backlog in Section 24.

- Review opportunities to reuse shared capabilities or retire duplication.

- Communicate any changes to participating agencies and delivery partners.

Use the governance arrangements in Section 26 to manage material changes to architecture direction and to record decisions, exceptions and their rationale.

Keep realisation plans aligned with wider government digital investment and delivery priorities.

The figure below shows how work on joined-up services moves from understanding what customers need and testing what is feasible to deciding what can be funded, delivered and sustained. The architecture review confirms the direction for delivery planning, but it does not itself approve funding or commit teams to a build.

![Architecture diagram](./images/dgts-section-25-image-02.png)

Figure 10 - From architecture review to delivery: a summary of Section 25
