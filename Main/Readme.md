# 🌸 BloomDesk
### AI-Powered SaaS Platform for Preschool-to-School Readiness in India

BloomDesk helps preschools prepare children for top K-12 school admissions 
(CBSE, ICSE, IGCSE) using Generative AI.

---

## 🚀 Modules

| Module | Status | Description |
|---|---|---|
| Admission Prep Engine | ✅ Complete | RAG pipeline generating readiness scores, gap analysis, and printable worksheets |
| Smart Worksheet Studio | 🔨 In Progress | Multi-modal worksheet generation |
| Child Wellness Console | 🔜 Coming Soon | AI insights for developmental concerns |
| Development Reports (CDI) | 🔜 Coming Soon | Monthly child development index |
| Parent Report Cards | 🔜 Coming Soon | One-tap PDF reports via WhatsApp |
| Event Ideas Engine | 🔜 Coming Soon | Social media captions + event concepts |

---

## 🧠 Admission Prep Engine

**What it does:**
Takes a teacher's observations about a child and generates:
- Domain-wise readiness scores (Language, Numeracy, Motor, Social)
- Topic-wise gap analysis vs CBSE/ICSE/IGCSE curriculum
- 30-day teacher recommendations
- Printable child worksheet with 5 mixed-domain activities

**Tech Stack:**
- LLM: Llama 3.3 70b via Groq API
- Embeddings: all-MiniLM-L6-v2 (sentence-transformers)
- Vector Store: ChromaDB
- PDF Generation: ReportLab
- Notebook: Google Colab

**Pipeline:**
Teacher Observations + Child Profile
↓
ChromaDB RAG (curriculum retrieval)
↓
Llama 3.3 70b (analysis + worksheet generation)
↓
2 PDF outputs:
→ Analysis Report (for teacher)
→ Printable Worksheet (for child)

---

## ⚙️ Setup

```bash
pip install langchain langchain-community chromadb sentence-transformers reportlab openai
```

Set your Groq API key:
```python
import os
os.environ["GROQ_API_KEY"] = "your_key_here"
```

Get a free Groq API key at: https://console.groq.com

---

## 📁 Project Structure
BLOOMDESK1/
├── Main/
│   └── admission_prep_engine.py
├── Notebook/
│   └── BloomDesk_AdmissionPrepEngine.ipynb
└── .gitignore
---

*Built as part of BloomDesk — an AI SaaS platform for Indian preschools.*