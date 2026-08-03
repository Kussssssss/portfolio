# Nguyên Lâm — Portfolio & Technical Showcase

[![GitHub](https://img.shields.io/badge/GitHub-Kussssssss-181717?style=flat-square&logo=github)](https://github.com/Kussssssss)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nguyenkus-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/nguyenkus)
[![Email](https://img.shields.io/badge/Email-nguyenlh.work%40gmail.com-D14836?style=flat-square&logo=gmail)](mailto:nguyenlh.work@gmail.com)
[![Status](https://img.shields.io/badge/Role-AI_Engineer-FF7A2F?style=flat-square)]()

---

## Executive Summary

Personal portfolio website and engineering showcase of **Nguyên Lâm (Lam Hung Nguyen)** — AI Engineer focusing on Large Language Models (LLMs), Multimodal Systems, Retrieval-Augmented Generation (RAG), Vietnamese Natural Language Processing, and Reproducible MLOps Infrastructure.

---

## Background & Education

> **Current Role:** AI Engineer at **Coqnit Pte Ltd / L’espoir** *(03/2026 — Present)*  
> **Degree:** BSc in Computer Science, **University of Information Technology (UIT — VNU-HCM)** *(09/2022 — 06/2026)*  
> **Academic Standing:** GPA `8.84 / 10.0` · Recipient of 4 Academic Merit Scholarships  

### Honors & Key Metrics

* **1st Prize (Southern Region):** Vietnam Olympiad in Informatics for AI (*OLPAI 2025*) & National Consolation Prize
* **Peer-Reviewed Publications:** 3 papers published at international conferences and journals (*PACLIC 39*, *ICISN 2025*, *Journal of Computer Science and Cybernetics*)
* **Consolation Prize:** UIT Data Science Challenge 2024
* **Dataset Generation:** Built and validated 16,384 multi-hop reasoning claims for Vietnamese fact-checking (*ViMHopFC*)

---

## Technical Highlights & Key Metrics

| Metric Category | Value | Operational Context & Methodology |
| :--- | :--- | :--- |
| **Peer-Reviewed Papers** | `3` | Accepted at PACLIC 39, ICISN 2025, and JCC Journal |
| **ViMHopFC F1-Score** | `87.03%` | Multi-hop verdict and explainable evidence chain retrieval |
| **MTikGuard Accuracy** | `87.39%` | Real-time multimodal moderation across 4,700+ video streams |
| **GI-VQA F1-Score** | `95.34%` | Medical VQA via dual Attention-on-Attention fusion |
| **MLOps Standard** | `100% Tracked` | Model runs versioned via MLflow, DVC, DagsHub, and GitHub Actions |

---

## Featured Systems & Projects

### 01. ViMHopFC — Vietnamese Multi-Hop Explainable Fact-Checking
* **Tech Stack:** LLMs · RAG · FAISS · Qwen 2.5 · Llama-3 · Gemini 2.5 · GCP
* **Metrics:** 87.03% F1-Score | 16K+ Samples | 4 Reasoning Hops Max
* **Description:** Constructed a 16,384-sample multi-hop reasoning benchmark using a GCP pipeline with chain-of-thought prompting. Built a FAISS retrieval index and fine-tuned open-source LLMs (Qwen 2.5, Llama-3) to return predictions alongside verifiable evidence chains.

### 02. MTikGuard — Real-Time Multimodal TikTok Content Moderation
* **Tech Stack:** PyTorch · Multimodal Transformers · Apache Kafka · Spark Streaming · Apache Airflow
* **Metrics:** 87.39% Accuracy | 4,700+ Video Clips Evaluated
* **Description:** Engineered a streaming moderation architecture fusing video frame features, audio transcripts, and metadata. Deployed behind Kafka and Spark Streaming with Airflow orchestration to evaluate short-form content in real time. Published at **PACLIC 39 (2025)**.

### 03. GI-VQA — Multimodal Gastrointestinal Endoscopy Visual Question Answering
* **Tech Stack:** PyTorch · Attention-on-Attention · Meta-Stacking Ensemble · Medical CV
* **Metrics:** 95.34% F1-Score | 91.34% Combined Score
* **Description:** Developed a visual question answering framework for endoscopic imagery, handling image artifact removal and fusing feature representations via dual/parallel Attention-on-Attention pathways.

### 04. Vietnamese History RAG Chatbot
* **Tech Stack:** PhoGPT-4B · RAG · React · Vite · Python
* **Metrics:** 79.45% BERTScore | 50.31% BLEU-1 | 30K+ QA Pairs
* **Description:** Built a custom data pipeline generating 30,000+ QA pairs across 319 topics. Deployed a RAG architecture using PhoGPT-4B with a React/Vite interface to provide cited historical answers.

### 05. Coqnit / L’espoir — MLOps Infrastructure & Interpretable Modeling
* **Tech Stack:** Synthetic Data · SHAP · MLflow · DVC · DagsHub · FastAPI · Ollama · Docker
* **Metrics:** >90% Model Accuracy | 1,600 Synthetic Samples Generated
* **Description:** Designed schema and generated 1,600 synthetic interaction samples validated by an LLM eval framework. Built interpretable SVC models with SHAP analysis alongside an MLOps pipeline on DagsHub and asynchronous FastAPI endpoints.

---

## Research Publications

1. **MTikGuard: A Transformer-Based Multimodal System for Child-Safe Content Moderation on TikTok**
   * *Venue:* Proceedings of the 39th Pacific Asia Conference on Language, Information and Computation (PACLIC 39), Sep 2025.
   * *Focus:* Multimodal transformer fusion behind Apache Kafka and Spark Streaming backbones.

2. **FusionNetX: A Highly Effective Multimodal Framework for Skin Cancer Detection**
   * *Venue:* Journal of Computer Science and Cybernetics (JCC), Nov 2025.
   * *Focus:* Dermoscopic image and clinical patient metadata fusion framework.

3. **A Multimodal Approach Integrating Images and Their Metadata for Skin Cancer Detection**
   * *Venue:* International Conference on Intelligent Systems and Networks (ICISN), Nov 2025.
   * *Focus:* Lightweight metadata integration for vision-language detection models.

---

## Technical Skills & Toolchain

### Core Engineering & Modeling
* **Languages:** Python, C++, SQL
* **ML / Deep Learning:** PyTorch, TensorFlow, Hugging Face Transformers, LangChain, FAISS, XGBoost, SHAP

### Platform, Infrastructure & Data
* **MLOps & Serving:** Docker, MLflow, DVC, DagsHub, GitHub Actions, FastAPI, Ollama, Google Cloud Platform (GCP)
* **Data Engineering & Streaming:** Apache Kafka, Spark Streaming, Apache Airflow, Git

---

## Architecture & Codebase Design

The portfolio site is implemented as a lightweight, zero-dependency web application with the following technical characteristics:

```
portfolio/
├── index.html        # Main single-page application & component declarations
├── support.js        # Dynamic web component runtime & state management
├── image-slot.js     # Media placeholder custom element
├── README.md         # Technical overview & developer documentation
└── uploads/          # Static media assets & downloadable resume (PDF)
```

* **Zero Build Overhead:** Native browser execution with no transpilation step required.
* **Canvas Pipeline Animation:** Smooth 60fps HTML5 Canvas scroll film visualising the end-to-end model development lifecycle.
* **Design System:** Custom dark theme styled with Space Grotesk, Inter, and JetBrains Mono typography.

---

## Local Development & Deployment

### Running Locally
To launch the static development server:

```bash
npx serve .
```

### Source Control Workflow
To stage, commit, and push updates:

```bash
git add .
git commit -m "docs: update portfolio overview and project documentation"
git push
```

### Cloudflare Pages Setup
* **Framework Preset:** None
* **Build Command:** *(leave empty)*
* **Build Output Directory:** `/`

---

## Contact Information

* **Email:** [nguyenlh.work@gmail.com](mailto:nguyenlh.work@gmail.com)
* **LinkedIn:** [linkedin.com/in/nguyenkus](https://www.linkedin.com/in/nguyenkus)
* **GitHub:** [github.com/Kussssssss](https://github.com/Kussssssss)
* **Phone:** +84 326 279 240
* **Location:** Ho Chi Minh City, Vietnam

---

*Copyright © 2026 Nguyên Lâm. All rights reserved.*
