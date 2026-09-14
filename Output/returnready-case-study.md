# ReturnReady
## A policy-grounded return-decision copilot for ecommerce support agents

**Quest submission · 40-hour prototype · September 2026**  
**Prototype:** `../prototype.html` · **Evaluation data:** `evaluation-data.csv`  
All order data, policy rules, test cases, customer names, and observed timings in this submission are self-created. No pre-existing product work was used.

---

## 1. Problem, user, and scope

**User.** A tier-1 ecommerce support agent handling a customer request to return a shipped item. The agent must answer accurately while moving quickly enough to keep the customer from contacting again.

**Problem.** The answer depends on facts scattered across the order system (delivery date, SKU, price), policy system (window and exclusions), and risk queue (fraud / account flags). A simple-looking return is therefore a repeated, error-prone decision and response-writing task. The consequence is asymmetric: an overly permissive answer increases loss and fraud exposure; an overly strict answer loses trust and can create a second contact.

This is consequential at scale. NRF projected U.S. retail returns at **$890B in 2024**; its 2023 analysis reported online returns at **17.3%**, versus **10%** in-store. Baymard’s account/self-service research also identifies returns as the self-service feature with the most usability issues and reports that 15% of surveyed customers abandoned a purchase because of an unsatisfactory return policy. [NRF, 2024](https://nrf.com/media-center/press-releases/nrf-and-happy-returns-report-2024-retail-returns-total-890-billion) · [NRF, 2024](https://nrf.com/blog/going-circular-future-retail-returns-and-reverse-logistics) · [Baymard](https://baymard.com/blog/order-returns-ecommerce-ux)

**Current workflow (synthetic service blueprint).**

| Step | Agent action today | Friction / failure risk |
|---|---|---|
| 1. Identify | Find order and item | Wrong SKU or incomplete order context |
| 2. Verify | Calculate delivery-window eligibility | Manual date math; source mismatch |
| 3. Interpret | Search policy and exclusions | Policy version or category missed |
| 4. Protect | Check risk / high-value rules | Risk context overlooked or over-applied |
| 5. Respond | Decide, document, and draft reply | Inconsistent tone and no auditable rationale |

**Baseline and desired behavior.** The synthetic baseline assumes ~4 minutes of cross-system lookup and drafting per simple request, with escalation handled inconsistently. The pilot target is not “more approvals.” It is **safe decisions per agent-hour**: correctly policy-aligned, evidence-cited decisions (including appropriate escalation) made with less agent effort.

**Five-day scope.** A browser prototype for one policy: standard apparel/lifestyle returns, 30 days from delivery, unused items, with final-sale and opened hygiene-sealed exclusions. It covers approve, deny, and route-to-review. Excluded: refunds payment execution, labels, multilingual copy, damage claims, exchanges, customer self-service, real PII, authentication, live integrations, and model training.

---

## 2. Solution and UX

**Proposition.** ReturnReady is a support-agent copilot that retrieves an order’s key facts, evaluates explicit rules, and creates a concise decision brief. It aims to make the *next safe move* obvious—not to impersonate a policy owner.

**Core journey.**

`Agent chooses order → facts and current policy appear → optional customer context → policy engine decides / guards → brief explains evidence → agent acts or routes to human`

The single-screen flow puts evidence ahead of the answer. The result is intentionally one of three states:

| State | Meaning | Agent action |
|---|---|---|
| Approve | All required facts are consistent and eligible | Issue label; refund after carrier acceptance |
| Do not approve | A clear policy exclusion applies | Send policy-linked response; do not invite shipment |
| Human review | Risk, high value, or fact conflict | Withhold automated communication; route with trace |

**Exception handling and human intervention.** The prototype fails closed for a conflicting delivery date, fraud signal, or item value above $250. A human owns any exception. Production would also fail closed for missing policy retrieval, ambiguous SKU mapping, or unavailable risk service.

---

## 3. AI logic and technical handoff

### Decision architecture

```
Order + item record ─┐
Current policy ──────┼─> validation + deterministic policy engine ─> state/action
Risk signals ────────┘                    │
                                           └─> constrained AI writer → evidence-cited draft only
```

The runnable prototype uses a deterministic policy engine in JavaScript, and self-created records. This is deliberate: eligibility and safety guards should be reproducible, testable, and reviewable. The AI-native layer is the constrained synthesis step that turns retrieved, structured facts into an agent-readable brief and a customer-safe response; it never makes the entitlement decision.

**Inputs.** Order ID; item/SKU; delivery date and source; item condition; final-sale / hygiene attributes; item value; account-risk flags; current policy version; customer’s stated reason.

**Outputs.** Decision state, cited facts, rule trace, recommended operational action, confidence/guardrail marker, and (in a production integration) a response draft.

**Prompt contract for the production writer.**

> You are a support drafting assistant. Use only the supplied policy version and evidence list. Do not change the supplied decision state or invent a reason. If state is HUMAN REVIEW, do not promise an outcome. Return JSON: `internal_summary`, `customer_reply`, `evidence_ids`, `needs_human`. Keep the customer reply under 90 words.

**Evaluation criteria.** A response passes only if it preserves the deterministic state, references no unprovided fact, cites the right policy version, never promises an outcome for a review state, is respectful, and is under 90 words. Retrieval is evaluated separately: required fields present, policy version current, sources consistent. This separation makes it possible to locate whether a failure is data, rules, or language.

**Engineering handoff.** Replace the hard-coded order array with read-only order, catalog, policy, and risk adapters. Persist `policy_version`, source IDs, decision trace, human override reason, and final customer outcome. Enforce authorization and least-privilege service accounts; redact PII before model calls; retain an audit log under the retailer’s policy. Put the rule engine behind versioned tests, feature-flag all automated actions, and use a schema validator on AI outputs.

---

## 4. Prototype and evaluation

**How to run.** Open `../prototype.html` locally. It needs no account, package installation, network, or API key. Select an example order and choose **Create decision brief**. The prototype surface is intentionally deployable as a static artifact so the core hypothesis can be tested in a review session.

**Test method.** I created 12 scenario fixtures, documented in `evaluation-data.csv`. Seven are represented in the live UI; five are deliberately not represented to make the integration backlog visible. Expected decisions were specified before checking the prototype outcome.

| Test class | Cases | Result | What it shows |
|---|---:|---|---|
| Normal / exclusion / overdue | T01, T02, T04, T05 | 4/4 pass | Window and categorical rules behave as specified |
| High-value / risk | T03, T07 | 2/2 pass | Automation stops before a sensitive decision |
| Failure: conflicting sources | T06 | 1/1 pass | No decision is made with conflicting facts |
| Unrepresented integration edges | T08–T12 | 0/5 implemented | Boundary date, missing data, damage, outage, SKU ambiguity are required next tests |

The pass result means **agreement with our small, synthetic oracle**—not a claim of real-world model accuracy. No live customers or historical tickets were used. The tool should not enter a pilot until policy owners define the missing cases and agents validate results in shadow mode.

**Improvement made from evaluation.** The initial “eligible / not eligible” model was insufficient. The final prototype added a third, conspicuous **Human review** state and shows why it was triggered. This prevents a false sense of certainty and turns operational constraints into product behavior.

**Known risks.** Stale policy retrieval; incorrect source mappings; proxy bias in fraud signals; agents rubber-stamping a polished brief; exception policies that are not encoded; and customers receiving automated messages before a human has resolved a conflict. Mitigations: versioned policy retrieval, field-level provenance, fairness review of risk routing, UI evidence requirement, shadow mode, and no automated reply for review states.

---

## 5. Customer value, business, and operations

**Customer value.** For support leaders: fewer tabs, faster and more consistent handling, auditability, and safer escalation. For agents: a clear decision trace instead of policy hunting. For shoppers: clearer, more consistent answers and fewer avoidable return shipments.

**Pilot economics (assumptions, not measured results).** If a simple request falls from 4 minutes to 2.5 minutes, 100 such requests/day save 150 agent-minutes/day (2.5 hours). At a fully loaded $25/hour, that is about $62.50/day before software, review, and implementation costs. The value case is therefore sensitive to simple-request volume and safe-automation rate—not merely model token price.

| Requirement | Owner | Pilot responsibility |
|---|---|---|
| Policy rules and exception catalogue | Returns policy owner | Sign off version and resolution path |
| Order, catalog, delivery data | Engineering / data | Freshness SLAs and source provenance |
| Risk signals | Trust & safety | Define allowed routing use; monitor disparate impact |
| QA sampling and overrides | Support operations | Review shadow decisions and coach agents |
| Model / response behavior | Product + engineering | Schema, red-team cases, cost and latency limits |

**Dependencies and manual work.** The system cannot responsibly scale without stable policy versioning and a named owner for policy exceptions. Humans will still review high value, fraud-risk, inconsistent-data, and uncoded cases; that queue is a designed operating capability, not an edge-case failure.

---

## 6. 60-day validation plan and decisions

**Days 1–15: instrument and shadow.** Connect one policy version and anonymized historical / live queue records. Let 2–4 agents compare ReturnReady with their normal decision without sending automated customer messages. A policy owner labels a stratified sample of at least 50 cases including exclusions and review conditions.

**Days 16–30: assisted pilot.** Turn on briefs for one team; agent remains accountable for sending. Daily QA samples all review states and 10% of approve/deny outcomes. Interview agents weekly about evidence clarity and exception gaps.

**Days 31–60: controlled expansion.** Compare a pilot team with a matched baseline on handling time, recontacts, overrides, and policy-alignment QA. Consider limited label automation only for the narrow, signed-off approval class.

| Decision | Evidence threshold by day 60 |
|---|---|
| **Proceed** | ≥95% policy-aligned decisions in audited eligible scope; ≥25% median handling-time reduction; 0 material automated customer commitments in review/contradictory-data cases; agent adoption ≥70% |
| **Iterate** | 85–94.9% alignment, or time savings with concentrated retrieval / UX failures; keep human-send and repair rules/data before expanding |
| **Stop / roll back** | <85% alignment; any material policy-inconsistent automated customer outcome; unresolved fairness or source-integrity concern; no meaningful time improvement after training |

**Leading metrics:** data completeness; policy-retrieval freshness; review rate by reason; model schema pass rate; agent acceptance/override rate. **Outcome metrics:** QA policy alignment, median handling time, repeat contacts within seven days, return shipment avoidance where ineligible, and complaint rate. Monitor by product category, language, customer segment, and agent to reveal uneven routing or quality.

---

## 7. Handoff and tool-use note

**Next decisions.** Product: prioritize the boundary / missing-data cases before adding breadth. Design: test whether the trace lets a new agent verify an answer without rereading policy. Engineering: build policy provenance, read-only integrations, audit logging, and evaluator harness before any write action. Data: establish a privacy-approved, representative labeled set. Operations: name an exception owner and train agents that review is a valid successful outcome.

**AI and tool-use note (within one page).** This submission used an AI coding assistant to structure the case study, generate the static HTML/CSS/JavaScript prototype, draft synthetic test fixtures, and propose an evaluation framework. Public web research was used only to contextualize the returns problem; the cited claims were checked against the linked NRF and Baymard pages. The functional decision logic was manually inspectable and tested against a self-created expected-outcome CSV. Limitations: the prototype does not call a live language model, retrieve a live policy, or prove results with real support data; all simulated customer/order information is synthetic. Any production deployment requires privacy, security, legal, and policy-owner review.
