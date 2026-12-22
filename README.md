# Ask ELISA

### Generative AI Assistant with Source Citations

![Status](https://img.shields.io/badge/Status-Prototype-orange)
![AI](https://img.shields.io/badge/AI-Mistral-blue)
![Ollama](https://img.shields.io/badge/LLM-Ollama-black)
![GenAI](https://img.shields.io/badge/Generative-AI-purple)

## Overview

Ask ELISA is a generative AI assistant designed to provide
contextual answers with source references.

The project explores the integration of locally hosted
large language models into a web-based application,
with a focus on accessibility, traceability and
infrastructure control.

**Explore the platform:** [ELISA LAB](https://lab.elisatech.com)

## Business Problem

AI-generated responses can contain inaccurate information
or unsupported statements.

Ask ELISA explores how source references and contextual
information can improve the transparency and usefulness
of AI-generated answers.

## Solution Architecture

The following diagram represents the high-level logical
architecture of the prototype.

```mermaid
flowchart TD
    U[User] --> F[Web Interface]
    F --> A[Application Layer]
    A --> C[Context and Source Handling]
    C --> O[Ollama]
    O --> M[Mistral LLM]
    M --> R[Response Generation]
    C --> R
    R --> S[Answer with Source References]
    S --> U
```

## Technology Stack

| Component | Technology |
|---|---|
| User Interface | Web Application |
| Language Model | Mistral |
| LLM Runtime | Ollama |
| Inference | Locally Hosted AI |
| Response Design | Context and Source References |

## Key Features

- Natural language interaction.
- Generative AI-powered responses.
- Source references within generated answers.
- Local LLM inference through Ollama.
- Web-based user interface.
- Integration within ELISA Framework.

## Architecture Design Decisions

- Local LLM deployment to increase infrastructure control.
- Separation between application and inference layers.
- Contextual response generation.
- Source references to support answer traceability.
- Reduced dependency on external LLM providers.

## AI Governance and Evaluation

The project also considers the following evaluation areas:

- Response accuracy.
- Relevance to user intent.
- Source traceability.
- Hallucination risk.
- Response consistency.
- Processing performance.

## My Role

Solution architecture, AI model integration,
application development, infrastructure configuration,
testing and evaluation.

## Project Status

Functional prototype and experimental environment for
generative AI solutions.

This repository contains public technical documentation.
Implementation details and sensitive configurations
remain private.

---

Developed by **Elizabeth Tello** | ELISATECH
