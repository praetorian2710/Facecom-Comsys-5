# 🧠 COMSYS Hackathon-5: Face Recognition & Gender Classification in Adverse Environments

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Framework](https://img.shields.io/badge/Framework-PyTorch-red)
![Domain](https://img.shields.io/badge/Domain-Computer%20Vision-green)
![License](https://img.shields.io/badge/License-Academic%20Use-orange)

This repository hosts documentation, resources, and references for **COMSYS Hackathon-5 (2025)**, organized as part of the **6th International Conference on Frontiers in Computing and Systems (COMSYS-2025)**.

The hackathon introduces the **FACECOM dataset**, designed to benchmark **robust face recognition and gender classification** under **adverse real-world visual conditions**.

---

## 📌 Overview

Computer vision systems often degrade severely under real-world conditions such as:

- Partial facial occlusion  
- Poor or uneven illumination  
- Motion blur  
- Fog, haze, and rain  
- Overexposure and sensor noise  

To address these challenges, the **FACECOM dataset** emphasizes robustness rather than ideal imaging scenarios.

The hackathon consists of two tasks:

| Task | Description |
|------|------------|
| **Task A** | Binary Gender Classification |
| **Task B** | Multi-Class Face Recognition (Identity Recognition) |

Final rankings use a **weighted evaluation strategy** prioritizing identity recognition.

---

## 📊 FACECOM Dataset

### Dataset Statistics

| Split | Number of Images |
|------|-----------------|
| Training | 3,500 |
| Validation | 750 |
| Test (Hidden) | 750 |
| **Total** | **5,000** |

### Adverse Visual Conditions

FACECOM includes diverse real-world degradations:

- Facial occlusion
- Low-light and uneven illumination
- Motion blur
- Fog and haze
- Rain artifacts
- Overexposure

---

## 🧪 Problem Statements

### 🔹 Task A: Binary Gender Classification

- Objective: Classify images as **Male** or **Female**
- Challenges:
  - Severe class imbalance
  - Visual degradation and occlusion
- Evaluation Metrics:
  - Accuracy
  - Precision
  - Recall
  - F1-score

---

### 🔹 Task B: Multi-Class Face Recognition

- Objective: Identify the correct **person ID**
- Challenges:
  - High intra-class variability
  - Reduced identity-specific cues
- Evaluation Metrics:
  - Accuracy
  - Macro-averaged F1-score

---

### 🔹 Final Scoring

Final rankings are computed as:

\[
S_{final} = 0.30 \times S_{TaskA} + 0.70 \times S_{TaskB}
\]

The higher weight for Task B reflects its increased complexity.

---

## 📥 Dataset Download

The FACECOM dataset is available for **academic and research purposes only**.

🔗 **Google Drive Download Link:**  
👉 **[Facecom](https://drive.google.com/file/d/1KXx1CW-BM3muxzCtmyhyv9xtWco_nDbL/view)**



