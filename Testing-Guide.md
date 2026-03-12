# Testing Guide

## Overview

This project uses a comprehensive testing strategy aligned with Next.js best practices as of August 2024. Our quality assurance approach prioritises **End-to-End (E2E) testing** using [Playwright](https://playwright.dev), with infrastructure in place for unit testing and visual component testing.

**⚠️ Important**: All testing should be performed against **development environments** or **staging environments**, never against production.

---

## End-to-End (E2E) Testing with Playwright

### Test Coverage

We maintain near-complete page coverage for E2E testing, covering:

- **Validator functionality** - Testing ORUK compliance checking with both pass and fail scenarios
- **Dashboard and Directory** - Testing service feed monitoring and directory navigation
- **Content Pages** - All static content pages defined in the sitemap
- **Dynamic Sections** - Programmatically generated pages from markdown content

### Running E2E Tests

```bash
# Run all E2E tests
yarn e2e

# Run specific test file
npx playwright test src/e2e/developers-validator.spec.ts

# Run tests in UI mode (interactive debugging)
npx playwright test --ui

# Run tests in headed mode (see browser)
npx playwright test --headed

# Run tests with specific browser
npx playwright test --project="Desktop Chrome"
```

### Test Configuration

E2E tests are configured via [playwright.config.ts](../playwright.config.ts):

- **Test Directory**: `/src/e2e`
- **Timeout**: 30 seconds per test
- **Retries**: 2 automatic retries on failure
- **Base URL**: `http://localhost:3000` (configurable via `PORT` environment variable)
- **Test Environment**: Uses test database via `MONGODB_DB` environment variable

### Test Environment Setup

Create a `.env.test` file for test-specific configuration:

```dotenv
# Test database - DO NOT use production database
MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=oruk_test

# Test API endpoints - point to development/staging services
VALIDATOR_ENDPOINT=https://dev-validator.example.com
DASHBOARD_ENDPOINT=https://dev-dashboard.example.com
DASHBOARD_DETAILS_ENDPOINT=https://dev-dashboard.example.com/details

# Development server port
PORT=3000
```

**Security Note**: Keep test credentials and endpoints separate from production. Never commit `.env.test` to version control.

### Available Test Files

| Test File | Purpose | Coverage |
|-----------|---------|----------|
| `pagesReachable.spec.ts` | Tests all pages return HTTP 200 and contain expected content | All static and dynamic pages |
| `developers-validator.spec.ts` | Tests validator functionality with pass/fail scenarios | Validator tool |
| `dashboard.spec.ts` | Tests dashboard page loading and basic functionality | Dashboard overview |
| `developers-dashboard-id.spec.ts` | Tests individual service feed detail pages | Dashboard detail views |
| `community-directory.spec.ts` | Tests community directory navigation | Directory functionality |
| `developers-register.spec.ts` | Tests service registration workflow | Registration forms |
| `register.spec.ts` | Additional registration testing | Registration edge cases |

### Known Limitations

- **Sorting Functionality**: Dashboard and directory sorting features are not currently covered by automated tests
- **Version Switching**: Schema and API page version switching functionality lacks detailed test coverage
- **Sub-page Interactivity**: Components beyond core functionality (added after the original brief) have limited interactivity testing

### Recommendations for Improvement

1. **Add sorting tests** for dashboard and directory tables
2. **Test version switching** on schema and API documentation pages
3. **Expand interactivity tests** for newer features
4. **Add mobile viewport tests** (configuration exists but is currently commented out)
5. **Enable cross-browser testing** (Firefox and Safari configurations are available)

---

## Unit Testing with Vitest

### Current Status

The project has unit test coverage for critical data layer components using Vitest and mocked dependencies. Current test coverage includes:

- **Service Models** (`/src/models/__tests__/service.spec.ts`) - Zod schema validation for service data
- **Service Repository** (`/src/repositories/__tests__/service-repository.spec.ts`) - Database operations with mocked MongoDB
- **GitHub Service** (`/src/lib/__tests__/github-service.test.ts`) - GitHub integration for issue creation

### Vitest Configuration

Unit tests are configured via [vitest.config.ts](../vitest.config.ts):

- **Test Environment**: jsdom for React component testing
- **TypeScript Support**: Native TypeScript support
- **Path Aliases**: `@/` mapped to `src/` directory
- **Test Exclusions**: E2E tests excluded from Vitest runs

### Running Unit Tests

```bash
# Run all unit tests
yarn test

# Run tests in watch mode (during development)
yarn test:watch

# Run tests in CI mode
yarn test:ci

# Run tests with coverage
yarn test:coverage
```

### Existing Unit Test Coverage

#### Service Model Tests (`service.spec.ts`)
Tests Zod schema validation for:
- `insertServiceSchema` - Validates service registration data
- `serviceDocumentSchema` - Validates MongoDB document structure
- `serviceResponseSchema` - Validates API response format
- `toServiceResponse` - Tests document-to-response transformation

#### Service Repository Tests (`service-repository.spec.ts`)
Tests database operations with mocked MongoDB:
- **`create()`** - Service creation with validation
- **`findByPublisher()`** - Publisher-based queries
- **`findByEmail()`** - Email-based queries
- **`updateStatus() for Expanding Coverage

1. **Add utility function tests** for `/src/utilities` directory
2. **Expand model tests** to cover edge cases and error conditions
3. **Test server actions** that handle form submissions and mutations
4. **Add integration tests** for API routes and endpoints
5. **Consider React Testing Library** for component testing as Next.js testing practices continue to evolve
6. **Increase repository test coverage** for additional query methods and error scenarios
### Priority Areas for Additional Unit Test Coverage

While core data layer operations are tested, the `/src/utilities` directory would benefit from expanded coverage:

- **`flattenSite.ts`** - Site structure flattening logic
- **`dynamicSection.ts`** - Dynamic page generation and slugification
- **Markdown processing utilities** - Content parsing and transformation
- **API proxy utilities** - Request/response handling
- **Additional vflattenSite.ts`** - Site structure flattening logic
- **`dynamicSection.ts`** - Dynamic page generation and slugification
- **Markdown processing utilities** - Content parsing and transformation
- **API proxy utilities** - Request/response handling
- **Validation helpers** - Data validation and sanitization

### Recommendations

1. **Implement utility function tests** as a priority
2. **Test data models and Zod schemas** for validation logic
3. **Add repository layer tests** with mocked MongoDB connections
4. **Test server actions** that handle form submissions and mutations
5. **Consider React Testing Library** for component testing as Next.js testing practices continue to evolve

---

## Visual Component Testing with Storybook

### Current Status

A **partial Storybook implementation** exists with stories for selected components. This work was descoped during development but remains current and functional.

### Available Stories

Currently implemented Storybook stories:

- `Cookies.stories.js` - Cookie consent component
- `Logo.stories.js` - Logo component variations
- `Pagination.stories.js` - Pagination component states

### Running Storybook

**Note**: Storybook scripts may need to be added to `package.json` if not already present:

```json
{
  "scripts": {
    "storybook": "storybook dev -p 6006",
    "build-storybook": "storybook build"
  }
}
```

### Recommendations

1. **Extend coverage** to additional components in `/src/components`
2. **Integrate Chromatic** for visual regression testing
3. **Document component props** and usage patterns
4. **Create stories for complex components** like Dashboard, Validator, and DataModel viewers
5. **Use Storybook** as living documentation for the component library

---

## Testing Best Practices

### Development Workflow

1. **Write tests alongside features** - Don't defer testing to later
2. **Run E2E tests frequently** during development with `yarn e2e`
3. **Use watch mode** for rapid unit test feedback during development
4. **Verify test configuration** before committing via `.env.test` file

### Environment Separation

| Environment | Purpose | Database | API Endpoints |
|-------------|---------|----------|---------------|
| **Development** | Local development and testing | Local MongoDB or test cluster | Development API services |
| **Staging** | Pre-production verification | Staging database | Staging API services |
| **Production** | Live system | Production database | Production API services |

**Critical**: Never run automated tests against production databases or APIs. Always use development or staging environments.

### Continuous Integration

For CI/CD pipelines:

```bash
# Install dependencies
yarn install --frozen-lockfile

# Run linting
yarn lint

# Run unit tests in CI mode
yarn test:ci

# Run E2E tests (with test database)
yarn e2e
```

### Test Data Management

- **Use test-specific databases** (e.g., `oruk_test`) that can be safely reset
- **Seed test data** before running test suites
- **Clean up after tests** to maintain isolation
- **Never use production data** in test environments

---

## Future Improvements

The testing landscape has evolved significantly since project inception. The following areas would benefit from attention as time and budget allow:

1. **Comprehensive Unit Test Suite** - Particularly for utilities and business logic
2. **Enhanced E2E Coverage** - Sorting, filtering, and interactive features
3. **Visual Regression Testing** - Automated screenshot comparison via Chromatic
4. **Performance Testing** - Load testing and performance monitoring
5. **Accessibility Testing** - Automated a11y checks integrated into test suites
6. **API Contract Testing** - Validate external API integrations
7. **Mobile Testing** - Enable mobile viewport tests in Playwright config

---

## Troubleshooting

### Common Issues

**E2E Tests Fail to Start**
- Verify `.env.test` file exists with correct test database configuration
- Ensure test database is accessible and not the production database
- Check that port 3000 is available or set a different `PORT` in `.env.test`

**Tests Timeout**
- Increase timeout in `playwright.config.ts` if testing slow endpoints
- Verify network connectivity to external test services
- Check that dev server starts successfully with test configuration

**Vitest Cannot Find Modules**
- Verify `alias` in `vitest.config.ts` is correct
- Ensure TypeScript paths in `tsconfig.json` align with Vitest config
- Check that `@/` alias resolves to `src/` directory

**Storybook Won't Start**
- Install Storybook dependencies: `npx storybook@latest init`
- Check for conflicting port usage (default 6006)
- Verify story files use correct Storybook format

---

## Additional Resources

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [Vitest Documentation](https://vitest.dev/guide/)
- [Storybook Documentation](https://storybook.js.org/docs)
- [Next.js Testing Documentation](https://nextjs.org/docs/app/building-your-application/testing)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)

---

## Contributing

When adding new features:

1. **Add E2E tests** for new pages or user flows
2. **Write unit tests** for utility functions and business logic
3. **Create Storybook stories** for new UI components
4. **Update this guide** with any new testing patterns or configurations
5. **Test against development environment** before submitting pull requests

For questions or improvements to testing strategy, open an issue on the [GitHub repository](https://github.com/OpenReferralUK/oruk-standard-and-website/issues).