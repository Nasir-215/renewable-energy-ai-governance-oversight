# Human Oversight and Safety Assurance for Renewable Energy AI

Human oversight is not established merely because a person receives an AI-generated alert or is asked to approve a recommendation. It exists when a competent person has the information, time, authority and practical ability to understand the relevant output, challenge it, intervene where necessary and record the decision.

In renewable energy operations, the quality of oversight depends on the decision being supported, the asset and operating context, the AI system's actual autonomy, the consequence of error and the competence of the people involved. A solar generation forecast, a turbine condition alert and an AI-supported control pathway do not require identical oversight.

This document provides a practical framework for designing, operating and evidencing human oversight. It complements the Renewable Energy AI Decision Inventory and the AI Escalation and Operational Authority document. It does not replace engineering assurance, site operating procedures, safety cases, grid-code obligations or statutory authority.

## 1. What meaningful oversight requires

For every AI-assisted decision, the asset owner should be able to demonstrate six conditions:

1. **A defined decision:** the operational decision and its context are understood. The AI system's intended purpose, limitations and approved use are documented.
2. **A competent reviewer:** the person responsible has the technical, operational and site-specific competence needed for the task, including awareness of relevant limitations.
3. **Sufficient information:** the reviewer can see the relevant inputs, output, uncertainty or confidence information where meaningful, data freshness, system status, applicable operating limits and known limitations.
4. **Time to review:** the review task and staffing arrangements allow a meaningful assessment under realistic operating conditions. An approval deadline that makes review impracticable is not effective oversight.
5. **Real intervention authority:** the reviewer can reject, question, defer or escalate the output, and can prevent an AI-assisted workflow from proceeding where that authority is defined. Physical plant actions remain with authorised personnel under approved procedures.
6. **Traceable evidence:** the operator can reconstruct what the AI presented, what the reviewer knew, what they decided, when they acted and what happened next.

If any condition is absent, the oversight arrangement has a gap. Record the gap, assign an owner and due date, and apply restrictions appropriate to the risk until it is resolved.

## 2. Match oversight to autonomy and consequence

Use the A0–A3 autonomy descriptions from Document 01. They describe the actual decision pathway, not a safety rating. Oversight intensity should also reflect the credible consequence, uncertainty, reversibility, scale and operating context.

| Inventory level | Typical human oversight expectation | Evidence to retain |
|---|---|---|
| **A0: Information** | A competent user interprets the information in context, understands limitations and knows when independent verification or escalation is required. High-consequence alerts may require prompt acknowledgement and cross-checking. | Output and version, relevant data freshness, acknowledgement or review record, challenge or escalation where applicable |
| **A1: Recommendation** | A competent decision-maker evaluates the recommendation against current site conditions, engineering limits, other evidence and operating procedures before deciding whether to use it. Rejection must be a genuine option. | Recommendation, supporting information, reviewer identity, decision and rationale, any override or escalation |
| **A2: Human-authorised action** | The authorised person understands the exact action being staged, its target and consequences, the relevant limits and the point at which approval becomes execution. The person must be able to reject or stop it before execution. | Proposed action, context and checks, authorisation, execution status, operator record and any intervention |
| **A3: Autonomous action** | Requires separate, explicit asset-owner engineering, safety, cybersecurity and operational assurance. Human oversight may be supervisory and exception-based, but independent limits, monitoring, intervention pathways and safe-state arrangements must be designed and validated. | Approved safety/engineering case or equivalent assurance, validation evidence, limits, monitoring, alarms, intervention tests, event logs and formal authorisation |

An A2 approval screen does not prove that a person has understood the action or can stop it. An A3 system cannot be treated as adequately overseen merely because a human is nominally on call. If effective intervention is not technically and operationally possible within the relevant time, this must be addressed in the system's risk assessment and authorisation.

## 3. Define the oversight role and its boundaries

For each Decision ID, document who performs each oversight function. Do not use a generic label such as “operator” where different competencies or decision rights are required.

- **Operational reviewer:** interprets AI information or recommendations against current plant conditions and approved operating procedures.
- **Engineering reviewer:** assesses technical assumptions, equipment implications, operating envelopes, model-supported maintenance conclusions and engineering constraints.
- **Safety reviewer:** assesses implications for personnel safety, environmental controls and relevant safety procedures.
- **OT cybersecurity reviewer:** assesses the integrity and security of relevant operational technology, data pathways, integrations and access.
- **AI/workflow owner:** maintains the approved purpose, system documentation, monitoring arrangements, version/change records, known limitations and vendor coordination.
- **Oversight lead / accountable owner:** ensures that oversight is resourced, competence is maintained, findings are acted on and unresolved gaps are visible to the asset owner.

The same individual may perform more than one function if competent and authorised, but the organisation must identify conflicts, independence requirements and situations where a second reviewer is necessary. A vendor's explanation can inform a review; it does not replace the operator's own competent assessment or transfer the asset owner's accountability.

## 4. Competence and authorisation

Training completion alone does not establish competence. The operator should define role-specific competence requirements and assess whether people can perform the actual oversight task in the environment where it occurs.

A competence profile may include:

- Site and asset knowledge, including relevant operating modes, constraints and abnormal conditions.
- Understanding of the AI system's intended use, input data, output meaning, limitations and known failure modes.
- Ability to recognise stale, missing, implausible or conflicting data.
- Ability to interpret uncertainty and performance information without treating a confidence score as a guarantee.
- Understanding of applicable engineering, safety, environmental, grid and cybersecurity procedures.
- Ability to challenge, reject, pause or escalate within the person's delegated authority.
- Familiarity with approved fallback processes and the limits of those processes.
- Ability to preserve relevant records and communicate clearly during abnormal conditions.

The asset owner should define how competence is assessed, who may authorise a person for the oversight role, how often it is refreshed and what triggers reassessment. Triggers may include a new model or feature, material system change, new asset type, changed operating procedure, incident, exercise finding or extended period without performing the task.

Do not assign oversight responsibility to a person who has not been assessed for the relevant task. Where no competent reviewer is available, follow the site's approved restriction, fallback and escalation arrangements rather than treating unattended approval as oversight.

## 5. Design the human-machine interaction for challenge

The information presented to a reviewer should support a decision, not simply encourage acceptance. For each use case, assess whether the interface makes the following visible and understandable:

- The decision being supported and the asset or process affected.
- The AI output and the time it was generated.
- Data source, data freshness and any missing or degraded inputs.
- Relevant uncertainty, confidence or prediction range, with a plain-language explanation of what the measure does and does not mean.
- Material assumptions, known limitations and out-of-distribution or low-reliability warnings where the system can identify them.
- Relevant operating limits, site constraints and conflicting evidence.
- Model, service and configuration version where needed for traceability.
- The available choices: accept, reject, defer, request more information or escalate, as appropriate to the approved workflow.
- The consequences of approval and the point at which an action becomes effective.
- A clear route to the applicable procedure and escalation contact.

Avoid interface patterns that make acceptance easier than rejection, conceal uncertainty, overload the user with low-value alerts or imply that an AI recommendation is an instruction. Reviewers should not be pressured to approve a recommendation solely to clear a queue or meet a productivity target.

## 6. Workload, attention and automation bias

Oversight is a human task performed under real operating conditions. It can fail when alert volumes are excessive, review time is inadequate, responsibilities are unclear, staffing is thin or users become over-reliant on system outputs.

For each use case, assess:

- Expected and peak alert/recommendation volume, including simultaneous events.
- Time needed for a competent review, cross-check and record.
- Shift coverage, handover arrangements, fatigue and competing duties.
- Whether a reviewer is responsible for too many systems or assets at once.
- The effect of repeated false alarms, low-value alerts and frequent model changes.
- Whether the interface or organisational culture encourages automation bias or discourages challenge.
- Whether the reviewer can obtain specialist support when the decision exceeds their competence.

Use practical safeguards: prioritise alerts by operational significance; suppress only through controlled and documented rules; monitor alert burden; provide clear handovers; rotate duties where appropriate; and review rejected, accepted and overridden recommendations for patterns. Do not measure oversight quality by approval rate or speed alone.

A high acceptance rate is not proof of accuracy. A high override rate is not automatically proof of poor oversight. Both require context and investigation.

## 7. Monitoring and review of oversight effectiveness

The asset owner should define a monitoring plan for each consequential AI-assisted decision. Monitoring should consider both the AI system's performance and the quality of the human oversight process.

Possible measures include:

- Output accuracy or error against an appropriate, independently established reference.
- Forecast error and calibration where relevant to the use case.
- False positive and false negative rates for alerts, with consequence-weighted review.
- Data freshness, missingness, integrity and coverage.
- Frequency and reasons for challenge, rejection, override, deferral and escalation.
- Cases where a reviewer accepted an output that later proved materially wrong.
- Cases where the AI output was correct but the workflow, interface or timing caused an operational problem.
- Alert volume, acknowledgement delay, review time and workload by shift or role.
- Competence status, training completion and authorisation currency.
- Open findings, overdue actions, repeat issues and effectiveness of corrective actions.

Choose measures that fit the decision. Do not treat a single aggregate accuracy score as sufficient for safety-related use. Define thresholds, owners, review frequency and actions when a threshold is breached. Where the ground truth is delayed or uncertain, state that limitation and use appropriate interim monitoring rather than presenting an incomplete measure as definitive.

Review the oversight arrangement after material model, data, integration, asset, staffing or procedure changes and following significant incidents, near misses, exercises or repeated overrides. The asset owner should set the review frequency according to consequence and operating context.

## 8. Independent checks and high-consequence decisions

Some decisions warrant a second competent reviewer, independent engineering check or formal technical approval. The requirement should be based on consequence, uncertainty, novelty, reversibility and the site's safety and engineering governance, not on a blanket rule that every AI output needs two signatures.

Define when independent review is required, who is qualified to provide it, what evidence they must examine and how disagreement is resolved. Examples that may warrant additional scrutiny include:

- Recommendations that could affect equipment integrity or an approved operating envelope.
- Maintenance prioritisation where a missed defect could have serious consequences.
- Decisions involving grid instructions, contractual operating limits or constrained operating conditions.
- AI-supported safety or environmental alerts.
- A material change in model behaviour or an output outside the system's validated operating context.
- Any use case with autonomous or near-autonomous action pathways.

Where reviewers disagree, the system must not resolve the disagreement by defaulting to the AI output. Use the site's engineering, operational and safety authority route. Record the unresolved issue and the decision made by the authorised person.

## 9. Oversight exercises and assurance

Exercise the oversight process in an approved offline, simulated, sandbox or digital-twin environment, or another non-operational arrangement approved by the relevant engineering and operational authorities. Do not introduce test faults, disable protections, alter control settings or interrupt live generation or grid operations to test a governance process.

Exercises should test whether a reviewer can:

- Explain what decision the AI output supports and what it does not authorise.
- Identify stale, incomplete, contradictory or implausible input data.
- Interpret the output and its uncertainty without overstating reliability.
- Challenge or reject an unsuitable recommendation.
- Identify when engineering, safety, operational or OT cybersecurity expertise is required.
- Use the correct workflow pause and escalation route within delegated authority.
- Apply the approved fallback and explain its limitations.
- Record the decision and preserve evidence.
- Recognise when a workflow must remain restricted pending formal resumption approval.

Record the scenario, test boundary, participants, expected behaviour, observed behaviour, evidence, gaps, owner and due date. Exercise findings should feed into training, interface design, system changes and the escalation process.

## 10. The artifact: Human Oversight Plan and Assurance Register

Complete one entry for each Decision ID. If the same oversight arrangement is proposed for several decisions, document why their consequences, autonomy, context and reviewer competence are sufficiently similar.

| Decision ID | AI purpose / autonomy | Oversight task and frequency | Primary reviewer / deputy | Required competence / authorisation | Information visible to reviewer | Challenge / intervention route | Independent check trigger | Monitoring measure / threshold | Evidence reference / review date |
|---|---|---|---|---|---|---|---|---|---|
| REN-001 | Solar generation forecast / | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-002 | Wind generation forecast / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-003 | Solar plant underperformance alert / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-004 | Wind turbine condition / maintenance recommendation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-005 | Inverter or turbine operating recommendation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-006 | Battery charge / discharge recommendation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-007 | Grid export / constraint recommendation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-008 | Maintenance prioritisation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-009 | Safety or environmental alert / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-010 | OT cybersecurity alert prioritisation / | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |

### Oversight event record

Use this record for a material challenge, rejection, override, missed alert, review failure, exercise finding or other event that requires investigation. Use the stable Decision ID and assign a Case ID when the event enters the formal escalation or incident process.

| Field | Record |
|---|---|
| Decision ID / Case ID (if applicable) | Unknown (owner: Decision accountable owner) |
| Site / asset / process | Unknown (owner: Decision accountable owner) |
| Date, time and shift | Unknown (owner: Authorised site operator) |
| AI system, model and configuration version | Unknown (owner: AI / service owner) |
| Output and relevant input/data status | Unknown (owner: AI / service owner) |
| Reviewer and authorisation status | Unknown (owner: Oversight lead / competent reviewer) |
| Review performed and evidence considered | Unknown (owner: Decision accountable owner) |
| Decision: accepted / rejected / deferred / challenged / escalated | Unknown (owner: Oversight lead / competent reviewer) |
| Rationale and relevant operating context | Unknown (owner: Decision accountable owner) |
| Intervention or escalation route used | Unknown (owner: Oversight lead / competent reviewer) |
| Outcome and any operational consequence | Unknown (owner: Decision accountable owner) |
| Evidence references | Unknown (owner: Decision accountable owner) |
| Follow-up action, owner and due date | Unknown (owner: Asset owner / delegated executive) |
| Review / closure approval | Unknown (owner: Asset owner / delegated executive) |

### Oversight exercise record

| Field | Record |
|---|---|
| Exercise ID / date | Unknown (owner: Decision accountable owner) |
| Decision ID(s) tested | Unknown (owner: Decision accountable owner) |
| Approved test environment and boundary | Unknown (owner: HSE / safety authority) |
| Scenario and expected behaviour | Unknown (owner: Decision accountable owner) |
| Participants and roles | Unknown (owner: Decision accountable owner) |
| Observed decisions and interventions | Unknown (owner: Oversight lead / competent reviewer) |
| Escalation / fallback route followed | Unknown (owner: Authorised site operator) |
| Evidence retained | Unknown (owner: Decision accountable owner) |
| Findings and risk significance | Unknown (owner: Decision accountable owner) |
| Corrective action, owner and due date | Unknown (owner: Asset owner / delegated executive) |
| Retest requirement and closure evidence | Unknown (owner: Decision accountable owner) |

**Decision ID** identifies the recurring decision type. **Case ID** identifies a specific escalation or incident. **Evidence references** point to source records such as AI outputs, telemetry, model/configuration versions, review logs, training/authorisation records, exercise results or work orders. Keep these identifiers consistent with Documents 01 and 02 and the incident process in Document 05.

## 11. Review, assurance and unresolved gaps

The accountable owner should review the Human Oversight Plan at a defined interval and after material changes to the AI system, asset, operating context, staffing, procedures or risk profile. Review whether named reviewers remain competent and authorised, whether workload assumptions remain realistic, whether intervention routes work and whether monitoring thresholds still reflect operational consequences.

An oversight plan is not complete if it names a reviewer but omits competence, authority, workload, information or evidence. Mark missing information **unknown**, assign a named owner and due date, and define any necessary restriction pending resolution.

## 12. Competence and authorisation matrix

A role title or completion of generic AI training is not sufficient evidence of competence. For each Decision ID, define the knowledge and authorisation needed to review the AI output and decide whether it can be used.

| Competence area | Evidence to define locally |
|---|---|
| Operational context | Knowledge of the asset, process, operating regime, constraints and applicable site procedures |
| Technical domain | Relevant solar, wind, storage, grid, maintenance, safety or cybersecurity knowledge |
| AI literacy | Understanding of intended use, limitations, uncertainty, common failure modes and appropriate reliance |
| Data awareness | Ability to recognise stale, missing, implausible, misaligned or out-of-range inputs |
| Challenge and intervention | Demonstrated ability to question, reject, override or escalate before the decision takes effect |
| Authority | Current appointment, delegation, access rights and limits for the decision being reviewed |
| Incident readiness | Knowledge of reporting, evidence capture, fallback and escalation arrangements |

The Human Oversight Plan should identify the required competence, evidence source, authorising manager, refresher or reassessment interval, deputy arrangements and any restrictions. Competence should be assessed through role-specific scenarios or observed practice where consequence warrants it. Training attendance alone does not demonstrate practical competence.

## 13. Oversight service expectations and capacity

For each consequential AI-assisted decision, specify the maximum review window and response expectation based on the operational context. Define how the process behaves when the reviewer is unavailable, overloaded, fatigued, interrupted or unable to complete the review in time.

The design must not assume that a human can intervene if the action occurs before the review is completed. Where no competent reviewer is available within the approved window, the workflow must follow a documented safe fallback or remain pending/restricted as defined by the asset owner's approved procedure.

The organisation should assess:

- Number and complexity of alerts per shift and per reviewer.
- Concurrent alarms and competing operational duties.
- Shift handover and continuity of case ownership.
- Out-of-hours and low-staffing periods.
- Fatigue, time pressure, alert habituation and interruption.
- Language, accessibility and interface usability.
- Whether the reviewer can obtain independent operational context before the decision deadline.

Do not set a universal response time in this framework. The asset owner must approve time limits by decision type and site context, document the rationale and test that staffing and workflow design can meet them.

## 14. Challenge, override and independent verification

For each Decision ID, define the challenge route and record what happens when the human reviewer disagrees with the AI output. The reviewer must not be penalised for a justified challenge or escalation made in good faith.

Define when independent verification is required. Examples include a second trusted data source, physical inspection, engineering calculation, established operational measurement, approved forecast comparator or specialist review. The verification method must be appropriate to the decision and must not introduce an unsafe delay.

Monitor patterns rather than treating override rates as a simple performance score:

- Frequent overrides may indicate model degradation, poor fit, weak data or changing operating conditions.
- Very rare overrides may indicate strong performance, but may also indicate automation bias, lack of competence, poor interface design or insufficient challenge authority.
- Repeated acceptance without review may indicate that the nominal human approval is not meaningful.
- Repeated rejection should trigger review of model purpose, thresholds, user training and workflow design.

Investigate these patterns with case samples and operator feedback. Do not set an arbitrary target to minimise or maximise overrides.

## 15. Oversight effectiveness measures

For each material use case, define measures with an owner, denominator, reporting period, evidence source and threshold for review. Potential indicators include:

| Measure | What it tests |
|---|---|
| Decisions reviewed within approved window | Whether oversight is timely |
| Decisions with complete reviewer and evidence records | Whether review is traceable |
| Challenge and override rate by use case and operating regime | Whether challenge is occurring and where model fit may be weak |
| Cases where reviewer lacked necessary information or authority | Whether oversight is meaningful |
| Missed, delayed or unacknowledged alerts | Whether the process is operationally usable |
| Repeat errors after a prior challenge | Whether corrective action is effective |
| Competence and authorisation currency | Whether reviewers remain qualified for the role |
| Shift periods without qualified cover | Whether oversight capacity is sustainable |
| Independent verification exceptions | Whether required checks are consistently performed |

No single metric proves effective oversight. Review quantitative indicators alongside sampled decisions, exercises, interviews and incident findings. A target of zero overrides is inappropriate because it may suppress legitimate challenge.

## 16. Oversight exercise design and evidence

Use approved tabletop, simulated, offline or otherwise authorised non-operational exercises to test whether reviewers can:

- Identify an output outside the approved use or operating envelope.
- Recognise stale, missing, implausible or conflicting data.
- Interpret uncertainty and model limitations.
- Challenge, reject or escalate an inappropriate recommendation.
- Identify when the workflow must be restricted or paused under the approved process.
- Find the correct operational, engineering, safety or OT cybersecurity authority.
- Use the approved fallback and preserve the required evidence.
- Manage shift handover and unresolved cases.

Record scenario, objectives, participants by role, expected actions, observed actions, timing, gaps, corrective action owner and retest evidence. Exercises must not inject faults into live plant, alter live controls, disable safeguards or interrupt generation.

## 17. Human Oversight Plan additional fields

Add the following to the existing plan and assurance register:

| Field | Required entry |
|---|---|
| Decision ID / system | Link to the approved inventory |
| Required competence | Role-specific knowledge and demonstrated capability |
| Authorisation evidence | Appointment, delegation, access and limits |
| Review window | Approved local time expectation and rationale |
| Cover arrangement | Primary, deputy, shift and out-of-hours coverage |
| Independent verification | Trigger, method, source and verifier |
| Challenge route | How to reject, override, pause or escalate |
| No-review fallback | Approved behaviour if reviewer is unavailable or late |
| Workload assessment | Alert load, competing duties, fatigue and shift assumptions |
| Effectiveness measures | Definitions, owner, reporting period and thresholds |
| Exercise evidence | Scenario, outcome, actions and retest |
| Review triggers | Incident, override pattern, model change, staffing change or operating-context change |

## Reference foundations

These sources provide governance and technical context; they do not certify this template or establish that a particular site is compliant.

- National Institute of Standards and Technology (NIST), *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (2023). The framework's Govern, Map, Measure and Manage functions provide a risk-management structure for AI systems across their lifecycle. https://www.nist.gov/itl/ai-risk-management-framework
- NIST, *Artificial Intelligence Risk Management Framework: Playbook*. Practical suggested actions supporting use of the AI RMF. https://airc.nist.gov/airmf-resources/playbook/
- NIST, *Guide to Operational Technology (OT) Security*, SP 800-82 Rev. 3 (2023). Provides OT security guidance while recognising operational performance, reliability and safety requirements. https://csrc.nist.gov/pubs/sp/800/82/r3/final
- International Society of Automation, *ISA/IEC 62443 Series of Standards*. A standards series addressing cybersecurity for industrial automation and control systems across relevant lifecycle roles. https://www.isa.org/standards/isa-62443-series-of-standards

The operator should verify current editions, jurisdictional applicability and relevant sector requirements before adoption. This document is a practical governance resource, not a legal opinion, engineering design, safety case, certification or guarantee of regulatory compliance.
