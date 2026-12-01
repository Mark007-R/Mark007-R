# Mark Rodrigues

AI Engineer @ ComplAIBridge. I build multi-agent systems, MCP tooling, RAG pipelines, and production ML — with a bias for honest evaluation: held-out sets the agents never see, temporal splits that kill inflated numbers, and claims backed by measurements.

[LinkedIn](https://www.linkedin.com/in/markrodrigues07) · [Portfolio](https://mark007-r.github.io) · [Kaggle](https://kaggle.com/markoliverrodrigues) · [LeetCode](https://leetcode.com/Mark_Rodrigues) · markrodrigues2689@gmail.com

## Open-source library

**[Easy-MCP](https://github.com/Mark007-R/Easy-MCP)** · `pip install easy-mcp-kit` · [PyPI](https://pypi.org/project/easy-mcp-kit/)
FastAPI for MCP servers: write a typed Python function, add a decorator, and any MCP client can call it. Strict JSON Schema from type hints, API-key auth with per-tool scopes, rate limits, timeouts, and sanitized errors are on by default, over Streamable HTTP, SSE, or stdio. Ships ready-made GitHub, Postgres, SQLite, MySQL, and MongoDB connectors, and cancelling a call stops the query on the database itself. v0.4.0 on PyPI, 1,525 tests in CI. [Demo video](https://github.com/Mark007-R/Easy-MCP/blob/main/docs/Demo.mp4)

## Flagship work

**[CrewML](https://github.com/Mark007-R/CrewML)**
An autonomous multi-agent ML engineering crew built on LangGraph. Give it a raw tabular dataset and a task; specialised agents profile the data, plan an approach, engineer features, train, critique, and report. Every run is scored against a held-out evaluation the agents never touch, so the crew can't grade its own homework.

**[AI-Customer-Ops-Engine](https://github.com/Mark007-R/AI-Customer-Ops-Engine)**
Production-grade infrastructure for customer-service AI agents in regulated industries: a persistent memory layer (`context_engine`) and a decision orchestrator that share one schema and one audit trail. Ships with a semantic cache, naive-vs-champion benchmarks, health-checked Docker services, and a unit-test suite — built audit-first because in regulated settings the trail matters as much as the answer.

**[Fraud-Detection-MLOps](https://github.com/Mark007-R/Fraud-Detection-MLOps)**
Payment fraud detection where the real claim is MLOps discipline, not model quality. An upgrade sprint found and fixed a data-leakage bug that had been inflating the headline AUC, then layered MLflow registry promotion/rollback, KS+PSI drift detection, auto-retrain, and Dask-deterministic feature engineering on top of a DVC pipeline. [Live demo](https://iambatman07-fraud-detection-mlops.hf.space)

**[Semantic-Movie-Recommender](https://github.com/Mark007-R/Semantic-Movie-Recommender)**
Semantic + multimodal recommendation over a 9,837-film TMDB catalog: transformer sentence embeddings fused with CLIP poster vectors, HNSW retrieval through Milvus/FAISS, and a MovieLens-aligned offline eval harness — so "better recommendations" is a measured claim, not a vibe. [Live demo](https://iambatman07-semantic-movie-recommender.hf.space)

## More projects

| Project | What it does |
| --- | --- |
| [Arenix](https://github.com/Mark007-R/Arenix) | Real-time 3D multiplayer social-deduction game where people and AI contestants share an island and vote out the impostor; the AI players only say what they saw, and 309 tests cover it ([play now](https://arenix-40v9.onrender.com)) |
| [AI-Personal-Finance-Manager](https://github.com/Mark007-R/AI-Personal-Finance-Manager) | Scans receipts, categorises spending, flags anomalies and recurring charges, and forecasts cash flow — each part benchmarked against a frontier LLM ([live app](https://iambatman07-ai-personal-finance-manager.hf.space)) |
| [Diagram-Structure-Extractor](https://github.com/Mark007-R/Diagram-Structure-Extractor) | Turns architecture-diagram images into schema-valid JSON — every component, arrow, icon, and relationship, strict-parseable on 15 of 15 benchmark diagrams ([demo](https://iambatman07-diagram-structure-extractor.hf.space)) |
| [Restaurant-Intelligence-Platform](https://github.com/Mark007-R/Restaurant-Intelligence-Platform) | Sentiment, complaint classification, and RAG chat over customer reviews — fake-ML components replaced with measured champions behind FastAPI + Redis + Docker |
| [AI-Data-Analyst](https://github.com/Mark007-R/AI-Data-Analyst) | Upload a CSV/XLSX and get auto charts, a written summary, and a chatbot that answers with real SQL through a custom MCP server — FastAPI + DuckDB + ECharts |
| [Document-QA-RAG](https://github.com/Mark007-R/Document-QA-RAG) | Production-ready RAG for PDF Q&A — Flask, FAISS, LangChain, Groq gpt-oss-120b |
| [Stock-Price-Forecaster](https://github.com/Mark007-R/Stock-Price-Forecaster) | LSTM stock prediction with honest walk-forward evaluation, live news, and sentiment analysis ([demo](https://iambatman07-stock-price-forecaster.hf.space)) |

All repositories: [github.com/Mark007-R](https://github.com/Mark007-R?tab=repositories)

## Stack

Python · PyTorch · TensorFlow · scikit-learn · XGBoost · LangChain / LangGraph · MCP · sentence-transformers · FAISS / Milvus / ChromaDB · FastAPI · Flask · Streamlit · MLflow · DVC · Docker · MySQL / PostgreSQL · GitHub Actions
