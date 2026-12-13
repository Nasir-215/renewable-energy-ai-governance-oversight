# AI Escalation and Operational Authority in Renewable Energy

An AI-assisted operational decision is only governable when people know what to do if its output is challenged, unreliable, unsafe, unavailable or outside its approved purpose. Escalation must be defined before an event occurs. It must identify who can question the output, who can pause the affected AI workflow, who holds engineering and operational authority, and what evidence is required before the workflow resumes.

This document establishes a practical escalation pattern for adaptation by renewable energy asset owners and operators. It does not replace site emergency arrangements, control-room procedures, switching rules, permit-to-work controls, grid-code obligations, safety management systems or statutory authority.

## 1. The authority principle

**The AI system does not hold operational authority.** Its output is information, a recommendation or a technical action pathway whose use must remain within the authority explicitly approved by the asset owner.

The following responsibilities must remain distinct and be named in site procedures:

- **Operational authority:** the person or role authorised under the site's operating model to direct plant operations and coordinate the control room.
- **Engineering authority:** the competent engineering role responsible for technical assessment of equipment, control pathways, operating limits and engineering acceptance.
- **Safety authority:** the designated safety role responsible for relevant safety advice, controls and escalation under the site's safety management system.
- **OT cybersecurity authority:** the designated role responsible for assessing cyber events affecting operational technology, system integrity and trusted communications.
- **AI/workflow owner:** the person accountable for the AI service, its approved purpose, configuration, access, monitoring and vendor coordination.
- **Asset owner / delegated accountable executive:** the organisation or authorised executive that accepts the relevant business and asset risk within its governance.

One person may hold more than one role in a smaller organisation, but the responsibilities and decision rights must still be explicit. A vendor may provide technical support; it does not acquire the asset owner's operational, engineering or statutory authority.

## 2. What can be challenged, paused or stopped

Any worker or authorised user who identifies a credible concern must have a clear route to challenge an AI output and raise an escalation without fear of retaliation. The site must identify who can formally pause or isolate the AI workflow and how that authority is exercised.

Distinguish three different actions:

1. **Challenge the output:** question its accuracy, relevance, uncertainty, data quality, timeliness, assumptions or fit with current site conditions. A challenge does not itself change plant operation.
2. **Pause or isolate the AI workflow:** prevent the affected AI service, recommendation feed, integration or automated decision pathway from being relied upon or initiating further workflow activity, using an approved procedure. This is a software/service containment action, not a plant shutdown instruction.
3. **Change or stop physical plant operation:** this is performed only by authorised operational personnel under approved site procedures and applicable engineering, safety and grid requirements. This document grants no new authority to operate, trip, isolate, switch, dispatch or shut down equipment.

Where there is an immediate threat to people, equipment, the environment or grid reliability, personnel must follow the site's established emergency and operating procedures. They must not wait for an AI owner, vendor or governance meeting to respond.

## 3. Escalation triggers

Escalate when one or more of the following conditions occurs. The site must adapt thresholds and examples to its assets, systems and operating context.

- **Safety or environmental concern:** an output conflicts with a safety rule, permit, exclusion zone, environmental control or credible field observation.
- **Equipment or grid constraint:** a recommendation appears inconsistent with equipment limits, protection settings, grid instructions, operating procedures or engineering constraints.
- **Unexpected behaviour:** output, confidence, timing, frequency or proposed action changes materially without an understood reason.
- **Data integrity concern:** telemetry is missing, stale, implausible, mislabelled, misaligned or inconsistent across trusted sources.
- **Cybersecurity concern:** suspected compromise, unauthorised access, unexpected integration behaviour, altered configuration, malicious content or loss of system integrity.
- **Model or service change:** a vendor update, model replacement, configuration change, retraining event or integration change has not completed the required review and approval.
- **Loss of human control:** an operator cannot understand, challenge, reject or prevent the AI-assisted pathway from proceeding as designed.
- **Repeated poor performance:** a pattern of inaccurate, unstable, biased or operationally unsuitable outputs exceeds operator-defined tolerance.
- **Unclear accountability:** no competent person is available, the named owner is unknown, or roles conflict.
- **Evidence failure:** required logs, version information, timestamps or decision records are unavailable or unreliable.

A concern should be escalated even if its cause is unknown. Record what is observed, what is not known, the affected Decision ID and the evidence available. Do not wait for proof of root cause before reporting a credible risk.

## 4. Severity and response routing

The table below is a starting template, not a universal severity standard. The asset owner must define local thresholds, notification channels, response expectations and out-of-hours cover. If more than one category applies, use the highest credible consequence.

| Level | Example condition | Required route | Immediate control objective |
|---|---|---|---|
| **E1: Critical** | Credible immediate threat to personnel, equipment integrity, environmental protection, grid reliability, or suspected compromise of a critical OT pathway | Follow site emergency / control-room procedure immediately; notify operational authority and relevant engineering, safety or OT cybersecurity authority without delay; notify accountable management under site rules | Protect people and the asset; authorised operators apply established procedures; prevent further reliance on a suspect AI pathway where safe and authorised |
| **E2: High** | Materially unsafe or technically inconsistent recommendation; unexplained behaviour affecting a consequential decision; significant data integrity or cyber concern | Notify operational authority and relevant specialist authority promptly; involve AI/workflow owner; record a Case ID and decision record | Prevent the affected recommendation or workflow from influencing further decisions until assessed; use approved fallback |
| **E3: Moderate** | Repeated degraded performance, non-critical data quality issue, unexplained output drift or missing evidence without immediate operational threat | Notify AI/workflow owner and relevant operational or engineering lead within the locally defined reporting window; trend and review | Increase scrutiny, restrict use if required by local rules, investigate and document corrective action |
| **E4: Low / advisory** | Minor usability issue, isolated anomaly with no apparent operational consequence, or improvement suggestion | Log through the normal service or governance process; assign owner and due date | Track, assess for patterns and close with evidence |

Do not use these labels to downgrade an event because the AI system is described as advisory. An inaccurate forecast, alert or recommendation can still contribute to consequential human action.

## 5. Escalation and decision-rights matrix

Complete this matrix with named roles, deputies, contact routes and site-specific authority references. The role that detects a problem is not necessarily the role authorised to decide a physical operational response.

| Activity | Initial responsibility | Required escalation / decision authority | Record required |
|---|---|---|---|
| Challenge an output | Any user or worker observing a concern | Relevant operational supervisor and AI/workflow owner; specialist authority where safety, engineering or cyber issues arise | Output, time, Decision ID, reason for challenge |
| Assess immediate operational significance | Control-room operator / operational supervisor under site procedures | Site operational authority; engineering or safety authority as relevant | Operational context and actions taken under approved procedure |
| Pause or isolate AI workflow | Named authorised workflow operator / service owner under approved access and change controls | AI/workflow owner and operational authority; OT cybersecurity authority if cyber integrity is in question | Pause/isolation record, scope, time, authoriser and system state |
| Assess equipment or control-system implications | Competent engineering personnel | Designated engineering authority and operational authority | Technical assessment and applicable engineering references |
| Assess personnel or environmental safety implications | Relevant site personnel | Designated safety authority and operational authority | Safety report and applicable site procedure reference |
| Assess suspected OT compromise | Site reporting route | OT cybersecurity authority, with operational and engineering coordination | Security case, affected assets, evidence preservation record |
| Approve temporary restrictions or alternative use | Relevant accountable operational / engineering authority within delegated limits | Asset owner or delegated authority where risk exceeds local delegation | Decision, scope, conditions, expiry/review time |
| Authorise AI workflow return to service | Designated workflow owner following documented technical checks | Required operational, engineering, safety and OT cybersecurity approvals according to affected risk | Test evidence, approvals, version/configuration and release record |
| Authorise physical plant actions | Only personnel authorised under site procedures | Applicable operational, engineering, safety and statutory authority | Existing plant operating records and procedures |

A matrix entry is incomplete until the operator inserts the actual role title, named primary and deputy where appropriate, contact route, delegation limit and governing site procedure. Do not publish personal contact details in a public register.

## 6. The escalation sequence

Use the following sequence as a governance pattern and adapt it to the site's incident command and operating procedures.

1. **Recognise and report.** Record the observed concern, time, site, affected asset/process, Decision ID and AI system/version if known. Raise urgent concerns through the site's established channel.
2. **Protect operations and people.** The authorised operational team assesses the situation and follows existing procedures. Do not allow an AI output to delay emergency action or override a competent person's judgement.
3. **Determine whether the AI workflow should be paused.** The designated person uses the approved workflow pause/isolation procedure where the trigger and delegated authority apply. If cyber compromise is suspected, coordinate with OT cybersecurity before interacting with affected systems, following the site's cyber incident procedures.
4. **Escalate to the right authority.** Route safety, engineering, operational, environmental and cyber concerns to the corresponding competent authority. More than one specialist may need to be involved.
5. **Apply approved fallback.** Use the site's documented non-AI or alternate process, such as an approved forecast source, manual engineering assessment or established operating procedure. The fallback must be defined and validated for the use case; do not assume that a manual process is automatically safer.
6. **Preserve evidence.** Retain relevant inputs, outputs, timestamps, model and configuration versions, data quality indicators, user actions, alerts, integration logs and vendor communications in accordance with site retention and cybersecurity requirements.
7. **Assess and decide.** Determine scope, consequence, affected decisions/assets, whether other sites or services are exposed, and what restrictions or corrective action are required. Record who made each decision and under what authority.
8. **Verify before resumption.** Complete the return-to-service checks and approvals in Section 8. A vendor statement or successful restart alone is not sufficient evidence.

## 7. Fallback and continuity requirements

For each inventoried Decision ID, define a usable fallback before the AI service is needed. The fallback record should identify:

- The approved alternative process, system or information source.
- The role competent to operate and review the fallback.
- Known limitations, additional workload and expected delay.
- Any operating conditions under which the fallback is not valid.
- How conflicting information is resolved.
- The recordkeeping and communication requirements while fallback is active.
- The conditions for ending fallback and returning to AI-assisted use.

Where no safe or validated fallback exists, mark this as a material governance gap, assign an accountable owner and due date, and define restrictions on use pending resolution. Do not invent a substitute operating method during an event.

## 8. Return-to-service and resumption authority

Resumption must be a controlled decision, not an automatic consequence of service restoration. The asset owner should define approval requirements according to the affected decision, autonomy level and credible consequence.

Before an AI workflow returns to service, the responsible team should document that:

1. The cause is understood sufficiently for the proposed scope of resumption, or remaining uncertainty is explicitly assessed and accepted by the authorised risk owner.
2. The affected model, data pipeline, integration, configuration, access path and dependencies have been checked as relevant.
3. Required corrective actions and security controls have been completed and independently checked where appropriate.
4. Testing has been completed in an approved environment and demonstrates the required behaviour against defined acceptance criteria.
5. Output quality, limits, uncertainty, logging, alerting and human intervention routes are functioning.
6. The fallback remains available until the authorised release decision is made.
7. Operational, engineering, safety and OT cybersecurity authorities have provided the approvals required for the specific event.
8. Users have been informed of changed conditions, restrictions, known limitations and the effective release time.
9. The release record identifies the person authorising resumption, scope, conditions, evidence references and next review point.

A workflow may be returned in a restricted mode or for a limited use case if the asset owner's governance permits it and the residual risk is explicitly accepted. Resumption of an AI workflow does not authorise any physical plant action. Physical plant operation remains governed by existing site authority and procedures.

## 9. Testing the authority pathway safely

The escalation pathway must be exercised before reliance and periodically thereafter. Testing must not introduce an unapproved command, change, interruption or risk into live generation, protection, grid or safety systems.

Use an approved offline, simulated, sandbox or digital-twin environment, or another non-operational test arrangement explicitly approved by the relevant engineering and operational authorities. Define the test boundary, participants, expected result, rollback and evidence before starting. Never inject test faults, disable protections, alter control settings or interrupt live operations as part of this governance exercise.

Suggested scenarios:

- An operator challenges a solar forecast because current site observations materially differ.
- A wind turbine maintenance recommendation conflicts with an engineering inspection finding.
- A battery recommendation is outside the approved operating envelope.
- Telemetry becomes stale or inconsistent while an AI service continues to issue recommendations.
- An unexpected vendor update changes output behaviour or model version.
- An OT security alert suggests the integrity of an AI integration may be compromised.
- The primary operational decision-maker is unavailable and the deputy must be identified.
- A paused workflow is technically restored, but evidence or required approval is still missing.

For each exercise, record whether participants identified the correct authority, used the approved pause route, avoided unauthorised physical actions, activated the documented fallback, preserved evidence and applied the correct resumption criteria. Record gaps as actions with an owner and due date.

## 10. The artifact: AI Escalation and Operational Authority Register

Complete one row for each Decision ID or group of decisions where the same authority path genuinely applies. Do not assume that one generic escalation path fits every asset or AI use case.

| Decision ID | Trigger / observable condition | Severity threshold | First recipient / response route | Workflow pause authority | Operational authority | Specialist authority (engineering / safety / OT cyber) | Fallback | Resumption approver(s) | Procedure / evidence reference |
|---|---|---|---|---|---|---|---|---|---|
| REN-001 | Solar forecast materially conflicts with trusted site observations | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Authorised site operator) | Unknown (owner: OT cybersecurity lead) | Unknown (owner: Authorised site operator) | Unknown (owner: Asset owner / delegated executive) | Unknown (owner: Decision accountable owner) |
| REN-002 | Wind forecast anomaly or unexplained revision | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-003 | Underperformance alert appears inconsistent with plant data | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-004 | Turbine condition recommendation conflicts with inspection evidence | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-005 | Inverter or turbine recommendation conflicts with approved limits | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-006 | Battery recommendation conflicts with approved operating envelope | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-007 | Grid export or constraint recommendation conflicts with grid instruction | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-008 | Maintenance prioritisation omits a safety-critical finding | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-009 | Safety or environmental alert is missing, delayed or disputed | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-010 | OT alert indicates possible compromise of an AI-related pathway | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |

### Case escalation record

Use a separate record for each actual event. Keep the Decision ID stable and assign a unique Case ID.

| Field | Record |
|---|---|
| Case ID | Unknown (owner: Decision accountable owner) |
| Decision ID / site / asset | Unknown (owner: Decision accountable owner) |
| Date, time and reporter | Unknown (owner: Decision accountable owner) |
| Concern and observable evidence | Unknown (owner: Decision accountable owner) |
| Severity and rationale | Unknown (owner: Decision accountable owner) |
| Immediate site procedure followed | Unknown (owner: Decision accountable owner) |
| AI workflow paused / restricted? By whom, when and under what authority? | Unknown (owner: Decision accountable owner) |
| Physical plant actions, if any, and authorised record reference | Unknown (owner: Decision accountable owner) |
| Operational / engineering / safety / OT cyber notifications | Unknown (owner: OT cybersecurity lead) |
| Fallback applied and limitations | Unknown (owner: Authorised site operator) |
| Evidence references preserved | Unknown (owner: Decision accountable owner) |
| Findings, corrective actions, owner and due date | Unknown (owner: Asset owner / delegated executive) |
| Return-to-service tests and results | Unknown (owner: AI / service owner) |
| Resumption approvals, scope and conditions | Unknown (owner: Asset owner / delegated executive) |
| Closure and next review | Unknown (owner: Decision accountable owner) |

**Decision ID** identifies the recurring operational decision. **Case ID** identifies the specific escalation. **Evidence references** point to the underlying records. Keep these identifiers consistent with the Decision Inventory and subsequent oversight, accountability and incident documents.

## 11. Review and governance

The asset owner should approve the site-specific authority matrix and review it at a defined interval, after material organisational or technical change, and following a significant escalation or exercise. Review contact routes, deputies, delegation limits, vendor dependencies, fallback validity and resumption criteria.

Any unresolved authority gap must be marked **unknown**, assigned to a named owner and given a due date. A blank field is not evidence that authority exists.

This document is a practical governance template. It does not create operational permissions, prescribe universal response times or severity thresholds, or supersede applicable law, grid instructions, engineering standards, safety requirements, cybersecurity procedures or site operating rules.
## 12. Local response thresholds, service expectations and coverage

The E1–E4 model is a common severity vocabulary, not a universal response-time standard. Each asset owner must approve a site-specific escalation schedule that defines, for each level and event type:

- Initial acknowledgement expectation.
- Required notification and escalation window.
- Person or role responsible for initiating the response.
- Primary and deputy contacts, including out-of-hours coverage.
- Maximum period before escalation to the next authority if no acknowledgement is received.
- Required decision record and evidence.
- Conditions for restricting, pausing or continuing use of the affected AI workflow.

The schedule must be available to the people expected to use it during normal operations, shift handovers and out-of-hours events. A generic statement such as "promptly" is not an adequate local operating instruction. Exact time limits must be set by the operator based on site hazards, operating model, legal duties and emergency arrangements; this framework does not prescribe universal minutes or hours.

Where a required authority cannot be reached, the site must follow its approved command, deputy and emergency arrangements. The absence of an AI owner, vendor representative or executive must not delay the site's established response to an immediate threat.

## 13. Escalation routing by consequence and uncertainty

Severity assessment must consider credible consequence, exposure, reversibility, uncertainty and the affected decision pathway. Use the highest credible consequence where more than one category applies. Uncertainty is not a reason to downgrade.

The local escalation matrix should explicitly route:

| Trigger | Minimum specialist route to consider |
|---|---|
| Personnel safety or environmental exposure | Operational authority and designated safety authority; emergency arrangements where applicable |
| Equipment integrity, operating envelope or protection concern | Operational and engineering authorities |
| Grid instruction, dispatch, export or system-service concern | Operational authority and designated grid/commercial compliance role, with engineering input as required |
| Suspected OT compromise or loss of trusted communications | OT cybersecurity authority, coordinated with operational and engineering authorities |
| Data integrity or sensor calibration issue | Data/system owner and relevant engineering or operational specialist |
| Model drift, validation failure or unexplained output | AI/workflow owner and decision accountable owner; operational specialist for affected use |
| Agent/tool permission or unauthorised action | AI/service owner, cybersecurity authority and operational authority according to the affected systems |
| Supplier model change, outage or security notice | Supplier manager, AI/service owner, OT cybersecurity and operational authority as relevant |
| Market forecast or bidding error | Commercial decision owner and risk/compliance function, while preserving operational and grid boundaries |

The site must identify which triggers require independent review, formal incident management or notification under applicable law, licence, grid code, contract or insurance conditions. Do not assume that the E1–E4 label alone determines external reporting duties.

## 14. Decision log and escalation service record

For each E1–E3 escalation, and for E4 cases where the operator's rules require it, retain a decision log with:

- Case ID and linked Decision ID(s).
- Detection and acknowledgement times, with time zone and source clock.
- Observed facts, uncertainty and initial consequence assessment.
- Severity, rationale, assessor and any subsequent reclassification.
- Each notification, recipient role, time, acknowledgement and escalation if unanswered.
- Decision to continue, restrict, pause or isolate the AI workflow, including authority and rationale.
- Any separate physical operational decision, recorded only from authorised operational records.
- Fallback selected, its approval and any limitations.
- Technical, operational, engineering, safety and cyber assessments.
- Return-to-service approvals, conditions, expiry and review.
- Outstanding actions, owners, due dates and closure evidence.

The record must distinguish a recommendation from a decision, and a workflow status from physical plant status. Do not place personal contact details, credentials, sensitive network diagrams or restricted OT information in a public register.

## 15. Escalation assurance indicators

The asset owner should monitor a small set of defined measures, with numerator, denominator, reporting period, data source and owner:

- Percentage of in-scope AI decision pathways with current primary and deputy authority assignments.
- Percentage of escalation roles with tested out-of-hours coverage.
- Acknowledgement and escalation performance against locally approved service expectations.
- Number and age of unresolved E1/E2 cases and overdue corrective actions.
- Repeat escalations by Decision ID, system, site or supplier.
- Number of cases where evidence, model version or decision authority could not be established.
- Number of cases where the actual capability or autonomy differed from the approved inventory.
- Number of cases where a fallback was unavailable, untested or not understood.

Report exceptions and trends, not just averages. A high acknowledgement rate does not demonstrate that the response was technically correct or that the relevant authority acted effectively. Review indicators alongside case samples and assurance exercises.
