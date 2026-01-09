# Subdomain Routing Configuration

## Overview

The legacy Open Referral UK (ORUK) website was distributed across several platforms and made extensive use of subdomains. The new Next.js 16 application consolidates most functionality under a single project while maintaining backward compatibility with legacy subdomain URLs to support existing bookmarks, links, and external references.

## Implementation Architecture

The subdomain routing is implemented using a two-tier approach:

### 1. Vercel Wildcard Configuration

A wildcard DNS rule in Vercel directs all `*.openreferraluk.org` traffic to the main application. The [vercel.json](vercel.json) configuration also includes headers for staging environment robots control.

### 2. Next.js 16 Proxy

The subdomain routing logic is implemented in [src/proxy.ts](src/proxy.ts), following Next.js 16 conventions. This file:
- Intercepts incoming requests based on hostname
- Checks the hostname against a mapping configuration
- Redirects to the appropriate internal path or external URL using HTTP 308 (Permanent Redirect)
- Exports a `proxy()` function and `config` object with matcher patterns

The subdomain-to-path mappings are stored in [src/redirects.json](src/redirects.json) for easy maintenance and updates.

> **Note**: Next.js 16 introduced the `proxy.ts` convention for handling hostname-based routing and redirects, replacing the older middleware pattern for this specific use case.

## Active Subdomain Mappings

The following legacy subdomains are actively supported:

| Legacy Subdomain | Target Path/URL | Description |
|-----------------|-----------------|-------------|
| `developers.openreferraluk.org` | `/developers` | Developer documentation hub |
| `validator.openreferraluk.org` | `/developers/validator` | API validator tool |
| `docs.openreferraluk.org` | `/developers/api` | API documentation |
| `taxonomy.openreferraluk.org` | `/developers/overview` | Taxonomy overview |
| `schema.openreferraluk.org` | `/developers/schemata` | Schema documentation |
| `forum.openreferraluk.org` | `https://forum.openreferral.org` | External forum redirect |

## Retired Subdomains

The following legacy subdomains have been retired and are no longer functional:

| Subdomain | Status | Reason |
|-----------|--------|--------|
| `exporter.openreferraluk.org` | Removed | Tool has been deprecated |
| `tools.openreferraluk.org` | Removed | Was already returning 404 |

## Technical Implementation Details

### Redirect Configuration File

The [src/redirects.json](src/redirects.json) file contains the hostname-to-path mapping:

```json
{
    "validator.openreferraluk.org": "/developers/validator",
    "developers.openreferraluk.org": "/developers",
    "docs.openreferraluk.org": "/developers/api",
    "taxonomy.openreferraluk.org": "/developers/overview",
    "schema.openreferraluk.org": "/developers/schemata",
    "forum.openreferraluk.org": "https://forum.openreferral.org"
}
```

### Proxy/Middleware Logic

The [src/proxy.ts](src/proxy.ts) file exports:
- A `proxy()` function that handles the redirect logic
- A `config` object that defines the matcher pattern for routes to intercept

The matcher pattern excludes:
- API routes (`/api`)
- Static files (`/_next/static`, `/_next/image`)
- Standard files (`favicon.ico`, `robots.txt`, `sitemap.xml`, `manifest.webmanifest`)
- Files with extensions

This ensures the middleware only runs on content pages where subdomain redirects are needed.

### Redirect Behavior

- **Internal redirects**: Paths starting with `/` are redirected to `https://openreferraluk.org` + path
- **External redirects**: URLs starting with `http` (like the forum) redirect directly to the external URL
- **HTTP status**: All redirects use HTTP 308 (Permanent Redirect) to indicate the URL has permanently moved
- **SEO friendly**: The permanent redirect status helps search engines update their indexes

## Configuration

To add or modify subdomain redirects:

1. Edit [src/redirects.json](src/redirects.json)
2. Add the subdomain as a key and the target path/URL as the value
3. Deploy the changes (automatic via Vercel with Git integration)

No changes to [src/proxy.ts](src/proxy.ts) are required for adding new redirects - the logic automatically reads from the JSON configuration.

## Testing

Subdomain redirects are not explicitly covered in the E2E test suite (see [src/e2e/pagesReachable.spec.ts](src/e2e/pagesReachable.spec.ts)) but can be manually tested by:

1. Configuring local DNS or hosts file to point subdomains to localhost
2. Running the development server: `yarn dev`
3. Accessing the subdomain URLs in a browser
4. Verifying the redirect occurs and the correct page loads

Alternatively, test on staging/production environments where DNS is properly configured.

## Related Files

- [src/proxy.ts](src/proxy.ts) - Main redirect logic
- [src/redirects.json](src/redirects.json) - Subdomain mapping configuration
- [vercel.json](vercel.json) - Vercel platform configuration
- [next.config.ts](next.config.ts) - Next.js configuration (includes internal redirects)

## Notes

- The implementation prioritizes backward compatibility for existing users and content referencing legacy URLs
- The permanent redirect (308) status code ensures browsers and search engines cache the redirect, improving performance
- Wildcard SSL certificates are required at the Vercel level to support `*.openreferraluk.org`
- The separation of redirect configuration into JSON allows non-developers to update mappings without touching application code

## Future Considerations

1. **Analytics**: Consider tracking subdomain redirect usage to inform deprecation decisions
2. **Monitoring**: Set up monitoring to detect broken redirects or configuration issues
3. **Documentation**: Keep this wiki page updated as subdomain mappings change
4. **Sunset Plan**: Develop a communication strategy for eventually sunsetting legacy subdomains after sufficient transition period
