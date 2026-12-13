# Renewable Energy AI Decision Inventory

An energy operator cannot govern AI-assisted operations if it cannot identify which operational decisions AI influences. A list of software licences is not enough. The inventory must start with the decision, the physical asset or process affected, and the people who retain authority.

A forecasting model that informs a shift supervisor is not equivalent to a system that can issue a control command. Both may use AI, but their operational consequences and required controls are different.

## 1. Inventory decisions, not just technology

For every AI-assisted operational decision, assign a stable Decision ID. Record the decision in plain language and identify where it occurs: site, control room, engineering function, trading desk, maintenance team or central operations.

Include third-party platforms, embedded vendor features, optimisation services and AI functions introduced through software updates. Do not assume a system is outside the inventory because the vendor calls it analytics, automation or optimisation rather than AI.

## 2. Decision domains to examine

Use these domains as prompts, not as an assertion that every operator uses AI in each area.

- **Generation forecasting:** solar irradiance, wind speed, expected output, forecast uncertainty and forecast revisions.
- **Plant and asset performance:** performance ratio, availability, underperformance detection, curtailment analysis and operational optimisation recommendations.
- **Predictive maintenance:** anomaly detection, fault prediction, inspection prioritisation, component life estimates and maintenance scheduling.
- **Wind operations:** turbine condition monitoring, pitch/yaw recommendations, vibration analysis and weather-related operating recommendations.
- **Solar operations:** inverter and string performance, soiling detection, thermal anomaly identification, tracker optimisation and inspection prioritisation.
- **Storage and flexibility:** battery state-of-health estimates, charge/discharge recommendations, degradation forecasting and dispatch optimisation.
- **Grid interaction:** export forecasts, congestion or constraint analysis, reactive power recommendations, demand response and grid-service participation.
- **Energy markets and commercial operations:** price forecasts, bidding support, imbalance exposure and portfolio optimisation.
- **Health, safety and environment:** computer-vision alerts, access monitoring, environmental monitoring and worksite risk identification.
- **Cybersecurity and OT support:** anomaly detection, alert prioritisation and AI-assisted analysis of operational technology events.

## 3. What every inventory entry must capture

1. **Decision identity:** Decision ID, plain-language decision, site, asset, process and operational context.
2. **AI function:** model or service, vendor, version, integration points, data sources and system owner.
3. **Autonomy level:** information or detection only; recommendation; action prepared for human approval; or autonomous action. Describe the actual technical pathway, not the intended policy.
4. **Operational consequence:** potential effect on personnel safety, equipment integrity, generation availability, grid stability, environmental obligations, revenue and contractual commitments.
5. **Risk assessment:** operator-defined impact and likelihood, including credible worst-case consequences, uncertainty, reversibility and scale. Record the method used.
6. **Human authority:** named accountable owner, competent operator or engineer, deputy, who can challenge or stop the workflow, and where the authority is enforced.
7. **Engineering and safety boundary:** affected control system or asset, relevant operating limits, interlocks, protection functions, permit-to-work or safety procedures, and whether AI is technically prevented from bypassing them.
8. **Evidence and monitoring:** input/output logs, telemetry, model and configuration versions, timestamps, operator actions, retention period, monitoring owner and evidence reference.
9. **Lifecycle and change:** commissioning or validation status, last review, next review, vendor update process and triggers for reassessment.

## 4. Autonomy must be described accurately

| Level | Description | Inventory question |
|---|---|---|
| A0: Information | AI detects, summarises or predicts; no action is initiated | Who interprets the information and what do they do with it? |
| A1: Recommendation | AI proposes an operational or commercial action | Who evaluates the recommendation against operating context? |
| A2: Human-authorised action | AI prepares or stages an action; an authorised person approves execution | What exactly does the person approve, and can they stop it before execution? |
| A3: Autonomous action | AI or an integrated system can initiate or modify an action without case-by-case human approval | What engineering, safety, cybersecurity and operational assurance permits this, and what independent limits apply? |

These labels describe the decision pathway, not a safety rating. A0 or A1 can still create serious harm if people rely on inaccurate information. A2 is not safe merely because an approval step exists. A3 requires explicit engineering assessment and authorisation by the asset owner; this inventory does not grant permission for autonomous control.

## 5. Where to look

Walk the operational lifecycle: forecasting and scheduling, control-room procedures, plant monitoring, maintenance planning, field inspections, contractor systems, trading and dispatch interfaces, OT security monitoring, vendor support and software update processes. Ask operators and engineers what recommendations they actually use, what they ignore, and what workarounds have emerged.

## 6. Review and unknowns

Review the inventory at least quarterly as a proposed baseline, and sooner after a material change to the model, asset, control pathway, vendor, operating procedure, incident or risk profile. The asset owner should set the final review interval according to consequence and applicable requirements.

A missing field must be marked **unknown**, assigned to a named owner and given a due date. Do not interpret a blank as evidence that no AI is present, no control exists or no risk applies.

## 7. AI system classification and capability profile

Classify the technology by what it does and what it can technically access, not by the supplier's product label. A system may fit more than one category.

| Classification | Typical function | Inventory implication |
|---|---|---|
| Conventional automation / rules engine | Executes predefined logic without a learned model | Record where it materially interacts with or is combined with AI; do not mislabel ordinary automation as AI |
| Predictive or statistical model | Forecasts output, detects anomalies, estimates condition or predicts failure | Record model type, target, horizon, validation basis and operating limits |
| Optimisation / decision support | Ranks options or recommends schedules, maintenance or dispatch | Record objective function, constraints, trade-offs and decision authority |
| Computer vision / sensor fusion | Interprets images, video or combined sensor streams | Record sensor coverage, environmental limitations, false-alert handling and privacy implications |
| Generative AI assistant | Produces summaries, explanations, reports or recommendations | Record source grounding, retrieval scope, output review, data exposure and hallucination controls |
| AI agent / tool-using system | Can call tools, read or write records, trigger workflows or delegate tasks | Record each tool, permission, action boundary, approval gate, logging and stop mechanism |
| Hybrid AI and control workflow | AI output is connected to conventional automation or operational interfaces | Map the full end-to-end pathway, including every interface and point at which a physical or commercial consequence could arise |

For each system, record its capability profile:

- **Read:** systems, records, telemetry or data it can access.
- **Recommend:** decisions or actions it can propose.
- **Write:** records, schedules, tickets, configurations or commands it can change.
- **Execute:** actions it can initiate without a further human approval.
- **Trigger:** downstream systems, agents, workflows or people it can activate.
- **Delegate:** whether it can invoke another model, agent, supplier service or tool.

A system's autonomy classification must reflect the highest consequential capability in the actual deployed pathway. A nominally advisory model connected to an agent that can execute actions must not be recorded as advisory only.

## 8. Common risk assessment method

Use one documented assessment method across the inventory and linked governance records. This is a qualitative decision aid, not a universal engineering risk matrix or a replacement for the organisation's safety, asset, cyber or enterprise risk methods.

Assess at least these consequence dimensions separately:

- Personnel health and safety; environmental harm.
- Equipment integrity, availability and asset life.
- Grid reliability, compliance with instructions and system services.
- Generation, revenue, market exposure and contractual commitments.
- Cybersecurity, data integrity, privacy and confidentiality.
- Human factors, workforce impact and public or community consequences.

For each dimension, record:

1. **Impact:** Low, Moderate, Major or Severe, using site-approved definitions and examples.
2. **Likelihood or exposure:** Rare, Unlikely, Possible, Likely or Frequent, using the operator's approved risk language and evidence.
3. **Uncertainty:** Low, Moderate or High, including limitations in data, model behaviour, operating conditions and causal understanding.
4. **Reversibility:** whether the decision can be safely reversed, and the time and authority required.
5. **Scale:** one component, one site, multiple sites, portfolio or grid-facing consequence.
6. **Existing controls:** preventive, detective, mitigative and recovery controls, with evidence of effectiveness.
7. **Residual risk:** the remaining risk after controls, recorded by dimension and with rationale.

Do not average unlike consequences into one reassuring score. A low commercial impact must never offset a severe safety or grid consequence. Where an organisation uses a numeric matrix, retain the dimension-level assessment and document the matrix, thresholds, assumptions and approval authority.

Risk acceptance must follow the organisation's approved delegation and risk appetite. No business owner may accept a risk that belongs to a statutory, safety, engineering, grid or other non-delegable authority. Where uncertainty is high or evidence is insufficient, record the risk as unresolved and restrict the use case until the designated authority decides what evidence or controls are required.

The E1–E4 categories in Document 02 classify escalation urgency and response. They are not substitutes for this use-case risk assessment.

## 9. Model, data and use-case assurance profile

Every material AI use case should have an assurance record proportionate to its consequence and autonomy. At minimum, capture:

| Assurance area | Minimum evidence |
|---|---|
| Intended use | Approved purpose, users, decisions supported, operating context and prohibited uses |
| Model provenance | Provider/developer, model family, version or release identifier, hosting/deployment location where known, dependencies and material limitations |
| Data provenance | Source owner, collection method, rights/permissions, lineage, transformations, labels, time coverage and known limitations |
| Data quality | Completeness, validity, accuracy, timeliness, calibration status, time synchronisation, missingness and outlier treatment |
| Validation design | Training/validation/test separation where applicable, representative operating conditions, baseline comparator, independent review and documented acceptance criteria |
| Performance | Use-case-specific metrics, uncertainty, error distribution, false positives/negatives and performance by relevant operating regime |
| Robustness | Behaviour under missing, stale, noisy, corrupted, unusual or out-of-distribution inputs |
| Human factors | Whether users understand the output, limitations, uncertainty and required action boundaries |
| Monitoring | Named owner, thresholds, data/model drift indicators, alert route, review cadence and evidence source |
| Release decision | Approver, residual risk, restrictions, effective date, rollback/reversion plan and next review |

Acceptance criteria must be set before validation results are reviewed, not retrofitted to make a model appear successful. Compare performance against a documented baseline or current operational method. Select metrics appropriate to the decision: for example, forecast error by horizon and weather regime; event-detection sensitivity and false-alarm burden; or maintenance prioritisation quality and lead time. A single aggregate accuracy figure is not sufficient for a high-consequence use case.

For solar applications, consider irradiance sensor quality and calibration, soiling, shading, bifacial effects, temperature, tracker state, inverter/string data, missing measurements and time alignment. For wind applications, consider turbine operating regime, wind and wake conditions, icing where relevant, vibration/condition-monitoring data, curtailment, sensor health and turbine-specific differences. For storage, include state-of-charge/state-of-health estimation uncertainty, degradation, thermal and operating-envelope constraints, and approved battery management boundaries. For grid-facing and commercial forecasts, record horizon, update frequency, uncertainty, curtailment, grid instructions, market rules and the human decision owner.

## 10. OT and AI integration boundary

For each connection between an AI service and operational technology, record an approved architecture reference and data-flow description. The inventory should identify:

- Source and destination systems, interface owner and business/operational purpose.
- Whether the connection is read-only, write-capable, command-capable or capable of triggering a downstream action.
- Network zones, conduits, gateways and trust boundaries as defined by the site's OT security architecture.
- Authentication, authorisation, least privilege, service identities and credential ownership.
- Remote access, supplier access, logging, monitoring and revocation arrangements.
- Data filtering, validation, time synchronisation and handling of loss or corruption.
- Whether AI components are separated from safety instrumented, protection, emergency shutdown and other safety-critical functions.
- The engineering, OT cybersecurity and operational approvals required before connection, modification or release.

Do not infer that a read-only interface is risk-free. Incorrect or compromised data can still influence consequential human decisions. Do not connect an AI service to write or control pathways merely because an interface technically permits it. Any such pathway requires a separate asset-owner engineering and safety assessment, documented authorisation and applicable site controls. This inventory does not grant that authorisation.

## 11. Lifecycle gates and reassessment triggers

Apply documented governance gates before procurement or development, before pilot use, before operational deployment, after material change, during operation, and before retirement. The depth of review should be proportionate to consequence, autonomy, exposure and uncertainty.

A material change includes a change to model weights or provider model version, prompt or agent instructions where they affect behaviour, tools or permissions, training or retrieval data, sensor or data pipeline, interface, hosting, operating envelope, decision objective, autonomy, supplier/subcontractor, or intended use.

A material change must trigger an impact assessment before release. Reassess the Decision Inventory, risk assessment, validation evidence, oversight plan, supplier controls and escalation route. Record who approved the change and the evidence supporting release. Emergency changes must follow the operator's controlled emergency-change process and receive retrospective review within the locally defined period.

## 12. Decision Inventory assurance fields

Add these fields to the existing register or maintain them in a linked controlled record:

| Additional field | Required entry |
|---|---|
| System classification | Predictive, optimisation, vision, generative, agentic, hybrid or other |
| Capability profile | Read / recommend / write / execute / trigger / delegate |
| Intended and prohibited use | Approved purpose and explicit boundaries |
| Risk assessment reference | Dimension-level impact, likelihood/exposure, uncertainty, reversibility and residual risk |
| Data lineage / quality reference | Source, owner, quality checks, calibration and time synchronisation |
| Model assurance reference | Validation plan, baseline, metrics, acceptance criteria and evidence |
| OT integration reference | Architecture/data-flow record, interface and access capability |
| Lifecycle gate status | Procurement, pilot, deployment, material change, periodic review or retirement |
| Change approval reference | Change request, impact assessment, test evidence and release approval |
| Assurance status | Approved, conditionally approved, restricted, suspended, or not assessed |

A status of conditionally approved must include conditions, owner, due date, expiry/review date and consequences if the condition is not met. A missing assurance record is not evidence of successful validation.

## The artifact: Renewable Energy AI Decision Inventory Register

Use one row per decision type. Maintain stable Decision IDs across the escalation, oversight, accountability and incident documents.

| Decision ID | Decision / site / asset | AI system, vendor and version | Autonomy level | Operational consequence / risk | Human authority / deputy | Engineering and safety boundary | Monitoring / evidence reference | Last / next review |
|---|---|---|---|---|---|---|---|---|
| REN-001 | Solar generation forecast | Unknown (owner: AI / service owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Oversight lead / competent reviewer) | Unknown (owner: HSE / safety authority) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-002 | Wind generation forecast | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-003 | Solar plant underperformance alert | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-004 | Wind turbine condition / maintenance recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-005 | Inverter or turbine operating recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-006 | Battery charge / discharge recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-007 | Grid export / constraint recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-008 | Maintenance prioritisation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-009 | Safety or environmental alert | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-010 | OT cybersecurity alert prioritisation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |

**Decision ID** identifies the recurring decision type. A **Case ID** identifies a specific escalation or incident. An **evidence reference** points to source records such as telemetry, event logs, work orders, model outputs or configuration records.

This inventory is the foundation for the four documents that follow. If an operator cannot identify the decision, the asset and the authority path, it cannot demonstrate that the AI-assisted activity is under operational control.
