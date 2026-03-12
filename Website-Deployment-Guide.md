# Website Deployment Guide

This comprehensive guide details the end-to-end setup and deployment of the **OpenReferralUK Website** (Next.js 16+ App Router). It uses **MongoDB Atlas** for persistence and **Vercel** for hosting, previews, and automated deployments.

**Branching & Release Workflow (Enforced)**

1. All development happens in **feature/*** or **bugfix/*** branches
2. Pull Requests are created **into staging** → code is automatically deployed to staging environment for testing/QA
3. After successful testing in staging → create a PR **from staging → main**
4. **Only merges into main are allowed from staging** (enforced via branch protection rules)
5. Merge to main → automatic production deployment on Vercel

This creates a strict promotion path: feature → staging (test) → main (production)

---

## Table of Contents

- [Website Deployment Guide](#website-deployment-guide)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
    - [What This Guide Covers](#what-this-guide-covers)
  - [MongoDB Atlas Setup](#mongodb-atlas-setup)
    - [Step 1: Create a Project and Cluster](#step-1-create-a-project-and-cluster)
    - [Step 2: Configure Network Security](#step-2-configure-network-security)
    - [Step 3: Database User \& Connectivity](#step-3-database-user--connectivity)
  - [Vercel Dashboard Configuration](#vercel-dashboard-configuration)
    - [Step 1: Create / Link Project](#step-1-create--link-project)
    - [Step 2: Git Integration](#step-2-git-integration)
    - [Step 3: Domain Configuration](#step-3-domain-configuration)
  - [Required Environment Variables](#required-environment-variables)
    - [GitHub Issue Creation for Service Registration](#github-issue-creation-for-service-registration)
  - [GitHub Branch Strategy \& Environments](#github-branch-strategy--environments)
  - [Automated CI/CD with Vercel](#automated-cicd-with-vercel)
  - [GitHub Actions for Code Quality \& Security](#github-actions-for-code-quality--security)
  - [Recommended Branch Protection Rule Configuration](#recommended-branch-protection-rule-configuration)
    - [Rule for `main` (Production)](#rule-for-main-production)
    - [Rule for `staging`](#rule-for-staging)
  - [Post-Deployment Verification](#post-deployment-verification)
  - [Troubleshooting](#troubleshooting)
    - [Vercel](#vercel)
    - [Database](#database)
    - [GitHub Actions / Protection](#github-actions--protection)

---

## Overview

### What This Guide Covers

- MongoDB Atlas setup
- Vercel project & environment configuration
- Strict branching workflow with enforced promotion path
- Vercel auto-deployments (previews + staging + production)
- GitHub Actions quality & security gates
- Branch protection rules to prevent direct pushes/merges to main

---

## MongoDB Atlas Setup

This section assumes you have an existing MongoDB Atlas account. We focus on creating isolated environments for the website.

### Step 1: Create a Project and Cluster

1. Log in to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
2. Click the project dropdown → **New Project**.
3. Name it `OpenReferralUK-Website`.
4. Click **Create**.
5. Click **Build a Database** or **Create**.
6. Select **M0 (Free)** for testing/staging or **M2/M5** for production.
7. Choose **AWS** provider and **London (eu-west-2)** (or closest region).
8. Click **Create Cluster**.

### Step 2: Configure Network Security

1. Go to **Network Access** (Security section).
2. Click **Add IP Address**.
3. For staging/preview/development: select **Allow Access from Anywhere** (`0.0.0.0/0`).
4. For production: restrict to Vercel's outbound IP ranges or use VPC peering.

### Step 3: Database User & Connectivity

1. Go to **Database Access** (Security section).
2. Click **Add New Database User**.
3. Select **Password** authentication.
4. Create secure username (e.g. `oruk-website-prod`) and strong password.
5. Assign **readWriteAnyDatabase** role.
6. Go to **Clusters** → **Connect** → **Drivers** → Node.js.
7. Copy **SRV?** connection string, replace `<username>` and `<password>`.
8. Append database name (e.g. `/oruk-prod?retryWrites=true&w=majority`).

Save separate strings for staging (`oruk-staging`) and production (`oruk-prod`).

---

## Vercel Dashboard Configuration

### Step 1: Create / Link Project

1. Log in to [Vercel Dashboard](https://vercel.com/dashboard).
2. **Add New** → **Project**.
3. Import GitHub repo: `OpenReferralUK/oruk-standard-and-website`.
4. Framework Preset: **Next.js** (auto-detected).
5. Leave build settings as default:
   - Build Command: `yarn build` (or leave blank)
   - Output Directory: `.next`
   - Install Command: `yarn install`

### Step 2: Git Integration

1. **Settings** → **Git**.
2. Production Branch: `main`.
3. `staging` branch → persistent staging previews.
4. Feature branches (`feature/*`) generate temporary preview URLs.

### Step 3: Domain Configuration

1. **Domains** tab:
   - Production: `openreferraluk.org` → assign to `main`
   - Staging: `staging.openreferraluk.org` → assign to `staging` branch previews

---

## Required Environment Variables

Add in Vercel dashboard — separate scopes for **Production** and **Preview**.

| Variable                        | Description                                      | Production Example                     | Preview/Staging Example                |
|---------------------------------|--------------------------------------------------|----------------------------------------|----------------------------------------|
| `MONGODB_URI`                   | Full MongoDB SRV connection string               | `mongodb+srv://...`                    | `mongodb+srv://...`                    |
| `MONGODB_DB`                    | Database name                                    | `oruk-prod`                            | `oruk-staging`                         |
| `NEXTAUTH_URL`                  | Deployment base URL                              | `https://openreferraluk.org`                  | `https://staging.openreferraluk.org`          |
| `OPENAPI_VALIDATOR_ENDPOINT`    | Validator API URL                                | get this from your validator instance  | from heroku staging validator              |
| `USE_COOKIES` / `USE_NAV` / `USE_NOWARRANTY` | Feature flags                  | `true` / `true` / `false`              | same or adjusted for testing           |

### GitHub Issue Creation for Service Registration

| Variable                     | Description                                      |
|------------------------------|--------------------------------------------------|
| `GITHUB_CLIENT_ID`           | GitHub App Client ID                             |
| `GITHUB_APP_PRIVATE_KEY`     | PEM private key (as multiline string)            |
| `GITHUB_INSTALLATION_ID`     | Installation ID of the GitHub App                |
| `GITHUB_REPO_OWNER`          | Repository owner (e.g. `OpenReferralUK`)         |
| `GITHUB_REPO_NAME`           | Repository name (e.g. `oruk-standard-and-website`) |
| `GITHUB_ISSUE_ASSIGNEES`     | Comma-separated usernames to assign issues to    |

Add production values to **Production** scope and staging/preview values to **Preview** scope (with overrides for `staging` branch if needed).

---

## GitHub Branch Strategy & Environments

| Branch          | Purpose                          | Vercel Deployment              | Database       | Approval / Testing Required          |
|-----------------|----------------------------------|--------------------------------|----------------|--------------------------------------|
| `feature/*`     | Development                      | Temporary Preview URL          | oruk-staging   | PR review + CI                       |
| `staging`       | Integration / QA / Staging       | Persistent staging domain      | oruk-staging   | Manual testing in staging            |
| `main`          | Production                       | Live production domain         | oruk-prod      | PR from **staging only** + full CI   |

**Enforced rule**: Merges to `main` must come from `staging`.

---

## Automated CI/CD with Vercel

Vercel deploys automatically:

- Any push/PR → Preview deployment
- Push to `staging` → Updates staging environment
- Merge to `main` (only from staging) → Production deployment → Creates Release

---

## GitHub Actions for Code Quality & Security

File: `.github/workflows/ci.yml`

```yaml
name: CI/CD Pipeline

on:
  pull_request:
    branches: [main, staging]
  push:
    branches: [main, staging]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  NODE_VERSION: '20'

permissions:
  contents: read
  security-events: write # Required for Trivy SARIF upload

jobs:
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Setup Node.js
        uses: actions/setup-node@v6.2.0
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'yarn'

      - name: Install dependencies
        run: yarn install --frozen-lockfile

      - name: Cache Next.js build
        uses: actions/cache@v5.0.3
        with:
          path: .next/cache
          key: ${{ runner.os }}-nextjs-${{ hashFiles('**/yarn.lock') }}-${{ hashFiles('**/*.{js,jsx,ts,tsx}') }}

      - name: Build application
        run: yarn build

      - name: Run tests with coverage
        run: yarn test --coverage --passWithNoTests

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v5.5.2
        with:
          directory: ./coverage
          fail_ci_if_error: false

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: ./coverage/**/*

  code-quality:
    name: Code Quality (Lint + Type Check)
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Setup Node.js
        uses: actions/setup-node@v6.2.0
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'yarn'

      - name: Install dependencies
        run: yarn install --frozen-lockfile

      - name: Run ESLint
        run: yarn lint

      - name: Run type checking
        run: yarn tsc --noEmit

  security-scan:
    name: Trivy Filesystem Scan
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Run Trivy (filesystem)
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'

      - name: Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v4.32.2
        with:
          sarif_file: 'trivy-results.sarif'

  accessibility-tests:
    name: Accessibility Tests (Playwright)
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Setup Node.js
        uses: actions/setup-node@v6.2.0
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'yarn'

      - name: Install dependencies
        run: yarn install --frozen-lockfile

      - name: Install Playwright Browsers
        run: npx playwright install --with-deps chromium

      - name: Run accessibility tests
        run: yarn e2e src/e2e/accessibility.spec.ts
        env:
          CI: true

      - name: Upload reports
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: accessibility-and-playwright-reports
          path: |
            accessibility-report/
            playwright-report/
          retention-days: 30

  docker-build:
    name: Build & Scan Docker Image
    runs-on: ubuntu-latest
    needs: [build-and-test, code-quality, security-scan, accessibility-tests]
    if: github.event_name == 'pull_request' && github.base_ref == 'main' # Only on PRs targeting main (as per your original comment)

    steps:
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3.12.0

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3.7.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata & build/push
        uses: docker/build-push-action@v6.18.0
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:sha-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Trivy image scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:sha-${{ github.sha }}
          format: 'sarif'
          output: 'docker-trivy-results.sarif'

      - name: Upload Docker Trivy results
        uses: github/codeql-action/upload-sarif@v4.32.2
        with:
          sarif_file: 'docker-trivy-results.sarif'

  zap-scan:
    name: OWASP ZAP Security Test
    runs-on: ubuntu-latest
    needs: docker-build
    if: github.event_name == 'pull_request' && github.base_ref == 'main' # Only when Docker job ran

    steps:
      # ... (your existing ZAP steps, but with these improvements)
      - name: Checkout code
        uses: actions/checkout@v6.0.2

      - name: Log in to GitHub Container Registry & pull image
        uses: docker/login-action@v3.7.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull Docker image
        run: docker pull ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:sha-${{ github.sha }}

      - name: Create Docker network
        run: docker network create zap-test-network

      - name: Start application container
        run: |
          docker run -d --name test-app \
            --network zap-test-network \
            -p 3000:3000 \
            ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}:sha-${{ github.sha }}

          # Wait for application to be ready
          echo "Waiting for application to start..."
          sleep 10

          # Show container logs for debugging
          echo "Container logs:"
          docker logs test-app

          # Health check with better error reporting
          echo "Starting health check..."
          for i in {1..30}; do
            if curl -f http://localhost:3000/api/health > /dev/null 2>&1; then
              echo "✓ Application health check passed (/api/health)"
              break
            fi
            if [ $i -eq 30 ]; then
              echo "✗ Application failed to become ready after 60 seconds"
              echo "Final container logs:"
              docker logs test-app
              exit 1
            fi
            echo "Waiting for application... ($i/30)"
            sleep 2
          done

          # Test from within the network
          docker run --rm --network zap-test-network curlimages/curl:latest \
            curl -f http://test-app:3000 -I || echo "Warning: Cannot reach app from Docker network"

      - name: Prepare ZAP workspace
        run: |
          # Create a temporary directory for ZAP reports with proper permissions
          mkdir -p ${{ github.workspace }}/zap-reports
          chmod 777 ${{ github.workspace }}/zap-reports

      - name: Run OWASP ZAP Baseline Scan
        run: |
          docker run --rm \
            --network zap-test-network \
            -v ${{ github.workspace }}/zap-reports:/zap/wrk/:rw \
            ghcr.io/zaproxy/zaproxy:stable \
            zap-baseline.py \
            -t http://test-app:3000 \
            -J report_json.json \
            -w report_md.md \
            -r report_html.html \
            -I || echo "ZAP scan completed with findings"
        continue-on-error: true

      - name: Check ZAP results
        if: always()
        run: |
          echo "=== ZAP Reports Directory ==="
          ls -lah ${{ github.workspace }}/zap-reports/ || echo "Directory does not exist or is empty"
          echo ""
          if [ -f ${{ github.workspace }}/zap-reports/report_json.json ]; then
            echo "✓ ZAP JSON report found"
          else
            echo "✗ ZAP JSON report missing"
          fi
          if [ -f ${{ github.workspace }}/zap-reports/report_md.md ]; then
            echo "✓ ZAP Markdown report found"
          else
            echo "✗ ZAP Markdown report missing"
          fi
          if [ -f ${{ github.workspace }}/zap-reports/report_html.html ]; then
            echo "✓ ZAP HTML report found"
          else
            echo "✗ ZAP HTML report missing"
          fi

      - name: Upload ZAP results
        if: always()
        uses: actions/upload-artifact@v6.0.0
        with:
          name: zap-scan-results
          path: zap-reports/
          if-no-files-found: warn

      - name: Stop application container
        if: always()
        run: |
          docker stop test-app || true
          docker rm test-app || true
          docker network rm zap-test-network || true
```

---

## Recommended Branch Protection Rule Configuration

### Rule for `main` (Production)

Branch pattern: `main`

- Require a pull request before merging → Yes
- Require approvals → 1–2
- Dismiss stale approvals → Yes
- Require status checks to pass before merging → Yes  
  Required checks:
  - `staging-to-main-only`
  - `build-and-test`
  - `code-quality`
  - `security-scan`
  - `accessibility-tests`
  - `docker-build-and-scan` (recommended)
  - `zap-scan` (recommended)
- Require conversation resolution → Yes
- **Include administrators** → Yes

### Rule for `staging`

Branch pattern: `staging`

- Require a pull request before merging → Yes
- Require approvals → 1 (or 0 for small teams)
- Require status checks → Yes  
  Required checks:
  - `build-and-test`
  - `code-quality`
  - `security-scan`
  - `accessibility-tests`
- Require conversation resolution → Yes
- **Include administrators** → Yes

**Enforcement note**: Direct pushes to `main` are blocked. PRs targeting `main` from branches other than `staging` are allowed by GitHub rules but can be rejected via team process / CODEOWNERS / custom merge restrictions if needed.

---

## Post-Deployment Verification

- Homepage loads
- Validator form works
- Dashboard/data pages load
- Check Vercel **Deployments**, **Analytics**, **Functions** logs
- Review GitHub Security tab for alerts

---

## Troubleshooting

### Vercel

- Build fails → check `yarn.lock`, Node version
- 404 on pages → verify ISR/SSG config
- Timeout → increase build timeout

### Database

- Connection refused → check Atlas Network Access (`0.0.0.0/0`)
- Auth failure → verify `MONGODB_URI` credentials

### GitHub Actions / Protection

- Checks not appearing → push once to branch, refresh
- Merge blocked → review failing jobs in PR Checks tab

For persistent issues → Vercel logs, Atlas logs, GitHub Actions logs.