# Devyani Arya

**I build healthcare AI systems that hold up in clinical production.**

Software Engineer (Product) at **Outcomes AI**, building real-time clinical voice workflows, multi-tenant FHIR pipelines, and LLM automation.

2 years shipping production healthcare AI across EMR integrations, WebRTC/SIP calling, and backend infrastructure. Based in Bengaluru.

![OCI Certified](https://img.shields.io/badge/Oracle_Cloud-AI_%26_DB_Certified-18181b?style=flat-square)
![ACM](https://img.shields.io/badge/ACM_Student_Chapter-Former_Chair-18181b?style=flat-square)
![GDG](https://img.shields.io/badge/Google_Developers_Group-Community-18181b?style=flat-square)

[![Website](https://img.shields.io/badge/devyani.work-27272a?style=flat-square&logo=googlechrome&logoColor=white)](https://devyani.work)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-27272a?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devyani-arya-4a8500210)
[![Blog](https://img.shields.io/badge/Hashnode-27272a?style=flat-square&logo=hashnode&logoColor=white)](https://devyaniarya.hashnode.dev)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-27272a?style=flat-square&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/19776129/devyani-arya)

---

### What I'm building

**Clinical voice & healthcare AI infrastructure at Outcomes AI.**  
I work across the full lifecycle of production clinical workflows — from multi-tenant patient data ingestion and live EMR comprehension (athenahealth, Oracle Cerner) to real-time WebRTC/SIP voice calling, bedside avatar agents, and template-driven LLM summarization. I focus on the unglamorous parts that make AI systems reliable: atomic Redis state handling, retrieval fallbacks, enterprise OIDC/SSO, and zero-redeploy template pipelines.

<table width="100%">
  <tr>
    <td align="center" width="25%">
      <h3><strong>16</strong></h3>
      <sub>FHIR resource types<br/>fetched live across EMRs</sub>
    </td>
    <td align="center" width="25%">
      <h3><strong>3,474</strong></h3>
      <sub>clinical speech utterances<br/>curated (~17 hrs ASR data)</sub>
    </td>
    <td align="center" width="25%">
      <h3><strong>610</strong></h3>
      <sub>gold-set utterances<br/>benchmarked for medical WER</sub>
    </td>
    <td align="center" width="25%">
      <h3><strong>2 yrs</strong></h3>
      <sub>shipping production<br/>healthcare AI systems</sub>
    </td>
  </tr>
</table>

Python, TypeScript, and Go services across AWS (S3, SQS, Lambda) and GCP (Vertex AI), backed by LiveKit, FastAPI, MongoDB, and Redis.

---

### Selected systems

Production infrastructure and open-source AI experiments I've designed and shipped.

| System | What it does | Stack / Link |
| :--- | :--- | :--- |
| **Navigator Voice Pipeline** | Production clinical voice runtime supporting browser/app dispositions without telephony transfer, atomic Redis `WATCH` merges, heuristic retrieval fallbacks, and bedside avatar agents. | `Python` `LiveKit` `WebRTC` `SIP` `Redis` |
| **FHIR Patient Ingestion** | Event-driven multi-tenant pipeline turning S3 CSV/Excel uploads into validated FHIR resources via SQS long-polling, per-tenant catalogs, and presigned URLs for rejected rows. | `FastAPI` `S3` `SQS` `MongoDB` |
| **Clinical Call Summarizer** | Template-driven AWS Lambda LLM service running parallel completions with exponential backoff and jitter, outputting JSON, Markdown, and HTML with decoupled template storage. | `Python` `AWS Lambda` `Docker` |
| **Enterprise SSO & EMR Layer** | Microsoft Entra ID + Google OIDC authentication in Node.js with single-use desktop handoff codes, plus encrypted athenahealth & Oracle Cerner FHIR integrations. | `Node.js` `OIDC` `FHIR` `MongoDB` |
| **milvus-raptor-indexing-RAG** | Hierarchical RAG document QA pipeline combining RAPTOR tree indexing with Milvus vector search. | [Repo](https://github.com/devyani08/milvus-raptor-indexing-RAG) |
| **gemini-invoice-extractor** | Multimodal invoice analysis and natural-language Q&A web app powered by Gemini 1.5 Flash. | [Repo](https://github.com/devyani08/text-extraction-using-gemini-1.5-flash) |

---

### Track record

- **2023:** Machine Learning Engineer intern at **Alcyone Technologies** — built multi-source data pipelines and tuned Scikit-learn/XGBoost classifiers evaluated on ROC-AUC and precision-recall.
- **2024:** Graduated with a B.Tech in Computer Science & Engineering (**8.35 CGPA**); led the **ACM Student Chapter** as Chairperson.
- **2025:** Joined **Outcomes AI** as a Data Curation & Fine-Tuning Engineer — built a forced-alignment clinical speech pipeline, benchmarked ASR models on medical error rates, and shipped live athenahealth & Oracle Cerner FHIR integrations.
- **2025:** Earned three **Oracle Cloud Infrastructure 2025** certifications (Cloud Foundations, AI Foundations, and Database Management).
- **Dec 2025 to now:** **Software Engineer, Product** at **Outcomes AI** — owning multi-tenant FHIR ingestion, Microsoft Entra ID SSO, LiveKit WebRTC/SIP voice pipelines, Go WebSocket STT streaming, and AWS Lambda LLM summarization.

---

### Writing

> *"Good AI engineering is mostly systems engineering — the model is just one component in the pipeline."*

I write about AI engineering, RAG architectures, and lessons from building production systems.  
Read more at [**devyaniarya.hashnode.dev**](https://devyaniarya.hashnode.dev)

---

### Tech

| | |
| :--- | :--- |
| **Languages** | Python · TypeScript · Go |
| **AI / Voice** | LiveKit · WebRTC · SIP · PyTorch · ASR / WER · RAG · Milvus · FAISS · Scikit-learn · XGBoost |
| **Healthcare** | FHIR · EMR Integrations (athenahealth, Oracle Cerner) · Clinical Triage |
| **Backend & Auth** | FastAPI · Node.js · Next.js · WebSockets · OAuth 2.0 · OIDC · Microsoft Entra ID · SSO |
| **Data & Cloud** | MongoDB · Redis · AWS (S3, SQS, Lambda) · GCP (Vertex AI) · Docker |

---

<sub>[**devyani.work**](https://devyani.work) · engineer, builder.</sub>  
<sub>Happy to talk about healthcare AI, voice agents, and backend systems: [devyaniarya77@gmail.com](mailto:devyaniarya77@gmail.com)</sub>
