# ADR-001: AI Job Agent Architecture

**Status:** Accepted

**Date:** 2026-07-10

---

# Context

The objective of this project is to build an AI-powered job search assistant that automatically searches company career portals, matches job descriptions against a user's resume, ranks opportunities, and generates personalized recommendations.

The system should:

- Search jobs across hundreds or thousands of companies.
- Understand resumes using Large Language Models (LLMs).
- Match resumes with job descriptions semantically instead of relying only on keyword matching.
- Produce daily reports.
- Be modular enough to add new companies, matching algorithms, and notification channels without modifying the existing architecture.

The project is expected to evolve over time and may eventually become an open-source project.

---

# Decision

The application will adopt a modular service-oriented architecture.

Each module will have one clear responsibility.

```
Configuration
      │
      ▼
Resume Service
      │
      ▼
Job Search Service
      │
      ▼
Job Parser Service
      │
      ▼
Matching Service
      │
      ▼
Recommendation Service
      │
      ▼
Report Generator
      │
      ▼
Notification Service
```

Each service communicates using strongly typed models instead of raw dictionaries.

The application should avoid tightly coupled modules.

---

# Design Principles

The project will follow these principles:

- Single Responsibility Principle (SRP)
- Separation of Concerns
- Configuration over Hardcoding
- Extensibility
- Testability
- Modular Design
- Dependency Injection where appropriate

---

# Technology Stack

Language

- Python

Development Environment

- VS Code

Version Control

- Git

AI

- OpenAI API

Database

- SQLite (initially)

Automation

- GitHub Actions

Deployment

- Docker (future)

---

# Consequences

## Advantages

- Easy to maintain.
- Easy to test.
- Easy to replace individual components.
- Easy to support additional company career portals.
- Future migration to microservices becomes straightforward.

## Disadvantages

- Slightly more initial design effort.
- More project structure compared to a simple script.

---

# Future Considerations

Future versions may include:

- Multi-agent architecture
- RAG-based company knowledge
- Resume optimization
- Interview preparation
- Recruiter message generation
- Web dashboard
- Analytics