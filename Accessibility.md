# Accessibility

This page describes the accessibility standard expected for the Open Referral UK website, how accessibility should be tested, and what “supported” means for browsers and devices.

It is intended as a working guide for contributors rather than a formal public accessibility statement.

## Accessibility Standard

The project should be designed, built, and tested to meet:

- [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/)
- Relevant GOV.UK guidance in the [Service Manual](https://www.gov.uk/service-manual)
- The GOV.UK guidance on [testing for accessibility](https://www.gov.uk/service-manual/helping-people-to-use-your-service/testing-for-accessibility)

Where a feature cannot yet meet the expected standard, the issue should be treated as a defect, documented clearly, and prioritised before release.

## What This Means in Practice

Accessibility work should be built into normal delivery, not left until the end of a feature.

Contributors should make sure that:

- Pages can be used with a keyboard only
- Content remains understandable when zoomed or reflowed
- Colour is not the only way information is conveyed
- Forms have clear labels, instructions, and error handling
- Interactive components expose correct names, roles, and states
- Heading structure and landmarks support screen-reader navigation
- Focus order is logical and visible
- Dynamic updates are announced when users need to know about them

## Browser and Device Support

The service should support the current stable release and the immediately previous stable release of the browsers below, wherever those browsers are available on the platform.

### Desktop

Windows:

- Microsoft Edge
- Google Chrome
- Mozilla Firefox

macOS:

- Safari
- Google Chrome
- Mozilla Firefox

### Mobile

iOS:

- Safari
- Google Chrome

Android:

- Google Chrome
- Samsung Internet

### Support Definitions

For this project, supported means:

- Core user journeys are available
- Content remains readable and navigable
- No critical functionality depends on one input method, one browser engine, or one device class

The service may still include progressive enhancement for non-essential behaviour, but the baseline experience must remain usable.

## Testing Expectations

Automated checks are necessary, but they are not enough on their own. Accessibility testing should combine automated tooling with manual review.

Use the [Testing Guide](Testing-Guide) for the wider test workflow. Accessibility-specific checks should include the items below.

### Automated Testing

Automated checks should be used to catch obvious regressions such as:

- Missing form labels
- Invalid ARIA usage
- Low contrast in detectable cases
- Missing alternative text
- Broken heading hierarchies in simple cases

Automated tooling should be run as part of normal development and before release, but a passing automated check does not mean a page is accessible.

### Manual Testing

Manual checks should cover at least:

- Keyboard-only navigation
- Visible focus states
- Zoom at 200% and reflow on smaller viewports
- Screen-reader review of key journeys
- Error handling and validation messaging
- Link text, button text, and page titles
- Tables, filters, and other complex interactions where present

### Recommended Critical Journeys

When testing accessibility, prioritise the highest-value user journeys first:

- Navigating core content pages
- Using the validator
- Using the dashboard and directory views
- Completing registration or submission forms
- Moving between navigation, headings, and landmark regions

## Design and Content Guidance

Accessibility is not just a frontend concern. Content and interaction design choices matter as much as code.

When updating content or UI, avoid:

- Ambiguous link text such as “click here” or “read more” without context
- Placeholder-only form labels
- Dense walls of text without headings or lists
- Instructions that rely on colour, position, or shape alone
- Autoplaying or moving content that users cannot control

When writing content, prefer:

- Plain English
- Descriptive headings
- Short paragraphs
- Meaningful link text
- Clear error and success messages

## Release Criteria

Before releasing a significant user-facing change, contributors should be confident that:

- No known critical accessibility issues remain in the affected journeys
- Automated accessibility checks pass
- Manual keyboard testing has been completed
- Any accepted limitations are documented and understood by the team

If a release includes a known accessibility issue, that decision should be explicit and tracked rather than implied.

## Reporting and Follow-Up

Accessibility defects should be logged in the same way as other defects. Include:

- The affected page or journey
- Steps to reproduce
- Expected behaviour
- Actual behaviour
- Browser, device, and assistive technology details where relevant
- Screenshots or recordings if they help explain the issue

## Related Documentation

- [Home](Home)
- [Developer Onboarding Guide](Developer-Onboarding-Guide)
- [Development Setup](Development-Setup)
- [Testing Guide](Testing-Guide)
- [Managing Website Content](Managing-Website-Content)