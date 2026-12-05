# Build: NURA Robotics leadership story + the Nationals result

## Goal
Add one compact, documentary-style section about Rokith's journey with NURA Robotics: from team member, to mentor, to Team Lead (2025–26), with the Technoxian progression Zonals → Nationals → selected for Malaysia (January 2027).

Also add the new Technoxian Nationals result everywhere the site and CV count results.

The site (plain HTML/CSS/JS) belongs to Rokith Kumaar, a 16-year-old FPV pilot and robotics builder applying for undergraduate admission. Colleges will read it, so it must be authentic and professional and contain no invented facts.

## User decisions (already made)
- **Nationals:** add it everywhere (Results board, hero stats, totals, CV).
- **Photos:** placeholders now. No stock photos or AI images for real events.
- **Format:** ONE compact story in the site's light paper style. Not a second dark band: the Skypro section right before it is already dark.
- **Team vs individual results:** the reviewer decided this. Count only the two Technoxian results (Zonals and Nationals, 2026) as NURA team results. Every other result on the site stays as it is and is not attributed to NURA.

## Confirmed facts (only these; invent nothing)
- **2024: the start.** At a technical symposium at Amrita (the site already lists Mar 2024, Amrita Vishwa Vidyapeetham, Chennai campus, 3rd, Drone race/racing), Rokith placed 3rd competing among college students.
  - The founder of NURA Robotics, who is one year younger than Rokith, noticed his technical ability there and invited him to join.
  - He joined NURA Robotics as a team member in 2024.
- **Mentor:** he grew from team member to taking on mentoring responsibilities: technical collaboration, sharing knowledge, helping teammates, competition preparation.
- **Team Lead:** he was Team Lead of NURA Robotics for the 2025–26 academic year. Focus areas: team coordination and preparation, robotics development and technical collaboration, helping teammates develop, competition planning, problem-solving and continuous improvement.
- **Technoxian World Robotics Championship, 2026:**
  - **Zonals:** 2nd place, Drone Rescue, which qualified the team for Nationals. This is the existing site entry: Jul 2026, Technoxian ZRC South Zone Zonals, 2nd, Drone rescue, ₹15,000.
  - **Nationals:** 3rd place, Drone Rescue, 2026. The month and prize money are UNKNOWN: show the date as "2026" only and the prize as not stated. Never guess them.
  - **Mentor at Nationals:** Praveena Ma'am joined the team as mentor for the national stage.
  - **International:** after Nationals, the team was selected for the international stage, Technoxian World Robotics Championship, Drone Rescue, in Malaysia, end of January 2027. This is UPCOMING (as of December 2026) and must be labelled clearly as upcoming or selected, never as competed or won.
- **Do not state:**
  - no team size, official titles beyond "Team Lead (2025–26)", or extra awards;
  - no founder's name;
  - no international result;
  - no claim that other site results were NURA wins.

## Section content (compact; tighten the brief's prose, keep the user's key lines)
- **Placement and navigation:** put it directly after the Skypro section. Add a nav item "NURA" in the top bar and the phone menu. Renumber every section kicker, rail waypoint and menu number to `NN/08` consistently. Check that the nav still fits at 821–1100px and in the phone menu.
- **Opening:**
  - Kicker: "NURA Robotics".
  - h2: "From a team member to leading a team towards the world stage."
  - A one-line subhead.
  - A short intro of 2–3 sentences.
  - A "2024 — 2027" label.
  - An "Explore my journey" button that scrolls to chapter 1.
- **Five chapters as one documentary timeline** (a vertical spine with dated waypoints, each chapter 2–4 sentences, plus one photo slot per chapter):
  1. **2024: "It started with an unexpected opportunity."** The Amrita symposium, 3rd place, the invitation, joining. Keep it a real paragraph, not one sentence. Pull quote: "Sometimes, one unexpected opportunity can change the direction of your journey."
  2. **"From learning the game to guiding others."** Member to mentor.
  3. **2025–26: "A new responsibility. A bigger vision."** Team Lead, focus areas (short list). Pull quote: "Leadership is not about standing ahead of the team. It is about moving forward together." This is the most prominent chapter.
  4. **2026: "From Zonals to Nationals."** A two-stage progression: Zonals 2nd (Drone Rescue) → selected for Nationals → Nationals 3rd (Drone Rescue), with Praveena Ma'am as mentor.
  5. **January 2027: "Beyond Nationals. Towards the world stage."** Malaysia, Drone Rescue, status **Upcoming / Selected**.
- **Progression strip:** Zonals 2nd → Nationals 3rd → Internationals: Selected (Malaysia, Jan 2027). It may animate in on scroll.
- **Team podiums** (title "Built through teamwork. Recognised through results."):
  - A small data-driven list of team results: Zonals 2nd and Nationals 3rd, plus the Malaysia selection marked as upcoming.
  - Make it easy to add more later (a clearly commented list in the HTML is fine).
  - Mark these clearly as team results.
- **Reflection** (title "Building people. Building robots. Building possibilities."): a short personal reflection of 2–3 sentences in a plain voice.
- **Close** (title "This is only the beginning."): 2 sentences plus a team-photo slot.
- **Copy:** the user's text is long and repetitive. Keep the meaning and the quoted lines, cut repetition, and avoid hype and AI-sounding phrasing.

## Photo placeholders
- **Slots:** one per chapter, plus the opening and the close. Each is a tasteful labelled frame in the site's line style, e.g. "Photo: Zonals 2026". It loads an optional real file from `assets/nura/` (e.g. `assets/nura/zonals.jpg`, `nationals.jpg`, `team.jpg`, `amrita-2024.jpg`, `mentoring.jpg`, `team-lead.jpg`, `malaysia-selection.jpg`) using the site's existing `tryPhoto` pattern in script.js, so dropping a file in replaces the placeholder.
- **Docs:** document every slot in `assets/README.md`.
- **No layout shift:** fixed aspect ratios.

## Nationals: update the totals everywhere
- **Results board** (`#results`): add a 2026 row "Technoxian World Robotics Championship, Nationals", 3rd, Drone rescue, with the prize shown as not stated (choose a neutral, honest rendering such as "—"). Put it in date order: the month is unknown, so place it right after the Jul 2026 Zonals row and explain your choice. Update "2026 · 5 competitions" to 6.
- **Totals:** 12 competitions, 15 podiums (7 gold/first, 3 silver/second, 5 bronze/third). Prize money is unchanged.
  - Results h2 "Eleven competitions. Fourteen podiums." → "Twelve competitions. Fifteen podiums."
  - The tally strip's bronze count 4 → 5.
  - Hero stat "Podium finishes 14" → 15.
  - About h2 "…On the podium fourteen times since." → "fifteen".
  - Meta description and og:description "14 podium finishes" → 15.
  - The Skills "14 podiums, 5 drone-race wins" link → "15 podiums, 5 drone-race wins".
- **Search the whole repo for any other count:** grep for 14, fourteen, 11 and eleven in index.html, cv.html and README.md.
- **CV** (`cv.html`):
  - Add the Nationals row to the results table, with the date "2026" and the prize "—".
  - Update the tally line to "12 competitions · 15 podiums (7 first, 3 second, 5 third)".
  - Optionally add a one-line NURA Robotics entry under Experience: "Team Lead (2025–26), NURA Robotics: led the team to 2nd at Technoxian Zonals and 3rd at Nationals (Drone Rescue); selected for the international stage in Malaysia, Jan 2027". It must stay exactly ONE A4 page.
  - Regenerate `assets/Rokith-Kumaar-CV.pdf` with headless Chrome: `"C:/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="<ABSOLUTE WINDOWS PATH>\assets\Rokith-Kumaar-CV.pdf" http://localhost:<port>/cv.html`.
  - Verify with pypdf that it is exactly 1 page and that the text is in order.
- **Leave alone:** do not touch the "Last sortie / Debrief" (Vadiva Oct 2026). The Nationals month is unknown, so it may not be the latest.

## Design
- Use the site's own language: cream paper, ink rules, IBM Plex Mono labels, `--head` serif headings, one orange accent, and line art.
- Make it documentary and editorial: a dated timeline spine, generous measure, large pull quotes, and a progression strip that reads at a glance.
- Avoid template cards, glassmorphism, glows, emoji, arrow glyphs stapled to labels, and filler text.
- **Motion:** reuse the existing `.reveal` IntersectionObserver; the progression may draw in. Animate only transform and opacity, and keep everything static under `prefers-reduced-motion`.
- Build it as one self-contained `section#nura` with `nura-*` class names.

## Constraints
- **Scope:** don't change other sections beyond the nav, the renumbering and the Nationals/total updates listed above. No new libraries or fonts.
- **Asset version:** bump `?v=` on both the styles.css and script.js links to the next letter (currently `20261121r` → `s`).
- **Quality bars:**
  - 0 px horizontal overflow and no console errors (404s for optional photos are fine);
  - no broken anchors;
  - visible keyboard focus;
  - one h2 for the section, with sensible heading levels;
  - contrast ≥ 4.5:1.
- **Git:** work in your own worktree on branch `nura-section` from the latest `origin/main`. Do NOT commit, push or open a PR. Leave the changes uncommitted.
- **Testing:** serve your worktree on port 4261 only, never 4173. Screenshots: `node C:/Users/user/AppData/Local/Temp/claude/f5a3347ed26e0ffd/e2cc37e3-26d7-40e3-ad18-09565bfd7169/scratchpad/shot.mjs --url http://localhost:4261/ --out <png> --w <w> --h <h> [--scroll "#sel"] [--wait ms] [--full] [--reduced-motion] [--eval "js"]`. If its flags differ, read the script first.

## Verification (mandatory)
- **Before/after:** full-page screenshots at 1440 and 390, proving the other sections are unchanged apart from the listed edits.
- **The NURA section:** at 1920, 1440, 1024, 768 and 390, plus reduced motion.
- **Links and navigation, with --eval:**
  - the NURA nav link scrolls to the section and its active state fires;
  - the phone menu opens, closes and lists 8 items;
  - "Explore my journey" scrolls to chapter 1.
- **Text checks:** with --eval, every count on the page reads 12 / 15 / 5 bronze. Checked against cv.html too.
- **CV:** the PDF is 1 page and contains the new row and totals.
- **Critique:** at least 3 self-critique rounds, each listing at least 5 concrete flaws and fixing them. Include a check that the copy has no invented facts and that Malaysia is clearly marked as upcoming.

## Report (short)
- what you built;
- a copy and facts check (every claim and its source fact above);
- how each part of this handoff is met;
- deviations and why;
- files changed (uncommitted);
- absolute screenshot paths.
