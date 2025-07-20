<html><head></head><body><h1>🛠️ Installation &amp; Setup Guide</h1>
<p>Comprehensive guide for setting up the RANWIP Project Management API in different environments.</p>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="#-prerequisites">🎯 Prerequisites</a></li>
<li><a href="#-installation-methods">🔄 Installation Methods</a></li>
<li><a href="#%EF%B8%8F-database-setup">🗄️ Database Setup</a></li>
<li><a href="#%EF%B8%8F-environment-configuration">⚙️ Environment Configuration</a></li>
<li><a href="#-running-the-application">🚀 Running the Application</a></li>
<li><a href="#-verification--testing">🧪 Verification &amp; Testing</a></li>
<li><a href="#-docker-setup">🐳 Docker Setup</a></li>
<li><a href="#%EF%B8%8F-cloud-deployment">☁️ Cloud Deployment</a></li>
<li><a href="#-troubleshooting">🔧 Troubleshooting</a></li>
</ul>
<h2>🎯 Prerequisites</h2>
<h3>System Requirements</h3>

Component | Minimum | Recommended
-- | -- | --
Node.js | v16.x | v18.x or higher
npm | v8.x | v9.x or higher
PostgreSQL | v12.x | v14.x or higher
Memory | 2GB RAM | 4GB RAM
Storage | 1GB free | 5GB free


<h2>🧪 Verification &amp; Testing</h2>
<h3>1. Health Checks</h3>
<pre><code class="language-bash"># Basic health check
curl http://localhost:3000/health

# Expected response:
{
  "status": "ok",
  "timestamp": "2025-01-15T10:00:00.000Z",
  "service": "RANWIP Project Management API",
  "version": "1.0.0"
}

# API root
curl http://localhost:3000/

# Swagger documentation
open http://localhost:3000/api
</code></pre>
<h3>2. Database Migration</h3>
<pre><code class="language-bash"># Run migrations
npm run migration:run

# Check migration status
npm run migration:show

# Revert last migration (if needed)
npm run migration:revert
</code></pre>
<h3>3. Seed Data</h3>
<pre><code class="language-bash"># Seed initial data
npm run seed

# Seed specific entities
npm run seed:users
npm run seed:projects
npm run seed:tasks
</code></pre>
<h3>4. Authentication Test</h3>
<pre><code class="language-bash"># Register test user
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "TestPass123!",
    "role": "developer",
    "department": "Engineering"
  }'

# Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123!"
  }'
</code></pre>
<h3>5. Run Test Suite</h3>
<pre><code class="language-bash"># Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov

# Watch mode
npm run test:watch
</code></pre>
<h2>🐳 Docker Setup</h2>
<h3>1. Docker Compose (Recommended)</h3>
<p><strong>docker-compose.yml:</strong></p>
<pre><code class="language-yaml">version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_HOST=db
      - DATABASE_PORT=5432
      - DATABASE_USERNAME=postgres
      - DATABASE_PASSWORD=password
      - DATABASE_NAME=ranwip_db
      - JWT_SECRET=your-secret-key
    depends_on:
      - db
    volumes:
      - .:/app
      - /app/node_modules

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=ranwip_db
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
</code></pre>
<p><strong>Start with Docker:</strong></p>
<pre><code class="language-bash"># Build and start
docker-compose up --build

# Start in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
</code></pre>
<h3>2. Dockerfile</h3>
<pre><code class="language-dockerfile">FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 3000

# Start application
CMD ["npm", "run", "start:prod"]
</code></pre>
<h3>3. Docker Commands</h3>
<pre><code class="language-bash"># Build image
docker build -t ranwip-api .

# Run container
docker run -p 3000:3000 ranwip-api

# Run with environment file
docker run --env-file .env -p 3000:3000 ranwip-api
</code></pre>
<h2>☁️ Cloud Deployment</h2>
<h3>Heroku Deployment</h3>
<pre><code class="language-bash"># Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app
heroku create your-app-name

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=your-secret-key

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Deploy
git push heroku main

# Run migrations
heroku run npm run migration:run

# Open app
heroku open
</code></pre>
<h3>Vercel Deployment</h3>
<pre><code class="language-bash"># Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Set environment variables in Vercel dashboard
</code></pre>
<h3>AWS Deployment</h3>
<pre><code class="language-bash"># Using AWS Elastic Beanstalk
eb init
eb create production

# Using AWS Lambda (serverless)
npm install -g serverless
serverless deploy
</code></pre>
<h2>🔧 Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>1. Port Already in Use</h4>
<pre><code class="language-bash"># Find process using port 3000
lsof -i :3000

# Kill process
kill -9 PID

# Or use different port
PORT=3001 npm run start:dev
</code></pre>
<h4>2. Database Connection Issues</h4>
<pre><code class="language-bash"># Check PostgreSQL status
sudo systemctl status postgresql

# Test connection
psql -h localhost -U postgres -d ranwip_project_management

# Check environment variables
echo $DATABASE_HOST
echo $DATABASE_PORT
</code></pre>
<h4>3. Permission Errors</h4>
<pre><code class="language-bash"># Fix npm permissions (macOS/Linux)
sudo chown -R $(whoami) ~/.npm

# Fix file permissions
chmod +x scripts/setup.sh
</code></pre>
<h4>4. Module Not Found</h4>
<pre><code class="language-bash"># Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
</code></pre>
<h4>5. JWT Errors</h4>
<pre><code class="language-bash"># Check JWT secret length (minimum 32 characters)
echo $JWT_SECRET | wc -c

# Generate new secret
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
</code></pre>
<h3>Debug Commands</h3>
<pre><code class="language-bash"># Enable debug logging
DEBUG=* npm run start:dev

# Check environment
npm run env:check

# Database health
npm run db:health

# Run diagnostics
npm run diagnose
</code></pre>
<h3>Getting Help</h3>
<ol>
<li><strong>Check server logs</strong> for detailed error messages</li>
<li><strong>Verify environment variables</strong> are correctly set</li>
<li><strong>Ensure database is running</strong> and accessible</li>
<li><strong>Check network connectivity</strong> if using remote database</li>
<li><strong>Review documentation</strong> for specific features</li>
<li><strong>Search existing issues</strong> on GitHub</li>
<li><strong>Create new issue</strong> with detailed error information</li>
</ol>
<h2>📚 Next Steps</h2>
<p>After successful installation:</p>
<ol>
<li><strong><a>🔐 Configure Authentication</a></strong> - Set up security</li>
<li><strong><a>📡 Explore API Endpoints</a></strong> - Learn the API</li>
<li><strong><a>🗄️ Understand Database Schema</a></strong> - Know your data</li>
<li><strong><a>🧪 Import Postman Collection</a></strong> - Start testing</li>
<li><strong><a>🚀 Deploy to Production</a></strong> - Go live</li>
</ol>
<hr>
<h2>✅ Installation Checklist</h2>
<ul>
<li>[ ] Node.js and npm installed</li>
<li>[ ] PostgreSQL installed and running</li>
<li>[ ] Repository cloned/downloaded</li>
<li>[ ] Dependencies installed (<code>npm install</code>)</li>
<li>[ ] Environment file configured (<code>.env</code>)</li>
<li>[ ] Database created and accessible</li>
<li>[ ] Migrations run successfully</li>
<li>[ ] Server starts without errors</li>
<li>[ ] Health endpoint responds</li>
<li>[ ] Authentication working</li>
<li>[ ] Tests passing</li>
<li>[ ] Swagger documentation accessible</li>
</ul>
<p><strong>Congratulations! Your RANWIP API is ready to use! 🎉</strong></p></body></html># 🛠️ Installation & Setup Guide

Comprehensive guide for setting up the RANWIP Project Management API in different environments.

## 📋 Table of Contents

- [[🎯 Prerequisites](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-prerequisites)](#-prerequisites)
- [[🔄 Installation Methods](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-installation-methods)](#-installation-methods)
- [[🗄️ Database Setup](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-database-setup)](#️-database-setup)
- [[⚙️ Environment Configuration](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-environment-configuration)](#️-environment-configuration)
- [[🚀 Running the Application](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-running-the-application)](#-running-the-application)
- [[🧪 Verification & Testing](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-verification--testing)](#-verification--testing)
- [[🐳 Docker Setup](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-docker-setup)](#-docker-setup)
- [[☁️ Cloud Deployment](https://github.com/mohsenGhalem/project-management-api/wiki/_new#%EF%B8%8F-cloud-deployment)](#️-cloud-deployment)
- [[🔧 Troubleshooting](https://github.com/mohsenGhalem/project-management-api/wiki/_new#-troubleshooting)](#-troubleshooting)

## 🎯 Prerequisites

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Node.js** | v16.x | v18.x or higher |
| **npm** | v8.x | v9.x or higher |
| **PostgreSQL** | v12.x | v14.x or higher |
| **Memory** | 2GB RAM | 4GB RAM |
| **Storage** | 1GB free | 5GB free |

### Required Software

#### 1. Node.js & npm

**Windows:**
```bash
# Download from official website
https://nodejs.org/

# Or using Chocolatey
choco install nodejs

# Verify installation
node --version
npm --version
```

**macOS:**
```bash
# Using Homebrew
brew install node

# Or download from official website
https://nodejs.org/

# Verify installation
node --version
npm --version
```

**Linux (Ubuntu/Debian):**
```bash
# Using NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify installation
node --version
npm --version
```

#### 2. PostgreSQL

**Windows:**
```bash
# Download installer from
https://www.postgresql.org/download/windows/

# Or using Chocolatey
choco install postgresql
```

**macOS:**
```bash
# Using Homebrew
brew install postgresql
brew services start postgresql

# Create superuser (if needed)
createuser --superuser $USER
```

**Linux (Ubuntu/Debian):**
```bash
# Install PostgreSQL
sudo apt update
sudo apt install postgresql postgresql-contrib

# Start PostgreSQL service
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create user and database
sudo -u postgres createuser --superuser $USER
```

#### 3. Git

**All Platforms:**
```bash
# Download from
https://git-scm.com/downloads

# Verify installation
git --version
```

## 🔄 Installation Methods

### Method 1: Git Clone (Recommended)

```bash
# Clone the repository
git clone https://github.com/your-username/ranwip-api.git
cd ranwip-api

# Install dependencies
npm install

# Install development dependencies
npm install --save-dev
```

### Method 2: Download ZIP

```bash
# Download and extract ZIP file
# Navigate to extracted folder
cd ranwip-api-main

# Install dependencies
npm install
```

### Method 3: Fork & Clone

```bash
# Fork the repository on GitHub first
# Then clone your fork
git clone https://github.com/YOUR-USERNAME/ranwip-api.git
cd ranwip-api

# Add upstream remote
git remote add upstream https://github.com/original-username/ranwip-api.git

# Install dependencies
npm install
```

## 🗄️ Database Setup

### Local PostgreSQL Setup

#### 1. Create Database

**Using psql command line:**
```sql
-- Connect to PostgreSQL
psql -U postgres

-- Create database
CREATE DATABASE ranwip_project_management;

-- Create user (optional)
CREATE USER ranwip_user WITH PASSWORD 'secure_password';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE ranwip_project_management TO ranwip_user;

-- Exit psql
\q
```

**Using createdb command:**
```bash
# Create database directly
createdb ranwip_project_management

# With specific owner
createdb -O ranwip_user ranwip_project_management
```

#### 2. Verify Database

```bash
# List databases
psql -U postgres -l

# Connect to database
psql -U postgres -d ranwip_project_management

# Check connection
\dt
```

### Cloud Database Setup

#### PostgreSQL on Heroku

```bash
# Install Heroku CLI
npm install -g heroku

# Login to Heroku
heroku login

# Create app
heroku create your-app-name

# Add PostgreSQL addon
heroku addons:create heroku-postgresql:hobby-dev

# Get database URL
heroku config:get DATABASE_URL
```

#### PostgreSQL on AWS RDS

```bash
# Create RDS instance via AWS Console
# Note down the endpoint, username, and password
# Use in your environment configuration
```

#### PostgreSQL on Google Cloud SQL

```bash
# Create Cloud SQL instance via Google Cloud Console
# Enable Cloud SQL API
# Create database and user
# Use connection details in environment
```

## ⚙️ Environment Configuration

### 1. Create Environment File

```bash
# Copy template
cp .env.example .env

# Edit with your values
nano .env  # or your preferred editor
```

### 2. Environment Variables

#### Core Configuration

```env
# Database Configuration
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password
DATABASE_NAME=ranwip_project_management

# For cloud databases
# DATABASE_URL=postgresql://username:password@host:port/database

# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-minimum-32-characters-long
JWT_EXPIRES_IN=24h

# Server Configuration
PORT=3000
NODE_ENV=development

# CORS Configuration
CORS_ORIGIN=http://localhost:3000,http://localhost:3001

# Security (Production)
# HELMET_ENABLED=true
# RATE_LIMIT_ENABLED=true
```

#### Optional Configuration

```env
# Redis Configuration (for caching)
# REDIS_HOST=localhost
# REDIS_PORT=6379
# REDIS_PASSWORD=

# Email Configuration (for notifications)
# SMTP_HOST=smtp.gmail.com
# SMTP_PORT=587
# SMTP_USER=your-email@gmail.com
# SMTP_PASS=your-app-password

# File Upload Configuration
# UPLOAD_DEST=./uploads
# MAX_FILE_SIZE=10485760

# Logging Configuration
# LOG_LEVEL=info
# LOG_FILE=./logs/app.log
```

### 3. Environment Validation

```bash
# Check environment variables
npm run env:check

# Validate database connection
npm run db:check

# Test JWT configuration
npm run jwt:test
```

## 🚀 Running the Application

### Development Mode

```bash
# Start with hot reload
npm run start:dev

# Start with debugging
npm run start:debug

# Watch mode with verbose logging
npm run start:dev -- --verbose
```

### Production Mode

```bash
# Build the application
npm run build

# Start production server
npm run start:prod

# Start with PM2 (recommended)
npm install -g pm2
pm2 start dist/main.js --name "ranwip-api"
```

### Available Scripts

| Script | Description |
|--------|-------------|
| `npm run start` | Start application |
| `npm run start:dev` | Start in development mode |
| `npm run start:debug` | Start with debugging |
| `npm run start:prod` | Start in production mode |
| `npm run build` | Build for production |
| `npm run test` | Run unit tests |
| `npm run test:e2e` | Run end-to-end tests |
| `npm run test:cov` | Run tests with coverage |
| `npm run lint` | Lint code |
| `npm run format` | Format code with Prettier |

## 🧪 Verification & Testing

### 1. Health Checks

```bash
# Basic health check
curl http://localhost:3000/health

# Expected response:
{
  "status": "ok",
  "timestamp": "2025-01-15T10:00:00.000Z",
  "service": "RANWIP Project Management API",
  "version": "1.0.0"
}

# API root
curl http://localhost:3000/

# Swagger documentation
open http://localhost:3000/api
```

### 2. Database Migration

```bash
# Run migrations
npm run migration:run

# Check migration status
npm run migration:show

# Revert last migration (if needed)
npm run migration:revert
```

### 3. Seed Data

```bash
# Seed initial data
npm run seed

# Seed specific entities
npm run seed:users
npm run seed:projects
npm run seed:tasks
```

### 4. Authentication Test

```bash
# Register test user
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "password": "TestPass123!",
    "role": "developer",
    "department": "Engineering"
  }'

# Login
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "TestPass123!"
  }'
```

### 5. Run Test Suite

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov

# Watch mode
npm run test:watch
```

## 🐳 Docker Setup

### 1. Docker Compose (Recommended)

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DATABASE_HOST=db
      - DATABASE_PORT=5432
      - DATABASE_USERNAME=postgres
      - DATABASE_PASSWORD=password
      - DATABASE_NAME=ranwip_db
      - JWT_SECRET=your-secret-key
    depends_on:
      - db
    volumes:
      - .:/app
      - /app/node_modules

  db:
    image: postgres:14-alpine
    environment:
      - POSTGRES_DB=ranwip_db
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Start with Docker:**
```bash
# Build and start
docker-compose up --build

# Start in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### 2. Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY . .

# Build application
RUN npm run build

# Expose port
EXPOSE 3000

# Start application
CMD ["npm", "run", "start:prod"]
```

### 3. Docker Commands

```bash
# Build image
docker build -t ranwip-api .

# Run container
docker run -p 3000:3000 ranwip-api

# Run with environment file
docker run --env-file .env -p 3000:3000 ranwip-api
```

## ☁️ Cloud Deployment

### Heroku Deployment

```bash
# Install Heroku CLI
npm install -g heroku

# Login
heroku login

# Create app
heroku create your-app-name

# Set environment variables
heroku config:set NODE_ENV=production
heroku config:set JWT_SECRET=your-secret-key

# Add PostgreSQL
heroku addons:create heroku-postgresql:hobby-dev

# Deploy
git push heroku main

# Run migrations
heroku run npm run migration:run

# Open app
heroku open
```

### Vercel Deployment

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Set environment variables in Vercel dashboard
```

### AWS Deployment

```bash
# Using AWS Elastic Beanstalk
eb init
eb create production

# Using AWS Lambda (serverless)
npm install -g serverless
serverless deploy
```

## 🔧 Troubleshooting

### Common Issues

#### 1. Port Already in Use

```bash
# Find process using port 3000
lsof -i :3000

# Kill process
kill -9 PID

# Or use different port
PORT=3001 npm run start:dev
```

#### 2. Database Connection Issues

```bash
# Check PostgreSQL status
sudo systemctl status postgresql

# Test connection
psql -h localhost -U postgres -d ranwip_project_management

# Check environment variables
echo $DATABASE_HOST
echo $DATABASE_PORT
```

#### 3. Permission Errors

```bash
# Fix npm permissions (macOS/Linux)
sudo chown -R $(whoami) ~/.npm

# Fix file permissions
chmod +x scripts/setup.sh
```

#### 4. Module Not Found

```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### 5. JWT Errors

```bash
# Check JWT secret length (minimum 32 characters)
echo $JWT_SECRET | wc -c

# Generate new secret
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### Debug Commands

```bash
# Enable debug logging
DEBUG=* npm run start:dev

# Check environment
npm run env:check

# Database health
npm run db:health

# Run diagnostics
npm run diagnose
```

### Getting Help

1. **Check server logs** for detailed error messages
2. **Verify environment variables** are correctly set
3. **Ensure database is running** and accessible
4. **Check network connectivity** if using remote database
5. **Review documentation** for specific features
6. **Search existing issues** on GitHub
7. **Create new issue** with detailed error information

## 📚 Next Steps

After successful installation:

1. **[🔐 Configure Authentication](Authentication-Overview)** - Set up security
2. **[📡 Explore API Endpoints](API-Overview)** - Learn the API
3. **[🗄️ Understand Database Schema](Database-Schema)** - Know your data
4. **[🧪 Import Postman Collection](Postman-Collection)** - Start testing
5. **[🚀 Deploy to Production](Deployment-Guide)** - Go live

---

## ✅ Installation Checklist

- [ ] Node.js and npm installed
- [ ] PostgreSQL installed and running
- [ ] Repository cloned/downloaded
- [ ] Dependencies installed (`npm install`)
- [ ] Environment file configured (`.env`)
- [ ] Database created and accessible
- [ ] Migrations run successfully
- [ ] Server starts without errors
- [ ] Health endpoint responds
- [ ] Authentication working
- [ ] Tests passing
- [ ] Swagger documentation accessible

**Congratulations! Your RANWIP API is ready to use! 🎉**