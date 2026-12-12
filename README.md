# Renewable Energy AI Governance and Operational Oversight

> Energy operators do not need another document telling them that responsible AI matters. They need practical controls that show where AI influences operations, who retains authority, how risks are managed, and what happens when the system fails.

This repository provides a practical framework for governing AI-assisted decisions in renewable energy generation and operations. It is organised as one scope document and five operational documents, supported by reusable registers, decision records and assurance checks. Its initial scope covers solar and wind generation, forecasting, asset management, predictive maintenance, grid interaction, operational safety and the boundary between AI applications and operational technology (OT).

The framework is designed for energy executives, asset owners, plant and control-room operators, engineering and maintenance leaders, risk and safety professionals, cybersecurity teams, and technology partners.

## Framework documents

The framework comprises the scope and design document plus five operational documents. Each operational document includes a practical register, matrix, checklist or operational record.

0. [Framework Design and Scope](docs/00-framework-design-and-scope.md): purpose, boundaries, document logic, identifier conventions and reference approach.

1. [Renewable Energy AI Decision Inventory](docs/01-renewable-energy-ai-decision-inventory.md): identify the operational decisions AI influences, the asset and process affected, autonomy level, risk, human authority and accountable owner.
2. [AI Escalation and Operational Authority](docs/02-ai-escalation-and-operational-authority.md): define triggers, severity, who can challenge or suspend an AI-assisted workflow, escalation routes and operational fallback.
3. [Human Oversight and Safety Assurance](docs/03-human-oversight-and-safety-assurance.md): establish competent review, monitoring, intervention rights, sampling and workload requirements.
4. [Operational Accountability](docs/04-operational-accountability.md): assign a named owner for each decision, document engineering and operational authority, define deputy arrangements and clarify vendor responsibilities.
5. [AI Incident and Recovery Management](docs/05-ai-incident-and-recovery-management.md): contain harm, preserve evidence, coordinate operations and cybersecurity response, use safe fallback, test recovery and authorise resumption.

## How to use the framework

Start with the operational decision, not the software catalogue. Identify the decision and asset; establish the AI autonomy level; define who can challenge or stop the workflow; set competent oversight; and record the owner, evidence and recovery conditions.

A **Decision ID** identifies a recurring type of operational decision. A **Case ID** identifies a specific escalation or incident. Evidence references identify underlying logs, telemetry, model/configuration versions, work orders or records. Keep these identifiers consistent across the documents.

**The rule across the set: a blank is not evidence. Mark unknown, assign an owner and a due date.**

## A critical boundary

This framework does not authorise an AI system to control generation equipment, protection systems, inverters, turbines, substations, dispatch or grid operations. Any control action remains subject to the asset owner's engineering governance, safety case, grid code, operating procedures, protection design, cybersecurity requirements and applicable law. AI autonomy must be explicitly identified and assessed; a human approval screen is not proof that an action is safe or technically reversible.

## About

This work is developed by Nasir Rahman, an independent advisor on AI governance and human oversight. It draws on leadership experience across renewable energy, retail and digital operations in Pakistan, the GCC and the UK, including work associated with G Power Plant and Satron Power.

Writing at [nasirrehmanshaikh.com](https://nasirrehmanshaikh.com) and [n-consultancy.blogspot.com](https://n-consultancy.blogspot.com), and on X at [nasirrehman215](https://x.com/nasirrehman215).

## Reference foundations

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), including Govern, Map, Measure and Manage. NIST has announced work on an AI RMF profile for trustworthy AI in critical infrastructure.
- [ISA/IEC 62443 series](https://www.isa.org/standards/isa-62443-series-of-standards), addressing cybersecurity of industrial automation and control systems across their lifecycle.
- [NIST SP 800-82 Rev. 3: Guide to Operational Technology Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final), addressing OT security while recognising performance, reliability and safety requirements.

**Reference status checked 13 December 2026:** NIST's AI RMF 1.0 remains a published reference point, while NIST has released an initial public draft of its successor, the Super Intelligence Risk Management Framework (SI RMF) 2.0, on 9 December 2026. The draft is not a final publication. NIST's Trustworthy AI in Critical Infrastructure Profile remains in development. NIST SP 800-82 Rev. 3 remains the final published OT security guide while Rev. 4 is in draft. Recheck official publication pages before adoption or future revision. These developments do not automatically change the framework's controls or establish regulatory obligations.

## Scope and use

The repository is a governance and operational-assurance framework, not an engineering implementation specification. It does not prescribe control-system settings, plant operating limits, universal severity thresholds or universal response times. Site-specific roles, thresholds, approval routes, evidence retention and fallback arrangements must be completed by the asset owner and competent authorities.

These are practical working resources, not a certification scheme, engineering design, safety case, legal opinion or guarantee of regulatory compliance. Operators must adapt them to their assets, grid connections, operating model, contracts, safety management system and applicable national requirements. Competent engineering, operations, safety and cybersecurity personnel should review them before adoption.

Released under the MIT License.
