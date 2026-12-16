# LeadFlow — Agentic lead automation assessment

A synthetic technology-services lead qualification and routing prototype. It captures website and Instagram-style leads, validates structured extraction, stores deduplicated records in SQLite CRM, applies deterministic scoring, and routes approved simulated follow-ups or human escalation. Includes a FastAPI dashboard, OpenAI GPT adapter using strict Structured Outputs, synthetic dataset, automated tests and documentation.

## Deliverables

- [Complete runnable source bundle](LeadFlow_Prewise_Assignment.zip) — extract this ZIP to access all source files, versioned prompts, schema, tests, dataset, architecture (Mermaid), README and scripts.
- [Captioned terminal demo video](LeadFlow_Prewise_Demo.mp4) — actual offline workflow results (Hot, Warm, Cold and adversarial). Rendered from executed program outputs, not an actual desktop screen recording.
- [Evaluation report](EVALUATION.md)
- [Scoring rubric](SCORING_RUBRIC.md)
- [Mini PRD](MINI_PRD.md)
- [Reflection and AI disclosure](REFLECTION.md)

## Run locally

1. Download and extract the source bundle. Open a terminal in its extracted directory.
2. Install Python 3.11+ dependencies: `python -m pip install -r requirements.txt`.
3. Execute `python -m unittest discover -s tests -v` and `python scripts/evaluate.py`.
4. Run `uvicorn leadflow.api:app --host 127.0.0.1 --port 8000`.
5. Open http://127.0.0.1:8000.

**Evaluation status:** 33 labelled synthetic events, 30 unique lead records; offline v2 score accuracy 97.0%, Hot recall 90.9%, routing accuracy 93.9%, field accuracy 97.4%, dedupe correctness 100%. Twelve workflow tests passed; API endpoint smoke tests passed. This is a small synthetic offline evaluation, not a measured GPT result. GPT integration and two versioned prompts are included, but a paid API key was not available to run live evaluation. Set your key locally (do not commit it), select `LEADFLOW_MODE=gpt` and run `python scripts/evaluate.py --mode gpt`. See the extracted README for detail.

**Privacy and disclosure:** only synthetic lead data. No external delivery or calendar booking. ChatGPT/Codex assisted with code, tests, documentation and demo. Candidate should review and explain all choices before presenting.
