# Open Referral UK - Developer Onboarding Guide

Welcome to the Open Referral UK project! This comprehensive guide will walk you through setting up your local development environment from scratch, whether you're working on Windows, macOS, or Linux.

## Table of Contents

- [Project Overview](#project-overview)
- [Prerequisites](#prerequisites)
  - [System Requirements](#system-requirements)
  - [Software Installation](#software-installation)
- [IDE Setup: Visual Studio Code](#ide-setup-visual-studio-code)
- [MongoDB Setup](#mongodb-setup)
- [Cloning the Repository](#cloning-the-repository)
- [Frontend Setup](#frontend-setup)
- [Running the Development Environment](#running-the-development-environment)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Common Issues and Troubleshooting](#common-issues-and-troubleshooting)
- [Next Steps](#next-steps)

---

## Project Overview

Open Referral UK (ORUK) is a comprehensive web platform for the Open Referral UK data standard.

### **oruk-standard-and-website** (Frontend)
- **Repository**: https://github.com/OpenReferralUK/oruk-standard-and-website
- **Technology**: Next.js 16 with React 19 and TypeScript 5.9
- **Purpose**: Public-facing website with API documentation, validator tools, dashboard, and content management
- **Port**: 3000

The application connects to **MongoDB** for storing service registrations and dashboard data.

---

## Prerequisites

### System Requirements

- **RAM**: Minimum 8GB (16GB recommended)
- **Disk Space**: At least 5GB free space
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

**Linux:**
```bash
sudo apt-get install git  # Debian/Ubuntu
sudo yum install git      # RHEL/CentOS
```

#### 2. **Node.js** (v20+ LTS required)

**Windows:**
- Download the LTS installer from [nodejs.org](https://nodejs.org/)
- Run installer and include npm
- Verify: `node --version` and `npm --version`

**macOS:**
- Install via Homebrew: `brew install node@20`
- Or download from [nodejs.org](https://nodejs.org/)
- Verify: `node --version` and `npm --version`

**Linux:**
```bash
# Using Node Version Manager (nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 20
nvm use 20
```

#### 3. **Yarn** (Package Manager)

After installing Node.js:
```bash
npm install -g yarn
# Verify
yarn --version
```

#### 4. **MongoDB** (Optional, required for dashboard features)

**Option A: Local Installation**
- Download: [MongoDB Community Edition](https://www.mongodb.com/try/download/community)
- Install following MongoDB's official guide for your OS
- Start MongoDB service

**Option B: MongoDB Atlas (Cloud)** - Recommended
- Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
- Create a free account
- Create a cluster and download connection string
- Much easier for team development!

---

## IDE Setup: Visual Studio Code

Visual Studio Code is the recommended IDE for this project.

### Installation

1. Download from [code.visualstudio.com](https://code.visualstudio.com/)
2. Install for your operating system

### Essential Extensions

Open VS Code and install these extensions:

1. **ESLint** (`dbaeumer.vscode-eslint`) - JavaScript/TypeScript linting
2. **Prettier - Code formatter** (`esbenp.prettier-vscode`) - Code formatting
3. **GitLens** (`eamodio.gitlens`) - Enhanced Git capabilities
4. **Error Lens** (`usernamehw.errorlens`) - Inline error highlighting
5. **ES7+ React/Redux/React-Native snippets** (`dsznajder.es7-react-js-snippets`)
6. **Path Intellisense** (`christian-kohler.path-intellisense`)
7. **Thunder Client** or **REST Client** - For API testing

### VS Code Settings

Create or update `.vscode/settings.json` in the project root:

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
    "**/.git": true,
    "**/coverage": true
  }
}
```

---

## MongoDB Setup

We recommend **MongoDB Atlas** (cloud-hosted) for development as it's easier to set up and share across the team.

### Option A: MongoDB Atlas (Recommended)

1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Click **"Try Free"** and sign up
3. Click **"Build a Database"**
4. Select **M0 FREE** tier
5. Choose a cloud provider and region
6. Cluster Name: `oruk-dev`
7. Click **"Create"**

### Configure Database Access

1. In the left sidebar, click **"Database Access"**
2. Click **"Add New Database User"**
3. Authentication Method: **Password**
4. Username: `oruk_dev_user`
5. Password: Click **"Autogenerate Secure Password"** and copy it
6. Database User Privileges: **Read and write to any database**
7. Click **"Add User"**

### Configure Network Access

1. In the left sidebar, click **"Network Access"**
2. Click **"Add IP Address"**
3. For development, click **"Allow Access from Anywhere"** (0.0.0.0/0)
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
6. Replace `<password>` with your actual password

**Keep this connection string handy** - you'll need it in the next steps.

### Option B: Local MongoDB

If you prefer local development:

```bash
# macOS (Homebrew)
brew services start mongodb-community

# Linux (Ubuntu)
sudo systemctl start mongod

# Windows
# Start MongoDB using MongoDB Compass or Windows Services
```

Default connection: `mongodb://localhost:27017`

---

## Cloning the Repository

Create a workspace directory and clone the repository:

**Windows (Command Prompt or PowerShell):**
```powershell
# Create workspace directory
mkdir C:\dev\TpxImpact
cd C:\dev\TpxImpact

# Clone repository
git clone https://github.com/OpenReferralUK/oruk-standard-and-website.git
cd oruk-standard-and-website

# Verify
dir
```

**macOS/Linux (Terminal):**
```bash
# Create workspace directory
mkdir -p ~/dev/TpxImpact
cd ~/dev/TpxImpact

# Clone repository
git clone https://github.com/OpenReferralUK/oruk-standard-and-website.git
cd oruk-standard-and-website

# Verify
ls -la
```

You should now see the project directory with all source files.

---

## Frontend Setup

### Install Dependencies

```bash
# Install all Node.js packages
yarn install
```

This will take 2-5 minutes and install all required packages.

### Configure Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.example .env.local
   ```

2. Open `.env.local` in your text editor and update:

```env
# Application Base URL
NEXTAUTH_URL=http://localhost:3000

# MongoDB Configuration
MONGODB_URI=mongodb+srv://oruk_dev_user:YOUR_PASSWORD@oruk-dev.xxxxx.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB=oruk_dev

# Feature Flags
USE_COOKIES=true
USE_NAV=true
USE_NOWARRANTY=true

# External Services (Optional - point to development services if available)
OPENAPI_VALIDATOR_ENDPOINT=https://dev-validator.example.com

# Development
NODE_ENV=development
LOG_LEVEL=info

# Optional: GitHub Integration (ask team lead for credentials)
# GITHUB_CLIENT_ID=
# GITHUB_APP_PRIVATE_KEY=
# GITHUB_INSTALLATION_ID=
# GITHUB_REPO_OWNER=
# GITHUB_REPO_NAME=
# GITHUB_ISSUE_ASSIGNEES=
```

**Important**: Replace `YOUR_PASSWORD` with your actual MongoDB password from the setup above.

### Verify Setup

```bash
# Check for TypeScript errors
yarn type-check

# Run linter
yarn lint:check

# Run tests
yarn test:ci
```

If there are no errors, your frontend is ready!

---

## Running the Development Environment

### Start the Development Server

```bash
yarn dev
```

Wait for this message:
```
▲ Next.js 16.1.6
- Local:        http://localhost:3000
✓ Ready in 2.5s
```

### Verify Everything is Running

Open your browser and check:

1. **Frontend**: [http://localhost:3000](http://localhost:3000)
   - Should see the Open Referral UK homepage
   - Navigation menu should be visible
   - Content pages should load

2. **Check Dashboard** (if MongoDB is configured):
   - [http://localhost:3000/developers/dashboard](http://localhost:3000/developers/dashboard)
   - Should load if MongoDB connection is working

**Success!** 🎉 Your development environment is now running.

### Running in the Background

If you want to run the development server in the background:

```bash
# Start in background
yarn dev &

# View logs
# Check terminal output

# Stop the server
# Press Ctrl+C in the terminal
```

---

## Development Workflow

### Making Changes

The Next.js development server supports **hot reloading**:
- Edit any `.tsx`, `.ts`, `.css`, or `.md` file
- Save the file
- Browser automatically refreshes

**Key directories:**
- `src/app/` - Next.js app router pages
- `src/components/` - React components
- `content/` - Markdown content files
- `src/lib/` - Utilities and MongoDB client
- `src/repositories/` - Data access layer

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

**Before committing:**
```bash
yarn lint          # Fix linting issues
yarn type-check    # Check TypeScript types
yarn test:ci       # Run unit tests
```

**Git hooks are configured** to run these checks automatically on commit via Husky and lint-staged.

---

## Testing

### End-to-End Testing with Playwright

```bash
# Run all E2E tests
yarn e2e

# Run specific test file
npx playwright test src/e2e/developers-validator.spec.ts

# Run tests in UI mode (interactive)
npx playwright test --ui

# Run tests in headed mode (see browser)
npx playwright test --headed
```

### Unit Testing with Vitest

```bash
# Run all unit tests
yarn test

# Run tests in watch mode (during development)
yarn test:watch

# Run tests with coverage
yarn test:coverage
```

### Test Coverage

Configuration files for testing:
- **E2E Tests**: `playwright.config.ts`
- **Unit Tests**: `vitest.config.ts`
- **Test Setup**: `vitest.setup.ts`

Test files are located in:
- **E2E Tests**: `src/e2e/`
- **Unit Tests**: `src/**/__tests__/`

---

## Common Issues and Troubleshooting

### Port 3000 Already in Use

If port 3000 is already in use:

```bash
# macOS/Linux: Find and kill process on port 3000
lsof -i :3000
kill -9 <PID>

# Windows: Find and kill process on port 3000
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

Or use a different port:
```bash
PORT=3001 yarn dev
```

### MongoDB Connection Error

```
Error: connect ECONNREFUSED 127.0.0.1:27017
```

**Solutions:**
1. Verify MongoDB is running (if local)
2. Check `MONGODB_URI` in `.env.local` is correct
3. Verify MongoDB Atlas IP whitelist includes your IP
4. Test connection string directly using MongoDB Compass

### TypeScript Errors

```bash
# Clear cache and rebuild
rm -rf .next
yarn type-check
```

### Node Modules Issues

```bash
# Clear and reinstall
rm -rf node_modules yarn.lock
yarn install
```

### Environment Variables Not Loading

1. Verify `.env.local` exists in the project root
2. Restart the development server: `Ctrl+C` then `yarn dev`
3. Environment variables only load on server startup

---

## Next Steps

1. **Read the Documentation**
   - [README.md](../README.md) - Project overview
   - [.docs/DevelopmentSetup.md](./DevelopmentSetup.md) - Quick setup guide
   - [.docs/TestingGuide.md](./TestingGuide.md) - Comprehensive testing guide
   - [GitHub Wiki](https://github.com/OpenReferralUK/oruk-standard-and-website/wiki) - Full technical documentation

2. **Explore the Codebase**
   - Check out the component library in `src/components/`
   - Review schemas in `src/models/`
   - Study the API proxy in `src/proxy.ts`

3. **Run Tests**
   - Familiarize yourself with the test suite
   - Run E2E tests to see the full application in action
   - Check test coverage with `yarn test:coverage`

4. **Try Development Tasks**
   - Create a new page in `content/`
   - Modify a component
   - Run `yarn dev` and see instant updates

5. **Get Help**
   - Check existing GitHub issues
   - Ask questions in pull request discussions
   - Review documentation for your specific use case

---

## Additional Resources

- **Repository**: [github.com/OpenReferralUK/oruk-standard-and-website](https://github.com/OpenReferralUK/oruk-standard-and-website)
- **Live Site**: [openreferraluk.org](https://openreferraluk.org)
- **Community Forum**: [forum.openreferraluk.org](https://forum.openreferraluk.org)
- **Node.js Docs**: [nodejs.org/docs](https://nodejs.org/docs)
- **Next.js Docs**: [nextjs.org/docs](https://nextjs.org/docs)
- **TypeScript Docs**: [typescriptlang.org](https://www.typescriptlang.org)
- **Yarn Docs**: [yarnpkg.com](https://yarnpkg.com)

Happy coding! 🚀