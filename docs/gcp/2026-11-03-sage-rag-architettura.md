# Sage RAG — Architettura e Componenti (dal codice sorgente)

**Cartella:** `Cloud_Specialist/gcp-demo-sage/` · commit 03/11/2026 · template di partenza per progetto RAG su GCP.

---

## Architettura a 3 livelli (dipendenza unidirezionale)

```
webapp/ (FastAPI, HTTP) → domain/ (logica RAG pura) → integrations/ (client GCP)
```

| Livello | Responsabilità | Conosce |
|---|---|---|
| `webapp/` | Router HTTP (`/api/ask`, `/health`), schemi Pydantic, avvio app | FastAPI, `domain` |
| `domain/` | Chunking, retrieval (ricerca vettoriale), generazione risposta | `integrations` |
| `integrations/` | Client Vertex AI (embedding + Gemini), Firestore (vector search), BigQuery (logging) | Solo SDK GCP |

---

## Flusso richiesta `/api/ask`

1. **`webapp/apis/qa/router.py`**: riceve `POST /api/ask` con `{ question: string }`, valida con `QuestionRequest` (Pydantic).
2. **`webapp/apis/qa/service.py`**: chiama `domain.qa.generate_answer(question)`.
3. **`domain/qa/generation.py`** (`generate_answer`):
   - Calcola embedding della domanda via `integrations.llm.embeddings.embed_texts([question])` → Vertex AI `text-embedding-004` (768 dim).
   - Cerca chunk simili in Firestore via `integrations.firestore.chunks.find_nearest(embedding, k=5)` → `find_nearest` su campo `embedding` della collection `chunks`.
   - Costruisce prompt con chunk recuperati (o "nessun documento disponibile" se Firestore non c'è/fallisce).
   - Chiama `integrations.llm.generate.generate_answer(prompt)` → Vertex AI Gemini (`gemini-1.5-flash`).
   - Logga domanda + risposta + fonti su BigQuery via `integrations.bigquery.question_log.log_question(...)` (sincrono, non blocca se BigQuery non esiste).
4. Restituisce `{ answer: string, sources: Source[] }`.

---

## Componenti GCP usati

| Componente | Servizio | Dettagli |
|---|---|---|
| API | Cloud Run | Stateless, `POST /api/ask` + `GET /health`, porta 8080 (da `$PORT`) |
| Knowledge Base | Firestore Native | Collection `chunks`: `text`, `embedding` (array<float> 768), `metadata` (dict). Indice vettoriale su `embedding` per `find_nearest`. |
| LLM + Embedding | Vertex AI | **Nessuna API key**: ADC / service account runtime. Embedding: `text-embedding-004`. Generazione: `gemini-1.5-flash`. |
| Documenti sorgente | Cloud Storage | Bucket `<project_id>-sage-docs` (o `<prefisso>-sage-docs` se condiviso). |
| Analytics | BigQuery | Dataset `sage_analytics` (o `<prefisso>_sage_analytics`), tabella `question_log`: `question`, `answer`, `sources_json`, `timestamp`. |
| Container Registry | Artifact Registry | Repository Docker `europe-west6-docker.pkg.dev/<project>/sage/sage`. |

---

## Firestore e BigQuery: opzionali by design

- **Firestore assente** → `find_nearest` saltato, al modello passa "nessun documento disponibile". Gemini risponde con conoscenza generale o dice che non ha info. Log `WARNING` su Cloud Logging.
- **BigQuery assente** → `log_question` saltato, risposta non bloccata. Log `WARNING`.
- In entrambi i casi: visibilità su Cloud Run / Cloud Logging di cosa manca.

Vedi: `domain/qa/retrieval.py`, `integrations/bigquery/question_log.py`.

---

## Ingestion documenti (offline, non nell'API)

Script: `utils/ingest_documents.py`

1. Legge `.md` da `data/`.
2. Chunking: `domain/qa/chunking.py` → sliding window (chunk_size=500, overlap=50, separatori `\n\n`, `\n`, ` `).
3. Per ogni chunk: embedding via Vertex AI `text-embedding-004`.
4. Scrive su Firestore `chunks` con `document_id` + `chunk_index` come ID composto → **ri-ingestion sicura** (sostituisce, non duplica).

```bash
cd sources/backend
uv sync
uv run python utils/ingest_documents.py
```

> **Nota quota**: progetto nuovo → quota embedding bassa (429 `RESOURCE_EXHAUSTED`). Riprovare dopo ~1 min.

---

## Configurazione (nessun secret in repo)

| File | Scopo | In .gitignore |
|---|---|---|
| `sources/backend/.env` | `PROJECT_ID`, `LOCATION`, `SAGE_RESOURCE_PREFIX`, `FIRESTORE_DATABASE`, `BIGQUERY_DATASET`, `LOG_LEVEL` | ✅ |
| `devops/cloud/terraform.tfvars` | `project_id`, `region`, `resource_prefix` | ✅ |
| `devops/cloud/backend.hcl` | Bucket Terraform state (`<prefisso>-tfstate`) | ✅ |

**Esempio `.env`:**
```env
PROJECT_ID=its-ict-mario-rossi
LOCATION=europe-west6
SAGE_RESOURCE_PREFIX=           # vuoto = progetto dedicato
FIRESTORE_DATABASE=(default)
BIGQUERY_DATASET=sage_analytics
LOG_LEVEL=INFO
```

---

## Terraform: un solo ambiente (devops/cloud/)

| File | Risorse |
|---|---|
| `providers.tf` | Provider `google`, `google-beta`, backend GCS |
| `variables.tf` | `project_id`, `region`, `resource_prefix` |
| `locals.tf` | **Unico punto naming**: derivano tutti i nomi da `resource_prefix` |
| `services.tf` | Abilita API: `run`, `firestore`, `bigquery`, `artifactregistry`, `aiplatform`, `storage`, `iam` |
| `storage.tf` | Bucket documenti `<prefisso>-sage-docs` |
| `firestore.tf` | Database Firestore + indice vettoriale su `chunks.embedding` |
| `bigquery.tf` | Dataset + tabella `question_log` |
| `artifact_registry.tf` | Repo Docker `<prefisso>-sage` |
| `iam.tf` | Service account runtime `<prefisso>-sage-run` (ruoli minimi: `datastore.user`, `bigquery.dataEditor`, `aiplatform.user`) |
| `cloud_run.tf` | Servizio Cloud Run `sage` (o `<prefisso>-sage`), image placeholder ignorata (`lifecycle.ignore_changes`), ingress `ALL`, invoker `allUsers`. |

**Perché l'immagine non è in Terraform**: separazione pipeline infrastruttura (terraform.yml) vs applicazione (deploy.yml). Modifica codice → solo deploy.yml; modifica infra → solo terraform.yml.

---

## Deploy

### Locale (sviluppo)
```bash
cd sources/backend
gcloud auth application-default login   # ADC
uv run uvicorn sage.webapp.app:app --reload
curl -X POST http://localhost:8000/api/ask -H "Content-Type: application/json" -d '{"question": "Cos'\''è Sage?"}'
```

### Build + Push immagine
```bash
cd sources/backend
docker build -t europe-west6-docker.pkg.dev/<project>/sage/sage:manual .
docker push europe-west6-docker.pkg.dev/<project>/sage/sage:manual
```

### Deploy Cloud Run (manuale)
```bash
gcloud run deploy sage --project <project> --region europe-west6 \
  --image europe-west6-docker.pkg.dev/<project>/sage/sage:manual
```

### Pipeline CI/CD (GitHub Actions)
- **`terraform.yml`**: `plan` → approvazione manuale su issue → `apply`. Attivato manualmente (tab Actions → Run workflow).
- **`deploy.yml`**: push su `main` che tocca `sources/backend/**` → build Docker → push Artifact Registry → `gcloud run deploy`. Funziona **anche senza** Firestore/BigQuery creati.

---

## Test e Qualità Codice

```bash
cd sources/backend
uv run pytest          # test (chunking, health)
uv run ruff check .    # lint
uv run ruff format .   # formattazione
```

Struttura test:
- `tests/test_chunking.py`: sliding window, overlap, separatori.
- `tests/test_health.py`: endpoint `/health` risponde 200.

---

## Progetto dedicato vs condiviso

| | Dedicato (default) | Condiviso |
|---|---|---|
| `RESOURCE_PREFIX` | vuoto | `its-ict-sage-<nome>-<cognome>` |
| Bucket docs/state | `<project_id>-sage-docs` / `<project_id>-tfstate` | `<prefisso>-sage-docs` / `<prefisso>-tfstate` |
| Cloud Run / Artifact Registry | `sage` | `<prefisso>-sage` |
| Firestore database | `(default)` | `<prefisso>` |
| BigQuery dataset | `sage_analytics` | `<prefisso>_sage_analytics` |
| Service account runtime | `sage-run` | `<prefisso>-sage-run` (hash se >30 char) |

**Regola d'oro**: prefisso **identico** in 4 posti (`.env`, `terraform.tfvars`, GitHub var `RESOURCE_PREFIX`, argomento `setup-gcp-once.sh`). Mai cambiarlo dopo primo `terraform apply` (altrimenti state vuoto + risorse duplicate). Se va cambiato: prima `terraform destroy` col prefisso vecchio.

---

## Bootstrap una tantum (`.github/setup/`)

Script `setup-gcp-once.sh`:
1. Crea Workload Identity Federation pool + provider GitHub.
2. Crea service account `github-deployer` con ruoli per deploy (Cloud Run, Artifact Registry, Terraform state bucket).
3. Configura variabili repository GitHub (`GCP_PROJECT_ID`, `GCP_REGION`, `RESOURCE_PREFIX`, `WIF_PROVIDER`, `WIF_SERVICE_ACCOUNT`).
4. **Niente chiavi statiche**: auth via OIDC token da GitHub Actions.

---

## Pulizia risorse

```bash
cd devops/cloud
terraform destroy -var-file=terraform.tfvars
```

Risorse in free tier per uso didattico (Cloud Run scala a zero, Firestore/BigQuery hanno soglia mensile gratuita), ma `destroy` è best practice a fine corso.

---

## Domande di richiamo

1. Perché l'embedding si calcola **fuori** dall'API (script `ingest_documents.py`) e non dentro `/api/ask`?
2. Cosa succede se Firestore non esiste al momento della query? E se manca BigQuery?
3. Perché l'immagine Cloud Run è un placeholder in Terraform e viene aggiornata da una pipeline separata?
4. A cosa serve `resource_prefix` e dove deve essere identico?
5. Qual è la differenza tra `readiness` e `liveness` probe nel contesto di Cloud Run? (risposta: Cloud Run non le usa nativamente; qui sono simulate via `/health` e logica applicativa)

<details><summary>Risposte</summary>

1. **Costo e latenza**: l'embedding dei documenti si fa una volta (offline). Farlo a ogni richiesta rallenterebbe la risposta e costerebbe di più (chiamate Vertex AI per documenti già indicizzati).
2. **Firestore assente**: ricerca saltata, contesto = "nessun documento", Gemini risponde con conoscenza generale. **BigQuery assente**: log saltato, risposta non bloccata. In entrambi i casi: `WARNING` su Cloud Logging.
3. **Separazione responsabilità**: modifica codice → solo rebuild+deploy app (veloce, secondi). Modifica infra → solo Terraform (più lento, richiede approvazione). Evita `terraform apply` a ogni push.
4. `resource_prefix` distingue le risorse di studenti diversi nello **stesso progetto GCP condiviso**. Deve essere identico in: `.env`, `terraform.tfvars`, variabile GitHub `RESOURCE_PREFIX`, argomento `setup-gcp-once.sh`. Cambiarlo dopo `apply` = state vuoto + risorse duplicate.
5. Cloud Run gestisce scaling e health check nativamente (richieste HTTP su `/health` o porta). Le probe K8s-style (`readiness`/`liveness`) non si applicano direttamente; qui `/health` serve per verificare che il container sia vivo prima di ricevere traffico (Cloud Run lo usa come health check).

</details>