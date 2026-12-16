# clearRx: Drug-Drug Interaction Assistant

[![CI](https://github.com/ashwinvijayakumar24/clearRx/actions/workflows/ci.yml/badge.svg)](https://github.com/ashwinvijayakumar24/clearRx/actions/workflows/ci.yml)

clearRx is a web app that takes a patient's medication list, checks every pair of
drugs, and shows a severity, an explanation and a recommendation for each pair.
It began as a HackGT team project by Ashwin Vijayakumar and Vaibhav Wudaru.

The repo has two parts, and they are not connected yet:

- **The web app**: a React dashboard, an Express API and a FastAPI service that
  asks an OpenAI model about each drug pair, or uses simple rules if no key is set.
- **A retrieval rebuild** in `ml/app`: a pipeline meant to answer questions from a
  small cited corpus, with an evaluation harness written before the retrieval code.

> This is a student project, not a medical device. Its output has not been
> clinically validated. Do not use it to make decisions about medication, and do
> not put real patient data in it.

## How the web app works

```
React dashboard (8080) -> Express API (3001) -> FastAPI service (8000) -> OpenAI or rules
                               |
                               +-> Supabase (patients, drugs, interaction logs)
                               +-> RxNorm and openFDA (drug search and details)
```

The FastAPI service (`ml/main.py`) knows six drugs by name, class and mechanism.
It puts those facts in a `gpt-4o-mini` prompt. When a drug is added to a patient,
the prompt also includes age, conditions and the full medication list. Without an
OpenAI key, or if the call fails, the service falls back to drug-class rules, such
as marking an anticoagulant with an NSAID as severe.

The service also embeds the six drugs with a sentence transformer, but it only uses
the result as a similarity score in the prompt. It does not retrieve documents,
which is the gap the rebuild addresses.

## The retrieval rebuild

The corpus is 27 short interaction write-ups, each with citations. The evaluation
set has 47 questions, 10 of which ask about pairs with no expected interaction.
Retrieval is scored separately from the generated answer.

So far only the keyword-overlap baseline has a saved result. These are its scores
on the 37 questions that have a correct document, looking at the top 5 chunks:

| Metric | Keyword baseline |
|---|---|
| Recall@5 | 0.568 |
| Precision@5 | 0.159 |
| Mean reciprocal rank | 0.454 |
| nDCG@5 | 0.482 |

Source: [ml/eval/reports/baseline.md](ml/eval/reports/baseline.md). That report also
shows a fact coverage of 0. This is a placeholder, because the baseline runs offline
with a stub judge that marks every fact as missing.

Code also exists for these steps, but the repo has no results for them:

- Dense retrieval with BGE embeddings and Pinecone, and answers from a local Ollama model.
- A comparison of fixed-size, recursive and semantic chunking.
- A check of how often the LLM judge agrees with human labels.

Hybrid search, reranking and streaming are planned in the
[design spec](docs/superpowers/specs/2026-07-02-clearrx-rag-rebuild-design.md) and not built.

## Run the tests and the baseline

These need no keys, models or network services:

```bash
cd ml
python3 -m venv venv && source venv/bin/activate
pip install -r requirements-dev.txt numpy langchain-text-splitters
python -m pytest                  # integration tests are skipped by default
python -m scripts.run_baseline    # rewrites eval/reports/baseline.*
```

## Run the web app

You need Node.js, Python and a Supabase project. The database schema is not in the
current tree, so create these tables first:

| Table | Columns the code uses |
|---|---|
| `patients` | `id` (uuid), `name`, `age`, `gender`, `conditions` (text[]), `medications` (text[]), `updated_at` |
| `drugs` | `name`, `common_uses` |
| `interaction_logs` | `patient_id`, `checked_meds` (text[]), `results` (jsonb), `created_at` |

Start each service in its own terminal, from the repo root:

```bash
# 1. ML service. OPENAI_API_KEY in ml/.env is optional.
cd ml && pip install -r requirements.txt && python main.py

# 2. API. Needs SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY in api/.env.
cd api && npm ci && npm start

# 3. Dashboard, at http://localhost:8080
cd frontend && npm ci && npm run dev
```

The first start of the ML service downloads the `all-MiniLM-L6-v2` embedding model.

## Layout

| Path | Contents |
|---|---|
| `frontend/` | React, TypeScript and Vite dashboard |
| `api/server.js` | Express API: patients, drug search, pairwise checks |
| `ml/main.py` | FastAPI service used by the web app |
| `ml/app/` | Retrieval pipeline, index builder and evaluation harness |
| `ml/data/` | Interaction corpus, evaluation questions and human labels |
| `ml/scripts/` | Baseline, dense and chunking experiment runners |
| `docs/superpowers/` | Design spec and implementation plans for the rebuild |

## Known limits

- The login page is a placeholder that accepts anything, and the API has no
  authentication. Run it only on your own machine.
- The confidence values returned by the ML service are fixed constants, not measurements.
- If the ML service is down, `POST /api/check-interactions` returns a 500 error,
  because the fallback function it calls was never written.
- The corpus and evaluation set are small, so the scores say little about drugs outside them.

## Contributors

- Ashwin Vijayakumar ([ashwinvijayakumar24](https://github.com/ashwinvijayakumar24)) and
  Vaibhav Wudaru (`vaibhavwudaru` and `vaibhavw30` in the git log) built the web app together.
- Vaibhav wrote the retrieval rebuild: `ml/app`, its corpus, evaluation set and tests.
