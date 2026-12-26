# Cross-Platform-for-identification-of-anonymous-identical-users-in-multiple-social-media# 🔗 IdentiLink — Cross-Platform Anonymous User Identification

## 📁 Project Structure

```
IdentiLink/
├── backend/
│   ├── app/
│   │   ├── main.py                          ← FastAPI entry point (CORS enabled)
│   │   ├── api/routes/
│   │   │   ├── identify_routes.py           ← POST /identify
│   │   │   ├── fake_detection_routes.py     ← POST /fake_detection
│   │   │   └── trust_score_routes.py        ← POST /trust_score
│   │   ├── services/
│   │   │   ├── identity_service.py          ← BERT + TF-IDF + Stylometry matching
│   │   │   ├── fake_detection_service.py    ← SVM fake/real classifier
│   │   │   └── trust_score_service.py       ← Combined trust score
│   │   ├── feature_engineering/
│   │   │   ├── bert_embeddings.py           ← BERT semantic embeddings
│   │   │   ├── stylometry_features.py       ← Writing style features
│   │   │   ├── tfidf_features.py            ← TF-IDF vectorizer
│   │   │   ├── username_similarity.py       ← RapidFuzz username matching
│   │   │   ├── bio_similarity.py            ← RapidFuzz bio matching
│   │   │   ├── feature_combiner.py          ← Combine BERT + stylometry
│   │   │   └── feature_builder.py           ← Build dataset features (run once)
│   │   ├── analysis/
│   │   │   └── content_analysis.py          ← TextBlob sentiment analysis
│   │   ├── ml_models/
│   │   │   └── fake_account_classifier.py   ← SVM training script (run once)
│   │   ├── dataset_pipeline/
│   │   │   ├── combine_datasets.py          ← Merge platform CSVs (run once)
│   │   │   └── preprocess_dataset.py        ← Clean dataset (run once)
│   │   └── training/
│   │       └── train_bert_model.py          ← Fine-tune BERT (optional)
│   ├── dataset/
│   │   ├── raw/                             ← Put your CSV files here
│   │   └── processed/                       ← Auto-generated CSVs
│   ├── models/
│   │   └── fake_account_model.pkl           ← Trained SVM model
│   └── requirements.txt
└── frontend/
    └── index.html                           ← Open this in browser
```

---

## 🚀 How to Run

### Step 1 — Install dependencies
```bash
cd backend
pip install -r requirements.txt
python -m textblob.download_corpora   # download TextBlob data
```

### Step 2 — Start the backend
```bash
cd backend
uvicorn app.main:app --reload
```
Backend runs at: http://localhost:8000

### Step 3 — Open the frontend
Just open `frontend/index.html` in your browser. No server needed.

---

## 🔌 API Endpoints

| Method | Endpoint          | Body                    | Returns                        |
|--------|-------------------|-------------------------|-------------------------------|
| POST   | `/identify`       | `{"username": "alice"}` | Top 5 cross-platform matches  |
| POST   | `/fake_detection` | `{"username": "alice"}` | `{"account_type": "real"}`    |
| POST   | `/trust_score`    | `{"username": "alice"}` | Trust score + top match       |
| GET    | `/`               | —                       | Health check                  |

---

## ⚙️ How It Works

### Match % Formula
```
Score = 0.4 × BERT_similarity
      + 0.2 × TF-IDF_similarity
      + 0.2 × Username_similarity
      + 0.2 × Stylometry_similarity
```

### Trust Score Formula
```
Real account:  trust = match% × 0.8 + 20
Fake account:  trust = match% × 0.5
```

### Sentiment
TextBlob polarity → Positive / Negative / Neutral
