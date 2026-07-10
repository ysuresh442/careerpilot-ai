# ADR-003: Company Registry Architecture

**Status:** Accepted

**Date:** 2026-07-10

---

# Context

The AI Job Agent is expected to search jobs from hundreds or eventually thousands of companies.

Each company may have:

- Different career URLs
- Different providers
- Different priorities
- Different supported locations
- Different technologies

Hardcoding company information inside the application would violate the Open/Closed Principle and make adding or removing companies difficult.

The system requires a centralized mechanism to manage company configurations independently from the application logic.

---

# Decision

A Company Registry component will be introduced.

The Company Registry is responsible for:

- Loading company configurations
- Validating configuration
- Returning enabled companies
- Instantiating the correct provider
- Hiding implementation details from the Job Search Manager

The Company Registry will load its configuration from a YAML file.

The Job Search Manager will never access the YAML file directly.

---

# Architecture

```
                 companies.yaml
                        │
                        ▼
               Company Registry
                        │
          Validate Configuration
                        │
         Create Provider Objects
                        │
                        ▼
              Job Search Manager
                        │
             Execute Job Search
```

---

# Responsibilities

## Company Registry

Responsible for:

- Reading companies.yaml
- Validating configuration
- Loading enabled companies
- Creating provider instances
- Returning provider objects

Not responsible for:

- Searching jobs
- Parsing job descriptions
- Resume matching
- Reporting

---

## Job Search Manager

Responsible for:

- Requesting providers from the Company Registry
- Executing providers
- Aggregating results
- Handling provider failures
- Returning unified job data

---

# Configuration

Company metadata will be maintained inside:

config/companies.yaml

Example:

```yaml
companies:

  - id: cisco
    name: Cisco
    enabled: true
    priority: high
    provider: cisco
    careers_url: https://jobs.cisco.com
    locations:
      - Bengaluru
      - Pune
    tags:
      - packet-core
      - networking
      - cplusplus

  - id: nokia
    name: Nokia
    enabled: true
    priority: high
    provider: nokia
    careers_url: https://careers.nokia.com
    locations:
      - Bengaluru
      - Noida
    tags:
      - telecom
      - 5g
```

---

# Why YAML?

YAML was selected because:

- Human readable
- Easy to maintain
- Version controlled
- No database dependency
- Easy to review in pull requests

Future versions may replace YAML with a database without affecting other modules because the Company Registry abstracts the configuration source.

---

# Design Principles

This design follows:

- Open/Closed Principle
- Single Responsibility Principle
- Separation of Concerns
- Dependency Inversion Principle

---

# Advantages

- Easy to add companies
- Easy to disable companies
- Easy to validate configuration
- No application code changes when adding providers
- Centralized configuration

---

# Disadvantages

- Additional abstraction layer
- Slightly more initial implementation

---

# Future Considerations

Future enhancements may include:

- Loading configuration from a database
- Remote configuration service
- Dynamic provider discovery
- Feature flags
- Provider health monitoring