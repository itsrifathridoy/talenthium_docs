# Installation & Setup

## System Requirements

### Minimum Requirements
- **OS**: Windows 10+, macOS 10.14+, or Linux (Ubuntu 18.04+)
- **Node.js**: v18.0.0 or higher
- **Java**: JDK 17 or higher
- **Docker**: 20.10+ (recommended for local development)
- **RAM**: 8GB minimum
- **Disk Space**: 20GB for full stack

### Recommended Setup
- **OS**: Windows 11, macOS 12+, or Ubuntu 22.04 LTS
- **Node.js**: v20 LTS
- **Java**: JDK 21
- **Docker**: Latest stable version
- **RAM**: 16GB
- **Disk Space**: 40GB

## Quick Installation

### Prerequisites

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-org/talenthium-app.git
   cd talenthium-app
   ```

2. **Install Node.js**
   - Download from [nodejs.org](https://nodejs.org/)
   - Verify installation: `node --version`

3. **Install Java**
   - Download from [oracle.com](https://www.oracle.com/java/technologies/downloads/)
   - Verify installation: `java -version`

4. **Install Docker**
   - Download from [docker.com](https://www.docker.com/)
   - Verify installation: `docker --version`

### Local Development Setup

#### Using Docker Compose (Recommended)

```bash
# Start all services
docker-compose up -d

# Verify services are running
docker ps

# Check logs
docker-compose logs -f

# Stop all services
docker-compose down
```

#### Manual Setup

=== "Frontend"

    ```bash
    # Navigate to frontend directory
    cd frontend

    # Install dependencies
    npm install

    # Create environment file
    cp .env.example .env.local

    # Start development server
    npm run dev
    ```

    Frontend will be available at: `http://localhost:3000`

=== "Backend Services"

    ```bash
    # Auth Service
    cd auth-service
    ./mvnw spring-boot:run

    # Project Service (new terminal)
    cd project-service
    ./mvnw spring-boot:run

    # Job Service (new terminal)
    cd job-services
    ./mvnw spring-boot:run

    # API Gateway (new terminal)
    cd api-gateway
    ./mvnw spring-boot:run
    ```

## Configuration

### Frontend Configuration

Create `.env.local` in the frontend directory:

```env
# API Configuration
NEXT_PUBLIC_API_URL=http://localhost:8000/api
NEXT_PUBLIC_WS_URL=ws://localhost:8000

# GitHub OAuth
NEXT_PUBLIC_GITHUB_CLIENT_ID=your_github_client_id
NEXT_PUBLIC_GITHUB_REDIRECT_URI=http://localhost:3000/auth/oauth-callback

# Feature Flags
NEXT_PUBLIC_ENABLE_MOCK_INTERVIEWS=true
NEXT_PUBLIC_ENABLE_PAIR_PROGRAMMING=true
```

### Backend Configuration

Each service has `application.yml` configuration:

```yaml
spring:
  application:
    name: service-name
  datasource:
    url: jdbc:postgresql://localhost:5432/database_name
    username: user
    password: password
  jpa:
    hibernate:
      ddl-auto: update
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: service-group
```

## Verifying Installation

### 1. Check Docker Containers
```bash
docker ps
```

Expected running containers:
- auth-service-db (PostgreSQL)
- job-service-db (PostgreSQL)
- project-service-db (PostgreSQL)
- portfolio-service-db (PostgreSQL)
- auth-service-redis (Redis)
- kafka (cluster)
- rabbitmq
- kafka-ui

### 2. Check Services Health

```bash
# Auth Service
curl http://localhost:8001/health

# Project Service
curl http://localhost:8002/health

# Job Service
curl http://localhost:8003/health

# API Gateway
curl http://localhost:8000/health
```

### 3. Verify Databases

```bash
# Connect to auth database
psql -h localhost -p 5001 -U auth -d auth

# List tables
\dt

# Exit
\q
```

### 4. Check Frontend

Open browser and navigate to `http://localhost:3000`

## Troubleshooting

### Docker Issues

!!! failure "Port Already in Use"
    ```bash
    # Find process using port
    lsof -i :8000  # For port 8000
    
    # Kill process
    kill -9 <PID>
    ```

!!! failure "Docker Daemon Not Running"
    - **Windows/Mac**: Start Docker Desktop
    - **Linux**: `sudo systemctl start docker`

### Database Connection Issues

!!! failure "Connection Refused"
    ```bash
    # Check if database is running
    docker ps | grep auth-service-db
    
    # Check logs
    docker logs auth-service-db
    
    # Restart service
    docker restart auth-service-db
    ```

### Frontend Build Issues

!!! failure "Module Not Found"
    ```bash
    # Clear node_modules
    rm -rf node_modules
    rm package-lock.json
    
    # Reinstall
    npm install
    ```

## Development Tools

### Recommended IDE Setup

- **Backend**: IntelliJ IDEA or VS Code with Spring Boot extension
- **Frontend**: VS Code or WebStorm
- **Database**: DBeaver or pgAdmin

### Useful Commands

```bash
# View all running services
docker-compose ps

# Follow logs for specific service
docker-compose logs -f auth-service

# Rebuild services
docker-compose up --build

# Reset databases
docker-compose down -v
docker-compose up -d
```

## Next Steps

- [Quick Start Guide](quick-start.md)
- [Architecture Overview](../architecture/overview.md)
- [For Developers](../developer-guide/registration.md)
- [For Recruiters](../recruiter-guide/getting-started.md)

## Getting Help

For installation issues:
- Check [FAQ](../faq.md) section
- Review service logs: `docker logs <container-name>`
- Consult [Architecture Guide](../architecture/overview.md)
