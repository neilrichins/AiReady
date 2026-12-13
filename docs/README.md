# AiReady documentation

This is the complete framework index. The directories organise AiReady itself; they do not prescribe where an adopting project stores information.

## Choose a route

| Current situation | Start with | Outcome |
| --- | --- | --- |
| Unfamiliar, undocumented, or legacy system | [Legacy-project playbook](guidance/legacy-project-playbook.md) and [discovery baseline](boilerplate/DISCOVERY_AND_BASELINE.md) | Evidence-labelled current-state map, fresh-context mechanical-readiness probes, bounded authority, risks, and remediation backlog |
| Existing project adding AI-assisted development | [Adoption guide](guidance/adoption.md), [adoption map](boilerplate/ADOPTION_MAP.md), then [assessment](AiReady.md) | Existing controls reused, implementation score and evidence-based recommendation recorded, and Product Owner decision documented |
| Planned feature or change | [AI task](boilerplate/AI_TASK.md), [feature record](boilerplate/FEATURE_RECORD.md), and [traceability](boilerplate/TRACEABILITY.md) | Bounded work with acceptance, design, implementation, verification, and review evidence |
| Product or operation with material AI behaviour | [AI system evaluation](boilerplate/AI_SYSTEM_EVALUATION.md) and, when applicable, [AI governance](compliance/AI_GOVERNANCE_CHECKLIST.md) | Versioned evaluation contract, exact candidate, bounded results, drift controls, and accountable decision |
| AI materially depends on retrieved, synchronised, operational, or cross-system context | [Governed AI context](boilerplate/GOVERNED_AI_CONTEXT.md) | Optional source, semantic, quality, freshness, lineage, access, delivery, and failure contract |
| AI proposes or performs consequential external or operational actions | [Controlled AI action](boilerplate/CONTROLLED_AI_ACTION.md) | Optional fresh-state validation, approval, bounded write-back, verification, reconciliation, audit, and recovery evidence |
| One agent hands off restricted access or a consequential action to another | [Delegated actions](boilerplate/CONTROLLED_AI_ACTION.md#delegated-actions) | Optional evidence of the original authority, scope at each hop, current policy decision, and execution or denial |
| Material architecture change or external architecture review | [Architecture review](boilerplate/ARCHITECTURE_REVIEW.md) | Stakeholder views, baseline, target, transition, cross-quality trade-offs, findings, and owned improvements |
| Material technology cost, usage, value, or resource-lifecycle concern | [Technology cost and value](boilerplate/TECHNOLOGY_COST_AND_VALUE.md) | Explicit authority, allocation, budget, forecast, unit value, optimisation, sustainability, and cleanup evidence |
| Selected source/build provenance or open-source project security objective | [Supply-chain Levels for Software Artifacts (SLSA) readiness](compliance/SLSA_READINESS_CHECKLIST.md) or [Open Source Security Foundation (OpenSSF) Open Source Project Security (OSPS) Baseline readiness](compliance/OPENSSF_OSPS_BASELINE_CHECKLIST.md) | Versioned, scoped control crosswalk, consumer-verification evidence, gaps, and bounded claims |
| Phase, milestone, or delivery boundary | [Delivery checkpoint](boilerplate/DELIVERY_CHECKPOINT.md) | Durable evidence of a bounded delivery state without implying release approval |
| Release candidate | [Release process](boilerplate/RELEASE_PROCESS.md), [checklist](boilerplate/RELEASE_CHECKLIST.md), and [readiness](boilerplate/RELEASE_READINESS.md) | Exact candidate approved, rejected, or deferred from current evidence |
| Completed, failed, cancelled, or rolled-back release | [Release evidence](releases/README.md) | Immutable decision, execution, effective result, and follow-up history |

## Guidance

- [AiReady interpretation contract](guidance/ai-interpretation-contract.md)
- [Adoption guide](guidance/adoption.md)
- [Using AI to adopt AiReady](guidance/using-ai-to-adopt-aiready.md)
- [Legacy-project playbook](guidance/legacy-project-playbook.md)
- [Roles and decision rights](guidance/roles-and-decision-rights.md)
- [Document lifecycle](guidance/document-lifecycle.md)
- [Assessment methodology](guidance/methodology.md)
- [Control catalogue](guidance/control-catalogue.md)
- [Research and further reading](guidance/research-and-further-reading.md)

## Working boilerplate

The [boilerplate catalogue](boilerplate/README.md) covers discovery, project definition, AI authority, architecture and optional review, optional governed AI context and controlled actions, interconnected repositories, requirements, features, roadmap, status, tasks, delivery checkpoints, decisions, change review, risk, security, testing, optional AI-system evaluation, verification, technology cost/value, operations, recovery, and release readiness.

Use the [adoption map](boilerplate/ADOPTION_MAP.md) before adding records. Prefer the project's current authoritative system when it is effective.

## Product, experience, and quality documents

- [Product document index](product/README.md)
- [Product brief](product/PRODUCT_BRIEF_TEMPLATE.md)
- [Product requirements](product/PRODUCT_REQUIREMENTS_TEMPLATE.md)
- [Experience and design specification](product/EXPERIENCE_AND_DESIGN_TEMPLATE.md)
- [Accessibility and inclusive-design addendum](product/ACCESSIBILITY_AND_INCLUSIVE_DESIGN_ADDENDUM_TEMPLATE.md)
- [Architecture and operational-quality addendum](product/ARCHITECTURE_AND_OPERATIONAL_QUALITY_ADDENDUM_TEMPLATE.md)
- [Brand and messaging brief](product/BRAND_AND_MESSAGING_TEMPLATE.md)

## Optional accessibility checklists

- [Accessibility checklist index](accessibility/README.md)
- [Website accessibility checklist](accessibility/WEBSITE_ACCESSIBILITY_CHECKLIST.md)
- [Mobile application accessibility checklist](accessibility/MOBILE_APPLICATION_ACCESSIBILITY_CHECKLIST.md)
- [WCAG 2.2 Level A and AA results matrix](accessibility/WCAG_2_2_AA_SUCCESS_CRITERIA.md)
- [Jurisdiction accessibility checklist](accessibility/JURISDICTION_ACCESSIBILITY_CHECKLIST.md)

## Optional compliance-readiness checklists

- [Compliance checklist index](compliance/README.md)
- [Compliance applicability checklist](compliance/COMPLIANCE_APPLICABILITY_CHECKLIST.md)
- [Obligations register](compliance/OBLIGATIONS_REGISTER.md)
- [Control and evidence register](compliance/CONTROL_AND_EVIDENCE_REGISTER.md)
- [Audit evidence index](compliance/AUDIT_EVIDENCE_INDEX.md)
- [Compliance claims and approvals](compliance/COMPLIANCE_CLAIMS_AND_APPROVALS.md)
- [ISO/IEC 27001 readiness](compliance/ISO_IEC_27001_READINESS_CHECKLIST.md)
- [SOC 2 readiness](compliance/SOC_2_READINESS_CHECKLIST.md)
- [National Institute of Standards and Technology Cybersecurity Framework (NIST CSF) 2.0 readiness](compliance/NIST_CSF_2_0_READINESS_CHECKLIST.md)
- [GDPR and privacy](compliance/GDPR_AND_PRIVACY_CHECKLIST.md)
- [Secure software development](compliance/SECURE_SOFTWARE_DEVELOPMENT_CHECKLIST.md)
- [Software supply chain](compliance/SOFTWARE_SUPPLY_CHAIN_CHECKLIST.md)
- [Supply-chain Levels for Software Artifacts (SLSA) readiness](compliance/SLSA_READINESS_CHECKLIST.md)
- [OpenSSF Open Source Project Security (OSPS) Baseline readiness](compliance/OPENSSF_OSPS_BASELINE_CHECKLIST.md)
- [AI governance](compliance/AI_GOVERNANCE_CHECKLIST.md)
- [AML/CTF applicability and readiness](compliance/AML_CTF_APPLICABILITY_CHECKLIST.md)
- [Modern slavery and forced-labour due diligence](compliance/MODERN_SLAVERY_CHECKLIST.md)
- [Sector and jurisdiction discovery](compliance/SECTOR_AND_JURISDICTION_CHECKLIST.md)

## Release evidence

- [Release evidence index](releases/README.md)
- [Standard release evidence record](releases/RELEASE_EVIDENCE_TEMPLATE.md)
- [Hotfix release evidence record](releases/HOTFIX_RELEASE_EVIDENCE_TEMPLATE.md)
- [Release notes](releases/RELEASE_NOTES_TEMPLATE.md)

## AiReady project governance

- [Contributing](CONTRIBUTING.md)
- [Support](SUPPORT.md)
- [Security](SECURITY.md)
- [Governance](GOVERNANCE.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)
- [Repository instructions for AI agents](AGENTS.md)
