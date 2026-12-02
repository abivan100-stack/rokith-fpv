# Review: JavaScript quality & robustness

## Goal
Find bugs, fragility, and unprofessional patterns in the site's JavaScript.

## Acceptance criteria
- Covers `script.js` (and any inline scripts in the HTML): runtime errors, null-element access, event listener leaks, animation loop cost (rAF while hidden/offscreen), resize handling, reduced-motion respect, keyboard support for tabs/menu, global namespace pollution, dead code.
- Each bug must name the exact trigger condition.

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
