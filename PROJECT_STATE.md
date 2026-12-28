# Project state — 2026-12-28

## Current implementation
Quarto website at aigovernancelab.org; source main, publication gh-pages. Existing Home, Learn, Projects and About preserved. Learning Centre MVP adds Foundations and three discipline pages, shared bibliography and glossary links. AI Safety is the pilot; other pages are shorter introductory drafts. Existing landscape spotlights and challenges retained.

## Decisions
Static Quarto, existing CSS and sidebar; no database or new dependencies. Discipline template: definition, questions, concepts, hypothetical case, governance relationship, curated resources, references and related links. Distinguish introductory media, institutional guidance and research. Manual curation; editorial review pending.

## Pending / limitations
Render locally, inspect desktop/mobile navigation and video playback, verify video metadata and content before editorial endorsement. Publish via quarto publish gh-pages after review. Deployment not verified for this batch. Expand learning content gradually. Opportunities MVP and research projects are separate pending work tracked in Trello.

## Next steps
git pull; quarto render; quarto preview; after review, quarto publish gh-pages. Keep this file current after substantial changes.

## UX refinement — 2026-12-17
Responsive 2×2 overview, simplified headers and dates, discipline directory with expandable original landscape material, contextual source links, community video acknowledgement and homepage collaboration invitation. Foundations remains a single page until content warrants subdivision. No formal partners claimed. Video creator and playback still unverified; render, mobile review and publication pending.

## Audience follow-up
Homepage Stay connected CTA links to the user-provided Google Forms responder URL. Verify anonymous access, consent, private response storage and a test submission before relying on collection. LinkedIn remains in collaboration section. Local Quarto publication remains required (no existing Actions workflow found).

## Agentic AI Governance — 2026-12-17
Added introductory learning guide with action-cycle visual, data platform case, control/evidence matrix and general institutional references. Integrated sidebar, landscape directory, glossary and technical governance cross-link. No new dependencies or research project. Source on main; local render, editorial review of agent-specific sources and gh-pages publication pending.

## Internationalization — 2026-12-28
Phase 1 source implementation completed on `feature/pt-br` (translation commit a448c99), based on main at 3deb3ca. Owner approved the full bilingual preview on 28 December 2026 and authorized the merge to `main`. Second batch translates the entire Learning Centre (including agentic governance and glossary), Projects, Research Questions and all four project pages. 17 paired public pages, reciprocal hreflang, localized navbar/sidebar, shared styles/assets/media, stable cross-linked anchors. English content retained. Existing Google Form remains in English and is identified as such. See [internationalization plan](_docs/INTERNATIONALIZATION.md) for architecture and validation checklist. Source release branch: `main`; the completed feature branch is retained for history. Owner preview approved; full production render, gh-pages publication and live verification remain pending. Phase 2 (Brazil context) and subsequent potential Learn-first editorial refactor are separate future work.
