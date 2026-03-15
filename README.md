# NLP News Article Classifier

> **Course project** — Automatic category and subcategory classification of news articles  
> (e.g. *Politics → Indian Politics*, *Sports → Cricket*, *Technology → AI*)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Repository Structure](#2-repository-structure)
3. [Phase 1 — Data Collection & Cleaning](#3-phase-1--data-collection--cleaning)
   - [Article Schema](#31-article-schema)
   - [RSS Scraper](#32-rss-scraper)
   - [Daily Scheduler](#33-daily-scheduler)
4. [Database Design](#4-database-design)
   - [Why Two Databases?](#41-why-two-databases)
   - [Raw Database](#42-raw-database-nlp_raw)
   - [Clean Database](#43-clean-database-nlp_clean)
   - [Indexes](#44-indexes)
5. [Data Cleaning Pipeline](#5-data-cleaning-pipeline)
   - [Quality Ranking](#51-quality-ranking)
   - [Cleaning Steps](#52-cleaning-steps)
6. [Phase 2 — Preprocessing](#6-phase-2--preprocessing)
7. [Phase 3 — Feature Extraction](#7-phase-3--feature-extraction)
8. [Phase 4 — Modelling](#8-phase-4--modelling)
9. [Phase 5 — Evaluation](#9-phase-5--evaluation)
10. [Phase 6 — Deployment](#10-phase-6--deployment)
11. [Frontend (web/)](#11-frontend-web)
12. [Getting Started](#12-getting-started)
13. [Configuration](#13-configuration)
14. [Running the Pipeline](#14-running-the-pipeline)
15. [Testing](#15-testing)
16. [Contributing](#16-contributing)

---

## 1. Project Overview

Multi-phase NLP project to classify news articles by **category** and **subcategory**.
Each phase is a separate team assignment. This README defines the shared architecture so
all phases can build on a common structure.

> **⚠️ CHOICE markers** — wherever a technology decision has not been locked in, this
> README marks it `⚠️ CHOICE` so the responsible team can pick before starting.

| Phase | Folder(s) | Description | Status |
|-------|-----------|-------------|--------|
| **1** | `src/database/` `src/scraper/` `src/cleaning/` | Data collection, database design, cleaning | ✅ Complete |
| 2 | `src/preprocessing/` | Text preprocessing | 🔜 Next team |
| 3 | `src/features/` | Feature extraction | 🔜 Future |
| 4 | `src/modelling/` | Model training | 🔜 Future |
| 5 | `src/evaluation/` | Evaluation & metrics | 🔜 Future |
| 6 | `src/deployment/` | Model serving API | 🔜 Future |
| — | `web/` | Frontend application | 🔜 Future |

---

## 2. Repository Structure

```
.
├── config/
│   └── settings.py              # All env-driven config (MongoDB URIs, feed list, …)
│
├── src/
│   ├── database/                # ✅ Phase 1 — MongoDB connection, schema, repositories
│   │   ├── connection.py
│   │   ├── models.py
│   │   └── repositories.py
│   │
│   ├── scraper/                 # ✅ Phase 1 — RSS scraping + daily scheduler
│   │   ├── base_scraper.py
│   │   ├── scrapers/
│   │   │   └── rss_scraper.py
│   │   └── scheduler.py
│   │
│   ├── cleaning/                # ✅ Phase 1 — Quality ranking + cleaning pipeline
│   │   ├── ranker.py
│   │   ├── url_fetcher.py
│   │   └── cleaner.py
│   │
│   ├── preprocessing/           # 🔜 Phase 2 — Tokenisation, normalisation, stopwords
│   │
│   ├── features/                # 🔜 Phase 3 — Feature / embedding extraction
│   │
│   ├── modelling/               # 🔜 Phase 4 — Classifier training & serialisation
│   │
│   ├── evaluation/              # 🔜 Phase 5 — Metrics, confusion matrix, reports
│   │
│   ├── deployment/              # 🔜 Phase 6 — Model serving API
│   │
│   └── pipeline.py              # Entry-point: scrape → clean (one full cycle)
│
├── web/                         # 🔜 Frontend application
│
├── scripts/
│   └── run_daily.py             # Long-running scheduler service
│
├── tests/
│   ├── test_ranker.py
│   └── test_scraper.py
│
├── .env.example
├── docker-compose.yml           # Runs the pipeline; MongoDB is a LOCAL INSTALL
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 3. Phase 1 — Data Collection & Cleaning

### 3.1 Article Schema

Every article (raw or clean) is stored as a single MongoDB document with the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `_id` | ObjectId | auto | MongoDB document ID |
| `url` | string | **yes** | Canonical URL of the article *(unique index)* |
| `title` | string | **yes** | Headline / title |
| `feed` | string | **yes** | Publisher / RSS feed name (e.g. `"BBC News"`) |
| `body` | string | **yes** | Main article body text (no navigation/boilerplate) |
| `type` | string | no | Content type: `"news"`, `"opinion"`, `"analysis"`, … |
| `pub` | string | no | Publication date — ISO-8601 (`"2026-03-11T09:00:00Z"`) |
| `ret` | string | no | Retrieval datetime — ISO-8601 (set automatically on insert) |
| `lang` | string | no | BCP-47 language tag (`"en"`, `"es"`, `"hi"`, …) |
| `refs` | array | no | List of URLs cited/referenced within the article |
| `sum` | string | no | Short summary / lede paragraph |
| `text` | string | no | Full raw page text (body + any ancillary content) |
| `rank` | int | raw only | Data-quality rank (see §5.1). Not stored in clean DB. |

> **Design note:** `body` vs `text` — `body` is the clean article text only (extracted by newspaper3k); `text` is the full page content which may include navigation, footers, etc. Only `body` is used for NLP tasks.

### 3.2 RSS Scraper

The primary collection method is an RSS/Atom feed scraper (`src/scraper/scrapers/rss_scraper.py`).

**How it works:**
1. Parses a list of RSS feeds defined in `config/settings.py → RSS_FEEDS`.
2. Filters entries published on the target date.
3. For each URL, uses **[newspaper3k](https://newspaper.readthedocs.io/)** to:
   - Download and parse the full article HTML.
   - Extract title, body text, publication date, language, and summary.
   - Run lightweight NLP (keyword extraction, sentence tokenisation) via NLTK.

**Adding a new news source** — no code changes needed, just add one dict to `RSS_FEEDS` in `config/settings.py`:

```python
RSS_FEEDS = [
    {"name": "My Source", "url": "https://example.com/feed.rss", "lang": "en"},
    ...
]
```

**Currently configured feeds:**

| Feed | Language |
|------|----------|
| BBC News – World | English |
| BBC News – Politics | English |
| Reuters – World | English |
| The Hindu | English |
| NDTV | English |
| Al Jazeera English | English |
| Times of India | English |

### 3.3 Daily Scheduler

`src/scraper/scheduler.py` uses the **[schedule](https://schedule.readthedocs.io/)** library to run `run_scrape_job()` once per day at a configurable UTC hour (default: **midnight**, `SCRAPE_HOUR=0`).

```
00:00 UTC → scrape all RSS feeds → insert new articles into nlp_raw.articles
```

Duplicate URLs are silently skipped via a MongoDB `$setOnInsert` upsert, so re-runs are safe and idempotent.

---

## 4. Database Design

### 4.1 Why Two Databases?

| Database | Name | Purpose |
|----------|------|---------|
| **Raw** | `nlp_raw` | Stores every scraped article exactly as received. Never mutated after insert. Acts as a permanent safety net. |
| **Clean** | `nlp_clean` | Stores only quality-verified articles ready for NLP preprocessing. The `rank` field is stripped before storage. |

MongoDB runs as a **local install** on the host machine (not containerised).
Both databases live on the same instance but are logically isolated:
- The raw archive is always recoverable even if downstream processing corrupts data.
- NLP models only ever read from `nlp_clean`, keeping concerns separated.

### 4.2 Raw Database (`nlp_raw`)

**Collection:** `articles`

```
nlp_raw
└── articles
    ├── _id         ObjectId
    ├── url         string  (unique index)
    ├── title       string
    ├── feed        string
    ├── body        string
    ├── type        string | null
    ├── pub         string | null
    ├── ret         string | null
    ├── lang        string | null
    ├── refs        array  | null
    ├── sum         string | null
    ├── text        string | null
    └── rank        int    | null   ← 0, 1, or 2
```

**Schema validation** is enforced at the MongoDB collection level using `$jsonSchema` with `validationLevel: "moderate"` (warnings, not hard errors on updates — allows partial re-fills during cleaning).

### 4.3 Clean Database (`nlp_clean`)

**Collection:** `articles`

Identical structure to `nlp_raw.articles` **minus** the `rank` field. Only documents that have passed the cleaning pipeline (rank 0 after all processing) are present here.

Future phases will add fields here (e.g. `category`, `subcategory`, `embedding`) — the schema is intentionally open.

### 4.4 Indexes

| Collection | Index | Type | Purpose |
|------------|-------|------|---------|
| `nlp_raw.articles` | `url` | Unique | Prevent duplicate inserts |
| `nlp_raw.articles` | `rank` | Single | Fast rank-based queries during cleaning |
| `nlp_raw.articles` | `feed` | Single | Feed-level analytics |
| `nlp_raw.articles` | `pub` (desc) | Single | Date-based filtering |
| `nlp_clean.articles` | `url` | Unique | Prevent duplicate upserts |
| `nlp_clean.articles` | `lang` | Single | Language filtering for multilingual models |
| `nlp_clean.articles` | `feed` | Single | Source-level queries |
| `nlp_clean.articles` | `pub` (desc) | Single | Date-based filtering |

---

## 5. Data Cleaning Pipeline

### 5.1 Quality Ranking

Every raw article is assigned a **rank** by `src/cleaning/ranker.py`:

| Rank | Meaning | Action |
|------|---------|--------|
| **0** | All fields present and non-empty | Promote directly to clean DB |
| **1** | Non-crucial fields missing (`type`, `pub`, `lang`, `refs`, `sum`, `text`) | Attempt recovery via URL re-fetch; re-rank afterwards |
| **2** | Crucial fields missing (`url`, `title`, or `body`) | Discard from raw DB — article is unusable |

**Crucial fields** are those without which the article is semantically useless for an NLP classifier.  
**Non-crucial fields** degrade metadata quality but the article body is still usable.

**Volume-based strategy:** Once the raw database reaches a meaningful size, a manual review pass can be done to inspect rank-1 articles at scale and decide whether the URL re-fetcher covered enough of them.

### 5.2 Cleaning Steps

`src/cleaning/cleaner.py` runs the following steps in order:

```
Step 1  Rank all unranked articles (newly inserted, rank = null)
           ↓
Step 2  For each rank-1 article:
           Re-fetch the URL using newspaper3k
           Fill in any recoverable missing fields
           Re-assign rank (may become 0 or stay 1)
           ↓
Step 3  Promote all rank-0 articles → nlp_clean.articles (upsert)
           ↓
Step 4  Delete all rank-2 articles from nlp_raw
```

The pipeline is **idempotent** — running it multiple times produces the same result.

**Full daily flow:**

```
00:00 UTC
  ├─ Scrape job: fetch today's articles → INSERT into nlp_raw.articles (rank = null)
  └─ Cleaning pipeline runs after scrape:
       Rank new articles → recover rank-1 → promote rank-0 → discard rank-2
```

---

## 6. Phase 2 — Preprocessing

**Folder:** `src/preprocessing/`  
**Reads from:** `nlp_clean.articles`  
**Writes to:** `nlp_clean.articles` (add preprocessed token fields)

Suggested tasks:
- Language detection / filtering
- Lowercasing, punctuation removal
- Tokenisation
- Stopword removal
- Stemming / lemmatisation

> ⚠️ **CHOICE — NLP library:** `nltk` or `spacy` (both are in `requirements.txt`)

> ⚠️ **CHOICE — Language scope:** English-only, or multilingual?
> The scraper collects English feeds by default but `lang` supports any BCP-47 tag.

---

## 7. Phase 3 — Feature Extraction

**Folder:** `src/features/`  
**Reads from:** `nlp_clean.articles` (preprocessed tokens from Phase 2)  
**Writes to:** `nlp_clean.articles` (adds a vector / embedding field)

> ⚠️ **CHOICE — Representation method** (pick one or compare):
> - **TF-IDF** — fast, interpretable, good baseline (`sklearn.TfidfVectorizer`)
> - **Word2Vec / FastText** — dense word-level embeddings (gensim)
> - **BERT / multilingual BERT** — contextual sentence embeddings (HuggingFace)

---

## 8. Phase 4 — Modelling

**Folder:** `src/modelling/`  
**Reads from:** `nlp_clean.articles` feature vectors (Phase 3)  
**Outputs:** trained model file(s) + category/subcategory label predictions

> ⚠️ **CHOICE — Classifier** (pick one or compare):
> - Logistic Regression (scikit-learn) — fast baseline
> - SVM (scikit-learn)
> - Random Forest
> - Fine-tuned BERT / DistilBERT (HuggingFace)

> ⚠️ **CHOICE — Label taxonomy:** decide the full list of categories and subcategories
> before training (e.g. Politics → Indian Politics / US Politics / International).

---

## 9. Phase 5 — Evaluation

**Folder:** `src/evaluation/`  
**Reads from:** model predictions vs ground-truth labels

Suggested outputs:
- Macro / micro F1, precision, recall
- Per-class breakdown table
- Confusion matrix
- Error analysis samples

> ⚠️ **CHOICE — Evaluation split strategy:** hold-out test set or k-fold cross-validation?

---

## 10. Phase 6 — Deployment

**Folder:** `src/deployment/`  
**Depends on:** trained model (Phase 4) + clean DB (Phase 1)

Accepts a raw article text or URL and returns predicted `category` + `subcategory`.

Placeholder endpoint shape:
```
POST /classify
Body:     { "text": "..." }   OR   { "url": "..." }
Response: { "category": "Politics", "subcategory": "Indian Politics", "confidence": 0.91 }
```

> ⚠️ **CHOICE — Web framework:** `FastAPI` (recommended, async, auto-docs) or `Flask`

> ⚠️ **CHOICE — Model serving:** load model file from disk at startup,
> or use a model registry (MLflow, etc.).

---

## 11. Frontend (`web/`)

**Folder:** `web/`  
A browser UI that lets a user paste an article URL or text and see
the predicted category/subcategory from the Phase 6 API.

> ⚠️ **CHOICE — Frontend stack:**
> - React (Vite)
> - Vue 3
> - Svelte
> - Plain HTML + JS (no build step, simplest)

The folder contains only a `.gitkeep` placeholder — the chosen framework's scaffold goes here.

---

## 12. Getting Started

### Prerequisites

- Python 3.11+
- **MongoDB 6.0+ — local install** on your machine ([download](https://www.mongodb.com/try/download/community))
- Docker Desktop (optional, for running the pipeline as a container)

### Local Setup

```powershell
# 1. Clone
git clone https://github.com/<your-org>/nlp-news-classifier.git
cd nlp-news-classifier

# 2. Virtual environment
python -m venv .venv
.venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Environment config
copy .env.example .env
# Edit .env — default MONGO_URI=mongodb://localhost:27017 works for a local install

# 5. Set PYTHONPATH
$env:PYTHONPATH = "src;."

# 6. Run one full pipeline cycle
python src/pipeline.py
```

### Docker Setup (pipeline only — MongoDB stays local)

```powershell
copy .env.example .env
docker-compose up --build
```

The Docker container connects to your local MongoDB at `host.docker.internal:27017`.
MongoDB data lives on your machine, not in Docker.

---

## 13. Configuration

All settings live in `config/settings.py` and are read from environment variables.  
Copy `.env.example` to `.env` and set:

| Variable | Default | Description |
|----------|---------|-------------|
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `RAW_DB_NAME` | `nlp_raw` | Raw database name |
| `CLEAN_DB_NAME` | `nlp_clean` | Clean database name |
| `RAW_COLLECTION` | `articles` | Collection name in raw DB |
| `CLEAN_COLLECTION` | `articles` | Collection name in clean DB |
| `SCRAPE_HOUR` | `0` | UTC hour for daily scrape (0–23) |

RSS feeds are configured directly in `config/settings.py → RSS_FEEDS` (list of dicts).

---

## 14. Running the Pipeline

| Command | What it does |
|---------|--------------|
| `python src/pipeline.py` | Run one full cycle for today |
| `python src/pipeline.py --date 2026-03-10` | Back-fill a specific date |
| `python scripts/run_daily.py` | Start the long-running scheduler (blocks forever) |
| `pytest tests/` | Run all unit tests |

---

## 15. Testing

Tests live in `tests/` and use **pytest**.  
No MongoDB connection required — DB calls are mocked.

```bash
pytest tests/ -v
```

| Test file | Coverage |
|-----------|----------|
| `tests/test_ranker.py` | Rank 0/1/2 logic |
| `tests/test_scraper.py` | Scraper instantiation + parse output |

Each phase should add its own test files under `tests/`.

---

## 16. Contributing

1. One branch per phase: `feature/preprocessing`, `feature/modelling`, etc.
2. One logical change per PR.
3. Run `pytest tests/` before opening a PR — all tests must pass.
4. Resolve all `⚠️ CHOICE` items for your phase before starting implementation.
5. Document any new environment variables in `.env.example` and this README.
6. Update the phase status table in §1 when your phase is complete.

---

*Course: Natural Language Processing — Overleaf report maintained separately.*
