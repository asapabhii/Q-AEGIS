# Q-AEGIS Shield

Q-AEGIS Shield decides how sensitive a document is, how risky the access around it is, and what cryptographic protection it gets — in one pipeline, in real time, with every step written to an audit log a third party can verify without trusting us.

The premise is that a classification sitting in a spreadsheet is a liability the moment conditions change. Here the sensitivity label, the contextual risk, the five-agent assessment, the trust score, the policy decision, and the encryption profile are all bound into a single transaction. Nothing downstream can quietly disagree with what is recorded upstream.

## How it works

```
document ──▶ sensitivity classifier ──▶ contextual risk ──▶ five scoring agents ──▶ trust consensus
                    │                        │                      │                    │
                    └────────────────────────┴──────────────────────┴────────────────────┘
                                              │
                                     OPA/Rego policy gate
                                              │
                              AES-256-GCM · X25519MLKEM768 · ML-KEM-1024 + ML-DSA-87
                                              │
                              Merkle-chained, ML-DSA-87-signed audit ledger
```

- **Classification** runs a trained scikit-learn model and treats low confidence by escalating to the more sensitive label, never the less sensitive one. High-precision detectors (SSNs, secret markings) can only raise the label, never lower the model's.
- **Contextual risk** is computed from a closed snapshot of actor, device, and time. After-hours and new-device signals are derived server-side; a client cannot assert them.
- **The five agents** — security, compliance, contextual, quantum-readiness, sustainability — score in parallel. Each has its own wall-clock budget. A slow or failing agent returns a minimum-trust score rather than being dropped, so consensus never sees a silent gap.
- **Trust consensus** is a versioned weighted mean. Ambiguity resolves toward less trust.
- **The policy gate** is deterministic Rego compiled to WASM and evaluated in-process. It can override the AI outright. When no rule matches, the AI recommendation stands and the decision carries a null `rule_id` — that is a first-class outcome, not an error.
- **Encryption** selection is fail-closed. A missing post-quantum library means hybrid or PQ requests are refused; it does not mean falling back to AES.
- **The audit log** is append-only at the database level, Merkle-chained, and anchored by checkpoints signed with ML-DSA-87. An auditor pins the public key out of band and verifies inclusion and consistency proofs against it.

Side modules: Neo4j multi-hop attack paths, agentic RAG over pgvector that refuses to answer when it cannot ground the answer in retrieved records, and a QAOA migration ranker benchmarked against greedy and annealing baselines on an identical constraint set.

## Running it

You need Docker Desktop with the WSL2 backend, Python 3.10 on the host for the test suite, and Node 20+ for the frontend. The backend image is Python 3.13 and builds liboqs itself, so post-quantum tests run there rather than on the host.

Configuration lives in `.env` at the repository root. Copy `.env.example` and fill in the values — Postgres credentials, `JWT_SECRET`, a base64url 32-byte `CRYPTO_MASTER_KEY`, and a dev seed password. Nothing in that file is committed.

Bring up the stack:

```powershell
cd infra
docker compose --env-file ../.env up -d
```

Compose looks for its variables in `infra/.env` by default and that file does not exist. The `--env-file ../.env` flag is not optional; without it every variable resolves empty and compose aborts before touching anything.

Postgres is published on **15432**, not 5432 — host tooling must connect to `127.0.0.1:15432`, while containers reach each other on `postgres:5432`. The API is HTTPS on `8443` with a local CA in `infra/certs/`. Give Neo4j a minute on a cold start.

Build the schema and seed the development accounts. The runtime image ships application code and artifacts but not Alembic, so migrations run from the host:

```powershell
cd backend
$env:PYTHONPATH = "."
venv\Scripts\python.exe -m alembic upgrade head
venv\Scripts\python.exe -m app.db.seed
```

The frontend proxies `/api/*` to the HTTPS backend server-side, so the browser never has to trust the local CA:

```powershell
cd frontend
npm install
npm run dev
```

## Testing

The backend suite runs against a throwaway `qaegis_ci` database, not the live one — the live demo data and its audit chain stay untouched. Create it once, migrate it, and run:

```powershell
cd infra
docker compose --env-file ../.env exec postgres sh -lc 'psql -U "$POSTGRES_USER" -d postgres -tc "SELECT 1 FROM pg_database WHERE datname='"'"'qaegis_ci'"'"'" | grep -q 1 || psql -U "$POSTGRES_USER" -d postgres -c "CREATE DATABASE qaegis_ci OWNER \"$POSTGRES_USER\";"'

cd ../backend
$env:DATABASE_URL = ((Get-Content ../.env | Where-Object { $_ -like 'DATABASE_URL=*' } | Select-Object -First 1) -replace '^DATABASE_URL=', '' -replace '/qaegis(\?|$)', '/qaegis_ci$1')
$env:PYTHONPATH = "."
venv\Scripts\python.exe -m pytest --ignore=tests/test_classifier_synth.py --cov=app --cov-fail-under=70
```

About twelve minutes on this host, roughly a thousand tests, a 70% coverage floor. The suite pins the deterministic agent and embedding backends so it stays offline and reproducible; real-model tests are opt-in.

The live end-to-end smoke drives the running stack through the whole pipeline — classification, risk, all five agents, consensus, policy override, crypto, RAG, and a signed checkpoint that it verifies and then tampers with:

```powershell
cd backend
$env:PYTHONPATH = "."
venv\Scripts\python.exe scripts\smoke_e2e.py
```

Frontend:

```powershell
cd frontend
npm run lint && npm test && npm run build
```

## Configuration that matters

| Variable | Effect |
|---|---|
| `AGENT_LLM_BACKEND` | `anthropic` runs the five agents through a real Claude model; `deterministic` uses the reviewable heuristic scorers. Defaults to deterministic. |
| `AGENT_LLM_API_KEY`, `AGENT_LLM_BASE_URL`, `AGENT_LLM_MODEL` | Credentials and endpoint for the above. Changing any of them requires recreating the backend container. |
| `CLASSIFIER_MODEL_PATH` | Points at a trained joblib bundle. The image sets this itself; on the host it selects between the trained model and the keyword fallback. |
| `RAG_EMBEDDING_BACKEND` | `fastembed` for real transformer embeddings; `deterministic` for the offline test path. |
| `RAG_MIN_SIMILARITY` | The grounding floor. Below it, the RAG pipeline refuses instead of answering from weak matches. Defaults to 0.57, calibrated for governance-record text. |
| `AUTH_DEV_HEADER_BYPASS` | Enables the `X-Q-AEGIS-Actor-Role` development header. Must be false outside local and CI. |

## Security notes

- The `X-Q-AEGIS-Actor-Role` header is a development convenience, not authentication. Production runs on JWT, and every endpoint checks identity and role server-side. Hiding a control in the UI is not access control.
- liboqs is not independently audited. Hybrid and post-quantum profiles are real and verified, but they do not carry a certification this library does not have.
- Key management in this phase is environment-configured secrets, not an HSM.
- The audit tables reject UPDATE, DELETE, and TRUNCATE at the database level. There is deliberately no self-healing path — a broken chain is meant to stay visible.

## Documentation

- `SPEC.md` — architecture, algorithms, data model, encryption parameters. Read the section for the module you are touching.
- `PRD.md` — what is being built and why, with acceptance criteria.
- `docs/decisions.md` — implementation decisions and the conditions under which each is worth revisiting.
- `docs/data-dictionary.md` — schema reference.
- `AGENTS.md` — standing rules that apply to human contributors and AI agents alike.

## Contributing

Run `black --check .` and `flake8 .` in `backend/` before opening a PR; both use an 88-column limit. Changes under `backend/app/crypto/`, `backend/app/policy/`, and `backend/app/audit/` need review from the module owner — see `.github/CODEOWNERS`.
