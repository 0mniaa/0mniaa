# Omnia Mahmoud

**AI engineer.** I build the retrieval and evaluation layer of LLM systems: the part that decides whether the model actually knows enough to answer.

<p align="center">
<a href="https://0mniaa.github.io/portfolio/"><img src="https://img.shields.io/badge/Portfolio-0mniaa.github.io%2Fportfolio-E4693B?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/omnia-mahmoud-910a11255"><img src="https://img.shields.io/badge/LinkedIn-Omnia%20Mahmoud-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:omniamahmoud1180@gmail.com"><img src="https://img.shields.io/badge/Email-omniamahmoud1180%40gmail.com-E4693B?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<img src="https://img.shields.io/badge/Alexandria-Egypt-4A473F?style=flat-square&logo=googlemaps&logoColor=white" alt="Alexandria, Egypt">
</p>

<p align="center">
<a href="https://0mniaa.github.io/portfolio/"><img src="portfolio1.png" width="760" alt="Omnia Mahmoud — portfolio"></a>
</p>

---

## What I work on

Retrieval-augmented generation, reranking, agentic workflows, and the evaluation that tells you which of them is actually working. Most of my work is in Python, on open models, deployed in containers rather than behind someone else's API.

- **Retrieval that can be measured** — dense, sparse, fusion, cross-encoder reranking, and the metrics that separate them (nDCG@10, Recall@k).
- **Agents with boundaries** — multi-step LangGraph workflows with explicit permissions, retries and abstention instead of open-ended loops.
- **Bilingual by default** — Arabic and English as first-class inputs, not a translation layer bolted on afterwards.
- **Local inference** — quantised GGUF models through llama.cpp when the system has to run on its own hardware.

## Selected work

The live case studies, with the numbers behind each one, are at **[0mniaa.github.io/portfolio](https://0mniaa.github.io/portfolio/)**.

| Project | What it is | Stack |
| --- | --- | --- |
| [**Bayyina**](https://github.com/0mniaa/bayyina) | Arabic-first document QA. Dense and BM25 retrieve in parallel, RRF fuses the rankings, a cross-encoder reranks, and a gate refuses when the evidence doesn't support an answer. nDCG@10 0.859 → 0.959 with the reranker. | Python · FastAPI · pgvector · BM25 · RRF · cross-encoder · LangGraph |
| [**SANAD**](https://0mniaa.github.io/portfolio/) *(in progress)* | Talk to your own databases in Arabic or English. It reads the schema, writes the SQL, runs it, and answers with the number and the query that produced it. | LangChain · LangGraph · text-to-SQL · MCP · local LLM |
| [**Careely**](https://0mniaa.github.io/portfolio/) *(private)* | The AI layer of a career platform: job recommendation, ATS resume-to-job matching with BGE + Qwen reasoning, and a document-aware career assistant. | BGE · Qwen · pgvector · cross-encoder · LangGraph · llama.cpp |
| [**Medical Assistant**](https://0mniaa.github.io/portfolio/) | Clinical QA over 191,808 DrugBank interaction pairs across 1,706 drugs. Three FAISS indexes, a fine-tuned Qwen, a seven-step agent for gaps, and guardrails that refuse dosage advice. | PyTorch · Transformers · FAISS · Qwen · Gradio |

## Stack

| | |
| --- | --- |
| **AI & ML** | Machine learning · deep learning · NLP · computer vision · recommender systems |
| **Generative AI** | LLMs · prompt engineering · agentic workflows · RAG · fine-tuning · structured outputs |
| **Retrieval** | Embeddings · FAISS · pgvector · BM25 · hybrid search · cross-encoder reranking |
| **Models** | PyTorch · Hugging Face Transformers · Qwen · BGE · llama.cpp (GGUF) · vLLM |
| **Orchestration** | LangChain · LangGraph · MCP · tool calling · multi-step workflows |
| **Data** | Python · SQL · C++ · pandas · data pipelines · unstructured data ingestion |
| **Backend** | FastAPI · PostgreSQL · Redis · Docker · Kubernetes · REST APIs · CUDA |
| **Evaluation** | nDCG@10 · Recall@k · MRR · precision@k · RAG and generation benchmarks |

## Currently

- Building SANAD: a bilingual text-to-SQL agent that compiles, validates and runs its own queries.
- Running the next Bayyina evaluation on a public multilingual benchmark instead of a ten-question set.

## Background

AI engineer at Digiations (2025–2026), building production RAG pipelines and multi-step LLM workflows. Generative AI track of the MCIT Digital Egypt Pioneers Initiative, where I built the Medical Assistant capstone. BSc in Computer Science and Artificial Intelligence, Sadat City University.

---

Open to AI engineering work. The fastest way to reach me is email.
