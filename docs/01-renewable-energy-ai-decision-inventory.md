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

## The artifact: Renewable Energy AI Decision Inventory Register

Use one row per decision type. Maintain stable Decision IDs across the escalation, oversight, accountability and incident documents.

| Decision ID | Decision / site / asset | AI system, vendor and version | Autonomy level | Operational consequence / risk | Human authority / deputy | Engineering and safety boundary | Monitoring / evidence reference | Last / next review |
|---|---|---|---|---|---|---|---|---|
| REN-001 | Solar generation forecast |  |  |  |  |  |  |  |
| REN-002 | Wind generation forecast |  |  |  |  |  |  |  |
| REN-003 | Solar plant underperformance alert |  |  |  |  |  |  |  |
| REN-004 | Wind turbine condition / maintenance recommendation |  |  |  |  |  |  |  |
| REN-005 | Inverter or turbine operating recommendation |  |  |  |  |  |  |  |
| REN-006 | Battery charge / discharge recommendation |  |  |  |  |  |  |  |
| REN-007 | Grid export / constraint recommendation |  |  |  |  |  |  |  |
| REN-008 | Maintenance prioritisation |  |  |  |  |  |  |  |
| REN-009 | Safety or environmental alert |  |  |  |  |  |  |  |
| REN-010 | OT cybersecurity alert prioritisation |  |  |  |  |  |  |  |

**Decision ID** identifies the recurring decision type. A **Case ID** identifies a specific escalation or incident. An **evidence reference** points to source records such as telemetry, event logs, work orders, model outputs or configuration records.

This inventory is the foundation for the four documents that follow. If an operator cannot identify the decision, the asset and the authority path, it cannot demonstrate that the AI-assisted activity is under operational control.
