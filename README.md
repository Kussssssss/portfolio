<div align="center">

# Lam Hung Nguyen — AI Engineer

**LLMs · RAG · Multimodal · MLOps**

Vietnamese-language and multimodal AI, where the benchmark usually has to be built first.

[![Live site](https://img.shields.io/badge/Live-portfolio-FF9436?style=flat-square)](https://github.com/Kussssssss)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nguyenkus-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nguyenkus)
[![GitHub](https://img.shields.io/badge/GitHub-Kussssssss-181717?style=flat-square&logo=github)](https://github.com/Kussssssss)
[![Email](https://img.shields.io/badge/Email-nguyenlh.work%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:nguyenlh.work@gmail.com)

</div>

---

## About

AI Engineer at **Coqnit Pte Ltd**, BSc Computer Science from **UIT — VNU-HCM** (GPA 8.84/10, graduated 06/2026, 4 academic scholarships).

Most of my work sits in the same place: a domain where Vietnamese-language or multimodal data barely exists yet, so the first deliverable is the dataset. Three published papers, a graduation thesis graded 9.2/10, and a first prize at the national informatics olympiad for AI.

> [!NOTE]
> Open to full-time AI / ML Engineer roles.

| | |
| --- | --- |
| **Now** | AI Engineer at Coqnit Pte Ltd — synthetic data, interpretable models, MLOps |
| **Focus** | LLMs (RAG, fine-tuning) · Computer Vision · NLP · Gen AI · MLOps |
| **Education** | BSc Computer Science, UIT — VNU-HCM · 06/2026 |
| **Research** | 3 publications · thesis 9.2/10 |
| **Languages** | Vietnamese (native) · English (IELTS 6.5) |

---

## Publications

| Venue | Paper | Date |
| --- | --- | --- |
| **PACLIC 39** — Pacific Asia Conf. on Language, Information and Computation | MTikGuard: A Transformer-Based Multimodal System for Child-Safe Content Moderation on TikTok | 09/2025 |
| **ICISN** — Intl. Conf. on Intelligent Systems and Networks | A Multimodal Approach Integrating Images and Their Metadata for Skin Cancer Detection | 11/2025 |
| **J. of Computer Science and Cybernetics** | FusionNetX: A Highly Effective Multimodal Framework for Skin Cancer Detection | 11/2025 |

---

## Selected work

| # | Project | Result | Stack |
| --- | --- | --- | --- |
| 01 | **ViMHopFC** — Vietnamese multi-hop explainable fact-checking benchmark + RAG system | **87.03%** F1 · 16K+ generated samples | Gemini 2.5, FAISS, Qwen 2.5, Llama-3, GCP |
| 02 | **MTikGuard** — real-time child-safe moderation for TikTok | **87.39%** accuracy over 4,700+ videos | Transformers, Kafka, Spark Streaming, Airflow |
| 03 | **Medical VQA** — multimodal VQA for gastrointestinal endoscopy | **95.34%** F1 · 91.34% combined | PyTorch, Dual/Parallel AoA, meta-stacking |
| 04 | **Vietnamese History Chatbot** — end-to-end RAG with a custom dataset | **79.45%** BERTScore · 50.31% BLEU-1 | PhoGPT-4B, RAG, React/Vite, Python |
| 05 | **Pill Recognition & OCR** — prescription verification | **80.88%** mAP@50 on 9,500+ images | YOLO11x, PaddleOCR, Streamlit |
| 06 | **ViSceT5** — Vietnamese scene-text VQA (graduation thesis) | **9.2/10** | ViT5, QA-ViT, ConsFormer OCR |

<details>
<summary><b>Experience — AI Engineer, Coqnit Pte Ltd (03/2026 – present)</b></summary>

<br>

- Designed a data schema connecting frontend interaction data with backend processing, generating ~1,600 synthetic samples (900 tabular, 700 text) to address privacy constraints, validated with an LLM-based evaluation framework.
- Built SVC-based models on synthetic datasets achieving **>90% accuracy**, and applied SHAP for feature-importance analysis to improve interpretability.
- Developed an MLOps pipeline with DagsHub, MLflow and DVC for experiment tracking and reproducibility, with CI/CD automated through GitHub Actions.
- Implemented asynchronous FastAPI inference endpoints orchestrating LLM workflows via Ollama, enabling dynamic model loading.

</details>

<details>
<summary><b>Achievements</b></summary>

<br>

- **First Prize (Southern Region)** & National Consolation Prize — OLPAI 2025, VNOI · 12/2025
- Consolation Prize — UIT Data Science Challenge · 11/2024
- NVIDIA Anomaly Detection Certification (XGBoost, GANs, Autoencoders) · 04/2025
- 4 academic scholarships, UIT — VNU-HCM

</details>

---

## Skills

**LLMs & NLP** — Llama-3 · Qwen 2.5 · Gemini 2.5 · PhoGPT-4B · fine-tuning · prompt engineering · LLM evaluation · Hugging Face · PyTorch · LangChain

**Retrieval & RAG** — FAISS · vector search · embeddings · LangChain · Ollama · FastAPI · BERTScore · BLEU · LLM-as-judge

**Vision & Multimodal** — PyTorch · YOLO · TensorFlow · PaddleOCR · scene text · VQA · Vision Transformers · ensembling

**MLOps & Automation** — MLflow · DVC · DagsHub · FastAPI · Docker · Ollama · GitHub Actions · n8n · ComfyUI · GCP

**Data & Streaming** — Apache Kafka · Spark Streaming · Airflow · SQL · ETL · Python · C++ · Git

---

## The site

A single-file static portfolio: scroll-driven hero, a canvas-rendered pipeline animation, sticky publication cards and a horizontal skills carousel. No framework, no build step.

```
index.html      the whole site
support.js      runtime
image-slot.js   image component
assets/
  hero/         backdrop, character layers, avatar, grain
  work/         project and publication imagery
  cv/           CV (PDF)
```

### Run locally

```bash
npx serve .
# → http://localhost:3000
```

### Deploy — Cloudflare Pages

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Build command | *(empty)* |
| Output directory | `/` |

> [!TIP]
> Any static host works — GitHub Pages, Netlify, Vercel. The site has no server-side dependency.

---

## Contact

- **Email** — [nguyenlh.work@gmail.com](mailto:nguyenlh.work@gmail.com)
- **LinkedIn** — [linkedin.com/in/nguyenkus](https://www.linkedin.com/in/nguyenkus)
- **GitHub** — [github.com/Kussssssss](https://github.com/Kussssssss)
- **Phone** — +84 326 279 240
