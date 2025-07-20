<html><head></head><body><h1>📁 Project Management Endpoints</h1>
<p>Comprehensive documentation for all project management API endpoints in the RANWIP Project Management API.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="#-overview">🎯 Overview</a></li>
<li><a href="#-endpoint-summary">🔗 Endpoint Summary</a></li>
<li><a href="#-detailed-endpoints">📝 Detailed Endpoints</a></li>
<li><a href="#-usage-examples">💡 Usage Examples</a></li>
<li><a href="#%EF%B8%8F-error-handling">⚠️ Error Handling</a></li>
<li><a href="#-permissions--security">🔒 Permissions &amp; Security</a></li>
</ul>
<h2>🎯 Overview</h2>
<p>The project management system provides comprehensive CRUD operations for managing projects, their lifecycle, team assignments, and progress tracking. Projects are the central organizing unit for tasks, teams, and resources in the RANWIP platform.</p>
<h3>Base URL</h3>
<pre><code>{base_url}/projects
</code></pre>
<h3>Project Entity Structure</h3>
<pre><code class="language-json">{
  "id": "number",
  "name": "string",
  "description": "string|null",
  "status": "enum",
  "priority": "enum",
  "startDate": "date|null",
  "endDate": "date|null",
  "progress": "number",
  "budget": "number|null",
  "spent": "number",
  "tags": "array",
  "milestones": "array",
  "owner": "User",
  "team": "User[]",
  "tasks": "Task[]",
  "teams": "Team[]",
  "sprints": "Sprint[]",
  "analytics": "Analytics[]",
  "createdAt": "date",
  "updatedAt": "date"
}
</code></pre>
<h3>Project Status Values</h3>
<ul>
<li><code>active</code> - Project is currently active</li>
<li><code>completed</code> - Project has been completed</li>
<li><code>on-hold</code> - Project is temporarily paused</li>
<li><code>archived</code> - Project is archived</li>
</ul>
<h3>Project Priority Values</h3>
<ul>
<li><code>low</code> - Low priority project</li>
<li><code>medium</code> - Medium priority project (default)</li>
<li><code>high</code> - High priority project</li>
</ul>
<h2>🔗 Endpoint Summary</h2>

Endpoint | Method | Auth | Description | Permissions
-- | -- | -- | -- | --
GET /projects | GET | ✅ Yes | List all projects | All roles
POST /projects | POST | ✅ Yes | Create new project | All roles
GET /projects/:id | GET | ✅ Yes | Get project details | All roles
PATCH /projects/:id | PATCH | ✅ Yes | Update project | Owner/Admin
DELETE /projects/:id | DELETE | ✅ Yes | Delete project | Admin only
POST /projects/:id/team/:userId | POST | ✅ Yes | Add team member | Owner/Admin
DELETE /projects/:id/team/:userId | DELETE | ✅ Yes | Remove team member | Owner/Admin


<h3>Security Best Practices</h3>
<ol>
<li><strong>Authentication Required</strong>: All endpoints require valid JWT token</li>
<li><strong>Role Validation</strong>: Server validates user roles for admin operations</li>
<li><strong>Ownership Checks</strong>: Users can only modify projects they own (unless admin)</li>
<li><strong>Input Validation</strong>: All inputs are validated and sanitized</li>
<li><strong>Cascade Protection</strong>: Prevent deletion of projects with active dependencies</li>
</ol>
<hr>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>📝 Task Management</a></strong> - Project tasks</li>
<li><strong><a>👥 Team Management</a></strong> - Project teams</li>
<li><strong><a>⏰ Time Tracking</a></strong> - Project time logs</li>
<li><strong><a>📮 Postman Collection</a></strong> - API testing</li>
</ul>
<h2>🚀 Next Steps</h2>
<ol>
<li><strong><a>📝 Explore Task Management</a></strong> - Manage project tasks</li>
<li><strong><a>👥 Learn Team Management</a></strong> - Organize project teams</li>
<li><strong><a>⏰ Track Time</a></strong> - Monitor project hours</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Interactive testing</li>
</ol>
<hr>
<p><strong>📁 You're now ready to manage projects with the RANWIP API! 🚀</strong></p></body></html># 📁 Project Management Endpoints

Comprehensive documentation for all project management API endpoints in the RANWIP Project Management API.

## 📋 Table of Contents

- [[🎯 Overview](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-overview)](#-overview)
- [[🔗 Endpoint Summary](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-summary)](#-endpoint-summary)
- [[📝 Detailed Endpoints](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-detailed-endpoints)](#-detailed-endpoints)
- [[💡 Usage Examples](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-usage-examples)](#-usage-examples)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[🔒 Permissions & Security](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-permissions--security)](#-permissions--security)

## 🎯 Overview

The project management system provides comprehensive CRUD operations for managing projects, their lifecycle, team assignments, and progress tracking. Projects are the central organizing unit for tasks, teams, and resources in the RANWIP platform.

### Base URL
```
{base_url}/projects
```

### Project Entity Structure
```json
{
  "id": "number",
  "name": "string",
  "description": "string|null",
  "status": "enum",
  "priority": "enum",
  "startDate": "date|null",
  "endDate": "date|null",
  "progress": "number",
  "budget": "number|null",
  "spent": "number",
  "tags": "array",
  "milestones": "array",
  "owner": "User",
  "team": "User[]",
  "tasks": "Task[]",
  "teams": "Team[]",
  "sprints": "Sprint[]",
  "analytics": "Analytics[]",
  "createdAt": "date",
  "updatedAt": "date"
}
```

### Project Status Values
- `active` - Project is currently active
- `completed` - Project has been completed
- `on-hold` - Project is temporarily paused
- `archived` - Project is archived

### Project Priority Values
- `low` - Low priority project
- `medium` - Medium priority project (default)
- `high` - High priority project

## 🔗 Endpoint Summary

| Endpoint | Method | Auth | Description | Permissions |
|----------|--------|------|-------------|-------------|
| [[GET /projects](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-projects)](#get-projects) | GET | ✅ Yes | List all projects | All roles |
| [[POST /projects](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-projects)](#post-projects) | POST | ✅ Yes | Create new project | All roles |
| [[GET /projects/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-projectsid)](#get-projectsid) | GET | ✅ Yes | Get project details | All roles |
| [[PATCH /projects/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-projectsid)](#patch-projectsid) | PATCH | ✅ Yes | Update project | Owner/Admin |
| [[DELETE /projects/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#delete-projectsid)](#delete-projectsid) | DELETE | ✅ Yes | Delete project | Admin only |
| [[POST /projects/:id/team/:userId](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-projectsidteamuserid)](#post-projectsidteamuserid) | POST | ✅ Yes | Add team member | Owner/Admin |
| [[DELETE /projects/:id/team/:userId](https://github.com/mohsenGhalem/project-management-api/wiki/_new#delete-projectsidteamuserid)](#delete-projectsidteamuserid) | DELETE | ✅ Yes | Remove team member | Owner/Admin |

---

## 📝 Detailed Endpoints

### GET /projects

Retrieve a list of all projects with optional filtering and pagination.

#### Request

**URL**: `GET /projects`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Query Parameters**:

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `page` | number | ❌ No | Page number (1-based) | `?page=2` |
| `limit` | number | ❌ No | Items per page (max 100) | `?limit=25` |
| `status` | string | ❌ No | Filter by status | `?status=active` |
| `priority` | string | ❌ No | Filter by priority | `?priority=high` |
| `owner` | string | ❌ No | Filter by owner ID | `?owner=user-id` |
| `search` | string | ❌ No | Search by name/description | `?search=ecommerce` |
| `tags` | string | ❌ No | Filter by tags (comma-separated) | `?tags=react,nodejs` |
| `startDate` | string | ❌ No | Filter by start date (after) | `?startDate=2025-01-01` |
| `endDate` | string | ❌ No | Filter by end date (before) | `?endDate=2025-12-31` |
| `sort` | string | ❌ No | Sort field | `?sort=createdAt` |
| `order` | string | ❌ No | Sort order (asc/desc) | `?order=desc` |

#### Example Requests

```bash
# Get all projects
curl -X GET http://localhost:3000/projects \
  -H "Authorization: Bearer <token>"

# Get active projects
curl -X GET "http://localhost:3000/projects?status=active" \
  -H "Authorization: Bearer <token>"

# Search projects with pagination
curl -X GET "http://localhost:3000/projects?search=ecommerce&page=1&limit=10" \
  -H "Authorization: Bearer <token>"

# Get high priority projects owned by specific user
curl -X GET "http://localhost:3000/projects?priority=high&owner=user-id" \
  -H "Authorization: Bearer <token>"

# Get projects by tags
curl -X GET "http://localhost:3000/projects?tags=react,nodejs" \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "data": [
    {
      "id": 1,
      "name": "E-commerce Platform",
      "description": "Modern e-commerce platform with React and Node.js",
      "status": "active",
      "priority": "high",
      "startDate": "2025-01-15",
      "endDate": "2025-06-15",
      "progress": 35,
      "budget": 100000,
      "spent": 25000,
      "tags": ["react", "nodejs", "mongodb", "stripe"],
      "milestones": [
        {
          "id": 1,
          "name": "MVP Release",
          "date": "2025-03-15",
          "completed": false,
          "description": "Minimum viable product release"
        },
        {
          "id": 2,
          "name": "Beta Testing",
          "date": "2025-04-30",
          "completed": false,
          "description": "User acceptance testing phase"
        }
      ],
      "owner": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe",
        "email": "john.doe@example.com",
        "role": "project_manager"
      },
      "team": [
        {
          "id": "660f9500-f30c-52e5-b827-557766551111",
          "name": "Jane Smith",
          "role": "developer"
        },
        {
          "id": "770a0600-g40d-63f6-c938-668877662222",
          "name": "Mike Johnson",
          "role": "designer"
        }
      ],
      "tasks": [
        {
          "id": 1,
          "title": "Setup project structure",
          "status": "completed",
          "priority": "high"
        },
        {
          "id": 2,
          "title": "Implement user authentication",
          "status": "in-progress",
          "priority": "high"
        }
      ],
      "createdAt": "2025-01-15T08:00:00.000Z",
      "updatedAt": "2025-01-15T10:00:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 15,
    "pages": 2,
    "hasNext": true,
    "hasPrev": false
  }
}
```

---

### POST /projects

Create a new project.

#### Request

**URL**: `POST /projects`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Body Parameters**:

| Parameter | Type | Required | Description | Constraints |
|-----------|------|----------|-------------|-------------|
| `name` | string | ✅ Yes | Project name | Max 255 characters |
| `description` | string | ❌ No | Project description | Max 2000 characters |
| `status` | string | ❌ No | Project status | Default: `active` |
| `priority` | string | ❌ No | Project priority | Default: `medium` |
| `startDate` | string | ❌ No | Project start date | ISO date format |
| `endDate` | string | ❌ No | Project end date | ISO date format |
| `progress` | number | ❌ No | Progress percentage | 0-100, default: 0 |
| `budget` | number | ❌ No | Total budget | Positive number |
| `spent` | number | ❌ No | Amount spent | Default: 0 |
| `tags` | array | ❌ No | Project tags | Array of strings |
| `ownerId` | string | ✅ Yes | Project owner user ID | Valid user UUID |
| `teamIds` | array | ❌ No | Team member user IDs | Array of valid user UUIDs |
| `milestones` | array | ❌ No | Project milestones | Array of milestone objects |

**Milestone Object Structure**:
```json
{
  "id": "number",
  "name": "string",
  "date": "string (ISO date)",
  "completed": "boolean",
  "description": "string"
}
```

#### Example Request

```bash
curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mobile Banking App",
    "description": "Secure mobile banking application with biometric authentication",
    "status": "active",
    "priority": "high",
    "startDate": "2025-02-01",
    "endDate": "2025-08-31",
    "budget": 150000,
    "tags": ["mobile", "react-native", "security", "banking"],
    "ownerId": "550e8400-e29b-41d4-a716-446655440000",
    "teamIds": ["660f9500-f30c-52e5-b827-557766551111", "770a0600-g40d-63f6-c938-668877662222"],
    "milestones": [
      {
        "id": 1,
        "name": "Architecture Design",
        "date": "2025-02-28",
        "completed": false,
        "description": "Complete system architecture and database design"
      },
      {
        "id": 2,
        "name": "MVP Development",
        "date": "2025-04-30",
        "completed": false,
        "description": "Core features implementation"
      },
      {
        "id": 3,
        "name": "Security Audit",
        "date": "2025-06-15",
        "completed": false,
        "description": "Comprehensive security testing"
      }
    ]
  }'
```

#### Response

**Success (201 Created)**:
```json
{
  "id": 2,
  "name": "Mobile Banking App",
  "description": "Secure mobile banking application with biometric authentication",
  "status": "active",
  "priority": "high",
  "startDate": "2025-02-01",
  "endDate": "2025-08-31",
  "progress": 0,
  "budget": 150000,
  "spent": 0,
  "tags": ["mobile", "react-native", "security", "banking"],
  "milestones": [
    {
      "id": 1,
      "name": "Architecture Design",
      "date": "2025-02-28",
      "completed": false,
      "description": "Complete system architecture and database design"
    },
    {
      "id": 2,
      "name": "MVP Development",
      "date": "2025-04-30",
      "completed": false,
      "description": "Core features implementation"
    },
    {
      "id": 3,
      "name": "Security Audit",
      "date": "2025-06-15",
      "completed": false,
      "description": "Comprehensive security testing"
    }
  ],
  "owner": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "project_manager"
  },
  "team": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "role": "developer"
    },
    {
      "id": "770a0600-g40d-63f6-c938-668877662222",
      "name": "Mike Johnson",
      "role": "designer"
    }
  ],
  "tasks": [],
  "teams": [],
  "sprints": [],
  "analytics": [],
  "createdAt": "2025-01-15T12:00:00.000Z",
  "updatedAt": "2025-01-15T12:00:00.000Z"
}
```

**Error (400 Bad Request)**:
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "ownerId",
      "message": "Owner ID is required"
    }
  ]
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "Owner with ID 550e8400-e29b-41d4-a716-446655440000 not found",
  "error": "Not Found"
}
```

---

### GET /projects/:id

Get detailed information about a specific project.

#### Request

**URL**: `GET /projects/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Project ID |

#### Example Request

```bash
curl -X GET http://localhost:3000/projects/1 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "E-commerce Platform",
  "description": "Modern e-commerce platform with React and Node.js",
  "status": "active",
  "priority": "high",
  "startDate": "2025-01-15",
  "endDate": "2025-06-15",
  "progress": 35,
  "budget": 100000,
  "spent": 25000,
  "tags": ["react", "nodejs", "mongodb", "stripe"],
  "milestones": [
    {
      "id": 1,
      "name": "MVP Release",
      "date": "2025-03-15",
      "completed": false,
      "description": "Minimum viable product release"
    }
  ],
  "owner": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "project_manager"
  },
  "team": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "email": "jane.smith@example.com",
      "role": "developer",
      "department": "Engineering"
    }
  ],
  "tasks": [
    {
      "id": 1,
      "title": "Setup project structure",
      "description": "Initialize the project with proper folder structure",
      "status": "completed",
      "priority": "high",
      "assignee": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith"
      },
      "reporter": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe"
      },
      "estimatedHours": 8,
      "loggedHours": 6,
      "dueDate": "2025-01-20",
      "createdAt": "2025-01-15T08:00:00.000Z"
    }
  ],
  "teams": [
    {
      "id": 1,
      "name": "Frontend Team",
      "department": "Engineering",
      "memberCount": 3
    }
  ],
  "sprints": [
    {
      "id": 1,
      "name": "Sprint 1 - Foundation",
      "status": "active",
      "startDate": "2025-01-15",
      "endDate": "2025-01-29",
      "capacity": 80,
      "committed": 65,
      "completed": 25
    }
  ],
  "analytics": [
    {
      "id": 1,
      "date": "2025-01-15",
      "tasksCreated": 5,
      "tasksCompleted": 2,
      "hoursLogged": 24,
      "teamProductivity": 85
    }
  ],
  "createdAt": "2025-01-15T08:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "Project with ID 1 not found",
  "error": "Not Found"
}
```

---

### PATCH /projects/:id

Update a specific project's information.

#### Request

**URL**: `PATCH /projects/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Required Permissions**: Project owner, PROJECT_MANAGER, or TEAM_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Project ID |

**Body Parameters**: Any updatable project fields (same as POST /projects)

#### Example Request

```bash
curl -X PATCH http://localhost:3000/projects/1 \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "E-commerce Platform v2",
    "description": "Enhanced e-commerce platform with advanced features",
    "progress": 50,
    "spent": 35000,
    "status": "active",
    "tags": ["react", "nodejs", "mongodb", "stripe", "ai"],
    "milestones": [
      {
        "id": 1,
        "name": "MVP Release",
        "date": "2025-03-15",
        "completed": true,
        "description": "Minimum viable product release - COMPLETED"
      },
      {
        "id": 2,
        "name": "AI Integration",
        "date": "2025-04-15",
        "completed": false,
        "description": "Add AI-powered recommendation engine"
      }
    ]
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "E-commerce Platform v2",
  "description": "Enhanced e-commerce platform with advanced features",
  "status": "active",
  "priority": "high",
  "startDate": "2025-01-15",
  "endDate": "2025-06-15",
  "progress": 50,
  "budget": 100000,
  "spent": 35000,
  "tags": ["react", "nodejs", "mongodb", "stripe", "ai"],
  "milestones": [
    {
      "id": 1,
      "name": "MVP Release",
      "date": "2025-03-15",
      "completed": true,
      "description": "Minimum viable product release - COMPLETED"
    },
    {
      "id": 2,
      "name": "AI Integration",
      "date": "2025-04-15",
      "completed": false,
      "description": "Add AI-powered recommendation engine"
    }
  ],
  "updatedAt": "2025-01-15T14:30:00.000Z"
}
```

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to update this project",
  "error": "Forbidden"
}
```

---

### DELETE /projects/:id

Delete a project (Admin only).

#### Request

**URL**: `DELETE /projects/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: PROJECT_MANAGER only

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Project ID |

#### Example Request

```bash
curl -X DELETE http://localhost:3000/projects/1 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (204 No Content)**:
No response body

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to delete projects",
  "error": "Forbidden"
}
```

**Error (409 Conflict)**:
```json
{
  "statusCode": 409,
  "message": "Cannot delete project with active tasks",
  "error": "Conflict"
}
```

---

### POST /projects/:id/team/:userId

Add a team member to a project.

#### Request

**URL**: `POST /projects/{id}/team/{userId}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: Project owner, PROJECT_MANAGER, or TEAM_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Project ID |
| `userId` | string | ✅ Yes | User UUID to add |

#### Example Request

```bash
curl -X POST http://localhost:3000/projects/1/team/880b1700-h50e-74g7-d049-779988773333 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "E-commerce Platform",
  "team": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "role": "developer"
    },
    {
      "id": "880b1700-h50e-74g7-d049-779988773333",
      "name": "Sarah Wilson",
      "role": "qa_tester"
    }
  ],
  "updatedAt": "2025-01-15T15:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "User with ID 880b1700-h50e-74g7-d049-779988773333 not found",
  "error": "Not Found"
}
```

**Error (409 Conflict)**:
```json
{
  "statusCode": 409,
  "message": "User is already a team member of this project",
  "error": "Conflict"
}
```

---

### DELETE /projects/:id/team/:userId

Remove a team member from a project.

#### Request

**URL**: `DELETE /projects/{id}/team/{userId}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: Project owner, PROJECT_MANAGER, or TEAM_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Project ID |
| `userId` | string | ✅ Yes | User UUID to remove |

#### Example Request

```bash
curl -X DELETE http://localhost:3000/projects/1/team/880b1700-h50e-74g7-d049-779988773333 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "E-commerce Platform",
  "team": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "role": "developer"
    }
  ],
  "updatedAt": "2025-01-15T15:30:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "User is not a team member of this project",
  "error": "Not Found"
}
```

---

## 💡 Usage Examples

### JavaScript/Frontend Integration

#### Project Service Class

```javascript
class ProjectService {
  constructor(baseUrl = 'http://localhost:3000', token = null) {
    this.baseUrl = `${baseUrl}/projects`;
    this.token = token;
  }

  setToken(token) {
    this.token = token;
  }

  getHeaders() {
    return {
      'Authorization': `Bearer ${this.token}`,
      'Content-Type': 'application/json'
    };
  }

  async getAllProjects(params = {}) {
    const queryString = new URLSearchParams(params).toString();
    const url = queryString ? `${this.baseUrl}?${queryString}` : this.baseUrl;
    
    const response = await fetch(url, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      throw new Error(`Failed to fetch projects: ${response.statusText}`);
    }

    return await response.json();
  }

  async getProjectById(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      if (response.status === 404) {
        throw new Error('Project not found');
      }
      throw new Error(`Failed to fetch project: ${response.statusText}`);
    }

    return await response.json();
  }

  async createProject(projectData) {
    const response = await fetch(this.baseUrl, {
      method: 'POST',
      headers: this.getHeaders(),
      body: JSON.stringify(projectData)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to create project');
    }

    return await response.json();
  }

  async updateProject(id, updates) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify(updates)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update project');
    }

    return await response.json();
  }

  async deleteProject(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'DELETE',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to delete project');
    }

    return true;
  }

  async addTeamMember(projectId, userId) {
    const response = await fetch(`${this.baseUrl}/${projectId}/team/${userId}`, {
      method: 'POST',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to add team member');
    }

    return await response.json();
  }

  async removeTeamMember(projectId, userId) {
    const response = await fetch(`${this.baseUrl}/${projectId}/team/${userId}`, {
      method: 'DELETE',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to remove team member');
    }

    return await response.json();
  }

  // Convenience methods
  async getActiveProjects() {
    return this.getAllProjects({ status: 'active' });
  }

  async getProjectsByOwner(ownerId) {
    return this.getAllProjects({ owner: ownerId });
  }

  async getHighPriorityProjects() {
    return this.getAllProjects({ priority: 'high' });
  }

  async searchProjects(query) {
    return this.getAllProjects({ search: query });
  }

  async getProjectsByTags(tags) {
    return this.getAllProjects({ tags: tags.join(',') });
  }

  async updateProjectProgress(id, progress) {
    return this.updateProject(id, { progress });
  }

  async updateProjectStatus(id, status) {
    return this.updateProject(id, { status });
  }

  async addProjectMilestone(id, milestone) {
    const project = await this.getProjectById(id);
    const milestones = [...(project.milestones || []), milestone];
    return this.updateProject(id, { milestones });
  }

  async completeProjectMilestone(id, milestoneId) {
    const project = await this.getProjectById(id);
    const milestones = project.milestones.map(m => 
      m.id === milestoneId ? { ...m, completed: true } : m
    );
    return this.updateProject(id, { milestones });
  }
}

// Usage Examples
const projectService = new ProjectService('http://localhost:3000', 'your-jwt-token');

// Get all active projects
const activeProjects = await projectService.getActiveProjects();

// Create new project
const newProject = await projectService.createProject({
  name: 'AI Dashboard',
  description: 'Machine learning analytics dashboard',
  priority: 'high',
  ownerId: 'user-id',
  tags: ['ai', 'dashboard', 'analytics'],
  budget: 80000,
  startDate: '2025-02-01',
  endDate: '2025-07-31'
});

// Update project progress
await projectService.updateProjectProgress(1, 75);

// Add team member
await projectService.addTeamMember(1, 'new-user-id');

// Search projects
const searchResults = await projectService.searchProjects('ecommerce');
```

#### React Hook for Project Management

```javascript
import { useState, useEffect } from 'react';

export const useProjects = (token) => {
  const [projects, setProjects] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const projectService = new ProjectService('http://localhost:3000', token);

  const fetchProjects = async (params = {}) => {
    try {
      setLoading(true);
      const response = await projectService.getAllProjects(params);
      setProjects(response.data || response);
      setError(null);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  const createProject = async (projectData) => {
    try {
      const newProject = await projectService.createProject(projectData);
      setProjects(prev => [...prev, newProject]);
      return newProject;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateProject = async (id, updates) => {
    try {
      const updatedProject = await projectService.updateProject(id, updates);
      setProjects(prev => prev.map(project => 
        project.id === id ? { ...project, ...updatedProject } : project
      ));
      return updatedProject;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const deleteProject = async (id) => {
    try {
      await projectService.deleteProject(id);
      setProjects(prev => prev.filter(project => project.id !== id));
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  useEffect(() => {
    if (token) {
      fetchProjects();
    }
  }, [token]);

  return {
    projects,
    loading,
    error,
    fetchProjects,
    createProject,
    updateProject,
    deleteProject,
    refetch: fetchProjects
  };
};

// Usage in React component
function ProjectDashboard() {
  const { token } = useAuth();
  const { projects, loading, error, createProject, updateProject } = useProjects(token);
  const [filter, setFilter] = useState('active');

  const filteredProjects = projects.filter(p => p.status === filter);

  if (loading) return <div>Loading projects...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <h2>Project Dashboard</h2>
      
      <div>
        <button onClick={() => setFilter('active')}>Active</button>
        <button onClick={() => setFilter('completed')}>Completed</button>
        <button onClick={() => setFilter('on-hold')}>On Hold</button>
      </div>

      {filteredProjects.map(project => (
        <div key={project.id} className="project-card">
          <h3>{project.name}</h3>
          <p>{project.description}</p>
          <div>Status: {project.status}</div>
          <div>Progress: {project.progress}%</div>
          <div>Budget: ${project.budget?.toLocaleString()}</div>
          <div>Spent: ${project.spent?.toLocaleString()}</div>
          
          <button onClick={() => updateProject(project.id, { 
            progress: Math.min(project.progress + 10, 100) 
          })}>
            Update Progress
          </button>
        </div>
      ))}
    </div>
  );
}
```

## ⚠️ Error Handling

### Common Error Scenarios

#### Validation Errors (400)
```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "progress",
      "message": "Progress must be between 0 and 100"
    }
  ]
}
```

#### Permission Errors (403)
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to update this project",
  "error": "Forbidden"
}
```

#### Project Not Found (404)
```json
{
  "statusCode": 404,
  "message": "Project with ID 999 not found",
  "error": "Not Found"
}
```

#### Conflict Errors (409)
```json
{
  "statusCode": 409,
  "message": "Cannot delete project with active tasks",
  "error": "Conflict"
}
```

## 🔒 Permissions & Security

### Role-Based Access Control

| Action | PROJECT_MANAGER | TEAM_LEAD | PROJECT_OWNER | TEAM_MEMBER |
|--------|----------------|-----------|---------------|-------------|
| **View projects** | All | All | All | Assigned only |
| **Create projects** | ✅ | ✅ | ✅ | ✅ |
| **Update projects** | ✅ | ✅ | Own only | ❌ |
| **Delete projects** | ✅ | ❌ | ❌ | ❌ |
| **Manage team** | ✅ | ✅ | Own only | ❌ |

### Security Best Practices

1. **Authentication Required**: All endpoints require valid JWT token
2. **Role Validation**: Server validates user roles for admin operations
3. **Ownership Checks**: Users can only modify projects they own (unless admin)
4. **Input Validation**: All inputs are validated and sanitized
5. **Cascade Protection**: Prevent deletion of projects with active dependencies

---

## 📚 Related Documentation

- **[📝 Task Management](Task-Management-Endpoints)** - Project tasks
- **[👥 Team Management](Team-Management-Endpoints)** - Project teams
- **[⏰ Time Tracking](Time-Tracking-Endpoints)** - Project time logs
- **[📮 Postman Collection](Postman-Collection)** - API testing

## 🚀 Next Steps

1. **[📝 Explore Task Management](Task-Management-Endpoints)** - Manage project tasks
2. **[👥 Learn Team Management](Team-Management-Endpoints)** - Organize project teams
3. **[⏰ Track Time](Time-Tracking-Endpoints)** - Monitor project hours
4. **[🧪 Test with Postman](Postman-Collection)** - Interactive testing

---

**📁 You're now ready to manage projects with the RANWIP API! 🚀**