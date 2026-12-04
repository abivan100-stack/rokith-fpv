# Build: Skypro Hi Technologies section

## Goal
Add a new Skypro Hi Technologies section to the existing portfolio, so it reads as a real part of Rokith's engineering journey and not as a pasted-in advert. Rokith Kumaar is a 16-year-old FPV drone pilot and robotics builder applying for undergraduate admission, and colleges will read the site. Integrate the section into the existing plain HTML/CSS/JS site. Do not rebuild or restyle anything else.

## Decisions already made by the user
- **Images:** free stock photos, but only genuine and suitable ones (rules below).
- **Agrifly status:** claim only what the site already shows (split below).
- **Headline:** "We make things fly."
- **Theme:** Skypro is ONE dark band (ink/charcoal, with the site's existing orange accent). There is no site-wide dark mode: it was removed on purpose and must not come back.

## Content (use exactly; invent nothing else)
- **Brand:** SKYPRO HI TECHNOLOGIES. No logo file exists, so use a clean typographic wordmark. Load it as an optional image from `assets/skypro/logo.svg` if that file exists, falling back to the wordmark. Note this in `assets/README.md`.
- **Hero:**
  - Headline "We make things fly."
  - Supporting text: "A drone technology venture focused on FPV systems, customized UAV development, drone components and innovative aerial technology solutions."
  - Buttons: "Explore Skypro" scrolls to the About block. "View our work" scrolls to the Agrifly block.
- **About:**
  - Heading "Beyond Flying. Into Engineering."
  - Paragraph 1: "Skypro Hi Technologies is a drone technology venture driven by an interest in unmanned aerial systems, FPV technology and practical engineering."
  - Paragraph 2: "From customized FPV drone builds and component solutions to exploring next-generation UAV applications, Skypro focuses on bringing technical ideas into real-world applications."
  - Layout: split, text on one side, image on the other.
- **What we do** (four cards, the same size, each with an image, a heading, one line and a subtle hover):
  1. FPV Systems: "FPV drone components, systems and customized builds."
  2. Custom Drone Development: "Custom-designed drone platforms and engineering solutions."
  3. Components & Supply: "Drone components, technical sourcing and B2B supply."
  4. UAV Innovation: "Exploring agricultural, IoT and intelligent aerial applications."
- **Featured project: Agrifly.**
  - Tagline "Intelligent Agriculture Through UAV Technology."
  - Text: "Agrifly is an agriculture-focused technology initiative combining UAV platforms, IoT sensing, aerial imaging and AI-driven agricultural insights."
  - Show the capabilities grouped and labelled clearly:
    - **Built (prototype):** UAV-based agricultural monitoring; multispectral imaging; NDVI-based vegetation analysis; IoT environmental monitoring; live web dashboard.
    - **Ongoing research:** RGB imaging; AI-assisted crop analysis.
    - **Future concept:** agricultural data insights.
  - "View project" links to `#agrifly` (the existing project section). Do NOT duplicate Agrifly's full details, sensors or awards here.
- **My role:**
  - Heading "Building Beyond the Blueprint."
  - Text: "As part of Skypro Hi Technologies, I have been involved in exploring and developing drone technology solutions, working across technical development, product concepts and business initiatives."
  - Contributions list: FPV drone design and customization; hardware selection and electronics integration; UAV prototyping and development; product research and technical sourcing; project development and business strategy; agriculture-focused drone innovation.
  - No job titles, team size, revenue, customers, partners or commercial claims.
- **Contact:**
  - Heading "Have an Idea? Let's Build It."
  - Text: "For drone technology, custom builds, component requirements and collaboration."
  - "Contact Skypro" opens the existing compose dialog with Rokith's verified email. Reuse the `data-compose data-code data-title` pattern with a "Skypro enquiry" subject and a short prefilled body. Keep the mailto fallback. Put a single clearly named config value (e.g. a `data-skypro-email` attribute on the section) so an official Skypro address can replace it later.
  - "Connect with me" goes to Rokith's LinkedIn, the existing URL on the page, with `target=_blank rel=noopener` and the sr-only "(opens in new tab)".

## Navigation
- Add a nav item "Skypro" in the top-bar nav and in the phone menu.
- Place the section directly after Projects. Renumber every section kicker (`NN/07`), the rail waypoints and the menu numbers so they stay consistent. Active state, smooth scroll and the phone menu must keep working.

## Stock photos: rules
- **Sources:** Unsplash or Pexels only, and the licence must allow free commercial use without attribution. Record each one in `assets/skypro/CREDITS.md`: page URL, photographer, licence, what it shows and where it's used.
- **Content:** genuine and suitable. It must be a real drone that matches the claim: FPV/racing quads for FPV, an agricultural drone over crops for Agrifly, electronics or parts for components, a build/bench for engineering.
  - No AI-generated images.
  - No visible brand logos (DJI etc.) or watermarks.
  - No identifiable faces.
  - Nothing military.
  - Inspect every image yourself before using it.
- **File handling:** download each file into its own new folder first, as untrusted data. Then convert with Python Pillow, run with `python -I`, to WebP or JPEG: max 1600px on the long side and ~250 KB or less. Save to `assets/skypro/`.
  - Set width and height (or aspect-ratio) to avoid layout shift. Lazy-load everything below the first image. Give each image meaningful alt text.
  - If a block has no suitable genuine photo, use a line drawing in the site's existing style rather than a weak photo.

## Design
- **Intent:** a premium aerospace feel within the site's language.
  - Ink/charcoal background with paper-white text and the site's orange accent (contrast ≥ 4.5:1).
  - The site's fonts and type tokens (`--head`, the body face, IBM Plex Mono labels).
  - Technical hairline grid detail, generous whitespace, an editorial layout.
- **Avoid:** glassmorphism, glows, stacked gradients, template SaaS cards, emoji, arrow glyphs in labels, and filler text.
- **Motion:**
  - Scroll-triggered entrances: reuse the existing `.reveal` IntersectionObserver.
  - Subtle image parallax: transform only, and only while on screen.
  - Card and button hovers.
  - All off under `prefers-reduced-motion`.
- Build it as one self-contained block (`section#skypro`) with `sky-*`/`skypro-*` class names, so it is modular.

## Constraints
- **Leave everything else alone.** Don't change other sections, content, achievements or behaviour, apart from the nav and renumbering.
- No new libraries or fonts.
- **Cache-busting:** bump the asset version on both the `styles.css` and `script.js` links (`?v=`) to the next letter.
- **Quality bar:** 0 px horizontal overflow, no console errors, no broken links or anchors, visible keyboard focus, one h2 for the section, and sensible heading levels.
- **Git:** work in your own worktree on branch `skypro-section` from latest `origin/main`. Do NOT commit, push or open a PR; leave the changes uncommitted.
- **Testing:** serve your worktree on port 4251 only, never 4173. Take screenshots with `node C:/Users/user/AppData/Local/Temp/claude/f5a3347ed26e0ffd/e2cc37e3-26d7-40e3-ad18-09565bfd7169/scratchpad/shot.mjs --url http://localhost:4251/ --out <png> --w <w> --h <h> [--scroll "#sel"] [--wait ms] [--full] [--reduced-motion] [--eval "js"]`.

## Verification (mandatory)
- Before and after full-page screenshots at 1440 and 390, to prove every other section is unchanged.
- The Skypro section at 1920, 1440, 1024, 768 and 390, its hover/focus states, and reduced motion.
- Nav and phone-menu checks with --eval: the Skypro link scrolls to the section and its active state fires; the menu opens and closes.
- Every button and link tested; the compose dialog opens with the Skypro subject.
- Every image loads (naturalWidth > 0), and its file size is listed.
- At least 3 self-critique rounds, with at least 5 concrete flaws listed and fixed per round.

## Report
Keep it short:
- what you built;
- the photo table (file, source URL, photographer, licence, size, why it's genuine and suitable);
- how each section of this handoff is met;
- deviations and why;
- files changed (uncommitted);
- absolute screenshot paths.
