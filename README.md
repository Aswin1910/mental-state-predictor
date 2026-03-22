# 🧠 Emotional State & Decision Intelligence System

## 📌 Overview

This project builds an end-to-end system that:

- Understands user emotions from **journal text + contextual metadata**
- Predicts:
  - **Emotional State**
  - **Intensity (1–5)**

- Estimates **confidence and uncertainty**
- Recommends:
  - **What to do**
  - **When to do it**

- Outputs results in a structured file (`predictions.csv`)

👉 The focus is not just prediction accuracy, but **real-world decision-making under uncertainty**.

---

## 🚀 Problem Statement

Given user data:

- Journal text
- Sleep hours, energy level, stress level
- Time of day, ambience type
- Reflection quality
- Previous day mood

The system must:

1. Predict emotional state
2. Predict intensity (1–5)
3. Provide confidence and uncertainty awareness
4. Suggest actionable recommendations

---

## 🏗️ System Architecture

```text
Input (Text + Metadata)
        ↓
Feature Engineering (TF-IDF + Encoding + Scaling)
        ↓
Model 1 → Emotional State (Classification)
Model 2 → Intensity (Ordinal Classification)
        ↓
Uncertainty Module (Confidence + Rules)
        ↓
Decision Engine (What + When)
        ↓
predictions.csv
```

---

## 🧠 Approach

### 1. Feature Engineering

- **Text** → TF-IDF (max_features = 3000)
- **Numerical** → StandardScaler
- **Categorical** → OneHotEncoder

All combined using **ColumnTransformer** for a clean pipeline.

---

### 2. Models

| Task            | Type                         | Model   |
| --------------- | ---------------------------- | ------- |
| Emotional State | Multi-class classification   | XGBoost |
| Intensity       | Ordinal classification (1–5) | XGBoost |

#### Why XGBoost?

- Works well on small datasets (~1200 rows)
- Handles mixed feature types
- Fast and lightweight (edge-friendly)

---

### 3. Label Processing

- Emotional state → Label encoded
- Intensity → shifted from `[1–5] → [0–4]` for training

---

### 4. Uncertainty Modeling

- Confidence = max class probability
- `uncertain_flag = 1` if confidence < 0.6

Additional rule:

- Very short text → marked uncertain

---

### 5. Decision Engine (Core Logic)

Rule-based system using:

- predicted state
- intensity
- stress level
- energy level
- time of day
- uncertainty

#### Example Rules:

- High stress + high intensity → `box_breathing (now)`
- Calm + high energy → `deep_work (now)`
- Low energy → `rest (within_15_min)`
- Uncertain prediction → `light_planning (later_today)`

---

## 📂 Project Structure

```text
.
├── main.py
├── data.csv
├── requirements.txt
├── README.md
├── ERROR_ANALYSIS.md
├── EDGE_PLAN.md
├── outputs/
│   └── predictions.csv
```

---

## ⚙️ Setup Instructions

### 1. Install dependencies

```bash
pip install pandas numpy scikit-learn xgboost joblib
```

---

### 2. Run the project

```bash
python main.py
```

---

### 3. Output

File generated:

```text
outputs/predictions.csv
```

---

## 📄 Output Format

| Column              | Description               |
| ------------------- | ------------------------- |
| id                  | Unique identifier         |
| predicted_state     | Predicted emotional state |
| predicted_intensity | Intensity (1–5)           |
| confidence          | Model confidence (0–1)    |
| uncertain_flag      | 1 if uncertain            |
| what_to_do          | Recommended action        |
| when_to_do          | Recommended timing        |

---

## 🔍 Key Insights

- **Emotional state prediction is strong**
- **Intensity prediction is more challenging**
- Text contributes most (~60–70%)
- Metadata (stress, energy) improves performance significantly
- Uncertainty handling improves reliability

---

## ⚠️ Limitations

- Struggles with:
  - very short inputs (“ok”, “fine”)
  - comparative language (“less”, “more”)
  - mixed emotions

- TF-IDF lacks deep contextual understanding
- Small dataset limits generalization

---

## 🔧 Future Improvements

- Use lightweight transformer (DistilBERT)
- Add conversation history
- Improve intensity modeling (ordinal regression)
- Replace rule-based decisions with learned policies
- Add personalization

---

## 📱 Edge Deployment

- Model size: ~15–25 MB
- Latency: < 200 ms
- Fully offline (no internet required)

Deployment options:

- ONNX Runtime
- TensorFlow Lite
- Local API (FastAPI/Flask)

---

## 🎯 Highlights

- End-to-end ML pipeline
- Uncertainty-aware system
- Decision-making layer (not just prediction)
- Designed for real-world deployment

---

## 💬 Example Output

> “You seem slightly overwhelmed. Try a grounding exercise now.”

---

## 🧠 Final Note

This project focuses on:

- reasoning under uncertainty
- combining ML with decision systems
- building practical, deployable solutions

---
