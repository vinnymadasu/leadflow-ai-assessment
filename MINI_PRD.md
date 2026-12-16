# Mini PRD — LeadFlow

## Product problem and audience
A small technology-services business cannot reliably turn website and Instagram enquiries into timely qualified sales conversations. A sales team manually reads, triages and copies messages; hot enquiries are easily missed. Primary users: sales owner and lead operations specialist. Secondary user: a prospect expecting acknowledgement and clear next steps.

## MVP objectives
- Accept two simulated inbound channels and normalize to one schema.
- Extract explicit need, budget, timeline, company/location, authority and purchase intent with uncertainty.
- Store one CRM record per resolvable identity, with source history, score, status, timestamp, owner and activity.
- Route Hot for consultation, Warm for follow-up/clarification, Cold for park, sensitive or uncertain to human. Honour opt-outs before any action.
- Provide an operator dashboard with CRM, audit, outbox and evaluation. Provide reproducible tests.

## User journey
1. Prospect submits a synthetic website or Instagram-style enquiry.
2. Orchestrator validates event and checks duplicate identifier.
3. GPT extracts facts into schema; code enforces scoring rubric and safety. Invalid model responses retry; fallback gets low confidence.
4. CRM record is updated transactionally; an approved template is placed in simulated outbox if allowed.
5. Operator reviews unclear/sensitive/failed cases and confirms availability outside the prototype. If the lead replies with missing facts, remaining known facts are preserved for unchanged need.

## Scope / non-goals
MVP automates capture, qualification, scoring and routing. Real Meta channels, real messaging, meeting creation, calendars, authentication, cloud databases and role-based controls are out of scope. Synthetic-only; no external sends. Human approves pricing, commitments, times and sensitive communications. One small local database and an injectable adapter provide a reproducible demonstration.

## Candidate success metrics and pilot targets
These are proposed targets, not achieved production results.
| Metric | Target |
|---|---|
| Speed-to-lead (capture to routing) | p95 < 30 s |
| Hot recall on held-out labelled enquiries | ≥95% |
| Duplicate webhook sends | 0 |
| Opt-out automated messages | 0 |
| Handover acceptance (human acknowledges within working day) | ≥90% |
| Field extraction accuracy and routing accuracy | ≥90% on held-out cases |
| Cost per classified event | Track measured tokens × model prices |

## Risk and mitigation
| Risk | Mitigation |
|---|---|
| Prompt injection / hallucination | untrusted input, strict schema, deterministic gates, approved templates |
| False negative hot lead | uncertain relevant leads are Warm or human, report recall and review misses |
| Duplicate outreach | unique event and identity keys, transaction, outbox constraints, two-message cap |
| Privacy | synthetic data, redact direct identifiers, no secrets in code, opt-out suppression |
| Model or CRM outage | retry, fallback/human, error queue, emergency dead letter and source replay |
| False merge | do not merge conflicting identifiers; no inference from names only |
| Cost and latency | bounded attempts, small structured output, per-event usage; future durable queue |

## Pilot plan
Review a blind synthetic dataset authored by another reviewer; rerun GPT harness after configuring paid API. Compare model/prompt variants, track failures by category, inspect consent and routing logs, then pilot only with approved data and real delivery sandbox after privacy and security review.
