<div align="center">

# Hi, I'm Krish Bansal 👋

**CS @ Virginia Tech (May 2027)** · ML Engineering · Full Stack Development · LLM Systems · Data Engineering

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=2F81F7&center=true&vCenter=true&width=600&lines=Fine+tuning+and+serving+LLMs+on+an+8+GB+GPU;Shipping+full+stack+apps+from+database+to+UI;Building+infra+that+measures+itself;Every+number+backed+by+a+test)](https://krishbansalofficial.github.io)

[![Portfolio](https://img.shields.io/badge/Portfolio-E50914?style=for-the-badge&logo=googlechrome&logoColor=white)](https://krishbansalofficial.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krishbansalofficial/)
[![Email](https://img.shields.io/badge/Email-krishbansal45@vt.edu-630031?style=for-the-badge&logo=gmail&logoColor=white)](mailto:krishbansal45@vt.edu)

</div>

---

I build ML and full stack systems end to end: train the model, build the API and the UI around it, measure it, and report the result honestly, including when the fancy approach loses. Right now that means fine tuned text to SQL agents, an LLM gateway in Go, and reinforcement learning on a simulator where the ground truth is known.

**Open to new grad roles in ML engineering, full stack development, data engineering, and AI infrastructure (US, starting 2027).**

---

## 🚀 Featured Projects

### [Querycraft](https://github.com/krishbansalofficial/querycraft) · fine tuned text to SQL agent
`PyTorch` `Hugging Face` `LoRA / DoRA / QLoRA` `vLLM` `AWQ` `LightGBM` `FastAPI` `MCP`

Ask an analytics question in English, get back checked SQL, the rows, and a calibrated "not sure."
- Fine tuned 1.5B and 7B models on **BIRD**, with a trained table retriever, a run and repair loop, and a learned abstain model
- 7B DoRA agent hits **53.85 execution accuracy** on dev, beating its own single pass (51.63, p < 0.001) and zero shot
- 4 bit AWQ serves **2.2x faster** (360 ms p50) on a laptop RTX 4070 at **$0.0064 per 1k queries**
- Every number generated from logged runs with paired significance tests; CI replays cached completions and fails on prompt drift

### [Tollgate](https://github.com/krishbansalofficial/tollgate) · OpenAI compatible LLM gateway in Go
`Go` `Redis` `PostgreSQL` `k3s` `Argo CD` `OpenTelemetry` `Prometheus` `Grafana` `k6`

One endpoint in front of Anthropic, Groq, Gemini, and a local Ollama, live at [tollg.duckdns.org](https://tollg.duckdns.org).
- Virtual keys, atomic RPM + TPM token buckets in Redis Lua, exact match caching, retries, circuit breakers, and fallback routing
- **0.2 ms p50 gateway overhead at 4,000 rps on 2 CPUs**; profiling cut write syscalls and moved the knee from ~2,500 to ~4,000 rps
- Async spend ledger, full tracing with tail sampling, deployed via GitOps on a $0 Azure student VM

### [FundForge](https://github.com/krishbansalofficial/fundforge) · hedge fund simulator + ML lab
`Python` `FastAPI` `PostgreSQL` `Godot 4` `Next.js` `Gymnasium` `Stable Baselines3` `Kafka` `Debezium`

A co-op hedge fund game on a deterministic finance engine, used as an ML lab where the truth is known.
- Double entry ledger and SHA-256 hash chained command log: any game replays and verifies **to the cent**
- MaskablePPO vs a **PPO written from scratch**, off policy evaluation (PDIS, WPDIS, FQE) checked against simulator truth, conformal regime forecasting
- Postgres outbox → Debezium → Kafka features that match batch features byte for byte
- 339 backend tests + 18 Playwright end to end tests in CI; cut worst frame time from 2.1 s to 16.9 ms

### [Sentinel](https://github.com/krishbansalofficial/Sentinel) · change assurance runtime for AI coding agents (VT Hacks 14)
`Python` `FastAPI` `Electron` `React` `SQLite`

- Sandboxes AI coding agents on Windows with Job Objects and restricted tokens, attributing every child process
- Tamper evident hash chained journal and an Ed25519 signed "Change Passport" for every agent action
- Three clients on one OpenAPI contract (61 routes), 15 of 16 threat model findings fixed, **1,022 tests passing**

---

## 📊 More Work

| Project | What it does | Stack |
|---|---|---|
| [Regime Detection & Adaptive Trading](https://github.com/krishbansalofficial/econ-project) | Gaussian HMM market regimes on SPY + VIX; out of sample 2021 to 2026: **58% return, Sharpe 0.83, 34% lower volatility** than buy and hold | Python, hmmlearn, scikit-learn |
| [Real Estate Analyzer](https://github.com/krishbansalofficial/real_estate_analyzer) (VT Hacks 12) | Boosted trees on 428K+ listings across 45+ states, **R² = 0.975**, served in a full stack app | Azure ML, React, Node.js, PostgreSQL |
| Keshav Enterprises AI platform (private) | ELT pipeline, grounded RAG for customer replies, and an MLflow gate that **cut forecast MAPE 74%** on the one line where Prophet earned deployment | Python, PostgreSQL, ChromaDB, MLflow |

---

## 💼 Experience

- **Keshav Enterprises** · Intern (May to Aug 2026): ELT, RAG, and forecasting with deployment gating for a manufacturer
- **Dataism Lab for Quantitative Finance, VT** · Undergraduate Researcher (Oct 2025 to Aug 2026): hybrid CNN + Transformer for high frequency price direction
- **Uber** · Intern (Oct to Dec 2022): market analysis and product strategy for the "Uber Teens" prototype

---

## 🧠 Tech Stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**ML & LLMs**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-0081A5?style=flat-square&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

**Backend & Data**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

**Infra & Observability**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

<div align="center">

**Hiring for ML, full stack, data, or AI infra?** → [krishbansal45@vt.edu](mailto:krishbansal45@vt.edu) · [LinkedIn](https://www.linkedin.com/in/krishbansalofficial/)

</div>
