# Changelog

All notable changes are documented here. The format follows Keep a Changelog, and releases use Semantic Versioning.

## [Unreleased]

## [2.0.0] - 2026-12-22

### Upgrading from 1.x

- Keep completed assessments and decisions as historical evidence. At the
  next assessment, record the AiReady framework version or commit and the
  interpretation contract version used.
- Review existing evidence against the updated [hard blockers](AiReady.md#hard-blockers)
  and scored controls, including access to authoritative requirements and
  representative [fresh-context probes](AiReady.md#probe-method). Record the
  evidence-supported recommendation and the Product Owner's decision.
- [Compare with a prior assessment](AiReady.md#comparison-with-the-previous-assessment)
  when the system boundary, intended use, scoring method, and evidence standard
  are sufficiently comparable. Otherwise record the reasons and establish a
  new baseline.

### Added

- Added an optional worked probe for process adherence and independent handoff
  verification, optional requirement-level handoff evidence and delegated
  revocation timing checks, and annotated sources for the related research.
- Added optional agent-to-agent delegation guidance with bounded authority at
  each hop, runtime verification, traceable decisions, and a worked example
  for staging-only release-candidate verification.
- Added optional governed-AI-context and controlled-AI-action boilerplates for
  projects that need source, semantic, quality, freshness, lineage, access,
  stale-state, fresh-precondition, approval, idempotency, reconciliation, audit,
  and recovery evidence without prescribing a platform or direct AI write path.
- Added `NOT APPLICABLE`-capable assessment controls for material AI context and
  AI-influenced actions against mutable external or operational state.
- Added explicit Product Owner sovereignty and accepted-risk rules: AiReady
  sets no minimum score, does not veto development, preserves accepted failures
  and blockers, and supports remediate, accept, defer, decline, transfer, and
  not-applicable dispositions without misrepresenting evidence.
- Clarified that the 0–100 score measures implementation and evidence for
  applicable AiReady practices, not product quality, product requirements, or
  Product Owner approval.
- Added a compact interpretation rule to the primary AI entry points so models
  with limited context or reasoning do not mistake recommendations for product
  authority.
- Added a canonical, versioned AI interpretation contract with linked embedded
  summaries and an automated consistency check to prevent documentation drift.
- Added optional first-pass model-selection guidance that compares the chosen
  model with accessible official vendor coding recommendations while allowing
  the comparison to be skipped without penalty when guidance is unavailable,
  inaccessible, ambiguous, or irrelevant.
- Clarified that the Product Owner may explicitly accept and skip any AiReady
  `FAIL` or `BLOCKED` item while the original result, risk, and consequences
  remain visible.
- Added an explicit adoption contract, assessment-first acceptance package,
  mandatory human checkpoint, and readiness controls preventing AiReady from
  being misinterpreted as an executable runtime, prescribed directory, source
  transformation engine, or self-authorising project tool.
- Added task fields that preserve the assessment finding or decision granting
  remediation authority and distinguish framework adoption from separately
  approved project automation.
- Added an annotated research and further-reading guide connecting
  peer-reviewed evidence and established engineering references to bounded
  AiReady premises, with counter-evidence, limitations, attribution, licensing,
  maintenance, and non-endorsement controls.
- Added a dedicated AI adoption guide containing reusable read-only assessment
  and separately authorised remediation prompts, human decision boundaries,
  multi-repository scope, and review requirements.
- Added an explicit readiness hard blocker, scored control, discovery baseline,
  agent boundary, task evidence table, and adoption guidance requiring verified
  AI access to every current authoritative requirement applicable to its work,
  including requirements confirmed through AiReady discovery, while newly
  identified but unconfirmed requirements remain visible and block affected work.
- Added a human-reviewed, fresh-context mechanical comprehensibility and agent
  efficiency ready check with representative change probes, reproducible
  discovery evidence, multi-repository coverage, bounded verdicts, and explicit
  limits on efficiency metrics.
- Added an optional Supply-chain Levels for Software Artifacts (SLSA) readiness
  pack that keeps Source and Build tracks separate and records exact versions,
  target levels, roles, attestations, trust, consumer verification,
  multi-repository edges, gaps, and bounded claims.
- Added an optional Open Source Security Foundation (OpenSSF) Open Source Project Security (OSPS) Baseline
  readiness pack with exact-version and maturity selection, control-by-control
  mapping, effective-control checks, multi-repository scope, evidence,
  improvement planning, and claims boundaries.
- Added an optional architecture review and improvement record with selected framework/version, stakeholder views, baseline/target/transition states, cross-quality trade-offs, decision reversibility, findings, improvements, and bounded claims.
- Added an optional technology cost and value record with authority limits, allocation, budgets, forecasts, anomalies, unit economics, resource efficiency, commitments, optimisation outcomes, sustainability, and multi-repository ownership.
- Added an optional National Institute of Standards and Technology Cybersecurity Framework (NIST CSF) 2.0 readiness pack with six-function outcome mapping, current and target profiles, implementation-tier separation, supply-chain coverage, exercises, gaps, and claims boundaries.
- Added an optional AI-system evaluation record covering exact system identity, ground truth and rubrics, representative and adversarial cases, grader and human-review controls, staged evaluation, regression, drift, limitations, and accountable decisions.
- Added an optional applicability-first compliance-readiness framework with obligation, control, evidence, audit, exception, multi-repository, and bounded-claim records.
- Added optional readiness packs for ISO/IEC 27001, SOC 2, GDPR/privacy, secure software development, software supply chains, and AI governance without reproducing controlled standards or implying certification, assurance, or legal approval.
- Added optional AML/CTF, sanctions, modern-slavery, forced-labour, sector, jurisdiction, procurement, and contractual discovery records with explicit specialist, regulator, auditor, governing-body, and legal decision boundaries.
- Added optional W3C-based website and mobile application accessibility verification checklists with explicit AI, automation, sampling, assistive-technology, disabled-user, evidence, and conformance-claim boundaries.
- Added a complete WCAG 2.2 Level A and AA success-criterion results matrix and WCAG conformance-requirement record.
- Added a jurisdiction accessibility checklist with applicability, authoritative-source, technical-standard, statement, exception, monitoring, and approval controls plus a non-exhaustive official-source starter register.
- Added optional delivery-checkpoint evidence for phases, milestones, migration steps, and architectural baselines without implying release approval.
- Added explicit authoritative reading order, source-precedence, active-scope, non-goal, governing-decision, and stable-component-boundary controls for AI instructions and tasks.
- Added compatibility-contract fields for component ownership, discovery, supported combinations, failure behaviour, migration, and verification.
- Added distinct verification boundaries for simulated, component, packaged, integrated, representative, physical or specialist, and effective-environment evidence.
- Added reusable execution-result tables for exact commands, working scope, environment, exit results, failures, skips, reruns, and limitations.

### Changed

- Reworked the root README for progressive disclosure with a plain-language
  introduction, five-step operating explanation, technical account of why
  structured context and verification help AI-assisted coding, a bounded
  third-party quotation, and links to detailed adoption and research guidance.
- Replaced ambiguous references to implementing AiReady with assessment-first
  adoption and separately approved remediation terminology.
- Added the mechanical comprehensibility and agent efficiency category to the
  readiness-question issue form and pinned documentation-workflow actions to
  reviewed immutable commits.
- Added an SSDF version 1.1 task cross-reference to the secure software
  development checklist without treating a mapping as conformity or control effectiveness.
- Expanded software supply-chain, standard and hotfix release, readiness, and
  release-evidence records with subject-bound attestations, producer and builder
  identity, trust roots, versioned consumer policies, failure and revocation
  behaviour, and effective-channel verification.
- Expanded decision, requirement, testing, verification, validation, and
  traceability records with stable identities, decision drivers and lifecycle,
  requirement derivation and supersession, separate verification and
  validation, test-basis versions, completion criteria, variance, residual
  risk, and bidirectional reconciliation.
- Expanded architecture, adoption, assessment, task, agent-instruction, testing, operations, decision, product, release, responsibility, and lifecycle records with architecture-review, controlled failure-exercise, technology-value, resource-authority, sustainability, and separate quality-gate controls.
- Standardised the project and framework brand as `AiReady` across documentation and repository issue guidance.
- Expanded the root README with practical guidance and reusable prompts for AI-assisted discovery, assessment, bounded implementation, verification, multi-repository scope, and human approval.
- Added project-neutral controls for focused verification feedback loops, context locality, change-amplification hotspots, canonical concepts and implementations, explicit contract and failure behaviour, and control-level readiness comparisons without imposing structural metrics or aggregate-score release gates.
- Added project-specific change-impact mapping, layered context, AI-instruction currency checks, governed review-feedback improvement, evidence-based repository and delivery-unit classification, and an explicit assessment-versus-remediation authority boundary.
- Expanded agent instructions, dependency records, operations, and standard and hotfix release controls with proportionate checks for review capacity, material prompts, provider-controlled change, substitutability, AI release bundles, behavioural monitoring, fallback, and rollback.
- Added core principles that measure AI-assisted progress by verified outcomes rather than generated volume and govern material prompts, evaluations, tools, models, and configurations as controlled inputs.
- Expanded the repository-ecosystem record with a reusable dependency baseline, currency and evidence controls, and a change-only review for later changes and releases.
- Expanded adoption, document lifecycle, readiness assessment, project status, architecture, testing, verification, repository-ecosystem, and release guidance to incorporate the new controls without prescribing tools or repository layout.

## [1.3.0] - 2026-08-28

### Added

- Added a safe legacy-project playbook and discovery/baseline record with evidence labels, current-versus-intended behaviour, reproducibility results, risk containment, and bounded remediation authority.
- Added a responsibility and decision-rights model covering product, design, engineering, security/data, quality assurance, operations, and release ownership.
- Added an experience and design specification covering research provenance, journeys, all relevant states, interaction, content, accessibility, design systems, evaluation, and implementation hand-off.
- Added release-notes boilerplate that separates audience communication from internal evidence while preserving compatibility, migration, limitation, and claims boundaries.
- Added open-source governance and support documents.

### Changed

- Rebuilt the root README as the authoritative project landing page with adoption routes, operating model, responsibility coverage, principles, completion criteria, and repository navigation.
- Expanded adoption, lifecycle, assessment, and control guidance to connect legacy discovery through product intent, design, implementation, verification, operations, and release evidence.
- Corrected stale references to removed tooling and the verification-plan filename.

### Removed

- Removed `.github/README.md` because GitHub selected it instead of the intended root project README.

## [1.2.0] - 2026-08-28

### Added

- Added project-neutral product brief, product requirements, brand and messaging, accessibility and inclusive-design, and architecture and operational-quality templates under `docs/product/`.
- Added standard and hotfix release-evidence templates under `docs/releases/`.
- Added detailed release controls for immutable candidate identity, feature qualification, gate evidence, interconnected repositories and components, migration, effective-environment verification, accepted risks, execution, and closure.

### Changed

- Linked product intent, implementation evidence, release readiness, and immutable release history without prescribing where an adopting project stores those records.
- Expanded the documentation indexes and lifecycle guidance for the new example document groupings.

## [1.1.0] - 2026-08-28

### Changed

- Reframed AiReady as a Markdown-only, language-neutral documentation and release-assurance framework.
- Added project, requirements, feature, roadmap, status, traceability, verification, risk, release-process, release-checklist, release-readiness, and release-evidence boilerplate.
- Added explicit support for existing projects through a location-neutral adoption map.
- Consolidated all framework and boilerplate documents under `docs/` without prescribing an adopting project's directory structure.

### Removed

- Removed the JavaScript command-line utility, package files, tests, CodeQL workflow, and language-specific adoption automation.

## [1.0.0] - 2026-08-28

### Added

- Evidence-based AI coding readiness assessment with hard blockers and a 100-point scoring model.
- Project-neutral repository, architecture, testing, operations, security, task, review, and decision-record templates.
- Dependency-free `init`, `audit`, and framework-validation commands.
- Automated tests and Continuous Integration (CI) quality workflow.
