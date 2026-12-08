# Hi, I'm Quang Minh
Third-year Information Technology student in the **IT-E7 Global ICT** program at **Hanoi University of Science and Technology (HUST)**.

## Projects

### IELTS Writing AI Assistant
AI-assisted grading and examiner-review workflow for IELTS Writing Task 2.
- 4-node **LangGraph** workflow: input validation → per-criterion **RAG** retrieval (**ChromaDB**) → AI grading → evidence validation
- **Gemini** and mock providers with timeout controls and bounded 429/5xx retries
- 5-page **Streamlit** app for submission, AI review, examiner editing/re-grading, approval and email delivery
- Immutable AI versions, deterministic band calculation, duplicate-send protection
- 15 guardrail cases and offline evaluation; 67 tests passing

### EngApp
AI-powered English learning web app with Listening, Exercise, Vocabulary and Speaking modules and a progress dashboard.
- **Next.js 15**, **Tailwind CSS**, **Supabase** (PostgreSQL + Auth), deployed on **Vercel**
- **Gemini API** for gap-fill exercises and multi-turn speaking conversations
- Row Level Security, 5-table schema and middleware route protection

### Student Academic Performance Classification with XAI (SmartEdu AI Advisor)
Four-tier exam-score classifier with explainable predictions and AI-generated advice.
- Soft-voting ensemble of Random Forest, **XGBoost**, **CatBoost** and Logistic Regression, with **SMOTE**
- **LIME** to explain retention and risk factors for individual students
- **Gemini 2.0 Flash** and **Groq Llama 3.3 70B** turn explanations into personalized recommendations; **Streamlit** dashboard

### VN30 Banking Financial Health & Valuation
Financial analysis system for VN30 banks (Vietcombank as the main case study).
- **CAMELS**-based scoring, Residual Income and Justified P/B valuation, technical indicators
- **FastAPI** backend, **Streamlit** dashboard, **Gemini**-powered qualitative analysis, **pytest** evaluation

### Chinese Pronunciation Scoring
- Pipeline design for scoring Mandarin pronunciation (0–100) using two parallel branches: a **tone branch** (F0 contour, DTW baseline → 1D CNN) and a **segmental branch** (wav2vec2 + GOP). Trained on AISHELL-3 and validated on LATIC.
