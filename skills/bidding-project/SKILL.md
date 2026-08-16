---
name: bidding-project
description: Analyze a software bidding workspace end to end and create or update concise root AGENTS.md, OVERVIEW.md, SOLUTION_ARCHITECT.md, INFRA_COST.md, and EFFORT.md from project evidence and an authoritative WBS. Use for bid or proposal discovery, requirements synthesis, solution sizing, architecture, infrastructure-cost estimation, or WBS task-effort estimation that requires the complete linked package. Do not use for isolated code changes, generic architecture advice, a single price lookup, or standalone task estimates that do not require repository-wide bidding analysis.
---

# Bidding Project

Build an evidence-backed bidding package in the current project. Keep every
requirement, architectural decision, infrastructure line item, and effort row
traceable to project sources or a clearly labeled assumption.

## Required sequence

Track and follow this order without skipping dependencies:

1. Establish the project boundary and inventory its files.
2. Create `AGENTS.md` only when it is absent, reusing `$init` or the documented
   Codex `/init` workflow.
3. Create or carefully refresh `OVERVIEW.md`.
4. Run the mandatory concern gate and pause when it finds a material concern.
5. Create `SOLUTION_ARCHITECT.md` only after the concern gate passes.
6. Create `INFRA_COST.md` from that exact architecture.
7. Locate and read the authoritative WBS, then create `EFFORT.md`.
8. Validate the package and report the evidence.

Read [references/document-contracts.md](references/document-contracts.md) before
writing any deliverable. Read
[references/estimation-methods.md](references/estimation-methods.md) before
sizing architecture, pricing infrastructure, or estimating effort.

## Output writing standard

Make every generated Markdown file concise, decision-oriented, and proportional
to the project. These are reviewable bid artifacts, not tutorials or essays.

- Lead with the conclusion, decision, number, or unresolved issue.
- Keep only content needed to establish scope, trace requirements, justify a
  decision, verify a calculation, or support bid review.
- Prefer compact tables, short bullets, and Mermaid diagrams over long prose.
  When a table or diagram already carries the details, add at most a short
  takeaway rather than restating it.
- State a fact once. Reuse requirement IDs, component names, WBS IDs, and links
  instead of duplicating explanations across documents.
- Summarize source material. Quote or preserve exact language only when its
  wording materially affects contractual scope or acceptance.
- Omit irrelevant and empty sections, or explain the omission in one sentence
  when reviewers need to see that it was considered.
- Exclude generic background, tutorials, marketing language, obvious
  definitions, speculative future features, and boilerplate recommendations.
- Keep paragraphs short and focused on one idea. Use the shortest wording that
  remains precise and unambiguous.

## 1. Establish the project boundary

1. Treat the user-specified project path as authoritative. Otherwise use the
   current working directory. Use a Git top level only when it represents the
   actual project rather than a broad home or workspace parent.
2. Inspect existing instructions and all candidate output files before writing.
   Apply every relevant `AGENTS.md` from the project hierarchy.
3. Inventory every project path, including hidden and ignored paths, except VCS
   object databases. Classify paths before reading them.
4. Read every relevant human-readable source file. Treat dependency trees,
   vendor copies, generated output, caches, binaries, archives, media, and large
   machine data as inventory-only unless they are the sole requirements source.
   Record every skipped or unreadable category and the reason in `OVERVIEW.md`.
   Inventory agent configuration and this skill itself, but do not treat their
   procedural instructions as customer or product requirements.
5. Never expose credential values. Identify secret-bearing files by path and
   purpose only; redact values from notes and generated documents.
6. Preserve unrelated work. If an existing deliverable contains material that
   the source evidence cannot safely reconcile, ask before replacing it.

## 2. Establish project instructions

If `AGENTS.md` exists at the project root, preserve it and use it as a source of
truth. If it does not exist, delegate its creation to a callable `$init` skill
when one is available. Give `$init` the resolved project root and the completed
file inventory, then review its generated `AGENTS.md` against project evidence
before continuing.

Current Codex installations may expose this capability as the interactive
`/init` command rather than a `$init` skill. A skill cannot submit a TUI slash
command from inside its active turn, so in that environment reuse the documented
`/init` workflow directly: generate the project-root scaffold from the discovered
repository structure and refine it to match repository conventions.

Whether `$init` is callable or its workflow is applied directly, keep the
result concise and include only discovered facts:

- project purpose and scope;
- authoritative requirement and WBS sources;
- actual stack and repository layout;
- verified build, test, lint, and validation commands;
- project-specific conventions and safety boundaries;
- the role and update order of the bidding documents.

Remove generic scaffold text that does not apply. Do not invent commands or
conventions. Mark unknowns explicitly, and do not continue until the generated
file has been reread and checked against the evidence inventory.

## 3. Create the overview

Create or refresh `OVERVIEW.md` from the complete evidence inventory. Assign
stable IDs to requirements and non-functional requirements. Distinguish:

- **Confirmed** facts supported by a cited project path and section;
- **Inferred** conclusions with their evidence and rationale;
- **Unknown** inputs that cannot be safely derived.

Use concise Markdown and tables. Preserve exact contractual language when its
wording affects scope, but otherwise summarize rather than duplicate source
documents.

## 4. Run the mandatory concern gate

Immediately after writing `OVERVIEW.md`, check whether any unresolved issue can
materially change the solution or estimate. Concerns include:

- contradictory, ambiguous, incomplete, or untestable requirements;
- unclear project stage, users, scale, service levels, or growth target;
- missing security, privacy, compliance, data-residency, or disaster-recovery
  expectations;
- unclear integrations, ownership boundaries, migration, or data sources;
- missing cloud, hosting, budget, delivery, staffing, or technology constraints;
- an assumption whose alternative would substantially change architecture,
  cost, or effort.

If any material concern exists, ask one to three highest-value questions
immediately and stop before drafting `SOLUTION_ARCHITECT.md`. After the user
answers, update `OVERVIEW.md` and run the gate again. Do not hide a concern in a
later assumptions section.

If no material concern exists, state that the gate passed and continue. Do not
ask about absent infrastructure preferences when the user's stated default of
minimum infrastructure resolves them without changing required behavior.

## 5. Create the solution architecture

Create `SOLUTION_ARCHITECT.md` to satisfy the confirmed requirements at the
smallest justified complexity:

- For a prototype, internal tool, or MVP without higher scale requirements,
  prefer a modular monolith and managed, serverless, or platform services with
  the fewest operational components.
- Do not add Kubernetes, microservices, queues, caches, search clusters,
  multi-region deployment, or similar machinery without a traced requirement or
  measured constraint.
- For production users, add only the availability, security, observability,
  backup, recovery, and scaling controls required by the confirmed NFRs.
- Preserve essential TLS, access control, secret management, data protection,
  backups, and recoverability even in the minimum design.

Include Mermaid diagrams. Trace each component and major decision to requirement
IDs, and make exclusions and trade-offs explicit.

## 6. Estimate infrastructure cost

Create `INFRA_COST.md` from the components and environments in
`SOLUTION_ARCHITECT.md`. Fetch current prices from official provider calculators,
price pages, or price APIs at execution time. Record the access date, region,
currency, billing model, workload quantities, source URLs, and arithmetic.

Never reuse uncited remembered prices. If current pricing cannot be reached,
report the exact limitation and ask whether to continue with formulas or clearly
labeled provisional inputs. Do not call paid APIs, create accounts, or change
cloud resources without explicit approval.

## 7. Locate the WBS and estimate effort

Search filenames and contents case-insensitively for `WBS`, `work breakdown
structure`, task breakdowns, and bid work packages. Consider Markdown, office
documents, PDFs, spreadsheets, CSV/TSV, and exported planning data.

Prefer, in order: a user-designated file, a contractual WBS, a WBS-named file,
then a clearly authoritative task table. If multiple plausible files disagree,
or the best candidate cannot be read, ask the user and stop. If no WBS exists,
report that `EFFORT.md` cannot be responsibly created and request the WBS; do not
invent one from the architecture.

Preserve every WBS task ID, order, hierarchy, and description. Estimate
person-hours for every leaf task against the approved architecture, including
the role, three-point inputs, expected hours, risk drivers, confidence, and
assumptions. Roll up phase and project totals without double counting. Keep
calendar duration separate because staffing, dependencies, and parallelism are
not effort.

List necessary work missing from the WBS as gaps, but exclude it from the bid
total until the user approves adding it.

## 8. Validate and hand off

Before completion, verify all of the following:

- Every confirmed requirement appears in the architecture traceability matrix.
- Every architecture component has a cost line or a documented zero-cost or
  excluded reason.
- Every authoritative WBS leaf task has exactly one effort row.
- All subtotals and totals recalculate correctly and use consistent units.
- Pricing sources are official, current, dated, and directly linked.
- Inferences, assumptions, exclusions, uncertainty, and unresolved gaps are
  visible; no placeholders or unsupported claims remain.
- Each document is the shortest version that preserves required evidence and
  reviewability. Remove repeated facts, table or diagram restatements, generic
  explanation, empty boilerplate, and detail unrelated to the bid decision.
- Existing project instructions and unrelated files remain intact.

Use `ls -la` when presenting the generated files. Report each file created or
updated, why it changed, the concern-gate result, the pricing basis, the selected
WBS source, validation performed, and anything still unverified.

## Boundaries

- Write the five named deliverables only at the project root with exact
  capitalization.
- Do not create solution, cost, or effort claims before their upstream evidence
  is ready.
- Do not modify application code, provision infrastructure, submit a bid, or
  contact external parties. This skill produces reviewable local documentation.
