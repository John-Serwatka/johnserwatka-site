# Role-specific résumés and expertise sections: design

Date: December 13, 2026 · Status: approved by John · Size: small change (copy, markup and documents; no new technology)

## Intent

John is applying for three kinds of roles in the Capital Region and remotely:
Software Development & QA, IT Support & Systems, and Project Coordination. He
has a tailored résumé for each. The portfolio must back up every résumé with
the same accurate, consistent evidence, so a reader who follows a résumé to
the site finds the matching proof quickly.

## Goals

- One unified portfolio. The three areas get equal visibility.
- Three expertise sections, each with its own anchor and its own résumé PDF link.
- Site claims and résumé claims match: same facts, same numbers.
- The legacy résumé URL keeps working.

## Non-goals and anti-goals

- No redesign. Keep the existing visual identity, palette, type and layout.
- No JavaScript. No role-switching pages (deferred until employer feedback justifies it).
- Never expand a claim because it reads better. Higgins Dash keeps its current
  site description until John confirms the scope of that work.
- No numbers on the site that differ from the résumés.

## Approaches considered

| Approach | Trade-off | Decision |
| --- | --- | --- |
| A. "Select résumé" dropdown menu | Needs a little JS to close on outside click; hides two of three paths behind a click | Rejected |
| B. One résumé link inside each expertise section; résumé buttons elsewhere jump to those sections | No JS; equal visibility; résumé links land beside the matching PDF | **Chosen by John** |
| C. Role-specific page variants | Three sets of copy to maintain; needs JS or separate pages | Deferred |

## Decided by John

- Option B; one unified portfolio.
- Sections: Software Development & QA, IT Support & Systems, Project Coordination.
- Separate test counts for the game and for release tooling, with AI-assistance attribution.
- Linux systems management stated separately from Windows installation and troubleshooting.
- Wording: "11 years of school district employment."
- PocketLore: roadmap, release milestones, two freelance artists, $500 creative budget, YouTrack issue management.
- Legacy résumé URL preserved; the three targeted résumés take priority.
- Résumé typography standardized; GitHub link restored on the Software Development & QA résumé.
- Higgins Dash description unchanged everywhere for now.

## Verified evidence

- Veilkeeper checkout `~/Desktop/pocketlore/Veilkeeper` at b156547 (Nov 12, 2026):
  501 gdUnit4 `[TestCase]` entries across 62 `[TestSuite]` classes; 867 Rust
  `#[test]` functions in `tools/release-archive`.
- Résumés in `~/Documents/Resumes` (Dec 13, 2026): IT Support & Systems and
  Software Development & QA (.docx and .pdf, Calibri, exported as Carlito);
  Project Coordination (.pdf only, Noto Serif); Technical (general, .docx only).
- Remaining résumé figures (5 systems, 60 tickets / 28 resolved / 10 from
  PlayNYC, ~50 PlayNYC attendees, 2 artists, $500, v0.1 in August 2026) are
  John's and are used as written.

## Website changes (`public/`)

1. **Expertise section** replaces the four-card "Technical capabilities"
   section on the home page, reusing the existing `.capability` card styles.
   Three cards, each with a heading, a one-line scope, an evidence line and a
   "Résumé (PDF)" link:
   - `#software-development`: C#, Godot/.NET, gdUnit4, GitHub Actions CI,
     release validation. Evidence: 501 game test cases · 867 release-tooling
     tests. **(John, Dec 13)** AI disclosure framed around John's actual
     responsibilities: requirements, architectural decisions, implementation
     review, testing, validation and release management. Accurate, without
     underselling his contributions.
   - `#it-support`: Linux/NixOS management of 5 Linux and endpoint systems,
     self-hosted services, DNS/VPN/HTTPS, monitoring, tested restores
     (Restic, Backblaze B2); separately, Windows 10/11 and XP installation and
     troubleshooting; FreeScout ticketing.
   - `#project-coordination`: roadmap and release milestones (v0.1 shipped
     August 2026), 2 freelance artists within a $500 creative budget, YouTrack
     backlog of 60 tickets (28 resolved, 10 from PlayNYC feedback).
2. **Résumé buttons** in the hero, experience section, footer and Veilkeeper
   case study become "Choose a resume ↓" (or "→" off-page) linking to
   `/#expertise`.
3. **Experience entries:** PocketLore adds roadmap, milestones, freelancers,
   budget and YouTrack. The K–12 entry uses "11 years of school district
   employment." Higgins Dash is unchanged.
4. **Contact intro** lists all three role types.
5. **PDFs** in `public/files/`: `John_Serwatka_Software_Development_QA.pdf`,
   `John_Serwatka_IT_Support_Systems.pdf`,
   `John_Serwatka_Project_Coordination.pdf`. The legacy
   `John_Serwatka_Resume.pdf` stays at its URL and is re-exported from the
   Technical résumé (Halfmoon), but nothing on the site links to it.

## Résumé changes (`~/Documents/Resumes`)

1. Copy the current files to `~/Documents/Resumes/archive-2026-12-13/` before editing.
2. Rebuild Project Coordination as a .docx using the IT Support & Systems
   .docx as the template (Calibri, same layout), with the text unchanged.
3. Add `github.com/john-serwatka` to the contact line of Software Development & QA.
4. Export all three to PDF with LibreOffice so they match.

## Claude's calls (John to check)

- Section id `expertise` and nav label "Expertise" replace "Capabilities".
  **(John, Dec 13)** The legacy `#focus` anchor is preserved and lands on the
  expertise section.
- Anchor ids: `#software-development`, `#it-support`, `#project-coordination`.
- Grid: three columns on desktop (currently two), one column on mobile as today.
  A CSS-only `:target` highlight marks the card a résumé link points to, with
  `scroll-margin-top` so the sticky header does not cover it.
- Hero eyebrow becomes "Software development · IT systems · Project
  coordination"; the hero paragraph mentions leading PocketLore's roadmap. The
  H1 and layout stay. The header tagline becomes "Software · Systems · Projects".
- Page title and meta/OG descriptions name the three areas.
- Spelling stays "Resume" (no accents) in site text, as it is today.
- In each résumé, make "johnserwatka.com" link to its section
  (e.g. `https://johnserwatka.com/#it-support`) and make the email, LinkedIn
  and GitHub items clickable. The visible text is unchanged. None of them are
  links today.

## Adjustments at approval (John, Dec 13, 2026)

- Preserve the legacy `#focus` anchor (see above).
- AI-assistance framing as described under the Software card.
- Keep a simple Markdown reference, `docs/metrics.md`, listing every verified
  résumé and portfolio metric with its source and verification date. No
  automated syncing and no new infrastructure.
- After deployment, verify production as well as local: résumé links, section
  anchors, mobile layout, the custom 404 page and the previously exposed paths.
- No new dependencies, no extra features, and the existing visual identity is kept.

## Left to the builder

Exact copy within the facts above, card evidence formatting, and CSS details,
all within the existing styles. Verify locally with `wrangler dev`: all links
and anchors resolve, the PDFs open, and the pages read correctly at mobile and
desktop widths.
