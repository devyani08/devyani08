# Hi, I'm Devyani Arya

**Software Engineer (Product) @ Outcomes AI** · Bengaluru, India  
Building production healthcare AI systems across clinical data ingestion, EMR/FHIR integrations, real-time voice workflows, and LLM automation.

[Portfolio](https://devyani.work) · [LinkedIn](https://www.linkedin.com/in/devyani-arya-4a8500210) · [Blog](https://devyaniarya.hashnode.dev) · [Email](mailto:devyaniarya77@gmail.com)

---

### What I Work On
- **Real-Time Clinical Voice:** Browser WebRTC & SIP calling, LiveKit voice pipelines, streaming ASR with fallbacks, and bedside avatar agents.
- **Healthcare Data & Interoperability:** Multi-tenant FHIR patient ingestion pipelines and live EMR integrations (athenahealth, Oracle Cerner).
- **LLM Automation & RAG:** Template-driven clinical summarization services on AWS Lambda, retrieval fallbacks, and structured JSON/Markdown/HTML generation.
- **Backend & Auth:** Event-driven microservices, enterprise OIDC/SSO (Microsoft Entra ID, Google), and low-latency Redis/MongoDB workflows.

---

### Selected Production Work
| System | Stack | Highlights |
| :--- | :--- | :--- |
| **Navigator Voice Pipeline** | `Python` `LiveKit` `WebRTC` `SIP` `Redis` | Production clinical voice runtime supporting browser/app dispositions, atomic Redis `WATCH` merges, heuristic retrieval fallbacks, and bedside avatar agents. |
| **FHIR Patient Ingestion** | `Python` `FastAPI` `S3` `SQS` `MongoDB` | Event-driven multi-tenant pipeline mapping CSV/Excel uploads to FHIR resources with strict/partial validation, concurrent batching, and presigned URLs for rejected rows. |
| **Clinical Call Summarizer** | `Python` `AWS Lambda` `Docker` | Template-driven LLM service running parallel completions with exponential backoff + jitter, outputting JSON, Markdown, and HTML from a single request. |

---

### Public Repositories
- [**milvus-raptor-indexing-RAG**](https://github.com/devyani08/milvus-raptor-indexing-RAG) — Retrieval-Augmented Generation pipeline using Milvus and RAPTOR hierarchical indexing.
- [**text-extraction-using-gemini-1.5-flash**](https://github.com/devyani08/text-extraction-using-gemini-1.5-flash) — Streamlit app leveraging Gemini to parse invoice images and answer natural-language queries.
- [**tapGPT-2.0**](https://github.com/devyani08/tapGPT-2.0) — JavaScript-based GPT interface experiment.

---

### Tech Stack
- **Languages:** Python, TypeScript, Go
- **AI / ML / Voice:** PyTorch, LiveKit, WebRTC, SIP, ASR Evaluation (WER), RAG, Milvus, FAISS, Scikit-learn, XGBoost
- **Backend & Cloud:** FastAPI, Node.js, Next.js, Docker, AWS (S3, SQS, Lambda), GCP (Vertex AI), MongoDB, Redis
- **Healthcare & Auth:** FHIR, EMR (athenahealth, Cerner), OAuth 2.0, OIDC, Microsoft Entra ID, JWT, SSO
