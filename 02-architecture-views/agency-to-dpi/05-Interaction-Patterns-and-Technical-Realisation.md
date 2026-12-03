## 5 Interaction patterns and technical realisation

The logical architecture described above can be realized by alternative technical mechanisms and implementations.  There is a significant architecture decision in this, however.  What transport layer protocols should be exposed from agencies into the DPI and how should each of the mechanisms be realized?  This question will have an impact on the cost, viability and ability/feasibility to deliver integrations across government.  Exposing a common protocol and mechanisms is likely to have more chance of achieving the goal of being cost effective and providing a viable and feasible solution through creation of a reusable Digital Trust Gateway.  The goal is to minimise implementation variation, keep it out of the centre and push it as far out to the edge as possible.

![Implementation details pushed to edge](images/implementation-details-pushed-to-edge.png)

In principle:

> **The target state favours HTTPS as the common cross-agency transport where the interaction pattern and protocol support it, while retaining specialised protocols where their semantics or performance characteristics justify them.**

This has major practical advantages for the architecture.  The use of mTLS/OAuth workload identity, gateway policy enforcement, observability, correlation IDs, rate controls, common ingress/egress security and potentially AuthZEN PEP integration can all sit around a relatively consistent network boundary, while agencies remain free to use MQ, Kafka, databases, SaaS platforms or legacy systems internally.

### 5.1 Request–response APIs

REST and GraphQL APIs fit naturally with an HTTPS based model.

![Request-response API](images/request-response-api.png)

API Management products such as Azure APIM, Amazon API Gateway, Kong, Apigee, Tyk, etc. act as the policy enforcement point (PEP).  Each gateway product will require a plugin that can map the required access control information from the incoming request into an AuthZEN envelope, call the policy decision point (PDP) and act accordingly to process the PDP response.

For example, in Azure API Management (APIM), the plugin could take the form of an APIM policy or a reusable policy fragment.  The policy can act as the PEP within the APIM gateway by constructing an AuthZEN request, calling the PDP with `send-request`, terminating denied requests, forwarding permitted requests to the backend, and applying response-minimisation obligations in the outbound pipeline.

If MSD called an IRD-style API to request information required for an accommodation-support assessment, the API request payload could look like:

```http
GET /customers/123456/income
Authorization: Bearer <access-token>
Purpose-Authority-Context: <signed-context-or-protected-reference>
X-Correlation-Id: 01JBC7J2...
```

This uses the common HTTPS binding defined in section 4.3.3.  The protected context contains or references purpose assess-accommodation-support, case AS-2026-98765 and capacity agency-service, together with the customer, client, applicable authority and supporting evidence.  Separate X-Purpose, X-Case-Id and X-Acting-Capacity headers are not part of the preferred external binding.  If a legacy adapter accepts such inputs, it must verify them through trusted context assembly; they are not independent proof of authority.  Conflicting copies must be rejected rather than silently overriding the verified context.

And the backend agency service ultimately receiving this request could return:

```json
{
  "customerId": "123456",
  "annualIncome": 43725,
  "incomeBand": "40000-50000",
  "employerName": "Example Limited",
  "employerIRDNumber": "123-456-789",
  "bankAccount": "12-3456-0789123-00",
  "lastAssessmentDate": "2026-10-31",
  "taxReturns": [
    {
      "year": 2025,
      "income": 41975
    }
  ]
}
```

For the stated purpose, the PDP might determine that the caller can only receive:

```json
{
  "annualIncome": 43725,
  "lastAssessmentDate": "2026-10-31"
}
```

The employer, bank account and tax-return history are not required for accommodation-support assessment.

The Azure APIM policy would validate the access token and protected context, bind them to the route, method, customer and relevant parameters, and translate the verified request into the AuthZEN subject, resource, action and context structure using the mapping in section 4.4.1.  The following is illustrative: authority and evidence placeholders must be replaced by verified, resolvable references, not inferred from the requested purpose.

```json
{
  "subject": {
    "type": "service",
    "id": "msd-accommodation-support-service"
  },
  "resource": {
    "type": "customer-income-record",
    "id": "123456",
    "properties": {
      "customer_id": "123456",
      "dataProvider": "IRD",
      "classification": "personal"
    }
  },
  "action": {
    "name": "read"
  },
  "context": {
    "capacity": "agency-service",
    "client": {
      "id": "msd-accommodation-support-service",
      "organisation_id": "MSD"
    },
    "authority": { "reference": "<verified-authority-reference>" },
    "evidence": [{ "reference": "<verified-evidence-reference>" }],
    "purpose_id": "assess-accommodation-support",
    "case": { "id": "AS-2026-98765" },
    "correlationId": "01JBC7J2...",
    "requestedOperation": "GET /customers/{customerId}/income"
  }
}
```

And the PDP response could return the following.  Fields within response context, including policy_version and obligations, use proposed DGTS profile conventions rather than a standardised DGTS vocabulary supplied by AuthZEN:

```json
{
  "decision": true,
  "context": {
    "decisionId": "azn-019ac54d",
    "policyId": "income-access-v7",
    "policy_version": "7.2",
    "validUntil": "2026-11-06T00:15:00Z",
    "obligations": {
      "response": {
        "allowedFields": [
          "annualIncome",
          "lastAssessmentDate"
        ],
        "maximumClassification": "personal",
        "cache": false
      },
      "evidence": {
        "recordDisclosure": true
      }
    }
  }
}
```

The example illustrates the shared data-minimisation model in section 4.10.  Its controls may be enforced in the gateway or through reusable minimisation components, while authoritative agency calculations remain governed business capabilities.

### 5.2 Asynchronous messaging

Message queueing (MQ) supports asynchronous messaging by allowing systems to exchange information through queues rather than communicate directly at the same time.  The sender places a message on a queue, and the receiver retrieves and processes it when ready.  This decouples the sender and receiver so that neither needs the other to be available when sending or receiving a message.  Across the agency-to-DPI seam, this pattern would support reliable information exchange between agency systems that operate independently.

The Advanced Message Queuing Protocol (AMQP 1.0) is arguably the most important open, implementation-independent standard for reliable enterprise message-oriented middleware.  It is designed as an open Internet protocol for business messaging (published as an OASIS standard and ISO/IEC 19464).  AMQP is a binary wire protocol and is not transported over HTTPS.  This has implications for how an asynchronous messaging pattern would be realised with all the guarantees that message queueing products provide but with the gaol of common cost-effective delivery and operation.  The use of this protocol does not fit naturally with a model that favours HTTPS as a common cross-agency protocol supporting use of reusable PEP, PDP and AuthZEN components.

The following table summarises major AMQP-capable messaging products and relevant open-source brokers.  It is an indicative comparison, not an exhaustive market survey.  It is intended to give a view of MQ technology that may be used within agencies today.

Note: There are two versions of AMQP.  AMQP 0-9-1 defines an exchange-and-queue broker model, whereas AMQP 1.0 standardises message transfer without prescribing broker topology; the two are distinct, wire-incompatible protocols.

| Vendor / product | Deployment model | AMQP support | Messaging role and qualifications |
| --- | --- | --- | --- |
| [Microsoft Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-overview) | Managed Azure cloud service. | AMQP 1.0; also supports AMQP over WebSockets. | Enterprise queues and publish/subscribe topics with subscriptions.  Supports dead-lettering and duplicate detection; features vary by service tier.  WebSocket transport is not a REST/HTTPS messaging API. |
| [MuleSoft AMQP Connector](https://docs.mulesoft.com/amqp-connector/latest/) | Connector running within a Mule application, connecting to an external AMQP-compatible broker; not a broker itself. | AMQP 0-9-1 (documented as 0.9.1) through AMQP Connector 1.9; not AMQP 1.0. | Publishes and consumes messages through a compatible broker.  Supports request–reply, acknowledgements, transaction management, exchange and queue declarations, and TLS/SSL connectivity.  Distinct from MuleSoft’s managed Anypoint MQ service. |
| [IBM MQ](https://www.ibm.com/docs/en/ibm-mq/9.3.x?topic=applications-amqp-10-support) | Enterprise broker software for agency-managed environments. | AMQP 1.0 through configured AMQP channels; a subset of the specification. | Point-to-point and publish/subscribe messaging, including interoperability with existing MQ applications. AMQP channel capabilities differ from native MQ APIs; check limitations such as transaction and session support. |
| [RabbitMQ](https://www.rabbitmq.com/docs/amqp) | Open-source broker, with commercial support and managed hosting options. | AMQP 0-9-1 and AMQP 1.0 natively in RabbitMQ 4.x. | Queue-based messaging with exchange routing, including work queues and publish/subscribe patterns.  Older versions use an AMQP 1.0 plugin. |
| [AWS Amazon MQ for ActiveMQ](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/working-with-activemq.html) | Managed AWS broker service. | AMQP 1.0 through the ActiveMQ engine. | Managed queues and topics for existing ActiveMQ/JMS-style applications.  Supports several messaging protocols, including OpenWire, MQTT and STOMP. |
| [AWS Amazon MQ for RabbitMQ](https://docs.aws.amazon.com/amazon-mq/latest/developer-guide/working-with-rabbitmq.html) | Managed AWS broker service. | AMQP 0-9-1; AMQP 1.0 also supported on RabbitMQ 4 brokers. | Managed RabbitMQ queues and exchange-based routing.  Cannot assume every upstream plugin or feature is available in the managed service; confirm engine version and supported configuration. |
| [Red Hat AMQ Broker](https://docs.redhat.com/en/documentation/red_hat_amq_broker/7.10/html-single/getting_started_with_amq_broker/index) | Commercially supported broker software, including OpenShift deployments. | AMQP 1.0. | Artemis-based enterprise messaging with persistent queues, publish/subscribe and clustering/high-availability options. |
| [Solace Event Broker / PubSub+](https://docs.solace.com/API/AMQP/Using-AMQP.htm) | Software and managed-cloud broker options. | AMQP 1.0. | Persistent queues, publish/subscribe and request/reply, with multi-protocol integration and event-mesh capabilities. |
| [Apache Artemis](https://artemis.apache.org/components/artemis/documentation/latest/amqp.html) | Community open-source broker; formerly ActiveMQ Artemis. | AMQP 1.0. | Persistent queues, multicast/topic patterns, transactions, clustering and high availability. |

The HTTPS-first direction can support asynchronous messaging without requiring agencies to expose AMQP across the seam.  There are two practical realisation patterns:

- **Use a suitable native HTTPS messaging interface**, such as Service Bus runtime REST or Solace REST messaging.
- **Expose a common HTTPS contract through the Digital Trust Gateway**, with an agency-side adapter using the broker’s supported native protocol internally.

The second approach aligns with a principle of standardising the seam, not the agency.  Vendor-specific URLs, message properties and acknowledgement behaviour remain behind the boundary.

The message realisation flow applies the logical access model across the queued message’s lifecycle, from submission and durable storage to authorised delivery and acknowledgement.

HTTPS submission and delivery use the common context binding in section 4.3.3.  Behind the boundary, the messaging adapter preserves the protected context object or reference with the stored message, using a defined envelope or protected association keyed to that message.  Broker message properties alone must not be treated as proof of authority.  This is a storage and lifecycle binding of the same context model, allowing later validation, recipient-specific disclosure and current-authority checks without treating the submission decision as a permanent permit.

![Message realisation flow](images/message-realisation-flow.png)

It separates permission to submit a message from permission to disclose or execute it later:

1. **Prepare the message and its access context.**  The sender constructs the business payload and an integrity-protected context object or reference, using the Authorisation Context Assembly Service where appropriate.  The context binds the originating actor and client, intended recipient and operation, purpose, supporting authority, relevant customer and case, message and correlation identifiers, and expiry.  The payload and its context must remain associated throughout queueing and delivery.
2. **Authorise submission and durably accept the message.**  The ingress PEP validates the caller, context and intended destination, then asks the PDP whether submission is permitted.  If permitted, the messaging service enforces mandatory acceptance controls and stores the message durably through a broker adapter.  Acceptance is acknowledged only after the agreed durable-storage point is reached.  This means “accepted for delivery”, not “the receiving agency has completed the operation”.
3. **Retain the message until delivery is possible.**  The broker holds the message while the recipient is unavailable or processing capacity is limited.  A delivery worker obtains messages using the broker’s supported locking or acknowledgement mechanism.  The adapter translates those mechanisms into the common delivery contract.  The ongoing delivery is the responsibility of the messaging mediation service and delivery workers, not an ordinary API gateway policy.
4. **Authorise disclosure and subsequent execution.**  Before releasing the message across the boundary, the outbound PEP verifies its context, matches it to the actual recipient and asks the PDP whether current authority still permits disclosure.  Recipient-specific minimisation and other mandatory obligations are enforced before delivery.  The receiving agency validates the incoming interaction and authorises business execution where required.  Permission to submit a message does not automatically permit its later disclosure or execution.
5. **Deliver, acknowledge and settle.**  The delivery worker sends the permitted message to the recipient’s registered HTTPS endpoint.  The recipient acknowledges either completed processing, after committing the business operation, or durable acceptance into a local inbox or queue, at which point it assumes responsibility for processing and recovery.  Only then does the worker settle the source broker delivery.  For long-running operations, durable acceptance followed by a separate correlated outcome message is often the cleaner model.
6. **Recover and audit.**  Missing acknowledgements trigger controlled retries, with duplicate-safe processing to handle uncertain outcomes.  Expiry, permanent policy denial and exhausted retries lead to the agreed rejection or quarantine path rather than unauthorised delivery.  Retries remain subject to current-authority checks.  Audit records connect submission, policy decisions, disclosures, acknowledgements and business outcomes.

![Messaging over HTTPS](images/messaging-over-https-between-agencies.png)

> **HTTPS can carry the interactions that implement asynchronous messaging.  The reliability comes from durable storage and agreed acknowledgement, retry and processing semantics—not from HTTPS alone.**

![Messaging adapter in gateway](images/messaging-adapter-in-gateway.png)

### 5.3 Event publication and streaming

Events record that something has happened, such as an application status change, and allow interested consumers to respond without coupling the publishing system to each recipient.  Event streaming captures a continuous flow of these records, enabling independent consumers to process them as they arrive and, within configured retention limits, replay them later.  Commonly used technologies for these include Apache Kafka and Confluent, Azure Event Hubs and Amazon Kinesis Data Streams, with engines such as Apache Flink supporting stream processing.  Across the agency-to-DPI seam, these patterns can notify authorised services of relevant changes and keep customer journeys and trusted information views up to date.

There are several open specifications that are complementary and can provide a common way to express events and describe event streams across the agency-to-DPI seam without requiring agencies to adopt the same streaming platform/product:

- CloudEvents defines a vendor-neutral standardised representation of an event plus protocol bindings.   The CloudEvents envelope HTTP binding supports exchange over HTTPS.
- JSON Schema can define and validate JSON event payloads.
- AsyncAPI describes the channels, messages, send/receive operations, security schemes and protocol bindings that form an event or stream interface.

There are two distinct authorisation points in the context of event publication and streaming:

1. **Authorise a subscription** - permission to establish an event subscription (i.e. subscribe to receive an event).
2. **Authorise each recipient-specific disclosure** - permission to disclose each event to a subscriber/recipient.

For the first, a client will request an ongoing relationship, for example:

> “Notify this agency service when the customer’s address changes, for this purpose, under this authority, until this date”.

This subscription request taking place over HTTPS will pass through the PEP that will then use the PDP to determine if the relationship is permitted.  For example, it will confirm that “IRD is authorised to receive income threshold notifications for purpose X, under authority Y, starting from *DATE*”.  The request that is being allow through is a *subscription request* that will set up a registration within the source system that initiates events.

The subscription request uses the common HTTPS context binding in section 4.3.3.  The subscription-authorisation context is a lifecycle-specific use of the same protected context model, recording the verified recipient, purpose, authority, scope and validity association for later evaluation.  Recipient-specific HTTPS delivery carries the appropriate bound context object or protected reference using that common binding; an earlier subscription context must not be forwarded indiscriminately to other recipients or used beyond its scope.  Stored approval does not replace current-authority checks at disclosure.

An approved subscription request may record the following in a source system that initiates events:

- Recipient - the agency, client workload and registered delivery endpoint.
- Scope - customer or authorised customer population, event types and filters.
- Purpose and authority - verified references to the applicable consent, delegation or other authority.
- Validity - start, expiry and renewal requirements.
- Disclosure constraints - permitted information and any delivery, retention or onward-use obligations.
- Status - active, suspended, expired or revoked.

The subscription and the event delivery are asynchronous actions.  The architecture must ensure that any separation timewise or mechanically of the subscription from delivery of events must not break the authorisation relationship.

Each event delivery must remain bound to the recipient, purpose, authority, etc. approved for the subscription.  Although subscription and delivery happen separately, the system must preserve that connection and confirm that the authority still permits the disclosure when delivery occurs.  Only information allowed for that recipient and purpose may be released.  An option to ensure this relationship is maintained is to sign the subscription-authorisation context, store this with the source notifying system and then re-evaluate the signature during outbound delivery at the PEP/PDP.  This will provide a level of tamper-resistance of what was approved.  It does not prove that the authority still exists.  The PDP must still actively confirm this.

When an event occurs, the PEP/PDP evaluates whether the event may now be disclosed to each matching subscriber.  The steps this will take are:

1. Verify the signed subscription-authorisation context and its validity period.
2. Match the delivery to the context.  That is, check the recipient and delivery endpoint, the type of event and customer scope.  A valid signed context on the wrong event must not pass.
3. Check the purpose and authority are still valid.  Use references to consent, delegation and other authority to ensure delivery of the event is still authorised.
4. Apply any data minimisation and other obligations.

It is important that the purpose and authority of the subscription are checked on the outbound events.  Simply verifying the signature of the subscription context is not sufficient.  For example, if consent is withdrawn, an earlier signed subscription whilst cryptographically valid does not carry the authority that permits delivery.

### 5.4 Bulk and file-based exchange

Bulk and file-based exchange supports the transfer of scheduled extracts, large datasets, documents and reconciliation files between organisations and agencies.  SFTP (SSH File Transfer Protocol) is a familiar approach in government, used for cross-organisational file transfers and often relatively straightforward to establish where the necessary connectivity, credentials and operational arrangements are already in place.  It remains a viable option but uses SSH rather than the HTTPS transport.

An alternative is to place files in controlled object or blob storage, such as Azure Blob Storage or Amazon S3, and allow authorised recipients to upload or download them over HTTPS.  The file remains in a staging location until retrieved, separating its preparation from its transfer.  Access can be restricted to specific objects and operations using authenticated requests or scoped, time-limited access links.  This provides an HTTPS-based file-exchange pattern without requiring agencies to adopt the same internal storage platform.

Within the Digital Trust Gateway, a PEP/PDP interaction can authorise the recipient, purpose, authority and permitted extract before access is granted.  Data minimisation should be applied before the file is made available, with agreed controls for integrity, transfer completion, audit, retention and deletion.

Bulk and file-based exchange is the least-preferred pattern for new operational systems integration across the agency-to-DPI seam.  It is included primarily to support existing data feeds during transition.  Agencies should progressively replace these feeds with APIs, messaging, events or governed data-sharing interfaces where appropriate, retaining file-based exchange where bulk-transfer requirements justify its use.

### 5.5 Data-platform sharing

Data-platform sharing makes governed tabular datasets – exposed as tables or views -available to authorised consumers through platform capabilities rather than bespoke record APIs or scheduled file exports.  For example, in Snowflake-to-Snowflake sharing, the provider grants another Snowflake account read-only access to selected tables or views through Secure Data Sharing.  The recipient queries the shared information using its own compute resources, while the provider controls the published objects and access grants.  Within the same region, this avoids creating a separate underlying dataset for each recipient.  This pattern is suited to recurring access to larger datasets, with freshness determined by how the agency maintains the published data.

Data-platform sharing is typically used for analytical workloads, such as reporting, research and analysis across larger datasets.  It *can* also support operational information exchange through governed read models, provided data freshness, query latency, availability and purpose- and authority-bound controls meet the consuming service’s requirements.  Suitability must be assessed for the specific sharing interface, not inferred from the platform’s broader capabilities.  For time-critical record access, business transactions or reliable notification of changes, APIs, messaging or events will often be a better fit.

Snowflake-to-Snowflake sharing is proprietary with both ends being Snowflake instances.  Snowflake itself owns the interaction, and the protocol is closed to modification of the HTTP requests passed between instances.  Any purpose- and authority-bound access control will be unique to Snowflake and will require utilizing Snowflake-specific access-control mechanisms.  A decision to follow this path must consider the vendor lock-in that this would create, and the implications, risks and trade-offs for this compared against open alternatives.

Alternatives such as Delta Sharing, now evolved into OpenSharing, provide an open, cross-platform option that does not require both parties to use a given technology.  For tabular data held in a data-platform, its REST-based protocol allows compatible clients to discover shared tables and obtain authorised access to their underlying data in object storage over HTTPS.

Examples of platforms and engines that support OpenSharing or its Delta Sharing interfaces include the following:

- [**Databricks**](https://learn.microsoft.com/en-us/azure/databricks/opensharing/) — managed OpenSharing provider and recipient capabilities through Unity Catalog.
- [**Snowflake**](https://docs.snowflake.com/en/user-guide/tables-iceberg-configure-catalog-integration-delta-sharing) — consumes shared Delta tables through a Delta Sharing catalog integration; also supports the Iceberg REST access path.
- [**Microsoft Fabric**](https://learn.microsoft.com/en-us/fabric/data-factory/connector-delta-sharing-overview) — consumes shared data using the Delta Sharing connector in Dataflow Gen2; this is not evidence of provider support.
- [**Apache Spark, Trino and Apache Flink**](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open) — recipient engines using compatible connectors or the OpenSharing Iceberg REST Catalog interface.
- [**Power BI and Tableau**](https://docs.databricks.com/aws/en/opensharing/read-data-open) — analytics clients that consume shared data through connectors, rather than acting as sharing providers.

OpenSharing provides an open, cross-platform interface, but openness alone does not make data-platform sharing a straightforward fit for general purpose- and authority-bound access.  Native sharing commonly grants ongoing access to datasets, whereas the target-state model may require current, request-specific authority and minimally sufficient disclosure.  A common PDP can still be used, but enforcement must be integrated with platform policies and any direct storage-access paths.  For case-specific operational exchanges, governed APIs will often provide a simpler enforcement boundary.  Data-platform sharing remains suitable where the approved dataset, purpose, recipient and access period can be clearly bounded, likely analytical datasets more than operational.

### 5.6 Federated query and data virtualisation

Federated query allows a single query, typically expressed in SQL, to retrieve and combine information from multiple sources without first consolidating all their data into one database.  For example, a federated query engine will take SQL like the following query and will determine which parts can be pushed down to each data source.  It retrieves the intermediate results and then completes the join/distributed query itself.

```sql
SELECT a.person_id, a.status, b.entitlement
FROM agency_system_a.person a
JOIN agency_system_b.entitlements b
  ON a.person_id = b.person_id
WHERE ...
```

Data virtualisation provides a broader logical layer of views and mappings that presents distributed data through a consistent interface, often using federated query to access the underlying sources.

Exposing a federated query interface directly across the agency-to-DPI seam would be problematic because it pushes purpose- and authority-bound access-control requirements into the query engine.  The engine would need to constrain the sources, rows, columns and derived results available to each request, including enforcing data minimisation across joins and aggregations, rather than simply executing the caller’s SQL.  This will risk embedding use-case-specific disclosure policy in engine-specific controls.

An alternative is to expose defined views or data services from a data virtualisation layer behind the Digital Trust Gateway, rather than expose unrestricted query access.  The gateway’s PEP/PDP interaction can authorise the request and determine the permitted scope and disclosure obligations, while the resulting payload passes through the same reusable Data Minimisation Service described for request–response APIs before being returned to the caller.  This keeps cross-boundary disclosure controls consistent across integration patterns.  Source and query-layer controls remain necessary to constrain what may be retrieved or computed, and all external result paths must pass through the governed boundary so that minimisation cannot be bypassed.

![Data virtualisation](images/data-virtualisation-platform.png)

Federated query and data virtualisation technologies are primarily used for online analytical processing (OLAP), such as reporting, business intelligence and cross-source analysis, rather than online transaction processing (OLTP), which creates or updates operational records with transactional guarantees.  Data virtualisation can, however, also support the READ/QUERY part of the architecture.  Use cases such as a combined customer view, where freshness, latency, availability and source-system load meet service requirements.  This does not make it a replacement for transactional business services.  Across the agency-to-DPI seam, these patterns can expose governed information views while agencies retain their source systems, with purpose- and authority-bound controls applied to access and disclosure.

The following table contains some of the mature technologies currently available for federated query and data virtualisation.

| Technology / product | Type | Typical use | Positioning |
| --- | --- | --- | --- |
| **Trino** | Open-source distributed SQL engine | SQL across databases, object stores, lakehouses, Kafka, etc. | Probably the most important open technology in this space. Strong connector ecosystem and explicitly designed to query data where it resides. |
| **Starburst** | Commercial Trino platform | Enterprise-scale federated query | Essentially an enterprise product built around Trino, adding management, security, governance and performance capabilities. |
| **Dremio** | Lakehouse/query platform | Federation over lakes, Iceberg and databases | Particularly strong where Apache Arrow and Iceberg/lakehouse architecture are involved. |
| **Denodo** | Data-virtualisation platform | Governed logical views across heterogeneous enterprise sources | One of the established "full virtualization" products rather than simply a SQL query engine. Strong emphasis on reusable views and governance. |
| **Amazon Athena** | AWS serverless query service | Querying S3 and federated AWS/external sources | Attractive if you're already heavily AWS-based. Athena's modern engine derives from Trino. |
| **BigQuery / BigQuery Omni** | Google Cloud distributed query | External/federated datasets and cross-cloud analytics | More cloud-platform-centric than Trino/Denodo. |
| **Snowflake external tables / Iceberg** | Cloud data platform | Query external/lakehouse data | Increasingly overlaps with federation, although Snowflake remains primarily a data platform rather than a general-purpose virtualization layer. |
| **TIBCO Data Virtualization** | Enterprise data virtualization | Logical data layer across heterogeneous systems | Similar category to Denodo, with modelling and management on top of basic query federation. |

Denodo illustrates two approaches to exposing information from a data virtualisation layer.  Its Virtual DataPort supports derived views that combine data from different underlying sources through operations such as joins, unions, selections, flattening and intersections.  In the first approach, these views are published directly as RESTful web services, making the published view the basis of the external interface.  This provides access to virtualised data, but ties the consumer more closely to the structure and semantics of the exposed view.  In the second approach, an explicit REST API is defined containing a selected set of views and associations, providing a deliberately constrained external service contract rather than directly exposing the DataPort view.

This second approach would align better with the target state principle of standardising the seam, not the agency.  The agency can retain Denodo’s source mappings and query implementation internally, while publishing a governed information service through the Digital Trust Gateway.  The gateway’s PEP/PDP interaction can validate purpose and authority, determine the permitted scope and obligations, and ensure that results pass through the reusable data-minimisation controls before disclosure.  The distinction is therefore not simply that both approaches use REST, but that the second separates the externally governed API contract from the internal virtualisation implementation.  Defining a constrained API does not itself establish purpose- and authority-bound access.  The source and query-layer controls remain necessary, and all external result paths must pass through the governed boundary.

### 5.7 AI-oriented interfaces

AI-oriented interfaces enable customer journey orchestration and AI assistants to consume authoritative agency knowledge, invoke defined tools and collaborate with agency agents through mechanisms such as MCP and A2A.  The ***Discovery***, ***Enquiry*** and ***Applying*** scenarios described earlier illustrate the different interfaces that need to be protected.

Discovery uses read/query interfaces for service definitions, eligibility concepts and public rules, evidence requirements, terminology, provenance and service contracts.  Public information need not require customer-specific authority, but its integrity and availability remain important.

Enquiry introduces purpose- and authority-bound access to customer information, whether returned as raw attributes, derived facts or agency determinations and explanations, together with tool interfaces for authoritative eligibility assessments, calculations and validations.

Applying introduces interfaces for supplying evidence and submitting applications, including agent-to-agent requests that delegate defined work within a customer journey.

Protection must therefore cover not only access to an AI endpoint, but the specific resource retrieved, tool invoked, task requested and information returned.  The Digital Trust Gateway and associated enforcement components must bind each protected interaction to the verified caller, customer, purpose, authority and permitted operation, enforce minimally sufficient disclosure, and require the applicable customer approval or delegation before submission.  Permission to discover a capability does not confer permission to invoke it, and permission to enquire does not authorise an application.  Authoritative agency rules, decisions and business execution remain under agency control.

The A2A and MCP protocols are two primary protocols for integration of AI capabilities.

- MCP connects an AI application to defined tools and information.
- A2A connects AI applications/agents to another agent to request and coordinate work.

Model Context Protocol (MCP) provides a common interface for discovering and invoking tools, reading resources and obtaining reusable prompts.  Across the seam, a DPI orchestrator could use MCP to retrieve an agency’s published service knowledge or invoke a defined eligibility calculator, validation or application operation.  The external contract describes the specific capability and its inputs and outputs.  The agency may implement it using existing APIs, rules engines or other services without needing an agency AI agent.

Agent2Agent (A2A) provides a common interface for discovering an agency agent’s capabilities, exchanging messages, managing tasks and receiving results or task updates.  Rather than prescribing every tool invocation, the DPI orchestrator can request a bounded outcome and let the agency agent coordinate the permitted work behind its boundary, without exposing its internal tools or implementation.  The distinction is therefore **invoking a defined capability versus coordinating work with an independently operated agent**.  MCP can expose state-changing tools and support extended processing.  A2A can handle short enquiries as well as longer-running tasks.

| Journey / seam use | Possible MCP use | Possible A2A use | Protection required |
| --- | --- | --- | --- |
| **Discovery: services and requirements** | Read published service definitions, eligibility concepts, evidence requirements, terminology, rule versions and provenance; discover available tools and their contracts. | Discover an agency agent through its Agent Card and advertised skills; ask it to explain available services or required evidence. | Verify published content and endpoint provenance. Restrict non-public capability metadata. Public discovery need not require customer-specific authority and does not grant invocation rights. |
| **Enquiry: customer information** | Read an authorised customer resource or call a defined lookup that returns selected attributes, derived facts or an existing determination. | Request a bounded customer-specific enquiry, allowing the agency agent to obtain permitted information and return an explanation with supporting provenance. | Bind access to verified caller, customer, purpose, authority and case where relevant. Minimise returned data, including explanations and task messages, and record disclosure. |
| **Enquiry: calculation or assessment** | Invoke a defined agency eligibility calculator, evidence validator or assessment tool with specified inputs and structured results. | Ask an agency agent to coordinate a bounded assessment enquiry, obtain missing inputs and invoke the agency’s authoritative rules or services. | Authorise the actual operation and inputs. Preserve rule version and result provenance. Distinguish an agent’s explanation from the authoritative assessment it references. |
| **Applying: evidence and submission** | Invoke explicit operations to validate or supply evidence, prepare an application and submit it through agency business services. | Request an agency agent to coordinate application preparation and submission within an explicitly authorised task, pausing for customer input or approval when required. | Separate preparation from submission authority. Enforce applicable customer approval or delegation, validate evidence and prevent duplicate submissions. A task request does not confer unrestricted authority. |
| **Follow-up: status and outstanding work** | Call a defined application-status or outstanding-evidence tool; use supported update mechanisms where appropriate. | Track a task, receive progress or completion updates, and continue a multi-turn interaction when further input is needed. | Recheck current authority at later disclosure or execution points. Protect status messages, returned artefacts and referenced downloads. Distinguish agent-task completion from agency business-process completion. |
| **Cross-agency journey composition** | The DPI orchestrator discovers and explicitly sequences defined capabilities from several agencies, using their service contracts. | The DPI orchestrator coordinates bounded tasks with agency agents, each of which manages its own permitted agency-side work. | Constrain each agency interaction and onward disclosure separately. Preserve customer and journey correlation without assuming shared internal identifiers. Authority must not expand as work passes between agents. |

For the DGTS, these are complementary exposure patterns rather than competing alternatives.  **Use MCP where the DPI needs an explicit tool or information contract; use A2A where it needs to coordinate bounded work with an agency-managed agent.**  An agency agent reached through A2A may itself use MCP internally to invoke tools, while selected MCP capabilities may also be exposed directly across the seam.  Both external paths must apply the same purpose- and authority-bound access model.  Protocol-specific PEPs must identify the actual resource, tool, operation or task being requested, consult the PDP and enforce disclosure and execution obligations throughout the interaction.  A common DGTS profile is still needed for purpose, authority, evidence references, correlation and obligations; adopting MCP or A2A alone does not establish those semantics or controls.

MCP and A2A requests transported over HTTPS use the same purpose-and-authority context binding defined in section 4.3.3 and illustrated for request–response APIs in section 5.1.  No separate AI-specific authority envelope is required.  Protocol-aware enforcement binds the verified context to the actual resource, tool invocation or bounded agent task, translates it into the common AuthZEN mapping in section 4.4.1, and enforces the resulting scope and obligations throughout execution and disclosure.  The following MCP example reuses that common HTTPS binding; an A2A HTTPS request uses the same security headers with its normal protocol payload:

```http
POST /mcp
Authorization: Bearer <access-token>
Purpose-Authority-Context: <signed-context-or-protected-reference>
X-Correlation-Id: <correlation-id>
Content-Type: application/json
```

And the body of the request remains an ordinary MCP request:

```text
{
  "jsonrpc": "2.0",
  "id": "request-17",
  "method": "tools/call",
  "params": {
    "name": "assess_income_eligibility",
    "arguments": {
      "customer_ref": "destination-specific-c
…
```

What changes between interfaces is the operation binding, not the access-context semantics.  For REST, the PEP identifies the route, method and security-relevant parameters.  For MCP, it identifies the protocol method, tool name or resource URI and relevant arguments.  For A2A, it identifies the structured capability or task request and its permitted boundaries; free-text task interpretation alone is not sufficient for security-sensitive authorisation.  Protocol metadata may carry an agreed context reference where needed, but must not override verified context.  Missing required context or a mismatch with the customer, recipient, operation or scope must cause refusal.  Task and session identifiers support correlation, not authority, and later protected execution and disclosure remain subject to current-authority checks.
