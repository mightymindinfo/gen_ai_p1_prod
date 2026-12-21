# Summary
First attempt in productionizing a Retrieval Augmented Generation (RAG) and LLM workflow by refactoring a Jupyter Notebook prototype into modular, automated Apache Airflow 3.0 pipelines. This includes vector embedding ingestion, parallelized per-item processing, event/data-driven triggers, retries, and failure notifications.

# Core Problem 
Moving GenAI prototypes out of monolithic Jupyter Notebooks into fault-tolerant production pipelines where API rate limits, partial failures, and shifting datasets can be isolated and recovered.

# RAG Reference Pipeline
Ingests book descriptions from text files, computes embeddings, and stores them in a vector database.

# Multi-Step LLM Pattern 
Decomposes monolithic scripts into discrete stages (e.g., locate files → aggregate feedback → summarize via LLM → extract sentiment via LLM) for clearer observability and targeted recovery.

# Orchestration & Reliability
Uses Airflow 3.0 to enforce execution order, support manual and scheduled runs, adapt dynamically to runtime parameters/new data, parallelize per-entity workloads, and configure automated retries plus failure alerts.
