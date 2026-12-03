## 2 Architectural context and principles

The agency-to-DPI architecture seam defines the place where agency-controlled operational environments will join the shared digital capabilities used to deliver joined-up services to support customer journeys.

![Agency to DPI Seam.  READ and ACT split](images/agency-to-dpi-seam-read-and-act-split.png)

At the agency layer, agencies retain control of their operational systems / systems of record, agency customer channels, business services and data. The architecture introduces an explicit agency edge that provides a controlled and standardised way for capabilities outside the agency to interact with those systems.

Two fundamentally different forms of interaction cross this seam:

- **READ / QUERY** provides trusted access to agency-held information. Depending on the nature of the information and use case, this could be exposed through patterns such as REST or GraphQL APIs, data-sharing interfaces such as OpenSharing, events, or agent-oriented protocols.
- **ACT / TRANSACT** enables a customer journey or authorised digital service to request that an agency perform an action. These interactions have a different level of complexity because they can cause a business transaction or state change within an agency service, rather than simply retrieving information.  This complexity is documented further below.

A **Digital Trust Gateway** sits at the boundary, providing the trust and control point through which these cross-boundary interactions occur. Behind the boundary, the architecture separates the **Data Edge**, concerned with access to agency information, from **Agency Edge Business Services**, which expose business operations that ultimately interact with agency systems of record.

Above the seam, **Customer Journey Orchestration** uses these agency capabilities to build journeys that can span multiple agencies. The orchestration layer can therefore read information from agencies and request actions from agencies, while responsibility for executing agency business functions remains within the agency environment.

### 2.1 Why this seam matters

The view highlights that this is a load-bearing architectural seam for the DGTS.  “Load bearing” since it is a foundation for fully realising other goals and objectives of the target state.  And “seam” as it where to significant parts of the target state architecture will join.

Agencies have different technologies, data models, business processes and levels of interface maturity.  A joined-up customer experience cannot realistically require all agencies to adopt identical internal systems.  Instead, the seam needs to provide sufficient consistency at the boundary while allowing diversity behind it.

It also exposes an important question of customer-journey ownership.  Shared AoG channels and agency channels may require access to the same underlying agency capabilities.  The architecture therefore must avoid recreating the same service separately for every channel, particularly where commercial platforms combine portals, workflows, case management, data models and business processes into a single implementation.

The desired direction is therefore:

> **One agency service, exposed through a consistent trusted boundary, capable of supporting multiple customer channels and cross-agency journeys.**

### 2.2 Central architectural proposition

The central architectural proposition behind this view is:

> **Standardise the seam, not the agency.  Agencies retain responsibility for their systems, data and business services, while the DGTS establishes common interaction and trust patterns that allow those capabilities to participate safely and consistently in joined-up customer journeys.**

The distinction at the centre of the diagram is important:

> **READ and ACT are not simply two API operations.  They represent different classes of integration.  READ makes trusted agency information available; ACT delegates execution of an agency business capability.  ACT therefore creates a more significant architectural boundary and requires stronger consideration of authority, trust, transaction state and agency responsibility.**

This framing also relates to the broader **INFORMATION / EVENTS / ACTIONS** distinction.  It effectively zooms into the agency boundary and shows what those distinctions mean at the seam.  The remainder of this paper explores READ / QUERY and ACT / TRANSACT through the complementary lenses of INFORMATION, EVENTS and ACTIONS—showing how trusted access to what agencies know (INFORMATION), notification of what has happened (EVENTS) and authorised invocation of what agencies can do (ACT) together enable joined-up customer journeys.

### 2.3 Channel independence as an architectural principle

**Separate service capability from channel implementation.**  
Agency services should, over time, expose reusable business capabilities that can be invoked consistently from agency channels, AoG channels and authorised digital intermediaries.  The DGTS should avoid requiring separate implementations of the same service for each channel.

**Separating service capability from channel cannot be achieved solely at the integration layer.**  Existing commercial off-the-shelf (COTS) products and agency implementations may embed customer journey, workflow, identity, validation and business logic within channel-specific solutions.  Supporting multiple entry points may therefore require configuration, adapters, architectural refactoring or changes to the underlying implementation.

In short, the solution that **"we'll solve this with the API gateway"** is false.

> **The DPI/agency seam isn't primarily a protocol problem.  It is a service-architecture and ownership problem that happens to manifest at an integration boundary.**

