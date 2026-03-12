# Open Referral UK - Developer Onboarding Guide

Welcome to the Open Referral UK project! This comprehensive guide will walk you through setting up your local development environment from scratch, whether you're working on Windows or macOS.

This guide covers all of the frontend NextJS website, backend .Net Web API, and a MondgoDB development database.

## Table of Contents

- [Project Overview](#project-overview)
- [Prerequisites](#prerequisites)
  - [System Requirements](#system-requirements)
  - [Software Installation](#software-installation)
- [IDE Setup: Visual Studio Code](#ide-setup-visual-studio-code)
- [MongoDB Atlas Setup](#mongodb-atlas-setup)
- [Cloning the Repositories](#cloning-the-repositories)
- [Option: Develop in VS Code Dev Containers](#option-develop-in-vs-code-dev-containers)
- [Frontend Setup (oruk-standard-and-website)](#frontend-setup-oruk-standard-and-website)
- [Backend Setup (OpenReferralApi)](#backend-setup-openreferralapi)
- [Running the Development Environment](#running-the-development-environment)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
- [Next Steps](#next-steps)

---

## Project Overview

Open Referral UK consists of two main repositories:

### 1. **oruk-standard-and-website** (Frontend)
- **Technology**: Next.js 16 with React 19 and TypeScript
- **Purpose**: Public-facing website with API documentation, validator tools, dashboard, and content management
- **Port**: 3000

### 2. **OpenReferralApi** (Backend)
- **Technology**: .NET 10.0 ASP.NET Core Web API with C#
- **Purpose**: API validation service, dashboard backend, and data management
- **Port**: 6969

Both applications connect to a **shared MongoDB database** for storing service registrations, validation results, and dashboard data.

---

## Prerequisites

### System Requirements

- **RAM**: Minimum 8GB (16GB recommended)
- **Disk Space**: At least 10GB free space
- **Internet**: Stable connection for downloading dependencies

### Software Installation

Follow the installation steps for your operating system:

#### 1. **Git** (Version Control)

**Windows:**
- Download from [git-scm.com](https://git-scm.com/download/win)
- Run installer with default options
- Verify: Open Command Prompt and run `git --version`

**macOS:**
- Install via Homebrew: `brew install git`
- Or download from [git-scm.com](https://git-scm.com/download/mac)
- Verify: Open Terminal and run `git --version`

#### 2. **Node.js** (v20+ required)

**Windows:**
- Download the LTS installer from [nodejs.org](https://nodejs.org/)
- Run installer and include npm
- Verify: `node --version` and `npm --version`

**macOS:**
- Install via Homebrew: `brew install node@20`
- Or download from [nodejs.org](https://nodejs.org/)
- Verify: `node --version` and `npm --version`

#### 3. **Yarn** (Package Manager)

After installing Node.js:
```bash
npm install -g yarn
# Verify
yarn --version
```

#### 4. **.NET 10.0 SDK**

**Windows:**
- Download from [dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0)
- Run installer
- Verify: `dotnet --version` (should show 10.0.x)

**macOS:**
- Download from the link above or use Homebrew:
  ```bash
  brew install --cask dotnet-sdk
  ```
- Verify: `dotnet --version`

#### 5. **Docker** (Optional but Recommended)

Docker is useful for running local databases and containerized services.

**Windows:**
- Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)
- Requires Windows 10/11 Pro, Enterprise, or Education with WSL 2
- Run installer and enable WSL 2 backend

**macOS:**
- Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/)
- Run installer
- Verify: `docker --version` and `docker-compose --version`

---

## IDE Setup: Visual Studio Code

Visual Studio Code is the recommended IDE for this project.

### Installation

1. Download from [code.visualstudio.com](https://code.visualstudio.com/)
2. Install for your operating system

### Essential Extensions

Open VS Code and install these extensions:

**For Both Projects:**
1. **ESLint** (`dbaeumer.vscode-eslint`) - JavaScript/TypeScript linting
2. **Prettier - Code formatter** (`esbenp.prettier-vscode`) - Code formatting
3. **GitLens** (`eamodio.gitlens`) - Enhanced Git capabilities
4. **Docker** (`ms-azuretools.vscode-docker`) - Docker support
5. **Error Lens** (`usernamehw.errorlens`) - Inline error highlighting

**For Frontend (oruk-standard-and-website):**
6. **ES7+ React/Redux/React-Native snippets** (`dsznajder.es7-react-js-snippets`)
7. **JavaScript and TypeScript Nightly** (`ms-vscode.vscode-typescript-next`)
8. **Path Intellisense** (`christian-kohler.path-intellisense`)

**For Backend (OpenReferralApi):**
9. **C#** (`ms-dotnettools.csharp`) - C# language support
10. **C# Dev Kit** (`ms-dotnettools.csdevkit`) - Enhanced C# development
11. **REST Client** (`humao.rest-client`) - Test API endpoints

---

## MongoDB Atlas Setup

We'll use MongoDB Atlas (cloud-hosted) for development instead of local MongoDB, as it's easier to set up and share across the team.

### Create a MongoDB Atlas Account

1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Click **"Try Free"**
3. Sign up with your email or Google/GitHub account
4. Choose **"Shared"** (free tier)

### Create a Cluster

1. After login, click **"Build a Database"**
2. Select **M0 FREE** tier
3. Choose a cloud provider and region (closest to you)
4. Cluster Name: `oruk-dev` (or any name you prefer)
5. Click **"Create"**
6. Wait 3-5 minutes for cluster provisioning

### Configure Database Access

1. In the left sidebar, click **"Database Access"**
2. Click **"Add New Database User"**
3. Authentication Method: **Password**
4. Username: `oruk_dev_user`
5. Password: Click **"Autogenerate Secure Password"** and **copy it**
6. Database User Privileges: **Read and write to any database**
7. Click **"Add User"**

**Important**: Save the password somewhere secure! You'll need it for configuration.

### Configure Network Access

1. In the left sidebar, click **"Network Access"**
2. Click **"Add IP Address"**
3. For development, click **"Allow Access from Anywhere"** (0.0.0.0/0)
   - **Note**: For production, restrict to specific IPs
4. Click **"Confirm"**

### Get Connection String

1. Go to **"Database"** in the left sidebar
2. Click **"Connect"** on your cluster
3. Select **"Connect your application"**
4. Driver: **Node.js** (version 4.1 or later)
5. Copy the connection string (looks like):
   ```
   mongodb+srv://oruk_dev_user:<password>@oruk-dev.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```
6. Replace `<password>` with your actual password from earlier

**Keep this connection string handy** - you'll use it in both projects.

### Create Databases

MongoDB will create databases automatically when you first insert data, but you can create them manually:

1. Click **"Browse Collections"** on your cluster
2. Click **"Add My Own Data"**
3. Database name: `oruk_dev`
4. Collection name: `services`
5. Click **"Create"**

---

## Cloning the Repositories

Create a workspace directory and clone both repositories:

**Windows (Command Prompt or PowerShell):**
```powershell
# Create workspace directory
mkdir C:\dev\TpxImpact
cd C:\dev\TpxImpact

# Clone repositories
git clone https://github.com/tpximpact/oruk-standard-and-website.git
git clone https://github.com/tpximpact/OpenReferralApi.git

# Verify
dir
```

**macOS/Linux (Terminal):**
```bash
# Create workspace directory
mkdir -p ~/dev/TpxImpact
cd ~/dev/TpxImpact

# Clone repositories
git clone https://github.com/tpximpact/oruk-standard-and-website.git
git clone https://github.com/tpximpact/OpenReferralApi.git

# Verify
ls -la
```

You should now have two directories:
- `oruk-standard-and-website/` (Frontend)
- `OpenReferralApi/` (Backend)

---

### VS Code Settings

Create or update `.vscode/settings.json` in each project:

**For oruk-standard-and-website:**
```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "files.exclude": {
    "**/.next": true,
    "**/node_modules": true,
    "**/.git": true
  }
}
```

**For OpenReferralApi:**
```json
{
  "editor.defaultFormatter": "ms-dotnettools.csharp",
  "editor.formatOnSave": true,
  "omnisharp.enableRoslynAnalyzers": true,
  "omnisharp.enableEditorConfigSupport": true,
  "files.exclude": {
    "**/bin": true,
    "**/obj": true
  }
}
```

---

## Option: Develop in VS Code Dev Containers

Prefer an isolated toolchain? You can work entirely inside VS Code Dev Containers using the provided Dockerfiles/compose files.

### Prerequisites
- Docker Desktop running
- VS Code Dev Containers extension (`ms-vscode-remote.remote-containers`)

### Frontend (oruk-standard-and-website)
1. Create `oruk-standard-and-website/.devcontainer/devcontainer.json`:
```json
{
  "name": "oruk-standard-and-website (devcontainer)",
  "dockerComposeFile": "../docker-compose.yml",
  "service": "nextjs",
  "workspaceFolder": "/app",
  "overrideCommand": false,
  "forwardPorts": [3000],
  "postCreateCommand": "yarn install",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "eamodio.gitlens"
      ]
    }
  }
}
```
2. Place your `.env.local` in `oruk-standard-and-website/` before rebuilding so it’s available inside the container.
3. In VS Code: open `oruk-standard-and-website/`, run “Dev Containers: Rebuild and Reopen in Container,” then use the integrated terminal to run `yarn dev`.

### Backend (OpenReferralApi)
1. Create `OpenReferralApi/.devcontainer/devcontainer.json`:
```json
{
  "name": "OpenReferralApi (devcontainer)",
  "dockerComposeFile": "../docker-compose.dev.yml",
  "service": "api",
  "workspaceFolder": "/app/OpenReferralApi",
  "overrideCommand": false,
  "forwardPorts": [6969],
  "postCreateCommand": "dotnet restore",
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-dotnettools.csharp",
        "ms-dotnettools.csdevkit",
        "humao.rest-client"
      ]
    }
  },
  "containerEnv": {
    "ASPNETCORE_ENVIRONMENT": "Development",
    "ASPNETCORE_URLS": "http://0.0.0.0:6969"
  }
}
```
2. `docker-compose.dev.yml` already brings up MongoDB and maps port `6969:80` for the API.
3. Use `appsettings.Development.json` or compose environment variables for secrets inside the container (user-secrets are not mounted by default).
4. In VS Code: open `OpenReferralApi/`, run “Dev Containers: Rebuild and Reopen in Container,” then use the integrated terminal to run `dotnet watch run --no-restore --urls http://0.0.0.0:6969`.

### Notes
- The repo source is bind-mounted, so hot reload works as usual.
- Avoid committing secrets; keep them in `.env.local` (frontend) or local `appsettings.Development.json` (backend).

---

## Frontend Setup (oruk-standard-and-website)

### Navigate to Project

```bash
cd oruk-standard-and-website
```

### Install Dependencies

```bash
# Install all Node.js packages
yarn install
```

This will take 2-5 minutes and install ~1000+ packages into `node_modules/`.

### Configure Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.example .env.local
   ```

2. Open `.env.local` in your text editor and update:

```env
# MongoDB Configuration
MONGODB_URI=mongodb+srv://oruk_dev_user:YOUR_PASSWORD@oruk-dev.xxxxx.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB=oruk_dev

# Feature Flags
USE_COOKIES=true
USE_NAV=true
USE_NOWARRANTY=true

# External Services (Point to your local API or staging)
VALIDATOR_ENDPOINT=http://localhost:6969/api/validate
DASHBOARD_DETAILS_ENDPOINT=http://localhost:6969/api/dashboard
REGISTER_ENDPOINT=http://localhost:6969/api/register

# Development
NODE_ENV=development
LOG_LEVEL=info

# Optional: GitHub Integration (ask team lead for credentials)
# GITHUB_CLIENT_ID=
# GITHUB_APP_PRIVATE_KEY=
# GITHUB_INSTALLATION_ID=
# GITHUB_REPO_OWNER=
# GITHUB_REPO_NAME=
```

**Important**: Replace `YOUR_PASSWORD` and the cluster URL with your actual MongoDB Atlas credentials.

### Verify Setup

```bash
# Check for TypeScript errors
yarn type-check

# Run linter
yarn lint:check
```

If there are no errors, your frontend is ready!

---

## Backend Setup (OpenReferralApi)

### Navigate to Project

```bash
cd ../OpenReferralApi
```

### Restore Dependencies

```bash
# Restore all NuGet packages
dotnet restore
```

### Configure Environment Variables

The .NET API uses multiple configuration sources. For development, use **User Secrets**:

1. Navigate to the main API project:
   ```bash
   cd OpenReferralApi
   ```

2. Initialize user secrets:
   ```bash
   dotnet user-secrets init
   ```

3. Set MongoDB configuration:
   ```bash
   # MongoDB Connection String (from Atlas)
   dotnet user-secrets set "Database:ConnectionString" "mongodb+srv://oruk_dev_user:YOUR_PASSWORD@oruk-dev.xxxxx.mongodb.net/?retryWrites=true&w=majority"
   
   # Database Name
   dotnet user-secrets set "Database:DatabaseName" "oruk_dev"
   
   # Collections
   dotnet user-secrets set "Database:ServicesCollection" "services"
   dotnet user-secrets set "Database:ColumnsCollection" "columns"
   dotnet user-secrets set "Database:ViewsCollection" "views"
   ```

4. (Optional) Enable periodic validation:
   ```bash
   dotnet user-secrets set "Validator:DashboardTestingEnabled" "true"
   dotnet user-secrets set "Validator:DashboardTestingPeriod" "24"
   ```

5. Verify secrets are set:
   ```bash
   dotnet user-secrets list
   ```

### Alternative: Use appsettings.Development.json

If you prefer, create `appsettings.Development.json` (this file is gitignored):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Information"
    }
  },
  "Database": {
    "ConnectionString": "mongodb+srv://oruk_dev_user:YOUR_PASSWORD@oruk-dev.xxxxx.mongodb.net/?retryWrites=true&w=majority",
    "DatabaseName": "oruk_dev",
    "ServicesCollection": "services",
    "ColumnsCollection": "columns",
    "ViewsCollection": "views"
  },
  "Validator": {
    "dashboardTestingEnabled": true,
    "dashboardTestingPeriod": 24
  }
}
```

### Build the Project

```bash
# From OpenReferralApi/OpenReferralApi directory
dotnet build
```

If build succeeds, you're ready to run!

### Navigate back to solution root

```bash
cd ..
```

---

## Running the Development Environment

Now let's start both applications:

### Option 1: Run Everything Manually

**Terminal 1 - Backend API:**
```bash
cd OpenReferralApi/OpenReferralApi
dotnet run
# Or with hot reload:
dotnet watch run
```

Wait for:
```
Now listening on: http://localhost:6969
Application started. Press Ctrl+C to shut down.
```

**Terminal 2 - Frontend:**
```bash
cd oruk-standard-and-website
yarn dev
```

Wait for:
```
▲ Next.js 16.1.2
- Local:        http://localhost:3000
✓ Ready in 2.5s
```

### Option 2: Using VS Code Tasks

Open both projects in VS Code (File → Add Folder to Workspace).

Create `.vscode/tasks.json` in workspace root:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run API",
      "type": "shell",
      "command": "dotnet",
      "args": ["watch", "run"],
      "options": {
        "cwd": "${workspaceFolder}/OpenReferralApi/OpenReferralApi"
      },
      "isBackground": true,
      "problemMatcher": "$msCompile"
    },
    {
      "label": "Run Frontend",
      "type": "shell",
      "command": "yarn",
      "args": ["dev"],
      "options": {
        "cwd": "${workspaceFolder}/oruk-standard-and-website"
      },
      "isBackground": true,
      "problemMatcher": []
    },
    {
      "label": "Run All",
      "dependsOn": ["Run API", "Run Frontend"],
      "problemMatcher": []
    }
  ]
}
```

Then: Terminal → Run Task → "Run All"

### Verify Everything is Running

Open your browser and check:

1. **Frontend**: [http://localhost:3000](http://localhost:3000)
   - Should see the Open Referral UK homepage

2. **Backend API (Swagger)**: [http://localhost:6969](http://localhost:6969)
   - Should see interactive API documentation

3. **Health Check**: [http://localhost:6969/health-check](http://localhost:6969/health-check)
   - Should return `{"status":"Healthy"}`

**Success!** 🎉 Your development environment is now running.

---

## Development Workflow

### Making Changes

#### Frontend (oruk-standard-and-website)

The Next.js development server supports **hot reloading**:
- Edit any `.tsx`, `.ts`, `.css` file
- Save the file
- Browser automatically refreshes

**Key directories:**
- `src/app/` - Next.js app router pages
- `src/components/` - React components
- `content/` - Markdown content files
- `src/lib/` - Utilities and helpers

#### Backend (OpenReferralApi)

With `dotnet watch run`, changes to `.cs` files automatically reload the application.

**Key directories:**
- `OpenReferralApi/Controllers/` - API endpoints
- `OpenReferralApi.Core/Services/` - Business logic
- `OpenReferralApi.Core/Models/` - Data models
- `OpenReferralApi/Schemas/` - JSON schemas for validation

### Git Workflow

1. **Create a feature branch:**
   ```bash
   git checkout -b feature/my-new-feature
   ```

2. **Make your changes**

3. **Commit frequently:**
   ```bash
   git add .
   git commit -m "feat: add new feature description"
   ```

4. **Push to remote:**
   ```bash
   git push origin feature/my-new-feature
   ```

5. **Create Pull Request** on GitHub

### Code Quality Checks

**Before committing** (frontend):
```bash
cd oruk-standard-and-website
yarn lint          # Fix linting issues
yarn type-check    # Check TypeScript types
yarn test          # Run unit tests
```

**Before committing** (backend):
```bash
cd OpenReferralApi
dotnet build       # Ensure builds successfully
dotnet test        # Run unit tests
```

---

## Testing

### Frontend Testing

**Unit Tests (Jest):**
```bash
cd oruk-standard-and-website
yarn test                    # Run once
yarn test:watch             # Watch mode
yarn test:coverage          # With coverage
```

**End-to-End Tests (Playwright):**
```bash
yarn e2e                    # Headless mode
yarn e2e --headed          # With browser UI
yarn e2e --debug           # Debug mode
```

### Backend Testing

**Unit Tests:**
```bash
cd OpenReferralApi
dotnet test                              # Run all tests
dotnet test --logger "console;verbosity=detailed"  # Verbose output
dotnet test --collect:"XPlat Code Coverage"        # With coverage
```

**Manual API Testing:**

1. **Use Swagger UI**: [http://localhost:6969](http://localhost:6969)
2. **Use VS Code REST Client**: Open `OpenReferralApi.http` file
3. **Use curl**:
   ```bash
   curl http://localhost:6969/health-check
   ```

---

## Common Issues and Troubleshooting

### Issue: MongoDB Connection Fails

**Symptoms:**
- API health check returns unhealthy
- Frontend dashboard shows no data
- Error: "Unable to connect to MongoDB"

**Solutions:**
1. Verify MongoDB Atlas connection string is correct
2. Ensure password doesn't contain special characters (URL encode if needed)
3. Check Network Access in MongoDB Atlas allows your IP
4. Test connection using [MongoDB Compass](https://www.mongodb.com/products/compass):
   - Download and install Compass
   - Paste connection string
   - Click "Connect"

### Issue: Port Already in Use

**Symptoms:**
- Error: "Address already in use"
- Can't start server

**Solutions:**

**Windows:**
```powershell
# Find process using port
netstat -ano | findstr :3000
netstat -ano | findstr :6969

# Kill process (replace PID)
taskkill /PID <PID> /F
```

**macOS/Linux:**
```bash
# Find process using port
lsof -i :3000
lsof -i :6969

# Kill process
kill -9 <PID>
```

### Issue: TypeScript Errors in Frontend

**Symptoms:**
- Red squiggly lines in VS Code
- Type errors when running `yarn type-check`

**Solutions:**
```bash
# Restart TypeScript server in VS Code
# Press: Cmd+Shift+P (Mac) or Ctrl+Shift+P (Windows)
# Type: "TypeScript: Restart TS Server"

# Or reinstall dependencies
rm -rf node_modules yarn.lock
yarn install
```

### Issue: .NET Build Fails

**Symptoms:**
- `dotnet build` fails
- Missing SDK errors

**Solutions:**
```bash
# Check .NET version
dotnet --version  # Should be 9.0.x

# Clear NuGet cache
dotnet nuget locals all --clear

# Restore packages
dotnet restore --force

# Rebuild
dotnet clean
dotnet build
```

### Issue: Environment Variables Not Loading

**Symptoms:**
- Application can't find configuration
- Errors about missing connection strings

**Solutions:**

**Frontend (.env.local):**
```bash
# Ensure file exists
ls -la .env.local  # macOS/Linux
dir .env.local     # Windows

# Restart dev server after changing .env.local
```

**Backend (User Secrets):**
```bash
cd OpenReferralApi/OpenReferralApi
dotnet user-secrets list  # Verify secrets are set

# If missing, re-add them
dotnet user-secrets set "Database:ConnectionString" "your-connection-string"
```

### Issue: Hot Reload Not Working

**Frontend:**
```bash
# Try clearing Next.js cache
rm -rf .next
yarn dev
```

**Backend:**
```bash
# Ensure you're using watch mode
dotnet watch run
```

### Issue: GitHub Integration Errors

**Symptoms:**
- Registration form fails
- GitHub issue creation fails

**Solutions:**
- GitHub integration is **optional** for development
- You can comment out GitHub-related code temporarily
- Ask team lead for proper GitHub App credentials if needed

---

## Next Steps

Now that your environment is set up, here's how to become productive:

### 1. Familiarize Yourself with the Codebase

**Frontend:**
- Read through [oruk-standard-and-website/README.md](oruk-standard-and-website/README.md)
- Explore `src/app/` to understand routing
- Look at `src/components/` for reusable components
- Check `content/` to see how content is managed

**Backend:**
- Read through [OpenReferralApi/README.md](OpenReferralApi/README.md)
- Explore the docs in `OpenReferralApi/docs/`
- Review `Controllers/` to understand API endpoints
- Check `Services/` for business logic

### 2. Pick Up Your First Task

1. Check the project's GitHub Issues
2. Look for issues labeled `good first issue` or `help wanted`
3. Comment on the issue to claim it
4. Create a branch and start coding!

### 3. Join the Community

- **Community Forum**: [forum.openreferraluk.org](https://forum.openreferraluk.org/)
- **Team Chat**: Ask your team lead for Slack/Teams invite
- **Standups**: Attend daily/weekly team meetings

### 4. Learn the Standards

- Read the [Open Referral UK Standard](https://openreferraluk.org/)
- Understand HSDS (Human Services Data Specification)
- Review the API specifications in `src/specifications/`

### 5. Review Development Practices

**Frontend:**
- Component-based architecture with React
- Server Components vs Client Components in Next.js 16
- CSS Modules for styling
- Markdown-driven content

**Backend:**
- RESTful API design
- Repository pattern for data access
- Dependency injection
- Async/await patterns

### 6. Useful Commands Reference

**Frontend:**
```bash
yarn dev              # Start dev server
yarn build            # Production build
yarn start            # Start production server
yarn test             # Run tests
yarn test:watch       # Tests in watch mode
yarn e2e              # E2E tests
yarn lint             # Lint and fix
yarn tidy             # Format with Prettier
yarn type-check       # TypeScript type checking
```

**Backend:**
```bash
dotnet run            # Run application
dotnet watch run      # Run with hot reload
dotnet build          # Build solution
dotnet test           # Run tests
dotnet clean          # Clean build artifacts
dotnet restore        # Restore dependencies
```

---

## Additional Resources

### Documentation

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [ASP.NET Core Documentation](https://docs.microsoft.com/aspnet/core)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Open Referral UK](https://openreferraluk.org/)

### Tools

- [MongoDB Compass](https://www.mongodb.com/products/compass) - GUI for MongoDB
- [Postman](https://www.postman.com/) - API testing
- [GitHub Desktop](https://desktop.github.com/) - Git GUI client

### Community

- [Open Referral Global Forum](https://forum.openreferral.org/)
- [Open Referral UK Forum](https://forum.openreferraluk.org/)
- [GitHub Discussions](https://github.com/tpximpact/oruk-standard-and-website/discussions)

---

## Getting Help

If you're stuck:

1. **Check existing documentation** in the `/docs` folders
2. **Search GitHub Issues** for similar problems
3. **Ask in community forums**
4. **Reach out to the team** via Slack/Teams
5. **Create a GitHub Issue** with detailed information:
   - What you were trying to do
   - What happened instead
   - Error messages and logs
   - Your environment (OS, Node version, .NET version)

---

## Conclusion

Congratulations! You now have a fully functional local development environment for Open Referral UK. 

**Quick Start Summary:**
1. ✅ Installed prerequisites (Node.js, .NET, Git, Docker)
2. ✅ Set up VS Code with extensions
3. ✅ Created MongoDB Atlas cluster
4. ✅ Cloned both repositories
5. ✅ Configured environment variables
6. ✅ Started both frontend and backend
7. ✅ Verified everything works

**What's Next?**
- Explore the codebase
- Pick up your first task
- Join the community
- Start contributing!

Welcome to the team! 🚀

---

**Document Version**: 1.0  
**Last Updated**: January 15, 2026  
**Maintained By**: TPX Impact Development Team

For updates to this document, please submit a pull request or create an issue.
