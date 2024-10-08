# Information Architecture

*(Please see accompanying site map)*

## Executive summary

The existing provision has developed organically and there is now an opportunity to re-evaluate it and align it with recent advances in the project messaging. The goal has been to simplify and rationalise content presently distributed between the three exsiting sites (and in several places, duplicated). 

No new content has been added in this re-organistion.

## Proposed site

### 0.0 Home

Worst case: port of existing home page

Better option: revise content to support new messaging

### 1.0 News

This section is built on the fly - it is a date-ordered list of any sub pages (ie markdown documents) in the /news folder.

#### 1.1 ... 1.n (content pages)

Arbitrary content eg blog articles, news stories, meeting minutes, announcements, and case studies (in the first place, the existing onees, but replaced as soon as poosible by new ones).

### 2.0 Playbook

HTML version of the Playbook (hopefully automatically generated)

#### 2.1 ... 2.n (content pages)

### 3.0 Community

#### 3.1 Directory

Now includes sections for considering, suppliers, stakeholders, in progress etc. adapted from https://openreferraluk.org/community/standard-community

#### 3.2 Mailing list

Extracted from https://openreferraluk.org/register

3.3 Forum

Stet.

### 4.0 Technical

#### 4.1 Validator

(assuming it supports multiple versions of standard)

#### 4.2 Dashboard

#### 4.3 v1.0 docs

Every page to be clearly bannered 'OBSOLETE' at the top, with a pointer to similar content in v3.0.

Existing docs copy & paste. 

#### 4.4 v3.0 docs

##### 4.4.1 Swagger

##### 4.4.2 ERD

##### 4.4.3 Changelog

##### 4.4.n ?

## Existing sites

This section explains, case by case, where content on the existing sites fits into the proposal.

Key:
 ❌ = content removed
 ✅ = content retained
 🧠 = content improved

### https://openreferraluk.org

- About Open Referral UK ❌🧠 (superceded by playbook)
- How it works  ❌🧠 (superceded by `2.0`)
    - Steps to adopting the standard  ❌🧠 (superceded by `2.0`)
    - Features of the standard  ❌🧠 (superceded by `2.0`)
    - Dashboard 🧠 `3.1` & `4.2`
- Community 🧠
    - Organisations adopting the standard 🧠 `3.1`
    - Forum ✅ `3.3`
    - Case studies ✅ `1.1 ... 1.n`
    - Dashboard 🧠 `3.1` & `4.2`
    - Join our community: 
        - Mailing list ✅ `3.3`
        - Register your organisation ❌ (deleted)
- Contact us  🧠 (footer of every page)

### https://developers.openreferraluk.org

- Home ✅🧠 `4.0`
- Data standard ❌🧠 (superceded by `2.0`)
    - Reference 🧠 (superceded by `4.4`)
    - Guidance 🧠 (superceded by `2.0`)
    - Use of taxonomies 🧠 (superceded by `2.0`)
    - Aggregation, deduplication, validation ❌ (removed - approved by MT, 03/10/24)
- API ❌
    - Reference ❌
       - Docs ✅ `4.4.1`
       - Guidance 🧠 (superceded by `2.0`)
    - Guidance 🧠 (superceded by `2.0`)
    - Implementation 🧠 (superceded by `2.0`)
- Tools ❌
    - Dashboard  🧠 `3.1` & `4.2`
    - API query tool ❌
    - Exporter ❌
    - Validator  🧠 `4.1`

### https://docs.openreferraluk.org
- Home
    - Swagger ✅ `4.4.1`
    - Schema reference ✅ `4.4`
    - ERD ✅ `4.4.2` (nice to have: 🧠🧠🧠)
    - Compliance 🧠 moved to documentation for `4.1`
    - Changelog ✅ `4.4.3`