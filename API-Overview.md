<html><head></head><body><h1>📡 API Overview</h1>
<p>Comprehensive guide to the RANWIP Project Management API endpoints, request/response formats, and usage patterns.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="#-api-architecture">🌐 API Architecture</a></li>
<li><a href="#-base-url--versioning">🔗 Base URL &amp; Versioning</a></li>
<li><a href="#-authentication">🔐 Authentication</a></li>
<li><a href="#-endpoint-categories">📊 Endpoint Categories</a></li>
<li><a href="#-requestresponse-format">📝 Request/Response Format</a></li>
<li><a href="#%EF%B8%8F-error-handling">⚠️ Error Handling</a></li>
<li><a href="#-rate-limiting">📈 Rate Limiting</a></li>
<li><a href="#-testing">🧪 Testing</a></li>
</ul>
<h2>🌐 API Architecture</h2>
<p>The RANWIP API follows RESTful principles with a clean, predictable structure:</p>
<pre><code>RANWIP Project Management API
├── Authentication System (JWT-based)
├── Resource Management (CRUD operations)
├── Relationship Handling (Foreign keys &amp; joins)
├── Real-time Features (WebSocket support)
└── Analytics &amp; Reporting (Aggregated data)
</code></pre>
<h3>API Design Principles</h3>
<ul>
<li><strong>RESTful Architecture</strong>: Standard HTTP methods and status codes</li>
<li><strong>Resource-Based URLs</strong>: Clear, hierarchical endpoint structure</li>
<li><strong>Stateless Communication</strong>: JWT tokens for authentication</li>
<li><strong>JSON Format</strong>: All requests and responses in JSON</li>
<li><strong>Consistent Patterns</strong>: Predictable naming and structure</li>
<li><strong>Comprehensive Documentation</strong>: Swagger/OpenAPI specification</li>
</ul>
<h2>🔗 Base URL &amp; Versioning</h2>
<h3>Base URL</h3>
<pre><code>Development:  http://localhost:3000
Production:   https://api.ranwip.com
Staging:      https://api-staging.ranwip.com
</code></pre>
<h3>API Documentation</h3>
<pre><code>Swagger UI:   {base_url}/api
JSON Schema:  {base_url}/api-json
Health Check: {base_url}/health
</code></pre>
<h3>Versioning Strategy</h3>
<p>Currently using <strong>URL versioning</strong> (future-ready):</p>
<pre><code>v1 (current): /api/v1/...
v2 (future):  /api/v2/...
</code></pre>
<h2>🔐 Authentication</h2>
<h3>Authentication Methods</h3>

Method | Usage | Example
-- | -- | --
No Auth | Public endpoints | /health, /auth/register
JWT Bearer | Protected endpoints | Authorization: Bearer <token>


<h3>Rate Limit Headers</h3>
<pre><code class="language-http">X-RateLimit-Limit: 100
X-RateLimit-Remaining: 85
X-RateLimit-Reset: 1642694400
X-RateLimit-Window: 900
</code></pre>
<h3>Rate Limit Exceeded Response</h3>
<pre><code class="language-json">{
  "statusCode": 429,
  "message": "Too many requests from this IP, please try again later",
  "error": "Too Many Requests",
  "retryAfter": 900
}
</code></pre>
<h2>🧪 Testing</h2>
<h3>Postman Collection</h3>
<p><strong>Download</strong>: <a>RANWIP API Postman Collection</a></p>
<p><strong>Features</strong>:</p>
<ul>
<li>Pre-configured requests for all endpoints</li>
<li>Automatic token management</li>
<li>Environment variables</li>
<li>Test scripts</li>
</ul>
<h3>cURL Examples</h3>
<h4>Authentication</h4>
<pre><code class="language-bash"># Register
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"SecurePass123!","role":"developer","department":"Engineering"}'

# Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"SecurePass123!"}'
</code></pre>
<h4>Projects</h4>
<pre><code class="language-bash"># Create project
curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"My Project","description":"Test project","ownerId":"user-id"}'

# Get projects
curl -X GET http://localhost:3000/projects \
  -H "Authorization: Bearer $TOKEN"
</code></pre>
<h4>Tasks</h4>
<pre><code class="language-bash"># Create task
curl -X POST http://localhost:3000/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Task","projectId":1,"reporterId":"user-id"}'

# Update task
curl -X PATCH http://localhost:3000/tasks/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status":"in-progress"}'
</code></pre>
<h3>Testing Tools</h3>
<h4>Automated Testing</h4>
<pre><code class="language-bash"># Unit tests
npm run test

# E2E tests
npm run test:e2e

# API tests with Newman
npm run test:api
</code></pre>
<h4>Manual Testing</h4>
<ul>
<li><strong>Swagger UI</strong>: Interactive API documentation</li>
<li><strong>Postman</strong>: Comprehensive API testing</li>
<li><strong>Insomnia</strong>: Alternative REST client</li>
<li><strong>HTTPie</strong>: Command-line HTTP client</li>
</ul>
<h2>📚 Detailed Endpoint Documentation</h2>
<p>For comprehensive endpoint documentation, visit:</p>
<h3>🔐 Authentication Endpoints</h3>
<ul>
<li><strong><a>Authentication API Reference</a></strong> - Complete auth flow</li>
</ul>
<h3>👤 User Management</h3>
<ul>
<li><strong><a>User Management API</a></strong> - User CRUD operations</li>
</ul>
<h3>📁 Project Management</h3>
<ul>
<li><strong><a>Project Management API</a></strong> - Project lifecycle</li>
</ul>
<h3>📝 Task Management</h3>
<ul>
<li><strong><a>Task Management API</a></strong> - Task operations</li>
</ul>
<h3>👥 Team Management</h3>
<ul>
<li><strong><a>Team Management API</a></strong> - Team coordination</li>
</ul>
<h3>💬 Comments System</h3>
<ul>
<li><strong><a>Comments API</a></strong> - Communication features</li>
</ul>
<h3>⏰ Time Tracking</h3>
<ul>
<li><strong><a>Time Tracking API</a></strong> - Time management</li>
</ul>
<h2>🚀 Getting Started</h2>
<ol>
<li><strong><a>🔐 Authenticate</a></strong> - Get your JWT token</li>
<li><strong><a>👤 Create Users</a></strong> - Set up team members</li>
<li><strong><a>📁 Create Projects</a></strong> - Start your first project</li>
<li><strong><a>📝 Add Tasks</a></strong> - Break down the work</li>
<li><strong><a>⏰ Track Time</a></strong> - Monitor progress</li>
</ol>
<h2>🛠️ Development Tools</h2>
<h3>API Documentation</h3>
<ul>
<li><strong>Swagger UI</strong>: http://localhost:3000/api</li>
<li><strong>JSON Schema</strong>: http://localhost:3000/api-json</li>
</ul>
<h3>Debugging</h3>
<ul>
<li><strong>Health Check</strong>: http://localhost:3000/health</li>
<li><strong>Server Logs</strong>: Check console output</li>
<li><strong>Database Queries</strong>: Enable logging in TypeORM</li>
</ul>
<h3>Client Libraries</h3>
<ul>
<li><strong>JavaScript</strong>: Fetch API, Axios</li>
<li><strong>Python</strong>: Requests, HTTPx</li>
<li><strong>PHP</strong>: Guzzle, cURL</li>
<li><strong>Java</strong>: OkHttp, HttpClient</li>
<li><strong>C#</strong>: HttpClient, RestSharp</li>
</ul>
<hr>
<h2>🎯 Next Steps</h2>
<ol>
<li><strong><a>🔐 Start with Authentication</a></strong> - Get authenticated</li>
<li><strong><a>📮 Import Postman Collection</a></strong> - Begin testing</li>
<li><strong><a>🧪 Run Test Suite</a></strong> - Validate functionality</li>
<li><strong><a>🚀 Deploy Your Application</a></strong> - Go live</li>
</ol>
<p><strong>Ready to build something amazing? Let's get started! 🚀</strong></p></body></html># 📡 API Overview

Comprehensive guide to the RANWIP Project Management API endpoints, request/response formats, and usage patterns.

## 📋 Table of Contents

- [[🌐 API Architecture](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-api-architecture)](#-api-architecture)
- [[🔗 Base URL & Versioning](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-base-url--versioning)](#-base-url--versioning)
- [[🔐 Authentication](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-authentication)](#-authentication)
- [[📊 Endpoint Categories](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-categories)](#-endpoint-categories)
- [[📝 Request/Response Format](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-requestresponse-format)](#-requestresponse-format)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[📈 Rate Limiting](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-rate-limiting)](#-rate-limiting)
- [[🧪 Testing](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-testing)](#-testing)

## 🌐 API Architecture

The RANWIP API follows RESTful principles with a clean, predictable structure:

```
RANWIP Project Management API
├── Authentication System (JWT-based)
├── Resource Management (CRUD operations)
├── Relationship Handling (Foreign keys & joins)
├── Real-time Features (WebSocket support)
└── Analytics & Reporting (Aggregated data)
```

### API Design Principles

- **RESTful Architecture**: Standard HTTP methods and status codes
- **Resource-Based URLs**: Clear, hierarchical endpoint structure
- **Stateless Communication**: JWT tokens for authentication
- **JSON Format**: All requests and responses in JSON
- **Consistent Patterns**: Predictable naming and structure
- **Comprehensive Documentation**: Swagger/OpenAPI specification

## 🔗 Base URL & Versioning

### Base URL
```
Development:  http://localhost:3000
Production:   https://api.ranwip.com
Staging:      https://api-staging.ranwip.com
```

### API Documentation
```
Swagger UI:   {base_url}/api
JSON Schema:  {base_url}/api-json
Health Check: {base_url}/health
```

### Versioning Strategy
Currently using **URL versioning** (future-ready):
```
v1 (current): /api/v1/...
v2 (future):  /api/v2/...
```

## 🔐 Authentication

### Authentication Methods

| Method | Usage | Example |
|--------|-------|---------|
| **No Auth** | Public endpoints | `/health`, `/auth/register` |
| **JWT Bearer** | Protected endpoints | `Authorization: Bearer <token>` |

### Token Format
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### Authentication Flow
1. **Register** → Get JWT token
2. **Login** → Get JWT token  
3. **Include token** → In Authorization header
4. **Refresh token** → Before expiration

## 📊 Endpoint Categories

### 🏥 Health & Status

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/` | GET | None | API welcome message |
| `/health` | GET | None | Service health check |

### 🔐 Authentication

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/auth/register` | POST | None | User registration |
| `/auth/login` | POST | None | User login |
| `/auth/logout` | POST | JWT | User logout |
| `/auth/profile` | GET | JWT | Current user profile |
| `/auth/refresh` | POST | JWT | Refresh JWT token |
| `/auth/verify` | GET | JWT | Verify token validity |
| `/auth/change-password` | PATCH | JWT | Change password |

### 👤 User Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/users` | GET | JWT | List all users |
| `/users` | POST | JWT | Create new user |
| `/users/me` | GET | JWT | Current user details |
| `/users/me` | PATCH | JWT | Update own profile |
| `/users/:id` | GET | JWT | Get user by ID |
| `/users/:id` | PATCH | JWT | Update user |
| `/users/:id` | DELETE | JWT | Delete user |
| `/users/email/:email` | GET | JWT | Find user by email |
| `/users/:id/online-status` | PATCH | JWT | Update online status |

### 📁 Project Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/projects` | GET | JWT | List all projects |
| `/projects` | POST | JWT | Create new project |
| `/projects/:id` | GET | JWT | Get project details |
| `/projects/:id` | PATCH | JWT | Update project |
| `/projects/:id` | DELETE | JWT | Delete project |
| `/projects/:id/team/:userId` | POST | JWT | Add team member |
| `/projects/:id/team/:userId` | DELETE | JWT | Remove team member |

### 📝 Task Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/tasks` | GET | JWT | List all tasks |
| `/tasks` | POST | JWT | Create new task |
| `/tasks/:id` | GET | JWT | Get task details |
| `/tasks/:id` | PATCH | JWT | Update task |
| `/tasks/:id` | DELETE | JWT | Delete task |
| `/tasks/:id/logged-hours` | PATCH | JWT | Update logged hours |

### 👥 Team Management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/teams` | GET | JWT | List all teams |
| `/teams` | POST | JWT | Create new team |
| `/teams/:id` | GET | JWT | Get team details |
| `/teams/:id` | PATCH | JWT | Update team |
| `/teams/:id` | DELETE | JWT | Delete team |

### 💬 Comments System

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/comments` | GET | JWT | List all comments |
| `/comments` | POST | JWT | Create new comment |
| `/comments/:id` | GET | JWT | Get comment details |
| `/comments/:id` | PATCH | JWT | Update comment |
| `/comments/:id` | DELETE | JWT | Delete comment |

### ⏰ Time Tracking

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/time-entries` | GET | JWT | List time entries |
| `/time-entries` | POST | JWT | Create time entry |
| `/time-entries/:id` | GET | JWT | Get time entry |
| `/time-entries/:id` | PATCH | JWT | Update time entry |
| `/time-entries/:id` | DELETE | JWT | Delete time entry |
| `/time-entries/reports/user/:id/total` | GET | JWT | User total hours |
| `/time-entries/reports/project/:id/total` | GET | JWT | Project total hours |
| `/time-entries/timesheet/user/:id/week` | GET | JWT | Weekly timesheet |

## 📝 Request/Response Format

### Request Headers

```http
Content-Type: application/json
Authorization: Bearer <jwt-token>
Accept: application/json
```

### Standard Response Format

#### Success Response
```json
{
  "id": 1,
  "name": "Sample Project",
  "description": "Project description",
  "status": "active",
  "createdAt": "2025-01-15T10:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

#### Error Response
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "email",
      "message": "Email must be a valid email address"
    }
  ]
}
```

### HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| **200** | OK | Successful GET, PATCH requests |
| **201** | Created | Successful POST requests |
| **204** | No Content | Successful DELETE requests |
| **400** | Bad Request | Invalid request data |
| **401** | Unauthorized | Authentication required |
| **403** | Forbidden | Insufficient permissions |
| **404** | Not Found | Resource not found |
| **409** | Conflict | Resource already exists |
| **422** | Unprocessable Entity | Validation errors |
| **429** | Too Many Requests | Rate limit exceeded |
| **500** | Internal Server Error | Server-side error |

### Pagination

For endpoints returning lists:

#### Request
```http
GET /projects?page=2&limit=10&sort=createdAt&order=desc
```

#### Response
```json
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 10,
    "total": 95,
    "pages": 10,
    "hasNext": true,
    "hasPrev": true
  }
}
```

### Filtering & Sorting

#### Query Parameters

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `page` | number | Page number (1-based) | `?page=2` |
| `limit` | number | Items per page (max 100) | `?limit=25` |
| `sort` | string | Sort field | `?sort=createdAt` |
| `order` | string | Sort direction (asc/desc) | `?order=desc` |
| `search` | string | Search query | `?search=urgent` |
| `filter` | object | Filter conditions | `?status=active` |

#### Examples

```http
# Get active projects, sorted by creation date
GET /projects?status=active&sort=createdAt&order=desc

# Search tasks by title
GET /tasks?search=authentication&limit=5

# Get user's time entries for date range
GET /time-entries?user=123&startDate=2025-01-01&endDate=2025-01-31

# Filter teams by department
GET /teams?department=Engineering
```

## ⚠️ Error Handling

### Error Response Structure

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "timestamp": "2025-01-15T10:00:00.000Z",
  "path": "/api/projects",
  "details": [
    {
      "field": "name",
      "value": "",
      "message": "Name is required",
      "code": "REQUIRED_FIELD"
    }
  ]
}
```

### Common Error Types

#### Validation Errors (400)
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "email",
      "message": "Email must be a valid email address"
    },
    {
      "field": "password",
      "message": "Password must be at least 8 characters long"
    }
  ]
}
```

#### Authentication Errors (401)
```json
{
  "statusCode": 401,
  "message": "Access token is required",
  "error": "Unauthorized"
}
```

#### Authorization Errors (403)
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions",
  "error": "Forbidden"
}
```

#### Not Found Errors (404)
```json
{
  "statusCode": 404,
  "message": "Project with ID 123 not found",
  "error": "Not Found"
}
```

### Error Handling Best Practices

#### Client-Side Error Handling
```javascript
const handleApiCall = async (url, options) => {
  try {
    const response = await fetch(url, options);
    
    if (!response.ok) {
      const error = await response.json();
      
      switch (response.status) {
        case 401:
          // Redirect to login
          window.location.href = '/login';
          break;
        case 403:
          // Show permission denied message
          showError('You do not have permission to perform this action');
          break;
        case 422:
          // Handle validation errors
          handleValidationErrors(error.details);
          break;
        default:
          // Generic error message
          showError(error.message || 'An error occurred');
      }
      
      throw error;
    }
    
    return await response.json();
  } catch (error) {
    console.error('API call failed:', error);
    throw error;
  }
};
```

## 📈 Rate Limiting

### Rate Limit Rules

| Endpoint Category | Limit | Window | Notes |
|-------------------|-------|--------|-------|
| **Authentication** | 10 req/min | Per IP | Login, register |
| **General API** | 100 req/15min | Per user | Most endpoints |
| **File Upload** | 5 req/min | Per user | Large operations |
| **Reports** | 20 req/hour | Per user | Analytics endpoints |

### Rate Limit Headers

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 85
X-RateLimit-Reset: 1642694400
X-RateLimit-Window: 900
```

### Rate Limit Exceeded Response

```json
{
  "statusCode": 429,
  "message": "Too many requests from this IP, please try again later",
  "error": "Too Many Requests",
  "retryAfter": 900
}
```

## 🧪 Testing

### Postman Collection

**Download**: [RANWIP API Postman Collection](Postman-Collection)

**Features**:
- Pre-configured requests for all endpoints
- Automatic token management
- Environment variables
- Test scripts

### cURL Examples

#### Authentication
```bash
# Register
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"SecurePass123!","role":"developer","department":"Engineering"}'

# Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"SecurePass123!"}'
```

#### Projects
```bash
# Create project
curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"My Project","description":"Test project","ownerId":"user-id"}'

# Get projects
curl -X GET http://localhost:3000/projects \
  -H "Authorization: Bearer $TOKEN"
```

#### Tasks
```bash
# Create task
curl -X POST http://localhost:3000/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Task","projectId":1,"reporterId":"user-id"}'

# Update task
curl -X PATCH http://localhost:3000/tasks/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status":"in-progress"}'
```

### Testing Tools

#### Automated Testing
```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# API tests with Newman
npm run test:api
```

#### Manual Testing
- **Swagger UI**: Interactive API documentation
- **Postman**: Comprehensive API testing
- **Insomnia**: Alternative REST client
- **HTTPie**: Command-line HTTP client

## 📚 Detailed Endpoint Documentation

For comprehensive endpoint documentation, visit:

### 🔐 Authentication Endpoints
- **[Authentication API Reference](Authentication-Endpoints)** - Complete auth flow

### 👤 User Management
- **[User Management API](User-Management-Endpoints)** - User CRUD operations

### 📁 Project Management  
- **[Project Management API](Project-Management-Endpoints)** - Project lifecycle

### 📝 Task Management
- **[Task Management API](Task-Management-Endpoints)** - Task operations

### 👥 Team Management
- **[Team Management API](Team-Management-Endpoints)** - Team coordination

### 💬 Comments System
- **[Comments API](Comments-System-Endpoints)** - Communication features

### ⏰ Time Tracking
- **[Time Tracking API](Time-Tracking-Endpoints)** - Time management

## 🚀 Getting Started

1. **[🔐 Authenticate](Authentication-Endpoints)** - Get your JWT token
2. **[👤 Create Users](User-Management-Endpoints)** - Set up team members  
3. **[📁 Create Projects](Project-Management-Endpoints)** - Start your first project
4. **[📝 Add Tasks](Task-Management-Endpoints)** - Break down the work
5. **[⏰ Track Time](Time-Tracking-Endpoints)** - Monitor progress

## 🛠️ Development Tools

### API Documentation
- **Swagger UI**: http://localhost:3000/api
- **JSON Schema**: http://localhost:3000/api-json

### Debugging
- **Health Check**: http://localhost:3000/health
- **Server Logs**: Check console output
- **Database Queries**: Enable logging in TypeORM

### Client Libraries
- **JavaScript**: Fetch API, Axios
- **Python**: Requests, HTTPx  
- **PHP**: Guzzle, cURL
- **Java**: OkHttp, HttpClient
- **C#**: HttpClient, RestSharp

---

## 🎯 Next Steps

1. **[🔐 Start with Authentication](Authentication-Endpoints)** - Get authenticated
2. **[📮 Import Postman Collection](Postman-Collection)** - Begin testing
3. **[🧪 Run Test Suite](Testing-Guide)** - Validate functionality
4. **[🚀 Deploy Your Application](Deployment-Guide)** - Go live

**Ready to build something amazing? Let's get started! 🚀**