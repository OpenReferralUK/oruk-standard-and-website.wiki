# MHCLG-ORUK (OpenReferralUK) Wiki

Welcome to the MHCLG-ORUK project wiki. This wiki provides developer documentation, guides, and reference materials for contributing to the Open Referral UK platform.

## 📖 About the Project

MHCLG-ORUK (OpenReferralUK) is a repository that implements the Open Referral concepts for UK service directories. This project is a web application built with Next.js, React, and TypeScript, providing a discoverable, consistent directory of social, health and community support services using OpenReferral standards.

**Status:** Active development — check [Issues](https://github.com/tpximpact/mhclg-oruk/issues) and [Pull Requests](https://github.com/tpximpact/mhclg-oruk/pulls) for current work.

## 🎯 Project Goals

- Implement an OpenReferral-compatible data model for UK service directories
- Provide an easy local development environment and deployment instructions
- Maintain clear contribution guidelines and code quality through tests and linters
- Make data import/export workflows reproducible and auditable

## 📚 Documentation

### Main Repository Documentation

The primary technical documentation is maintained in the main repository's `docs/` folder:

- **[README.md](https://github.com/tpximpact/mhclg-oruk/blob/main/README.md)** - Project overview, quick start, and getting started guide
- **[ARCHITECTURE.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/ARCHITECTURE.md)** - Current technical architecture and design decisions
- **[CI-CD.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/CI-CD.md)** - Continuous integration and deployment pipeline
- **[IMPROVEMENTS.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/IMPROVEMENTS.md)** - Recent improvements and enhancements
- **[README.docker.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/README.docker.md)** - Docker development environment
- **[Legacy Documentation](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/legacy-documentation-and-design-decisions.md)** - Archived wiki pages (Architecture, Requirements, Strategy, Workplan)

### Active Wiki Pages

#### Developer Resources

- **[Developer Onboarding Guide](https://github.com/tpximpact/mhclg-oruk/wiki/Developer-Onboarding-Guide)** - Get started with development
- **[Development Setup](https://github.com/tpximpact/mhclg-oruk/wiki/Development-Setup)** - Setting up your local environment
- **[Testing Guide](https://github.com/tpximpact/mhclg-oruk/wiki/Testing-Guide)** - Testing practices and guidelines
- **[Testing GitHub Integration](https://github.com/tpximpact/mhclg-oruk/wiki/Testing-GitHub-Integration)** - GitHub integration testing

#### Technical Guides

- **[Managing Content](https://github.com/tpximpact/mhclg-oruk/wiki/Managing-Content)** - Content management and markdown usage
- **[Subdomain Routing](https://github.com/tpximpact/mhclg-oruk/wiki/Subdomain-Routing)** - Subdomain configuration and routing
- **[GitHub Issue Creation for Service Verification](https://github.com/tpximpact/mhclg-oruk/wiki/GitHub-Issue-Creation-for-Service-Verification)** - Automated issue creation workflow

#### Accessibility

- **[A11y](https://github.com/tpximpact/mhclg-oruk/wiki/A11y)** - Accessibility guidelines and testing

## 🚀 Quick Start

### For Users

Visit the live site: **[openreferraluk.org](https://openreferraluk.org)**

### For Developers

```bash
# 1. Clone the repository
git clone https://github.com/tpximpact/mhclg-oruk.git
cd mhclg-oruk

# 2. Install dependencies
yarn install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your configuration

# 4. Start development server
yarn dev

# 5. Open in browser
open http://localhost:3000
```

For detailed setup instructions, see the [Development Setup](https://github.com/tpximpact/mhclg-oruk/wiki/Development-Setup) page.

## 🛠️ Tech Stack

- **JavaScript**: 44.9% | **TypeScript**: 37.2% | **CSS**: 17.9%
- **Framework**: Next.js 16.1.6 with React 19.2.4
- **Database**: MongoDB 7.0.0
- **Schema Validation**: Zod 4.3.6
- **Testing**: Jest 30, Playwright 1.58
- **Deployment**: Vercel with CI/CD
- **Version Control**: Git with Husky pre-commit hooks

For the complete dependency list, see [package.json](https://github.com/tpximpact/mhclg-oruk/blob/main/package.json).

## 🤝 Contributing

We welcome contributions! Here's how to get involved:

1. **Fork the repository** and create a feature branch
2. **Follow code style** and commit message conventions
3. **Include tests** for new features or bug fixes
4. **Open a Pull Request** against the `main` branch with a clear description
5. **Link to issues** when appropriate

For detailed contribution guidelines, see the [Developer Onboarding Guide](https://github.com/tpximpact/mhclg-oruk/wiki/Developer-Onboarding-Guide).

### Development Workflow

```bash
# Code quality checks
yarn lint              # Lint and auto-fix
yarn type-check        # TypeScript validation
yarn validate          # Run all checks (lint + types + tests)

# Testing
yarn test              # Unit tests
yarn test:coverage     # Coverage report
yarn e2e               # End-to-end tests

# Building
yarn build             # Production build
yarn start             # Serve production build
```

## 🔗 Important Links

### Project Resources

- **Repository**: [github.com/tpximpact/mhclg-oruk](https://github.com/tpximpact/mhclg-oruk)
- **Issues**: [github.com/tpximpact/mhclg-oruk/issues](https://github.com/tpximpact/mhclg-oruk/issues)
- **Pull Requests**: [github.com/tpximpact/mhclg-oruk/pulls](https://github.com/tpximpact/mhclg-oruk/pulls)
- **Releases**: [github.com/tpximpact/mhclg-oruk/releases](https://github.com/tpximpact/mhclg-oruk/releases)
- **Actions (CI/CD)**: [github.com/tpximpact/mhclg-oruk/actions](https://github.com/tpximpact/mhclg-oruk/actions)

### Live Sites

- **Production**: [openreferraluk.org](https://openreferraluk.org)
- **Staging**: [staging.openreferraluk.org](https://staging.openreferraluk.org)

### External Services

- **Dashboard**: [openreferraluk.org/developers/dashboard](https://openreferraluk.org/developers/dashboard)
- **Validator**: [openreferraluk.org/developers/validator](https://openreferraluk.org/developers/validator)
- **API Documentation**: [openreferraluk.org/developers/api](https://openreferraluk.org/developers/api)

## 📋 Archived Documentation

The following wiki pages have been consolidated into the main repository for better version control:

- **Architecture** → Moved to [docs/legacy-documentation-and-design-decisions.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/legacy-documentation-and-design-decisions.md)
- **Requirements** → Moved to [docs/legacy-documentation-and-design-decisions.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/legacy-documentation-and-design-decisions.md)
- **Strategy** → Moved to [docs/legacy-documentation-and-design-decisions.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/legacy-documentation-and-design-decisions.md)
- **Workplan** → Moved to [docs/legacy-documentation-and-design-decisions.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/legacy-documentation-and-design-decisions.md)

For current architecture and technical decisions, see [ARCHITECTURE.md](https://github.com/tpximpact/mhclg-oruk/blob/main/docs/ARCHITECTURE.md).

## 🐛 Reporting Issues & Support

- **Bugs & Feature Requests**: Open a [GitHub issue](https://github.com/tpximpact/mhclg-oruk/issues/new)
- **Security Issues**: Report privately to the maintainers
- **Questions**: Use GitHub Discussions or mention maintainers in issues

## 📄 License

This project uses dual licensing:

- **Content & Documentation**: [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)
- **Source Code**: [BSD 3-Clause License](https://github.com/tpximpact/mhclg-oruk/blob/main/LICENSE)

See the [LICENSE](https://github.com/tpximpact/mhclg-oruk/blob/main/LICENSE) file for complete terms.

## 👥 Contact / Maintainers

- **Primary Repo**: [github.com/tpximpact/mhclg-oruk](https://github.com/tpximpact/mhclg-oruk)
- **Issues & PRs**: Best way to engage with contributors
- **Private Contact**: Reach out to maintainers directly for sensitive matters

---

### 📝 Clone this wiki locally

```bash
git clone https://github.com/tpximpact/mhclg-oruk.wiki.git
```

---

*Last updated: January 28, 2026*
