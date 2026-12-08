# AI RAG Controls Map

A single reference diagram of a RAG AI system's architecture with **every security control** from the TryHackMe AI Security pathway material (OWASP LLM Top 10, STRIDE-AI, MITRE ATLAS/ATT&CK, NIST AI RMF) laid directly on the component that owns it.

**[View the live map →](https://petermancina.github.io/AIRAGControlsMap/)**

Most study material shows one attack and the one or two controls that stop it. This map instead assumes every control is deployed **simultaneously** — 86 distinct controls across 21 components, tagged **Prevent** / **Limit** / **Detect** — so you can see the full defense-in-depth picture for a single component at a glance, not just its best-pick fix.

## What's covered

- **Live request path** — API Gateway, Orchestrator, Prompt Construction, LLM Inference, Tool Layer, Backend System of Record, Output Processing, Logging & Monitoring
- **RAG knowledge path** — External Sources → Ingestion Pipeline → Knowledge Base → Embedding Model → Vector Database → RAG Retriever
- **Model build and supply chain** — Third Parties, Training Data Pipeline, Training/Fine-Tuning, Model Registry, ML Infrastructure

Component names are kept generic (not tied to one industry) so the map applies to any organization's RAG AI stack.

Built as a static HTML/CSS page, no dependencies, no build step — `index.html` is the whole site.
