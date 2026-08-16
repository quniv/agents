# Bidding document contracts

Use these sections as a completeness checklist, not a mandate for long prose or
a separate heading for every item. Adapt depth to the project, combine related
items when that reads more clearly, and omit irrelevant material. Explain an
omission in one sentence only when reviewers need that decision recorded.

Default to compact tables and bullets. Keep executive summaries brief, avoid
repeating table or diagram content in paragraphs, and include only evidence and
reasoning needed to review the bid. A small or MVP project should produce
materially shorter documents than a complex production system.

Contents: `AGENTS.md`, `OVERVIEW.md`, `SOLUTION_ARCHITECT.md`,
`INFRA_COST.md`, `EFFORT.md`, and cross-document rules.

## `AGENTS.md`

Keep repository instructions concise and operational:

1. Project purpose and boundary
2. Sources of truth and precedence
3. Repository layout and actual technology stack
4. Verified development and validation commands
5. Conventions, compatibility requirements, and protected areas
6. Bidding-document workflow and review expectations

Create this file only when absent. Prefer a callable `$init` skill; otherwise
apply Codex's documented `/init` scaffold-and-refine workflow directly. Review
the result against project evidence and remove unsupported generic guidance.
Do not replace an existing root `AGENTS.md`.

## `OVERVIEW.md`

1. Executive summary
2. Evidence inventory
   - source path, type, authority, relevant scope, and read status
   - skipped or unreadable files and reasons
3. Business goals and success measures
4. Stakeholders, users, and operating context
5. Scope
   - in scope
   - out of scope
6. Functional requirements with stable `REQ-*` IDs
7. Non-functional requirements with stable `NFR-*` IDs
8. Data, integration, migration, and external-system requirements
9. Constraints and preferences
10. Confirmed facts, inferences, assumptions, and unknowns
11. Risks, conflicts, and open questions
12. Requirement-source traceability matrix

Use local relative paths as citations. Include a heading or table locator when
available. Never cite a file that was not read.

## `SOLUTION_ARCHITECT.md`

1. Decision summary and architecture drivers
2. Project sizing and lifecycle classification
3. Requirements-to-design traceability matrix
4. System context and high-level Mermaid diagram
5. Components, responsibilities, boundaries, and interfaces
6. Primary data flows with a Mermaid sequence or flow diagram when useful
7. Data model, storage, retention, backup, and recovery approach
8. Authentication, authorization, secrets, privacy, and security controls
9. Deployment environments and topology
10. Availability, scaling, performance, and capacity assumptions
11. Observability and operational ownership
12. CI/CD, release, rollback, and infrastructure-as-code approach
13. Technology selections with rationale and material alternatives
14. Risks, trade-offs, exclusions, and future evolution triggers

Prefer one recommended design. Include alternatives only where a real decision
or requirement makes the trade-off useful. Every major component must trace to
at least one `REQ-*`, `NFR-*`, or explicit operational necessity.

## `INFRA_COST.md`

1. Estimate summary
   - pricing date, currency, region, environments, and billing model
2. Workload and sizing assumptions
3. Architecture-to-cost coverage matrix
4. Detailed line items
   - component, provider/service/SKU, quantity, unit, unit price, formula,
     monthly cost, annual cost, and official source
5. Variable usage and third-party service costs
6. One-time setup or migration costs, if applicable
7. Base, low, and high scenarios
8. Environment and category subtotals
9. Monthly run rate and annual total
10. Exclusions, free-tier or commitment assumptions, taxes, and uncertainty
11. Primary cost drivers and cost-reduction options that preserve requirements

Account for compute, managed runtime, databases, storage, backups, egress,
networking, load balancing, DNS, certificates when non-free, secrets, logging,
metrics, traces, alerting, security services, support plans, and required SaaS or
API usage. Use `0` only with a stated reason and source.

## `EFFORT.md`

1. Estimate summary and selected WBS source
2. Estimation method, unit, team assumptions, and exclusions
3. WBS integrity notes and unresolved mapping issues
4. Leaf-task table with:
   - WBS ID and parent
   - exact task name
   - related requirements/components
   - primary role
   - optimistic, most-likely, pessimistic, and expected person-hours
   - risk driver, confidence, dependency, and assumption
5. Phase/work-package rollups
6. Total expected effort and uncertainty range
7. Role-based totals
8. Dependency and critical-sequence observations
9. WBS gaps excluded from totals
10. Estimate risks, calibration needs, and update triggers

Do not convert person-hours to calendar duration unless staffing capacity,
working calendar, dependencies, and parallelism are explicitly supplied.

## Cross-document rules

- Keep every document as short as possible without losing requirements,
  decisions, calculations, assumptions, risks, or traceability.
- State information in its owning document and reference its stable ID or
  section elsewhere; do not repeat the same explanation across the package.
- Do not add generic technology introductions, tutorials, marketing language,
  boilerplate best-practice lists, or speculative future scope.
- Keep IDs stable across refreshes; add new IDs rather than renumbering existing
  referenced requirements.
- Use the same component names in architecture, cost, and effort documents.
- Make every numerical assumption visible next to the calculation it affects.
- Distinguish source facts from recommendations and recommendations from bid
  commitments.
- Use Mermaid for diagrams and valid Markdown tables for mappings and estimates.
