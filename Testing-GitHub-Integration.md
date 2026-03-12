# Testing GitHub Integration

> **Important**: Always test GitHub integration against a **development environment** or **staging environment**. Never perform testing against the production environment to avoid creating unwanted issues and database entries.

## Overview

This document describes how to test the GitHub integration feature that automatically creates verification issues when new services are registered in the Open Referral UK (ORUK) system.

## Prerequisites

Before testing, ensure you have:

1. A GitHub App configured with appropriate permissions
2. Access to a development or staging database (MongoDB)
3. Node.js and npm/yarn installed
4. The repository cloned locally

## Environment Setup

### Required Environment Variables

The implementation uses **GitHub App authentication** (not personal access tokens). Set up the following environment variables in your `.env.local` file for local development or `.env.test` for test environments:

```env
# GitHub App Configuration
GITHUB_APP_ID=123456                    # Your GitHub App ID
GITHUB_INSTALLATION_ID=12345678         # Installation ID for the app
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEAzvV7q...
-----END RSA PRIVATE KEY-----"          # GitHub App Private Key (multi-line)

# Repository Configuration
GITHUB_REPO_OWNER=tpximpact              # Repository owner
GITHUB_REPO_NAME=oruk-standard-and-website              # Repository name
GITHUB_ISSUE_ASSIGNEES=username1,username2  # (Optional) Comma-separated list

# Application URL
NEXTAUTH_URL=http://localhost:3000       # Base URL for development

# Database Configuration (use test/staging database)
MONGODB_URI=mongodb://localhost:27017    # Development/staging database URI
MONGODB_DB=oruk-test                     # Use a test database name
```

### GitHub App Setup

If you don't have a GitHub App configured:

1. Go to your GitHub organization settings > Developer settings > GitHub Apps
2. Create a new GitHub App with the following permissions:
   - Repository permissions: **Issues** (Read & Write)
3. Generate a private key and save it securely
4. Install the app on your target repository
5. Note the App ID and Installation ID

### Database Setup

**Critical**: Always use a separate test or staging database:

```env
# ✅ Good - separate test database
MONGODB_DB=oruk-test
MONGODB_URI=mongodb://localhost:27017/oruk-test

# ❌ Bad - production database
MONGODB_DB=oruk-production
```

## Testing Methods

### Method 1: End-to-End Testing via UI

This method tests the complete user flow from form submission to GitHub issue creation.

1. **Start the development server**:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

2. **Navigate to the registration page**:
   - Open your browser to `http://localhost:3000/developers/register`

3. **Fill out the registration form** with test data:
   - Name: "Test Service"
   - Description: "This is a test service for GitHub integration"
   - URL: "https://example.com/api"
   - Publisher organisation name: "Test Publisher"
   - Publisher organisation URL: "https://test-publisher.com"
   - Publisher organisation email: "publisher@test.com"
   - Developer organisation name: "Test Developer"
   - Developer organisation URL: "https://test-developer.com"

4. **Submit the form** and monitor the console output

5. **Verify the results**:
   - Check the browser console for success messages
   - Navigate to your GitHub repository's Issues tab
   - Look for a new issue with title: "Manual Verification Required: Test Service"

### Method 2: Automated E2E Testing

Run the existing Playwright tests to verify the registration flow:

```bash
# Run all end-to-end tests
npm run e2e

# Run specific test
npx playwright test src/e2e/developers-register.spec.ts
```

The Playwright configuration automatically:
- Uses the test database (`NODE_ENV=test`)
- Starts a development server on localhost:3000
- Runs tests in headless mode (configurable)

### Method 3: Manual Script Testing

Test GitHub issue creation for an existing service using the utility script:

```bash
# First, create a test service or get an existing service ID from your database
# Then run the script with the service ID
node src/scripts/create-github-issue.js 507f1f77bcf86cd799439011
```

This method is useful for:
- Testing issue creation independently
- Debugging GitHub API issues
- Bulk creating issues for existing services

### Method 4: Unit Testing

Run the unit tests to verify the GitHub service logic:

```bash
# Run all tests
npm test

# Run specific test file
npm test src/lib/__tests__/github-service.test.ts

# Run tests in watch mode during development
npm run test:watch
```

## Expected Behavior

When a service is successfully registered:

1. ✅ Service is saved to the MongoDB database with status `"pending"`
2. ✅ A GitHub issue is created automatically
3. ✅ Console logs display:
   ```
   Created GitHub issue #123 for service verification: https://github.com/tpximpact/oruk-standard-and-website/issues/123
   ```
4. ✅ If GitHub issue creation fails, an error is logged but service registration continues
5. ✅ The service includes an `updateLink` property pointing to the update page

## Verifying GitHub Issue Content

A successfully created GitHub issue should contain:

### Issue Metadata
- **Title**: "Manual Verification Required: [Service Name]"
- **Labels**: `DASHBOARD`, `submission`
- **Assignees**: Repository owner or configured assignees

### Issue Body Structure
The issue body should include:

1. **Service Details**
   - Service ID (MongoDB ObjectId)
   - Service Name
   - Publisher name
   - Developer name
   - Registration date

2. **URLs to Verify**
   - Publisher URL (clickable link)
   - Developer URL (clickable link)
   - Service URL (clickable link)

3. **Contact Information**
   - Contact email address

4. **Service Description**
   - Full description as provided in registration

5. **Verification Checklist**
   - [ ] Verify publisher URL is accessible and legitimate
   - [ ] Verify developer URL is accessible and legitimate
   - [ ] Verify service URL is accessible and functional
   - [ ] Verify contact email is valid and responsive
   - [ ] Check service description for accuracy and completeness
   - [ ] Validate service compliance with OR-UK standards
   - [ ] Confirm service is not a duplicate registration

6. **Admin Actions Section**
   - Instructions for updating service status
   - Guidance on adding verification notes

7. **Next Steps**
   - Clear workflow for completing verification
   - Instructions for closing the issue

## Troubleshooting

### Issue: "Missing GitHub Client ID"

**Error Message:**
```
Error: Missing GitHub Client ID
```

**Cause**: `GITHUB_APP_ID` environment variable is not set

**Solution**: 
- Check your `.env.local` file contains `GITHUB_APP_ID`
- Verify the file is in the project root directory
- Restart the development server after updating

### Issue: "Missing GitHub App Private Key"

**Error Message:**
```
Error: Missing GitHub App Private Key
```

**Cause**: `GITHUB_APP_PRIVATE_KEY` environment variable is not set or incorrectly formatted

**Solution**: 
- Ensure the private key includes the full PEM format with BEGIN and END markers
- Wrap the key in quotes if it contains newlines
- Check that `\n` characters are properly formatted

### Issue: "Missing GitHub Installation ID"

**Error Message:**
```
Error: Missing GitHub Installation ID
```

**Cause**: `GITHUB_INSTALLATION_ID` environment variable is not set

**Solution**: 
- Get the Installation ID from your GitHub App's settings
- Add it to your `.env.local` file
- Restart the development server

### Issue: GitHub API Authentication Errors

**Error Message:**
```
GitHub API error (401): Unauthorized
```

**Cause**: Invalid GitHub App credentials or expired private key

**Solution**: 
1. Verify your GitHub App is installed on the repository
2. Check that the private key hasn't been revoked
3. Ensure the App ID and Installation ID are correct
4. Regenerate the private key if necessary

### Issue: Repository Not Found

**Error Message:**
```
GitHub API error (404): Not Found
```

**Cause**: Repository doesn't exist or app doesn't have access

**Solution**: 
- Verify `GITHUB_REPO_OWNER` and `GITHUB_REPO_NAME` are correct
- Ensure the GitHub App is installed on the repository
- Check the app has "Issues" permission (Read & Write)

### Issue: Network Errors

**Error Message:**
```
Failed to create GitHub issue: Network error
```

**Cause**: No internet connection or GitHub API is temporarily unavailable

**Solution**: 
- Check your internet connection
- Visit [GitHub Status](https://www.githubstatus.com/) to check API availability
- Review GitHub API rate limits
- Retry the operation after a few minutes

### Issue: Service Registration Succeeds but No Issue Created

**Cause**: GitHub issue creation is non-blocking; if it fails, service registration continues

**Solution**: 
1. Check server console logs for GitHub-related errors
2. Verify all GitHub environment variables are set correctly
3. Test GitHub connectivity independently using the script method
4. Review GitHub App permissions

## Testing Best Practices

### 1. Use Isolated Test Environments

Always separate your testing from production:

```bash
# Development/Testing
MONGODB_DB=oruk-test
NEXTAUTH_URL=http://localhost:3000

# Staging
MONGODB_DB=oruk-staging
NEXTAUTH_URL=https://staging.oruk.example.com

# ❌ Never test against production
MONGODB_DB=oruk-production  # DON'T DO THIS FOR TESTING
```

### 2. Clean Up Test Data

After testing:
- Archive or delete test GitHub issues
- Remove test services from the database
- Document any issues encountered

### 3. Monitor Rate Limits

GitHub API has rate limits:
- Check remaining rate limit: https://api.github.com/rate_limit
- For GitHub Apps: 5,000 requests per hour per installation
- Plan your testing to avoid exhausting limits

### 4. Test Error Scenarios

Verify error handling by:
- Testing with invalid credentials
- Simulating network failures
- Testing with incorrect repository names
- Verifying graceful degradation

### 5. Validate Issue Content

Always check that created issues contain:
- All required service information
- Properly formatted links
- Correct labels and assignees
- Functional verification checklist

## Continuous Integration Testing

The project uses GitHub Actions for CI/CD. To test GitHub integration in CI:

1. Add GitHub App credentials as repository secrets
2. Configure test environment variables in the workflow
3. Use a dedicated test repository for CI issue creation
4. Clean up test issues automatically after test runs

## Staging Environment Testing

Before deploying to production, test on staging:

1. **Configure staging environment variables**:
   ```env
   GITHUB_REPO_OWNER=tpximpact
   GITHUB_REPO_NAME=oruk-standard-and-website-staging-tests
   MONGODB_DB=oruk-staging
   NEXTAUTH_URL=https://staging.oruk.example.com
   ```

2. **Deploy to staging**:
   - Use your deployment platform (Vercel, etc.)
   - Verify all environment variables are set correctly

3. **Perform smoke tests**:
   - Register a test service via staging UI
   - Verify GitHub issue creation
   - Test the complete verification workflow

4. **Monitor and validate**:
   - Check application logs for errors
   - Verify database entries
   - Confirm GitHub issues are created correctly

## Production Considerations

While this document focuses on testing, note these production considerations:

- **Environment Variables**: Ensure all GitHub variables are set in production
- **Error Monitoring**: Set up alerts for GitHub API failures
- **Rate Limiting**: Monitor GitHub API usage and implement backoff strategies if needed
- **Retry Logic**: Consider adding retry logic for transient failures
- **Logging**: Ensure adequate logging for debugging production issues
- **Database Backups**: Regular backups before major deployments

## Related Documentation

- [GitHub Verification Workflow](./github-verification.md) - Full workflow documentation
- [Service Registration](../src/actions/service-actions.ts) - Service action implementation
- [GitHub Service](../src/lib/github-service.ts) - GitHub integration code
- [GitHub Client](../src/lib/github.ts) - GitHub App authentication setup

## Additional Resources

- [Octokit Documentation](https://octokit.github.io/rest.js/)
- [GitHub Apps Documentation](https://docs.github.com/en/apps)
- [GitHub REST API Reference](https://docs.github.com/en/rest)
- [Playwright Testing Documentation](https://playwright.dev/)
- [Jest Testing Framework](https://jestjs.io/)

## Revision History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-09 | 1.0 | Initial wiki version with corrections for GitHub App authentication and environment safety |
