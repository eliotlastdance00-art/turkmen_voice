<p align="center">
  <img src="docs/logo.svg" alt="Turkmen Voice logo" width="120" />
</p>

<h1 align="center">Türkmen Ses · Turkmen Voice</h1>

<p align="center">
  <b>Crowdsourcing platform for a clean, verified Turkmen speech dataset, built to fine-tune Whisper and other speech-to-text models.</b><br/>
  Offline-first Flutter app · FastAPI backend with community review · one-command Whisper export
</p>

<p align="center">
  <a href="https://github.com/eliotlastdance00-art/turkmen_voice/actions/workflows/backend-ci.yml"><img src="https://github.com/eliotlastdance00-art/turkmen_voice/actions/workflows/backend-ci.yml/badge.svg" alt="Backend CI" /></a>
  <img src="https://img.shields.io/badge/Flutter-Android%20%C2%B7%20iOS-02569B?logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Whisper-fine--tuning-412991?logo=openai&logoColor=white" alt="Whisper fine-tuning" />
  <img src="https://img.shields.io/badge/version-0.4-blue" alt="version 0.4" />
</p>

<p align="center">
  <a href="#-why">Why</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-quick-start">Quick start</a> •
  <a href="#-api">API</a> •
  <a href="#-dataset-format">Dataset</a> •
  <a href="README.tk.md">🇹🇲 Türkmençe</a>
</p>

## 💡 Why

Turkmen is a **low-resource language**: speech-to-text models make many mistakes on it because there is very little open, clean, transcribed audio. This project closes that gap. Volunteers read short sentences aloud in a mobile app, other volunteers rate the recordings, and only approved clips are exported in a format ready for Whisper fine-tuning.

## ✨ Features

| | Area | What it does |
|---|---|---|
| 🎙 | **Recording** | 16 kHz · mono · 16-bit PCM WAV, the same format Whisper expects |
| 📴 | **Offline-first** | drift/SQLite queue on the phone with automatic sync when the network returns |
| 📚 | **Sentence packs** | 6 packs / 215 sentences, plus a bundled seed so text is available with no internet |
| ✍️ | **Own sentences** | Users can record their own text (alphabet and length checks) |
| 🔁 | **One sentence, one take** | A recorded sentence is never asked again (app check + server `409`) |
| 🛡 | **Server-side validation** | WAV check, measured duration, SHA-256, silence filter |
| ⭐ | **Community review** | Stars + "matches / doesn't match"; 3+ ratings → automatic approval |
| 🏆 | **Gamification** | 6 levels, 8 badges, daily streaks, leaderboard |
| 🧑‍💼 | **Admin panel** | Filter, listen, approve or reject, quality report, exports |
| 📦 | **Whisper export** | JSONL / Whisper JSONL / CSV / TSV / ZIP + `report.json`, plus fine-tuning scripts |
| ☁️ | **Deploy** | FastAPI Cloud (GitHub Actions) with Docker as a fallback |

## 🧭 How it works

```mermaid
flowchart LR
    subgraph Phone[Flutter app · offline-first]
        R[🎙 Record sentence] --> Q[(Local queue<br/>drift / SQLite)]
    end
    Q -- auto sync --> API[FastAPI backend]
    API --> V{Validate<br/>WAV · duration · SHA-256 · silence}
    V --> DB[(SQLite + audio)]
    DB --> RV[⭐ Community ratings]
    RV -->|3+ positive| AP[✅ Approved]
    AP --> EX[📦 Export<br/>Whisper JSONL / ZIP]
    EX --> FT[Whisper fine-tuning]
```

The backend follows Clean Architecture: domain entities are separate from the SQLite repository adapters, and routers only talk to services.

```
backend/app/
├── domain/         entities and rules, no I/O
├── services/       use cases: recordings, audio, ratings, dataset export, users, stats
├── repositories/   SQLite adapters
├── routers/        FastAPI endpoints
├── schemas/        Pydantic models
└── static/         admin panel
```

## 🚀 Quick start

### 1. Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt

python -m pytest tests -q                # contract, text-quality and seed-sync tests
python scripts/seed_demo.py --takes 40   # demo data for the leaderboard

DATA_DIR=app/data ADMIN_TOKEN=secret uvicorn app.main:app --host 0.0.0.0 --port 8000
python scripts/smoke_test.py --base-url http://127.0.0.1:8000/api/v1 --admin-token secret
```

- Admin panel: <http://127.0.0.1:8000/admin/>
- Swagger: <http://127.0.0.1:8000/docs>

### 2. Mobile app (Flutter)

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs

# emulator
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000/api/v1

# real phone on the same network
flutter run --dart-define=API_BASE_URL=http://192.168.1.50:8000/api/v1
```

APK: **Actions → Build Android APK** (set the `API_BASE_URL` repository variable), or `flutter build apk --release --dart-define=API_BASE_URL=...`.

### 3. Deploy (FastAPI Cloud)

```bash
# dashboard → App → Settings → Application Directory = backend
# environment: ADMIN_TOKEN (secret), PUBLIC_BASE_URL, DATA_DIR, CORS_ORIGINS
cd backend && fastapi deploy     # or push to main with the GitHub integration
```

> [!WARNING]
> FastAPI Cloud storage is ephemeral (SQLite and audio reset on redeploy). That is fine for a beta; for a real corpus plan Postgres + S3.

## 🔌 API

| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/health`, `/health/ready` | health checks (ready = disk is writable) |
| GET | `/api/v1/sentences`, `/sentences/packages`, `/sentences/random` | sentences |
| POST | `/api/v1/users/register` | anonymous account: `device_id` → persistent `tk_…` token |
| POST | `/api/v1/recordings` | multipart upload; **409** if the sentence is already recorded |
| GET | `/api/v1/recordings/{id}`, `/{id}/audio`, `/{id}/ratings` | recording, audio, ratings |
| DELETE | `/api/v1/recordings/{id}` | delete your own recording (withdraw consent) |
| GET | `/api/v1/users/me`, `/leaderboard`, `/stats/overview`, `/stats/me` | profile and leaderboard |
| GET | `/api/v1/ratings/queue` | other people's recordings to review |
| POST | `/api/v1/recordings/{id}/ratings`, `/{id}/report` | rate or report |
| GET | `/api/v1/admin/*` | requires `X-Admin-Token` (stats, approval, export) |

## 📦 Dataset format

- **16 kHz · mono · 16-bit PCM WAV**, 0.5–15 seconds
- Per recording: `duration_ms` (measured by the server), `sha256`, `community_score`, `rating_count`, `verified`, `speaker_id`, `category`, `package_id`
- Only **approved** recordings are exported

```bash
curl -H "X-Admin-Token: $TOKEN" $API/admin/export.zip -o bundle.zip
python backend/scripts/build_whisper_dataset.py --input dataset --output whisper_dataset
python backend/scripts/whisper_finetune.py --dataset whisper_dataset --model openai/whisper-small
```

## 🔄 CI/CD

| Workflow | What it does |
|---|---|
| `backend-ci.yml` | API contract tests (app ↔ backend), a smoke test against a live server, Docker image build |
| `build-apk.yml`, `build-release-apk.yml` | Android APK builds |
| `deploy-fastapi-cloud.yml` | Backend deploy to FastAPI Cloud |

## 📚 Docs

| File | Purpose |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Backend layers and key decisions |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | FastAPI Cloud deploy, checks, troubleshooting, VPS fallback |
| [docs/MASLAHATLAR.md](docs/MASLAHATLAR.md) | Next steps: quality, infrastructure, model (Turkmen) |

---

<p align="center"><sub>Built by <a href="https://github.com/eliotlastdance00-art">Osman</a> · Need a mobile app with a Python backend? <a href="https://www.fiverr.com/s/zAzbLoe">Hire me on Fiverr</a></sub></p>
