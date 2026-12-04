# 🏨 Hotel Aspect-Based Sentiment Analysis (ABSA)

An end-to-end **Aspect-Based Sentiment Analysis (ABSA)** web application that analyzes hotel customer reviews and identifies sentiment at an individual aspect level.

Instead of classifying an entire review as positive or negative, the application identifies specific hotel aspects such as **room quality, staff, food, cleanliness, location, pricing, amenities, and noise**, and predicts the sentiment associated with each aspect.

<p align="center">
  <a href="https://hotel-sentiment-analysis-qk4b.onrender.com/"><strong>🚀 Live Demo</strong></a> •
  <a href="https://github.com/pujithakoduru/hotel-sentiment-analysis"><strong>💻 GitHub Repository</strong></a>
</p>

---

## 🌐 Live Application

**Live Demo:** https://hotel-sentiment-analysis-qk4b.onrender.com/

**Deployment Platform:** Render

---

## ✨ Key Features

- **Aspect-Based Sentiment Analysis:** Extracts individual hotel-related aspects from customer reviews and classifies their sentiment as Positive, Neutral, or Negative.
- **Transformer-Based NLP:** Uses the Hugging Face `deberta-v3-base-absa-v1.1` model for aspect-level sentiment prediction.
- **Resilient Model Loading:** Loads the NLP model asynchronously, allowing the server to start without waiting for model downloads.
- **Lexicon-Based Fallback:** Provides an alternative sentiment analysis pipeline when model weights are unavailable or the application is running offline.
- **Asynchronous Batch Processing:** Processes multiple reviews through a background job queue with real-time progress tracking.
- **Concurrency-Safe Processing:** Uses unique job identifiers and separate result files to prevent conflicts between simultaneous users.
- **Intelligent Aspect Extraction:** Includes an expanded aspect vocabulary and idiomatic phrase filtering to reduce incorrect aspect detection.
- **Smart Clause Segmentation:** Separates compound sentences using contrast and coordinating conjunctions to improve sentiment attribution.
- **Interactive Analytics Dashboard:** Displays key performance indicators, aspect-level sentiment distributions, and Net Sentiment Scores.
- **CSV Upload and Export:** Supports bulk review analysis through CSV uploads and downloadable results.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| NLP Model | DeBERTa v3 Base ABSA |
| NLP Framework | Hugging Face Transformers |
| Deep Learning | PyTorch |
| Backend | Flask |
| Data Processing | Pandas |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Bootstrap 5 |
| Data Visualization | Chart.js |
| Deployment | Render |

---

## 📊 Sentiment Analysis

The application classifies sentiment for each detected hotel aspect into three categories:

| Sentiment | Description |
|---|---|
| Positive | The customer expresses satisfaction with the aspect. |
| Neutral | The customer expresses a factual or neutral opinion. |
| Negative | The customer expresses dissatisfaction with the aspect. |

### Supported Hotel Aspects

- Room Quality
- Staff and Service
- Food and Dining
- Cleanliness
- Location
- Price and Value
- Amenities
- Noise

### Net Sentiment Score (NSS)

The dashboard calculates the Net Sentiment Score for each aspect:

**NSS = % Positive − % Negative**

A higher score indicates more positive customer feedback, while a lower score indicates greater customer dissatisfaction.

---

## 🏗️ Project Architecture

```text
hotel-sentiment-analysis/
│
├── app.py
├── nlp_pipeline.py
├── requirements.txt
├── render.yaml
│
├── data/
│   └── sample_reviews.csv
│
├── results/
│   └── analysis_<job_id>.csv
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── analyze.html
│   ├── batch.html
│   └── dashboard.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └
