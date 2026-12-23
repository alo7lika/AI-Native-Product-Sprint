# SignalList — B2B Contact-Data Growth Experiment

A product-growth prototype for a hypothetical B2B contact-data platform. It tests a **value-before-signup** acquisition loop: let a visitor define an ICP, generate a prioritised sample prospect list, understand why each account fits, and export a CSV.

## Open the prototype
[Open the interactive prototype source](./index.html). Download the HTML file and open it in a browser. It is a static, dependency-free HTML/JavaScript demo.

## What I built
- ICP filters: industry, company size, region, buying signal, and minimum fit score.
- Transparent account ranking with a short match rationale.
- Summary metrics for matched accounts, average fit, and signal coverage.
- CSV export of the filtered sample.
- Synthetic-data disclaimer; no live contact enrichment, verification, or external API.

## Five ranked growth ideas
1. **Value-before-signup ICP sample builder (built here).** Give prospects a useful, shareable sample list before asking them to create an account. Primary metric: visitor-to-qualified-signup; leading metrics: ICP completion, list generation, CSV export.
2. **Freshness and confidence labels.** Show last-verified date, source, confidence, and missing-field flags for each contact. Build trust and create a reason to return; track stale-record rate and correction rate.
3. **Buying-signal alerts.** Let users save ICPs and receive alerts when target accounts show hiring, funding, expansion, or leadership signals. Track alert-to-list-add and alert-to-outreach conversion.
4. **CRM-ready enrichment recipes.** Offer one-click field mapping and clean exports for common CRM workflows, with duplicate detection. Track first successful sync and weekly active enriched accounts.
5. **Team prospecting workspaces and shared lists.** Let reps collaborate on lists, annotate records, and share an ICP with teammates. Track invited seats, shared-list activation, and expansion revenue.

## Why idea #1 first?
It reduces early friction: a buyer can see whether the data is useful before committing to signup or a sales call. A focused sample list makes value tangible and creates a natural conversion moment. It is relatively cheap to test without first building deep CRM integrations or a full alerting engine.

## Experiment design
- **Hypothesis:** Visitors who complete an ICP and preview a relevant list will convert to qualified signup at a higher rate than visitors who see a signup-first flow.
- **Variant A:** Existing signup-first journey.
- **Variant B:** ICP builder → preview of 5–10 matched sample accounts → export gate/signup.
- **Primary metric:** qualified signup rate per unique visitor.
- **Secondary metrics:** ICP completion, preview-to-export click-through, time to first value, sales-qualified conversion.
- **Guardrails:** bounce rate, low-fit signup rate, invalid-contact complaints, and cost per qualified signup.
- **Decision rule:** Run until the pre-calculated sample size is reached; ship only if the primary metric improves without worsening quality guardrails. Do not declare a winner from a small or underpowered sample.

## AI prompts used
See [PROMPTS.md](./PROMPTS.md). The prompts document product framing, implementation brief, and review checklist.

## Limitations / next step
The sample companies, scores, and buying signals are fictional and deterministic. This is a concept prototype, not a working contact-data product. A real version would need licensed data sources, provenance, consent/compliance controls, verification timestamps, deduplication, and measured model/rule quality.
