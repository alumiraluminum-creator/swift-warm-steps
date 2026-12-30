# Swift Warm Steps

**A first interactive Arabic RTL prototype** for Swift Warm Steps — نحو التوازن، خطوة بخطوة.

## Included in this first build
- Responsive Arabic RTL home screen.
- Baseline self-reflection flow (6 items).
- Optional social self-assessment (12 items across 6 dimensions).
- Descriptive social profile with dimension scores and transparent evidence provenance.
- Rules-based next-step suggestion.
- Local browser persistence, JSON export, and local deletion.

## Scientific status — important
The question items and scoring in this prototype are exploratory product-development material, **not a validated psychometric instrument**. They are not a standardized scale, clinical assessment, or diagnosis. The dimensions draw on established interpersonal competence and perceived social support concepts, but the items and scoring require expert review, cognitive interviews, pilot testing, reliability and validity analysis, subgroup fairness checks, and calibration before any scientific validity claim.

## Privacy
Answers are stored in browser localStorage only. This version does not send assessment data to a server or analytics provider. Do not enter identifying or highly sensitive information. Users can export or delete locally stored data.

## Run locally
Open index.html directly, or serve this folder with any static web server.

## Deploy
The GitHub Actions workflow in .github/workflows/deploy.yml builds and publishes the static site to GitHub Pages on pushes to main. In the repository settings, set **Pages → Build and deployment → Source: GitHub Actions** if it is not already selected.

## Roadmap
1. Expert review and formal assessment specification.
2. Consent and secure account/backend architecture before collecting any server-side user data.
3. Psychometric validation and fairness testing.
4. Longitudinal follow-up and outcome measurement.
5. Ethical service matching based on explicitly expressed needs and user consent.
