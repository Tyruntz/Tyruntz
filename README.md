# Engelbertus Prayoga

**AI & Full-Stack Developer · Indonesia (UTC+7) · Remote-ready**

![Available](https://img.shields.io/badge/Status-Available%20for%20remote%20work-brightgreen?style=flat-square)

I build production-ready AI systems and web applications — from NLP pipelines and LLM fine-tuning to backend APIs and WhatsApp automation. I care about shipping reliable software that solves real problems.

---

## Core skills

![Python](https://img.shields.io/badge/Python-blue?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![NLP](https://img.shields.io/badge/NLP%20%2F%20TF--IDF-teal?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

---

## By the numbers

| | | |
|---|---|---|
| **7B params** — Llama2 fine-tuned | **80%+ accuracy** — AgriBot NLP target | **UTC+7** — async-friendly timezone |

---

## Featured projects

### MedCrypto — End-to-End Encrypted Medical Consultation Platform
> 🟢 Live: [medcrypto.duckdns.org](https://medcrypto.duckdns.org)

A web-based telemedicine platform where patient–doctor messages are encrypted **client-side** before reaching the server. The server stores only ciphertext — plaintext never touches the database or backend logs.

- AES-256-CBC client-side encryption via CryptoJS — zero server-side plaintext exposure
- Two-layer key hierarchy: DEK (Data Encryption Key) wrapped by KEK (Key Encryption Key)
- Full production stack: Flask + Gunicorn + Nginx + PostgreSQL + Docker Compose
- TLS 1.3 termination, Nginx rate limiting (5 req/min/IP), cryptographically random IV per message
- Automated deploy script with secret generation, DB migration, and health checks

**Threat model highlights:**
| Threat | Mitigation |
|---|---|
| Database breach | Only encrypted blobs stored — no plaintext |
| Network interception | TLS 1.3 + AES-256 double layer |
| Brute force login | Nginx rate limiting per IP |
| Key leakage | DEK/KEK separation; DEK volatile in browser memory |

`Python/Flask` `AES-256-CBC` `E2E Encryption` `PostgreSQL` `Docker` `Nginx` `Let's Encrypt` `CryptoJS`

🔗 [med-crypto-prod](https://github.com/Tyruntz/med-crypto-prod)

---

### Coffee Shop Booking & Reservation System
Full-stack web app for a coffee shop — online table reservations, menu ordering, and integrated payment processing via Midtrans payment gateway.

- Real-time reservation management with status tracking
- Midtrans payment gateway integration (Snap API)
- Admin dashboard for order & table management

`JavaScript` `PHP` `Midtrans API` `Payment Gateway`

🔗 [project-kerjapraktek](https://github.com/Tyruntz/project-kerjapraktek)

---

### AgriBot — Plant Disease Classifier
NLP-based text classifier that identifies plant diseases from natural language input. Built for Indonesian agricultural context with TF-IDF feature extraction and a custom preprocessing pipeline.

- TF-IDF vectorization with domain-specific stopword handling
- Target: 80%+ classification accuracy
- Designed for low-resource deployment environments

`Python` `NLP` `TF-IDF` `Scikit-learn`

🔗 [agribot](https://github.com/Tyruntz/agribot)

---

### VocaboostAI — End-to-End AI English Learning Platform (S.Kom Thesis)
> 🟢 Live in production

A full-stack AI-powered English grammar learning platform — from LLM fine-tuning to production deployment. Built as an S.Kom thesis, it integrates a QLoRA fine-tuned Llama2-7B chatbot, an NLP exercise system, real-time progress tracking, and a Supabase-backed admin dashboard — all shipped to production via Docker on RunPod.

**What I actually built:**
- Fine-tuned Llama2-7B with QLoRA (PEFT, 4-bit bitsandbytes) for domain-specific English tutoring — served via FastAPI on a Dockerized RunPod endpoint
- Secondary AI layer: Gemini-backed refinement pipeline chained after Llama2 output for improved response quality
- Hybrid exercise engine: on-demand Gemini question generation + Supabase-backed question bank, with AI-generated questions auto-saved to DB
- Full user session tracking: per-question progress, accuracy metrics, session replay, and admin statistics dashboard
- Row-level security (RLS) on Supabase, service role separation (anon vs. admin client), and JWT-gated API routes
- CI/CD via GitHub Actions → Docker build → DockerHub → RunPod GPU inference endpoint

**Architecture:**
```
Browser (Astro.js + React) → Supabase (Auth + DB + RLS)
→ FastAPI (Llama2-7B QLoRA, Docker, RunPod GPU)
→ Hugging Face Space (secondary NLP endpoint)
→ Gemini API (translation + response refinement)
```

`Python` `PyTorch` `HuggingFace` `QLoRA/PEFT` `bitsandbytes` `Llama2-7B` `Gemini API` `FastAPI` `Astro.js` `React` `Supabase` `PostgreSQL` `Docker` `RunPod` `GitHub Actions`

🔗 [vocaboostAI](https://github.com/Tyruntz/vocaboostAI) · [vocaboostAI-Image](https://github.com/Tyruntz/vocaboostAI-Image)

---

### Credit Scoring Model
Machine learning model for credit risk assessment. Evaluates applicant data to predict creditworthiness — built for cooperative/CU (Credit Union) lending context.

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

📧 Open for contracts — reach out via GitHub Issues or [email]
💼 [LinkedIn](#) · 🌐 [Portfolio](#)
