# GitHub Issue Creation for Service Verification

This feature automatically creates GitHub issues when new services are registered, informing team members that manual verification is required.

## Setup

### 1. Environment Variables

Add the following environment variables to your `.env.local` file:

```env
# GitHub integration for automatic issue creation
# Required for creating verification issues when new services are registered
GITHUB_CLIENT_ID=              # GitHub App ID (not Client ID, naming is legacy)
GITHUB_INSTALLATION_ID=        # Installation ID from your GitHub App
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
...your private key here...
-----END RSA PRIVATE KEY-----"

# Repository Configuration
GITHUB_REPO_OWNER=             # e.g., "tpximpact" or "OpenReferralUK"
GITHUB_REPO_NAME=              # e.g., "oruk-standard-and-website" or "human-services"
GITHUB_ISSUE_ASSIGNEES=        # Comma-separated list (optional)

# Base URL for the application (used in GitHub issue links)
NEXTAUTH_URL=http://localhost:3000
```

### 2. GitHub App Setup

This feature uses GitHub App authentication (not Personal Access Tokens) for enhanced security:

**To create a GitHub App:**
1. Go to GitHub Settings > Developer settings > GitHub Apps
2. Click "New GitHub App"
3. Configure the app:
   - **Name**: Your app name (e.g., "ORUK Service Verifier")
   - **Homepage URL**: Your application URL
   - **Webhook**: Can be disabled for this use case
   - **Permissions**: 
     - Repository permissions: Issues (Read & Write)
4. Generate a private key:
   - Scroll down and click "Generate a private key"
   - Save the downloaded `.pem` file
5. Install the app on your repository:
   - Click "Install App" from the app settings
   - Select the repository where issues should be created
   - Note the Installation ID from the URL

**Important Notes:**
- The `GITHUB_CLIENT_ID` variable name is legacy - it actually contains the App ID (numeric)
- Multi-line private keys should have literal `\n` characters in `.env.local`, which are converted to actual newlines by the application
- The App ID is found on your GitHub App's settings page
- The Installation ID is in the URL when viewing your app installation

## How It Works

### Automatic Issue Creation

When a new service is registered through the `/developers/register` form:

1. The service is saved to the database via `ServiceRepository`
2. A GitHub issue is automatically created with:
   - Title: "Manual Verification Required: [Service Name]"
   - Labels: `DASHBOARD`, `submission`
   - Detailed service information in the issue body
   - Verification checklist for manual review
   - Optional assignees (configured via `GITHUB_ISSUE_ASSIGNEES`)

### Issue Content

Each automatically created issue includes:

- **Service Details**: ID, name, publisher, developer, registration date
- **URLs to Verify**: Publisher, developer, and service URLs
- **Contact Information**: Email address for communication
- **Service Description**: Full description provided during registration
- **Verification Tasks**: Checkbox list of verification steps
- **Admin Actions**: Direct link to update the service status
- **Next Steps**: Instructions for completing the verification process

### Error Handling

- If GitHub issue creation fails, it's logged but doesn't prevent service registration
- The service is still successfully saved to the database
- You can manually create issues using the provided script if needed

## Manual Issue Creation

If you need to create a GitHub issue for an existing service, you can call the server action directly from a Next.js page or API route:

```typescript
import { createVerificationIssue } from '@/lib/github-service'
import { ServiceRepository } from '@/repositories/service-repository'

// Get the service from the database
const serviceRepo = new ServiceRepository()
const service = await serviceRepo.findById('507f1f77bcf86cd799439011')

if (service) {
  // Create the GitHub issue
  const issue = await createVerificationIssue(service)
  console.log(`Issue created: ${issue.html_url}`)
}
```

## Verification Workflow

1. **New Service Registered**: 
   - Service saved to database with "pending" status
   - GitHub issue created automatically

2. **Team Notification**: 
   - Team members are notified via GitHub issue
   - Issue contains all necessary information for verification

3. **Manual Verification**: 
   - Team member reviews the service details
   - Checks URLs, contact information, and compliance
   - Uses the verification checklist in the issue

4. **Status Update**: 
   - Update service status via the admin link in the issue
   - Add verification notes as needed
   - Close the GitHub issue with findings summary

## Configuration

### Labels

The following labels are automatically added to verification issues:
- `DASHBOARD`: Indicates this relates to the service dashboard
- `submission`: Marks this as a new service submission requiring review

**Note:** These labels should exist in your repository before using this feature. Create them manually if they don't exist.

### Issue Template

The issue body template includes:
- Service metadata and contact information
- Clickable URLs for easy verification
- Checkbox-based verification tasks
- Direct admin links for status updates
- Formatted for easy readability and action

## Troubleshooting

### Common Issues

1. **Missing Environment Variables**:
   ```
   Error: Missing GitHub Client ID
   Error: Missing GitHub App Private Key
   Error: Missing GitHub Installation ID
   ```
   Solution: Ensure all required GitHub environment variables are set in `.env.local`

2. **Invalid GitHub App Configuration**:
   ```
   GitHub API error (401): Unauthorized
   ```
   Solution: Verify your GitHub App private key is correct and the app has necessary permissions (Issues: Read & Write)

3. **Invalid Installation ID**:
   ```
   GitHub API error (404): Not Found
   ```
   Solution: Check your `GITHUB_INSTALLATION_ID` is correct and the app is installed on the repository

4. **Network Issues**:
   ```
   Failed to create GitHub issue: Network error
   ```
   Solution: Check internet connection and GitHub API status at [githubstatus.com](https://www.githubstatus.com/)

### Debugging

Enable debugging by checking the console logs:
- Successful issue creation logs the issue number and URL
- Failed attempts log the full error message
- Service registration continues regardless of GitHub issue status

## Testing

Run the test suite to verify GitHub service functionality:

```bash
yarn test src/lib/__tests__/github-service.test.ts
```

The tests cover:
- Environment variable validation
- Successful issue creation
- Error handling for API failures
- Issue content generation
- Network error scenarios