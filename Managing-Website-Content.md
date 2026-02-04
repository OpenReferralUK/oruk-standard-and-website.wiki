# Website and tools — updating and creating website content

## Purpose

This document explains how to update and create website content for the Open Referral UK site, including the key files, conventions, and supporting tools. It is intended for both content editors and developers.

## Introduction

A central requirement of our brief was easy portability to a future caretaker organisation. However we also wanted the website content to be easy to update without code skills. To the extent that the former presupposes the fewest possible services and the latter requires as a minimum, access control and an editing interface, these requirements are potentially divergent.

Our solution was to leverage github.com, and Vercel - all integral to the project for other reasons - as our content management platform.

- **Github** provides: online editing interface, access control, authentication, teams and permissions.

- **Vercel** provides: continuous deployment, rollback, deployment history, branch and commit previews.

Together these provide a robust, flexible, powerful and highly reconfigurable content management solution with zero additional hosting costs or requirements. However the enormous flexibility and customisation potential can also be somewhat daunting, so this document will provide an outline of the simplest possible editing scenario - the one presently in use. It is important to bear in mind however, that this barely scratches the surface of what is possible. As github is well-adopted and widely understood, any future owner, developer or caretaker should be able to configure additional functionality as required.

## Security

Users can be enrolled and given authoring permissions using the regular github interface. At time of writing, this can be found at https://github.com/tpximpact/oruk-standard-and-website/settings/access. With access, authors may use all the usual git techniques to edit content.

## Content architecture (high level)

### 1) Markdown pages (most pages)

Content pages live in the content/ directory. The app reads Markdown files and renders them (at build time) using a shared template.

- content/ contains section folders such as about/, adopt/, developers/, community/, case-studies/, info/, and not-found/.
- Each Markdown file typically includes YAML frontmatter (between --- lines) plus Markdown content.
- The navigation structure and page routes are defined in content/sitemap.json.

### 2) JSON-driven content (home page)

The home page is driven by JSON content rather than Markdown:

- content/home/index.json contains the hero, boxes, and conclusion content.
- Fields with \_md suffix accept Markdown, and some fields allow inline HTML (for example list markup).

### 3) Static assets

Static files are served from public/.

- Images: public/...
- PDFs: public/pdf/...
- Refer to assets with absolute paths (e.g., /pdf/guide.pdf or /adopt/diagram.png).

## Frontmatter conventions

Markdown frontmatter is parsed with gray-matter as part of the build process, and passed through to the page templates. Some pages include only modified, while others include title and slug (especially dynamic sections).

Common fields:

- title: The page title used by dynamic sections and lists.
- slug: A human-readable label shown in some dynamic sections.
- modified: ISO timestamp string used for “last updated” dates.

Notes:

- The modified date is used for display at the bottom of the content driven pages.
- If you add new frontmatter fields, ensure the page templates account for them.

## Branching Workflow (IMPORTANT)

**All content changes must be made in a separate branch - never edit the main branch directly.**

We use a three-tier workflow to ensure content quality and stability:

1. **Feature Branch** - Create a new branch from `staging` for your changes
2. **Staging Branch** - Merge your feature branch into `staging` for review and testing
3. **Main Branch** - Once approved, merge `staging` into `main` for production deployment

### Why This Workflow?

- **Main branch** is the live production site - changes here go live immediately
- **Staging branch** allows for review and testing before production
- **Feature branches** keep your work isolated and allow multiple people to work simultaneously

### The Basic Process

1. Create a new branch from `staging` (not from `main`)
2. Make your content changes in your feature branch
3. Create a Pull Request to merge your feature branch into `staging`
4. Review and test on the staging deployment
5. Once approved, create a Pull Request to merge `staging` into `main`

## Updating existing content

### Markdown pages

1. Find the relevant file in content/.
2. Edit the Markdown content.
3. Update frontmatter if needed (e.g., title changes).
4. Update the modified date.

### Home page

Edit content/home/index.json:

- hero.headline and hero.content_md control the hero section.
- boxes is an array of callouts.
- conclusion contains content blocks, including optional HTML lists.

## Creating new content

### A) Add a new page in an existing section

1. Create a Markdown file under the right section folder (content/\<section\>/).
2. Add frontmatter (at least modified, and title if this is in a dynamic section).
3. Add your Markdown body.
4. Update content/sitemap.json so the page appears in navigation or page lists.

## How to Edit Content: "Easy" Level

With zero requirements for git skills or specialist software of any kind, content can be edited online, in-browser using github's regular file editing interface.

1. **Open the repository** https://github.com/tpximpact/oruk-standard-and-website in your preferred browser

2. **Switch to the staging branch** - Click the branch dropdown (default shows "main") and select `staging`

3. **Navigate to the file** you wish to edit using the file browser

4. **Click the edit button** - Once you've located the file you'd like to update - let's say e.g. https://github.com/tpximpact/oruk-standard-and-website/blob/staging/content/about/10-what.md - click the small pencil icon in the top right toolbar

5. **Edit using Markdown** - Our content is formatted using Markdown. More on that below. You can preview your work in progress by toggling between the 'edit' and 'preview' tabs.

6. **Commit your changes to a new branch** - When you click "Commit changes", GitHub will prompt you to commit. **Important:** Select "Create a new branch for this commit and start a pull request" and give your branch a descriptive name (e.g., `update-about-page`). Add a description of what you changed.

7. **Create Pull Request to staging** - Complete the pull request to merge your changes into `staging`. Once created, your changes will be available for review on the staging environment.

8. **Merge to main** - After review and testing, create a second Pull Request to merge `staging` into `main`. This will publish your changes to the live site.

9. You're done!

**Note:** Should you wish to create a new file, this too is easy. Navigate to the folder where you want your file to live and choose 'Add file' from the menu top right.

### B) Dynamic sections (about, case-studies, etc.)

Dynamic sections use a folder of Markdown files and generate pages automatically. The slug is derived from the filename.

Conventions:

- Use numeric prefixes to control ordering (e.g., 10-introducing.md).
- Include title and slug in frontmatter for list display.
- Ensure the section entry in content/sitemap.json has "dynamic": true.

### C) New top-level section

1. Create a new folder under content/.
2. Add index.md as the landing page (with frontmatter).
3. Add an entry to content/sitemap.json (name, label, urlPath, contentPath).
4. Add childNodes for subpages if needed.

## Navigation and page lists

Navigation is built from content/sitemap.json.

Key fields:

- name: Internal identifier (used by routing and lookups).
- label: Text shown in menus and page lists.
- urlPath: URL segment (without leading slash for nested items).
- contentPath: Folder path under content/.
- childNodes: Subpages, either as entries or names.
- dynamic: If true, child pages are derived from files in the content folder.
- autoMenu: Controls automatic side menus on pages.
- offsite: True for external links.

If a page does not appear in the menu or list, check sitemap.json first.

## Redirects

If an old URL needs to be redirected to a new location, update src/redirects.json. Redirects can also point to external URLs.

## Tools and workflows

## How to Edit Content: "Still Easy" Level

If you have more changes to make, and particularly if you would like to make a batch of changes and draft them prior to publication, an easy way to do this is by downloading the Github Desktop application.

This is a GUI app which makes more of the functionality of git available, while still requiring only a basic level of technical knowledge.

A download and documentation can be found at https://github.com/apps/desktop.

**Note:** Similar apps exist for mobile platforms too. [Working Copy](https://workingcopy.app) for iOS is highly recommended.

### The workflow on an app is:

1. **Clone the repository** - Make a local working copy

2. **Switch to staging branch** - In GitHub Desktop, switch to the `staging` branch

3. **Create a new branch** - From the `staging` branch, create a new branch with a descriptive name (e.g., `feature/update-case-studies`)

4. **Make your edits** using your favorite text or markdown editor (VSCode is excellent for more technical users / Macdown is a good entry-level option https://macdown.uranusjr.com)

5. **Commit your edits** - Commit changes to your feature branch with clear commit messages

6. **Push your branch** to GitHub

7. **Create Pull Request to staging** - On GitHub, create a Pull Request to merge your feature branch into `staging`

8. **Review on staging** - Once merged, review your changes on the staging environment

9. **Merge to main** - Create a Pull Request to merge `staging` into `main` to publish to production

## Formatting Content

To format content, we use the widely-known Markdown language. Many online references and tutorials exist, for example, https://www.markdownguide.org/basic-syntax/

There are several dialects of Markdown - you may see, for example 'github flavoured markdown' or 'extended markdown'. We do not use these extended dialects - you should use only the basic core language.

HTML is allowed in markdown files - and we have had to use it in places to get the best results for tables, citations and images - but as a rule of thumb, if you CAN do it in Markdown, this is the better option.

## Page Metadata

Each Markdown file can also include a header which contains descriptive metadata. This uses another standard format, again, well documented online, YAML. This is known as 'YAML frontmatter'.

Example frontmatter:

```yaml
---
title: Example page title
slug: Example page label
modified: '2026-01-31T00:00:00.000Z'
---
```

- **title** is used on index pages (see below) to provide a title
- **slug** is the brief description of content which appears on the same page
- **modified** date can be adjusted manually, but can also be automatically updated (see below)

## Content and Site Structure

The editable content of the site lives in the `/content` folder.

It's important to understand that there are three sorts of pages on the website:

- **Auto-generated index pages** e.g. https://openreferraluk.org/about which list section content
- **Basic content pages** e.g. https://openreferraluk.org/about/10-what
- **Special pages** with individual bespoke behaviour (e.g. the validator, the homepage, or api documentation)

### Index Pages

These list the content of the sections. The listing of contents is automatically generated, but body copy appearing above the list can be edited in `/myfolder/index.md`

### Basic Content Pages / Dynamic Sections

Some sections of the website contain only content pages (e.g. 'about', 'adopt' and 'case-studies'). These sections are known in the code as 'dynamic sections'.

Any markdown file you create in the folder of a dynamic section will make a new page on the website.

The filename you use will determine both the url of the page and the sort order in which it will appear on the index page. A useful technique here is to use a numeric prefix e.g. `10-my-new-story.md`

### Special Pages

Some sections of the website contain pages which have special functionality (e.g. developers, info, community) which is defined in code.

Some content on these pages - most usually the main body copy - is editable in the same way by editing a markdown document, but some page content may depend on a json document or may be hard-coded into the page.

Creating new pages in these special sections requires a developer. It's easy, but a few lines of code will be required. This is not intended as a content-editor level task (not least because in almost all cases it would involve writing some new functionality for the site).

## Home Page

The home page is more complicated so content is defined - and can be edited - in a json file:
https://github.com/tpximpact/oruk-standard-and-website/blob/main/content/home/index.json

JSON is just as easy to edit as markdown, but some additional care is required, as it is possible to introduce syntax errors which will prevent the content working as intended. An editor with syntax colouring is very helpful here, but there are also online JSON validators which will allow you to double check your work.

**Note:** While it may be possible to change the layout of the homepage by editing the json, this is not an intended use case, and is not recommended. Structural changes are better done in code.

## Site Structure

The overall structure of the site is defined in:
https://github.com/tpximpact/oruk-standard-and-website/blob/main/content/sitemap.json

It is possible to use this file quite radically to restructure the site - for instance you could make new dynamic sections (subject to also making an equivalent change in `/src/app`) but this sort of advanced work is best considered a developer task. Editing this file on a routine basis is not required and should be restricted to maintaining section names etc. It is possible to cause significant breakage by ambitious editing of this file - caveat emptor!

**Note:** This file also controls the order in which sections will appear in the page top menu and site map.

## ORUK Specifications

There is one further - niche - tranche of designed-editable content: versions of the ORUK specification.

As future versions of the specification are an unknown quantity, the site cannot be guaranteed to accommodate any possible future revision... but we have done everything possible to make this as seamless as it can be.

New specification documents can be uploaded to `/src/specifications` and should automatically propagate through to the developer documentation pages. In practice, this will require manual checking - it cannot be automated as defects may be visual - and may require modification of the existing api and schemata pages if the structure has changed significantly.

**Note:** The changelog page is NOT automatically generated. This must be maintained manually by editing https://github.com/tpximpact/oruk-standard-and-website/blob/main/content/developers/changelog/data.json. In the event that future versions of the specification are issued containing substantive changes, this page may require an overhaul - for evident reasons this is hard to anticipate.

---

## Summary of Key Points

- Content lives in `/content` folder
- Use Markdown for formatting
- Most content can be edited directly on GitHub
- Three types of pages: index pages, dynamic content pages, and special pages
- Homepage uses JSON format
- Site structure controlled by `sitemap.json`
- New ORUK specifications go in `/src/specifications`
- Changelog must be manually maintained

## Quality checklist

- Content renders correctly in Markdown (headings, links, lists).
- Frontmatter is present and accurate.
- modified date is updated.
- New pages are listed in content/sitemap.json when required.
- Images and PDFs are stored in public/ and referenced with absolute paths.
- External links open correctly and are up to date.

## Troubleshooting

- Page shows 404: Confirm content/sitemap.json includes the page and the contentPath is correct.
- Page renders without content: Check the Markdown file path and extension.
- Missing “next/previous” in dynamic sections: Ensure files are numbered and include title in frontmatter.
- Date not updated: Run the frontmatter updater script and re-check the modified field.

---

*Last updated: February 04, 2026*