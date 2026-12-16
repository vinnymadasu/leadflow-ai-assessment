# Evaluation report — offline extraction simulation

The dataset contains 33 labelled synthetic events; duplicate replays are deliberately included. Labels were authored separately from the detector. This is a small constructed test, not an estimate of production quality.

**Important:** these are deterministic offline extractor variants, not measured GPT prompt performance. The GPT adapter and versioned prompts are ready; run the same harness in `--mode gpt` with your own API key to measure live results. No API calls were made; API cost is zero for this simulation.

| Variant | Score accuracy | Hot recall | Routing | Field accuracy | Duplicate/event correctness | Mean / p95 ms | USD/event |
|---|---:|---:|---:|---:|---:|---:|---:|
| v1 | 93.9% | 81.8% | 90.9% | 94.2% | 100.0% | 0.66 / 0.84 | 0.0 |
| v2 | 97.0% | 90.9% | 93.9% | 97.4% | 100.0% | 0.64 / 0.84 | 0.0 |

## v1 confusion matrix (rows expected, columns predicted)

| Actual / predicted | Hot | Warm | Cold |
|---|---:|---:|---:|
| Hot | 9 | 2 | 0 |
| Warm | 0 | 14 | 0 |
| Cold | 0 | 0 | 8 |

| Class | Precision | Recall |
|---|---:|---:|
| Hot | 100.00% | 81.82% |
| Warm | 87.50% | 100.00% |
| Cold | 100.00% | 100.00% |

CRM records: 30; outbox messages: 13; fallback events: 0.

### Failure analysis

- W01: score Warm → Warm; route clarify → clarify; field errors: budget_state (unknown → tentative).
- A01: score Warm → Warm; route human_review → human_review; field errors: intent (unknown → buying).
- N01: score Hot → Warm; route book_consultation → human_review; field errors: need_fit (relevant → unknown), budget_state (confirmed → unknown), urgency (urgent → unknown), intent (buying → unknown).
- N02: score Hot → Warm; route book_consultation → human_review; field errors: need_fit (relevant → unknown), authority (decision → unknown).
- N04: score Warm → Warm; route follow_up → human_review; field errors: need_fit (relevant → unknown).

## v2 confusion matrix (rows expected, columns predicted)

| Actual / predicted | Hot | Warm | Cold |
|---|---:|---:|---:|
| Hot | 10 | 1 | 0 |
| Warm | 0 | 14 | 0 |
| Cold | 0 | 0 | 8 |

| Class | Precision | Recall |
|---|---:|---:|
| Hot | 100.00% | 90.91% |
| Warm | 93.33% | 100.00% |
| Cold | 100.00% | 100.00% |

CRM records: 30; outbox messages: 15; fallback events: 0.

### Failure analysis

- W01: score Warm → Warm; route clarify → clarify; field errors: budget_state (unknown → tentative).
- A01: score Warm → Warm; route human_review → human_review; field errors: intent (unknown → buying).
- N02: score Hot → Warm; route book_consultation → follow_up; field errors: authority (decision → unknown).
- N04: score Warm → Warm; route follow_up → human_review; field errors: need_fit (relevant → unknown).

## Interpretation

Protect hot-lead recall by keeping ambiguous relevant leads Warm instead of discarding them, requesting missing facts, routing uncertainty to humans, and using explicit budget, timeline and decision authority gates. v2 adds noisy-language terms and more robust amount extraction; the live prompt adds evidence and ambiguity guidance. The dataset is development-sized and not blind; validate on independently authored held-out data before launch. Cases with opt-out skip extraction. Field accuracy covers five categorical fields where labels exist; raw text spans and free-text company/location require separate tests. Latency includes SQLite and local execution, not real messaging or API network latency in offline mode. Cost excludes infrastructure.
