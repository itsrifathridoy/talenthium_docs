# Platform Overview

## Introduction

Talenthium is a revolutionary platform that bridges the gap between developer talent and recruitment opportunities. Unlike traditional hiring platforms that rely solely on static resumes and keyword filters, Talenthium provides a dynamic, skill-based environment where developers can showcase their real capabilities through live projects, active contributions, and continuous learning.

## Platform Pillars

### 1. **Visibility**
Developers get real visibility for their work through:
- Live project deployments
- Automated portfolio updates
- GitHub contribution tracking
- Performance metrics and achievements

### 2. **Growth**
The platform supports professional development through:
- Mentorship programs
- Mock interview preparation
- Pair programming sessions
- Continuous skill assessment

### 3. **Discovery**
Recruiters can discover talent efficiently via:
- AI-powered candidate matching
- Comprehensive portfolio review
- Real-time activity tracking
- Intelligent shortlisting systems

## Key Statistics

| Aspect | Feature |
|--------|---------|
| **User Base** | Developers, Recruiters, Mentors |
| **Core Services** | 10+ integrated features |
| **Deployment Support** | Docker-based live hosting |
| **Interview Types** | AI-assisted + Live coding sessions |
| **Integration** | GitHub, repositories, contribution tracking |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Talenthium Platform                   │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Developers  │  │  Recruiters  │  │   Mentors    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│           │               │                  │           │
│           └───────────────┼──────────────────┘           │
│                           │                              │
│        ┌──────────────────┴──────────────────┐           │
│        │    API Gateway & Authentication     │           │
│        └──────────────────┬──────────────────┘           │
│                           │                              │
│  ┌────────────────────────┼────────────────────────┐    │
│  │                        │                        │    │
│  ▼                        ▼                        ▼    │
│ ┌─────────────────────────────────────────────────────┐ │
│ │           Microservices Architecture               │ │
│ ├─────────────────────────────────────────────────────┤ │
│ │ • Auth Service     • Project Service               │ │
│ │ • Job Service      • Portfolio Service             │ │
│ │ • Interview Svc    • Notification Service          │ │
│ │ • Shortlist Svc    • Mentorship Service            │ │
│ └─────────────────────────────────────────────────────┘ │
│                           │                              │
│        ┌──────────────────┼──────────────────┐           │
│        │                  │                  │           │
│        ▼                  ▼                  ▼           │
│    ┌────────┐         ┌────────┐        ┌─────────┐    │
│    │Database│         │  Cache │        │Message Q│    │
│    │(Postgres)        │(Redis) │        │(Kafka)  │    │
│    └────────┘         └────────┘        └─────────┘    │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

## System Scope

### In Scope
✅ Developer portfolio management and deployment
✅ Job posting and application workflows
✅ AI-powered interviews and assessment
✅ Real-time collaboration (pair programming)
✅ Mentorship request and management
✅ User moderation and content review
✅ GitHub integration and contribution tracking

### Out of Scope
❌ Legal contracting
❌ Salary negotiation
❌ Onboarding processes
❌ Third-party payment services
❌ HR management
❌ Background verification

## Data Flow

```mermaid
graph LR
    A[Developer] -->|Login| B[Auth Service]
    B -->|Creates Session| C{API Gateway}
    C -->|Project Data| D[Project Service]
    C -->|Job Data| E[Job Service]
    C -->|Interview Data| F[Interview Service]
    D -->|Trigger| G[Kafka]
    E -->|Trigger| G
    F -->|Trigger| G
    G -->|Email| H[Notification Service]
    D --> I[(Database)]
    E --> I
    F --> I
```

## Technology Highlights

- **Frontend**: Next.js with TypeScript
- **Backend**: Spring Boot microservices
- **Real-time**: Kafka for event streaming
- **Database**: PostgreSQL for persistence
- **Cache**: Redis for performance
- **DevOps**: Docker & Kubernetes ready

## Next Steps

- [Learn about User Roles](../platform/users-roles.md)
- [Explore Use Cases](../platform/use-cases.md)
- [Start as a Developer](../developer-guide/registration.md)
- [Start as a Recruiter](../recruiter-guide/getting-started.md)
