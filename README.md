# Areeba Khaliq

I recently finished a BS in Computer Science at the University of the Punjab, Lahore (PUCIT). 

## Research

**Federated training and explainability for hybrid CNN-Transformer skin lesion classification** (May 2026 to
present). I compared three CNN-Transformer hybrids and MaxViT-Tiny on HAM10000, trained centrally and with
federated learning across five simulated hospitals. The best model (ConvNeXtV2-Tiny with EVA-02-Small)
reached 90.5% accuracy centrally and 88.5% federated, and Grad-CAM++ and attention rollout showed two
failure patterns on low-contrast lesions.

## Selected work

- **[DenseNet-skin-disease-classification](https://github.com/Areeba-Khaliq/DenseNet-skin-disease-classification)**:
  7-class skin lesion classifier on HAM10000. The train/test split is by lesion, so the score isn't inflated
  by repeat photos of the same lesion. Test macro-F1 0.74, macro ROC-AUC 0.96.
- **[acne-ai](https://github.com/Areeba-Khaliq/acne-ai)**: my final year project. I built the ML pipeline
  (three EfficientNet-B3 models for acne detection, type and severity, exported to ONNX) and the FastAPI
  backend, which runs inference asynchronously on Celery and Redis.
- **[accessguard](https://github.com/Areeba-Khaliq/accessguard)**: an access-review agent. Deterministic
  rules find the risky accounts and an LLM only explains them. The agent can't change anything itself;
  every fix needs a person's approval. 111 tests.
- **[DSA-for-nonTechStudents](https://github.com/Areeba-Khaliq/DSA-for-nonTechStudents)**: code, slides and
  practice sets from data structures classes I taught to students from non-technical backgrounds.

## Teaching and community

- Section Leader, Stanford Code in Place: CS106A (Python), and Probability for AI.
- Local Lead, NASA Space Apps Challenge 2026, Faisalabad (537 participants, 119 teams).
- CALICO Fall '26 (UC Berkeley): Bronze Brick (163rd of 486 teams) and Silver Brick (16th of 107 teams in
  Pakistan).

## Interests

Medical image analysis, evaluation that holds up (data leakage, class imbalance), and AI systems that keep
a person in the loop.

[Website](https://areeba-khaliq.github.io) · [LinkedIn](https://www.linkedin.com/in/areeba-khaliq/)
