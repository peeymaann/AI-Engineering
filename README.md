# 🚀 AI Engineering

[English](./README.md) | [فارسی](./README.fa.md)

> A practical, completed 8-week roadmap for becoming an **AI Engineer** with a modern TypeScript stack.

Build real projects step by step: streaming chat → RAG → NestJS → agents → IoT dashboard → auth → deploy.

**Live demo:** [https://ai-engineering-teal-three.vercel.app/](https://ai-engineering-teal-three.vercel.app/)  
*(Grok and Supabase features work on Vercel; local Ollama-dependent features require a local setup.)*

---

## ✨ What is this repository?

This is a **hands-on learning repository**, not an empty template. The full 8-week path has been completed and tagged.

Inside you will find:

- ✅ A working Nuxt chat app with Ollama + Grok
- ✅ RAG pipeline with Supabase + embeddings (PDF/text upload)
- ✅ NestJS API for search, documents, and RAG chat
- ✅ Tool calling and simple agents
- ✅ Multi-agent example, IoT dashboard with i18n, auth + per-user documents
- ✅ Observability intro (Langfuse) and Vercel deployment
- ✅ Git tags for each major milestone

---

## 🛠️ Stack

| Area          | Tools                                             |
| ------------- | ------------------------------------------------- |
| 🖥️ Frontend  | Nuxt 4, Vue 3, TypeScript, Nuxt UI, Pinia, VueUse |
| 🤖 AI SDK     | Vercel AI SDK (`ai`, `@ai-sdk/vue`)               |
| 🏠 Local LLM  | Ollama (`gemma2:2b`, `nomic-embed-text`)          |
| ☁️ Cloud LLM  | xAI Grok                                          |
| 🗄️ Vector DB | Supabase (PostgreSQL + `pgvector`)                |
| 🧩 Backend    | NestJS                                            |
| 📁 Files      | Supabase Storage                                  |

---

## 📂 Repository Structure

```text
AI-Engineering/
├── 📁 ai-nuxt-app/   # Nuxt frontend + Nitro APIs
├── 📁 rag-api/       # NestJS RAG backend
├── 📄 README.md      # English
└── 📄 README.fa.md   # Persian
```

---

## ▶️ How to Run

### 1️⃣ Nuxt app

```bash
cd ai-nuxt-app
pnpm install
pnpm dev
```

🌐 App: [http://localhost:3000](http://localhost:3000)

### 2️⃣ NestJS API

```bash
cd rag-api
pnpm install
pnpm start:dev
```

🔌 API: [http://localhost:3002](http://localhost:3002)

### 3️⃣ Ollama (for local models)

```bash
ollama list
```

Required models:

- `gemma2:2b`
- `nomic-embed-text`

---

## 🔐 Environment Variables

> ⚠️ Never commit real `.env` files.

### `ai-nuxt-app/.env`

```env
NUXT_SUPABASE_URL=
NUXT_SUPABASE_ANON_KEY=
NUXT_SUPABASE_SERVICE_ROLE_KEY=
XAI_API_KEY=
```

### `rag-api/.env`

```env
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OLLAMA_BASE_URL=http://localhost:11434/api
PORT=3002
```

Additional keys (e.g., Langfuse) may be required for later features. Keep all secrets in `.env` only.

---

## 🗺️ Weekly Roadmap (Completed)

| Week | Topic                                                    | Depth        | Status  |
| ---- | -------------------------------------------------------- | ------------ | ------- |
| 1    | Chat + Vercel AI SDK + Ollama / Grok                     | Full         | ✅ Done |
| 2    | UI + Pinia + history + Git                               | Full         | ✅ Done |
| 3    | RAG + Embedding + PDF + Nest + API switch                | Full         | ✅ Done |
| 4    | Tool Calling + one simple Agent                          | Full         | ✅ Done |
| 5    | Simple Multi-Agent (Researcher / Writer / Reviewer)      | Light        | ✅ Done |
| 6    | IoT AI Dashboard + i18n                                  | Medium       | ✅ Done |
| 7    | Auth + per-user documents + Observability (Langfuse)     | Introduction | ✅ Done |
| 8    | Deploy on Vercel + final polish                          | Full         | ✅ Done |

<details>
<summary>Week details (click to expand)</summary>

### 📅 Week 1 — Chat + Vercel AI SDK + Ollama / Grok
- Nuxt project setup with Vercel AI SDK
- Streaming chat with local Ollama (`gemma2:2b`) and optional Grok
- **Focus:** streaming from UI to model and back

### 📅 Week 2 — UI + Pinia + History + Git
- Professional chat UI (Nuxt UI)
- Pinia + VueUse state and localStorage history
- Git workflow, tags, and release notes
- **Focus:** production-like chat experience

### 📅 Week 3 — RAG + Embedding + PDF + Nest + API Switch
- Supabase + pgvector, embeddings (`nomic-embed-text`)
- Document/PDF upload, chunking, similarity search
- NestJS backend and frontend/backend switch
- **Focus:** chat with your own documents

### 📅 Week 4 — Tool Calling + Simple Agent
- Tool calling (calculator + searchDocuments)
- Simple agent that chooses and uses tools
- **Focus:** model requests tools, receives results, then answers

### 📅 Week 5 — Simple Multi-Agent
- Researcher / Writer / Reviewer roles in sequence
- **Focus:** split work across simple roles

### 📅 Week 6 — IoT AI Dashboard + i18n
- Sensor dashboard with AI analysis
- Locale-aware UI and model responses (fa/en)
- **Focus:** show data and let AI explain it

### 📅 Week 7 — Auth + per-user documents + Observability
- Supabase Auth, user-owned documents and filtered RAG
- Intro to Langfuse tracing
- **Focus:** ownership and basic traces

### 📅 Week 8 — Deploy + Final Polish
- Public deployment on Vercel
- Final optimizations and documentation
- **Focus:** a project you can show

</details>

---

## 📡 Useful API Endpoints

### Nuxt (`localhost:3000`)

| Method | Endpoint         | Description       |
| ------ | ---------------- | ----------------- |
| POST   | `/api/chat`      | Local Ollama chat |
| POST   | `/api/chat-grok` | Grok cloud chat   |
| POST   | `/api/chat-rag`  | RAG chat (Nuxt)   |
| POST   | `/api/chat-agent`| Agent chat        |
| POST   | `/api/search`    | Similarity search |
| POST   | `/api/documents` | Upload text       |
| POST   | `/api/pdf`       | Upload PDF        |

### NestJS (`localhost:3002`)

| Method | Endpoint     | Description       |
| ------ | ------------ | ----------------- |
| POST   | `/documents` | Upload text       |
| POST   | `/search`    | Similarity search |
| POST   | `/chat-rag`  | RAG chat (NestJS) |

---

## 🏷️ Git Tags (Milestones)

- `v0.1.0-week1`
- `v0.2.0-week2`
- `v0.5.0-rag` / `v0.5.0-week5`
- `v0.6.0-week6`
- `v0.7.0-week7`
- `v0.8.0-week8` (latest)

Check a specific stage:

```bash
git checkout v0.8.0-week8
```

Return to latest:

```bash
git checkout main
```

---

## 🎯 Learning Goal

Move from Full Stack skills (Nuxt / TypeScript) toward AI Engineering by building:

1. 💬 Streaming LLM chat
2. 🔄 Model switching
3. 📚 RAG over private documents
4. 🔍 Vector search
5. 🧱 A dedicated NestJS AI backend
6. 🛠️ Tool calling and a simple agent
7. 📡 An IoT dashboard with AI analysis
8. 🔐 Short auth, observability, and deployment

---

## 📝 Notes

- This repository is for **learning and portfolio progress**
- Local models are intentionally small for speed and lower hardware needs
- Cloud models (like Grok) are optional for comparison
- Service role keys must stay only on the server
- Week 7 provides an introduction, not a full production auth/observability stack

---

## 👤 Author

Learning repository for AI Engineering practice with **Nuxt**, **Vercel AI SDK**, **Supabase**, **Ollama**, and **NestJS**.

⭐ If this path helps you, consider starring the repo.
