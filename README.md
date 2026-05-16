# Engelbertus Prayoga

**AI & Full-Stack Developer · Indonesia (UTC+7) · Remote-ready**

![Available](https://img.shields.io/badge/Status-Available%20for%20remote%20work-brightgreen?style=flat-square)

---

My path into AI started with a real frustration: I work at an administrative services firm handling taxation and licensing, and I spent years watching manual processes that had no business being done by humans. That frustration pushed me into freelance — and eventually into fine-tuning a 7B-parameter language model for my S.Kom thesis, because that felt like the realest problem I could actually ship end-to-end.

I understand how real business workflows operate, not just the code layer. That's what I bring into every system I build — from model training and deployment to the person sitting on the other end wondering why their job still requires a spreadsheet.

---

## What I build

- AI-powered learning systems and LLM-backed chatbots
- Business automation tools (WhatsApp bots, workflow automation)
- NLP pipelines and classification systems
- Full-stack web platforms with production-grade backends
- Internal tools for real-world operational problems

---

## Core skills

![Python](https://img.shields.io/badge/Python-blue?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![NLP](https://img.shields.io/badge/NLP%20%2F%20TF--IDF-teal?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

---

## By the numbers

| | | |
|---|---|---|
| **7B params** — Llama2 fine-tuned (QLoRA) | **80%+ accuracy** — AgriBot NLP target | **UTC+7** — async-friendly timezone |

---

## Engineering mindset

I like building systems that are practical before they're elegant — things that work for the person using them, not just impressive in a demo. I care about the full stack: training a model means nothing if the deployment breaks, and a beautiful frontend means nothing if the backend can't scale.

---

## Featured projects

### VocaboostAI — End-to-End AI English Learning Platform
> 🟢 Live in production · S.Kom thesis project

A full-stack intelligent tutoring system combining a QLoRA fine-tuned Llama2-7B chatbot, hybrid NLP exercise engine, real-time session tracking, and a Supabase-backed admin dashboard. Deployed via Docker on RunPod GPU infrastructure.

- Fine-tuned Llama2-7B with QLoRA (PEFT, 4-bit bitsandbytes) — served via FastAPI on RunPod
- Multi-layer AI pipeline: Llama2 → Gemini refinement → HuggingFace Space secondary endpoint
- Full CI/CD: GitHub Actions → DockerHub → RunPod

`Python` `PyTorch` `HuggingFace` `QLoRA` `FastAPI` `Astro.js` `React` `Supabase` `Docker` `RunPod`

🔗 [vocaboostAI](https://github.com/Tyruntz/vocaboostAI)

---

### MedCrypto — End-to-End Encrypted Medical Consultation Platform
> 🟢 Live demo available

Patient–doctor messaging platform where all messages are encrypted client-side before reaching the server — AES-256-CBC via CryptoJS, two-layer key hierarchy (DEK + KEK), plaintext never stored in the database.

- Full production stack: Flask + Gunicorn + Nginx + PostgreSQL + Docker Compose + Let's Encrypt
- Rate limiting, TLS 1.3, cryptographically random IV per message
- Automated deployment script with secret generation, DB migration, and health checks

`Python/Flask` `AES-256-CBC` `E2E Encryption` `PostgreSQL` `Docker` `Nginx`

🔗 [med-crypto-prod](https://github.com/Tyruntz/med-crypto-prod)

---

### AgriBot — Plant Disease Classifier
NLP-based text classifier for Indonesian agricultural use cases. TF-IDF feature extraction with custom preprocessing pipeline. Target: 80%+ accuracy on disease identification from text input.

`Python` `NLP` `TF-IDF` `Scikit-learn`

🔗 [agribot](https://github.com/Tyruntz/agribot)

---

### Coffee Shop Booking & Reservation System
Full-stack web app with online table reservations, menu ordering, and Midtrans payment gateway integration (Snap API). Includes real-time reservation management and admin dashboard.

`JavaScript` `PHP` `Midtrans API` `Payment Gateway`

🔗 [project-kerjapraktek](https://github.com/Tyruntz/project-kerjapraktek)

---

### Credit Scoring Model
Machine learning model for credit risk assessment built for a Credit Union (CU) lending context. Evaluates applicant data to predict creditworthiness.

`Machine Learning` `Python` `Classification`

🔗 [cu-credit-scoring](https://github.com/Tyruntz/cu-credit-scoring)

---

### LocalOrder — Backend API
RESTful backend service for a local ordering platform. Handles product catalog, order lifecycle, and user management.

`Node.js` `REST API` `JavaScript`

🔗 [localorder-backend](https://github.com/Tyruntz/localorder-backend)

---

## What I can do for you

- **AI / ML integration** — Fine-tuning, NLP pipelines, embedding search, classification
- **Backend & APIs** — Node.js / Python REST APIs, GCP deployment, automation scripts
- **Chatbot & WhatsApp bots** — LLM-backed or rule-based bots for business workflows
- **Full-stack web apps** — End-to-end builds, fast iteration

---

## Work style

Async-first. I document my work, communicate proactively, and hit deadlines. Experienced working across timezones — UTC+7 with solid overlap into EU mornings and US evenings.

---

📧 Open for contracts — reach out via GitHub Issues
🌐 Portfolio: [add your link here]
