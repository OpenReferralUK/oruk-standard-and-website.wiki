# Open Referral UK Standard and Website Wiki

This wiki is the main technical handbook for the Open Referral UK standard and website project. Use it as the starting point for local setup, testing, deployment, content management, and operational workflows.

## Project Overview

The project delivers the Open Referral UK website and related developer tooling. The application is built with Next.js, React, TypeScript, and MongoDB, and supports public-facing content, developer resources, validation tooling, and service registration workflows.

Primary repository:
[OpenReferralUK/oruk-standard-and-website](https://github.com/OpenReferralUK/oruk-standard-and-website)

Live environments:

- Production: [openreferraluk.org](https://openreferraluk.org)
- Staging: [staging.openreferraluk.org](https://staging.openreferraluk.org)

## Start Here

If you are new to the project, read these pages in order:

1. [Developer Onboarding Guide](Developer-Onboarding-Guide)
2. [Development Setup](Development-Setup)
3. [Testing Guide](Testing-Guide)
4. [Website Deployment Guide](Website-Deployment-Guide)

## Quick Start

```bash
git clone https://github.com/OpenReferralUK/oruk-standard-and-website.git
cd oruk-standard-and-website
yarn install
cp .env.local.example .env.local
yarn dev
```

Open [http://localhost:3000](http://localhost:3000) once the app is running.

For the full environment setup, including MongoDB and environment variables, see [Development Setup](Development-Setup).

## Common Tasks

### Join the Project

- [Developer Onboarding Guide](Developer-Onboarding-Guide) for the full setup path
- [Development Setup](Development-Setup) for required software, environment variables, and local services

### Run Quality Checks

- [Testing Guide](Testing-Guide) for test strategy and commands
- [Testing GitHub Integration](Testing-GitHub-Integration) for GitHub app and integration testing

### Manage Website Content

- [Managing Website Content](Managing-Website-Content) for markdown, content updates, and publishing workflows

### Deploy and Operate

- [Website Deployment Guide](Website-Deployment-Guide) for Vercel, MongoDB Atlas, and branch promotion
- [Subdomain Routing](Subdomain-Routing) for routing and environment domain behaviour

### Work With Service Verification

- [GitHub Issue Creation for Service Verification](GitHub-Issue-Creation-for-Service-Verification) for the automated issue workflow

### Check Accessibility

- [Accessibility](Accessibility) for accessibility standards, review expectations, and testing guidance

## Documentation Index

### Contributor Guides

- [Developer Onboarding Guide](Developer-Onboarding-Guide)
- [Development Setup](Development-Setup)
- [Testing Guide](Testing-Guide)
- [Testing GitHub Integration](Testing-GitHub-Integration)

### Operational Guides

- [Managing Website Content](Managing-Website-Content)
- [Website Deployment Guide](Website-Deployment-Guide)
- [Subdomain Routing](Subdomain-Routing)
- [GitHub Issue Creation for Service Verification](GitHub-Issue-Creation-for-Service-Verification)

### Quality and Standards

- [Accessibility](Accessibility)

## Useful Commands

```bash
yarn dev
yarn test
yarn e2e
yarn lint
yarn build
```

Check the repository scripts for the full list of available commands:
[package.json](https://github.com/OpenReferralUK/oruk-standard-and-website/blob/main/package.json)

## Project Links

- Repository: [github.com/OpenReferralUK/oruk-standard-and-website](https://github.com/OpenReferralUK/oruk-standard-and-website)
- Issues: [github.com/OpenReferralUK/oruk-standard-and-website/issues](https://github.com/OpenReferralUK/oruk-standard-and-website/issues)
- Pull requests: [github.com/OpenReferralUK/oruk-standard-and-website/pulls](https://github.com/OpenReferralUK/oruk-standard-and-website/pulls)
- Actions: [github.com/OpenReferralUK/oruk-standard-and-website/actions](https://github.com/OpenReferralUK/oruk-standard-and-website/actions)
- Releases: [github.com/OpenReferralUK/oruk-standard-and-website/releases](https://github.com/OpenReferralUK/oruk-standard-and-website/releases)

Developer resources:

- Dashboard: [openreferraluk.org/developers/dashboard](https://openreferraluk.org/developers/dashboard)
- Validator: [openreferraluk.org/developers/validator](https://openreferraluk.org/developers/validator)
- API documentation: [openreferraluk.org/developers/api](https://openreferraluk.org/developers/api)

## Wiki Repository

```bash
git clone https://github.com/OpenReferralUK/oruk-standard-and-website.wiki.git
```