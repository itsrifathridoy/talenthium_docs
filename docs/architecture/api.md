# API Documentation

Complete API reference for Talenthium backend services.

## Base URLs

- **Development**: `http://localhost:8000/api`
- **Production**: `https://api.talenthium.com/api`
- **WebSocket**: `ws://localhost:8000/ws` (Development)

## Authentication

### JWT Token

All requests (except auth endpoints) require JWT token:

```http
Authorization: Bearer <your_jwt_token>
```

### Getting a Token

**Endpoint**: `POST /auth/login`

```bash
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600
}
```

## API Endpoints

### Authentication Service

#### Register
- **POST** `/auth/register`
- Create new user account
- Body: `{email, password, name, role}`

#### Login
- **POST** `/auth/login`
- Get JWT token
- Body: `{email, password}`

#### Refresh Token
- **POST** `/auth/refresh`
- Get new access token
- Body: `{refreshToken}`

#### Logout
- **POST** `/auth/logout`
- Invalidate token
- Headers: `Authorization`

### User Service

#### Get Profile
- **GET** `/users/profile`
- Get current user profile
- Returns: User object

#### Update Profile
- **PUT** `/users/profile`
- Update user information
- Body: User fields to update

#### Get User by ID
- **GET** `/users/{userId}`
- Get specific user profile
- Returns: User object

#### Search Users
- **GET** `/users/search`
- Query params: `name`, `tech`, `location`
- Returns: User array

### Project Service

#### List Projects
- **GET** `/projects`
- Get all projects
- Query params: `page`, `limit`, `filter`

#### Create Project
- **POST** `/projects`
- Create new project
- Body: Project data

#### Get Project
- **GET** `/projects/{projectId}`
- Get project details
- Returns: Project object

#### Update Project
- **PUT** `/projects/{projectId}`
- Update project
- Body: Fields to update

#### Delete Project
- **DELETE** `/projects/{projectId}`
- Remove project

#### Deploy Project
- **POST** `/projects/{projectId}/deploy`
- Deploy project live
- Body: Deployment config

#### Get Deployments
- **GET** `/projects/{projectId}/deployments`
- Get all deployments
- Returns: Deployment array

### Job Service

#### List Jobs
- **GET** `/jobs`
- Get all job listings
- Query params: `page`, `limit`, `filter`, `search`

#### Create Job
- **POST** `/jobs`
- Post new job
- Body: Job details
- Requires: Recruiter role

#### Get Job
- **GET** `/jobs/{jobId}`
- Get job details
- Returns: Job object

#### Apply for Job
- **POST** `/jobs/{jobId}/apply`
- Submit application
- Body: Application data
- Requires: Developer role

#### Get Applications
- **GET** `/jobs/{jobId}/applications`
- Get applications for job
- Returns: Application array
- Requires: Recruiter role

#### Update Application Status
- **PUT** `/applications/{applicationId}/status`
- Move application through pipeline
- Body: `{status}`

### Interview Service

#### Schedule AI Interview
- **POST** `/interviews/ai`
- Schedule automated interview
- Body: Interview config

#### Get Interview
- **GET** `/interviews/{interviewId}`
- Get interview details
- Returns: Interview object

#### Submit Interview
- **POST** `/interviews/{interviewId}/submit`
- Submit interview answers
- Body: Interview responses

#### Schedule Live Interview
- **POST** `/interviews/live`
- Schedule live interview
- Body: Interview details

#### Get Interview Results
- **GET** `/interviews/{interviewId}/results`
- Get evaluation results
- Returns: Results object

### Portfolio Service

#### Get Portfolio
- **GET** `/portfolio/{userId}`
- Get user portfolio
- Returns: Portfolio object

#### Generate CV
- **GET** `/portfolio/{userId}/cv`
- Generate PDF CV
- Returns: PDF file

#### Update Portfolio
- **PUT** `/portfolio`
- Update portfolio info
- Body: Portfolio data

### Mentorship Service

#### Search Mentors
- **GET** `/mentors`
- Find available mentors
- Query params: `expertise`, `availability`

#### Request Mentorship
- **POST** `/mentorship/request`
- Send mentorship request
- Body: `{mentorId, message}`

#### Get Mentorship Status
- **GET** `/mentorship/{mentorshipId}`
- Get mentorship info
- Returns: Mentorship object

#### Schedule Session
- **POST** `/mentorship/{mentorshipId}/sessions`
- Schedule mentorship session
- Body: Session details

## Response Format

### Success Response
```json
{
  "success": true,
  "code": 200,
  "message": "Request successful",
  "data": {
    // Response data
  }
}
```

### Error Response
```json
{
  "success": false,
  "code": 400,
  "message": "Error description",
  "errors": [
    {
      "field": "email",
      "message": "Invalid email format"
    }
  ]
}
```

## Error Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |
| 500 | Server Error |

## Rate Limiting

- **Limit**: 1000 requests per hour per user
- **Window**: Rolling 1-hour window
- **Headers**:
  - `X-RateLimit-Limit`: 1000
  - `X-RateLimit-Remaining`: Remaining requests
  - `X-RateLimit-Reset`: Unix timestamp

## Pagination

For list endpoints:

```bash
GET /api/jobs?page=1&limit=20&sort=created_at&order=desc
```

**Response**:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

## WebSocket Events

### Connection
```javascript
const socket = io('ws://localhost:8000/ws', {
  auth: {
    token: 'your_jwt_token'
  }
});
```

### Listening to Events
```javascript
socket.on('interview:scheduled', (data) => {
  console.log('Interview scheduled:', data);
});

socket.on('project:deployed', (data) => {
  console.log('Project deployed:', data);
});

socket.on('notification:received', (data) => {
  console.log('New notification:', data);
});
```

## SDK/Libraries

### JavaScript/TypeScript
- Official npm package: `talenthium-sdk`

```typescript
import { TalenthiumClient } from 'talenthium-sdk';

const client = new TalenthiumClient({
  apiKey: 'your_api_key',
  baseURL: 'https://api.talenthium.com'
});

// Use client
const jobs = await client.jobs.list();
```

### Python
- Official pip package: `talenthium-python`

```python
from talenthium import TalenthiumClient

client = TalenthiumClient(api_key='your_api_key')
jobs = client.jobs.list()
```

## Webhooks

Subscribe to events:

```bash
POST /api/webhooks
{
  "url": "https://your-domain.com/webhook",
  "events": ["interview:completed", "job:applied"]
}
```

## Next Steps

- [Architecture Overview](overview.md)
- [Technology Stack](tech-stack.md)
- [Installation Guide](../getting-started/installation.md)

## Support

For API questions: api-support@talenthium.com
Documentation: https://docs.talenthium.com
Community: https://community.talenthium.com
