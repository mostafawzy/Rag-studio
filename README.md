# RAG Studio

An experimentation workbench for designing, evaluating, and optimizing Retrieval-Augmented Generation (RAG) systems.

RAG Studio is being developed as an independent project. It is not a continuation or code fork of LLM Evaluation Lab.

## Product direction

The platform brings RAG architecture design and controlled experimentation into one workspace:

- **Pipeline Builder** — compose and configure retrieval and generation stages.
- **Query Inspector** — inspect retrieval evidence and understand individual query outcomes.
- **Experiment Lab** — compare pipeline configurations under controlled conditions.
- **Dataset Manager** — manage document collections and benchmark query sets.
- **Evaluation Center** — review retrieval, answer-quality, and operational metrics.

The initial implementation focuses on the text-RAG workflow while keeping the architecture open to multilingual and multimodal retrieval, including Arabic, Egyptian Arabic, English, and code-switched queries.

## Current implementation status

The first UI milestone restores the product workspace and its core navigation using a React, TypeScript, and Vite frontend. Dashboard figures and query examples are illustrative demo data; no live ingestion, retrieval, generation, or evaluation backend is connected yet.

## Development

```bash
npm install
npm run dev
```

Run the production build with:

```bash
npm run build
```

## Engineering principles

1. Evidence over assumptions.
2. Controlled, reproducible experiments.
3. End-to-end evaluation rather than isolated component scores.
4. Explicit separation of demo data from measured results.
5. Version datasets, pipeline configurations, model settings, and experiment outputs independently.
