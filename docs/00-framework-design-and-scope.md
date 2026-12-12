# Framework Design and Scope

## Purpose

This framework translates AI governance into practical operational controls for renewable energy generation and operations. It is organised around the decisions AI influences, the people with authority over those decisions, the oversight that checks them, the owners who answer for them and the response when controls fail.

It is an independent practitioner resource for asset owners and operators. It is not a technical control-system design, a safety case, a certification scheme or a substitute for statutory and grid-code obligations.

## Initial scope

The first edition focuses on solar and wind generation and associated operational interfaces: generation and weather forecasting; asset performance and condition monitoring; predictive maintenance and inspection prioritisation; plant optimisation recommendations; storage and flexibility recommendations where connected to renewable assets; grid interaction and commercial forecasting; operational safety and environmental monitoring; and OT cybersecurity monitoring and vendor-supported AI services.

The framework does not presume that every listed use case is deployed at every site.

## Five-document logic

1. **Inventory:** what operational decision AI influences, where, with what autonomy and consequence.
2. **Escalation and authority:** who responds, who can challenge or stop the workflow, and what fallback applies.
3. **Human oversight:** who monitors, samples, examines and acts on findings, with competent staffing.
4. **Accountability:** one named accountable owner per decision, with documented deputy and specialist responsibilities.
5. **Incident and recovery:** how the operator contains harm, preserves evidence, communicates, investigates, tests and authorises resumption.

Each document ends with a practical artifact designed for adaptation by an operator.

## Non-negotiable operational boundary

The framework does not grant AI authority to control physical equipment or grid-connected processes. Any such use must be separately assessed and authorised through the asset owner's engineering, safety, OT cybersecurity and operational governance. Protection systems, interlocks, emergency shutdowns, grid-code compliance and statutory operating authority must not be weakened or bypassed by an AI workflow.

Human oversight must be meaningful and feasible. The person named as an approver must have competence, sufficient time, access to relevant information and a real ability to reject or stop the proposed action before it takes effect. An approval button alone is not proof of control.

## Identifier convention

- **Decision ID:** stable identifier for a recurring decision type, such as REN-001.
- **Case ID:** unique identifier for a specific escalation, incident or investigation.
- **Evidence reference:** identifier or location for underlying telemetry, logs, model/configuration versions, work orders, communications or test records.

Use these consistently across all five documents. Do not reuse a Decision ID as an incident Case ID.

## Reference approach

The framework uses standards and public guidance as reference points, not as claims of certification or automatic compliance. Applicability depends on asset type, jurisdiction, grid connection, system architecture, contracts and operating model. Reference status was checked on 13 December 2026; this is a dated snapshot, not a substitute for checking the issuing body's current publication page before adoption.

Initial foundations:

- NIST AI Risk Management Framework (AI RMF) 1.0 (2023), including Govern, Map, Measure and Manage. NIST published an initial public draft of the successor, the Super Intelligence Risk Management Framework (SI RMF) 2.0, on 9 December 2026. Treat that successor as a draft for consultation, not a final framework or an adopted requirement, unless and until NIST publishes a final version.
- NIST's Trustworthy AI in Critical Infrastructure Profile, which remains in development. Treat concept notes and development material as emerging guidance, not completed normative requirements.
- ISA/IEC 62443 series for industrial automation and control systems cybersecurity.
- NIST SP 800-82 Rev. 3 for operational technology security. Rev. 4 was in initial public draft status at the date of this review; do not cite the draft as a final publication.
- Applicable national electricity laws, grid codes, renewable energy regulations, occupational health and safety rules, environmental obligations and critical infrastructure requirements.

Before adoption, every standards reference must be rechecked for its current edition, exact scope and applicability. The dated status above should be refreshed during each formal framework review. No document should imply that a general AI governance framework overrides specialist engineering or safety requirements.

## Development principles

- Start with operational decisions, not vendor catalogues.
- Distinguish information, recommendation, human-authorised action and autonomous action.
- Treat personnel safety, equipment integrity, grid reliability and environmental impacts as first-order considerations.
- Preserve clear engineering and operational authority.
- Make human oversight workload-realistic and competence-based.
- Keep vendor responsibilities visible without outsourcing the asset owner's accountability.
- Treat unknowns as explicit actions: mark unknown, assign an owner and due date.
- Use worked operational examples to test whether each artifact can be completed and used.

## About the author

Developed by Nasir Rahman, independent advisor on AI governance and human oversight, drawing on leadership experience across renewable energy, retail and digital operations in Pakistan, the GCC and the UK.
