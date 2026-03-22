# EDGE_PLAN.md

## 📌 Overview

This document explains how the emotional state prediction system can be deployed on:

- mobile devices
- edge environments
- offline systems

The goal is to ensure:

- low latency
- minimal resource usage
- privacy (no cloud dependency)

---

## 🧠 Deployment Strategy

### ✔ Model Choice

Current system uses:

- TF-IDF (text features)
- XGBoost (classification)

👉 Advantages:

- lightweight
- fast inference
- easy to deploy

---

## 📦 Model Size

Estimated:

- TF-IDF vocabulary (~3000 features) → ~5–10 MB
- XGBoost models (2 models) → ~5–15 MB

👉 Total system size:

```id="yccot4"
~15–25 MB
```

✔ Suitable for mobile deployment

---

## ⚡ Latency

Expected inference time:

```id="04np8x"
< 200 ms per request
```

Breakdown:

- Text vectorization → ~100 ms
- Model prediction → ~50 ms
- Decision logic → negligible

---

## 📱 Mobile Deployment Options

### Option 1 — ONNX (Recommended)

Convert models:

```id="o2rkue"
XGBoost → ONNX
```

Benefits:

- cross-platform (Android/iOS)
- optimized runtime
- faster inference

---

### Option 2 — TensorFlow Lite

Convert pipeline to TFLite:

- more complex
- useful if switching to neural models later

---

### Option 3 — Local API (Simple)

Run locally using:

- FastAPI / Flask

Architecture:

```id="2it8r7"
Mobile App → Local API → Model → Response
```

---

## 🔐 Privacy Considerations

- All processing is **on-device**
- No user data sent to server
- Suitable for:
  - mental health applications
  - journaling apps

---

## ⚖️ Tradeoffs

| Choice      | Pros        | Cons                          |
| ----------- | ----------- | ----------------------------- |
| TF-IDF      | fast, small | limited semantics             |
| XGBoost     | efficient   | less contextual understanding |
| Transformer | accurate    | heavy, slow                   |

---

## 🔧 Optimization Techniques

### ✔ Reduce Model Size

- Limit TF-IDF features (e.g., 2000 instead of 3000)
- Prune XGBoost trees

---

### ✔ Speed Improvements

- Cache TF-IDF vectorizer
- Batch predictions

---

### ✔ Memory Optimization

- Use float32 instead of float64
- Compress model files

---

## 🧠 Robustness on Edge

### 1. Short Inputs

```id="iwntfl"
if len(text) < 3 → uncertain
```

---

### 2. Missing Values

- Fill defaults locally
- Avoid runtime crashes

---

### 3. Contradictory Inputs

- Use decision rules:
  - stress overrides text in extreme cases

---

## 🔄 Offline Capability

System is fully offline:

✔ No internet required
✔ Instant response
✔ Works in low-connectivity environments

---

## 🚀 Future Edge Improvements

- Replace TF-IDF with **DistilBERT (quantized)**
- Use **ONNX Runtime Mobile**
- Add **personalization layer (on-device learning)**

---

## 🎯 Final Takeaway

This system is:

- lightweight
- fast
- privacy-preserving
- deployable on-device

👉 Designed not just for accuracy, but **real-world usability at scale**.

---
