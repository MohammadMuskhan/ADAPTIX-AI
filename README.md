# ADAPTIX AI — Adaptive Learning Companion

**Learn Smarter. Adapt Faster. Achieve More.**

ADAPTIX AI is a full-stack educational technology demonstration with a React + Vite learning dashboard, FastAPI service, SQLite interaction store, and optional TensorFlow/Keras model-training workflow.

## Live website
https://adaptix-ai.ai.studio/

The live website is separately hosted. This repository contains a runnable reference implementation based on the project brief; it is **not claimed to be the original source or an exact clone** of the live deployment.

## Features
- Responsive dark purple/blue learning dashboard.
- Adaptive practice interface with sample multiple-choice questions and explanations.
- FastAPI endpoints for health, quiz questions, answer submission, progress, recommendations, and baseline prediction.
- SQLite persistence for submitted answers.
- TensorFlow/Keras training, evaluation, and prediction scripts.
- Student-grouped train/test split to reduce leakage.
- ElevenLabs introduction audio player.
- Synthetic sample dataset for an end-to-end demo.

## Run locally

### Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```
API docs: http://localhost:8000/docs

### Frontend (new terminal)
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. Optional frontend setting: `VITE_API_URL=http://localhost:8000`.

### Optional TensorFlow workflow
```bash
cd ml
pip install -r requirements.txt
python preprocess.py --input ../dataset/sample/demo_learning_interactions.csv --output processed_interactions.csv
python train.py --data processed_interactions.csv --out artifacts
python evaluate.py --data processed_interactions.csv --artifacts artifacts
python predict.py --attempts 5 --recent-accuracy 0.7 --avg-response-seconds 32 --hint-rate 0.2 --artifacts artifacts
```

## Dataset and research validity
The included CSV is **synthetic demonstration data**, not real student data. Scores from it are illustrative and must not be presented as evidence of real-world learning outcomes. For research-grade evaluation, obtain the ASSISTments dataset from https://sites.google.com/site/assistmentsdata/, review its terms, map fields to the documented schema, and split by student ID.

The backend prediction endpoint currently uses a transparent heuristic baseline; it does not automatically load the separately trained Keras model.

## API
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Service health |
| GET | `/api/quiz/questions?limit=5` | Sample quiz questions |
| POST | `/api/quiz/answer` | Save submitted answer |
| GET | `/api/dashboard/{student_id}` | Learner progress |
| GET | `/api/recommendations/{student_id}` | Topic recommendation |
| POST | `/api/model/predict` | Baseline probability estimate |

## Project structure
- `frontend/` — React + Vite + TypeScript
- `backend/` — FastAPI + SQLAlchemy + SQLite
- `ml/` — TensorFlow/Keras scripts
- `dataset/` — synthetic sample CSV and data notes
- `assets/voiceover/` — supplied ElevenLabs MP3
- `docs/` — architecture and project notes
- `tests/` — API smoke tests

## Limitations
Authentication and role-based access are not implemented. Some dashboard values are illustrative defaults. Recommendations are heuristic, and the API predictor is not the Keras model. No third-party ASSISTments dataset is bundled. Add security, privacy, monitoring, accessibility, and validated model evaluation before production use.

## Voice-over
The supplied audio is stored at `assets/voiceover/adaptix-introduction.mp3` and copied to `frontend/public/voiceover.mp3`.

## License
No license is asserted for third-party datasets or assets. Confirm ownership and usage rights before redistribution.
