# 🧠 R2R: Production-Ready Multimodal RAG & Knowledge Graph Engine

![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)
![REST API](https://img.shields.io/badge/API-RESTful-009688?style=flat-square&logo=fastapi&logoColor=white)
![Vector Search](https://img.shields.io/badge/Search-Hybrid%20RAG%20%2B%20Graph-6C63FF?style=flat-square)
![Auth](https://img.shields.io/badge/Security-RBAC%20Enabled-FF6B6B?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An open-source, production-ready Retrieval-Augmented Generation (RAG) engine designed for full-stack and backend engineers building scalable AI search systems. It combines multimodal document ingestion, hybrid vector search, knowledge graphs, and built-in administration controls behind a unified REST API.

---

## ✨ Core Features

- 📄 **Multimodal Document Ingestion:** Automatically parses, chunks, and embeds PDFs, text documents, and multimodal files into searchable vector representations.
- 🔍 **Hybrid Search & Knowledge Graph:** Combines dense vector similarity search (RAG) with entity/relationship extraction (Knowledge Graph) to answer complex, multi-hop queries.
- 🗂️ **Document Versioning & Lifecycle:** Tracks document updates, revisions, and metadata to keep retrieval indexes consistent over time.
- ⚡ **Production REST API:** Exposes clean, typed endpoints for ingestion, semantic search, graph queries, and agentic RAG responses.
- 🔐 **Built-In Authentication & RBAC:** Supports token-based user authentication and role-based access control (RBAC) for multi-user or multi-tenant deployments.

---

## 🛡️ Administration & Operations

Designed with operational visibility and governance in mind for platform administrators:

- 👥 **User & Access Management:** Manage user accounts, API keys, roles (Admin vs. Standard User), and collection-level permissions.
- 🗃️ **Collection & Index Administration:** Create, isolate, re-index, or purge document collections and knowledge graphs without downtime.
- 📊 **System Health & Observability:** Monitor API latency, ingestion queue status, embedding throughput, and error rates through structured logs and health-check endpoints.
- ⚙️ **Model & Pipeline Configuration:** Dynamically configure LLM providers, embedding models, chunking strategies, and retrieval weights via environment variables or configuration files.
- 🧾 **Audit & Usage Tracking:** Track query volume, token usage, and document change history for cost control and compliance auditing.

---
 b
## 🏗️ Architecture Overview

```text
💻 Client / Web Dashboard / Admin Console
                    |
                    v
           🚪 REST API Gateway
       (Auth, RBAC, Rate Limit)
          /        |        \
         v         v         v
   📥 Ingestion  🔎 Hybrid   🕸️ Knowledge
     Pipeline     Search        Graph
   (Chunk/Emb)   (Vector)    (Entities)
         \         |         /
          v        v        v
    🗄️ Vector DB / Relational Store
