<html><head></head><body><h1>📝 Task Management Endpoints</h1>
<p>Comprehensive documentation for all task management API endpoints in the RANWIP Project Management API.</p>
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
<p>The task management system provides comprehensive CRUD operations for managing tasks, their lifecycle, assignments, and progress tracking. Tasks are the fundamental work units within projects and support hierarchical structures with subtasks, dependencies, and time tracking.</p>
<h3>Base URL</h3>
<pre><code>{base_url}/tasks
</code></pre>
<h3>Task Entity Structure</h3>
<pre><code class="language-json">{
  "id": "number",
  "title": "string",
  "description": "string|null",
  "status": "enum",
  "priority": "enum",
  "assignee": "User|null",
  "reporter": "User",
  "project": "Project",
  "parentTask": "Task|null",
  "subtasks": "Task[]",
  "dueDate": "date|null",
  "estimatedHours": "number|null",
  "loggedHours": "number",
  "tags": "array",
  "dependencies": "array",
  "storyPoints": "number|null",
  "attachments": "array|null",
  "comments": "Comment[]",
  "timeEntries": "TimeEntry[]",
  "createdAt": "date",
  "updatedAt": "date"
}
</code></pre>
<h3>Task Status Values</h3>
<ul>
<li><code>todo</code> - Task is planned but not started</li>
<li><code>in-progress</code> - Task is currently being worked on</li>
<li><code>review</code> - Task is under review</li>
<li><code>done</code> - Task has been completed</li>
</ul>
<h3>Task Priority Values</h3>
<ul>
<li><code>low</code> - Low priority task</li>
<li><code>medium</code> - Medium priority task (default)</li>
<li><code>high</code> - High priority task</li>
</ul>
<h2>🔗 Endpoint Summary</h2>

Endpoint | Method | Auth | Description | Permissions
-- | -- | -- | -- | --
GET /tasks | GET | ✅ Yes | List all tasks | All roles
POST /tasks | POST | ✅ Yes | Create new task | All roles
GET /tasks/:id | GET | ✅ Yes | Get task details | All roles
PATCH /tasks/:id | PATCH | ✅ Yes | Update task | All roles
DELETE /tasks/:id | DELETE | ✅ Yes | Delete task | Reporter/Admin
PATCH /tasks/:id/logged-hours | PATCH | ✅ Yes | Update logged hours | All roles


<h3>Security Features</h3>
<ol>
<li><strong>Authentication Required</strong>: All endpoints require valid JWT token</li>
<li><strong>Role Validation</strong>: Server validates user roles for restricted operations</li>
<li><strong>Ownership Checks</strong>: Users can modify tasks they created or are assigned to</li>
<li><strong>Input Validation</strong>: All inputs are validated and sanitized</li>
<li><strong>Dependency Validation</strong>: Circular dependencies are prevented</li>
<li><strong>Cascade Protection</strong>: Prevent deletion of tasks with subtasks</li>
</ol>
<hr>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>📁 Project Management</a></strong> - Parent projects</li>
<li><strong><a>👥 Team Management</a></strong> - Task assignments</li>
<li><strong><a>⏰ Time Tracking</a></strong> - Task time logs</li>
<li><strong><a>💬 Comments System</a></strong> - Task discussions</li>
<li><strong><a>📮 Postman Collection</a></strong> - API testing</li>
</ul>
<h2>🚀 Next Steps</h2>
<ol>
<li><strong><a>👥 Explore Team Management</a></strong> - Organize teams</li>
<li><strong><a>💬 Learn Comments System</a></strong> - Task discussions</li>
<li><strong><a>⏰ Track Time</a></strong> - Monitor task hours</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Interactive testing</li>
</ol>
<hr>
<p><strong>📝 You're now ready to manage tasks with the RANWIP API! 🚀</strong></p></body></html># 📝 Task Management Endpoints

Comprehensive documentation for all task management API endpoints in the RANWIP Project Management API.

## 📋 Table of Contents

- [[🎯 Overview](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-overview)](#-overview)
- [[🔗 Endpoint Summary](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-summary)](#-endpoint-summary)
- [[📝 Detailed Endpoints](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-detailed-endpoints)](#-detailed-endpoints)
- [[💡 Usage Examples](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-usage-examples)](#-usage-examples)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[🔒 Permissions & Security](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-permissions--security)](#-permissions--security)

## 🎯 Overview

The task management system provides comprehensive CRUD operations for managing tasks, their lifecycle, assignments, and progress tracking. Tasks are the fundamental work units within projects and support hierarchical structures with subtasks, dependencies, and time tracking.

### Base URL
```
{base_url}/tasks
```

### Task Entity Structure
```json
{
  "id": "number",
  "title": "string",
  "description": "string|null",
  "status": "enum",
  "priority": "enum",
  "assignee": "User|null",
  "reporter": "User",
  "project": "Project",
  "parentTask": "Task|null",
  "subtasks": "Task[]",
  "dueDate": "date|null",
  "estimatedHours": "number|null",
  "loggedHours": "number",
  "tags": "array",
  "dependencies": "array",
  "storyPoints": "number|null",
  "attachments": "array|null",
  "comments": "Comment[]",
  "timeEntries": "TimeEntry[]",
  "createdAt": "date",
  "updatedAt": "date"
}
```

### Task Status Values
- `todo` - Task is planned but not started
- `in-progress` - Task is currently being worked on
- `review` - Task is under review
- `done` - Task has been completed

### Task Priority Values
- `low` - Low priority task
- `medium` - Medium priority task (default)
- `high` - High priority task

## 🔗 Endpoint Summary

| Endpoint | Method | Auth | Description | Permissions |
|----------|--------|------|-------------|-------------|
| [[GET /tasks](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-tasks)](#get-tasks) | GET | ✅ Yes | List all tasks | All roles |
| [[POST /tasks](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-tasks)](#post-tasks) | POST | ✅ Yes | Create new task | All roles |
| [[GET /tasks/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-tasksid)](#get-tasksid) | GET | ✅ Yes | Get task details | All roles |
| [[PATCH /tasks/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-tasksid)](#patch-tasksid) | PATCH | ✅ Yes | Update task | All roles |
| [[DELETE /tasks/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#delete-tasksid)](#delete-tasksid) | DELETE | ✅ Yes | Delete task | Reporter/Admin |
| [[PATCH /tasks/:id/logged-hours](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-tasksidlogged-hours)](#patch-tasksidlogged-hours) | PATCH | ✅ Yes | Update logged hours | All roles |

---

## 📝 Detailed Endpoints

### GET /tasks

Retrieve a list of all tasks with optional filtering and pagination.

#### Request

**URL**: `GET /tasks`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Query Parameters**:

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `page` | number | ❌ No | Page number (1-based) | `?page=2` |
| `limit` | number | ❌ No | Items per page (max 100) | `?limit=25` |
| `project` | number | ❌ No | Filter by project ID | `?project=1` |
| `assignee` | string | ❌ No | Filter by assignee ID | `?assignee=user-id` |
| `reporter` | string | ❌ No | Filter by reporter ID | `?reporter=user-id` |
| `status` | string | ❌ No | Filter by status | `?status=in-progress` |
| `priority` | string | ❌ No | Filter by priority | `?priority=high` |
| `search` | string | ❌ No | Search by title/description | `?search=authentication` |
| `tags` | string | ❌ No | Filter by tags (comma-separated) | `?tags=backend,api` |
| `dueDate` | string | ❌ No | Filter by due date | `?dueDate=2025-01-31` |
| `overdue` | boolean | ❌ No | Filter overdue tasks | `?overdue=true` |
| `parentTask` | number | ❌ No | Filter by parent task ID | `?parentTask=5` |
| `hasSubtasks` | boolean | ❌ No | Filter tasks with subtasks | `?hasSubtasks=true` |
| `sort` | string | ❌ No | Sort field | `?sort=dueDate` |
| `order` | string | ❌ No | Sort order (asc/desc) | `?order=asc` |

#### Example Requests

```bash
# Get all tasks
curl -X GET http://localhost:3000/tasks \
  -H "Authorization: Bearer <token>"

# Get tasks by project
curl -X GET "http://localhost:3000/tasks?project=1" \
  -H "Authorization: Bearer <token>"

# Get tasks assigned to specific user
curl -X GET "http://localhost:3000/tasks?assignee=user-id" \
  -H "Authorization: Bearer <token>"

# Get high priority in-progress tasks
curl -X GET "http://localhost:3000/tasks?status=in-progress&priority=high" \
  -H "Authorization: Bearer <token>"

# Search tasks with pagination
curl -X GET "http://localhost:3000/tasks?search=auth&page=1&limit=10" \
  -H "Authorization: Bearer <token>"

# Get overdue tasks
curl -X GET "http://localhost:3000/tasks?overdue=true" \
  -H "Authorization: Bearer <token>"

# Get subtasks of a parent task
curl -X GET "http://localhost:3000/tasks?parentTask=5" \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "data": [
    {
      "id": 1,
      "title": "Implement User Authentication",
      "description": "Implement JWT-based user authentication system with login, registration, and password reset functionality",
      "status": "in-progress",
      "priority": "high",
      "assignee": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith",
        "email": "jane.smith@example.com",
        "role": "developer"
      },
      "reporter": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe",
        "email": "john.doe@example.com",
        "role": "project_manager"
      },
      "project": {
        "id": 1,
        "name": "E-commerce Platform",
        "status": "active"
      },
      "parentTask": null,
      "subtasks": [
        {
          "id": 2,
          "title": "Setup JWT configuration",
          "status": "done",
          "assignee": {
            "id": "660f9500-f30c-52e5-b827-557766551111",
            "name": "Jane Smith"
          }
        },
        {
          "id": 3,
          "title": "Create login endpoint",
          "status": "in-progress",
          "assignee": {
            "id": "660f9500-f30c-52e5-b827-557766551111",
            "name": "Jane Smith"
          }
        }
      ],
      "dueDate": "2025-01-25",
      "estimatedHours": 16,
      "loggedHours": 8,
      "tags": ["authentication", "security", "backend"],
      "dependencies": [],
      "storyPoints": 8,
      "attachments": [
        {
          "id": 1,
          "name": "auth-wireframes.pdf",
          "url": "https://example.com/files/auth-wireframes.pdf",
          "type": "document",
          "size": 2048576,
          "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
          "uploadedAt": "2025-01-15T09:00:00.000Z"
        }
      ],
      "comments": [
        {
          "id": 1,
          "content": "Started working on the JWT implementation",
          "author": {
            "id": "660f9500-f30c-52e5-b827-557766551111",
            "name": "Jane Smith"
          },
          "createdAt": "2025-01-15T10:30:00.000Z"
        }
      ],
      "createdAt": "2025-01-15T08:00:00.000Z",
      "updatedAt": "2025-01-15T10:00:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 45,
    "pages": 5,
    "hasNext": true,
    "hasPrev": false
  }
}
```

---

### POST /tasks

Create a new task.

#### Request

**URL**: `POST /tasks`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Body Parameters**:

| Parameter | Type | Required | Description | Constraints |
|-----------|------|----------|-------------|-------------|
| `title` | string | ✅ Yes | Task title | Max 255 characters |
| `description` | string | ❌ No | Task description | Max 2000 characters |
| `status` | string | ❌ No | Task status | Default: `todo` |
| `priority` | string | ❌ No | Task priority | Default: `medium` |
| `assigneeId` | string | ❌ No | Assignee user ID | Valid user UUID |
| `reporterId` | string | ✅ Yes | Reporter user ID | Valid user UUID |
| `projectId` | number | ✅ Yes | Project ID | Valid project ID |
| `parentTaskId` | number | ❌ No | Parent task ID for subtasks | Valid task ID |
| `dueDate` | string | ❌ No | Task due date | ISO date format |
| `estimatedHours` | number | ❌ No | Estimated work hours | 1-200 |
| `tags` | array | ❌ No | Task tags | Array of strings |
| `dependencies` | array | ❌ No | Dependent task IDs | Array of task IDs |
| `storyPoints` | number | ❌ No | Story points | Positive integer |
| `attachments` | array | ❌ No | File attachments | Array of attachment objects |

**Attachment Object Structure**:
```json
{
  "id": "number",
  "name": "string",
  "url": "string",
  "type": "string",
  "size": "number",
  "uploadedBy": "string",
  "uploadedAt": "date"
}
```

#### Example Request

```bash
curl -X POST http://localhost:3000/tasks \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Design User Dashboard",
    "description": "Create wireframes and mockups for the user dashboard interface including navigation, widgets, and responsive layout",
    "status": "todo",
    "priority": "high",
    "assigneeId": "770a0600-g40d-63f6-c938-668877662222",
    "reporterId": "550e8400-e29b-41d4-a716-446655440000",
    "projectId": 1,
    "dueDate": "2025-01-30",
    "estimatedHours": 12,
    "tags": ["design", "ui", "dashboard", "wireframes"],
    "storyPoints": 5,
    "attachments": [
      {
        "id": 1,
        "name": "dashboard-requirements.docx",
        "url": "https://example.com/files/dashboard-requirements.docx",
        "type": "document",
        "size": 1048576,
        "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
        "uploadedAt": "2025-01-15T08:30:00.000Z"
      }
    ]
  }'
```

#### Response

**Success (201 Created)**:
```json
{
  "id": 4,
  "title": "Design User Dashboard",
  "description": "Create wireframes and mockups for the user dashboard interface including navigation, widgets, and responsive layout",
  "status": "todo",
  "priority": "high",
  "assignee": {
    "id": "770a0600-g40d-63f6-c938-668877662222",
    "name": "Mike Johnson",
    "email": "mike.johnson@example.com",
    "role": "designer"
  },
  "reporter": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "project_manager"
  },
  "project": {
    "id": 1,
    "name": "E-commerce Platform",
    "status": "active"
  },
  "parentTask": null,
  "subtasks": [],
  "dueDate": "2025-01-30",
  "estimatedHours": 12,
  "loggedHours": 0,
  "tags": ["design", "ui", "dashboard", "wireframes"],
  "dependencies": [],
  "storyPoints": 5,
  "attachments": [
    {
      "id": 1,
      "name": "dashboard-requirements.docx",
      "url": "https://example.com/files/dashboard-requirements.docx",
      "type": "document",
      "size": 1048576,
      "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
      "uploadedAt": "2025-01-15T08:30:00.000Z"
    }
  ],
  "comments": [],
  "timeEntries": [],
  "createdAt": "2025-01-15T14:00:00.000Z",
  "updatedAt": "2025-01-15T14:00:00.000Z"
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
      "field": "title",
      "message": "Title is required"
    },
    {
      "field": "projectId",
      "message": "Project ID is required"
    },
    {
      "field": "estimatedHours",
      "message": "Estimated hours must be between 1 and 200"
    }
  ]
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "Project with ID 999 not found",
  "error": "Not Found"
}
```

---

### GET /tasks/:id

Get detailed information about a specific task.

#### Request

**URL**: `GET /tasks/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Task ID |

#### Example Request

```bash
curl -X GET http://localhost:3000/tasks/1 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "title": "Implement User Authentication",
  "description": "Implement JWT-based user authentication system with login, registration, and password reset functionality",
  "status": "in-progress",
  "priority": "high",
  "assignee": {
    "id": "660f9500-f30c-52e5-b827-557766551111",
    "name": "Jane Smith",
    "email": "jane.smith@example.com",
    "role": "developer",
    "department": "Engineering"
  },
  "reporter": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "project_manager"
  },
  "project": {
    "id": 1,
    "name": "E-commerce Platform",
    "description": "Modern e-commerce platform with React and Node.js",
    "status": "active",
    "owner": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "John Doe"
    }
  },
  "parentTask": null,
  "subtasks": [
    {
      "id": 2,
      "title": "Setup JWT configuration",
      "description": "Configure JWT secret and expiration settings",
      "status": "done",
      "priority": "medium",
      "assignee": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith"
      },
      "estimatedHours": 2,
      "loggedHours": 1.5,
      "createdAt": "2025-01-15T09:00:00.000Z"
    },
    {
      "id": 3,
      "title": "Create login endpoint",
      "description": "Implement POST /auth/login endpoint with validation",
      "status": "in-progress",
      "priority": "high",
      "assignee": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith"
      },
      "estimatedHours": 6,
      "loggedHours": 3,
      "createdAt": "2025-01-15T09:30:00.000Z"
    }
  ],
  "dueDate": "2025-01-25",
  "estimatedHours": 16,
  "loggedHours": 8,
  "tags": ["authentication", "security", "backend"],
  "dependencies": [5], // Task IDs that must be completed first
  "storyPoints": 8,
  "attachments": [
    {
      "id": 1,
      "name": "auth-wireframes.pdf",
      "url": "https://example.com/files/auth-wireframes.pdf",
      "type": "document",
      "size": 2048576,
      "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
      "uploadedAt": "2025-01-15T09:00:00.000Z"
    }
  ],
  "comments": [
    {
      "id": 1,
      "content": "Started working on the JWT implementation. The initial setup is complete.",
      "author": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith",
        "avatar": "https://example.com/avatars/jane.jpg"
      },
      "mentions": [],
      "reactions": {
        "👍": ["550e8400-e29b-41d4-a716-446655440000"]
      },
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z"
    },
    {
      "id": 2,
      "content": "Great progress! Let me know if you need any help with the token validation logic.",
      "author": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe",
        "avatar": "https://example.com/avatars/john.jpg"
      },
      "mentions": ["Jane Smith"],
      "reactions": {},
      "createdAt": "2025-01-15T11:00:00.000Z",
      "updatedAt": "2025-01-15T11:00:00.000Z"
    }
  ],
  "timeEntries": [
    {
      "id": 1,
      "user": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith"
      },
      "hours": 4,
      "date": "2025-01-15",
      "startTime": "09:00",
      "endTime": "13:00",
      "description": "JWT configuration and initial implementation",
      "billable": true,
      "createdAt": "2025-01-15T13:00:00.000Z"
    },
    {
      "id": 2,
      "user": {
        "id": "660f9500-f30c-52e5-b827-557766551111",
        "name": "Jane Smith"
      },
      "hours": 4,
      "date": "2025-01-16",
      "startTime": "10:00",
      "endTime": "14:00",
      "description": "Login endpoint development and testing",
      "billable": true,
      "createdAt": "2025-01-16T14:00:00.000Z"
    }
  ],
  "createdAt": "2025-01-15T08:00:00.000Z",
  "updatedAt": "2025-01-16T14:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "Task with ID 999 not found",
  "error": "Not Found"
}
```

---

### PATCH /tasks/:id

Update a specific task's information.

#### Request

**URL**: `PATCH /tasks/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Task ID |

**Body Parameters**: Any updatable task fields (same as POST /tasks)

#### Example Request

```bash
curl -X PATCH http://localhost:3000/tasks/1 \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "review",
    "description": "Implement JWT-based user authentication system with login, registration, password reset, and email verification functionality",
    "progress": 85,
    "tags": ["authentication", "security", "backend", "jwt", "email"],
    "attachments": [
      {
        "id": 1,
        "name": "auth-wireframes.pdf",
        "url": "https://example.com/files/auth-wireframes.pdf",
        "type": "document",
        "size": 2048576,
        "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
        "uploadedAt": "2025-01-15T09:00:00.000Z"
      },
      {
        "id": 2,
        "name": "auth-test-results.pdf",
        "url": "https://example.com/files/auth-test-results.pdf",
        "type": "document",
        "size": 1024000,
        "uploadedBy": "660f9500-f30c-52e5-b827-557766551111",
        "uploadedAt": "2025-01-16T15:00:00.000Z"
      }
    ]
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "title": "Implement User Authentication",
  "description": "Implement JWT-based user authentication system with login, registration, password reset, and email verification functionality",
  "status": "review",
  "priority": "high",
  "assignee": {
    "id": "660f9500-f30c-52e5-b827-557766551111",
    "name": "Jane Smith",
    "role": "developer"
  },
  "reporter": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "role": "project_manager"
  },
  "project": {
    "id": 1,
    "name": "E-commerce Platform"
  },
  "dueDate": "2025-01-25",
  "estimatedHours": 16,
  "loggedHours": 8,
  "tags": ["authentication", "security", "backend", "jwt", "email"],
  "dependencies": [5],
  "storyPoints": 8,
  "attachments": [
    {
      "id": 1,
      "name": "auth-wireframes.pdf",
      "url": "https://example.com/files/auth-wireframes.pdf",
      "type": "document",
      "size": 2048576,
      "uploadedBy": "550e8400-e29b-41d4-a716-446655440000",
      "uploadedAt": "2025-01-15T09:00:00.000Z"
    },
    {
      "id": 2,
      "name": "auth-test-results.pdf",
      "url": "https://example.com/files/auth-test-results.pdf",
      "type": "document",
      "size": 1024000,
      "uploadedBy": "660f9500-f30c-52e5-b827-557766551111",
      "uploadedAt": "2025-01-16T15:00:00.000Z"
    }
  ],
  "updatedAt": "2025-01-16T15:30:00.000Z"
}
```

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "You don't have permission to update this task",
  "error": "Forbidden"
}
```

---

### DELETE /tasks/:id

Delete a task (Reporter or Admin only).

#### Request

**URL**: `DELETE /tasks/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: Task reporter, PROJECT_MANAGER, or TEAM_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Task ID |

#### Example Request

```bash
curl -X DELETE http://localhost:3000/tasks/4 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (204 No Content)**:
No response body

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "You don't have permission to delete this task",
  "error": "Forbidden"
}
```

**Error (409 Conflict)**:
```json
{
  "statusCode": 409,
  "message": "Cannot delete task with subtasks. Delete subtasks first.",
  "error": "Conflict"
}
```

---

### PATCH /tasks/:id/logged-hours

Update the logged hours for a specific task.

#### Request

**URL**: `PATCH /tasks/{id}/logged-hours`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Task ID |

**Body Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hours` | number | ✅ Yes | Hours to add to logged time |

#### Example Request

```bash
curl -X PATCH http://localhost:3000/tasks/1/logged-hours \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "hours": 3
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "title": "Implement User Authentication",
  "status": "in-progress",
  "estimatedHours": 16,
  "loggedHours": 11, // Previous 8 + added 3
  "assignee": {
    "id": "660f9500-f30c-52e5-b827-557766551111",
    "name": "Jane Smith"
  },
  "updatedAt": "2025-01-16T16:00:00.000Z"
}
```

---

## 💡 Usage Examples

### JavaScript/Frontend Integration

#### Task Service Class

```javascript
class TaskService {
  constructor(baseUrl = 'http://localhost:3000', token = null) {
    this.baseUrl = `${baseUrl}/tasks`;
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

  async getAllTasks(params = {}) {
    const queryString = new URLSearchParams(params).toString();
    const url = queryString ? `${this.baseUrl}?${queryString}` : this.baseUrl;
    
    const response = await fetch(url, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      throw new Error(`Failed to fetch tasks: ${response.statusText}`);
    }

    return await response.json();
  }

  async getTaskById(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      if (response.status === 404) {
        throw new Error('Task not found');
      }
      throw new Error(`Failed to fetch task: ${response.statusText}`);
    }

    return await response.json();
  }

  async createTask(taskData) {
    const response = await fetch(this.baseUrl, {
      method: 'POST',
      headers: this.getHeaders(),
      body: JSON.stringify(taskData)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to create task');
    }

    return await response.json();
  }

  async updateTask(id, updates) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify(updates)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update task');
    }

    return await response.json();
  }

  async deleteTask(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'DELETE',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to delete task');
    }

    return true;
  }

  async updateLoggedHours(id, hours) {
    const response = await fetch(`${this.baseUrl}/${id}/logged-hours`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify({ hours })
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update logged hours');
    }

    return await response.json();
  }

  // Convenience methods
  async getTasksByProject(projectId) {
    return this.getAllTasks({ project: projectId });
  }

  async getTasksByAssignee(assigneeId) {
    return this.getAllTasks({ assignee: assigneeId });
  }

  async getTasksByStatus(status) {
    return this.getAllTasks({ status });
  }

  async getHighPriorityTasks() {
    return this.getAllTasks({ priority: 'high' });
  }

  async getOverdueTasks() {
    return this.getAllTasks({ overdue: true });
  }

  async searchTasks(query) {
    return this.getAllTasks({ search: query });
  }

  async getSubtasks(parentTaskId) {
    return this.getAllTasks({ parentTask: parentTaskId });
  }

  async updateTaskStatus(id, status) {
    return this.updateTask(id, { status });
  }

  async assignTask(id, assigneeId) {
    return this.updateTask(id, { assigneeId });
  }

  async updateTaskPriority(id, priority) {
    return this.updateTask(id, { priority });
  }

  async addTaskTag(id, tag) {
    const task = await this.getTaskById(id);
    const tags = [...(task.tags || []), tag];
    return this.updateTask(id, { tags });
  }

  async removeTaskTag(id, tagToRemove) {
    const task = await this.getTaskById(id);
    const tags = (task.tags || []).filter(tag => tag !== tagToRemove);
    return this.updateTask(id, { tags });
  }

  async setTaskDueDate(id, dueDate) {
    return this.updateTask(id, { dueDate });
  }

  async createSubtask(parentTaskId, subtaskData) {
    return this.createTask({
      ...subtaskData,
      parentTaskId
    });
  }

  // Bulk operations
  async bulkUpdateTasks(taskIds, updates) {
    const promises = taskIds.map(id => this.updateTask(id, updates));
    return Promise.all(promises);
  }

  async bulkDeleteTasks(taskIds) {
    const promises = taskIds.map(id => this.deleteTask(id));
    return Promise.all(promises);
  }

  // Analytics helpers
  async getTaskStatistics(projectId = null) {
    const params = projectId ? { project: projectId } : {};
    const tasks = await this.getAllTasks(params);
    
    const stats = {
      total: tasks.data?.length || 0,
      byStatus: {},
      byPriority: {},
      overdue: 0,
      completed: 0,
      totalEstimated: 0,
      totalLogged: 0
    };

    (tasks.data || []).forEach(task => {
      // Status statistics
      stats.byStatus[task.status] = (stats.byStatus[task.status] || 0) + 1;
      
      // Priority statistics
      stats.byPriority[task.priority] = (stats.byPriority[task.priority] || 0) + 1;
      
      // Overdue tasks
      if (task.dueDate && new Date(task.dueDate) < new Date() && task.status !== 'done') {
        stats.overdue++;
      }
      
      // Completed tasks
      if (task.status === 'done') {
        stats.completed++;
      }
      
      // Hours
      stats.totalEstimated += task.estimatedHours || 0;
      stats.totalLogged += task.loggedHours || 0;
    });

    return stats;
  }
}

// Usage Examples
const taskService = new TaskService('http://localhost:3000', 'your-jwt-token');

// Get all tasks for a project
const projectTasks = await taskService.getTasksByProject(1);

// Create a new task
const newTask = await taskService.createTask({
  title: 'Setup CI/CD Pipeline',
  description: 'Configure GitHub Actions for automated testing and deployment',
  priority: 'high',
  projectId: 1,
  reporterId: 'current-user-id',
  assigneeId: 'developer-user-id',
  estimatedHours: 8,
  tags: ['devops', 'automation', 'ci-cd'],
  dueDate: '2025-01-31'
});

// Update task status
await taskService.updateTaskStatus(1, 'in-progress');

// Log time to task
await taskService.updateLoggedHours(1, 4);

// Get overdue tasks
const overdueTasks = await taskService.getOverdueTasks();

// Get task statistics
const stats = await taskService.getTaskStatistics(1);
console.log('Project tasks:', stats);
```

#### React Hook for Task Management

```javascript
import { useState, useEffect } from 'react';

export const useTasks = (token, projectId = null) => {
  const [tasks, setTasks] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const taskService = new TaskService('http://localhost:3000', token);

  const fetchTasks = async (params = {}) => {
    try {
      setLoading(true);
      const finalParams = projectId ? { ...params, project: projectId } : params;
      const response = await taskService.getAllTasks(finalParams);
      setTasks(response.data || response);
      setError(null);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  const createTask = async (taskData) => {
    try {
      const newTask = await taskService.createTask(taskData);
      setTasks(prev => [...prev, newTask]);
      return newTask;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateTask = async (id, updates) => {
    try {
      const updatedTask = await taskService.updateTask(id, updates);
      setTasks(prev => prev.map(task => 
        task.id === id ? { ...task, ...updatedTask } : task
      ));
      return updatedTask;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const deleteTask = async (id) => {
    try {
      await taskService.deleteTask(id);
      setTasks(prev => prev.filter(task => task.id !== id));
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateTaskStatus = async (id, status) => {
    return updateTask(id, { status });
  };

  const logTime = async (id, hours) => {
    try {
      const updatedTask = await taskService.updateLoggedHours(id, hours);
      setTasks(prev => prev.map(task => 
        task.id === id ? { ...task, ...updatedTask } : task
      ));
      return updatedTask;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  useEffect(() => {
    if (token) {
      fetchTasks();
    }
  }, [token, projectId]);

  return {
    tasks,
    loading,
    error,
    fetchTasks,
    createTask,
    updateTask,
    deleteTask,
    updateTaskStatus,
    logTime,
    refetch: fetchTasks
  };
};

// Task Board Component
function TaskBoard({ projectId }) {
  const { token } = useAuth();
  const { tasks, loading, error, updateTaskStatus, logTime } = useTasks(token, projectId);

  const tasksByStatus = {
    todo: tasks.filter(t => t.status === 'todo'),
    'in-progress': tasks.filter(t => t.status === 'in-progress'),
    review: tasks.filter(t => t.status === 'review'),
    done: tasks.filter(t => t.status === 'done')
  };

  const handleStatusChange = async (taskId, newStatus) => {
    try {
      await updateTaskStatus(taskId, newStatus);
    } catch (error) {
      console.error('Failed to update task status:', error);
    }
  };

  const handleLogTime = async (taskId, hours) => {
    try {
      await logTime(taskId, hours);
    } catch (error) {
      console.error('Failed to log time:', error);
    }
  };

  if (loading) return <div>Loading tasks...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div className="task-board">
      {Object.entries(tasksByStatus).map(([status, statusTasks]) => (
        <div key={status} className="task-column">
          <h3>{status.replace('-', ' ').toUpperCase()}</h3>
          {statusTasks.map(task => (
            <div key={task.id} className="task-card">
              <h4>{task.title}</h4>
              <p>{task.description}</p>
              <div>Priority: {task.priority}</div>
              <div>Estimated: {task.estimatedHours}h</div>
              <div>Logged: {task.loggedHours}h</div>
              
              <select 
                value={task.status} 
                onChange={(e) => handleStatusChange(task.id, e.target.value)}
              >
                <option value="todo">To Do</option>
                <option value="in-progress">In Progress</option>
                <option value="review">Review</option>
                <option value="done">Done</option>
              </select>
              
              <button onClick={() => handleLogTime(task.id, 1)}>
                Log 1 Hour
              </button>
            </div>
          ))}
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
      "field": "title",
      "message": "Title is required"
    },
    {
      "field": "estimatedHours",
      "message": "Estimated hours must be between 1 and 200"
    }
  ]
}
```

#### Task Not Found (404)
```json
{
  "statusCode": 404,
  "message": "Task with ID 999 not found",
  "error": "Not Found"
}
```

#### Permission Errors (403)
```json
{
  "statusCode": 403,
  "message": "You don't have permission to update this task",
  "error": "Forbidden"
}
```

#### Dependency Conflicts (409)
```json
{
  "statusCode": 409,
  "message": "Cannot delete task with subtasks. Delete subtasks first.",
  "error": "Conflict"
}
```

## 🔒 Permissions & Security

### Task Access Control

| Action | Own Task | Team Task | Any Task (Admin) |
|--------|----------|-----------|------------------|
| **View task** | ✅ | ✅ | ✅ |
| **Create task** | ✅ | ✅ | ✅ |
| **Update task** | ✅ | ✅ | ✅ |
| **Delete task** | Reporter only | Reporter/Admin | ✅ |
| **Log time** | ✅ | ✅ | ✅ |
| **Assign task** | ❌ | Team Lead+ | ✅ |

### Security Features

1. **Authentication Required**: All endpoints require valid JWT token
2. **Role Validation**: Server validates user roles for restricted operations
3. **Ownership Checks**: Users can modify tasks they created or are assigned to
4. **Input Validation**: All inputs are validated and sanitized
5. **Dependency Validation**: Circular dependencies are prevented
6. **Cascade Protection**: Prevent deletion of tasks with subtasks

---

## 📚 Related Documentation

- **[📁 Project Management](Project-Management-Endpoints)** - Parent projects
- **[👥 Team Management](Team-Management-Endpoints)** - Task assignments
- **[⏰ Time Tracking](Time-Tracking-Endpoints)** - Task time logs
- **[💬 Comments System](Comments-System-Endpoints)** - Task discussions
- **[📮 Postman Collection](Postman-Collection)** - API testing

## 🚀 Next Steps

1. **[👥 Explore Team Management](Team-Management-Endpoints)** - Organize teams
2. **[💬 Learn Comments System](Comments-System-Endpoints)** - Task discussions
3. **[⏰ Track Time](Time-Tracking-Endpoints)** - Monitor task hours
4. **[🧪 Test with Postman](Postman-Collection)** - Interactive testing

---

**📝 You're now ready to manage tasks with the RANWIP API! 🚀**