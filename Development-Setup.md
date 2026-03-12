# Development Setup Guide

This guide will help you set up the Open Referral UK project for local development.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

### Required Software

- **Node.js** (v18 or higher recommended)
  - Check version: `node --version`
  - Download from: [nodejs.org](https://nodejs.org/)
  
- **Yarn Package Manager** (v1.22 or higher)
  - Check version: `yarn --version`
  - Install via npm: `npm install -g yarn`
  - Or via homebrew (macOS): `brew install yarn`

- **MongoDB** (Optional, required for dashboard features)
  - Local installation: [MongoDB Community Edition](https://www.mongodb.com/try/download/community)
  - Or use MongoDB Atlas: [cloud.mongodb.com](https://cloud.mongodb.com/)
  - Default connection: `mongodb://localhost:27017`

- **Git**
  - Check version: `git --version`
  - Download from: [git-scm.com](https://git-scm.com/)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/tpximpact/oruk-standard-and-website.git
cd oruk-standard-and-website
```

### 2. Install Dependencies

```bash
yarn install
```

This will install all required dependencies listed in `package.json`, including:

**Main Dependencies:**
- Next.js 16 (React framework)
- React 19 (UI library)
- MongoDB driver (database)
- Marked (Markdown parser)
- Zod (schema validation)
- Various UI and utility libraries

**Development Dependencies:**
- TypeScript 5.9 (type checking)
- Jest (unit testing)
- Playwright (E2E testing)
- ESLint (code linting)
- Prettier (code formatting)

### 3. Configure Environment Variables

Create a local environment file by copying the example:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` and configure the following variables:

#### Essential Variables

```bash
# Application Base URL
NEXTAUTH_URL=http://localhost:3000

# MongoDB Configuration (required for dashboard features)
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=oruk
```

#### Optional API Endpoints

These endpoints connect to external services. They are optional for basic development:

```bash
# Dashboard data endpoint (for service feed monitoring)
DASHBOARD_ENDPOINT=

# Dashboard details endpoint (for feed status details)
DASHBOARD_DETAILS_ENDPOINT=

# Validator service endpoint (for ORUK feed validation)
VALIDATOR_ENDPOINT=

# Registration endpoint (for new service registration)
REGISTER_ENDPOINT=
```

#### Optional Feature Flags

```bash
# Enable/disable cookie consent banner (0 = disabled, 1 = enabled)
USE_COOKIES=0

# Enable/disable navigation (0 = disabled, 1 = enabled)
USE_NAV=1

# Show/hide warranty disclaimer (0 = hidden, 1 = shown)
USE_NOWARRANTY=0
```

#### Optional GitHub Integration

Required only if you need to create GitHub issues for service verification:

```bash
# GitHub App Configuration
GITHUB_APP_ID=              # Your GitHub App ID
GITHUB_INSTALLATION_ID=     # Installation ID from your GitHub App
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
...your private key here...
-----END RSA PRIVATE KEY-----"

# Repository Configuration
GITHUB_REPO_OWNER=          # e.g., "OpenReferralUK"
GITHUB_REPO_NAME=           # e.g., "oruk"
GITHUB_ISSUE_ASSIGNEES=     # Comma-separated list (optional)
```

**Note:** Multi-line private keys should have literal `\n` characters, which the application will convert to actual newlines.

### 4. Set Up MongoDB (Optional)

If you're working on dashboard features, you'll need MongoDB running:

#### Option A: Local MongoDB
```bash
# Start MongoDB service
# macOS (with Homebrew):
brew services start mongodb-community

# Linux (systemd):
sudo systemctl start mongod

# Or run directly:
mongod --dbpath /path/to/data/directory
```

#### Option B: MongoDB Atlas (Cloud)
1. Create a free cluster at [cloud.mongodb.com](https://cloud.mongodb.com/)
2. Get your connection string (e.g., `mongodb+srv://<user>:<password>@<cluster>.mongodb.net`)
3. Update `MONGODB_URI` in `.env.local`

### 5. Run the Development Server

```bash
yarn dev
```

The application will start at [http://localhost:3000](http://localhost:3000)

You should see output like:
```
▲ Next.js 16.0.7
- Local:        http://localhost:3000
- Ready in 2.3s
```

**Note:** The development server uses `NODE_OPTIONS=--no-webstorage` to disable certain browser APIs that may cause issues.

## Development Workflow

### Available Scripts

```bash
# Start development server with hot reload
yarn dev

# Build for production
yarn build

# Start production server (requires build first)
yarn start

# Run unit tests
yarn test

# Run tests in watch mode
yarn test:watch

# Run tests in CI mode (no watch, code coverage)
yarn test:ci

# Run end-to-end tests with Playwright
yarn e2e

# Lint code with ESLint and auto-fix issues
yarn lint

# Format code with Prettier
yarn tidy

# Update frontmatter in markdown files
yarn upd
```

### Testing

#### Unit Tests (Jest)
```bash
# Run all tests
yarn test

# Run tests in watch mode (recommended for development)
yarn test:watch

# Run specific test file
yarn test path/to/test-file.test.ts
```

#### End-to-End Tests (Playwright)
```bash
# Run E2E tests
yarn e2e

# Run E2E tests in UI mode (interactive)
npx playwright test --ui

# Run specific test file
npx playwright test src/e2e/specific-test.spec.ts
```

### Code Quality

#### Linting
```bash
# Check for linting errors and auto-fix
yarn lint

# Check without fixing
npx eslint .
```

#### Formatting
```bash
# Format all files with Prettier
yarn tidy

# Check formatting without changing files
npx prettier . --check
```

### Debugging

#### VS Code Configuration
The project includes TypeScript support. For optimal development experience:

1. Install recommended VS Code extensions
2. TypeScript errors will appear inline in the editor
3. Use breakpoints in VS Code's debugger

#### Browser DevTools
- Next.js provides source maps for easier debugging
- React Developer Tools extension is recommended
- Use `console.log()` statements (they appear in the terminal for Server Components)

## Project Structure Overview

```
oruk-standard-and-website/
├── src/
│   ├── app/              # Next.js App Router pages
│   ├── components/       # Reusable React components
│   ├── lib/             # MongoDB client and utilities
│   ├── models/          # Zod schemas for data validation
│   ├── repositories/    # Data access layer
│   ├── specifications/  # OpenAPI specs
│   ├── utilities/       # Helper functions
│   └── e2e/             # Playwright E2E tests
├── content/             # Markdown content files
│   ├── about/
│   ├── adopt/
│   ├── case-studies/
│   ├── community/
│   ├── developers/
│   └── info/
├── public/              # Static assets
├── docs/                # Documentation
└── [config files]       # TypeScript, Jest, Playwright, etc.
```

## Common Issues and Solutions

### Port Already in Use
If port 3000 is already taken:
```bash
# Use a different port
PORT=3001 yarn dev
```

### MongoDB Connection Issues
- Ensure MongoDB is running: `mongosh` (should connect successfully)
- Check `MONGODB_URI` in `.env.local`
- For Atlas, ensure your IP is whitelisted

### TypeScript Errors
```bash
# Check for TypeScript errors
npx tsc --noEmit

# TypeScript config is in tsconfig.json
```

### Module Not Found Errors
```bash
# Clear Next.js cache and reinstall
rm -rf .next node_modules
yarn install
```

### Hot Reload Not Working
- Try clearing the Next.js cache: `rm -rf .next`
- Restart the dev server
- Check that files are saved properly

## Next Steps

Once your development environment is set up:

1. **Explore the codebase** - Start with [src/app/page.js](../src/app/page.js) (homepage)
2. **Read the documentation** - Check [content/developers](../content/developers/) for technical docs
3. **Run the tests** - Ensure everything works: `yarn test`
4. **Make changes** - Follow the coding standards and commit conventions
5. **Join the community** - Visit [forum.openreferraluk.org](https://forum.openreferraluk.org/)

## Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev/)
- [MongoDB Node.js Driver](https://www.mongodb.com/docs/drivers/node/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Jest Testing Framework](https://jestjs.io/docs/getting-started)
- [Playwright Testing](https://playwright.dev/docs/intro)

## Getting Help

- **GitHub Issues**: [github.com/tpximpact/oruk-standard-and-website/issues](https://github.com/tpximpact/oruk-standard-and-website/issues)
- **Community Forum**: [forum.openreferraluk.org](https://forum.openreferraluk.org/)
- **International Forum**: [forum.openreferral.org](https://forum.openreferral.org/)

---

**Last Updated:** January 2026
