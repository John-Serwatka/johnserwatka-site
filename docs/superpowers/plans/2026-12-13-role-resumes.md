# Role-Specific Résumés and Expertise Sections Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Back each of John's three targeted résumés with a matching, anchored expertise section on johnserwatka.com, with identical facts and numbers in both places.

**Architecture:** Static HTML/CSS edits in `public/` (no JS). The four-card capabilities section becomes three anchored expertise cards, each linking its own PDF. Résumé .docx files in `~/Documents/Resumes` are edited with stdlib Python (zip + XML string edits) and exported with headless LibreOffice using Carlito. A throwaway checker script asserts the site's contract locally and in production.

**Tech Stack:** HTML, CSS, Cloudflare Workers static assets (wrangler 4 via npx), LibreOffice 26.8 headless, Python 3 stdlib, headless Chromium for screenshots.

**Spec:** `docs/superpowers/specs/2026-12-13-role-resumes-design.md`

## Global Constraints

- No JavaScript, no new site dependencies, no redesign: reuse existing classes, palette (`var(--gold)`, `var(--border)`) and layout.
- Site text spells "Resume" (no accents).
- Anchor ids: `expertise` (section), `focus` (legacy alias, inside the expertise section), `software-development`, `it-support`, `project-coordination`.
- PDF names in `public/files/`: `John_Serwatka_Software_Development_QA.pdf`, `John_Serwatka_IT_Support_Systems.pdf`, `John_Serwatka_Project_Coordination.pdf`. Legacy `John_Serwatka_Resume.pdf` stays at its URL; nothing on the site links to it.
- Numbers, verbatim everywhere: 501 gdUnit4 test cases across 62 suites; 867 Rust tests (release tooling); 5 Linux and endpoint systems; 60-ticket YouTrack backlog, 28 resolved, 10 from PlayNYC feedback; ~50 PlayNYC attendees; 2 freelance artists; $500 creative budget; v0.1 shipped August 2026; "11 years of school district employment".
- Linux systems management and Windows 10/11 and XP installation and troubleshooting are stated separately; never "manages Windows systems".
- AI disclosure names John's responsibilities: requirements, architectural decisions, implementation review, testing, validation and release management.
- Higgins Dash text on the site is unchanged byte-for-byte.
- Résumé PDFs: Carlito font, exactly 1 page each. Visible résumé text changes only where the spec says (GitHub added to Dev/QA contact line).
- Carlito comes from the Nix store (`nix build nixpkgs#carlito --no-link`) via a temporary `FONTCONFIG_FILE`; no system config change.
- Scratch tooling lives in the session scratchpad, not the repo.

## Review Focus

- A résumé's johnserwatka.com link pointing at the wrong section (e.g. IT résumé → `#software-development`): checker asserts each PDF's URI anchor matches its file (Task 1).
- Adding GitHub and links pushes a résumé to 2 pages: checker asserts page count 1 (Task 1).
- Old `/#focus` links: must land on the expertise section, asserted by id presence inside `<section id="expertise">` (Task 2).
- Phone widths (390px): the three cards must stack in one column and the hero buttons must not overflow; checked by screenshot at 390×2400 locally and in production (Tasks 4 and 5).
- Stale edge cache right after deploy (seen on Dec 13): production checks use cache-busting query strings and retry until the new markup appears (Task 5).

---

### Task 1: Résumé documents

**Files:**
- Create: `~/Documents/Resumes/archive-2026-12-13/` (copies of all six current files)
- Create: `~/Documents/Resumes/John_Serwatka_Project_Coordination.docx`
- Modify: `~/Documents/Resumes/John_Serwatka_Software_Development_QA.docx`, `…_IT_Support_Systems.docx`
- Regenerate: the three role PDFs in `~/Documents/Resumes/`, plus `public/files/John_Serwatka_Resume.pdf` from `John_Serwatka_Technical_Resume.docx`
- Copy: the three role PDFs → `public/files/`
- Tooling (scratchpad): `resume_tool.py`, `check_resumes.py`, `fonts.conf`

**Interfaces:**
- Produces: the four PDFs at the paths in Global Constraints (Tasks 2 and 4 link to and serve them).

- [ ] **Step 1: Write `check_resumes.py <pdf>...`**: for each PDF, assert 1 page; all `/BaseFont` names contain `Carlito`; `/URI` set equals the expected set for that file: `mailto:john@johnserwatka.com`, `https://www.linkedin.com/in/john-c-serwatka`, `https://johnserwatka.com/#<anchor>` (Dev/QA → `software-development`, IT → `it-support`, PC → `project-coordination`), plus `https://github.com/John-Serwatka` for Dev/QA only. Legacy PDF: 1 page, Carlito, contains "Halfmoon, NY"; no URI requirement.
- [ ] **Step 2: Run it against the current PDFs.** Expected: FAIL (no URIs; Project Coordination is Noto Serif).
- [ ] **Step 3: Archive** all six files to `archive-2026-12-13/` (`cp -p`); verify six files present.
- [ ] **Step 4: `resume_tool.py`**: (a) `add_links(docx, anchor, github: bool)` splits the contact-line run into runs wrapped in `<w:hyperlink r:id=…>` with external relationships, keeping the run formatting so the text looks unchanged; inserts ` | github.com/john-serwatka` after `johnserwatka.com` when `github`. (b) `build_from_template(template_docx, paragraphs, out)` replaces the body paragraphs of the IT docx with the Project Coordination text, reusing the template's paragraph formats (name, title line, location, contact, section heading, body, entry heading, bullet `•  `). The text is copied verbatim from `John_Serwatka_Project_Coordination.pdf`.
- [ ] **Step 5: Export** all four .docx files with `FONTCONFIG_FILE=fonts.conf soffice -env:UserInstallation=… --headless --convert-to pdf`; copy the role PDFs to `public/files/`; write the legacy PDF to `public/files/John_Serwatka_Resume.pdf`.
- [ ] **Step 6: Run `check_resumes.py`** on all four. Expected: PASS. Then read each PDF visually and compare with the archived originals: only the GitHub addition (Dev/QA) and the Project Coordination font and layout differ.

### Task 2: Expertise section

**Files:**
- Modify: `public/index.html` (the `#focus` capabilities section, currently lines ~403–466; nav link)
- Modify: `public/css/style.css` (`.capability-grid` at ~334, breakpoint rules at ~905–911)
- Tooling (scratchpad): `check_site.py`

**Interfaces:**
- Consumes: Task 1's PDFs.
- Produces: `check_site.py BASE_URL` (exit 0 = pass), reused in Tasks 4 and 5.

- [ ] **Step 1: Write `check_site.py BASE_URL`**: asserts `/`, `/projects/veilkeeper/`, `/rclone/`, `/rclone/privacy/` return 200; `/` contains `<section id="expertise"`, with `id="focus"` inside it, and three `<article … id="software-development|it-support|project-coordination">` each containing `href="/files/<its PDF>"`; all four PDFs return 200 `application/pdf`; no HTML page contains `John_Serwatka_Resume.pdf`; every "Choose a resume" link targets `/#expertise`; the home page contains `501`, `867`, `Windows 10/11`, `$500`, `freelance`, `11 years of school district employment`; the Higgins Dash `<article>` is identical to the one in `git show 5e1bec3:public/index.html`; `/docs/portfolio-content.md`, `/.nextcloudsync.log`, `/wrangler.jsonc`, `/.idea/vcs.xml` return 404; `/does-not-exist` returns 404 containing "Page Not Found". Appends `?cb=<random>` to every request.
- [ ] **Step 2: Run it against `wrangler dev`** (`npx -y wrangler@4 dev --port 8787 --ip 127.0.0.1`, background). Expected: FAIL on the expertise assertions.
- [ ] **Step 3: Replace the capabilities section** with `<section id="expertise" class="section">`, `<div class="container" id="focus">`, section heading (label "Areas of expertise"), and three `article.capability` cards (keep the `01–03` numbers), each with h3, a scope line, a `.card-note` evidence line and a `.text-link` "Resume (PDF)" with `download`. Card content per spec §Website changes 1, merging the old Software/Testing and Infrastructure/Support cards. Nav: "Capabilities" → "Expertise", `href="#expertise"`.
- [ ] **Step 4: CSS.** `.capability-grid` uses 3 columns above 900px and 1 column at ≤900px; `.capability:target { border-top-color: var(--gold); }`. The existing `html { scroll-padding-top }` already clears the sticky header, so no new rule is needed.
- [ ] **Step 5: Run `check_site.py`.** Expected: the expertise and PDF assertions pass (copy assertions may still fail until Task 3).

### Task 3: Copy alignment

**Files:**
- Modify: `public/index.html` (head meta and title, header tagline, hero, experience entries, contact intro, résumé buttons)
- Modify: `public/projects/veilkeeper/index.html` (résumé button ~line 130)

- [ ] **Step 1: Résumé buttons** (hero, experience "Download my resume", footer, Veilkeeper case study): text "Choose a resume", `href="/#expertise"`, no `download`, arrow `↓` on the home page and `→` on the case study.
- [ ] **Step 2: Identity copy.** Header tagline "Software · Systems · Projects"; hero eyebrow "Software development · IT systems · Project coordination"; the hero paragraph adds leading PocketLore's roadmap; H1 unchanged. `<title>`, `og:title` and `twitter:title` become "John Serwatka | Software, IT Systems & Project Coordination"; the three descriptions name the three areas.
- [ ] **Step 3: Experience.** PocketLore: title "Founder · Project lead & developer"; the body adds roadmap and release milestones (v0.1 August 2026), 2 freelance artists within a $500 creative budget, and the YouTrack backlog figures; the AI sentence in the section heading uses the responsibilities list from Global Constraints. K–12 entry includes "11 years of school district employment". Higgins untouched.
- [ ] **Step 4: Contact intro** lists software development and QA, IT support and systems, and technical project coordination roles.
- [ ] **Step 5: Run `check_site.py` locally.** Expected: PASS.

### Task 4: Metrics reference, local verification, commit

**Files:**
- Create: `docs/metrics.md`
- Commit: `public/`, `docs/metrics.md`, the spec and this plan

- [ ] **Step 1: Write `docs/metrics.md`**: a table of every number in Global Constraints with columns Metric · Value · Where used (site and résumés) · Source · Verified (date, or "John, résumé Dec 13, 2026" for figures he supplied). Test counts cite the Veilkeeper checkout at b156547 (Nov 12, 2026), verified Dec 13, 2026. Include a one-line rule: update this file whenever a number changes.
- [ ] **Step 2: Full local check.** Run `check_site.py http://127.0.0.1:8787` → PASS; check every internal link resolves. Take headless Chromium screenshots (`--window-size=390,2400` and `1440,2400`) of `/`, `/#it-support`, `/#focus` and `/projects/veilkeeper/`, then read them: cards stacked at 390px, three across at 1440px, target highlight visible, no overflow.
- [ ] **Step 3: Stop the dev server** by task id; `git status` shows only intended files.
- [ ] **Step 4: Commit** (conventional style, Co-Authored-By trailer): `feat(resumes): add role-specific resumes and expertise sections`, and a separate `docs: add metrics reference, design and plan`.

### Task 5: Deploy and verify production

- [ ] **Step 1: Push** `main` to origin (John authorized deployment in the approval).
- [ ] **Step 2: Wait for the deploy**: poll `https://johnserwatka.com/?cb=N` until `id="expertise"` appears (timeout 6 minutes).
- [ ] **Step 3: Run `check_site.py https://johnserwatka.com`.** Expected: PASS. Run `check_resumes.py` on the three PDFs and the legacy PDF downloaded from production. Expected: PASS.
- [ ] **Step 4: Production screenshots** at 390px and 1440px of `/`, `/#project-coordination`, `/#focus` and `/does-not-exist`; read them and confirm the layout and that the custom 404 page renders.
