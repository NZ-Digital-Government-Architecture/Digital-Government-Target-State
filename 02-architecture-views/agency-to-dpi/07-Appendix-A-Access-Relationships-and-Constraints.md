
## 7 Appendix A: Access relationships and constraints

The following table highlights the relationships and constraints that must be established when authorising an information-sharing request.

| Area | Relationship / constraint that needs to be established | Example question |
| --- | --- | --- |
| Client to Organisation | Client is legitimately operated by or acting for an agency/organisation. | Is the *`msd-accommodation-service`* making the request an authorised MSD workload? |
| Actor to Client | An actor is entitled to operate the client/system. | Is this MSD staff member or workload allowed to use this application? |
| Purpose to Recipients | Information may be released by the client to other parties. | Is the *`msd-accommodation-service`* able to pass the information to other named parties as part of providing the service. |
| Purpose to Service | The purpose provided corresponds to a recognised government function. | Is this an approved purpose rather than an arbitrary string invented by the caller? |
| Client to Purpose | Client may assert the purpose. | May the *`msd-accommodation-service`* assert *`assess-accommodation-support`*? |
| Purpose to Action | The purpose permits the requested operation. | *`assessment`* might justify the `read` operation but not `update` or `delete`. |
| Purpose to Resource | The purpose permits the use of this category of information. | Does the purpose of *`assessment`* justify accessing `customer` data? |
| Purpose to Attributes | Only necessary attributes may be accessed for a given purpose. | For *`assessment,`* income data from a `customer` record can be accessed but `employer` can’t. |
| Purpose to Legal basis | A recognized legal/administrative authority permits the activity. | What authority permits this information use? |
| Purpose to Consent | Consent is required/applicable and covers the purpose. | Does the appropriate consent cover this information use? |
| Purpose to Delegation | Where another person acts for the customer, delegation covers the purpose. | Can a representative apply on the customer’s behalf? |
| Delegator to Delegate | The delegation is a valid relationship. | Has person A authorised person B? |
| Delegation to Action | Delegation has appropriate scope. | Authority to view status doesn’t automatically authorise submission. |
| Purpose to Transaction/Case | Purpose is bound to a legitimate current case. | Is this access request genuinely connected to case 456? |
| Transaction to Customer | Case concerns the person whose data is requested. | Does case 456 concern customer 123? |
| Transaction to Service | Transaction is for the service asserted. | Is case 456 really an accommodation supplement assessment? |
| Purpose to Authority to Time | Purpose and the authority relied upon are valid at the time of access. | Some access may only exist during a transaction or given period of time. |
