# Technology Stack

## 1. Overview

The Local Cybersecurity AI project explores a modular technology stack based on self-hosted solutions, local artificial intelligence models, and open-source technologies where applicable.

Technology selection prioritizes privacy, interoperability, resource efficiency, maintainability, and licensing compatibility.

## 2. Infrastructure

| Technology | Purpose |
|---|---|
| Ubuntu Server | Base operating system |
| Docker Engine | Application containerization |
| Docker Compose | Container orchestration |

## 3. Artificial Intelligence

| Technology | Purpose |
|---|---|
| Ollama | Local language model inference |
| Qwen3 4B | Lightweight language model |
| Qwen3 8B | General-purpose language model |
| Qwen3 14B | Advanced model evaluation |

Alternative language models may be evaluated based on performance, accuracy, resource requirements, and licensing conditions.

## 4. User Interface

| Technology | Purpose |
|---|---|
| Open WebUI | Browser-based AI interface |

The user interface should support local model interaction, document management, knowledge retrieval, and research workflows.

## 5. Retrieval-Augmented Generation

| Technology | Purpose |
|---|---|
| Qdrant | Vector database |
| BGE-M3 | Multilingual embedding model |
| Docling | Document parsing and extraction |

The RAG architecture should support semantic search, contextual retrieval, document metadata, and source attribution.

## 6. Application Development

| Technology | Purpose |
|---|---|
| Python | Application development and automation |
| FastAPI | REST API development |
| Pydantic | Structured data validation |

## 7. External Research

| Technology | Purpose |
|---|---|
| SearXNG | Controlled external search |
| REST APIs | External intelligence integration |

Potential public information sources:

- MITRE ATT&CK
- NIST
- National Vulnerability Database
- CISA
- OWASP
- AlienVault OTX

External integrations remain subject to security policies, licensing conditions, and service availability.

## 8. Cybersecurity Integrations

| Technology | Purpose |
|---|---|
| Wazuh | Security monitoring and event analysis |
| Zabbix | Infrastructure monitoring |
| Greenbone / OpenVAS | Vulnerability assessment |
| Sigma | Security detection rules |
| YARA | Pattern-based threat identification |

## 9. Digital Forensics Integrations

| Technology | Purpose |
|---|---|
| Autopsy | Digital forensic analysis |
| The Sleuth Kit | File system analysis |
| Plaso | Forensic timeline generation |
| Volatility 3 | Memory forensic analysis |
| ExifTool | Metadata extraction |

The AI platform is intended to assist with the interpretation of forensic tool outputs rather than replace validated forensic acquisition and examination procedures.

## 10. Report Generation

| Technology | Purpose |
|---|---|
| ReportLab | PDF report generation |
| python-docx | Microsoft Word report generation |
| Jinja2 | Document template processing |
| Pandas | Structured data processing |

## 11. Data Management

Potential data management capabilities include:

- Local document storage
- Vector indexing
- Structured metadata
- SHA-256 integrity verification
- Document version management
- Access control
- Backup and recovery
- Audit logging

## 12. Development and Documentation

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | Public project documentation |
| Visual Studio Code | Development environment |
| Markdown | Technical documentation |
| Mermaid | Architecture diagrams |

## 13. Technology Selection Principles

- Local-first processing
- Modular architecture
- Open-source preference
- Licensing compatibility
- Minimal external dependencies
- Hardware efficiency
- Security and privacy
- Long-term maintainability

## 14. Licensing Considerations

All selected technologies must be evaluated according to their respective licenses and terms of use.

Free-to-use software should not automatically be classified as open source. License obligations, redistribution restrictions, branding requirements, and commercial usage conditions must be reviewed where applicable.

## 15. Technology Status

All technologies listed in this document are proposed research candidates.

Their inclusion does not indicate completed implementation, validated integration, or production readiness.

The final technology stack will be determined through technical evaluation, performance testing, security assessment, and licensing review.
