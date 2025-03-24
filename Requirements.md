# Requirements

## 1.0 Dashboard

### 1.1 Use cases

#### a) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the needs of a _consumer of services_ looking for services to integrate into their system.

This user is interested in the content of feeds, e.g. their coverage and richness.

#### b) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the needs of a **commissioner of services**

This user may e.g. be interested in who developed the feed etc.

#### c) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the needs of quality assurance for the **incentive schene**

Validity and availability of the feed are criteria contributory to award of incentives.

#### d) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the project goal of building an enthusiastic and **informed community**

For a general audience, it is important to give a sense that ORUK is active and is increasingly widely adopted.

### 1.2 Functional requirements

#### a) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ partition / specialise the dashboard functionality 

i.e. to target use cases separately eg with a browsable _directory_ of services (cases a,b,d) and a _dashboard_ to monitor availability (case c)

#### b) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ present a tabular display for users with in-band browsers

#### c) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide a non-tabular equialent for users of samller screens

#### d) ✅ ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ offer sorting and/or filtering of tablular display 

Particularly useful to support _directory_ functionality. Sorting is implemented, filtering not - this is because the function is not needed.

#### e) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ paginate tabular display past a certain number of rows.

#### f) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ enable click-through to a detail view of validation for a chosen table row

#### g) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ make detail views available at a bookmarkable permalink

To suport use case 1.1(c)

#### h) ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ provide a simple administrator CRUD interface for creating and updating dashboard organisation

Not public-facing, does not need to be branded.

#### i) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide UI to configure preferences for notification of service administrator if validation fails

Not doing, notifications are out of scope.

#### j) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ extend the UK profile to include extra fields so we can fully populate the Dashboard from feeds. Extra fields would be: Organisation name and URL, Developer name and URL, and summary text

This is being done via a submission form through the website instead.

## 2.0 Validator

### 2.1 Use cases

#### a) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the needs of feed _developers_

#### b) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ support the needs of feed owners hoping to be eligible for incentive scheme. Could be large or small depending on the terms of the scheme

#### c) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ interoperate with the dashboard

#### d) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ support the needs of feed consumers looking to understand the richness of feeds

This use case may better be served by directory functionality in the dashboard (instead). Also out of scope as not needed and affected processing time.

### 2.2 Functional requirements

#### a) ❌ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ offer a choice of at least two levels of validation. 

**Note that multiple levels are no longer needed as we have improved performance. We now offer full validation at all times.**

#### b) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ offer multiple configurable levels of validation and / or…

** no longer needed **

#### c) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ allow opt-in/out to specific validations

** no longer needed **

#### d) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ show pass or fail of each validation

#### e) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ explain failures

#### f) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ integrate validation documentation

#### g) ❌ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ show number of records reported for endpoint

Removed from requirements (conflicts with (i) below)

#### h) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide a full verbatim copy of the data returned from the server (ie to support use case 2.1a). 

ie If you are debugging a service you're developing, you might be returning eg JSON that doesn't parse. To help you debug this, we may round trip a copy of the document your feed returned, so you can investigate.

#### i) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide richness metrics

Same as 1.2d which is out of scope.

#### j) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ validate against version 3.0 UK profile

#### k) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ validate against ORUK version 1

#### l) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ validate against other profiles of version 3.x"
Would require some soft-coding to accommodate other profiles.

#### m) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ allow choice of validation according to v1.0 or v3.0 specification

Alternatively may be better handled by dashboard.

#### n) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide up-to-dateness metrics

✅ Alternatively may be better handled by dashboard.

#### n) ❌ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ notify specific people when scheduled validations fail

Possibly by email. After every failure or persistent failures. Not doing as notifications are out of scope. 

## 3.0 General

### 3.1 Functional requirements

#### a) ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ support user appearance preferences

e.g. dark mode

#### b) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ upgrade online documentation to v3.0 of specification

#### c) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide documentation of the legacy 1.0 specification

#### d) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ integrate documentation website with main website

#### e) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ integrate dashboard and validator into main website

#### f) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ make necessary changes to website navigation

#### g) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ retain existing visual styling 

#### h) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ revise information architecture for some or all of the website

#### i) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ provide one of more directories of the website which work as 'content dumps' where arbitrary new materials can be added (eg documents, minutes, news stories etc)

#### j) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ deprecate existing api query tool

#### k) ✅ ${{\color{GoldenRod}\normalsize{\textsf{  May\ \}}}}\$ deprecate existing service packaging tool

#### l) ✅ ${{\color{LimeGreen}\normalsize{\textsf{  Must\ \}}}}\$ retain compatibility with existing subdomains

We have implemented a wildcard domain so that any .openreferraluk.org site will direct to the homepage.

### 3.2 Non-functional requirements

#### a) ✅ will not support non-English (eg Welsh, Gaelic) language content

#### b) ✅ make source available under an open licence

ie in this repository

#### c) ✅ publish transparently on a public GitHub repository, with ownership to be relinquished at end of project

ie this repository

#### d) include a test suite

For more details see [Testing](Testing)

#### e) ✅ be accessible

For more details see [A11y](A11y)