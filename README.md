# NLP News Article Classifier

> **Course project** — Automatic category and subcategory classification of news articles  
> (e.g. *Politics → Indian Politics*, *Sports → Cricket*, *Technology → AI*)

---

## Table of Contents

1. [Project Overview](#1-project-overview)  
2. [Repository Structure](#2-repository-structure)  
3. [Part 1 — Data Collection](#3-part-1--data-collection)  
   - [Article Schema](#31-article-schema)  
   - [RSS Scraper](#32-rss-scraper)  
   - [Daily Scheduler](#33-daily-scheduler)  
4. [Part 2 — Database Design](#4-part-2--database-design)  
   - [Why Two Databases?](#41-why-two-databases)  
   - [Raw Database](#42-raw-database-nlp_raw)  
   - [Clean Database](#43-clean-database-nlp_clean)  
   - [Indexes](#44-indexes)  
5. [Part 3 — Data Cleaning](#5-part-3--data-cleaning)  
   - [Quality Ranking](#51-quality-ranking)  
   - [Cleaning Pipeline](#52-cleaning-pipeline)  
6. [Getting Started](#6-getting-started)  
   - [Prerequisites](#61-prerequisites)  
   - [Local Setup](#62-local-setup)  
   - [Docker Setup](#63-docker-setup)  
7. [Configuration](#7-configuration)  
8. [Running the Pipeline](#8-running-the-pipeline)  
9. [Testing](#9-testing)  
10. [Future Work](#10-future-work)  
11. [Contributing](#11-contributing)  

---

## 1. Project Overview

This repository implements the **data infrastructure** for a multi-part NLP project whose final goal is a classifier that can label any news article with both a **category** (*Politics*, *Sports*, *Technology*, …) and a **subcategory** (*Indian Politics*, *Cricket*, *Artificial Intelligence*, …).

This phase covers:

| Phase | Component | Status |
|-------|-----------|--------|
| **1** | Data collection (scraping) | ✅ Complete |
| **1** | Database design (MongoDB) | ✅ Complete |
| **1** | Data cleaning pipeline | ✅ Complete |
| 2 | Text preprocessing (tokenisation, stemming, …) | 🔜 Next group |
| 3 | Feature extraction (TF-IDF, word embeddings, …) | 🔜 Future |
| 4 | Classifier training & evaluation | 🔜 Future |
| 5 | Inference API / deployment | 🔜 Future |

---

## 2. Repository Structure

```
.
├── config/
│   └── settings.py          # All configurable values (reads from .env)
├── src/
│   ├── database/
│   │   ├── connection.py    # MongoDB client singleton (raw + clean DBs)
│   │   ├── models.py        # Article schema, JSON validator, index defs
│   │   └── repositories.py  # All DB read/write operations
│   ├── scraper/
│   │   ├── base_scraper.py  # Abstract base class for scrapers
│   │   ├── scrapers/
│   │   │   └── rss_scraper.py   # Generic RSS/Atom scraper (newspaper3k)
│   │   └── scheduler.py     # Daily job scheduler (runs at midnight UTC)
│   ├── cleaning/
│   │   ├── ranker.py        # Assigns quality rank 0 / 1 / 2 to each article
│   │   ├── url_fetcher.py   # Re-fetches URLs to fill missing fields
│   │   └── cleaner.py       # Orchestrates the full cleaning pipeline
│   └── pipeline.py          # Single entry-point: scrape → clean → promote
├── scripts/
│   └── run_daily.py         # Long-running scheduler service
├── tests/
│   ├── test_ranker.py
│   └── test_scraper.py
├── .env.example             # Copy to .env and fill in your values
├── docker-compose.yml       # MongoDB + pipeline in one command
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 3. Part 1 — Data Collection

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

## 4. Part 2 — Database Design

### 4.1 Why Two Databases?

| Database | Name | Purpose |
|----------|------|---------|
| **Raw** | `nlp_raw` | Stores every scraped article exactly as received. Never mutated after insert. Acts as a permanent safety net. |
| **Clean** | `nlp_clean` | Stores only quality-verified articles ready for NLP preprocessing. The `rank` field is stripped before storage. |

Both databases live on the **same MongoDB instance** but are logically isolated. This means:
- The raw archive is always recoverable even if downstream processing corrupts data.
- NLP models only ever read from `nlp_clean`, keeping concerns separated.
- The two DBs can be moved to separate MongoDB instances/Atlas clusters in production without any code changes (just update `MONGO_URI` / add a second URI env var).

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

## 5. Part 3 — Data Cleaning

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

### 5.2 Cleaning Pipeline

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

## 6. Getting Started

### 6.1 Prerequisites

- Python 3.11+
- MongoDB 6.0+ (local install or [MongoDB Atlas free tier](https://www.mongodb.com/atlas))
- OR Docker + Docker Compose (see §6.3)

### 6.2 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-org>/nlp-news-classifier.git
cd nlp-news-classifier

# 2. Create a virtual environment
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
copy .env.example .env          # Windows
# cp .env.example .env          # macOS / Linux
# Edit .env with your MongoDB URI and any other settings

# 5. Set PYTHONPATH so src/ and config/ are importable
$env:PYTHONPATH = "src;."       # Windows PowerShell
# export PYTHONPATH=src:.       # macOS / Linux

# 6. Run one full pipeline cycle (scrape today + clean)
python src/pipeline.py
```

### 6.3 Docker Setup

```bash
# Start MongoDB + the pipeline scheduler in one command
copy .env.example .env
# Edit .env as needed, then:
docker-compose up --build
```

MongoDB data is persisted in a named Docker volume (`mongo_data`) so it survives container restarts.

---

## 7. Configuration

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

## 8. Running the Pipeline

| Command | What it does |
|---------|--------------|
| `python src/pipeline.py` | Run one full cycle for today |
| `python src/pipeline.py --date 2026-03-10` | Back-fill a specific date |
| `python scripts/run_daily.py` | Start the long-running scheduler (blocks forever) |
| `pytest tests/` | Run all unit tests |

---

## 9. Testing

Tests live in `tests/` and use **pytest**.  
No MongoDB connection is required — DB calls are mocked where needed.

```bash
pytest tests/ -v
```

Current test coverage:
- `test_ranker.py` — full coverage of rank 0 / 1 / 2 logic
- `test_scraper.py` — scraper instantiation and parse_article output validation

---

## 10. Future Work

The following sections are **intentionally left for subsequent project phases**:

### Phase 2 — Text Preprocessing (`src/preprocessing/`)
- Tokenisation, lowercasing, stopword removal
- Stemming / lemmatisation (NLTK / spaCy)
- Language detection and filtering
- Store preprocessed tokens back into `nlp_clean.articles`

### Phase 3 — Feature Extraction (`src/features/`)
- TF-IDF vectors (scikit-learn)
- Word2Vec / FastText embeddings
- Contextual embeddings (BERT / multilingual models)

### Phase 4 — Classification (`src/classifier/`)
- Category labels: Politics, Sports, Technology, Business, Entertainment, Health, Science, …
- Subcategory labels: e.g. Politics → Indian Politics / US Politics / International
- Model candidates: Logistic Regression baseline → fine-tuned transformer
- Evaluation: macro-F1, confusion matrix, per-class precision/recall

### Phase 5 — API & Deployment (`src/api/`)
- FastAPI inference endpoint: `POST /classify` → `{category, subcategory, confidence}`
- Batch classify existing `nlp_clean` articles and store labels
- Model versioning

### DevOps / MLOps
- MongoDB Atlas for production hosting
- GitHub Actions CI for tests on every PR
- Weights & Biases or MLflow experiment tracking

---

## 11. Contributing

1. Branch off `main` with a descriptive name: `feature/preprocessing` or `fix/scraper-timeout`
2. Keep one logical change per PR
3. Run `pytest tests/` before opening a PR — all tests must pass
4. Document new environment variables in `.env.example` and this README
5. Update the **Future Work** section when you complete a phase

---

*Project written for the Natural Language Processing course — Overleaf documentation maintained separately.*
