---
id: 1
title: Create Constitution
stage: constitution
date: 2025-12-16
surface: agent
model: Claude Sonnet 4.5
feature: none
branch: master
user: Laiba Afzal Nasir
command: /sp.constitution
labels: [constitution,setup,initial]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - .specify/memory/constitution.md
tests:
 - none
---

## Prompt

```text
/sp.constitution

Project: AI-Native Book with Embedded RAG Chatbot

Purpose:
Write and publish a technical book using Docusaurus, Spec-Kit Plus, and Claude Code, deployed on GitHub Pages, with an embedded RAG chatbot that answers questions strictly from the book content, including user-selected text.

Core Principles:
- Spec-driven execution
- Technical accuracy
- Reproducibility
- AI-native design
- No hallucinations

Standards:
- Docs: Docusaurus (MD/MDX)
- AI Tools: Spec-Kit Plus, Claude Code
- Deployment: GitHub Pages
- RAG Stack:
  - OpenAI Agents / ChatKit SDKs
  - FastAPI backend
  - Neon Serverless Postgres
  - Qdrant Cloud (Free Tier)

Constraints:
- Chatbot answers only from indexed book content
- Support answers from user-selected text
- Code: TypeScript + Python
- Backend: FastAPI
- Length: 6,000–9,000 words

Success Criteria:
- Book live on GitHub Pages
- Embedded RAG chatbot fully functional
- Zero hallucinated responses
- All specs followed exactly
```

## Response snapshot

Created the project constitution file with all specified principles and constraints. The constitution defines six core principles: Spec-driven execution, Technical accuracy, Reproducibility, AI-native design, No hallucinations, and Zero-trust AI responses. It also includes sections for Additional Constraints, Development Workflow, and Governance with version tracking.

## Outcome

- ✅ Impact: Created initial project constitution with all required principles and constraints
- 🧪 Tests: none
- 📁 Files: Updated .specify/memory/constitution.md with project-specific details
- 🔁 Next prompts: Begin creating project specification based on constitution
- 🧠 Reflection: Constitution properly captures all project requirements and principles from user input

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): initial setup
- Next experiment (smallest change to try): Create project specification document