<html><head></head><body><h1>⚡ Quick Start Guide</h1>
<p>Get your RANWIP Project Management API up and running in under 5 minutes!</p>
<h2>🎯 Prerequisites</h2>
<p>Before you begin, ensure you have:</p>
<ul>
<li><strong>Node.js</strong> (v18 or higher) - <a href="https://nodejs.org/">Download here</a></li>
<li><strong>PostgreSQL</strong> (v13 or higher) - <a href="https://postgresql.org/">Download here</a></li>
<li><strong>Git</strong> - <a href="https://git-scm.com/">Download here</a></li>
<li><strong>Code Editor</strong> (VS Code recommended) - <a href="https://code.visualstudio.com/">Download here</a></li>
</ul>
<h2>🚀 5-Minute Setup</h2>
<h3>Step 1: Clone &amp; Install</h3>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/your-username/ranwip-api.git
cd ranwip-api

# Install dependencies
npm install

# Install development dependencies
npm install --save-dev
</code></pre>
<h3>Step 2: Database Setup</h3>
<pre><code class="language-bash"># Create database (using psql)
createdb ranwip_project_management

# Or using PostgreSQL command line
psql -U postgres
CREATE DATABASE ranwip_project_management;
\q
</code></pre>
<h3>Step 3: Environment Configuration</h3>
<pre><code class="language-bash"># Copy environment template
cp .env.example .env

# Edit .env file with your settings
</code></pre>
<p><strong>Required Environment Variables:</strong></p>
<pre><code class="language-env"># Database Configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password
DATABASE_NAME=ranwip_project_management

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-here-make-it-long-and-random
JWT_EXPIRES_IN=24h

# Server Configuration
PORT=3000
NODE_ENV=development
</code></pre>
<h3>Step 4: Database Migration</h3>
<pre><code class="language-bash"># Run database migrations
npm run migration:run

# Seed initial data (optional)
npm run seed
</code></pre>
<h3>Step 5: Start the Server</h3>
<pre><code class="language-bash"># Development mode with hot reload
npm run start:dev

# Production mode
npm run start:prod
</code></pre>
<h2>✅ Verify Installation</h2>
<h3>Test API Health</h3>
<pre><code class="language-bash"># Check if server is running
curl http://localhost:3000/health

# Expected response:
{
  "status": "ok",
  "timestamp": "2025-01-15T10:00:00.000Z",
  "service": "RANWIP Project Management API",
  "version": "1.0.0"
}
</code></pre>
<h3>Access API Documentation</h3>
<p>Open your browser and navigate to:</p>
<ul>
<li><strong>Swagger UI</strong>: http://localhost:3000/api</li>
<li><strong>API Root</strong>: http://localhost:3000</li>
</ul>
<h2>🧪 Test Authentication</h2>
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
<p><strong>Expected Response:</strong></p>
<pre><code class="language-json">{
  "user": {
    "id": "uuid-here",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering"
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
<h3>3. Access Protected Endpoint</h3>
<pre><code class="language-bash"># Use the token from login/register response
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
</code></pre>
<h2>📮 Import Postman Collection</h2>
<ol>
<li><strong>Download Collection</strong>: <a>Get Postman Collection</a></li>
<li><strong>Import in Postman</strong>: File → Import → Select JSON file</li>
<li><strong>Set Environment</strong>: Select "RANWIP API Environment"</li>
<li><strong>Start Testing</strong>: Run the "Login" request first</li>
</ol>
<h2>🎯 Common Use Cases</h2>
<h3>Create Your First Project</h3>
<pre><code class="language-bash">curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My First Project",
    "description": "Getting started with RANWIP API",
    "ownerId": "YOUR_USER_ID",
    "priority": "high"
  }'
</code></pre>
<h3>Create a Task</h3>
<pre><code class="language-bash">curl -X POST http://localhost:3000/tasks \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Task",
    "description": "Testing task creation",
    "projectId": PROJECT_ID,
    "reporterId": "YOUR_USER_ID",
    "assigneeId": "YOUR_USER_ID",
    "priority": "medium"
  }'
</code></pre>
<h3>Log Time</h3>
<pre><code class="language-bash">curl -X POST http://localhost:3000/time-entries \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "taskId": TASK_ID,
    "userId": "YOUR_USER_ID",
    "hours": 2,
    "date": "2025-01-15",
    "description": "Working on initial setup"
  }'
</code></pre>
<h2>🔍 Troubleshooting</h2>
<h3>Common Issues</h3>

Issue | Solution
-- | --
Port already in use | Change PORT in .env or kill process on port 3000
Database connection failed | Check PostgreSQL is running and credentials in .env
JWT errors | Ensure JWT_SECRET is set in .env
Permission denied | Check database user permissions
Module not found | Run npm install again


<h3>Debug Commands</h3>
<pre><code class="language-bash"># Check server logs
npm run start:dev

# Test database connection
npm run test:db

# Validate environment
npm run env:check

# Run health checks
npm run health:check
</code></pre>
<h3>Getting Help</h3>
<ol>
<li><strong>Check Logs</strong>: Look at server console output</li>
<li><strong>Verify Environment</strong>: Ensure all required env vars are set</li>
<li><strong>Database Status</strong>: Confirm PostgreSQL is running</li>
<li><strong>Port Conflicts</strong>: Make sure port 3000 is available</li>
<li><strong>Documentation</strong>: Browse <a>full documentation</a></li>
</ol>
<h2>🚀 Next Steps</h2>
<p>Now that you're up and running:</p>
<ol>
<li><strong><a>📖 Explore API Endpoints</a></strong> - Learn about all available endpoints</li>
<li><strong><a>🔐 Understand Authentication</a></strong> - Deep dive into security</li>
<li><strong><a>🗄️ Study Database Schema</a></strong> - Learn the data model</li>
<li><strong><a>🧪 Run Tests</a></strong> - Ensure everything works</li>
<li><strong><a>🤝 Start Contributing</a></strong> - Join the development</li>
</ol>
<h2>📊 What You've Accomplished</h2>
<p>✅ <strong>Server Running</strong> - API accessible at http://localhost:3000<br>
✅ <strong>Database Connected</strong> - PostgreSQL setup complete<br>
✅ <strong>Authentication Working</strong> - JWT tokens functioning<br>
✅ <strong>API Documentation</strong> - Swagger UI available<br>
✅ <strong>First API Calls</strong> - Basic endpoints tested</p>
<h2>🎓 Learning Resources</h2>
<h3>Essential Reading</h3>
<ul>
<li><a>Authentication Deep Dive</a></li>
<li><a>API Reference Guide</a></li>
<li><a>Database Design</a></li>
</ul>
<h3>Tutorials</h3>
<ul>
<li><a>Building Your First Integration</a></li>
<li><a>User Management Guide</a></li>
<li><a>Project Workflow Setup</a></li>
</ul>
<h3>Examples</h3>
<ul>
<li><a>Sample Frontend Integration</a></li>
<li><a>Mobile App Connection</a></li>
<li><a>Webhook Implementation</a></li>
</ul>
<hr>
<h2>🎉 Congratulations!</h2>
<p>You now have a fully functional RANWIP Project Management API!</p>
<p><strong>Ready for the next step?</strong> Choose your path:</p>
<ul>
<li>🏗️ <strong><a>Build something awesome</a></strong> - Start using the API</li>
<li>🧪 <strong><a>Run comprehensive tests</a></strong> - Ensure quality</li>
<li>🚀 <strong><a>Deploy to production</a></strong> - Go live</li>
<li>🤝 <strong><a>Contribute to the project</a></strong> - Join the team</li>
</ul>
<p><strong>Happy coding! 🚀</strong></p></body></html># ⚡ Quick Start Guide

Get your RANWIP Project Management API up and running in under 5 minutes!

## 🎯 Prerequisites

Before you begin, ensure you have:

- **Node.js** (v18 or higher) - [[Download here](https://nodejs.org/)](https://nodejs.org/)
- **PostgreSQL** (v13 or higher) - [[Download here](https://postgresql.org/)](https://postgresql.org/)
- **Git** - [[Download here](https://git-scm.com/)](https://git-scm.com/)
- **Code Editor** (VS Code recommended) - [[Download here](https://code.visualstudio.com/)](https://code.visualstudio.com/)

## 🚀 5-Minute Setup

### Step 1: Clone & Install

```bash
# Clone the repository
git clone https://github.com/your-username/ranwip-api.git
cd ranwip-api

# Install dependencies
npm install

# Install development dependencies
npm install --save-dev
```

### Step 2: Database Setup

```bash
# Create database (using psql)
createdb ranwip_project_management

# Or using PostgreSQL command line
psql -U postgres
CREATE DATABASE ranwip_project_management;
\q
```

### Step 3: Environment Configuration

```bash
# Copy environment template
cp .env.example .env

# Edit .env file with your settings
```

**Required Environment Variables:**
```env
# Database Configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password
DATABASE_NAME=ranwip_project_management

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-here-make-it-long-and-random
JWT_EXPIRES_IN=24h

# Server Configuration
PORT=3000
NODE_ENV=development
```

### Step 4: Database Migration

```bash
# Run database migrations
npm run migration:run

# Seed initial data (optional)
npm run seed
```

### Step 5: Start the Server

```bash
# Development mode with hot reload
npm run start:dev

# Production mode
npm run start:prod
```

## ✅ Verify Installation

### Test API Health

```bash
# Check if server is running
curl http://localhost:3000/health

# Expected response:
{
  "status": "ok",
  "timestamp": "2025-01-15T10:00:00.000Z",
  "service": "RANWIP Project Management API",
  "version": "1.0.0"
}
```

### Access API Documentation

Open your browser and navigate to:
- **Swagger UI**: http://localhost:3000/api
- **API Root**: http://localhost:3000

## 🧪 Test Authentication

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

**Expected Response:**
```json
{
  "user": {
    "id": "uuid-here",
    "name": "John Doe",
    "email": "john.doe@example.com",
    "role": "developer",
    "department": "Engineering"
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

### 3. Access Protected Endpoint

```bash
# Use the token from login/register response
curl -X GET http://localhost:3000/auth/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 📮 Import Postman Collection

1. **Download Collection**: [Get Postman Collection](Postman-Collection)
2. **Import in Postman**: File → Import → Select JSON file
3. **Set Environment**: Select "RANWIP API Environment"
4. **Start Testing**: Run the "Login" request first

## 🎯 Common Use Cases

### Create Your First Project

```bash
curl -X POST http://localhost:3000/projects \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My First Project",
    "description": "Getting started with RANWIP API",
    "ownerId": "YOUR_USER_ID",
    "priority": "high"
  }'
```

### Create a Task

```bash
curl -X POST http://localhost:3000/tasks \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Task",
    "description": "Testing task creation",
    "projectId": PROJECT_ID,
    "reporterId": "YOUR_USER_ID",
    "assigneeId": "YOUR_USER_ID",
    "priority": "medium"
  }'
```

### Log Time

```bash
curl -X POST http://localhost:3000/time-entries \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "taskId": TASK_ID,
    "userId": "YOUR_USER_ID",
    "hours": 2,
    "date": "2025-01-15",
    "description": "Working on initial setup"
  }'
```

## 🔍 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **Port already in use** | Change `PORT` in `.env` or kill process on port 3000 |
| **Database connection failed** | Check PostgreSQL is running and credentials in `.env` |
| **JWT errors** | Ensure `JWT_SECRET` is set in `.env` |
| **Permission denied** | Check database user permissions |
| **Module not found** | Run `npm install` again |

### Debug Commands

```bash
# Check server logs
npm run start:dev

# Test database connection
npm run test:db

# Validate environment
npm run env:check

# Run health checks
npm run health:check
```

### Getting Help

1. **Check Logs**: Look at server console output
2. **Verify Environment**: Ensure all required env vars are set
3. **Database Status**: Confirm PostgreSQL is running
4. **Port Conflicts**: Make sure port 3000 is available
5. **Documentation**: Browse [full documentation](API-Overview)

## 🚀 Next Steps

Now that you're up and running:

1. **[📖 Explore API Endpoints](API-Overview)** - Learn about all available endpoints
2. **[🔐 Understand Authentication](Authentication-Overview)** - Deep dive into security
3. **[🗄️ Study Database Schema](Database-Schema)** - Learn the data model
4. **[🧪 Run Tests](Testing-Guide)** - Ensure everything works
5. **[🤝 Start Contributing](Contributing-Guidelines)** - Join the development

## 📊 What You've Accomplished

✅ **Server Running** - API accessible at http://localhost:3000  
✅ **Database Connected** - PostgreSQL setup complete  
✅ **Authentication Working** - JWT tokens functioning  
✅ **API Documentation** - Swagger UI available  
✅ **First API Calls** - Basic endpoints tested  

## 🎓 Learning Resources

### Essential Reading
- [Authentication Deep Dive](Authentication-Overview)
- [API Reference Guide](API-Overview)
- [Database Design](Database-Schema)

### Tutorials
- [Building Your First Integration](Tutorial-First-Integration)
- [User Management Guide](Tutorial-User-Management)
- [Project Workflow Setup](Tutorial-Project-Workflow)

### Examples
- [Sample Frontend Integration](Example-Frontend-Integration)
- [Mobile App Connection](Example-Mobile-Integration)
- [Webhook Implementation](Example-Webhooks)

---

## 🎉 Congratulations!

You now have a fully functional RANWIP Project Management API! 

**Ready for the next step?** Choose your path:

- 🏗️ **[Build something awesome](API-Overview)** - Start using the API
- 🧪 **[Run comprehensive tests](Testing-Guide)** - Ensure quality
- 🚀 **[Deploy to production](Deployment-Guide)** - Go live
- 🤝 **[Contribute to the project](Contributing-Guidelines)** - Join the team

**Happy coding! 🚀**