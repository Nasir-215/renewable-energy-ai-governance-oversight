# 05 | AI Incident and Recovery Management in Renewable Energy

## Purpose

This document establishes a practical governance process for identifying, reporting, responding to, recovering from, and learning from incidents involving AI-assisted decisions in renewable energy operations.

It applies to AI-enabled functions associated with solar and wind generation and their operational interfaces, including forecasting, asset performance, predictive maintenance, storage and flexibility, grid interaction, operational safety information, and operational technology (OT) cybersecurity.

The framework is designed to work with the Renewable Energy AI Decision Inventory, AI Escalation and Operational Authority Register, Human Oversight Plan, and Renewable Energy AI Accountability Register.

**Core principle:** an incident is not closed merely because the AI service is running again. Closure requires evidence that the cause and consequences have been assessed, the appropriate authority has approved any resumption, and corrective actions have owners.

This is a governance template. It does not replace site emergency arrangements, operating procedures, engineering controls, safety management systems, cybersecurity incident plans, grid-code obligations, or applicable law.

## 1. Scope and incident distinctions

An event involving an AI system may be an AI service issue, an operational incident, an OT cybersecurity incident, an equipment event, a safety or environmental event, or several of these at once. The incident lead must classify the event without assuming that one category excludes another.

| Event category | Illustrative examples | Primary consideration |
|---|---|---|
| AI output or model failure | Materially inaccurate forecast; anomalous recommendation; drift; inappropriate generated explanation | Decision quality, reliance, affected decisions and model/service containment |
| Data or integration failure | Stale telemetry; missing or corrupted input; failed interface; unexpected data transformation | Data integrity, downstream use and affected systems |
| AI service or supplier failure | Outage; unannounced model change; loss of support; compromised supplier service | Continuity, supplier notification, version and change evidence |
| OT cybersecurity incident | Suspected unauthorised access, malicious change, compromised account or suspicious data flow | Site OT cybersecurity incident response and authorised technical control |
| Operational or equipment event | Unexpected equipment behaviour or operational deviation associated with AI advice or action | Site operating procedures and operational/engineering authority |
| Safety or environmental event | Actual or potential harm, unsafe condition, or environmental consequence | Site emergency, safety and environmental procedures take precedence |

An AI-related incident does not automatically establish that AI caused the event. Record the observed facts, possible relationships, and unresolved questions separately.

## 2. Incident lifecycle

The following lifecycle provides a governance structure. Site-specific response plans determine the technical and operational actions.

1. **Detect and report.** Accept reports from operators, engineers, safety personnel, monitoring systems, suppliers, contractors, and other affected parties. Do not require the reporter to prove causation before raising a concern.
2. **Record and classify.** Open a Case ID, link the relevant Decision ID or IDs, record the time and source, describe observed effects, and apply the severity framework in Document 02.
3. **Escalate and assign authority.** Notify the roles required by the severity and event type. Confirm who leads the response and which authorities retain their separate decision rights.
4. **Contain within authorised boundaries.** Consider whether the AI workflow or service should be restricted, paused, isolated, or reverted, but only through approved arrangements and by authorised personnel. Physical plant actions remain governed by site operating and emergency procedures.
5. **Preserve evidence.** Protect relevant logs, inputs, outputs, model and configuration versions, access records, alerts, approvals, operator actions, supplier communications, and time references. Follow legal, privacy, safety, and cybersecurity requirements for evidence handling.
6. **Assess impact and investigate.** Establish what happened, what decisions were influenced, which assets or processes were affected, whether people or the environment were exposed to harm, and whether the event may involve a security compromise.
7. **Remediate and validate.** Address the identified cause and contributing conditions. Validate changes in an approved offline, simulated, sandbox, digital-twin, or other authorised non-operational environment before any permitted deployment.
8. **Approve recovery and resumption.** Obtain the separate approvals required from operational, engineering, safety, OT cybersecurity, and AI/service authorities, as applicable. A technical service restart is not permission to resume operational reliance.
9. **Monitor and close.** Apply enhanced monitoring where appropriate, confirm recovery criteria, record residual risks and outstanding actions, and obtain closure approval from the designated accountable owner.
10. **Learn and improve.** Conduct a proportionate post-incident review, update the inventory and oversight arrangements, and track corrective actions to completion.

## 3. Severity and escalation

Use the E1–E4 severity levels defined in Document 02, rather than creating a second incident severity scale.

| Level | Meaning | Incident management expectation |
|---|---|---|
| E1 Critical | Actual or credible imminent threat to life, serious safety/environmental consequence, major operational disruption, or severe compromise | Immediate use of applicable site emergency, operational, safety, and/or OT cybersecurity response arrangements; notify designated senior authorities |
| E2 High | Significant potential consequence, material loss of control or assurance, major data integrity concern, or substantial operational impact | Prompt escalation to relevant authorities; documented containment and recovery plan |
| E3 Moderate | Bounded issue with manageable impact and no identified immediate high-consequence exposure | Assigned owner, documented investigation, corrective action and proportionate monitoring |
| E4 Low / advisory | Limited anomaly, near miss, or issue with no identified material operational consequence | Record, assess trends, and resolve through normal governance controls |

Severity must reflect credible consequences and the context of the affected decision, not merely the number of users, alerts, or systems affected. Reassess severity when new evidence emerges. Where uncertainty is material, escalate for assessment rather than downgrading on assumption.

The incident lead coordinates the record and response. This coordination role does not absorb or override the independent authority of operational, engineering, safety, or OT cybersecurity roles.

## 4. Immediate governance controls

The following are governance requirements, not instructions for manipulating live plant equipment.

- **Protect people and the environment first.** Follow site emergency and safety procedures where an actual or potential safety or environmental event exists.
- **Preserve operational authority.** Only authorised operators and engineers may direct physical plant actions, and only under approved site procedures and applicable authority.
- **Separate AI containment from plant control.** Pausing, restricting, or isolating an AI workflow is distinct from shutting down equipment, changing setpoints, disabling protection, or altering control systems.
- **Do not improvise technical isolation.** Any action affecting OT networks, interfaces, control assets, or operational services must be directed through the site's authorised OT cybersecurity and engineering processes.
- **Protect evidence.** Avoid deleting, overwriting, retraining, or changing relevant records before evidence requirements have been considered by the responsible incident and cybersecurity authorities.
- **Control communications.** Use designated incident communication channels. Record material supplier statements and external notifications, and coordinate public or regulatory communications through authorised functions.
- **Maintain a safe fallback.** Use only a documented and approved fallback process. If no safe fallback is known, escalate and follow site-specific operational procedures rather than improvising.

## 5. Roles and decision rights

| Role | Incident responsibilities |
|---|---|
| Asset owner / delegated executive | Ensures appropriate response resources, oversight, risk decisions and governance escalation are available |
| Incident lead / case coordinator | Maintains the Case Record, coordinates notifications, tracks decisions and actions, and ensures evidence is captured |
| Operational authority / site operations leader | Directs operational response and determines operational resumption within delegated authority and site procedures |
| Engineering authority | Assesses technical integrity, engineering implications, validation evidence and any engineering approval required |
| Safety authority | Leads or advises on safety assessment, reporting and return-to-work or safety-related conditions within assigned authority |
| OT cybersecurity authority | Directs cybersecurity assessment and response affecting OT environments under approved site processes |
| AI / technology service owner | Supplies system, model, version, configuration, data lineage, monitoring and service evidence; coordinates approved technical remediation |
| Decision accountable owner | Assesses affected decision pathways, business impact, risk acceptance boundaries and required changes to the Decision Inventory |
| Supplier / integrator | Provides timely technical information, incident support, change history and evidence under contractual and incident arrangements |

One person may hold more than one role only where the organisation's governance permits it and conflicts of interest are addressed. A supplier cannot approve the asset owner's operational resumption. The incident lead cannot substitute for statutory, safety, engineering, or operational authority.

## 6. Incident triggers and evidence

Raise a case when credible information indicates one or more of the following:

- An AI output or recommendation may have materially misled or influenced a decision.
- Model performance, drift, calibration, or reliability has moved outside approved limits.
- Input data may be stale, incomplete, corrupted, mislabelled, or unauthorised.
- An AI service or critical integration is unavailable or behaving unexpectedly.
- A model, prompt, configuration, data pipeline, access permission, or supplier component changed without required review or approval.
- A human reviewer could not understand, challenge, override, or reject an AI-assisted recommendation as required.
- An action pathway may have exceeded its approved autonomy level or decision boundary.
- There is suspected compromise of an AI service, account, data source, interface, or OT environment.
- A supplier reports a vulnerability, compromise, material service incident, or relevant model change.
- An incident, near miss, complaint, or repeated anomaly suggests the existing controls are ineffective.

Evidence may include, where available and lawfully retained:

- Case ID, linked Decision ID, site, asset, process, date and time with time zone.
- AI product, model, service, version, configuration and deployment context.
- Relevant input data references, data quality indicators, outputs and confidence or uncertainty information where supplied.
- Monitoring alerts, logs, integration events, access records and change history.
- Human review, approval, override, rejection and escalation records.
- Relevant work orders, operator logs, engineering assessments and safety records.
- Supplier notices, support tickets, contractual notifications and communications.
- Impact assessment, containment decisions, approvals, recovery tests and post-incident actions.

Record evidence references rather than copying sensitive operational data into a general-purpose register. Apply access controls, retention rules, chain-of-custody requirements and privacy protections appropriate to the material.

## 7. Recovery and return to service

Recovery is a controlled decision, not an automatic consequence of technical repair. The recovery plan should identify:

1. The affected AI function, model/service version, integrations, data sources and decision pathways.
2. The confirmed cause, unresolved hypotheses and any remaining uncertainty.
3. The remediation completed and the evidence supporting it.
4. Validation performed in an approved non-operational environment, including relevant failure and boundary conditions.
5. Required engineering, safety, OT cybersecurity, operational, AI/service and supplier reviews.
6. Any restrictions, additional human checks, reduced autonomy, monitoring thresholds or temporary fallback arrangements.
7. The named person or role authorised to approve each required stage of resumption.
8. The monitoring period, stop/escalation criteria and review date.

**Minimum resumption conditions**

- The incident has been sufficiently understood for the proposed level of use, or residual uncertainty has been explicitly assessed and accepted by the authorised owner.
- The relevant technical and data integrity concerns have been addressed or bounded.
- Required validation and independent checks have been completed and recorded.
- Human oversight capacity, competence, information and intervention authority are available.
- The proposed operating mode remains within the approved Decision Inventory and authority boundaries.
- Site-specific operational, engineering, safety and cybersecurity approvals have been obtained where applicable.
- A fallback and renewed escalation route are available.
- Any temporary restrictions and enhanced monitoring have named owners and expiry/review dates.

Resumption may be staged or restricted. A model or service may be technically available while remaining prohibited from operational use. Workflow restoration, model redeployment, or closure of a cyber ticket does not by itself authorise plant operation or restore operational approval.

## 8. Post-incident review and improvement

The review should be proportionate to severity and impact. For E1 and E2 cases, a documented multidisciplinary review should normally be expected, subject to site policy and applicable requirements.

The review should consider:

- What was observed, what is established, and what remains uncertain?
- Which decisions, assets, sites, people, or processes were affected?
- Did the inventory accurately describe the AI function, autonomy level, owner and boundaries?
- Were detection, escalation, human oversight and authority arrangements effective?
- Were supplier and integration responsibilities clear and fulfilled?
- Were there contributing issues in data quality, model performance, interfaces, workload, training, change control or organisational incentives?
- Was evidence preserved and handled appropriately?
- Were recovery decisions made by the correct authorities?
- What corrective and preventive actions are required, by whom, and by when?
- Does the event require changes to the Decision Inventory, escalation register, Human Oversight Plan, accountability register, supplier controls, training or monitoring?

Avoid attributing cause to an individual before the evidence has been assessed. The purpose is to establish facts, accountability and system improvements, not to replace fair personnel or legal processes.

Track corrective actions to closure. Repeated incidents, near misses, unresolved high-risk actions, or recurring supplier issues should be escalated to the asset owner or delegated executive.

## 9. Records and practical templates

### 9.1 Renewable Energy AI Incident Register

| Field | Required entry |
|---|---|
| Case ID | Unique incident identifier |
| Related Decision ID(s) | One or more IDs from the Decision Inventory |
| Date/time detected | Include time zone |
| Reporter / source | Person, role, system or supplier |
| Site / asset / process | Affected operational context |
| Incident category | AI, data/integration, supplier, OT cyber, operational/equipment, safety/environmental, or combined |
| Description | Observed facts; distinguish assumptions and unverified information |
| Severity | E1, E2, E3 or E4, with rationale |
| Incident lead | Named role/person and deputy |
| Authorities notified | Operational, engineering, safety, OT cyber, AI/service, accountable owner, supplier as applicable |
| Impact | Actual and potential effects; affected decisions and exposure period |
| Containment | Approved action, decision authority, time and evidence reference |
| Evidence references | Logs, records, tickets, assessments and secure locations |
| Root cause / contributing factors | Confirmed findings and unresolved hypotheses kept distinct |
| Remediation | Action, owner, due date and validation evidence |
| Recovery approvals | Authority, decision, date/time and conditions |
| Monitoring / restrictions | Thresholds, owner, period and review date |
| Corrective actions | Action owner, due date, status and closure evidence |
| Closure approval | Designated accountable role, date and rationale |

### 9.2 Incident Response and Containment Record

| Field | Required entry |
|---|---|
| Case ID | Link to Incident Register |
| Initial assessment | Known facts, uncertainty and potential consequence |
| Response strategy | Rationale for selected response and trade-offs |
| AI workflow status | Available, restricted, paused, isolated, or other approved status |
| Physical plant status | Record only from authorised operational sources; do not infer from AI service status |
| Decision authority | Role/person authorising each relevant action |
| Notifications | Who was notified, when, and by whom |
| Evidence preservation | Records secured, custodian and access restrictions |
| External coordination | Supplier, regulator, emergency services or other notifications where required |
| Next review | Time, owner and outstanding decisions |

### 9.3 Recovery and Return-to-Service Checklist

| Check | Evidence / reference | Approver | Status |
|---|---|---|---|
| Cause and impact assessed |  |  | Open / Complete / N/A |
| Data and integration integrity reviewed |  |  | Open / Complete / N/A |
| Model/service version and configuration confirmed |  |  | Open / Complete / N/A |
| Remediation validated in approved non-operational environment |  |  | Open / Complete / N/A |
| Engineering review completed where required |  |  | Open / Complete / N/A |
| Safety review completed where required |  |  | Open / Complete / N/A |
| OT cybersecurity approval completed where required |  |  | Open / Complete / N/A |
| Operational resumption approved by authorised role |  |  | Open / Complete / N/A |
| Human oversight and fallback confirmed |  |  | Open / Complete / N/A |
| Restrictions and enhanced monitoring assigned |  |  | Open / Complete / N/A |
| Supplier actions and notifications resolved or tracked |  |  | Open / Complete / N/A |
| Residual risk and accountable acceptance recorded |  |  | Open / Complete / N/A |

A status of N/A requires a short rationale. An open item that is a prerequisite for safe resumption must not be treated as complete by implication.

### 9.4 Post-Incident Review and Learning Record

| Field | Required entry |
|---|---|
| Case ID / Decision ID(s) | Linked identifiers |
| Review date and participants | Include relevant disciplines |
| Event summary | Concise factual chronology |
| Confirmed cause | Evidence-supported finding |
| Unresolved questions | Explicitly record uncertainty |
| Impact and affected decisions | Actual and potential |
| Control effectiveness | Inventory, escalation, oversight, accountability, supplier, cyber and recovery |
| Lessons learned | Specific and actionable |
| Corrective/preventive action | Owner, due date, priority and evidence |
| Framework updates | Documents, registers, training or monitoring to update |
| Closure / governance review | Approver and date |

## 10. Operating cadence and assurance

- Review open E1 and E2 cases at the frequency required by the incident lead and applicable site arrangements.
- Review E3 and E4 trends through the normal operational and AI governance cadence.
- Periodically test incident communication, role clarity, evidence capture, fallback readiness and recovery approval using approved tabletop, simulated, offline or otherwise authorised non-operational exercises.
- Do not test incident response by injecting faults into live plant, disabling protections, changing live control settings, interrupting generation, or bypassing site safeguards.
- Review this document after a material incident, significant technology or supplier change, material change in operational context, or change in applicable requirements.

## 11. Relationship to the wider framework

| Framework document | Incident management connection |
|---|---|
| 00 - Framework Design and Scope | Establishes boundaries, intended use and identifier conventions |
| 01 - Renewable Energy AI Decision Inventory | Identifies the decision pathway, autonomy level, owner and evidence sources |
| 02 - AI Escalation and Operational Authority | Defines escalation triggers, E1–E4 levels and authority boundaries |
| 03 - Human Oversight and Safety Assurance | Establishes expected human review, intervention and assurance |
| 04 - Operational Accountability | Identifies accountable owners, delegated responsibilities and supplier roles |
| 05 - AI Incident and Recovery Management | Records incidents, coordinates response, governs recovery and captures learning |

## 12. Reference foundations

These sources inform the governance approach. They do not establish that this template, by itself, satisfies any law, standard, certification or site-specific requirement.

- National Institute of Standards and Technology (NIST) (2023) *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1. Available at: https://doi.org/10.6028/NIST.AI.100-1
- National Institute of Standards and Technology (NIST) (2025) *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. NIST SP 800-61 Rev. 3. Available at: https://doi.org/10.6028/NIST.SP.800-61r3
- National Institute of Standards and Technology (NIST) (2023) *Guide to Operational Technology (OT) Security*. NIST SP 800-82 Rev. 3. Available at: https://doi.org/10.6028/NIST.SP.800-82r3
- International Society of Automation (ISA) (n.d.) *ISA/IEC 62443 Series of Standards: Industrial Automation and Control Systems Security*. Available at: https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards

## Disclaimer

This document is a practical AI governance and operational oversight resource. It is not a substitute for site-specific emergency response plans, engineering design, safety cases, OT cybersecurity procedures, statutory appointments, legal advice, certification, or regulatory compliance assessment. Organisations must adapt it to their assets, jurisdictions, contractual arrangements, operational risks and competent authorities. No template can authorise an action that the asset owner, site procedures, law, grid requirements, or engineering and safety governance do not permit.
