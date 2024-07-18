# Strategy

## Summary

The site is a [Next.js](https://nextjs.org) application.

Although numerous hosting scenarios are possible, we are hosting our proof-of-concept site on [Netlify](https://www.netlify.com).

The previous 'Developer' site is now part of this site.

Content management - which previously used Strapi - has been simplified to use [Markdown](https://www.markdownguide.org/basic-syntax/) files stored in this repository.

## System architecture

(under construction)

[[/images/architecture.png|system architecture]]

This file is also available as a [PDF (right click to download)](https://github.com/tpximpact/mhclg-oruk/wiki/files/architecture-0_2.pdf).

## Hosting requirements

The web host must provide

- Next.js runtime
- configuration of subdomains (to point legacy subdomains to new URIs with an HTTP code 301)
- continuous build every time the main branch on GitHub receives a push.