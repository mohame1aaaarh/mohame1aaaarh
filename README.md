# ENG.MAO

> خيرُ الكلامِ ما قلّ ودلّ.

**Mohammed Abd-Elfattah Othman** — AI engineering student at Kafrelsheikh University, Egypt.
I build applied AI systems: LLM agents that query real data, RAG over Arabic documents, and computer vision, plus the apps around them.

---

## AI & Machine Learning

### Text-to-SQL & Analytics Agent
Ask a business question in plain Arabic or English and it writes one read-only SQL query against your database, runs it, and returns a written answer with a chart and a table. Model-agnostic (any OpenAI-compatible endpoint), with a SQL guard that allows SELECT only, an automatic schema reader, and 12 domain sub-skills that carry the right formulas and definitions for each area. Scored 17/20 on a 20-question execution-accuracy eval.
`Python` `Streamlit` `SQLite / PostgreSQL` `Pandas` `LLM-agnostic`
[Repository](https://github.com/mohame1aaaarh/Fine-Tuned-Enterprise-Text-to-SQL-Analytics-Agent) · [Eval report](https://github.com/mohame1aaaarh/Fine-Tuned-Enterprise-Text-to-SQL-Analytics-Agent/blob/main/eval/report.md)

<img src="https://raw.githubusercontent.com/mohame1aaaarh/Fine-Tuned-Enterprise-Text-to-SQL-Analytics-Agent/main/docs/screenshot.png" width="720" alt="Text-to-SQL app: an Arabic question, a written answer, a chart and a table">

### KFS AI Assistant
A RAG assistant for students of my faculty: it answers questions about the 40+ page internal bylaws and cites the article the answer came from, with a GPA/CGPA calculator built on the faculty's official grade table. Works offline after the first setup.
`Python` `FastAPI` `ChromaDB` `Gemini embeddings`
[Repository](https://github.com/mohame1aaaarh/KFS-AI-Assistant)

### Research Assistant Agent
A research assistant that searches ArXiv, Wikipedia and DuckDuckGo, reads uploaded PDFs, and answers with APA citations, in Arabic and English.
`Python` `Agno` `Chainlit` `OpenRouter`
[Repository](https://github.com/mohame1aaaarh/research-assistant-agent)

### Wesal AI — Egyptian sign language to speech (team project)
A real-time app that turns supported Egyptian sign language into spoken Arabic text and shows the other person's speech on screen. Hand landmarks from MediaPipe, a letters model, and an 11-word vocabulary model. My work: the words data pipeline and the Subject-Disjoint split, a benchmark comparing three word-model approaches, and the runtime accuracy, audio and evaluation improvements, merged as 10 pull requests.
`Python` `MediaPipe` `scikit-learn` `OpenCV` `TTS / STT`
[Repository](https://github.com/Abdallah-Nabil2006/wesal-ai)

---

## Mobile & other projects

- **[Khalas](https://github.com/mohame1aaaarh/Khalas)** — task manager in Flutter and Supabase: priorities, categories, due dates, and per-user data isolation with Row Level Security.
- **[Weather App](https://github.com/mohame1aaaarh/weather-app-riverpod)** — Flutter weather app on the Open-Meteo API with Riverpod and Dio, loading and error states, and tests.
- **[StockPro](https://github.com/mohame1aaaarh/stockpro)** — small-business inventory system: products, suppliers, purchases, sales and daily reports.
- **[terminal-welcome](https://github.com/mohame1aaaarh/terminal-welcome)** — animated terminal welcome banner with live CPU, RAM, GPU and VRAM bars, for Linux and Windows.

I also build client websites and dashboards, mostly in private repositories.

## Certificate

**Advanced Learning Algorithms** — Stanford Online and DeepLearning.AI (Coursera), August 2026, 34 hours. Neural networks in TensorFlow, decision trees and ensembles, and how to evaluate and improve a model's generalization.
[View certificate](https://coursera.org/share/45c44d2c5c5bb5a4363dc6b23a508023)

## Experience

**Operating Partner (L1), We The Flywheel** — remote, since November 2026. Running and delivering web and content tasks with AI agents: directing them, reviewing their output, and shipping the result.

## Tools

`Python` `FastAPI` `Streamlit` `ChromaDB` `Pandas` `OpenCV` `MediaPipe` `scikit-learn` `Flutter / Dart` `Supabase` `Git`

---

Open to freelance work on AI assistants, RAG systems and internal tools — [mohamed1alaalmy@gmail.com](mailto:mohamed1alaalmy@gmail.com)

> لا أعدك أني الأفضل، لكن أعدك أن أتعلم كل يوم لأكون أقرب لذلك.
