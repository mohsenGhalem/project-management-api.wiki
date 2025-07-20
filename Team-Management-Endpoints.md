<html><head></head><body><h1>👥 Team Management Endpoints</h1>
<p>Comprehensive documentation for all team management API endpoints in the RANWIP Project Management API.</p>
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
<p>The team management system provides comprehensive CRUD operations for managing teams, their members, leadership hierarchy, and project assignments. Teams serve as organizational units that group users by department, function, or project scope within the RANWIP platform.</p>
<h3>Base URL</h3>
<pre><code>{base_url}/teams
</code></pre>
<h3>Team Entity Structure</h3>
<pre><code class="language-json">{
  "id": "number",
  "name": "string",
  "description": "string|null",
  "members": "User[]",
  "lead": "User|null",
  "department": "enum",
  "projects": "Project[]",
  "budget": "number|null",
  "headcount": "number",
  "createdAt": "date",
  "updatedAt": "date"
}
</code></pre>
<h3>Department Values</h3>
<ul>
<li><code>Engineering</code> - Software development teams</li>
<li><code>Design</code> - UI/UX and creative teams</li>
<li><code>Product</code> - Product management teams</li>
<li><code>QA</code> - Quality assurance teams</li>
<li><code>Marketing</code> - Marketing and growth teams</li>
<li><code>Mobile</code> - Mobile development teams</li>
</ul>
<h2>🔗 Endpoint Summary</h2>

Endpoint | Method | Auth | Description | Permissions
-- | -- | -- | -- | --
GET /teams | GET | ✅ Yes | List all teams | All roles
POST /teams | POST | ✅ Yes | Create new team | Team Lead+
GET /teams/:id | GET | ✅ Yes | Get team details | All roles
PATCH /teams/:id | PATCH | ✅ Yes | Update team | Team Lead+
DELETE /teams/:id | DELETE | ✅ Yes | Delete team | Admin only


<h3>Security Features</h3>
<ol>
<li><strong>Authentication Required</strong>: All endpoints require valid JWT token</li>
<li><strong>Role Validation</strong>: Server validates user roles for team operations</li>
<li><strong>Department Constraints</strong>: Mobile leads can only manage Mobile teams</li>
<li><strong>Ownership Checks</strong>: Team leads can only modify their own teams</li>
<li><strong>Input Validation</strong>: All inputs are validated and sanitized</li>
<li><strong>Cascade Protection</strong>: Prevent deletion of teams with active projects</li>
</ol>
<hr>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>👤 User Management</a></strong> - Team members</li>
<li><strong><a>📁 Project Management</a></strong> - Team projects</li>
<li><strong><a>📝 Task Management</a></strong> - Team tasks</li>
<li><strong><a>⏰ Time Tracking</a></strong> - Team time logs</li>
<li><strong><a>📮 Postman Collection</a></strong> - API testing</li>
</ul>
<h2>🚀 Next Steps</h2>
<ol>
<li><strong><a>💬 Explore Comments System</a></strong> - Team communication</li>
<li><strong><a>⏰ Learn Time Tracking</a></strong> - Monitor team hours</li>
<li><strong><a>📊 Understand Analytics</a></strong> - Team performance</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Interactive testing</li>
</ol>
<hr>
<p><strong>👥 You're now ready to manage teams with the RANWIP API! 🚀</strong></p></body></html># 👥 Team Management Endpoints

Comprehensive documentation for all team management API endpoints in the RANWIP Project Management API.

## 📋 Table of Contents

- [[🎯 Overview](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-overview)](#-overview)
- [[🔗 Endpoint Summary](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-summary)](#-endpoint-summary)
- [[📝 Detailed Endpoints](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-detailed-endpoints)](#-detailed-endpoints)
- [[💡 Usage Examples](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-usage-examples)](#-usage-examples)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[🔒 Permissions & Security](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-permissions--security)](#-permissions--security)

## 🎯 Overview

The team management system provides comprehensive CRUD operations for managing teams, their members, leadership hierarchy, and project assignments. Teams serve as organizational units that group users by department, function, or project scope within the RANWIP platform.

### Base URL
```
{base_url}/teams
```

### Team Entity Structure
```json
{
  "id": "number",
  "name": "string",
  "description": "string|null",
  "members": "User[]",
  "lead": "User|null",
  "department": "enum",
  "projects": "Project[]",
  "budget": "number|null",
  "headcount": "number",
  "createdAt": "date",
  "updatedAt": "date"
}
```

### Department Values
- `Engineering` - Software development teams
- `Design` - UI/UX and creative teams
- `Product` - Product management teams
- `QA` - Quality assurance teams
- `Marketing` - Marketing and growth teams
- `Mobile` - Mobile development teams

## 🔗 Endpoint Summary

| Endpoint | Method | Auth | Description | Permissions |
|----------|--------|------|-------------|-------------|
| [[GET /teams](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-teams)](#get-teams) | GET | ✅ Yes | List all teams | All roles |
| [[POST /teams](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-teams)](#post-teams) | POST | ✅ Yes | Create new team | Team Lead+ |
| [[GET /teams/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-teamsid)](#get-teamsid) | GET | ✅ Yes | Get team details | All roles |
| [[PATCH /teams/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-teamsid)](#patch-teamsid) | PATCH | ✅ Yes | Update team | Team Lead+ |
| [[DELETE /teams/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#delete-teamsid)](#delete-teamsid) | DELETE | ✅ Yes | Delete team | Admin only |

---

## 📝 Detailed Endpoints

### GET /teams

Retrieve a list of all teams with optional filtering and pagination.

#### Request

**URL**: `GET /teams`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Query Parameters**:

| Parameter | Type | Required | Description | Example |
|-----------|------|----------|-------------|---------|
| `page` | number | ❌ No | Page number (1-based) | `?page=2` |
| `limit` | number | ❌ No | Items per page (max 100) | `?limit=25` |
| `department` | string | ❌ No | Filter by department | `?department=Engineering` |
| `lead` | string | ❌ No | Filter by team lead ID | `?lead=user-id` |
| `search` | string | ❌ No | Search by name/description | `?search=frontend` |
| `hasProjects` | boolean | ❌ No | Filter teams with projects | `?hasProjects=true` |
| `minMembers` | number | ❌ No | Minimum member count | `?minMembers=3` |
| `maxMembers` | number | ❌ No | Maximum member count | `?maxMembers=10` |
| `sort` | string | ❌ No | Sort field | `?sort=createdAt` |
| `order` | string | ❌ No | Sort order (asc/desc) | `?order=desc` |

#### Example Requests

```bash
# Get all teams
curl -X GET http://localhost:3000/teams \
  -H "Authorization: Bearer <token>"

# Get Engineering department teams
curl -X GET "http://localhost:3000/teams?department=Engineering" \
  -H "Authorization: Bearer <token>"

# Search teams with pagination
curl -X GET "http://localhost:3000/teams?search=frontend&page=1&limit=10" \
  -H "Authorization: Bearer <token>"

# Get teams with active projects
curl -X GET "http://localhost:3000/teams?hasProjects=true" \
  -H "Authorization: Bearer <token>"

# Get small teams (3-5 members)
curl -X GET "http://localhost:3000/teams?minMembers=3&maxMembers=5" \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "data": [
    {
      "id": 1,
      "name": "Frontend Development Team",
      "description": "Team responsible for frontend development and user interface implementation",
      "members": [
        {
          "id": "660f9500-f30c-52e5-b827-557766551111",
          "name": "Jane Smith",
          "email": "jane.smith@example.com",
          "role": "developer",
          "department": "Engineering",
          "skills": ["React", "TypeScript", "CSS"],
          "workload": 35,
          "capacity": 40
        },
        {
          "id": "770a0600-g40d-63f6-c938-668877662222",
          "name": "Mike Johnson",
          "email": "mike.johnson@example.com",
          "role": "designer",
          "department": "Design",
          "skills": ["Figma", "UI Design", "Prototyping"],
          "workload": 30,
          "capacity": 40
        },
        {
          "id": "880b1700-h50e-74g7-d049-779988773333",
          "name": "Sarah Wilson",
          "email": "sarah.wilson@example.com",
          "role": "developer",
          "department": "Engineering",
          "skills": ["Vue.js", "JavaScript", "SCSS"],
          "workload": 38,
          "capacity": 40
        }
      ],
      "lead": {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "John Doe",
        "email": "john.doe@example.com",
        "role": "team_lead",
        "department": "Engineering"
      },
      "department": "Engineering",
      "projects": [
        {
          "id": 1,
          "name": "E-commerce Platform",
          "status": "active",
          "priority": "high"
        },
        {
          "id": 3,
          "name": "Admin Dashboard",
          "status": "active",
          "priority": "medium"
        }
      ],
      "budget": 250000,
      "headcount": 4,
      "createdAt": "2025-01-01T08:00:00.000Z",
      "updatedAt": "2025-01-15T10:00:00.000Z"
    },
    {
      "id": 2,
      "name": "Backend API Team",
      "description": "Team focused on backend services, APIs, and database management",
      "members": [
        {
          "id": "990c2800-i60f-85h8-e150-890099884444",
          "name": "Alex Chen",
          "email": "alex.chen@example.com",
          "role": "developer",
          "department": "Engineering",
          "skills": ["Node.js", "PostgreSQL", "Docker"],
          "workload": 40,
          "capacity": 40
        },
        {
          "id": "aa0d3900-j70g-96i9-f261-991100995555",
          "name": "Lisa Rodriguez",
          "email": "lisa.rodriguez@example.com",
          "role": "developer",
          "department": "Engineering",
          "skills": ["Python", "FastAPI", "MongoDB"],
          "workload": 42,
          "capacity": 40
        }
      ],
      "lead": {
        "id": "bb0e4a00-k80h-a7j0-g372-aa2211aa6666",
        "name": "David Kim",
        "email": "david.kim@example.com",
        "role": "team_lead",
        "department": "Engineering"
      },
      "department": "Engineering",
      "projects": [
        {
          "id": 1,
          "name": "E-commerce Platform",
          "status": "active",
          "priority": "high"
        },
        {
          "id": 2,
          "name": "Mobile Banking App",
          "status": "active",
          "priority": "high"
        }
      ],
      "budget": 300000,
      "headcount": 3,
      "createdAt": "2025-01-01T08:30:00.000Z",
      "updatedAt": "2025-01-15T09:30:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 8,
    "pages": 1,
    "hasNext": false,
    "hasPrev": false
  }
}
```

---

### POST /teams

Create a new team.

#### Request

**URL**: `POST /teams`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Required Permissions**: TEAM_LEAD, PROJECT_MANAGER, or MOBILE_LEAD

**Body Parameters**:

| Parameter | Type | Required | Description | Constraints |
|-----------|------|----------|-------------|-------------|
| `name` | string | ✅ Yes | Team name | Max 100 characters |
| `description` | string | ❌ No | Team description | Max 500 characters |
| `memberIds` | array | ❌ No | Team member user IDs | Array of valid user UUIDs |
| `leadId` | string | ❌ No | Team lead user ID | Valid user UUID |
| `department` | string | ✅ Yes | Team department | Valid department enum |
| `projectIds` | array | ❌ No | Project IDs assigned to team | Array of valid project IDs |
| `budget` | number | ❌ No | Team budget | Positive number |
| `headcount` | number | ❌ No | Target team size | 1-100, default: 1 |

#### Example Request

```bash
curl -X POST http://localhost:3000/teams \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mobile Development Team",
    "description": "Dedicated team for iOS and Android mobile application development",
    "memberIds": [
      "cc0f5b00-l90i-b8k1-h483-bb3322bb7777",
      "dd1g6c00-m01j-c9l2-i594-cc4433cc8888"
    ],
    "leadId": "ee2h7d00-n12k-d0m3-j6a5-dd5544dd9999",
    "department": "Mobile",
    "projectIds": [2, 4],
    "budget": 180000,
    "headcount": 5
  }'
```

#### Response

**Success (201 Created)**:
```json
{
  "id": 3,
  "name": "Mobile Development Team",
  "description": "Dedicated team for iOS and Android mobile application development",
  "members": [
    {
      "id": "cc0f5b00-l90i-b8k1-h483-bb3322bb7777",
      "name": "Emma Davis",
      "email": "emma.davis@example.com",
      "role": "mobile_lead",
      "department": "Mobile",
      "skills": ["Swift", "iOS", "Xcode"]
    },
    {
      "id": "dd1g6c00-m01j-c9l2-i594-cc4433cc8888",
      "name": "Carlos Martinez",
      "email": "carlos.martinez@example.com",
      "role": "developer",
      "department": "Mobile",
      "skills": ["Kotlin", "Android", "React Native"]
    }
  ],
  "lead": {
    "id": "ee2h7d00-n12k-d0m3-j6a5-dd5544dd9999",
    "name": "Sophie Taylor",
    "email": "sophie.taylor@example.com",
    "role": "mobile_lead",
    "department": "Mobile"
  },
  "department": "Mobile",
  "projects": [
    {
      "id": 2,
      "name": "Mobile Banking App",
      "status": "active",
      "priority": "high"
    },
    {
      "id": 4,
      "name": "Fitness Tracking App",
      "status": "active",
      "priority": "medium"
    }
  ],
  "budget": 180000,
  "headcount": 5,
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
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "department",
      "message": "Department must be one of: Engineering, Design, Product, QA, Marketing, Mobile"
    },
    {
      "field": "headcount",
      "message": "Headcount must be between 1 and 100"
    }
  ]
}
```

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to create teams",
  "error": "Forbidden"
}
```

---

### GET /teams/:id

Get detailed information about a specific team.

#### Request

**URL**: `GET /teams/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Team ID |

#### Example Request

```bash
curl -X GET http://localhost:3000/teams/1 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "Frontend Development Team",
  "description": "Team responsible for frontend development and user interface implementation",
  "members": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "email": "jane.smith@example.com",
      "role": "developer",
      "department": "Engineering",
      "avatar": "https://example.com/avatars/jane.jpg",
      "isOnline": true,
      "lastSeen": "2025-01-15T14:30:00.000Z",
      "skills": ["React", "TypeScript", "CSS", "Jest"],
      "workload": 35,
      "capacity": 40,
      "joinDate": "2024-03-15",
      "assignedTasks": [
        {
          "id": 1,
          "title": "Implement User Authentication",
          "status": "in-progress",
          "priority": "high",
          "dueDate": "2025-01-25"
        },
        {
          "id": 5,
          "title": "Create Dashboard Components",
          "status": "todo",
          "priority": "medium",
          "dueDate": "2025-02-01"
        }
      ]
    },
    {
      "id": "770a0600-g40d-63f6-c938-668877662222",
      "name": "Mike Johnson",
      "email": "mike.johnson@example.com",
      "role": "designer",
      "department": "Design",
      "avatar": "https://example.com/avatars/mike.jpg",
      "isOnline": false,
      "lastSeen": "2025-01-15T12:00:00.000Z",
      "skills": ["Figma", "UI Design", "Prototyping", "User Research"],
      "workload": 30,
      "capacity": 40,
      "joinDate": "2024-02-01",
      "assignedTasks": [
        {
          "id": 4,
          "title": "Design User Dashboard",
          "status": "in-progress",
          "priority": "high",
          "dueDate": "2025-01-30"
        }
      ]
    }
  ],
  "lead": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "team_lead",
    "department": "Engineering",
    "avatar": "https://example.com/avatars/john.jpg",
    "isOnline": true,
    "experience": "8 years",
    "managedProjects": 12
  },
  "department": "Engineering",
  "projects": [
    {
      "id": 1,
      "name": "E-commerce Platform",
      "description": "Modern e-commerce platform with React and Node.js",
      "status": "active",
      "priority": "high",
      "progress": 35,
      "startDate": "2025-01-15",
      "endDate": "2025-06-15",
      "budget": 100000,
      "spent": 25000,
      "tasksTotal": 45,
      "tasksCompleted": 12
    },
    {
      "id": 3,
      "name": "Admin Dashboard",
      "description": "Internal admin dashboard for system management",
      "status": "active",
      "priority": "medium",
      "progress": 60,
      "startDate": "2024-12-01",
      "endDate": "2025-03-31",
      "budget": 50000,
      "spent": 30000,
      "tasksTotal": 28,
      "tasksCompleted": 18
    }
  ],
  "budget": 250000,
  "spent": 180000,
  "headcount": 4,
  "targetHeadcount": 6,
  "utilization": 87.5, // Average team utilization percentage
  "productivity": {
    "tasksCompleted": 30,
    "hoursLogged": 320,
    "averageTaskTime": 10.7,
    "onTimeDelivery": 85
  },
  "performance": {
    "currentSprint": {
      "velocity": 42,
      "commitment": 48,
      "burndownRate": 6.8
    },
    "lastMonth": {
      "tasksCompleted": 18,
      "hoursLogged": 156,
      "clientSatisfaction": 4.2
    }
  },
  "upcomingDeadlines": [
    {
      "taskId": 1,
      "title": "Implement User Authentication",
      "dueDate": "2025-01-25",
      "assignee": "Jane Smith",
      "priority": "high"
    },
    {
      "taskId": 4,
      "title": "Design User Dashboard", 
      "dueDate": "2025-01-30",
      "assignee": "Mike Johnson",
      "priority": "high"
    }
  ],
  "createdAt": "2025-01-01T08:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "Team with ID 999 not found",
  "error": "Not Found"
}
```

---

### PATCH /teams/:id

Update a specific team's information.

#### Request

**URL**: `PATCH /teams/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Required Permissions**: Team lead, PROJECT_MANAGER, TEAM_LEAD, or MOBILE_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Team ID |

**Body Parameters**: Any updatable team fields (same as POST /teams)

#### Example Request

```bash
curl -X PATCH http://localhost:3000/teams/1 \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Senior Frontend Development Team",
    "description": "Experienced team responsible for complex frontend development and architectural decisions",
    "memberIds": [
      "660f9500-f30c-52e5-b827-557766551111",
      "770a0600-g40d-63f6-c938-668877662222",
      "880b1700-h50e-74g7-d049-779988773333",
      "ff3i8e00-o23l-e1n4-k7b6-ee6655ee0000"
    ],
    "budget": 300000,
    "headcount": 6,
    "projectIds": [1, 3, 5]
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": 1,
  "name": "Senior Frontend Development Team",
  "description": "Experienced team responsible for complex frontend development and architectural decisions",
  "members": [
    {
      "id": "660f9500-f30c-52e5-b827-557766551111",
      "name": "Jane Smith",
      "role": "developer"
    },
    {
      "id": "770a0600-g40d-63f6-c938-668877662222",
      "name": "Mike Johnson",
      "role": "designer"
    },
    {
      "id": "880b1700-h50e-74g7-d049-779988773333",
      "name": "Sarah Wilson",
      "role": "developer"
    },
    {
      "id": "ff3i8e00-o23l-e1n4-k7b6-ee6655ee0000",
      "name": "Tom Anderson",
      "role": "developer"
    }
  ],
  "lead": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "role": "team_lead"
  },
  "department": "Engineering",
  "projects": [
    {
      "id": 1,
      "name": "E-commerce Platform",
      "status": "active"
    },
    {
      "id": 3,
      "name": "Admin Dashboard",
      "status": "active"
    },
    {
      "id": 5,
      "name": "Customer Portal",
      "status": "active"
    }
  ],
  "budget": 300000,
  "headcount": 6,
  "updatedAt": "2025-01-15T15:30:00.000Z"
}
```

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to update this team",
  "error": "Forbidden"
}
```

---

### DELETE /teams/:id

Delete a team (Admin only).

#### Request

**URL**: `DELETE /teams/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: PROJECT_MANAGER only

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | number | ✅ Yes | Team ID |

#### Example Request

```bash
curl -X DELETE http://localhost:3000/teams/3 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (204 No Content)**:
No response body

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to delete teams",
  "error": "Forbidden"
}
```

**Error (409 Conflict)**:
```json
{
  "statusCode": 409,
  "message": "Cannot delete team with active projects. Reassign projects first.",
  "error": "Conflict"
}
```

---

## 💡 Usage Examples

### JavaScript/Frontend Integration

#### Team Service Class

```javascript
class TeamService {
  constructor(baseUrl = 'http://localhost:3000', token = null) {
    this.baseUrl = `${baseUrl}/teams`;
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

  async getAllTeams(params = {}) {
    const queryString = new URLSearchParams(params).toString();
    const url = queryString ? `${this.baseUrl}?${queryString}` : this.baseUrl;
    
    const response = await fetch(url, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      throw new Error(`Failed to fetch teams: ${response.statusText}`);
    }

    return await response.json();
  }

  async getTeamById(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      if (response.status === 404) {
        throw new Error('Team not found');
      }
      throw new Error(`Failed to fetch team: ${response.statusText}`);
    }

    return await response.json();
  }

  async createTeam(teamData) {
    const response = await fetch(this.baseUrl, {
      method: 'POST',
      headers: this.getHeaders(),
      body: JSON.stringify(teamData)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to create team');
    }

    return await response.json();
  }

  async updateTeam(id, updates) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify(updates)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update team');
    }

    return await response.json();
  }

  async deleteTeam(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'DELETE',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to delete team');
    }

    return true;
  }

  // Convenience methods
  async getTeamsByDepartment(department) {
    return this.getAllTeams({ department });
  }

  async searchTeams(query) {
    return this.getAllTeams({ search: query });
  }

  async getTeamsWithProjects() {
    return this.getAllTeams({ hasProjects: true });
  }

  async getTeamsBySize(minMembers, maxMembers) {
    return this.getAllTeams({ minMembers, maxMembers });
  }

  async addTeamMember(teamId, memberIds) {
    const team = await this.getTeamById(teamId);
    const currentMemberIds = team.members.map(m => m.id);
    const newMemberIds = Array.isArray(memberIds) ? memberIds : [memberIds];
    const updatedMemberIds = [...new Set([...currentMemberIds, ...newMemberIds])];
    
    return this.updateTeam(teamId, { memberIds: updatedMemberIds });
  }

  async removeTeamMember(teamId, memberIdToRemove) {
    const team = await this.getTeamById(teamId);
    const updatedMemberIds = team.members
      .map(m => m.id)
      .filter(id => id !== memberIdToRemove);
    
    return this.updateTeam(teamId, { memberIds: updatedMemberIds });
  }

  async assignTeamLead(teamId, leadId) {
    return this.updateTeam(teamId, { leadId });
  }

  async updateTeamBudget(teamId, budget) {
    return this.updateTeam(teamId, { budget });
  }

  async assignProjectsToTeam(teamId, projectIds) {
    return this.updateTeam(teamId, { projectIds });
  }

  async getTeamWorkload(teamId) {
    const team = await this.getTeamById(teamId);
    
    const workloadStats = {
      totalCapacity: 0,
      totalWorkload: 0,
      utilization: 0,
      members: [],
      overloaded: []
    };

    team.members.forEach(member => {
      const capacity = member.capacity || 40;
      const workload = member.workload || 0;
      const utilization = (workload / capacity) * 100;

      workloadStats.totalCapacity += capacity;
      workloadStats.totalWorkload += workload;
      
      workloadStats.members.push({
        id: member.id,
        name: member.name,
        capacity,
        workload,
        utilization: Math.round(utilization)
      });

      if (workload > capacity) {
        workloadStats.overloaded.push({
          id: member.id,
          name: member.name,
          overload: workload - capacity
        });
      }
    });

    workloadStats.utilization = Math.round(
      (workloadStats.totalWorkload / workloadStats.totalCapacity) * 100
    );

    return workloadStats;
  }

  async getTeamPerformance(teamId) {
    const team = await this.getTeamById(teamId);
    return team.performance || {};
  }

  async getTeamUpcomingDeadlines(teamId) {
    const team = await this.getTeamById(teamId);
    return team.upcomingDeadlines || [];
  }
}

// Usage Examples
const teamService = new TeamService('http://localhost:3000', 'your-jwt-token');

// Get all Engineering teams
const engineeringTeams = await teamService.getTeamsByDepartment('Engineering');

// Create new team
const newTeam = await teamService.createTeam({
  name: 'DevOps Team',
  description: 'Infrastructure and deployment automation',
  department: 'Engineering',
  memberIds: ['user-1', 'user-2'],
  leadId: 'team-lead-id',
  budget: 200000,
  headcount: 4
});

// Add member to team
await teamService.addTeamMember(1, 'new-member-id');

// Get team workload analysis
const workload = await teamService.getTeamWorkload(1);
console.log('Team utilization:', workload.utilization + '%');

// Get upcoming deadlines
const deadlines = await teamService.getTeamUpcomingDeadlines(1);
console.log('Upcoming deadlines:', deadlines);
```

#### React Hook for Team Management

```javascript
import { useState, useEffect } from 'react';

export const useTeams = (token) => {
  const [teams, setTeams] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const teamService = new TeamService('http://localhost:3000', token);

  const fetchTeams = async (params = {}) => {
    try {
      setLoading(true);
      const response = await teamService.getAllTeams(params);
      setTeams(response.data || response);
      setError(null);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  const createTeam = async (teamData) => {
    try {
      const newTeam = await teamService.createTeam(teamData);
      setTeams(prev => [...prev, newTeam]);
      return newTeam;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateTeam = async (id, updates) => {
    try {
      const updatedTeam = await teamService.updateTeam(id, updates);
      setTeams(prev => prev.map(team => 
        team.id === id ? { ...team, ...updatedTeam } : team
      ));
      return updatedTeam;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const deleteTeam = async (id) => {
    try {
      await teamService.deleteTeam(id);
      setTeams(prev => prev.filter(team => team.id !== id));
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  useEffect(() => {
    if (token) {
      fetchTeams();
    }
  }, [token]);

  return {
    teams,
    loading,
    error,
    fetchTeams,
    createTeam,
    updateTeam,
    deleteTeam,
    refetch: fetchTeams
  };
};

// Team Dashboard Component
function TeamDashboard() {
  const { token } = useAuth();
  const { teams, loading, error, createTeam, updateTeam } = useTeams(token);
  const [selectedDepartment, setSelectedDepartment] = useState('all');

  const filteredTeams = selectedDepartment === 'all' 
    ? teams 
    : teams.filter(team => team.department === selectedDepartment);

  const departments = ['Engineering', 'Design', 'Product', 'QA', 'Marketing', 'Mobile'];

  if (loading) return <div>Loading teams...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div className="team-dashboard">
      <h2>Team Management</h2>
      
      <div className="filters">
        <select 
          value={selectedDepartment} 
          onChange={(e) => setSelectedDepartment(e.target.value)}
        >
          <option value="all">All Departments</option>
          {departments.map(dept => (
            <option key={dept} value={dept}>{dept}</option>
          ))}
        </select>
      </div>

      <div className="teams-grid">
        {filteredTeams.map(team => (
          <div key={team.id} className="team-card">
            <h3>{team.name}</h3>
            <p>{team.description}</p>
            
            <div className="team-stats">
              <div>Department: {team.department}</div>
              <div>Members: {team.members.length}/{team.headcount}</div>
              <div>Projects: {team.projects.length}</div>
              <div>Budget: ${team.budget?.toLocaleString()}</div>
            </div>

            <div className="team-lead">
              Lead: {team.lead?.name || 'Unassigned'}
            </div>

            <div className="team-members">
              <h4>Members</h4>
              {team.members.map(member => (
                <div key={member.id} className="member">
                  <span>{member.name}</span>
                  <span className={`status ${member.isOnline ? 'online' : 'offline'}`}>
                    {member.isOnline ? '🟢' : '🔴'}
                  </span>
                </div>
              ))}
            </div>

            <div className="team-projects">
              <h4>Active Projects</h4>
              {team.projects.map(project => (
                <div key={project.id} className="project">
                  {project.name} ({project.status})
                </div>
              ))}
            </div>

            <button onClick={() => updateTeam(team.id, { 
              budget: team.budget + 10000 
            })}>
              Increase Budget
            </button>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Python Integration

```python
import requests
from typing import Optional, Dict, List, Any

class TeamService:
    def __init__(self, base_url: str = "http://localhost:3000", token: Optional[str] = None):
        self.base_url = f"{base_url}/teams"
        self.token = token
    
    def set_token(self, token: str):
        """Set authentication token"""
        self.token = token
    
    def _get_headers(self) -> Dict[str, str]:
        """Get request headers with authentication"""
        return {
            "Authorization": f"Bearer {self.token}",
            "Content-Type": "application/json"
        }
    
    def get_all_teams(self, **params) -> Dict[str, Any]:
        """Get all teams with optional filtering"""
        response = requests.get(
            self.base_url,
            headers=self._get_headers(),
            params=params
        )
        response.raise_for_status()
        return response.json()
    
    def get_team_by_id(self, team_id: int) -> Dict[str, Any]:
        """Get team by ID"""
        response = requests.get(
            f"{self.base_url}/{team_id}",
            headers=self._get_headers()
        )
        response.raise_for_status()
        return response.json()
    
    def create_team(self, team_data: Dict[str, Any]) -> Dict[str, Any]:
        """Create new team"""
        response = requests.post(
            self.base_url,
            headers=self._get_headers(),
            json=team_data
        )
        response.raise_for_status()
        return response.json()
    
    def update_team(self, team_id: int, updates: Dict[str, Any]) -> Dict[str, Any]:
        """Update team by ID"""
        response = requests.patch(
            f"{self.base_url}/{team_id}",
            headers=self._get_headers(),
            json=updates
        )
        response.raise_for_status()
        return response.json()
    
    def delete_team(self, team_id: int) -> bool:
        """Delete team by ID"""
        response = requests.delete(
            f"{self.base_url}/{team_id}",
            headers=self._get_headers()
        )
        response.raise_for_status()
        return True
    
    def get_teams_by_department(self, department: str) -> Dict[str, Any]:
        """Get teams by department"""
        return self.get_all_teams(department=department)
    
    def get_team_workload(self, team_id: int) -> Dict[str, Any]:
        """Calculate team workload statistics"""
        team = self.get_team_by_id(team_id)
        
        total_capacity = sum(member.get('capacity', 40) for member in team['members'])
        total_workload = sum(member.get('workload', 0) for member in team['members'])
        
        return {
            'team_id': team_id,
            'team_name': team['name'],
            'total_capacity': total_capacity,
            'total_workload': total_workload,
            'utilization': round((total_workload / total_capacity) * 100, 2) if total_capacity > 0 else 0,
            'member_count': len(team['members']),
            'overloaded_members': [
                member['name'] for member in team['members'] 
                if member.get('workload', 0) > member.get('capacity', 40)
            ]
        }

# Usage Example
team_service = TeamService("http://localhost:3000", "your-jwt-token")

# Get all Engineering teams
engineering_teams = team_service.get_teams_by_department("Engineering")

# Create new team
new_team = team_service.create_team({
    "name": "QA Automation Team",
    "description": "Automated testing and quality assurance",
    "department": "QA",
    "memberIds": ["user-1", "user-2"],
    "leadId": "lead-user-id",
    "budget": 150000
})

# Get team workload analysis
workload = team_service.get_team_workload(1)
print(f"Team utilization: {workload['utilization']}%")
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
      "field": "department",
      "message": "Department must be one of: Engineering, Design, Product, QA, Marketing, Mobile"
    }
  ]
}
```

#### Permission Errors (403)
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions to create teams",
  "error": "Forbidden"
}
```

#### Team Not Found (404)
```json
{
  "statusCode": 404,
  "message": "Team with ID 999 not found",
  "error": "Not Found"
}
```

#### Conflict Errors (409)
```json
{
  "statusCode": 409,
  "message": "Cannot delete team with active projects. Reassign projects first.",
  "error": "Conflict"
}
```

## 🔒 Permissions & Security

### Role-Based Access Control

| Action | PROJECT_MANAGER | TEAM_LEAD | MOBILE_LEAD | Others |
|--------|----------------|-----------|-------------|---------|
| **View teams** | ✅ | ✅ | ✅ | ✅ |
| **Create teams** | ✅ | ✅ | ✅ (Mobile only) | ❌ |
| **Update teams** | ✅ | ✅ | Own teams only | ❌ |
| **Delete teams** | ✅ | ❌ | ❌ | ❌ |
| **Manage members** | ✅ | ✅ | Own teams only | ❌ |

### Security Features

1. **Authentication Required**: All endpoints require valid JWT token
2. **Role Validation**: Server validates user roles for team operations
3. **Department Constraints**: Mobile leads can only manage Mobile teams
4. **Ownership Checks**: Team leads can only modify their own teams
5. **Input Validation**: All inputs are validated and sanitized
6. **Cascade Protection**: Prevent deletion of teams with active projects

---

## 📚 Related Documentation

- **[👤 User Management](User-Management-Endpoints)** - Team members
- **[📁 Project Management](Project-Management-Endpoints)** - Team projects
- **[📝 Task Management](Task-Management-Endpoints)** - Team tasks
- **[⏰ Time Tracking](Time-Tracking-Endpoints)** - Team time logs
- **[📮 Postman Collection](Postman-Collection)** - API testing

## 🚀 Next Steps

1. **[💬 Explore Comments System](Comments-System-Endpoints)** - Team communication
2. **[⏰ Learn Time Tracking](Time-Tracking-Endpoints)** - Monitor team hours
3. **[📊 Understand Analytics](Analytics-Reports-Endpoints)** - Team performance
4. **[🧪 Test with Postman](Postman-Collection)** - Interactive testing

---

**👥 You're now ready to manage teams with the RANWIP API! 🚀**