# Operational Accountability for Renewable Energy AI

AI governance in renewable energy requires more than assigning an owner to a software platform. It requires a clear account of who is answerable for the operational decision, who has authority to direct operations, who provides specialist assurance, who maintains the AI service and who can accept risk within the organisation's delegated governance.

A supplier may operate the model. An engineering team may validate an integration. A control-room operator may review a recommendation. These are different responsibilities. None should be confused with the asset owner's accountability for governing its assets, operating model and risk.

This document provides a practical accountability structure for renewable energy asset owners and operators. It aligns with the Decision Inventory, Escalation and Operational Authority, and Human Oversight documents. It does not create statutory authority, replace site procedures or transfer legal duties between parties.

## 1. The accountability principle

**Every AI-assisted operational decision must have one clearly identified accountable owner within the asset owner's governance.** That owner is answerable for ensuring that the decision has an approved purpose, appropriate controls, competent oversight, defined escalation, evidence and periodic review.

This does not mean that one person personally performs every task or assumes every specialist duty. Nor does it override statutory roles, grid instructions, engineering sign-off, safety responsibilities or the authority of the person directing plant operations. It means the organisation can identify who is accountable for ensuring the decision is governed and that unresolved risks reach the correct authority.

Keep these concepts separate:

- **Accountability:** who is answerable for ensuring the decision is governed and that required controls, resources and escalation exist.
- **Operational authority:** who is authorised under site procedures to direct operational activity and make relevant plant decisions.
- **Engineering authority:** who is competent and authorised to assess and approve engineering matters within the organisation's technical governance.
- **Safety authority:** who performs the designated safety functions and escalations under the site's safety management system.
- **OT cybersecurity authority:** who directs or coordinates assessment and response for cybersecurity matters affecting operational technology.
- **Execution responsibility:** who performs a defined task, such as reviewing an output, maintaining a model, validating data or recording an intervention.
- **Supplier responsibility:** what a vendor or service provider must deliver under contract, technical documentation, service levels and agreed security and incident obligations.

A single individual may hold more than one role in a smaller organisation, where competence, independence and formal delegation permit. The responsibilities must still be recorded separately. A title alone does not establish authority.

## 2. Accountability across the decision lifecycle

Accountability should be assigned before an AI-assisted decision is placed into operational use and maintained through its lifecycle.

| Lifecycle stage | Accountable owner ensures | Supporting responsibilities and evidence |
|---|---|---|
| Identify and propose | The use case has a defined operational purpose, scope and business owner | Proposal, intended users, affected site/asset, Decision ID and initial risk screening |
| Assess and approve | Consequences, autonomy, technical boundaries and required specialist reviews are assessed before use | Engineering, operational, safety, OT cybersecurity, legal/procurement input as relevant; documented approval and conditions |
| Procure and contract | Supplier capability, service boundaries, data handling, security, support and change obligations are assessed | Due diligence, contract schedule, service description, data terms, assurance evidence and exit provisions |
| Validate and commission | The system is tested for the approved use and its limitations are understood | Validation plan/results, acceptance criteria, configuration/version, integration checks and release approval |
| Operate and oversee | Competent people, monitoring, workload, intervention and escalation routes are available | Oversight plan, training/authorisation records, operational logs, monitoring results and review records |
| Change and maintain | Changes are assessed before they affect the approved purpose or operational pathway | Change request, impact assessment, revalidation, approvals, release and rollback record |
| Incident and recovery | Events are reported, contained, investigated and recovered under the approved authority structure | Case ID, evidence, decisions, corrective actions, recovery checks and resumption approvals |
| Retire or replace | Access, dependencies, records, data and operational reliance are safely closed or transferred | Retirement approval, data/record disposition, access revocation, dependency check and replacement assurance |

The accountable owner must ensure that each stage has a named responsible person and that approvals are obtained from the specialist authorities required by the risk and site governance.

## 3. Core roles and responsibilities

The organisation should adapt these role descriptions to its structure. The role names below are functional; they do not imply that every operator must create a separate department or appoint a new executive.

### Asset owner or delegated accountable executive

- Ensures the organisation has a governance route for AI-assisted operational decisions.
- Assigns accountable owners and approves the relevant delegation framework.
- Ensures material risks, unresolved control gaps and resource needs reach the appropriate executive or board-level authority.
- Accepts residual business risk only within documented authority and only where specialist, statutory and operational requirements permit.
- Ensures vendor arrangements do not obscure the organisation's own responsibilities.

### Decision accountable owner

- Owns the governance record for a specific Decision ID.
- Ensures purpose, scope, autonomy, consequence and risk are documented and current.
- Confirms that operational, engineering, safety and cybersecurity reviews have been obtained where required.
- Ensures competent oversight, escalation, fallback and monitoring are in place.
- Tracks findings, changes, incidents and review dates.
- Escalates matters beyond delegated authority rather than accepting them informally.

### Operational authority / site operations leader

- Retains the operational decision rights assigned by site procedures and applicable requirements.
- Ensures AI outputs are used only within approved operating arrangements.
- Confirms that operators understand the output's role and limitations.
- Coordinates operational response and use of approved fallback.
- Ensures that AI workflow pause or restriction is not confused with physical plant control.

### Engineering authority

- Reviews technical assumptions, equipment interfaces, operating limits and engineering implications.
- Determines the engineering assurance and testing required for the use case.
- Reviews material technical changes and supports return-to-service decisions within delegated authority.
- Ensures AI use does not bypass protection, interlocks, approved control design or engineering constraints.

### Safety authority

- Reviews relevant personnel, process and environmental safety implications.
- Ensures the AI-assisted workflow is considered within the site's safety management arrangements.
- Advises on safety-related restrictions, investigations and corrective actions.
- Confirms that safety duties and site emergency procedures are not displaced by AI outputs.

### OT cybersecurity authority

- Reviews relevant architecture, access, integrations, data pathways, monitoring and supplier connections.
- Coordinates assessment and response where an AI service or its dependencies may affect OT security.
- Ensures evidence is handled in accordance with approved security and incident procedures.
- Advises on security restrictions, remediation and technical conditions for reconnection or resumption.

### AI / technology service owner

- Maintains system purpose, technical documentation, model and configuration records, dependencies and service status.
- Coordinates performance monitoring, vendor support, updates and technical change control.
- Provides evidence needed by operational and specialist reviewers.
- Ensures the system's technical behaviour remains within the approved scope or escalates deviations.

### Procurement, legal, privacy and commercial functions

- Support due diligence and contractual controls appropriate to the use case.
- Review service commitments, data rights, confidentiality, retention, subcontracting, audit access, incident notification, liability, continuity and exit arrangements as relevant.
- Do not substitute commercial assurances for engineering, safety or cybersecurity approval.

### Supplier / vendor / integrator

- Delivers the contracted service and agreed technical, security, support and change obligations.
- Discloses material changes, limitations, incidents and dependencies in accordance with contract and agreed procedures.
- Provides documentation and evidence needed for operator assurance.
- Supports investigation and remediation within the agreed scope.
- Does not acquire the asset owner's operational authority or statutory responsibilities by supplying or operating the AI system.

## 4. Responsibility assignment matrix

Use the following as a starting point. Adapt it to the organisation's actual governance and delegation structure. R = performs the work; A = accountable for ensuring the activity is completed; C = consulted; I = informed. There should be one A for each activity in the adopted matrix. This administrative assignment does not override statutory appointments, required independent sign-off or site-specific decision rights.

| Activity | Asset owner / delegated executive | Decision accountable owner | Operational authority | Engineering authority | Safety authority | OT cyber authority | AI / service owner | Supplier |
|---|---|---|---|---|---|---|---|---|
| Approve governance and delegation framework | A | C | C | C | C | C | I | I |
| Register and scope a Decision ID | I | A | R | C | C | C | R | C |
| Assess operational consequence and risk | I | A | R | R | R | R | C | C |
| Approve engineering design / technical boundary | I | C | C | A/R | C | C | R | C |
| Approve operational use within site authority | I | C | A/R | C | C | C | R | I |
| Approve safety controls within safety governance | I | C | C | C | A/R | C | C | C |
| Approve OT cybersecurity controls | I | C | C | C | C | A/R | R | C |
| Establish human oversight and competence | I | A | R | C | C | C | R | C |
| Monitor AI service and manage technical changes | I | A | C | C | C | C | R | R |
| Decide use restriction / risk escalation | A when beyond delegation | R | R within authority | R within authority | R within authority | R within authority | C | I |
| Coordinate incident and recovery | I / A for material events as defined | A for decision governance | R for operational response | R for technical assessment | R for safety response | R for cyber response | R for service evidence | R under contract |
| Approve AI workflow resumption | As required by delegation | A for governance release coordination | Required approval within operational authority | Required approval within engineering authority | Required where safety affected | Required where cyber affected | R for technical evidence | C / R for contracted remediation |

Do not copy this matrix into a live operating procedure without checking local role names, delegations, independence requirements and statutory responsibilities. Where one person performs several functions, document the arrangement and any compensating review needed to avoid an unchecked conflict.

## 5. Delegation, deputies and decision limits

Every Decision ID must identify:

- The accountable owner by role and named individual in the controlled internal register.
- The primary operational authority and the authorised deputy or out-of-hours route.
- Required engineering, safety and OT cybersecurity authorities.
- The person authorised to pause or restrict the AI workflow under the approved procedure.
- The person who coordinates the technical evidence and vendor response.
- The authority required to accept residual risk, approve restricted use or authorise resumption.
- The applicable delegation limit and the procedure or instrument that grants it.

A deputy is not automatically authorised merely because the primary person is absent. The organisation must define the deputy's competence, scope, limits and activation conditions. If no authorised and competent person is available, the operator must use the approved restriction, fallback and escalation process.

Delegation must be explicit, current and accessible to relevant personnel. Do not rely on informal messages, assumed seniority or a vendor support contact as proof of authority.

## 6. Risk acceptance and non-delegable boundaries

Risk acceptance must follow the asset owner's approved risk governance and the relevant specialist requirements. The decision accountable owner may coordinate an assessment but must not accept a risk beyond their delegation.

Before residual risk is accepted, the record should show:

- The decision, asset, site and AI system concerned.
- The hazard or risk scenario and credible consequences.
- Existing controls and the evidence that they operate as intended.
- Remaining uncertainty, assumptions and limitations.
- Specialist advice and any dissenting view.
- The person or body authorised to accept the residual risk.
- Conditions, restrictions, expiry or review date and monitoring requirements.
- The trigger that requires escalation or reconsideration.

No executive risk acceptance can waive a statutory obligation, grid instruction, required engineering approval, safety control or cybersecurity requirement. A commercial benefit or supplier warranty is not a substitute for required technical and operational assurance.

Where a required authority has not approved the use, record the status as pending or not approved. Do not describe an unresolved issue as accepted risk.

## 7. Supplier and shared-responsibility controls

Outsourcing a model, platform, hosting service or integration does not remove the need for the asset owner to understand and govern the operational decision. Contracts and service schedules should allocate tasks clearly and provide enough information for the operator to discharge its responsibilities.

Assess, as relevant:

- Approved purpose, service boundaries and prohibited uses.
- Model, service and configuration identification, versioning and material change notification.
- Data sources, quality responsibilities, ownership, permitted use, retention, deletion and access.
- Hosting, remote access, subcontractors, support locations and dependencies.
- OT connectivity, segmentation, access controls, authentication and security monitoring.
- Vulnerability handling, security incident notification, cooperation and evidence preservation.
- Performance reporting, known limitations, service availability and degraded-service behaviour.
- Validation support, test evidence, acceptance criteria and revalidation after change.
- Audit and assurance access, including relevant records and independent evidence where contractually available.
- Continuity, disaster recovery, data portability, termination support and safe exit.
- Allocation of remediation responsibilities, costs, liabilities and communication duties.

Supplier claims should be recorded as claims until supported by appropriate evidence. A vendor certificate, assurance report or service-level commitment may support due diligence but does not by itself demonstrate that the specific deployment is safe, suitable or compliant.

## 8. Conflicts of interest and independent challenge

Identify situations where one person or team may be incentivised to approve a system they selected, manage or are measured on. Potential conflicts include commercial targets, availability metrics, vendor relationships, project delivery deadlines and pressure to reduce staffing.

Use proportionate safeguards, such as:

- Independent engineering or safety review for defined high-consequence use cases.
- Separate technical validation from commercial acceptance where appropriate.
- Documented declaration and management of relevant conflicts.
- Clear protection for workers who challenge or report concerns in good faith.
- Escalation outside the immediate delivery chain where a material concern is not addressed.
- Review of repeated overrides, unexplained acceptance patterns and overdue corrective actions.

Independent challenge does not mean every decision needs multiple signatures. It means the organisation has a credible route to question assumptions and prevent commercial or operational pressure from silencing specialist concerns.

## 9. Accountability evidence and management reporting

The asset owner should be able to demonstrate accountability through records, not just an organisation chart. At a minimum, maintain controlled evidence for:

- Decision Inventory entries and named accountable owners.
- Approved role descriptions, delegations, deputies and contact routes.
- Risk assessments and specialist reviews.
- Engineering, operational, safety and OT cybersecurity approvals as applicable.
- Procurement due diligence and supplier contracts.
- Validation, acceptance and change records.
- Oversight plans, competence and authorisation records.
- Monitoring, challenges, overrides and escalation cases.
- Incidents, corrective actions, recovery decisions and resumption approvals.
- Periodic management review and closure of findings.

Management reporting should focus on material risk and control effectiveness, not only the number of AI systems deployed. Useful indicators may include decisions without a named owner, overdue risk actions, expired authorisations, material supplier changes awaiting review, repeat incidents, unresolved high-severity findings, oversight workload exceptions and recovery actions overdue. Define each measure, owner, reporting period and escalation threshold before using it.

## 10. The artifact: Renewable Energy AI Accountability Register

Complete one row for every Decision ID. Use controlled internal records for named personnel and contact information; do not place sensitive operational contact details in a public repository.

| Decision ID | Decision / site / asset | Accountable owner (role / name in controlled register) | Operational authority / deputy | Engineering authority | Safety authority | OT cybersecurity authority | AI / service owner | Supplier / contract reference | Risk acceptance authority / delegation | Review date / evidence reference |
|---|---|---|---|---|---|---|---|---|---|---|
| REN-001 | Solar generation forecast | Unknown (owner: Asset owner / delegated executive) | Unknown (owner: Authorised site operator) | Unknown (owner: Engineering authority) | Unknown (owner: HSE / safety authority) | Unknown (owner: OT cybersecurity lead) | Unknown (owner: AI / service owner) | Unknown (owner: AI / service owner) | Unknown (owner: Asset owner / delegated executive) | Unknown (owner: Decision accountable owner) |
| REN-002 | Wind generation forecast | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-003 | Solar plant underperformance alert | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-004 | Wind turbine condition / maintenance recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-005 | Inverter or turbine operating recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-006 | Battery charge / discharge recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-007 | Grid export / constraint recommendation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-008 | Maintenance prioritisation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-009 | Safety or environmental alert | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |
| REN-010 | OT cybersecurity alert prioritisation | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) | Unknown (owner: Decision accountable owner) |

### Delegation and authority record

| Field | Record |
|---|---|
| Decision ID / site / asset | Unknown (owner: Decision accountable owner) |
| Accountable owner and scope | Unknown (owner: Asset owner / delegated executive) |
| Primary operational authority / deputy | Unknown (owner: Authorised site operator) |
| Engineering authority and approval scope | Unknown (owner: Engineering authority) |
| Safety authority and approval scope | Unknown (owner: HSE / safety authority) |
| OT cybersecurity authority and approval scope | Unknown (owner: OT cybersecurity lead) |
| AI / service owner | Unknown (owner: AI / service owner) |
| Workflow pause / restriction authority | Unknown (owner: Decision accountable owner) |
| Risk acceptance authority and limit | Unknown (owner: Asset owner / delegated executive) |
| AI workflow resumption approval requirements | Unknown (owner: Asset owner / delegated executive) |
| Physical plant decision authority reference | Unknown (owner: Decision accountable owner) |
| Governing procedure / delegation reference | Unknown (owner: Asset owner / delegated executive) |
| Effective date / review date | Unknown (owner: Decision accountable owner) |
| Evidence reference | Unknown (owner: Decision accountable owner) |

### Supplier responsibility and assurance record

| Field | Record |
|---|---|
| Decision ID / service / supplier | Unknown (owner: AI / service owner) |
| Contract owner / contract reference | Unknown (owner: Asset owner / delegated executive) |
| Approved service purpose and boundary | Unknown (owner: AI / service owner) |
| Model / service version and change notice route | Unknown (owner: AI / service owner) |
| Data responsibilities and retention terms | Unknown (owner: AI / service owner) |
| Hosting, access and subcontractor dependencies | Unknown (owner: Decision accountable owner) |
| OT connectivity and security responsibilities | Unknown (owner: OT cybersecurity lead) |
| Incident notification and cooperation obligations | Unknown (owner: Decision accountable owner) |
| Validation / performance evidence supplied | Unknown (owner: Decision accountable owner) |
| Audit / assurance rights and limitations | Unknown (owner: Decision accountable owner) |
| Continuity, exit and data return arrangements | Unknown (owner: AI / service owner) |
| Open contractual / assurance gaps, owner and due date | Unknown (owner: Asset owner / delegated executive) |
| Last review / evidence reference | Unknown (owner: Decision accountable owner) |

**Decision ID** identifies the recurring operational decision. **Case ID** identifies a specific escalation or incident. **Evidence references** point to controlled records such as approvals, delegation instruments, risk assessments, contracts, technical assurance, oversight records, event logs and review minutes. Keep identifiers consistent across Documents 01, 02, 03 and 05.

## 11. Review and unresolved accountability gaps

The accountable owner should review the register at a defined interval and after changes to the asset, AI service, supplier, organisation, delegation, operating procedure or risk profile. Review whether named owners remain in post, deputies remain authorised, supplier obligations remain current and approval routes still work.

A missing owner, unclear delegation, expired approval or unresolved conflict is a governance gap. Mark it **unknown** or **pending**, assign a named owner and due date, and apply restrictions appropriate to the risk. Do not infer accountability from job titles, email distribution lists or vendor contracts.

This document is a practical governance template. It does not create statutory appointments, confer operational permissions, determine legal liability or replace applicable law, grid instructions, engineering standards, safety requirements, cybersecurity procedures or site operating rules.

## 12. Supplier assurance and AI component provenance

Supplier due diligence must be proportionate to the system's consequence, autonomy, data access, operational integration and substitutability. The asset owner should obtain and retain sufficient information to govern the service throughout its lifecycle.

Where available and proportionate, require a machine-readable or documented AI Bill of Materials (AI-BOM), model/component inventory or equivalent disclosure covering:

- Model/provider identity, version or release identifier and material dependencies.
- Third-party models, libraries, agents, retrieval components and hosted services.
- Data sources and material data-processing dependencies.
- Hosting, deployment and service locations, including relevant subcontractors.
- Tools, APIs, integrations, permissions and write/execute capabilities.
- Known limitations, security advisories, vulnerabilities and support status.
- Change notification, version retirement and end-of-life arrangements.

An AI-BOM is a transparency and traceability aid, not proof that a system is secure, safe, lawful or fit for purpose. If a supplier cannot provide a complete AI-BOM, record what is unavailable, the reason, compensating evidence, residual risk and the authority accepting the limitation. Do not imply that the asset owner can discharge its accountability by relying on a supplier certificate or assurance statement.

## 13. Contractual and supplier control requirements

For material AI services, procurement and contract owners should assess whether the agreement provides for:

- Clear intended use, prohibited use, autonomy and operational boundaries.
- Disclosure of material model, data, hosting, subcontractor and integration dependencies.
- Prior notification and approval rights for material changes.
- Access to validation evidence, performance information, logs and incident records proportionate to risk.
- Defined vulnerability disclosure, security incident and service incident notification routes.
- Cooperation with asset-owner investigations, regulatory requests and incident response.
- Data ownership, permitted processing, retention, deletion, export and portability.
- Restrictions on using operational, personal or commercially sensitive customer data to train or improve supplier models without explicit authorisation and lawful basis.
- Identity, access, remote support, privileged access and subcontractor controls.
- Service availability, support, recovery, backup and continuity commitments appropriate to the use case.
- Audit or independent assurance rights, including remediation of material findings.
- Exit assistance, transition, replacement, model retirement and secure deletion.
- Liability, indemnity, insurance and jurisdictional terms reviewed by qualified legal and commercial advisers.

The exact contractual terms depend on jurisdiction, bargaining position, service architecture and risk. This framework does not provide legal drafting or determine liability.

## 14. AI change management and release authority

Treat a material AI change as a controlled lifecycle event, not as an ordinary software update. The AI/service owner must ensure a change request exists before release, except where the operator's approved emergency-change procedure applies.

The change record should include:

1. Change description, reason, supplier and affected systems.
2. Model, data, prompt, agent instruction, tool, permission, integration and hosting changes, as relevant.
3. Affected Decision IDs, autonomy levels, sites, assets and operating processes.
4. Impact on performance, uncertainty, safety, cybersecurity, data protection, human oversight and contractual obligations.
5. Updated validation plan, baseline, acceptance criteria and test evidence.
6. Required operational, engineering, safety, OT cybersecurity, data, commercial and accountable-owner reviews.
7. Deployment window, communications, training and support arrangements.
8. Rollback or reversion criteria, authority and tested recovery approach.
9. Post-release monitoring period, thresholds, owner and review date.
10. Final release decision, conditions, approvers and evidence references.

Changes that affect model behaviour, intended use, autonomy, data sources, permissions, interfaces or operating envelope must trigger reassessment of the Decision Inventory and linked risk and oversight records. A supplier's statement that an update is backward-compatible is not a substitute for the asset owner's impact assessment.

## 15. Independence, conflicts and risk acceptance

For higher-consequence use cases, separate the roles of model/service delivery, technical validation, risk acceptance and operational release wherever reasonably practicable. Where a small organisation cannot fully separate roles, record the conflict, introduce an independent competent reviewer, define compensating controls and obtain approval from the appropriate delegated authority.

Risk acceptance must identify the specific risk, affected Decision ID, residual risk, evidence, time limit, conditions, review date and accepting authority. Acceptance must not override non-delegable statutory, safety, engineering, grid or cybersecurity requirements. Temporary acceptance must expire or be reviewed; it must not become permanent through inaction.

## 16. Management reporting and key indicators

The asset owner should receive a periodic governance report covering at least:

| Indicator | Definition requirement |
|---|---|
| Inventory coverage | In-scope AI decision pathways recorded / identified pathways, with method for estimating completeness |
| Accountable ownership coverage | Decision IDs with current accountable owner and deputy / active Decision IDs |
| Assurance completion | Active material use cases with current validation and risk evidence / active material use cases |
| Change-control compliance | Material changes released with complete approval evidence / material changes released |
| Supplier assurance coverage | Material suppliers with current due diligence and contractual controls / material suppliers |
| Overdue actions | Open corrective, assurance and supplier actions past due date, by risk |
| Oversight effectiveness | Measures from Document 03, including competence and review exceptions |
| Incident and recovery performance | Severity, repeat cases, recovery time where meaningful, unresolved actions and lessons |
| Boundary exceptions | Cases where deployed capability, access or autonomy differed from approval |

Every metric must define its numerator, denominator, data source, reporting period, owner and escalation threshold. Report missing data and incomplete coverage explicitly. Do not present a percentage as evidence of control effectiveness without reviewing the underlying records.

## 17. Accountability register additional fields

Add or link the following controlled records:

| Record | Minimum content |
|---|---|
| Supplier AI assurance profile | AI-BOM or equivalent, model provenance, subcontractors, hosting, limitations and assurance evidence |
| Contract control schedule | Data rights, notification, audit, change, access, security, continuity and exit obligations |
| AI change request | Impacted Decision IDs, change scope, risk review, test evidence, approvals and rollback |
| Risk acceptance record | Residual risk, authority, conditions, expiry and review |
| Independent review record | Reviewer competence, independence, scope, findings and resolution |
| Management KPI dictionary | Metric definition, numerator, denominator, source, cadence, owner and threshold |

## Reference foundations

These sources provide context for governance, operational and cybersecurity responsibilities. They do not certify this template or establish that a particular operator is compliant.

- National Institute of Standards and Technology (NIST), *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (2023). Provides a voluntary framework organised around Govern, Map, Measure and Manage. https://www.nist.gov/itl/ai-risk-management-framework
- NIST, *Guide to Operational Technology (OT) Security*, SP 800-82 Rev. 3 (2023). Provides OT security guidance while recognising performance, reliability and safety requirements. https://csrc.nist.gov/pubs/sp/800/82/r3/final
- International Society of Automation, *ISA/IEC 62443 Series of Standards*. Addresses cybersecurity for industrial automation and control systems across relevant lifecycle roles. https://www.isa.org/standards/isa-62443-series-of-standards
- U.S. Department of Homeland Security, *Cybersecurity and Infrastructure Security Agency (CISA) resources for critical infrastructure*. Consult current sector guidance and applicable national competent authorities for local requirements. https://www.cisa.gov/topics/critical-infrastructure-security-and-resilience

Operators should verify current editions, jurisdictional applicability and sector-specific requirements before adoption. This document is a practical governance resource, not a legal opinion, engineering design, safety case, certification or guarantee of regulatory compliance.
