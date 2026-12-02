# Review: content, copy & credibility

## Goal
Find where the written content reads as unprofessional, unclear, or not credible to a sponsor, recruiter, or client.

## Acceptance criteria
- Covers headings, body copy, CTAs, tone, grammar/spelling, consistency of names/dates/numbers across `index.html`, `cv.html`, `README.md`, `assets/README.md`.
- Flags placeholder text, broken or missing contact paths, unverifiable/vague claims, and inconsistencies between the page and the CV page.

## Context
Static portfolio site for an FPV drone pilot / robotics builder. Plain HTML/CSS/JS, no build step.
Files: `index.html`, `cv.html`, `styles.css`, `script.js`, `favicon.svg`, `assets/` (see `assets/README.md`), `README.md`.

## Constraints
- READ-ONLY. Do not edit, create, or delete any file. Do not commit.
- Inspect only the files relevant to your focus area.
- Every finding must be verified against the actual code. No guesses, no generic advice that doesn't apply here.
- If something is already done well, don't report it as a problem.

## Deliverable / reporting format
Return a list of findings, most important first. For each:
- **Severity**: high / medium / low
- **Location**: `file:line` (or line range)
- **Issue**: what is wrong or unprofessional, quoting the exact code/text
- **Fix**: concrete change
- **Confidence**: certain / likely
Max ~15 findings. End with a 2-line overall verdict for your area.
