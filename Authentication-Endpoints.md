<html><head></head><body><h1>🔐 Authentication Endpoints</h1>
<p>Detailed documentation for all authentication-related API endpoints in the RANWIP Project Management API.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="#-overview">🎯 Overview</a></li>
<li><a href="#-endpoint-summary">🔗 Endpoint Summary</a></li>
<li><a href="#-detailed-endpoints">📝 Detailed Endpoints</a></li>
<li><a href="#-usage-examples">💡 Usage Examples</a></li>
<li><a href="#%EF%B8%8F-error-handling">⚠️ Error Handling</a></li>
<li><a href="#%EF%B8%8F-security-considerations">🛡️ Security Considerations</a></li>
</ul>
<h2>🎯 Overview</h2>
<p>The authentication system provides secure access to the RANWIP API using JWT (JSON Web Tokens). All authentication endpoints handle user registration, login, token management, and profile operations.</p>
<h3>Base URL</h3>
<pre><code>{base_url}/auth
</code></pre>
<h3>Authentication Flow</h3>
<ol>
<li><strong>Register</strong> → Create new user account</li>
<li><strong>Login</strong> → Authenticate and receive JWT token</li>
<li><strong>Use Token</strong> → Include in Authorization header for protected endpoints</li>
<li><strong>Refresh</strong> → Renew token before expiration</li>
<li><strong>Logout</strong> → Invalidate token and clear session</li>
</ol>
<h2>🔗 Endpoint Summary</h2>

Endpoint | Method | Auth Required | Description
-- | -- | -- | --
POST /auth/register | POST | ❌ No | Register new user
POST /auth/login | POST | ❌ No | User login
POST /auth/logout | POST | ✅ Yes | User logout
GET /auth/profile | GET | ✅ Yes | Get current user profile
POST /auth/refresh | POST | ✅ Yes | Refresh JWT token
GET /auth/verify | GET | ✅ Yes | Verify token validity
PATCH /auth/change-password | PATCH | ✅ Yes | Change user password


<h4>Example Request</h4>
<pre><code class="language-bash">curl -X PATCH http://localhost:3000/auth/change-password \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{
    "currentPassword": "SecurePass123!",
    "newPassword": "NewSecurePass456!"
  }'
</code></pre>
<h4>Response</h4>
<p><strong>Success (200 OK)</strong>:</p>
<pre><code class="language-json">{
  "message": "Password changed successfully"
}
</code></pre>
<p><strong>Error (401 Unauthorized)</strong>:</p>
<pre><code class="language-json">{
  "statusCode": 401,
  "message": "Current password is incorrect",
  "error": "Unauthorized"
}
</code></pre>
<p><strong>Error (400 Bad Request)</strong>:</p>
<pre><code class="language-json">{
  "statusCode": 400,
  "message": "Validation failed",
  "error": "Bad Request",
  "details": [
    {
      "field": "newPassword",
      "message": "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character"
    }
  ]
}
</code></pre>
<hr>
<h2>💡 Usage Examples</h2>
<h3>JavaScript/Frontend Integration</h3>
<h4>Authentication Service</h4>
<pre><code class="language-javascript">class AuthService {
  constructor() {
    this.baseUrl = 'http://localhost:3000/auth';
    this.token = localStorage.getItem('token');
  }

  async register(userData) {
    const response = await fetch(`${this.baseUrl}/register`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message);
    }

    const data = await response.json();
    this.token = data.token;
    localStorage.setItem('token', data.token);
    return data;
  }

  async login(email, password) {
    const response = await fetch(`${this.baseUrl}/login`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ email, password }),
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message);
    }

    const data = await response.json();
    this.token = data.token;
    localStorage.setItem('token', data.token);
    return data;
  }

  async logout() {
    if (!this.token) return;

    await fetch(`${this.baseUrl}/logout`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    this.token = null;
    localStorage.removeItem('token');
  }

  async getProfile() {
    if (!this.token) throw new Error('No token available');

    const response = await fetch(`${this.baseUrl}/profile`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    if (!response.ok) {
      if (response.status === 401) {
        this.logout();
        throw new Error('Session expired');
      }
      const error = await response.json();
      throw new Error(error.message);
    }

    return await response.json();
  }

  async refreshToken() {
    if (!this.token) throw new Error('No token to refresh');

    const response = await fetch(`${this.baseUrl}/refresh`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    if (response.ok) {
      const data = await response.json();
      this.token = data.token;
      localStorage.setItem('token', data.token);
      return data.token;
    } else {
      this.logout();
      throw new Error('Token refresh failed');
    }
  }

  isAuthenticated() {
    return !!this.token;
  }

  getToken() {
    return this.token;
  }
}

// Usage
const auth = new AuthService();

// Register
try {
  const result = await auth.register({
    name: 'John Doe',
    email: 'john@example.com',
    password: 'SecurePass123!',
    role: 'developer',
    department: 'Engineering'
  });
  console.log('Registration successful:', result.user);
} catch (error) {
  console.error('Registration failed:', error.message);
}

// Login
try {
  const result = await auth.login('john@example.com', 'SecurePass123!');
  console.log('Login successful:', result.user);
} catch (error) {
  console.error('Login failed:', error.message);
}
</code></pre>
<h4>React Hook Example</h4>
<pre><code class="language-javascript">import { useState, useEffect, createContext, useContext } from 'react';

const AuthContext = createContext();

export const useAuth = () =&gt; {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};

export const AuthProvider = ({ children }) =&gt; {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [loading, setLoading] = useState(true);

  useEffect(() =&gt; {
    if (token) {
      verifyToken();
    } else {
      setLoading(false);
    }
  }, [token]);

  const verifyToken = async () =&gt; {
    try {
      const response = await fetch('/auth/verify', {
        headers: { Authorization: `Bearer ${token}` }
      });
      
      if (response.ok) {
        const data = await response.json();
        setUser(data.user);
      } else {
        logout();
      }
    } catch (error) {
      logout();
    } finally {
      setLoading(false);
    }
  };

  const login = async (email, password) =&gt; {
    const response = await fetch('/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    });

    if (response.ok) {
      const data = await response.json();
      setToken(data.token);
      setUser(data.user);
      localStorage.setItem('token', data.token);
      return true;
    }
    
    return false;
  };

  const logout = () =&gt; {
    setToken(null);
    setUser(null);
    localStorage.removeItem('token');
  };

  return (
    &lt;AuthContext.Provider value={{ user, token, login, logout, loading }}&gt;
      {children}
    &lt;/AuthContext.Provider&gt;
  );
};
</code></pre>
<h3>Python Integration</h3>
<pre><code class="language-python">import requests
import json
from typing import Optional, Dict, Any

class AuthService:
    def __init__(self, base_url: str = "http://localhost:3000"):
        self.base_url = f"{base_url}/auth"
        self.token: Optional[str] = None
        
    def register(self, user_data: Dict[str, Any]) -&gt; Dict[str, Any]:
        """Register a new user"""
        response = requests.post(
            f"{self.base_url}/register",
            json=user_data,
            headers={"Content-Type": "application/json"}
        )
        
        if response.status_code == 201:
            data = response.json()
            self.token = data["token"]
            return data
        else:
            raise Exception(f"Registration failed: {response.json()}")
    
    def login(self, email: str, password: str) -&gt; Dict[str, Any]:
        """Login user"""
        response = requests.post(
            f"{self.base_url}/login",
            json={"email": email, "password": password},
            headers={"Content-Type": "application/json"}
        )
        
        if response.status_code == 200:
            data = response.json()
            self.token = data["token"]
            return data
        else:
            raise Exception(f"Login failed: {response.json()}")
    
    def get_profile(self) -&gt; Dict[str, Any]:
        """Get current user profile"""
        if not self.token:
            raise Exception("No token available")
            
        response = requests.get(
            f"{self.base_url}/profile",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        
        if response.status_code == 200:
            return response.json()
        else:
            raise Exception(f"Failed to get profile: {response.json()}")
    
    def logout(self) -&gt; bool:
        """Logout user"""
        if not self.token:
            return True
            
        response = requests.post(
            f"{self.base_url}/logout",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        
        if response.status_code == 200:
            self.token = None
            return True
        else:
            return False

# Usage
auth = AuthService()

# Register
try:
    result = auth.register({
        "name": "John Doe",
        "email": "john@example.com",
        "password": "SecurePass123!",
        "role": "developer",
        "department": "Engineering"
    })
    print("Registration successful:", result["user"])
except Exception as e:
    print("Registration failed:", str(e))

# Login
try:
    result = auth.login("john@example.com", "SecurePass123!")
    print("Login successful:", result["user"])
except Exception as e:
    print("Login failed:", str(e))
</code></pre>
<h2>⚠️ Error Handling</h2>
<h3>Common Error Responses</h3>
<h4>Validation Errors (400)</h4>
<pre><code class="language-json">{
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
</code></pre>
<h4>Authentication Errors (401)</h4>
<pre><code class="language-json">{
  "statusCode": 401,
  "message": "Invalid credentials",
  "error": "Unauthorized"
}
</code></pre>
<h4>User Already Exists (409)</h4>
<pre><code class="language-json">{
  "statusCode": 409,
  "message": "User with this email already exists",
  "error": "Conflict"
}
</code></pre>
<h3>Error Handling Best Practices</h3>
<ol>
<li><strong>Always check HTTP status codes</strong></li>
<li><strong>Parse error response for details</strong></li>
<li><strong>Handle token expiration gracefully</strong></li>
<li><strong>Implement retry logic for network errors</strong></li>
<li><strong>Show user-friendly error messages</strong></li>
</ol>
<h2>🛡️ Security Considerations</h2>
<h3>Password Requirements</h3>
<ul>
<li><strong>Minimum length</strong>: 8 characters</li>
<li><strong>Must contain</strong>: uppercase, lowercase, number, special character</li>
<li><strong>Pattern</strong>: <code>/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&amp;])[A-Za-z\d@$!%*?&amp;]/</code></li>
</ul>
<h3>JWT Token Security</h3>
<ul>
<li><strong>Expiration</strong>: 24 hours (configurable)</li>
<li><strong>Storage</strong>: Use secure storage (httpOnly cookies recommended for web)</li>
<li><strong>Transmission</strong>: Always use HTTPS in production</li>
<li><strong>Validation</strong>: Verify signature and expiration on each request</li>
</ul>
<h3>Best Practices</h3>
<ol>
<li><strong>Store tokens securely</strong> (avoid localStorage for sensitive data)</li>
<li><strong>Implement token refresh</strong> before expiration</li>
<li><strong>Use HTTPS</strong> in production</li>
<li><strong>Implement rate limiting</strong> on auth endpoints</li>
<li><strong>Log authentication events</strong> for security monitoring</li>
<li><strong>Validate all inputs</strong> on both client and server</li>
<li><strong>Use strong JWT secrets</strong> (minimum 256 bits)</li>
</ol>
<hr>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>🔐 Authentication Overview</a></strong> - High-level auth concepts</li>
<li><strong><a>👥 User Roles &amp; Permissions</a></strong> - RBAC system details</li>
<li><strong><a>🛡️ Security Best Practices</a></strong> - Production security</li>
<li><strong><a>📮 Postman Collection</a></strong> - Ready-to-use API tests</li>
</ul>
<h2>🚀 Next Steps</h2>
<ol>
<li><strong><a>👤 Explore User Management</a></strong> - User CRUD operations</li>
<li><strong><a>📁 Learn Project Management</a></strong> - Project lifecycle</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Interactive testing</li>
<li><strong><a>🛡️ Implement Security</a></strong> - Production readiness</li>
</ol>
<hr>
<p><strong>🔐 You're now ready to authenticate with the RANWIP API! 🚀</strong></p></body></html># 🔐 Authentication Endpoints

Detailed documentation for all authentication-related API endpoints in the RANWIP Project Management API.

## 📋 Table of Contents

- [[🎯 Overview](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-overview)](#-overview)
- [[🔗 Endpoint Summary](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-endpoint-summary)](#-endpoint-summary)
- [[📝 Detailed Endpoints](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-detailed-endpoints)](#-detailed-endpoints)
- [[💡 Usage Examples](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-usage-examples)](#-usage-examples)
- [[⚠️ Error Handling](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-error-handling)](#️-error-handling)
- [[🛡️ Security Considerations](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-security-considerations)](#️-security-considerations)

## 🎯 Overview

The authentication system provides secure access to the RANWIP API using JWT (JSON Web Tokens). All authentication endpoints handle user registration, login, token management, and profile operations.

### Base URL
```
{base_url}/auth
```

### Authentication Flow
1. **Register** → Create new user account
2. **Login** → Authenticate and receive JWT token
3. **Use Token** → Include in Authorization header for protected endpoints
4. **Refresh** → Renew token before expiration
5. **Logout** → Invalidate token and clear session

## 🔗 Endpoint Summary

| Endpoint | Method | Auth Required | Description |
|----------|--------|---------------|-------------|
| [[POST /auth/register](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-authregister)](#post-authregister) | POST | ❌ No | Register new user |
| [[POST /auth/login](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-authlogin)](#post-authlogin) | POST | ❌ No | User login |
| [[POST /auth/logout](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-authlogout)](#post-authlogout) | POST | ✅ Yes | User logout |
| [[GET /auth/profile](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-authprofile)](#get-authprofile) | GET | ✅ Yes | Get current user profile |
| [[POST /auth/refresh](https://github.com/mohsenGhalem/project-management-api/wiki/_new#post-authrefresh)](#post-authrefresh) | POST | ✅ Yes | Refresh JWT token |
| [[GET /auth/verify](https://github.com/mohsenGhalem/project-management-api/wiki/_new#get-authverify)](#get-authverify) | GET | ✅ Yes | Verify token validity |
| [[PATCH /auth/change-password](https://github.com/mohsenGhalem/project-management-api/wiki/_new#patch-authchange-password)](#patch-authchange-password) | PATCH | ✅ Yes | Change user password |

---

## 📝 Detailed Endpoints

### POST /auth/register

Register a new user account and receive a JWT token.

#### Request

**URL**: `POST /auth/register`

**Headers**:
```http
Content-Type: application/json
```

**Body Parameters**:

| Parameter | Type | Required | Description | Constraints |
|-----------|------|----------|-------------|-------------|
| `name` | string | ✅ Yes | User's full name | Max 100 characters |
| `email` | string | ✅ Yes | User's email address | Valid email format, unique |
| `password` | string | ✅ Yes | User's password | Min 8 chars, mixed case, number, symbol |
| `role` | string | ✅ Yes | User's role | `developer`, `designer`, `qa_tester`, `team_lead`, `project_manager`, `mobile_lead` |
| `department` | string | ✅ Yes | User's department | `Engineering`, `Design`, `Product`, `QA`, `Marketing`, `Mobile` |
| `avatar` | string | ❌ No | Profile picture URL | Valid URL |
| `timezone` | string | ❌ No | User's timezone | Default: `America/New_York` |
| `workingHours` | object | ❌ No | Working hours | `{start: "09:00", end: "17:00"}` |
| `skills` | array | ❌ No | User's skills | Array of strings |
| `workload` | number | ❌ No | Current workload hours | 0-60 |
| `capacity` | number | ❌ No | Weekly capacity hours | 10-60 |
| `phone` | string | ❌ No | Phone number | Any format |
| `joinDate` | string | ❌ No | Employment start date | ISO date string |
| `bio` | string | ❌ No | User biography | Max 500 characters |

#### Example Request

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "SecurePass123!",
    "role": "developer",
    "department": "Engineering",
    "skills": ["JavaScript", "TypeScript", "React", "Node.js"],
    "workload": 40,
    "capacity": 40,
    "timezone": "America/New_York",
    "bio": "Full-stack developer with 5 years of experience"
  }'
```

#### Response

**Success (201 Created)**:
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering",
    "avatar": null,
    "isOnline": false,
    "timezone": "America/New_York",
    "workingHours": null,
    "skills": ["JavaScript", "TypeScript", "React", "Node.js"],
    "workload": 40,
    "capacity": 40,
    "phone": null,
    "joinDate": null,
    "bio": "Full-stack developer with 5 years of experience",
    "createdAt": "2025-01-15T10:00:00.000Z",
    "updatedAt": "2025-01-15T10:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI1NTBlODQwMC1lMjliLTQxZDQtYTcxNi00NDY2NTU0NDAwMDAiLCJlbWFpbCI6ImpvaG4uZG9lQGV4YW1wbGUuY29tIiwicm9sZSI6ImRldmVsb3BlciIsImlhdCI6MTY0MjY5NDQwMCwiZXhwIjoxNjQyNzgwODAwfQ.signature"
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
      "field": "email",
      "message": "Email must be a valid email address"
    },
    {
      "field": "password",
      "message": "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character"
    }
  ]
}
```

**Error (409 Conflict)**:
```json
{
  "statusCode": 409,
  "message": "User with this email already exists",
  "error": "Conflict"
}
```

---

### POST /auth/login

Authenticate user credentials and receive a JWT token.

#### Request

**URL**: `POST /auth/login`

**Headers**:
```http
Content-Type: application/json
```

**Body Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `email` | string | ✅ Yes | User's email address |
| `password` | string | ✅ Yes | User's password |

#### Example Request

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "SecurePass123!"
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering",
    "avatar": null,
    "isOnline": true,
    "lastSeen": "2025-01-15T10:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error (401 Unauthorized)**:
```json
{
  "statusCode": 401,
  "message": "Invalid credentials",
  "error": "Unauthorized"
}
```

---

### POST /auth/logout

Log out the current user and mark them as offline.

#### Request

**URL**: `POST /auth/logout`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

#### Example Request

```bash
curl -X POST http://localhost:3000/auth/logout \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

#### Response

**Success (200 OK)**:
```json
{
  "message": "Logged out successfully"
}
```

---

### GET /auth/profile

Get the current authenticated user's profile information.

#### Request

**URL**: `GET /auth/profile`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

#### Example Request

```bash
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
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
  "avatar": null,
  "isOnline": true,
  "lastSeen": "2025-01-15T10:00:00.000Z",
  "timezone": "America/New_York",
  "workingHours": {
    "start": "09:00",
    "end": "17:00"
  },
  "skills": ["JavaScript", "TypeScript", "React", "Node.js"],
  "currentTasks": [1, 2, 3],
  "workload": 40,
  "capacity": 40,
  "phone": "+1234567890",
  "joinDate": "2024-01-15",
  "bio": "Full-stack developer with 5 years of experience",
  "ownedProjects": [
    {
      "id": 1,
      "name": "E-commerce Platform",
      "status": "active"
    }
  ],
  "teams": [
    {
      "id": 1,
      "name": "Frontend Team",
      "department": "Engineering"
    }
  ],
  "assignedTasks": [
    {
      "id": 1,
      "title": "Implement authentication",
      "status": "in-progress",
      "priority": "high"
    }
  ],
  "createdAt": "2025-01-15T10:00:00.000Z",
  "updatedAt": "2025-01-15T10:00:00.000Z"
}
```

---

### POST /auth/refresh

Refresh the JWT token to extend the session.

#### Request

**URL**: `POST /auth/refresh`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

#### Example Request

```bash
curl -X POST http://localhost:3000/auth/refresh \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

#### Response

**Success (200 OK)**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.newTokenPayload.newSignature"
}
```

---

### GET /auth/verify

Verify the validity of the current JWT token.

#### Request

**URL**: `GET /auth/verify`

**Headers**:
```http
Authorization: Bearer <jwt_token>
```

#### Example Request

```bash
curl -X GET http://localhost:3000/auth/verify \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

#### Response

**Success (200 OK)**:
```json
{
  "valid": true,
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "john.doe@example.com",
    "name": "John Doe",
    "role": "developer",
    "department": "Engineering"
  }
}
```

**Error (401 Unauthorized)**:
```json
{
  "statusCode": 401,
  "message": "Invalid or expired token",
  "error": "Unauthorized"
}
```

---

### PATCH /auth/change-password

Change the current user's password.

#### Request

**URL**: `PATCH /auth/change-password`

**Headers**:
```http
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Body Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `currentPassword` | string | ✅ Yes | User's current password |
| `newPassword` | string | ✅ Yes | New password (must meet requirements) |

#### Example Request

```bash
curl -X PATCH http://localhost:3000/auth/change-password \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "Content-Type: application/json" \
  -d '{
    "currentPassword": "SecurePass123!",
    "newPassword": "NewSecurePass456!"
  }'
```

#### Response

**Success (200 OK)**:
```json
{
  "message": "Password changed successfully"
}
```

**Error (401 Unauthorized)**:
```json
{
  "statusCode": 401,
  "message": "Current password is incorrect",
  "error": "Unauthorized"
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
      "field": "newPassword",
      "message": "Password must contain at least one uppercase letter, one lowercase letter, one number, and one special character"
    }
  ]
}
```

---

## 💡 Usage Examples

### JavaScript/Frontend Integration

#### Authentication Service

```javascript
class AuthService {
  constructor() {
    this.baseUrl = 'http://localhost:3000/auth';
    this.token = localStorage.getItem('token');
  }

  async register(userData) {
    const response = await fetch(`${this.baseUrl}/register`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message);
    }

    const data = await response.json();
    this.token = data.token;
    localStorage.setItem('token', data.token);
    return data;
  }

  async login(email, password) {
    const response = await fetch(`${this.baseUrl}/login`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ email, password }),
    });

    if (!response.ok) {
      const error = await response.json();
      throw new Error(error.message);
    }

    const data = await response.json();
    this.token = data.token;
    localStorage.setItem('token', data.token);
    return data;
  }

  async logout() {
    if (!this.token) return;

    await fetch(`${this.baseUrl}/logout`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    this.token = null;
    localStorage.removeItem('token');
  }

  async getProfile() {
    if (!this.token) throw new Error('No token available');

    const response = await fetch(`${this.baseUrl}/profile`, {
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    if (!response.ok) {
      if (response.status === 401) {
        this.logout();
        throw new Error('Session expired');
      }
      const error = await response.json();
      throw new Error(error.message);
    }

    return await response.json();
  }

  async refreshToken() {
    if (!this.token) throw new Error('No token to refresh');

    const response = await fetch(`${this.baseUrl}/refresh`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${this.token}`,
      },
    });

    if (response.ok) {
      const data = await response.json();
      this.token = data.token;
      localStorage.setItem('token', data.token);
      return data.token;
    } else {
      this.logout();
      throw new Error('Token refresh failed');
    }
  }

  isAuthenticated() {
    return !!this.token;
  }

  getToken() {
    return this.token;
  }
}

// Usage
const auth = new AuthService();

// Register
try {
  const result = await auth.register({
    name: 'John Doe',
    email: 'john@example.com',
    password: 'SecurePass123!',
    role: 'developer',
    department: 'Engineering'
  });
  console.log('Registration successful:', result.user);
} catch (error) {
  console.error('Registration failed:', error.message);
}

// Login
try {
  const result = await auth.login('john@example.com', 'SecurePass123!');
  console.log('Login successful:', result.user);
} catch (error) {
  console.error('Login failed:', error.message);
}
```

#### React Hook Example

```javascript
import { useState, useEffect, createContext, useContext } from 'react';

const AuthContext = createContext();

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};

export const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    if (token) {
      verifyToken();
    } else {
      setLoading(false);
    }
  }, [token]);

  const verifyToken = async () => {
    try {
      const response = await fetch('/auth/verify', {
        headers: { Authorization: `Bearer ${token}` }
      });
      
      if (response.ok) {
        const data = await response.json();
        setUser(data.user);
      } else {
        logout();
      }
    } catch (error) {
      logout();
    } finally {
      setLoading(false);
    }
  };

  const login = async (email, password) => {
    const response = await fetch('/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    });

    if (response.ok) {
      const data = await response.json();
      setToken(data.token);
      setUser(data.user);
      localStorage.setItem('token', data.token);
      return true;
    }
    
    return false;
  };

  const logout = () => {
    setToken(null);
    setUser(null);
    localStorage.removeItem('token');
  };

  return (
    <AuthContext.Provider value={{ user, token, login, logout, loading }}>
      {children}
    </AuthContext.Provider>
  );
};
```

### Python Integration

```python
import requests
import json
from typing import Optional, Dict, Any

class AuthService:
    def __init__(self, base_url: str = "http://localhost:3000"):
        self.base_url = f"{base_url}/auth"
        self.token: Optional[str] = None
        
    def register(self, user_data: Dict[str, Any]) -> Dict[str, Any]:
        """Register a new user"""
        response = requests.post(
            f"{self.base_url}/register",
            json=user_data,
            headers={"Content-Type": "application/json"}
        )
        
        if response.status_code == 201:
            data = response.json()
            self.token = data["token"]
            return data
        else:
            raise Exception(f"Registration failed: {response.json()}")
    
    def login(self, email: str, password: str) -> Dict[str, Any]:
        """Login user"""
        response = requests.post(
            f"{self.base_url}/login",
            json={"email": email, "password": password},
            headers={"Content-Type": "application/json"}
        )
        
        if response.status_code == 200:
            data = response.json()
            self.token = data["token"]
            return data
        else:
            raise Exception(f"Login failed: {response.json()}")
    
    def get_profile(self) -> Dict[str, Any]:
        """Get current user profile"""
        if not self.token:
            raise Exception("No token available")
            
        response = requests.get(
            f"{self.base_url}/profile",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        
        if response.status_code == 200:
            return response.json()
        else:
            raise Exception(f"Failed to get profile: {response.json()}")
    
    def logout(self) -> bool:
        """Logout user"""
        if not self.token:
            return True
            
        response = requests.post(
            f"{self.base_url}/logout",
            headers={"Authorization": f"Bearer {self.token}"}
        )
        
        if response.status_code == 200:
            self.token = None
            return True
        else:
            return False

# Usage
auth = AuthService()

# Register
try:
    result = auth.register({
        "name": "John Doe",
        "email": "john@example.com",
        "password": "SecurePass123!",
        "role": "developer",
        "department": "Engineering"
    })
    print("Registration successful:", result["user"])
except Exception as e:
    print("Registration failed:", str(e))

# Login
try:
    result = auth.login("john@example.com", "SecurePass123!")
    print("Login successful:", result["user"])
except Exception as e:
    print("Login failed:", str(e))
```

## ⚠️ Error Handling

### Common Error Responses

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
  "message": "Invalid credentials",
  "error": "Unauthorized"
}
```

#### User Already Exists (409)
```json
{
  "statusCode": 409,
  "message": "User with this email already exists",
  "error": "Conflict"
}
```

### Error Handling Best Practices

1. **Always check HTTP status codes**
2. **Parse error response for details**
3. **Handle token expiration gracefully**
4. **Implement retry logic for network errors**
5. **Show user-friendly error messages**

## 🛡️ Security Considerations

### Password Requirements
- **Minimum length**: 8 characters
- **Must contain**: uppercase, lowercase, number, special character
- **Pattern**: `/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/`

### JWT Token Security
- **Expiration**: 24 hours (configurable)
- **Storage**: Use secure storage (httpOnly cookies recommended for web)
- **Transmission**: Always use HTTPS in production
- **Validation**: Verify signature and expiration on each request

### Best Practices
1. **Store tokens securely** (avoid localStorage for sensitive data)
2. **Implement token refresh** before expiration
3. **Use HTTPS** in production
4. **Implement rate limiting** on auth endpoints
5. **Log authentication events** for security monitoring
6. **Validate all inputs** on both client and server
7. **Use strong JWT secrets** (minimum 256 bits)

---

## 📚 Related Documentation

- **[🔐 Authentication Overview](Authentication-Overview)** - High-level auth concepts
- **[👥 User Roles & Permissions](User-Roles-Permissions)** - RBAC system details
- **[🛡️ Security Best Practices](Security-Best-Practices)** - Production security
- **[📮 Postman Collection](Postman-Collection)** - Ready-to-use API tests

## 🚀 Next Steps

1. **[👤 Explore User Management](User-Management-Endpoints)** - User CRUD operations
2. **[📁 Learn Project Management](Project-Management-Endpoints)** - Project lifecycle
3. **[🧪 Test with Postman](Postman-Collection)** - Interactive testing
4. **[🛡️ Implement Security](Security-Best-Practices)** - Production readiness

---

**🔐 You're now ready to authenticate with the RANWIP API! 🚀**