### Devyani Arya

**I build healthcare AI systems that hold up in clinical production.**

Software Engineer (Product) at [Outcomes AI](https://www.outcomes.ai), building real-time clinical voice workflows, multi-tenant FHIR pipelines, and LLM automation.
2 years shipping production healthcare AI. Based in Bengaluru.

[![Oracle Cloud Certified](https://img.shields.io/badge/Oracle_Cloud_2025-AI_%26_DB_Certified-F80000?style=flat&logo=oracle&logoColor=white)](https://devyani.work)
[![B.Tech CSE](https://img.shields.io/badge/B.Tech_CSE-8.35_CGPA-4B6BFB?style=flat&logo=googlescholar&logoColor=white)](https://devyani.work)

&nbsp;

[![Website](https://img.shields.io/badge/Website-devyani.work-000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://devyani.work)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-devyani--arya-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devyani-arya-4a8500210)
[![Blog](https://img.shields.io/badge/Blog-Hashnode-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://devyaniarya.hashnode.dev)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-devyani-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/19776129/devyani-arya)

&nbsp;

---

#### What I'm building

**Clinical voice & healthcare AI infrastructure at [Outcomes AI](https://www.outcomes.ai).** I work across the full lifecycle of a production clinical workflow — ingesting multi-tenant patient data from S3 uploads into validated FHIR, reading live from EMRs (athenahealth, Oracle Cerner), and running real-time WebRTC/SIP voice agents that disposition calls without a telephony transfer. Most of my time goes to the unglamorous parts that decide whether any of this survives contact with production: atomic Redis `WATCH` merges, heuristic retrieval fallbacks, enterprise OIDC/SSO with single-use desktop handoff, and a zero-redeploy template pipeline feeding parallel LLM summarization.

| 16 | 3,474 | 610 | 2 yrs |
|:---:|:---:|:---:|:---:|
| FHIR resource types fetched live across EMRs | clinical speech utterances curated (~17 hrs ASR) | gold-set utterances benchmarked for medical WER | shipping production healthcare AI |

Python, TypeScript and Go services across AWS (S3, SQS, Lambda) and GCP (Vertex AI), backed by LiveKit, FastAPI, MongoDB and Redis.

#### Open source

> Smaller experiments where I get to understand a system by building it end to end.

| Project | What it does |
|---|---|
| **[milvus-raptor-indexing-RAG](https://github.com/devyani08/milvus-raptor-indexing-RAG)** | Hierarchical RAG for document QA — RAPTOR tree indexing over Milvus vector search. |
| **[gemini-invoice-extractor](https://github.com/devyani08/text-extraction-using-gemini-1.5-flash)** | Multimodal invoice analysis and natural-language Q&A, powered by Gemini 1.5 Flash. |

#### Track record

- **2023:** ML Engineer intern at Alcyone Technologies — multi-source data pipelines and Scikit-learn/XGBoost classifiers, evaluated on ROC-AUC and precision-recall.
- **2024:** B.Tech in Computer Science & Engineering (8.35 CGPA); chaired the ACM Student Chapter.
- **2025:** Joined Outcomes AI as a Data Curation & Fine-Tuning Engineer — built a forced-alignment clinical speech pipeline, benchmarked ASR on medical word-error rate, and shipped live athenahealth & Oracle Cerner FHIR integrations.
- **2025:** Oracle Cloud Infrastructure 2025 certified — Cloud Foundations, AI Foundations, and Database Management.
- **Dec 2025 to now:** Software Engineer, Product at Outcomes AI — own multi-tenant FHIR ingestion, Microsoft Entra ID SSO, LiveKit WebRTC/SIP voice, Go WebSocket STT streaming, and AWS Lambda LLM summarization.

> *The through-line: I moved from the data layer into the systems layer, so I ship models knowing how they behave under real clinical load — not just on a benchmark.*

#### Writing

> *"Good AI engineering is mostly systems engineering — the model is just one component in the pipeline."*

I write about AI engineering, RAG architectures, and lessons from production systems at **[devyaniarya.hashnode.dev](https://devyaniarya.hashnode.dev)**.

#### Tech

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) |
| **AI / Voice** | ![LiveKit](https://img.shields.io/badge/LiveKit-1FD5F9?style=flat-square&logo=livekit&logoColor=black) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Milvus](https://img.shields.io/badge/Milvus-00A1EA?style=flat-square&logo=milvus&logoColor=white) ![SIP](https://img.shields.io/badge/SIP-5A4FCF?style=flat-square) ![ASR / WER](https://img.shields.io/badge/ASR_/_WER-5A4FCF?style=flat-square) ![RAG](https://img.shields.io/badge/RAG-5A4FCF?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-5A4FCF?style=flat-square) |
| **Healthcare** | ![FHIR](https://img.shields.io/badge/FHIR-E1523D?style=flat-square&logo=hl7&logoColor=white) ![athenahealth](https://img.shields.io/badge/athenahealth-6A2C8F?style=flat-square) ![Oracle Cerner](https://img.shields.io/badge/Oracle_Cerner-F80000?style=flat-square&logo=oracle&logoColor=white) ![Clinical Triage](https://img.shields.io/badge/Clinical_Triage-0E8A6B?style=flat-square) |
| **Backend & Auth** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![WebSockets](https://img.shields.io/badge/WebSockets-4353FF?style=flat-square&logo=socketdotio&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-EB5424?style=flat-square&logo=auth0&logoColor=white) ![OIDC](https://img.shields.io/badge/OIDC-F78C40?style=flat-square&logo=openid&logoColor=white) ![Entra ID](https://img.shields.io/badge/Entra_ID-0067B8?style=flat-square&logo=microsoft&logoColor=white) |
| **Data & Cloud** | ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |

---

&nbsp;

**[devyani.work](https://devyani.work)** · engineer, builder.

Happy to talk about healthcare AI, voice agents, and backend systems: *devyaniarya77@gmail.com*

<sub>Community — former Chairperson, ACM Student Chapter · Google Developers Group.</sub>
