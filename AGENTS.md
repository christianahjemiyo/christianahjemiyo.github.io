# Agent Instructions

This repository is Christianah O. Jemiyo's public portfolio website, built with Astro and TypeScript and deployed to GitHub Pages at https://christianahjemiyo.github.io.

## Read First

Before making changes, read:

- `docs/MAINTENANCE.md`: how to update each kind of content, and the rules for it
- `PROJECT_DECISIONS.md`: why the site is built the way it is
- `CONTENT_CHECKLIST.md`: what is included, what was deliberately excluded, and why
- `PUBLICATION_VERIFICATION.md`: verification sources for each publication
- `PRIVACY_REVIEW.md`: privacy review results

## Where Content Lives

Nearly all public content is in `src/data/` (`profile.ts`, `research.ts`, `projects.ts`, `publications.ts`, `experience.ts`, `education.ts`, `skills.ts`, `service.ts`). Edit those files rather than hard-coding text in pages or components.

## Rules

- Never add private contact details (email, phone, address), credentials, private repository names, restricted data, or unpublished results to any file.
- Add only information Christianah has approved for public display. Ask before adding new personal or professional claims.
- Verify publications against authoritative sources (publisher, DOI, PubMed, arXiv), not Google Scholar alone.
- Do not add a resume PDF, LinkedIn, analytics, trackers, or contact forms without explicit approval.

## Before Pushing

Run the full check suite and fix any failures:

```bash
npm run check:all
```

On Windows PowerShell, use `npm.cmd` if script execution policy blocks `npm.ps1`.

Pushing to `main` deploys the live site through `.github/workflows/deploy.yml`. Confirm with Christianah before pushing, then check the run succeeded:

```bash
gh run list --repo christianahjemiyo/christianahjemiyo.github.io --limit 3
```

## Current State (as of 2026-12-11)

- The site is live and GitHub Pages deployment is active. The "Deployment Decisions" note in `PROJECT_DECISIONS.md` saying it is "not activated or pushed" is out of date.
- The last commit is `f0bd5a6` (2026-07-30), and the local folder matches GitHub.
