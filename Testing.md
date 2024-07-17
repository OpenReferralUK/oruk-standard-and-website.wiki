# Testing

** NB this is NOT yet in `main` - see the branch `hello-validator` **

## Cypress

Cypress is our main test suite.

The current advice (as of 17.7.24) from the [Next.js website](https://nextjs.org/docs/app/building-your-application/testing) is that component testing is unsupported for async Server Components, and that E2E testing should be used instead. This is the approach we have adopted.

[[/images/next_test_reccomenations.png|Next.js website screenshot]]

E2E tests can be run from the root of the project by doing `yarn run cy:open`

## Storybook

Visual regression testing is available via Storybook. `yarn run storybook`. It would be possible to automate regression testing using eg [Chromatic](https://www.chromatic.com) but as this adds cost and complexity, this is not presently implemented.

## Jest

Jest is also configured for unit testing of eg utility functions etc.  `yarn run jest` Note that at present we do NOT use Jest for component testing.
