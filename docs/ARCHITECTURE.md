# System Architecture

## 1. Introduction

The Local Cybersecurity AI project explores a modular, self-hosted artificial intelligence architecture designed to support cybersecurity research, digital forensics, threat intelligence, and automated reporting.

The proposed architecture prioritizes local processing, data privacy, modularity, and source traceability.

## 2. Architecture Overview

The system is organized into the following logical layers:

- User Interface Layer
- AI Processing Layer
- Retrieval-Augmented Generation Layer
- Knowledge Management Layer
- External Intelligence Layer
- Reporting Layer
- Security Layer
- Infrastructure Layer

## 3. User Interface Layer

Provides a browser-based interface for interacting with local language models, submitting queries, managing documents, and accessing research capabilities.

Proposed technology:

- Open WebUI

## 4. AI Processing Layer

Responsible for local language model inference, contextual analysis, and response generation.

Proposed technologies:

- Ollama
- Qwen language models

The architecture should support alternative language models without requiring significant infrastructure changes.

## 5. Retrieval-Augmented Generation Layer

Responsible for retrieving relevant information from indexed knowledge sources and providing contextual information to the language model.

Proposed technologies:

- Qdrant
- BGE-M3
- Docling

Core capabilities:

- Document processing
- Text extraction and segmentation
- Vector embedding generation
- Semantic search
- Context retrieval
- Source attribution

## 6. Knowledge Management Layer

Responsible for organizing and managing research documentation.

Potential knowledge categories:

- Cybersecurity
- Digital forensics
- Threat intelligence
- Vulnerability management
- Incident response
- Security standards
- Technical documentation

Original documents should be maintained separately from vector indexes.

## 7. External Intelligence Layer

Provides controlled access to publicly available cybersecurity information when local knowledge is insufficient.

Potential technologies and sources:

- SearXNG
- MITRE ATT&CK
- NIST
- National Vulnerability Database
- CISA
- Public threat intelligence APIs

External communication should be governed by explicit security policies and data disclosure controls.

## 8. Reporting Layer

Responsible for generating structured technical documentation.

Potential capabilities:

- Cybersecurity reports
- Vulnerability assessment reports
- Incident analysis reports
- Digital forensic reports
- Executive summaries
- PDF and DOCX exports

Generated reports should include source references and require human validation.

## 9. Security Layer

Security requirements should apply across all architectural components.

Key principles:

- Least privilege
- Authentication and authorization
- Data isolation
- Secure communication
- Audit logging
- Evidence integrity
- Controlled external access
- Backup and recovery
- Prompt injection risk mitigation
- Human oversight

## 10. Infrastructure Layer

The infrastructure should support local deployment using commodity server hardware and containerized services.

Proposed technologies:

- Ubuntu Server
- Docker Engine
- Docker Compose
- Python
- FastAPI

CPU-based inference is an initial research objective. GPU acceleration may be evaluated in future development phases.

## 11. Logical Data Flow

1. A user submits a query.
2. The system retrieves relevant information from authorized local knowledge sources.
3. External research may be performed when permitted by security policies.
4. Retrieved information is provided to the local language model.
5. The model generates a response or structured report.
6. Source references are associated with the generated output.
7. Results are reviewed and validated by a human operator.

## 12. Architecture Status

This document describes a proposed high-level architecture.

Implementation details, component selection, security controls, and performance requirements remain subject to research, testing, and evaluation.

## 13. Logical Architecture Diagram

```mermaid
flowchart TD
    UI["User Interface<br/>Open WebUI"]
    API["Application & Orchestration<br/>Python / FastAPI"]

    UI --> API

    API --> RAG["Local RAG<br/>Qdrant / BGE-M3"]
    API --> EXT["Controlled External Research<br/>SearXNG / Public APIs"]

    DOC["Local Knowledge Base<br/>Documents / Docling"] --> RAG
    TI["Public Threat Intelligence<br/>MITRE / NIST / CISA / NVD"] --> EXT

    RAG --> AI["Local AI Processing<br/>Ollama / Qwen"]
    EXT --> AI

    AI --> REPORT["Analysis & Reporting"]
    REPORT --> CYBER["Cybersecurity"]
    REPORT --> DF["Digital Forensics"]
    REPORT --> EXPORT["PDF / DOCX Reports"]

    SEC["Security / Privacy / Human Oversight"]
    INFRA["Ubuntu Server / Docker Infrastructure"]

    SEC -.-> API
    SEC -.-> RAG
    SEC -.-> EXT
    SEC -.-> REPORT
    INFRA -.-> API
    INFRA -.-> AI
```
