# ERROR_ANALYSIS.md

## 📌 Overview

This document presents a **data-driven error analysis** of the emotional state prediction system.

The analysis is based on **actual model failures observed on the test set**, focusing on:

- intensity prediction errors
- state misclassification
- role of metadata
- confidence and uncertainty behavior

---

## 📊 Summary of Observations

- **Emotional state prediction** is mostly accurate
- **Intensity prediction** is the main source of errors
- The model often:
  - underestimates high intensity
  - overestimates mild emotions

- **Uncertainty detection works well** for weak inputs

---

## 🔴 Failure Case 1 — Subtle Intensity Underestimation

**Text:**

```
lowkey felt pretty even...
```

- True: intensity = 5
- Predicted: intensity = 4
- State: correct

### ❌ Issue

Subtle wording (“lowkey”, “even”) hides strong internal intensity.

### 🔍 Cause

TF-IDF fails to capture **implicit emotional strength**.

### ✅ Improvement

- Add emphasis detection features
- Incorporate sentence-level embeddings

---

## 🔴 Failure Case 2 — Comparative Language Ignored

**Text:**

```
more tired than expected
```

- True: intensity = 2
- Predicted: intensity = 1

### ❌ Issue

Comparative phrase “more than expected” indicates higher intensity.

### 🔍 Cause

Model does not understand **relative expressions**.

### ✅ Improvement

- Add keyword features:
  - “more”, “less”, “very”

- Use n-grams instead of only unigrams

---

## 🔴 Failure Case 3 — Positive Bias in Intensity

**Text:**

```
felt lighter...
```

- True: intensity = 2
- Predicted: intensity = 3

### ❌ Issue

Positive words lead to inflated intensity prediction.

### 🔍 Cause

Model conflates:

- emotional polarity (positive/negative)
- emotional strength (intensity)

### ✅ Improvement

- Separate polarity and intensity features
- Add calibration layer

---

## 🔴 Failure Case 4 — Metadata Underutilization

**Text:**

```
felt distracted
```

- True: intensity = 5
- Predicted: intensity = 2
- Stress level: 4

### ❌ Issue

High stress not reflected in prediction.

### 🔍 Cause

Model relies more on text than metadata.

### ✅ Improvement

- Increase weight of stress feature
- Add interaction features (text × stress)

---

## 🔴 Failure Case 5 — Temporal Modifiers Ignored

**Text:**

```
locked in for a bit
```

- True: intensity = 1
- Predicted: intensity = 4

### ❌ Issue

Phrase “for a bit” reduces intensity, but model ignores it.

### 🔍 Cause

No understanding of **duration/temporal cues**.

### ✅ Improvement

- Add temporal phrase detection
- Include bigrams in TF-IDF

---

## 🔴 Failure Case 6 — Calm Intensity Overestimation

**Text:**

```
mind became quiet
```

- True: intensity = 2
- Predicted: intensity = 3

### ❌ Issue

Calm interpreted as strong calm.

### 🔍 Cause

Model lacks granularity within same emotion.

### ✅ Improvement

- Add intensity-specific training
- Use ordinal loss functions

---

## 🔴 Failure Case 7 — Comparative Reduction Missed

**Text:**

```
less tense
```

- True: intensity = 2
- Predicted: intensity = 1

### ❌ Issue

“less” reduces intensity but not to minimum.

### 🔍 Cause

Comparative language not modeled properly.

### ✅ Improvement

- Same as Case 2 (comparative feature engineering)

---

## 🔴 Failure Case 8 — Mixed Emotion Underestimation

**Text:**

```
shifted back and forth
```

- True: intensity = 5
- Predicted: intensity = 2
- State: mixed

### ❌ Issue

Emotional fluctuation usually indicates high intensity.

### 🔍 Cause

Model does not capture **emotional variability**.

### ✅ Improvement

- Add rule: mixed → higher intensity
- Use sequence-based models

---

## 🔴 Failure Case 9 — Moderate Intensity Bias

**Text:**

```
felt lighter
```

- True: intensity = 4
- Predicted: intensity = 3

### ❌ Issue

Model consistently underestimates moderate-high intensity.

### 🔍 Cause

Class imbalance or weak signal calibration.

### ✅ Improvement

- Apply class weighting
- Use calibration techniques

---

## 🔴 Failure Case 10 — Short Text Ambiguity

**Text:**

```
that helped a little
```

- True: calm
- Predicted: overwhelmed
- Confidence: 0.42

### ❌ Issue

Insufficient information in text.

### 🔍 Cause

Short inputs produce weak TF-IDF signals.

### ✅ Improvement

- Mark short inputs as uncertain
- Use fallback decision logic

---

## 📊 Key Insights

### 1. Intensity Prediction is Harder than State

- Emotional state classification is reliable
- Intensity lacks clear textual signals

---

### 2. Language Understanding Limitations

Model struggles with:

- comparative phrases (“less”, “more”)
- temporal modifiers (“for a bit”)
- mixed emotions

---

### 3. Metadata is Underutilized

- Stress and energy are strong signals
- Currently underweighted in model

---

### 4. Uncertainty Handling Works Well

- Low confidence correctly appears in ambiguous cases
- System avoids overconfident mistakes

---

## 🔧 Improvement Roadmap

### Feature Engineering

- Add comparative and intensity keywords
- Include n-grams
- Add text length feature

---

### Modeling

- Use ordinal regression for intensity
- Try lightweight transformer (DistilBERT)

---

### Decision Layer

- Increase reliance on stress/energy
- Add rules for mixed emotions

---

### Uncertainty

- Calibrate probabilities
- Expand heuristic rules

---

## 🎯 Final Takeaway

The system performs well for **clear emotional signals**, but struggles with:

- subtle language cues
- intensity estimation
- ambiguous or short inputs

Addressing these areas will significantly improve **real-world robustness**.

---
