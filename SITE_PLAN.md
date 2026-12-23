# Personal Professional Website — Site Plan

Status: Homepage positioning and tagline approved; later-page scope remains proposed

## 1. Purpose

Develop a durable personal professional website for Aaron Masino, PhD, at https://aaronmasino.com. The site is distinct from the research laboratory website and should communicate an individual professional identity across appointments, institutions, and career stages.

The site should establish credibility, explain research interests and contributions, communicate academic leadership and educational activities, and facilitate relevant professional connections. It should not become a duplicate laboratory website or require frequent technical maintenance.

## 2. Professional positioning

Research is the primary identity, complemented by academic leadership and education. The approved research tagline is **Knowledge-informed AI for scientific discovery and decision-making**. The website should position Aaron Masino as an AI researcher whose methodological interests center on knowledge-informed representation, inference, and sequential decision-making for scientific discovery and decision support. Biomedicine is his principal application domain and an established area of expertise, but should not be presented as defining the boundaries of his methodological research interests. Explain methodological interests in accessible language and distinguish them from application domains, including biomedical informatics and rare disease research where appropriate. Do not imply a demonstrated research record in other scientific domains merely because the methods may generalize.

Leadership content should emphasize documented contributions to interdisciplinary AI initiatives, program building, and collaboration. Education should emphasize teaching, mentorship, and AI/data science educational innovation. Avoid aspirational titles, unverified roles, or claims about institutional activities that are not approved for public release.

## 3. Audiences

| Audience | Information needs |
| --- | --- |
| Research collaborators and prospective partners | Research questions, methods, selected contributions, contact routes |
| Academic peers and evaluators | Scholarly record, appointments, CV, research trajectory |
| Institutional and external leaders | Documented leadership, initiatives, interdisciplinary capabilities |
| Students and trainees | Teaching, mentorship interests, links to laboratory opportunities |
| Industry and other external collaborators | Relevant expertise, research and collaboration interests |

## 4. Information architecture

Use the Academic Pages author sidebar and a compact top navigation. Proposed navigation order: Research, Leadership, Teaching, Publications, CV. The site name links to the homepage. A separate About navigation item is optional if discoverability warrants it.

| Page | Proposed route | Content |
| --- | --- | --- |
| Home / About | `/` | Headshot, concise biography, current verified appointments, research overview, selected highlights and links to deeper pages |
| Research | `/research/` | Research agenda, methodological themes, selected contributions, application areas, laboratory link |
| Leadership & Initiatives | `/leadership/` | Verified roles, public initiatives, program development and professional service |
| Teaching | `/teaching/` | Current and selected prior courses, educational philosophy and relevant educational initiatives |
| Publications | `/publications/` | Curated scholarly bibliography, citation metadata, DOI or publisher links where available |
| CV | `/cv/` | Readable HTML version of the public CV with a direct PDF download; review both versions when updating the CV |

Routes are proposals; inspect existing template routes before implementation and preserve compatible conventions. Talks, news, and professional perspectives may be added later only if useful and sustainable. Do not expose empty archives or placeholder navigation at launch.

### Sidebar

Use a professional headshot, name, verified title and affiliation, concise description, and selected links to the laboratory, institutional profile, Google Scholar, ORCID, GitHub, LinkedIn, and a professional contact route. Include only verified URLs and approved public contact information.

### Personal site versus laboratory site

The personal site owns biography, research agenda, individual contributions, leadership, teaching, and CV. The laboratory site owns team rosters, detailed project descriptions, recruitment logistics, and lab-specific resources. Use brief summaries and links rather than duplicating content. Some publication overlap is acceptable because the personal scholarly record serves a different purpose.

## 5. Editorial principles

- Use clear, measured scholarly language; first person is appropriate for the homepage and research narrative, with concise factual language elsewhere.
- Lead with substantive research questions and contributions rather than lists of technologies or generic AI claims.
- Write for technically informed readers without assuming specialist biomedical knowledge.
- Distinguish completed work, ongoing public work, and future research interests.
- Distinguish established contributions from future research goals, including the longer-term direction described on the approved homepage.
- Verify all appointments, titles, publication metadata, dates, affiliations, links and accomplishments with the owner or authoritative sources.
- Never publish private career planning, unpublished proposals, student information, confidential collaborations, or internal institutional deliberations without explicit approval.
- Avoid duplicating full CV details across multiple pages; link to canonical records.
- Prefer a small number of durable highlights to an obligation to maintain a continuous news feed.

## 6. Visual and interaction design

Retain the recognizable Academic Pages design: author sidebar, clean typography, readable content width, conventional navigation and responsive layouts. Use neutral colors with a restrained accent; exact palette, typography changes and imagery are subject to owner approval. Clemson affiliation may be visible without adopting an institutional brand identity or implying official endorsement.

Prioritize legibility, accessible contrast, keyboard navigation, meaningful link labels, alt text, mobile usability, and fast loading. Avoid gratuitous animations, carousels, complex landing pages, stock imagery, and custom JavaScript unless justified. Prefer existing theme variables and components over extensive theme overrides.

## 7. Technical architecture and maintenance

- Use the existing Academic Pages Jekyll repository, GitHub Pages hosting and its verified deployment workflow.
- Canonical production URL: `https://aaronmasino.com`; proposed `www` redirect to apex. Verify domain ownership, DNS and HTTPS before launch.
- Use Markdown and YAML for routine content; follow the template's actual collection and front matter conventions.
- Keep theme customizations minimal and documented. Avoid unnecessary dependencies, server-side services and a CMS.
- Use the working project Ruby/Bundler environment; document exact versions and commands after repository inspection.
- Local preview: `bundle exec jekyll serve --livereload` (subject to repository verification). Validate production builds separately.
- Use Codex desktop for larger implementation work and Codex in VS Code for routine editing. Both follow `AGENTS.md`.
- Keep public-safe planning and maintenance documents in source control but exclude them from the generated website. A public repository is not private storage.
- Maintain publications as reviewable structured records. An optional future BibTeX/ORCID import utility must preserve curated fields, deduplicate entries and support review before writing or publishing. No live bibliographic API dependency is required.
- Use descriptive page titles, sensible metadata, canonical URLs and existing sitemap support if available. No analytics or tracking by default.

## 8. Implementation roadmap

| Phase | Scope | Acceptance criteria |
| --- | --- | --- |
| 1. Baseline | Inspect repository, Ruby environment, template structure and deployment configuration | Existing site builds locally; actual versions, routes, workflows and any baseline warnings documented |
| 2. Structure and design | Configure sidebar, navigation, page shells and minimal styling | Owner approves navigation and representative desktop/mobile layouts; no broken navigation |
| 3. Content | Draft biography, research, leadership, teaching, publications and CV | Owner approves public claims and assets; placeholders removed; all public pages meaningful |
| 4. Launch | Validate build, links, accessibility, deployment and custom domain | Production build succeeds; deployment verified; canonical domain and HTTPS work; no confidential or template content exposed |
| 5. Maintenance | Document update procedures and consider optional import tooling | README enables routine updates without theme changes; no unnecessary automation introduced |

Each phase should have an inspectable diff and validation report. Owner approval is required before public deployment or materially changing the agreed architecture.

## 9. Owner-provided inputs and decisions

- Approved professional name, appointments, institution, headshot, email, public CV, laboratory and professional profile URLs are available for the homepage and sidebar.
- A publication source (e.g., BibTeX export or curated bibliography) remains to be approved for the Publications page.
- Homepage narrative, tone, tagline, navigation labels and selected highlights are approved. Detailed Research, Leadership and Teaching page content remains to be developed and reviewed.
- The CV page is approved for an HTML version of the public CV alongside a direct PDF download.
- The existing Phase 2 visual design remains in use; any later visual accent changes require review.
- Domain registrar/DNS access and GitHub Pages deployment settings, when ready to launch.

Do not infer missing facts or use placeholder content on the public site. Draft locally or in an unpublished branch until reviewed.

## 10. Success criteria

A visitor can quickly understand who Aaron Masino is, his research direction, his other professional contributions, and how to connect or learn more. The site is distinct from the lab site, works on desktop and mobile, builds reliably, and allows ordinary updates through Markdown/YAML without changes to layouts or infrastructure.

## 11. Deferred scope

Blog/perspectives, extensive news feeds, publication import automation, analytics, custom search, elaborate theme redesign and external service integrations are not launch requirements. Revisit them only when an established need outweighs maintenance cost.
