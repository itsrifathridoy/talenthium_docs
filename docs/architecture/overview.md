# System Architecture Overview

High-level overview of Talenthium's technical architecture.

## Architecture Layers

```
┌─────────────────────────────────────────────────┐
│         Presentation Layer (Frontend)           │
│  • Next.js with TypeScript                      │
│  • React Components                             │
│  • Real-time UI Updates                         │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────v────────────────────────────┐
│    API Gateway & Authentication Layer           │
│  • Spring Cloud Gateway                         │
│  • JWT Token Management                         │
│  • CORS & Security Filters                      │
│  • Rate Limiting                                │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────v────────────────────────────┐
│      Microservices Layer                        │
│  • Auth Service                                 │
│  • Project Service                              │
│  • Job Service                                  │
│  • Portfolio Service                            │
│  • Notification Service                         │
│  • Interview Service                            │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────v────────────────────────────┐
│       Data & Event Processing Layer             │
│  • PostgreSQL Databases                         │
│  • Redis Cache                                  │
│  • Kafka Event Streaming                        │
│  • RabbitMQ Async Processing                    │
└─────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Framework**: Next.js 14+
- **Language**: TypeScript
- **State Management**: React Context API / Redux
- **Styling**: Tailwind CSS
- **Real-time**: WebSockets
- **Build**: Webpack (via Next.js)

### Backend
- **Language**: Java 17+
- **Framework**: Spring Boot 3.0+
- **API Gateway**: Spring Cloud Gateway
- **Service Discovery**: Spring Cloud Netflix Eureka
- **Data Access**: Spring Data JPA/Hibernate

### Databases
- **Primary**: PostgreSQL 14+
- **Cache**: Redis Stack
- **Session Store**: Redis

### Message Queues
- **Event Streaming**: Apache Kafka 7.0+
- **Task Queuing**: RabbitMQ 3.12+

### DevOps
- **Containerization**: Docker
- **Orchestration**: Kubernetes (optional)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus, Grafana

## Microservices

### 1. Authentication Service
- User registration & login
- JWT token generation
- OAuth integration (GitHub)
- Session management
- Password reset
- Two-factor authentication

### 2. Project Service
- Project CRUD operations
- GitHub integration
- Deployment orchestration
- File upload handling
- Analytics tracking
- WebSocket for real-time updates

### 3. Job Service
- Job CRUD operations
- Application management
- Interview scheduling
- Question management
- AI interview evaluation
- Shortlisting algorithms

### 4. Portfolio Service
- Portfolio generation
- CV building
- Profile customization
- Achievement tracking
- Analytics dashboard
- Auto-updates from GitHub

### 5. Notification Service
- Email notifications
- In-app notifications
- Message queuing
- Template management
- Batch processing

### 6. Mentorship Service
- Mentor matching
- Session scheduling
- Chat/messaging
- Code review tools
- Feedback management

### 7. Interview Service
- AI interview engine
- Live interview support
- Code editor integration
- Video/audio handling
- Performance evaluation
- Feedback generation

## Data Models

### Core Entities

**User**
- Profile information
- Authentication credentials
- Role (Developer/Recruiter/Mentor/Admin)
- Settings and preferences

**Project**
- Metadata (name, description, tech stack)
- GitHub repository link
- Deployment information
- Contributors
- Commits and activity

**Job**
- Title, description, requirements
- Salary and benefits
- Application deadline
- Interview rounds
- Status (open/closed/filled)

**Application**
- Job ID, Developer ID
- Status (applied/reviewing/shortlisted/rejected)
- AI score and match percentage
- Interview results
- Notes from recruiter

**Interview**
- Type (AI/Live)
- Candidate and interviewer
- Schedule and duration
- Questions and results
- Recording (if applicable)
- Feedback and score

**Mentorship**
- Mentor ID, Mentee ID
- Status (active/ended)
- Created date
- Session history
- Feedback and notes

## Communication Patterns

### Synchronous
- REST APIs for CRUD operations
- gRPC for service-to-service communication
- WebSockets for real-time updates

### Asynchronous
- Kafka for event streaming
- RabbitMQ for task queuing
- Email notifications via Notification Service

### Event Flows

**User Registration**
1. Auth Service receives registration
2. Creates user in database
3. Publishes UserCreatedEvent to Kafka
4. Notification Service consumes event
5. Sends welcome email

**Project Deployment**
1. Project Service receives deploy request
2. Validates project
3. Publishes DeploymentStartedEvent
4. Deployment engine builds Docker image
5. Publishes DeploymentCompleted event
6. Notification Service notifies developer

## Security Architecture

### Authentication
- JWT tokens with expiration
- Refresh token rotation
- Secure password hashing (bcrypt)
- OAuth integration for GitHub

### Authorization
- Role-based access control (RBAC)
- Service-level authorization
- Resource-level permissions
- Admin oversight capabilities

### Data Protection
- Encryption in transit (TLS/HTTPS)
- Encryption at rest (if needed)
- Secure secrets management
- SQL injection prevention
- CSRF protection

### API Security
- Rate limiting
- Input validation
- Output encoding
- CORS restrictions
- API key management

## Deployment Architecture

### Development
- Docker Compose for local setup
- All services run in containers
- PostgreSQL, Redis, Kafka locally

### Production
- Kubernetes cluster
- Service mesh (optional)
- Load balancers
- Auto-scaling policies
- Health checks
- Rolling updates

### Infrastructure
- Cloud provider (AWS/GCP/Azure)
- Database managed service
- Redis as managed service
- Container registry
- CDN for assets

## Performance Optimization

### Caching Strategy
- Redis for session storage
- Database query caching
- API response caching
- Asset caching (CDN)

### Database Optimization
- Indexed queries
- Connection pooling
- Query optimization
- Partitioning for large tables

### API Performance
- Pagination for list endpoints
- Partial responses (filtering)
- Async operations for heavy tasks
- WebSocket for real-time data

## Monitoring & Logging

### Metrics
- API response times
- Error rates
- Service availability
- Database performance
- Cache hit ratio

### Logging
- Centralized logging
- Structured logs (JSON)
- Log levels and filtering
- Audit trails

### Alerting
- Critical error alerts
- Performance degradation
- Service downtime
- Security events

## Next Steps

- [Technology Stack Details](tech-stack.md)
- [API Documentation](api.md)
- [Installation & Deployment](../getting-started/installation.md)
