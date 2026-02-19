# 👋 Hi, I'm Eric Felguera

**n8n Automation Expert** building production-ready systems that connect AI, APIs, and data pipelines for real businesses.

I specialize in creating **intelligent automation** that doesn't feel robotic: conversational AI with memory, lead generation with data enrichment, and multi-channel notifications with smart routing.

---

## 🚀 Featured Projects

### 🦷 AI Appointment Setter (Dental Clinics)
24/7 WhatsApp receptionist that qualifies patients and books appointments autonomously.

**What it does:**
- Responds in <10 seconds to WhatsApp inquiries
- Qualifies pain/urgency with empathetic conversation flow
- Checks real-time calendar availability (Google Calendar API)
- Books appointments with patient confirmation
- Answers FAQs using RAG (PostgreSQL + pgvector)
- Human-in-the-Loop: Staff can take over any conversation with zero collision

**Tech Stack:** n8n, PostgreSQL + pgvector, ChatGPT 4.1 mini (function calling), Google Calendar API, EvolutionAPI (WhatsApp)

**Architecture Highlights:**
- Session management for concurrent conversations
- Tool calling for real-world actions (calendar queries, booking confirmation)
- Smart pause logic with auto-resume
- Audit logging for every interaction

[📂 View Project](https://github.com/ericfelguera/n8n-whatsapp-ai-dental-setter) | [🎥 Demo Video SOON]

---

### 🎯 AUTOSEARCH - Proximity-Based Lead Generator
Automated pipeline that finds, enriches, and scores potential clients by location.

**What it does:**
- Searches businesses (e.g., "dentists in Madrid") via Google Places API
- Verifies website existence and crawls for contact emails
- Extracts + classifies emails (sales, bookings, support, generic)
- Enriches leads with location, rating, and contact metadata
- Stores everything in Baserow with deduplication logic

**Tech Stack:** n8n, Google Places API, JavaScript (web scraping), Baserow

**Why it's interesting:**
- Fully automated lead generation (zero manual search)
- Custom JavaScript for email extraction from arbitrary HTML
- Smart classification based on email patterns
- Scalable: Processes 100+ locations per run

[📂 View Project](https://github.com/ericfelguera/n8n-lead-gen-engine)

---

### 📲 Multi-Channel Reminder System
Smart notification dispatcher that chooses the right channel for each user.

**What it does:**
- Fetches appointments from Baserow (scheduled trigger)
- Routes notifications based on available contact info (WhatsApp > Telegram > Email)
- Sends personalized reminders with confirmation buttons
- Tracks confirmation status in database

**Tech Stack:** n8n, Baserow, EvolutionAPI (WhatsApp), Telegram Bot API, Gmail

**Decision Logic:**
```
IF patient.whatsapp_available → Send via WhatsApp
ELSE IF patient.telegram_id → Send via Telegram
ELSE → Send via Email
```

[📂 View Project](https://github.com/ericfelguera/n8n-omnichannel-appointment-reminders)

---

### 🤖 AI Content Generator (SEO Batch Processing)
Scalable content creation pipeline with quality control.

**What it does:**
- Processes 1000+ movie descriptions in batches of 25
- Uses OpenAI GPT-4o-mini to generate engaging 2-line teasers
- Validates output (length limits, forbidden words)
- Exports to Google Sheets for editorial review

**Tech Stack:** n8n, OpenAI API, Google Sheets, JavaScript (validation)

**Lessons learned:**
- Rate limiting is critical for API-heavy workflows
- Quality control must happen BEFORE final storage
- Batch size matters for cost vs. speed trade-offs

[📂 View Project](https://github.com/ericfelguera/n8n-seo-content-enricher)

---

### 🧙‍♂️ Python RAG System - "Hogwarts Oracle"
Simple Q&A system over Harry Potter books (learning project).

**What it does:**
- Ingestion: Loads PDFs → chunks text → generates embeddings (OpenAI) → stores in Qdrant
- Query API: FastAPI endpoint that retrieves relevant chunks and generates answers
- Guardrails: System prompt ensures answers cite sources and never hallucinate

**Tech Stack:** Python, FastAPI, LangChain, Qdrant, OpenAI Embeddings

**Status:** Learning project, not production-grade. Built to understand RAG fundamentals before implementing pgvector solution in n8n chatbot.

[📂 View Code](https://github.com/ericfelguera/python-rag-hogwarts-oracle)

---

## 💡 Skills by Experience Level

### **Advanced** (production systems deployed)
- n8n workflow orchestration
- AI Agent design (conversational flows, memory, tool use)
- PostgreSQL + pgvector (semantic search)
- REST API integration (Google Calendar, Places, WhatsApp)
- Web scraping + data enrichment
- Multi-channel automation (WhatsApp, Telegram, Email)
- Error handling & retry logic

### **Intermediate** (practical projects completed)
- Python (scripting, data processing, RAG basics)
- SQL database design
- JavaScript (data manipulation, web scraping)
- Docker (deployment basics)
- Google Workspace APIs (Sheets, Drive, Gmail)
- Baserow (no-code database)

### **Learning** (actively studying, pet projects only)
- FastAPI (API development)
- LangGraph (complex agent routing)
- Qdrant (vector database)
- System architecture at scale

---

## 🎓 What I'm Building Towards

I'm exploring the migration of complex agent logic from n8n to **FastAPI + LangGraph** for:
- Unit testing & CI/CD integration
- Complex branching logic (multi-conditional routing)
- Horizontal scalability (100+ concurrent conversations)
- Advanced observability (LangSmith tracing)

**Current approach:** Validate in n8n first (rapid prototyping), migrate to Python when complexity justifies it.

---

## 📬 Let's Connect

🔗 [LinkedIn](https://www.linkedin.com/in/eric-felguera/)  
📧 [Email](mailto:eric.felguera@gmail.com)  
💼 Open to: Freelance contracts, Company role, technical partnerships, pilot programs for AI automation

---

*"I don't over-engineer. I build systems that work today and can scale tomorrow."*
