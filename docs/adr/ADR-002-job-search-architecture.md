# ADR-002: Job Search Architecture

**Status:** Accepted

**Date:** 2026-07-10

---

# Context

The AI Job Agent must search job openings from a large number of company career portals.

Different companies expose job listings in different ways:

- REST APIs
- GraphQL APIs
- Workday
- Greenhouse
- Lever
- Static HTML
- Dynamic JavaScript pages

A single implementation cannot reliably support every company.

The architecture should make it easy to add support for new companies without modifying existing code.

---

# Decision

The application will use an Adapter-based architecture.

Each company will implement its own Job Provider.

Every provider must implement the same interface.

The Job Search Manager will only communicate with the interface.

                  Company Registry
                         │
                         ▼
                Job Search Manager
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
   Cisco Provider  Nokia Provider  Ericsson Provider

The Job Search Manager will merge results from every provider.

---

# Standard Job Model

Every provider must return the same structure.

Example

```text
Job

Company

Title

Location

Experience

Skills

Job Description

Apply URL

Posting Date

Source
```

This allows the Matching Engine to remain independent of individual company implementations.

---

# Provider Responsibilities

Each provider is responsible for:

- Fetching jobs
- Parsing the response
- Converting jobs into the Standard Job Model
- Handling provider-specific errors
- Respecting robots.txt and rate limits where applicable

Providers should not perform resume matching or reporting.

---

# Job Search Manager Responsibilities

The Job Search Manager is responsible for:

- Request enabled providers from the Company Registry
- Running searches
- Aggregating results
- Deduplicating jobs
- Logging failures
- Returning a unified list of jobs

---

# Error Handling

Failure of one provider must not stop the entire search process.

Example

Cisco Provider ❌

↓

Continue

↓

Nokia Provider ✅

↓

Ericsson Provider ✅

↓

Return all successful results

---

# Extensibility

Adding a new company should require:

1. Create a new provider.
2. Implement the provider interface.
3. Register the provider.

No other module should require modification.

---

# Design Principles

The architecture follows:

- Open/Closed Principle
- Interface Segregation Principle
- Single Responsibility Principle
- Separation of Concerns

---

# Consequences

Advantages

- Easily supports hundreds of companies.
- Independent implementations.
- Easier testing.
- Easier debugging.
- Supports parallel execution.

Disadvantages

- More initial project structure.
- Requires one provider per company.

---

# Future Considerations

Future versions may include:

- Automatic provider discovery
- Plugin-based provider loading
- Parallel execution
- Retry policies
- Distributed job crawling