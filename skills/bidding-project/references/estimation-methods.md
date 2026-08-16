# Architecture, cost, and effort estimation methods

Use this reference only after `OVERVIEW.md` passes the concern gate.

## Size architecture from requirements

Choose the least complex design that meets confirmed requirements. Evaluate:

- lifecycle: proof of concept, MVP, production launch, or established system;
- users and traffic: current, launch, peak, and forecast;
- data: volume, growth, sensitivity, retention, residency, and recovery targets;
- reliability: availability, RTO, RPO, degraded operation, and support hours;
- delivery: team skills, timeline, existing platforms, and operational capacity;
- constraints: provider, budget, licensing, compliance, and integration contracts.

When those inputs are absent and no requirement is violated, default to minimum
infrastructure: one deployable application boundary, one primary managed data
store when persistence is needed, object storage for files, and provider-native
logging and backups. Do not mistake minimum cost for missing basic security or
recoverability.

## Price infrastructure transparently

Use current, official first-party sources for the selected provider and each
required SaaS. Useful starting points include:

- AWS Pricing Calculator: <https://aws.amazon.com/aws-cost-management/aws-pricing-calculator/>
- Azure pricing calculator guidance: <https://learn.microsoft.com/azure/cost-management-billing/costs/pricing-calculator>
- Google Cloud cost estimation guidance: <https://docs.cloud.google.com/billing/docs/how-to/estimate-costs>
- FinOps Framework: <https://www.finops.org/framework/>

Do not store numeric provider prices in this skill. At execution time:

1. Select the exact region, service, tier or SKU, operating system, billing
   model, and commitment term.
2. Convert usage to provider billing units before multiplying by price.
3. For continuously running hourly resources, state the monthly-hour convention
   used. Do not silently assume it.
4. Separate fixed, usage-variable, one-time, support, and third-party costs.
5. Show formulas and retain enough precision for totals; round only displayed
   currency values.
6. Cross-check coverage against every architecture component and environment.
7. Present at least a base estimate plus a sensitivity range for uncertain usage.

Use free tiers or credits only when eligibility and duration are confirmed.
Separate tax and currency-conversion assumptions. Do not apply discounts or
reserved commitments that the customer has not confirmed.

## Estimate WBS effort in person-hours

Estimate the work, not the desired deadline. For every WBS leaf task:

1. Map it to requirements and architecture components.
2. Identify the primary role and concrete definition of done.
3. Estimate optimistic (`O`), most likely (`M`), and pessimistic (`P`)
   person-hours.
4. Calculate the three-point expected effort:

   `Expected = (O + 4M + P) / 6`

5. Record the risk that creates the range and assign confidence:
   - High: detailed task, known technology, direct project evidence or actuals;
   - Medium: adequate scope with a small number of explicit assumptions;
   - Low: unclear acceptance criteria, novel technology, external dependency, or
     weak source data.
6. Sum expected leaf-task effort into work-package and project totals. Never add
   a parent estimate on top of its children.

Include analysis, design, implementation, review, testing, documentation,
deployment, and project coordination only when they exist in the WBS. Put likely
missing work in the gap register rather than quietly expanding task scope.

## Represent uncertainty honestly

Use the U.S. GAO Cost Estimating and Assessment Guide as the methodological
baseline: <https://www.gao.gov/products/gao-20-195g>. It emphasizes a technical
baseline, WBS, assumptions, source data, documented methods, sensitivity and risk
analysis, presentation, and updates with actuals.

Do not use an unexplained blanket contingency. Tie ranges to named risks and
uncertain inputs. If historical estimates and actuals are available, use them to
calibrate analogous tasks and document the comparison. State when no historical
calibration exists.

Re-estimate when approved requirements, architecture, WBS scope, provider
pricing, team capability, or delivery constraints materially change.
