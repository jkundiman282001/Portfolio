# Changelog

All notable changes to this project will be documented in this file.
This file is automatically updated by the AI Agent Skill (`document-code-changes`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased] - 2026-12-06

### Rationale
Resolved HTML, CSS, JavaScript, and modal/path bugs across the portfolio site to establish a clean baseline before starting upcoming project tasks.

### Added
- **Mafia Files Project (`projects/mafia.html`, `index.html`, `projects.html`, `projects/project-case.css`, `assets/images/projects/Mafia (*).png`)**: Added Project 06 (*Mafia Files* — `https://mafia2-gamma.vercel.app/`), including 5 copied high-resolution screenshots (`Landing Page`, `Public Lobby`, `Authentication`, `Game Room`, `Profile and Stats`), a dedicated project page with interactive lightbox gallery, live site launch CTA (`.live-demo-btn`), feature breakdown, and tech stack table. Updated homepage counters (`01 / 06`–`06 / 06`), Projects Hub grid, and circular prev/next navigation links across `checkmate-chess.html`, `mafia.html`, and `um-org-connect.html`.
- **Full Site Navigation Tabs (`index.html`, `more.html`, `journey.html`, `interest.html`, `projects.html`, `projects/*.html`)**: Restored the full desktop and mobile navigation links (`Home`, `About`, `Projects`, `Skills`, `Certs`, `Badges`, `Contact`, `More`) consistently across all 10 pages.
- **Datacamp Certification Modal (`index.html`)**: Added `#datacampModal` displaying `AI-Assisted Coding for Developers` (`25.png`) so the Slide 11 CTA works as intended.
- **Navigation & Utility Controls (`projects/um-org-connect.html`)**: Added missing `#backToTop` button, mobile `#hamburgerBtn`, `#mobileMenu`, and page `<meta name="description">` for parity with the other case study pages.

### Changed
- **Project Labeling (`index.html`, `more.html`, `projects.html`, `projects/*.html`)**: Replaced user-facing `"Case Study"` / `"Case Studies"` labels, CTAs, page `<title>`s, and meta descriptions with `"Project"` / `"Projects"` (`View Project`, `Explore Project`, `01 / Project`–`05 / Project`, `Project 01`–`Project 05`).
- **Badges Section Anchor (`index.html`)**: Renamed the badges section ID from `#art` to `#badges` to align with the restored `Badges` navigation tab.
- **Responsive Navigation & Mobile Menu (`assets/css/styles.css`)**: Reduced `.nav-links` gap at `<=1024px` (`1.35rem`) and adjusted `.mobile-menu` spacing, font sizing (`clamp(2.1rem, 7vw, 3.2rem)`), and vertical overflow scrolling so all 8 links fit cleanly across viewports.

### Fixed
- **Subpage Resume Download (`assets/js/script.js`)**: Computed `ASSET_PREFIX` dynamically from `document.currentScript` so `downloadResume()` resolves `assets/docs/ATS Resume Kundiman.pdf` correctly from both root pages and `projects/*.html`.
- **Null-Safety & Keyboard Handling (`assets/js/script.js`)**: Added null guards for `#cursor`, `#cursor-ring`, `#navbar`, `#backToTop`, `#mobileMenu`, `#hamburgerBtn`, video modals, and `emailjs`, and ensured pressing `Escape` pauses playing `<video>` elements.
- **Invisible Stats Strip (`journey.html`)**: Added missing `.stat-item.visible` CSS rule and opacity/transform transition so the 4-stat summary strip reveals on scroll instead of remaining at `opacity: 0`.
- **HTML & Data Mismatches (`index.html`)**:
  - Removed stray `-->` text node after the Badges `<script>` block and extra closing `</div>` after `#courseraModal`.
  - Fixed HackerRank Slide 5 click handlers for `Python Basics` (`19.png`) and `SQL Intermediate` (`20.png`) (previously opened `17.png` and `18.png`).
  - Updated Total Skills counter (`data-val`) from `34` to `37` to match the 4 category totals (`14 + 5 + 15 + 3`), initial cert counter fallback from `01 / 07` to `01 / 11`, and Great Learning thumbnail `alt` text to `Programming Basics`.
  - Guarded particle mouse repulsion against division by zero (`md > 0 && md < 120`).
- **Invalid CSS Property (`assets/css/styles.css`)**: Removed non-standard `group: true;` declaration from `.project-item`.

### Removed
- **Future Projects Placeholder Card (`projects.html`)**: Removed the `.add-project-hub-card` ("Add More Projects") container and its associated styles from the Projects hub grid.
- **Interest Page (`interest.html`, `more.html`, `projects.html`)**: Deleted the placeholder `interest.html` page, removed its card from `more.html`, updated the `.menu-grid` layout to 2 columns (`02 Pages Available`, `"Two pages."`), and re-indexed Projects to `02` (`More / 02`).
- **Scrolling Marquee Band (`index.html`, `assets/css/styles.css`)**: Removed the `.marquee-band` / `.marquee-track` scrolling text strip below the homepage hero along with its associated CSS styles and `@keyframes marquee` animation.

### Security
- **External Links (`index.html`)**: Added `rel="noopener noreferrer"` to `target="_blank"` social links in the contact section.

---

## [Unreleased] - 2026-08-23

### Added
- **Checkmate Chess Case Study (`projects/checkmate-chess.html`)**: Dedicated case study page featuring Stockfish AI engine integration (10 skill levels), precision Fischer increment timers, ranked ELO rating, daily missions, achievements, and an interactive high-resolution screenshot gallery with click-to-zoom lightbox for board views, store loadouts, and game room previews.
- **Sipspot Cafe POS & IMS Case Study (`projects/sipspot-ims.html`)**: Comprehensive case study breakdown covering the high-speed touch POS register, automated raw ingredient Bill of Materials (BOM) costing, real-time COGS profit margin tracking, Bluetooth ESC/POS receipt printing, and multi-screenshot visual showcase.
- **Projects Hub Expansion (`projects.html`)**: Integrated both Sipspot Cafe POS & IMS (Project 04) and Checkmate Chess (Project 05) with preview thumbnails, technology badges, concise summaries, and case study links.
- **Homepage Projects Grid (`index.html`)**: Added featured project cards for Sipspot POS & IMS and Checkmate Chess with updated `01 / 05` to `05 / 05` counter indexing.
- **Screenshot Gallery & Lightbox System (`projects/project-case.css`)**: Styled responsive `.gallery-grid`, `.gallery-card`, hover effects, zoom badges, and modal lightbox overlay (`.image-lightbox`) for exploring full-resolution application screenshots.

### Changed
- **Navigation Chain Across Case Studies**: Updated circular previous/next navigation links across `um-org-connect.html`, `attendify.html`, `ncip-eap.html`, `sipspot-ims.html`, and `checkmate-chess.html` for a cohesive browsing experience.
- **Projects Grid Layout (`assets/css/styles.css`)**: Enhanced `.projects-grid` with `repeat(auto-fit, minmax(340px, 1fr))` for fluid responsive distribution across multiple screen breakpoints.
