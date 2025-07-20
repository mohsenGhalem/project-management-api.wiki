<html><head></head><body><h1>👤 User Management Endpoints</h1>
<p>Comprehensive documentation for all user management API endpoints in the RANWIP Project Management API.</p>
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
<p>The user management system provides comprehensive CRUD operations for managing users, their profiles, roles, and relationships within the RANWIP platform. All endpoints require JWT authentication unless specified otherwise.</p>
<h3>Base URL</h3>
<pre><code>{base_url}/users
</code></pre>
<h3>User Entity Structure</h3>
<pre><code class="language-json">{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "role": "enum",
  "department": "enum",
  "avatar": "string|null",
  "isOnline": "boolean",
  "lastSeen": "date|null",
  "timezone": "string",
  "workingHours": "object|null",
  "skills": "array",
  "currentTasks": "array",
  "workload": "number",
  "capacity": "number",
  "phone": "string|null",
  "joinDate": "date|null",
  "bio": "string|null",
  "createdAt": "date",
  "updatedAt": "date"
}
</code></pre>
<h2>🔗 Endpoint Summary</h2>

Endpoint | Method | Auth | Description | Permissions
-- | -- | -- | -- | --
GET /users | GET | ✅ Yes | List all users | All roles
POST /users | POST | ✅ Yes | Create new user | Admin only
GET /users/me | GET | ✅ Yes | Get current user | Own profile
PATCH /users/me | PATCH | ✅ Yes | Update own profile | Own profile
GET /users/:id | GET | ✅ Yes | Get user by ID | All roles
PATCH /users/:id | PATCH | ✅ Yes | Update user | Admin or own
DELETE /users/:id | DELETE | ✅ Yes | Delete user | Project Manager only
GET /users/email/:email | GET | ✅ Yes | Find user by email | Admin only
PATCH /users/:id/online-status | PATCH | ✅ Yes | Update online status | All roles


<h3>Security Best Practices</h3>
<ol>
<li><strong>Authentication Required</strong>: All endpoints require valid JWT token</li>
<li><strong>Role Validation</strong>: Server validates user roles for admin operations</li>
<li><strong>Input Sanitization</strong>: All inputs are validated and sanitized</li>
<li><strong>Email Uniqueness</strong>: Email addresses must be unique across users</li>
<li><strong>Sensitive Data</strong>: Passwords are never returned in responses</li>
<li><strong>Rate Limiting</strong>: API calls are rate-limited to prevent abuse</li>
</ol>
<hr>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>🔐 Authentication Endpoints</a></strong> - User authentication</li>
<li><strong><a>👥 User Roles &amp; Permissions</a></strong> - RBAC system</li>
<li><strong><a>📁 Project Management</a></strong> - Project operations</li>
<li><strong><a>📮 Postman Collection</a></strong> - API testing</li>
</ul>
<h2>🚀 Next Steps</h2>
<ol>
<li><strong><a>📁 Explore Project Management</a></strong> - Project lifecycle</li>
<li><strong><a>📝 Learn Task Management</a></strong> - Task operations</li>
<li><strong><a>👥 Understand Team Management</a></strong> - Team coordination</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Interactive testing</li>
</ol>
<hr>
<p><strong>👤 You're now ready to manage users with the RANWIP API! 🚀</strong></p></body></html># 👤 User Management Endpoints

Comprehensive documentation for all user management API endpoints in the RANWIP Project Management API.

## 📋 Table of Contents

- [[🎯 Overview](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-overview)](#-overview)
- [[🔗 Endpoint Summary](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-summary)](#-endpoint-summary)
- [[📝 Detailed Endpoints](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-detailed-endpoints)](#-detailed-endpoints)
- [[💡 Usage Examples](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-usage-examples)](#-usage-examples)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[🔒 Permissions & Security](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-permissions--security)](#-permissions--security)

## 🎯 Overview

The user management system provides comprehensive CRUD operations for managing users, their profiles, roles, and relationships within the RANWIP platform. All endpoints require JWT authentication unless specified otherwise.

### Base URL
```
{base_url}/users
```

### User Entity Structure
```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "role": "enum",
  "department": "enum",
  "avatar": "string|null",
  "isOnline": "boolean",
  "lastSeen": "date|null",
  "timezone": "string",
  "workingHours": "object|null",
  "skills": "array",
  "currentTasks": "array",
  "workload": "number",
  "capacity": "number",
  "phone": "string|null",
  "joinDate": "date|null",
  "bio": "string|null",
  "createdAt": "date",
  "updatedAt": "date"
}
```

## 🔗 Endpoint Summary

| Endpoint | Method | Auth | Description | Permissions |
|----------|--------|------|-------------|-------------|
| [[GET /users](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-users)](#get-users) | GET | ✅ Yes | List all users | All roles |
| [[POST /users](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-users)](#post-users) | POST | ✅ Yes | Create new user | Admin only |
| [[GET /users/me](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-usersme)](#get-usersme) | GET | ✅ Yes | Get current user | Own profile |
| [[PATCH /users/me](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-usersme)](#patch-usersme) | PATCH | ✅ Yes | Update own profile | Own profile |
| [[GET /users/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-usersid)](#get-usersid) | GET | ✅ Yes | Get user by ID | All roles |
| [[PATCH /users/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-usersid)](#patch-usersid) | PATCH | ✅ Yes | Update user | Admin or own |
| [[DELETE /users/:id](https://github.com/mohsenGhalem/project-management-api/wiki/_new#delete-usersid)](#delete-usersid) | DELETE | ✅ Yes | Delete user | Project Manager only |
| [[GET /users/email/:email](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-usersemailemail)](#get-usersemailemail) | GET | ✅ Yes | Find user by email | Admin only |
| [[PATCH /users/:id/online-status](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-usersid-online-status)](#patch-usersid-online-status) | PATCH | ✅ Yes | Update online status | All roles |

---

## 📝 Detailed Endpoints

### GET /users

Retrieve a list of all users with optional filtering and pagination.

#### Request

**URL**: `GET /users`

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
| `role` | string | ❌ No | Filter by role | `?role=developer` |
| `search` | string | ❌ No | Search by name or email | `?search=john` |
| `isOnline` | boolean | ❌ No | Filter by online status | `?isOnline=true` |
| `sort` | string | ❌ No | Sort field | `?sort=createdAt` |
| `order` | string | ❌ No | Sort order (asc/desc) | `?order=desc` |

#### Example Requests

```bash
# Get all users
curl -X GET http://localhost:3000/users \
  -H "Authorization: Bearer <token>"

# Get Engineering department users
curl -X GET "http://localhost:3000/users?department=Engineering" \
  -H "Authorization: Bearer <token>"

# Search users with pagination
curl -X GET "http://localhost:3000/users?search=john&page=1&limit=10" \
  -H "Authorization: Bearer <token>"

# Get online developers
curl -X GET "http://localhost:3000/users?role=developer&isOnline=true" \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "John Doe",
      "email": "john.doe@example.com",
      "role": "developer",
      "department": "Engineering",
      "avatar": "https://example.com/avatars/john.jpg",
      "isOnline": true,
      "lastSeen": "2025-01-15T10:00:00.000Z",
      "timezone": "America/New_York",
      "workingHours": {
        "start": "09:00",
        "end": "17:00"
      },
      "skills": ["JavaScript", "TypeScript", "React"],
      "workload": 35,
      "capacity": 40,
      "phone": "+1234567890",
      "joinDate": "2024-01-15",
      "bio": "Full-stack developer with 5 years experience",
      "createdAt": "2024-01-15T08:00:00.000Z",
      "updatedAt": "2025-01-15T10:00:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 25,
    "pages": 3,
    "hasNext": true,
    "hasPrev": false
  }
}
```

---

### POST /users

Create a new user account (Admin only).

#### Request

**URL**: `POST /users`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Required Permissions**: PROJECT_MANAGER or TEAM_LEAD

**Body Parameters**:

| Parameter | Type | Required | Description | Constraints |
|-----------|------|----------|-------------|-------------|
| `name` | string | ✅ Yes | User's full name | Max 100 characters |
| `email` | string | ✅ Yes | User's email address | Valid email, unique |
| `role` | string | ✅ Yes | User's role | Valid role enum |
| `department` | string | ✅ Yes | User's department | Valid department enum |
| `avatar` | string | ❌ No | Profile picture URL | Valid URL |
| `timezone` | string | ❌ No | User's timezone | Default: America/New_York |
| `workingHours` | object | ❌ No | Working hours | `{start, end}` format |
| `skills` | array | ❌ No | User's skills | Array of strings |
| `workload` | number | ❌ No | Current workload | 0-60 |
| `capacity` | number | ❌ No | Weekly capacity | 10-60 |
| `phone` | string | ❌ No | Phone number | Any format |
| `joinDate` | string | ❌ No | Employment start date | ISO date |
| `bio` | string | ❌ No | Biography | Max 500 characters |

#### Example Request

```bash
curl -X POST http://localhost:3000/users \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Smith",
    "email": "jane.smith@example.com",
    "role": "designer",
    "department": "Design",
    "skills": ["Figma", "Adobe XD", "Sketch"],
    "workload": 30,
    "capacity": 40,
    "timezone": "America/Los_Angeles",
    "bio": "UI/UX Designer with creative vision"
  }'
```

#### Response

**Success (201 Created)**:
```json
{
  "id": "660f9500-f30c-52e5-b827-557766551111",
  "name": "Jane Smith",
  "email": "jane.smith@example.com",
  "role": "designer",
  "department": "Design",
  "avatar": null,
  "isOnline": false,
  "lastSeen": null,
  "timezone": "America/Los_Angeles",
  "workingHours": null,
  "skills": ["Figma", "Adobe XD", "Sketch"],
  "currentTasks": [],
  "workload": 30,
  "capacity": 40,
  "phone": null,
  "joinDate": null,
  "bio": "UI/UX Designer with creative vision",
  "createdAt": "2025-01-15T10:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

---

### GET /users/me

Get the current authenticated user's detailed profile.

#### Request

**URL**: `GET /users/me`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

#### Example Request

```bash
curl -X GET http://localhost:3000/users/me \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "developer",
  "department": "Engineering",
  "avatar": "https://example.com/avatars/john.jpg",
  "isOnline": true,
  "lastSeen": "2025-01-15T10:00:00.000Z",
  "timezone": "America/New_York",
  "workingHours": {
    "start": "09:00",
    "end": "17:00"
  },
  "skills": ["JavaScript", "TypeScript", "React", "Node.js"],
  "currentTasks": [1, 2, 3],
  "workload": 35,
  "capacity": 40,
  "phone": "+1234567890",
  "joinDate": "2024-01-15",
  "bio": "Full-stack developer with 5 years experience",
  "ownedProjects": [
    {
      "id": 1,
      "name": "E-commerce Platform",
      "status": "active",
      "progress": 45
    }
  ],
  "teams": [
    {
      "id": 1,
      "name": "Frontend Team",
      "department": "Engineering",
      "role": "member"
    }
  ],
  "assignedTasks": [
    {
      "id": 1,
      "title": "Implement authentication",
      "status": "in-progress",
      "priority": "high",
      "dueDate": "2025-01-20"
    }
  ],
  "createdAt": "2024-01-15T08:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

---

### PATCH /users/me

Update the current user's profile information.

#### Request

**URL**: `PATCH /users/me`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Body Parameters**: Any updatable user fields (same as POST /users except email and role)

#### Example Request

```bash
curl -X PATCH http://localhost:3000/users/me \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe Sr.",
    "bio": "Senior Full-stack Developer with 6 years experience",
    "skills": ["JavaScript", "TypeScript", "React", "Node.js", "Docker"],
    "workingHours": {
      "start": "08:30",
      "end": "16:30"
    }
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe Sr.",
  "email": "john.doe@example.com",
  "role": "developer",
  "department": "Engineering",
  "bio": "Senior Full-stack Developer with 6 years experience",
  "skills": ["JavaScript", "TypeScript", "React", "Node.js", "Docker"],
  "workingHours": {
    "start": "08:30",
    "end": "16:30"
  },
  "updatedAt": "2025-01-15T11:00:00.000Z"
}
```

---

### GET /users/:id

Get detailed information about a specific user by ID.

#### Request

**URL**: `GET /users/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | ✅ Yes | User UUID |

#### Example Request

```bash
curl -X GET http://localhost:3000/users/550e8400-e29b-41d4-a716-446655440000 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "developer",
  "department": "Engineering",
  "avatar": "https://example.com/avatars/john.jpg",
  "isOnline": true,
  "lastSeen": "2025-01-15T10:00:00.000Z",
  "timezone": "America/New_York",
  "workingHours": {
    "start": "09:00",
    "end": "17:00"
  },
  "skills": ["JavaScript", "TypeScript", "React", "Node.js"],
  "workload": 35,
  "capacity": 40,
  "bio": "Full-stack developer with 5 years experience",
  "ownedProjects": [...],
  "teams": [...],
  "assignedTasks": [...],
  "createdAt": "2024-01-15T08:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "User with ID 550e8400-e29b-41d4-a716-446655440000 not found",
  "error": "Not Found"
}
```

---

### PATCH /users/:id

Update a specific user's information (Admin or own profile only).

#### Request

**URL**: `PATCH /users/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Required Permissions**: PROJECT_MANAGER, TEAM_LEAD, or own profile

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | ✅ Yes | User UUID |

**Body Parameters**: Any updatable user fields

#### Example Request

```bash
curl -X PATCH http://localhost:3000/users/550e8400-e29b-41d4-a716-446655440000 \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "role": "team_lead",
    "workload": 45,
    "bio": "Promoted to Team Lead"
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "team_lead",
  "department": "Engineering",
  "workload": 45,
  "bio": "Promoted to Team Lead",
  "updatedAt": "2025-01-15T11:30:00.000Z"
}
```

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions",
  "error": "Forbidden"
}
```

---

### DELETE /users/:id

Delete a user account (Project Manager only).

#### Request

**URL**: `DELETE /users/{id}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: PROJECT_MANAGER only

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | ✅ Yes | User UUID |

#### Example Request

```bash
curl -X DELETE http://localhost:3000/users/550e8400-e29b-41d4-a716-446655440000 \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (204 No Content)**:
No response body

**Error (403 Forbidden)**:
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions",
  "error": "Forbidden"
}
```

---

### GET /users/email/:email

Find a user by their email address (Admin only).

#### Request

**URL**: `GET /users/email/{email}`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

**Required Permissions**: PROJECT_MANAGER or TEAM_LEAD

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `email` | string | ✅ Yes | User email address |

#### Example Request

```bash
curl -X GET http://localhost:3000/users/email/john.doe@example.com \
  -H "Authorization: Bearer <token>"
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "role": "developer",
  "department": "Engineering",
  "isOnline": true,
  "createdAt": "2024-01-15T08:00:00.000Z"
}
```

**Error (404 Not Found)**:
```json
{
  "statusCode": 404,
  "message": "User with email john.doe@example.com not found",
  "error": "Not Found"
}
```

---

### PATCH /users/:id/online-status

Update a user's online status.

#### Request

**URL**: `PATCH /users/{id}/online-status`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Path Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | ✅ Yes | User UUID |

**Body Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `isOnline` | boolean | ✅ Yes | Online status |

#### Example Request

```bash
curl -X PATCH http://localhost:3000/users/550e8400-e29b-41d4-a716-446655440000/online-status \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "isOnline": false
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "John Doe",
  "email": "john.doe@example.com",
  "isOnline": false,
  "lastSeen": "2025-01-15T11:45:00.000Z",
  "updatedAt": "2025-01-15T11:45:00.000Z"
}
```

---

## 💡 Usage Examples

### JavaScript/Frontend Integration

#### User Service Class

```javascript
class UserService {
  constructor(baseUrl = 'http://localhost:3000', token = null) {
    this.baseUrl = `${baseUrl}/users`;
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

  async getAllUsers(params = {}) {
    const queryString = new URLSearchParams(params).toString();
    const url = queryString ? `${this.baseUrl}?${queryString}` : this.baseUrl;
    
    const response = await fetch(url, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      throw new Error(`Failed to fetch users: ${response.statusText}`);
    }

    return await response.json();
  }

  async getCurrentUser() {
    const response = await fetch(`${this.baseUrl}/me`, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      throw new Error(`Failed to fetch current user: ${response.statusText}`);
    }

    return await response.json();
  }

  async getUserById(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'GET',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      if (response.status === 404) {
        throw new Error('User not found');
      }
      throw new Error(`Failed to fetch user: ${response.statusText}`);
    }

    return await response.json();
  }

  async createUser(userData) {
    const response = await fetch(this.baseUrl, {
      method: 'POST',
      headers: this.getHeaders(),
      body: JSON.stringify(userData)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to create user');
    }

    return await response.json();
  }

  async updateCurrentUser(updates) {
    const response = await fetch(`${this.baseUrl}/me`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify(updates)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update profile');
    }

    return await response.json();
  }

  async updateUser(id, updates) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify(updates)
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update user');
    }

    return await response.json();
  }

  async deleteUser(id) {
    const response = await fetch(`${this.baseUrl}/${id}`, {
      method: 'DELETE',
      headers: this.getHeaders()
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to delete user');
    }

    return true;
  }

  async updateOnlineStatus(id, isOnline) {
    const response = await fetch(`${this.baseUrl}/${id}/online-status`, {
      method: 'PATCH',
      headers: this.getHeaders(),
      body: JSON.stringify({ isOnline })
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message || 'Failed to update online status');
    }

    return await response.json();
  }

  async searchUsers(query, filters = {}) {
    const params = { search: query, ...filters };
    return this.getAllUsers(params);
  }

  async getUsersByDepartment(department) {
    return this.getAllUsers({ department });
  }

  async getUsersByRole(role) {
    return this.getAllUsers({ role });
  }

  async getOnlineUsers() {
    return this.getAllUsers({ isOnline: true });
  }
}

// Usage Examples
const userService = new UserService('http://localhost:3000', 'your-jwt-token');

// Get all users with pagination
const users = await userService.getAllUsers({ page: 1, limit: 10 });

// Search for developers
const developers = await userService.getUsersByRole('developer');

// Get current user profile
const profile = await userService.getCurrentUser();

// Update current user profile
const updatedProfile = await userService.updateCurrentUser({
  bio: 'Updated bio',
  skills: ['JavaScript', 'React', 'Node.js', 'Docker']
});

// Create new user (admin only)
const newUser = await userService.createUser({
  name: 'Alice Johnson',
  email: 'alice@example.com',
  role: 'designer',
  department: 'Design'
});
```

#### React Hook for User Management

```javascript
import { useState, useEffect } from 'react';

export const useUsers = (token) => {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  const userService = new UserService('http://localhost:3000', token);

  const fetchUsers = async (params = {}) => {
    try {
      setLoading(true);
      const response = await userService.getAllUsers(params);
      setUsers(response.data || response);
      setError(null);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  };

  const createUser = async (userData) => {
    try {
      const newUser = await userService.createUser(userData);
      setUsers(prev => [...prev, newUser]);
      return newUser;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateUser = async (id, updates) => {
    try {
      const updatedUser = await userService.updateUser(id, updates);
      setUsers(prev => prev.map(user => 
        user.id === id ? { ...user, ...updatedUser } : user
      ));
      return updatedUser;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const deleteUser = async (id) => {
    try {
      await userService.deleteUser(id);
      setUsers(prev => prev.filter(user => user.id !== id));
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  useEffect(() => {
    if (token) {
      fetchUsers();
    }
  }, [token]);

  return {
    users,
    loading,
    error,
    fetchUsers,
    createUser,
    updateUser,
    deleteUser,
    refetch: fetchUsers
  };
};

// Usage in React component
function UserManagement() {
  const { token } = useAuth();
  const { users, loading, error, createUser, updateUser, deleteUser } = useUsers(token);

  if (loading) return <div>Loading users...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <h2>User Management</h2>
      {users.map(user => (
        <div key={user.id}>
          <h3>{user.name}</h3>
          <p>{user.email} - {user.role}</p>
          <button onClick={() => updateUser(user.id, { isOnline: !user.isOnline })}>
            Toggle Online Status
          </button>
          <button onClick={() => deleteUser(user.id)}>
            Delete User
          </button>
        </div>
      ))}
    </div>
  );
}
```

### Python Integration

```python
import requests
from typing import Optional, Dict, List, Any

class UserService:
    def __init__(self, base_url: str = "http://localhost:3000", token: Optional[str] = None):
        self.base_url = f"{base_url}/users"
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
    
    def get_all_users(self, **params) -> Dict[str, Any]:
        """Get all users with optional filtering"""
        response = requests.get(
            self.base_url,
            headers=self._get_headers(),
            params=params
        )
        response.raise_for_status()
        return response.json()
    
    def get_current_user(self) -> Dict[str, Any]:
        """Get current user profile"""
        response = requests.get(
            f"{self.base_url}/me",
            headers=self._get_headers()
        )
        response.raise_for_status()
        return response.json()
    
    def get_user_by_id(self, user_id: str) -> Dict[str, Any]:
        """Get user by ID"""
        response = requests.get(
            f"{self.base_url}/{user_id}",
            headers=self._get_headers()
        )
        response.raise_for_status()
        return response.json()
    
    def create_user(self, user_data: Dict[str, Any]) -> Dict[str, Any]:
        """Create new user (admin only)"""
        response = requests.post(
            self.base_url,
            headers=self._get_headers(),
            json=user_data
        )
        response.raise_for_status()
        return response.json()
    
    def update_current_user(self, updates: Dict[str, Any]) -> Dict[str, Any]:
        """Update current user profile"""
        response = requests.patch(
            f"{self.base_url}/me",
            headers=self._get_headers(),
            json=updates
        )
        response.raise_for_status()
        return response.json()
    
    def update_user(self, user_id: str, updates: Dict[str, Any]) -> Dict[str, Any]:
        """Update user by ID"""
        response = requests.patch(
            f"{self.base_url}/{user_id}",
            headers=self._get_headers(),
            json=updates
        )
        response.raise_for_status()
        return response.json()
    
    def delete_user(self, user_id: str) -> bool:
        """Delete user by ID"""
        response = requests.delete(
            f"{self.base_url}/{user_id}",
            headers=self._get_headers()
        )
        response.raise_for_status()
        return True
    
    def search_users(self, query: str, **filters) -> Dict[str, Any]:
        """Search users"""
        params = {"search": query, **filters}
        return self.get_all_users(**params)
    
    def get_users_by_department(self, department: str) -> Dict[str, Any]:
        """Get users by department"""
        return self.get_all_users(department=department)
    
    def get_users_by_role(self, role: str) -> Dict[str, Any]:
        """Get users by role"""
        return self.get_all_users(role=role)

# Usage Example
user_service = UserService("http://localhost:3000", "your-jwt-token")

# Get all developers
developers = user_service.get_users_by_role("developer")

# Create new user
new_user = user_service.create_user({
    "name": "Bob Wilson",
    "email": "bob@example.com",
    "role": "qa_tester",
    "department": "QA"
})

# Update current user
profile = user_service.update_current_user({
    "bio": "Updated bio from Python",
    "skills": ["Python", "Django", "PostgreSQL"]
})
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
      "field": "email",
      "message": "Email must be a valid email address"
    },
    {
      "field": "role",
      "message": "Role must be one of: developer, designer, qa_tester, team_lead, project_manager, mobile_lead"
    }
  ]
}
```

#### Permission Errors (403)
```json
{
  "statusCode": 403,
  "message": "Insufficient permissions",
  "error": "Forbidden"
}
```

#### User Not Found (404)
```json
{
  "statusCode": 404,
  "message": "User with ID 550e8400-e29b-41d4-a716-446655440000 not found",
  "error": "Not Found"
}
```

#### Email Already Exists (409)
```json
{
  "statusCode": 409,
  "message": "User with this email already exists",
  "error": "Conflict"
}
```

## 🔒 Permissions & Security

### Role-Based Access Control

| Action | PROJECT_MANAGER | TEAM_LEAD | Others |
|--------|----------------|-----------|---------|
| **View all users** | ✅ | ✅ | ✅ |
| **Create users** | ✅ | ✅ | ❌ |
| **Update any user** | ✅ | ✅ | Own only |
| **Delete users** | ✅ | ❌ | ❌ |
| **Find by email** | ✅ | ✅ | ❌ |
| **Update online status** | ✅ | ✅ | ✅ |

### Security Best Practices

1. **Authentication Required**: All endpoints require valid JWT token
2. **Role Validation**: Server validates user roles for admin operations
3. **Input Sanitization**: All inputs are validated and sanitized
4. **Email Uniqueness**: Email addresses must be unique across users
5. **Sensitive Data**: Passwords are never returned in responses
6. **Rate Limiting**: API calls are rate-limited to prevent abuse

---

## 📚 Related Documentation

- **[🔐 Authentication Endpoints](Authentication-Endpoints)** - User authentication
- **[👥 User Roles & Permissions](User-Roles-Permissions)** - RBAC system
- **[📁 Project Management](Project-Management-Endpoints)** - Project operations
- **[📮 Postman Collection](Postman-Collection)** - API testing

## 🚀 Next Steps

1. **[📁 Explore Project Management](Project-Management-Endpoints)** - Project lifecycle
2. **[📝 Learn Task Management](Task-Management-Endpoints)** - Task operations
3. **[👥 Understand Team Management](Team-Management-Endpoints)** - Team coordination
4. **[🧪 Test with Postman](Postman-Collection)** - Interactive testing

---

**👤 You're now ready to manage users with the RANWIP API! 🚀**