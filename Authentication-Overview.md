<html><head></head><body><h1>🔐 Authentication Overview</h1>
<p>Comprehensive guide to the RANWIP API authentication system, security features, and best practices.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="#-authentication-architecture">🎯 Authentication Architecture</a></li>
<li><a href="#-jwt-implementation">🎫 JWT Implementation</a></li>
<li><a href="#-user-roles--permissions">👥 User Roles &amp; Permissions</a></li>
<li><a href="#-security-features">🔒 Security Features</a></li>
<li><a href="#-quick-start">🚀 Quick Start</a></li>
<li><a href="#-authentication-flow">📡 Authentication Flow</a></li>
<li><a href="#%EF%B8%8F-security-best-practices">🛡️ Security Best Practices</a></li>
<li><a href="#-configuration">🔧 Configuration</a></li>
<li><a href="#-troubleshooting">🐛 Troubleshooting</a></li>
</ul>
<h2>🎯 Authentication Architecture</h2>
<p>The RANWIP API uses a robust, enterprise-grade authentication system built on industry standards:</p>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │    │   JWT Guard     │    │   Database      │
│                 │    │   (NestJS)      │    │   (PostgreSQL)  │
│                 │    │                 │    │                 │
│  1. Login       │───►│  2. Validate    │───►│  3. User Lookup │
│     Request     │    │     Credentials │    │                 │
│                 │    │                 │    │                 │
│  4. JWT Token   │◄───│  3. Generate    │◄───│  4. Return      │
│     Response    │    │     Token       │    │     User Data   │
│                 │    │                 │    │                 │
│  5. API Calls   │───►│  6. Verify      │    │                 │
│     with Token  │    │     Token       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
</code></pre>
<h3>Core Components</h3>
<h4>1. <strong>JWT (JSON Web Tokens)</strong></h4>
<ul>
<li>Stateless authentication</li>
<li>Configurable expiration</li>
<li>Secure token signing</li>
<li>Automatic token refresh</li>
</ul>
<h4>2. <strong>Passport.js Integration</strong></h4>
<ul>
<li>Local strategy for email/password</li>
<li>JWT strategy for token validation</li>
<li>Extensible for OAuth providers</li>
</ul>
<h4>3. <strong>Role-Based Access Control (RBAC)</strong></h4>
<ul>
<li>Six distinct user roles</li>
<li>Granular permissions</li>
<li>Route-level protection</li>
<li>Resource-based authorization</li>
</ul>
<h4>4. <strong>Password Security</strong></h4>
<ul>
<li>bcrypt hashing (12 salt rounds)</li>
<li>Strong password requirements</li>
<li>Secure password reset flow</li>
<li>Password change tracking</li>
</ul>
<h2>🎫 JWT Implementation</h2>
<h3>Token Structure</h3>
<pre><code class="language-json">{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-uuid-here",
    "email": "user@example.com",
    "role": "developer",
    "iat": 1642694400,
    "exp": 1642780800
  },
  "signature": "encrypted-signature"
}
</code></pre>
<h3>Token Lifecycle</h3>

Stage | Duration | Description
-- | -- | --
Generation | Instant | Created on successful authentication
Active | 24 hours (default) | Token is valid for API calls
Refresh | Available | Can be refreshed before expiration
Expiration | Configurable | Token becomes invalid
Revocation | On logout | Token is blacklisted (optional)


<h2>🔒 Security Features</h2>
<h3>1. Password Security</h3>
<h4>Requirements</h4>
<ul>
<li><strong>Minimum length</strong>: 8 characters</li>
<li><strong>Complexity</strong>: Must include:
<ul>
<li>At least one uppercase letter (A-Z)</li>
<li>At least one lowercase letter (a-z)</li>
<li>At least one number (0-9)</li>
<li>At least one special character (@$!%*?&amp;)</li>
</ul>
</li>
</ul>
<h4>Implementation</h4>
<pre><code class="language-typescript">// Password validation regex
/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&amp;])[A-Za-z\d@$!%*?&amp;]/

// bcrypt hashing with 12 salt rounds
const hashedPassword = await bcrypt.hash(password, 12);
</code></pre>
<h3>2. JWT Security</h3>
<h4>Token Protection</h4>
<ul>
<li><strong>Secret Key</strong>: Minimum 256-bit secret</li>
<li><strong>Algorithm</strong>: HS256 (HMAC SHA-256)</li>
<li><strong>Expiration</strong>: Configurable (default 24h)</li>
<li><strong>Issuer Validation</strong>: Prevents token reuse</li>
<li><strong>Audience Validation</strong>: Ensures intended recipient</li>
</ul>
<h4>Token Blacklisting (Optional)</h4>
<pre><code class="language-typescript">// Redis-based token blacklist
const blacklistedTokens = new Set();

// On logout
blacklistedTokens.add(tokenId);

// On token validation
if (blacklistedTokens.has(tokenId)) {
  throw new UnauthorizedException('Token revoked');
}
</code></pre>
<h3>3. Rate Limiting</h3>
<pre><code class="language-typescript">// Rate limiting configuration
@ApiRateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests from this IP',
})
</code></pre>
<h3>4. CORS Configuration</h3>
<pre><code class="language-typescript">// CORS settings
app.enableCors({
  origin: process.env.CORS_ORIGIN?.split(',') || ['http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
</code></pre>
<h2>🚀 Quick Start</h2>
<h3>1. Register a User</h3>
<pre><code class="language-bash">curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "SecurePass123!",
    "role": "developer",
    "department": "Engineering"
  }'
</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering",
    "isOnline": false,
    "createdAt": "2025-01-15T10:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
</code></pre>
<h3>2. Login</h3>
<pre><code class="language-bash">curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "SecurePass123!"
  }'
</code></pre>
<h3>3. Access Protected Endpoints</h3>
<pre><code class="language-bash"># Get current user profile
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Access projects
curl -X GET http://localhost:3000/projects \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
</code></pre>
<h2>📡 Authentication Flow</h2>
<h3>Registration Flow</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant C as Client
    participant A as Auth Controller
    participant S as Auth Service
    participant D as Database

    C-&gt;&gt;A: POST /auth/register
    A-&gt;&gt;S: register(userData)
    S-&gt;&gt;D: Check email exists
    D-&gt;&gt;S: Email available
    S-&gt;&gt;S: Hash password
    S-&gt;&gt;D: Create user
    D-&gt;&gt;S: User created
    S-&gt;&gt;S: Generate JWT
    S-&gt;&gt;A: Return user + token
    A-&gt;&gt;C: 201 Created + JWT
</code></pre>
<h3>Login Flow</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant C as Client
    participant A as Auth Controller
    participant S as Auth Service
    participant D as Database

    C-&gt;&gt;A: POST /auth/login
    A-&gt;&gt;S: login(credentials)
    S-&gt;&gt;D: Find user by email
    D-&gt;&gt;S: User data
    S-&gt;&gt;S: Verify password
    S-&gt;&gt;D: Update last seen
    S-&gt;&gt;S: Generate JWT
    S-&gt;&gt;A: Return user + token
    A-&gt;&gt;C: 200 OK + JWT
</code></pre>
<h3>Protected Request Flow</h3>
<pre><code class="language-mermaid">sequenceDiagram
    participant C as Client
    participant G as JWT Guard
    participant S as JWT Strategy
    participant D as Database

    C-&gt;&gt;G: API Request + JWT
    G-&gt;&gt;S: Validate token
    S-&gt;&gt;S: Verify signature
    S-&gt;&gt;D: Get user by ID
    D-&gt;&gt;S: User data
    S-&gt;&gt;G: User object
    G-&gt;&gt;C: Allow request
</code></pre>
<h2>🛡️ Security Best Practices</h2>
<h3>1. Environment Security</h3>
<pre><code class="language-env"># Use strong, unique JWT secret (minimum 32 characters)
JWT_SECRET=a-very-long-random-string-that-is-at-least-32-characters-long

# Short token expiration for production
JWT_EXPIRES_IN=1h

# Enable security features in production
NODE_ENV=production
HELMET_ENABLED=true
RATE_LIMIT_ENABLED=true
</code></pre>
<h3>2. Frontend Integration</h3>
<pre><code class="language-javascript">// Store JWT securely
localStorage.setItem('token', token); // For web apps
// OR use httpOnly cookies for better security

// Include token in requests
const response = await fetch('/api/projects', {
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});

// Handle token expiration
if (response.status === 401) {
  // Token expired, redirect to login
  window.location.href = '/login';
}
</code></pre>
<h3>3. Token Management</h3>
<pre><code class="language-javascript">// Refresh token before expiration
const refreshToken = async () =&gt; {
  const response = await fetch('/auth/refresh', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${currentToken}`
    }
  });
  
  if (response.ok) {
    const { token } = await response.json();
    localStorage.setItem('token', token);
    return token;
  }
  
  throw new Error('Token refresh failed');
};

// Auto-refresh mechanism
setInterval(refreshToken, 23 * 60 * 60 * 1000); // 23 hours
</code></pre>
<h2>🔧 Configuration</h2>
<h3>Environment Variables</h3>
<pre><code class="language-env"># JWT Configuration
JWT_SECRET=your-256-bit-secret-key
JWT_EXPIRES_IN=24h
JWT_ISSUER=ranwip-api
JWT_AUDIENCE=ranwip-client

# Password Configuration
PASSWORD_MIN_LENGTH=8
PASSWORD_REQUIRE_UPPERCASE=true
PASSWORD_REQUIRE_LOWERCASE=true
PASSWORD_REQUIRE_NUMBERS=true
PASSWORD_REQUIRE_SYMBOLS=true
BCRYPT_SALT_ROUNDS=12

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100
RATE_LIMIT_SKIP_SUCCESSFUL_REQUESTS=false

# CORS Configuration
CORS_ORIGIN=http://localhost:3000,https://your-frontend.com
CORS_CREDENTIALS=true

# Session Configuration (optional)
SESSION_SECRET=session-secret-key
SESSION_EXPIRY=3600000  # 1 hour
</code></pre>
<h3>Custom JWT Configuration</h3>
<pre><code class="language-typescript">// Custom JWT module configuration
@Module({
  imports: [
    JwtModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: async (configService: ConfigService) =&gt; ({
        secret: configService.get&lt;string&gt;('JWT_SECRET'),
        signOptions: {
          expiresIn: configService.get&lt;string&gt;('JWT_EXPIRES_IN', '24h'),
          issuer: configService.get&lt;string&gt;('JWT_ISSUER', 'ranwip-api'),
          audience: configService.get&lt;string&gt;('JWT_AUDIENCE', 'ranwip-client'),
          algorithm: 'HS256',
        },
        verifyOptions: {
          issuer: configService.get&lt;string&gt;('JWT_ISSUER', 'ranwip-api'),
          audience: configService.get&lt;string&gt;('JWT_AUDIENCE', 'ranwip-client'),
          algorithms: ['HS256'],
        },
      }),
    }),
  ],
})
export class AuthModule {}
</code></pre>
<h2>🐛 Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>1. "Unknown authentication strategy 'jwt'"</h4>
<p><strong>Cause</strong>: JWT strategy not properly registered
<strong>Solution</strong>:</p>
<pre><code class="language-typescript">// Ensure JwtStrategy is in providers array
@Module({
  providers: [AuthService, JwtStrategy, LocalStrategy],
  // ...
})
</code></pre>
<h4>2. "Unauthorized" on public endpoints</h4>
<p><strong>Cause</strong>: Global guard blocking public routes
<strong>Solution</strong>:</p>
<pre><code class="language-typescript">// Add @Public() decorator
@Post('register')
@Public()
async register(@Body() dto: RegisterDto) {
  // ...
}
</code></pre>
<h4>3. "Invalid token" errors</h4>
<p><strong>Cause</strong>: Token signature mismatch
<strong>Solution</strong>:</p>
<ul>
<li>Check JWT_SECRET consistency</li>
<li>Verify token hasn't expired</li>
<li>Ensure proper token format</li>
</ul>
<h4>4. Password validation failures</h4>
<p><strong>Cause</strong>: Password doesn't meet requirements
<strong>Solution</strong>:</p>
<pre><code class="language-typescript">// Check password requirements
const password = "SecurePass123!"; // Valid
const invalid = "weak"; // Invalid - too short, missing requirements
</code></pre>
<h3>Debug Commands</h3>
<pre><code class="language-bash"># Test JWT token generation
npm run jwt:test

# Validate environment variables
npm run env:validate

# Check authentication flow
npm run auth:debug

# Test password hashing
npm run password:test
</code></pre>
<h3>Logging Authentication Events</h3>
<pre><code class="language-typescript">// Enable authentication logging
@Injectable()
export class AuthService {
  private readonly logger = new Logger(AuthService.name);

  async login(loginDto: LoginDto) {
    this.logger.log(`Login attempt for email: ${loginDto.email}`);
    
    try {
      // Authentication logic
      this.logger.log(`Login successful for user: ${user.id}`);
    } catch (error) {
      this.logger.error(`Login failed for email: ${loginDto.email}`, error);
      throw error;
    }
  }
}
</code></pre>
<h2>📚 Related Documentation</h2>
<ul>
<li><strong><a>🎫 JWT Implementation</a></strong> - Deep dive into JWT</li>
<li><strong><a>👥 User Roles &amp; Permissions</a></strong> - Detailed RBAC guide</li>
<li><strong><a>🛡️ Security Best Practices</a></strong> - Production security</li>
<li><strong><a>📡 Authentication Endpoints</a></strong> - API reference</li>
<li><strong><a>🔧 Configuration Guide</a></strong> - Setup and customization</li>
</ul>
<h2>🎯 Next Steps</h2>
<ol>
<li><strong><a>📡 Explore Authentication Endpoints</a></strong> - Learn the API</li>
<li><strong><a>👥 Understand User Roles</a></strong> - Master permissions</li>
<li><strong><a>🧪 Test with Postman</a></strong> - Start testing</li>
<li><strong><a>🛡️ Implement Security</a></strong> - Secure your deployment</li>
<li><strong><a>🚀 Deploy to Production</a></strong> - Go live securely</li>
</ol>
<hr>
<p><strong>🔐 Your API is now secured with enterprise-grade authentication! 🚀</strong></p></body></html># 🔐 Authentication Overview

Comprehensive guide to the RANWIP API authentication system, security features, and best practices.

## 📋 Table of Contents

- [[🎯 Authentication Architecture](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-authentication-architecture)](#-authentication-architecture)
- [[🎫 JWT Implementation](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-jwt-implementation)](#-jwt-implementation)
- [[👥 User Roles & Permissions](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-user-roles--permissions)](#-user-roles--permissions)
- [[🔒 Security Features](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-security-features)](#-security-features)
- [[🚀 Quick Start](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-quick-start)](#-quick-start)
- [[📡 Authentication Flow](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-authentication-flow)](#-authentication-flow)
- [[🛡️ Security Best Practices](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-security-best-practices)](#️-security-best-practices)
- [[🔧 Configuration](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-configuration)](#-configuration)
- [[🐛 Troubleshooting](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-troubleshooting)](#-troubleshooting)

## 🎯 Authentication Architecture

The RANWIP API uses a robust, enterprise-grade authentication system built on industry standards:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │    │   JWT Guard     │    │   Database      │
│                 │    │   (NestJS)      │    │   (PostgreSQL)  │
│                 │    │                 │    │                 │
│  1. Login       │───►│  2. Validate    │───►│  3. User Lookup │
│     Request     │    │     Credentials │    │                 │
│                 │    │                 │    │                 │
│  4. JWT Token   │◄───│  3. Generate    │◄───│  4. Return      │
│     Response    │    │     Token       │    │     User Data   │
│                 │    │                 │    │                 │
│  5. API Calls   │───►│  6. Verify      │    │                 │
│     with Token  │    │     Token       │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### Core Components

#### 1. **JWT (JSON Web Tokens)**
- Stateless authentication
- Configurable expiration
- Secure token signing
- Automatic token refresh

#### 2. **Passport.js Integration**
- Local strategy for email/password
- JWT strategy for token validation
- Extensible for OAuth providers

#### 3. **Role-Based Access Control (RBAC)**
- Six distinct user roles
- Granular permissions
- Route-level protection
- Resource-based authorization

#### 4. **Password Security**
- bcrypt hashing (12 salt rounds)
- Strong password requirements
- Secure password reset flow
- Password change tracking

## 🎫 JWT Implementation

### Token Structure

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-uuid-here",
    "email": "user@example.com",
    "role": "developer",
    "iat": 1642694400,
    "exp": 1642780800
  },
  "signature": "encrypted-signature"
}
```

### Token Lifecycle

| Stage | Duration | Description |
|-------|----------|-------------|
| **Generation** | Instant | Created on successful authentication |
| **Active** | 24 hours (default) | Token is valid for API calls |
| **Refresh** | Available | Can be refreshed before expiration |
| **Expiration** | Configurable | Token becomes invalid |
| **Revocation** | On logout | Token is blacklisted (optional) |

### JWT Configuration

```typescript
// JWT Module Configuration
JwtModule.register({
  secret: process.env.JWT_SECRET,
  signOptions: { 
    expiresIn: process.env.JWT_EXPIRES_IN || '24h',
    issuer: 'ranwip-api',
    audience: 'ranwip-client'
  },
})
```

## 👥 User Roles & Permissions

### Role Hierarchy

```
PROJECT_MANAGER (Highest Authority)
├── Can manage all projects and users
├── Full system administration
└── All permissions

TEAM_LEAD
├── Can manage team members
├── Project oversight
└── Team-specific administration

DEVELOPER
├── Can work on assigned tasks
├── Time tracking
└── Basic project access

DESIGNER
├── Design-specific tasks
├── Asset management
└── Creative workflow

QA_TESTER
├── Testing and quality assurance
├── Bug reporting
└── Test case management

MOBILE_LEAD
├── Mobile development oversight
├── Mobile-specific projects
└── Mobile team management
```

### Permission Matrix

| Action | PROJECT_MANAGER | TEAM_LEAD | DEVELOPER | DESIGNER | QA_TESTER | MOBILE_LEAD |
|--------|----------------|-----------|-----------|----------|-----------|-------------|
| **User Management** |
| Create users | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| View all users | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Update user profiles | ✅ | ✅ | Own only | Own only | Own only | Own only |
| Delete users | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Project Management** |
| Create projects | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| View projects | ✅ | ✅ | Assigned | Assigned | Assigned | ✅ |
| Update projects | ✅ | ✅ | ❌ | ❌ | ❌ | Own only |
| Delete projects | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Task Management** |
| Create tasks | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View tasks | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Update tasks | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Delete tasks | ✅ | ✅ | Own only | Own only | Own only | ✅ |
| **Team Management** |
| Create teams | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| Manage team members | ✅ | ✅ | ❌ | ❌ | ❌ | Own teams |
| **Time Tracking** |
| Log time | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View own time | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| View team time | ✅ | ✅ | ❌ | ❌ | ❌ | Own teams |
| **Reports & Analytics** |
| View reports | ✅ | ✅ | Limited | Limited | Limited | Own teams |
| Generate reports | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

## 🔒 Security Features

### 1. Password Security

#### Requirements
- **Minimum length**: 8 characters
- **Complexity**: Must include:
  - At least one uppercase letter (A-Z)
  - At least one lowercase letter (a-z)
  - At least one number (0-9)
  - At least one special character (@$!%*?&)

#### Implementation
```typescript
// Password validation regex
/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/

// bcrypt hashing with 12 salt rounds
const hashedPassword = await bcrypt.hash(password, 12);
```

### 2. JWT Security

#### Token Protection
- **Secret Key**: Minimum 256-bit secret
- **Algorithm**: HS256 (HMAC SHA-256)
- **Expiration**: Configurable (default 24h)
- **Issuer Validation**: Prevents token reuse
- **Audience Validation**: Ensures intended recipient

#### Token Blacklisting (Optional)
```typescript
// Redis-based token blacklist
const blacklistedTokens = new Set();

// On logout
blacklistedTokens.add(tokenId);

// On token validation
if (blacklistedTokens.has(tokenId)) {
  throw new UnauthorizedException('Token revoked');
}
```

### 3. Rate Limiting

```typescript
// Rate limiting configuration
@ApiRateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per window
  message: 'Too many requests from this IP',
})
```

### 4. CORS Configuration

```typescript
// CORS settings
app.enableCors({
  origin: process.env.CORS_ORIGIN?.split(',') || ['http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
});
```

## 🚀 Quick Start

### 1. Register a User

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "SecurePass123!",
    "role": "developer",
    "department": "Engineering"
  }'
```

**Response:**
```json
{
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering",
    "isOnline": false,
    "createdAt": "2025-01-15T10:00:00.000Z"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Login

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john.doe@example.com",
    "password": "SecurePass123!"
  }'
```

### 3. Access Protected Endpoints

```bash
# Get current user profile
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"

# Access projects
curl -X GET http://localhost:3000/projects \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 📡 Authentication Flow

### Registration Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Controller
    participant S as Auth Service
    participant D as Database

    C->>A: POST /auth/register
    A->>S: register(userData)
    S->>D: Check email exists
    D->>S: Email available
    S->>S: Hash password
    S->>D: Create user
    D->>S: User created
    S->>S: Generate JWT
    S->>A: Return user + token
    A->>C: 201 Created + JWT
```

### Login Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Controller
    participant S as Auth Service
    participant D as Database

    C->>A: POST /auth/login
    A->>S: login(credentials)
    S->>D: Find user by email
    D->>S: User data
    S->>S: Verify password
    S->>D: Update last seen
    S->>S: Generate JWT
    S->>A: Return user + token
    A->>C: 200 OK + JWT
```

### Protected Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as JWT Guard
    participant S as JWT Strategy
    participant D as Database

    C->>G: API Request + JWT
    G->>S: Validate token
    S->>S: Verify signature
    S->>D: Get user by ID
    D->>S: User data
    S->>G: User object
    G->>C: Allow request
```

## 🛡️ Security Best Practices

### 1. Environment Security

```env
# Use strong, unique JWT secret (minimum 32 characters)
JWT_SECRET=a-very-long-random-string-that-is-at-least-32-characters-long

# Short token expiration for production
JWT_EXPIRES_IN=1h

# Enable security features in production
NODE_ENV=production
HELMET_ENABLED=true
RATE_LIMIT_ENABLED=true
```

### 2. Frontend Integration

```javascript
// Store JWT securely
localStorage.setItem('token', token); // For web apps
// OR use httpOnly cookies for better security

// Include token in requests
const response = await fetch('/api/projects', {
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
});

// Handle token expiration
if (response.status === 401) {
  // Token expired, redirect to login
  window.location.href = '/login';
}
```

### 3. Token Management

```javascript
// Refresh token before expiration
const refreshToken = async () => {
  const response = await fetch('/auth/refresh', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${currentToken}`
    }
  });
  
  if (response.ok) {
    const { token } = await response.json();
    localStorage.setItem('token', token);
    return token;
  }
  
  throw new Error('Token refresh failed');
};

// Auto-refresh mechanism
setInterval(refreshToken, 23 * 60 * 60 * 1000); // 23 hours
```

## 🔧 Configuration

### Environment Variables

```env
# JWT Configuration
JWT_SECRET=your-256-bit-secret-key
JWT_EXPIRES_IN=24h
JWT_ISSUER=ranwip-api
JWT_AUDIENCE=ranwip-client

# Password Configuration
PASSWORD_MIN_LENGTH=8
PASSWORD_REQUIRE_UPPERCASE=true
PASSWORD_REQUIRE_LOWERCASE=true
PASSWORD_REQUIRE_NUMBERS=true
PASSWORD_REQUIRE_SYMBOLS=true
BCRYPT_SALT_ROUNDS=12

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000  # 15 minutes
RATE_LIMIT_MAX_REQUESTS=100
RATE_LIMIT_SKIP_SUCCESSFUL_REQUESTS=false

# CORS Configuration
CORS_ORIGIN=http://localhost:3000,https://your-frontend.com
CORS_CREDENTIALS=true

# Session Configuration (optional)
SESSION_SECRET=session-secret-key
SESSION_EXPIRY=3600000  # 1 hour
```

### Custom JWT Configuration

```typescript
// Custom JWT module configuration
@Module({
  imports: [
    JwtModule.registerAsync({
      imports: [ConfigModule],
      inject: [ConfigService],
      useFactory: async (configService: ConfigService) => ({
        secret: configService.get<string>('JWT_SECRET'),
        signOptions: {
          expiresIn: configService.get<string>('JWT_EXPIRES_IN', '24h'),
          issuer: configService.get<string>('JWT_ISSUER', 'ranwip-api'),
          audience: configService.get<string>('JWT_AUDIENCE', 'ranwip-client'),
          algorithm: 'HS256',
        },
        verifyOptions: {
          issuer: configService.get<string>('JWT_ISSUER', 'ranwip-api'),
          audience: configService.get<string>('JWT_AUDIENCE', 'ranwip-client'),
          algorithms: ['HS256'],
        },
      }),
    }),
  ],
})
export class AuthModule {}
```

## 🐛 Troubleshooting

### Common Issues

#### 1. "Unknown authentication strategy 'jwt'"

**Cause**: JWT strategy not properly registered
**Solution**:
```typescript
// Ensure JwtStrategy is in providers array
@Module({
  providers: [AuthService, JwtStrategy, LocalStrategy],
  // ...
})
```

#### 2. "Unauthorized" on public endpoints

**Cause**: Global guard blocking public routes
**Solution**:
```typescript
// Add @Public() decorator
@Post('register')
@Public()
async register(@Body() dto: RegisterDto) {
  // ...
}
```

#### 3. "Invalid token" errors

**Cause**: Token signature mismatch
**Solution**:
- Check JWT_SECRET consistency
- Verify token hasn't expired
- Ensure proper token format

#### 4. Password validation failures

**Cause**: Password doesn't meet requirements
**Solution**:
```typescript
// Check password requirements
const password = "SecurePass123!"; // Valid
const invalid = "weak"; // Invalid - too short, missing requirements
```

### Debug Commands

```bash
# Test JWT token generation
npm run jwt:test

# Validate environment variables
npm run env:validate

# Check authentication flow
npm run auth:debug

# Test password hashing
npm run password:test
```

### Logging Authentication Events

```typescript
// Enable authentication logging
@Injectable()
export class AuthService {
  private readonly logger = new Logger(AuthService.name);

  async login(loginDto: LoginDto) {
    this.logger.log(`Login attempt for email: ${loginDto.email}`);
    
    try {
      // Authentication logic
      this.logger.log(`Login successful for user: ${user.id}`);
    } catch (error) {
      this.logger.error(`Login failed for email: ${loginDto.email}`, error);
      throw error;
    }
  }
}
```

## 📚 Related Documentation

- **[🎫 JWT Implementation](JWT-Implementation)** - Deep dive into JWT
- **[👥 User Roles & Permissions](User-Roles-Permissions)** - Detailed RBAC guide
- **[🛡️ Security Best Practices](Security-Best-Practices)** - Production security
- **[📡 Authentication Endpoints](Authentication-Endpoints)** - API reference
- **[🔧 Configuration Guide](Configuration)** - Setup and customization

## 🎯 Next Steps

1. **[📡 Explore Authentication Endpoints](Authentication-Endpoints)** - Learn the API
2. **[👥 Understand User Roles](User-Roles-Permissions)** - Master permissions
3. **[🧪 Test with Postman](Postman-Collection)** - Start testing
4. **[🛡️ Implement Security](Security-Best-Practices)** - Secure your deployment
5. **[🚀 Deploy to Production](Deployment-Guide)** - Go live securely

---

**🔐 Your API is now secured with enterprise-grade authentication! 🚀**