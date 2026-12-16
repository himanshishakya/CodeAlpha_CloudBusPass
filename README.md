# CodeAlpha_CloudChatbot

**CodeAlpha Cloud Computing Internship — Task 4: Making a Chatbot**

An AI-powered retrieval-based website chatbot built with **FastAPI** and a custom **TF-IDF + Cosine Similarity NLP engine**, seamlessly integrated into a commercial SaaS website interface.

## Key Features
- **Retrieval-Based NLP Engine (`app/nlp_engine.py`):** Tokenization, stop-word filtering, bigram matching, and TF-IDF cosine similarity trained on 12 commercial intents (`data/intents.json`).
- **Seamless Website Widget (`static/index.html`):** Floating bottom-right chat assistant with instant responses, confidence/latency telemetry, and clickable quick-reply chips.
- **Accuracy & Engagement Analytics (`/api/analytics`):** Tracks total queries, intent match accuracy, average confidence, and sub-millisecond response latency.

## Quick Start (Local)
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
python -m uvicorn app.main:app --reload
```
Open `http://127.0.0.1:8000` in your browser.
