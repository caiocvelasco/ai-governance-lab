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
Phase 1 in development on `feature/pt-br`, based on main at 3deb3ca. Batch 1: Portuguese Home and About, shared locale metadata, reciprocal language alternates and native navbar language switch with a small localization script. English pages retained; untranslated sections and existing Google Form explicitly marked as English. See [internationalization plan](_docs/INTERNATIONALIZATION.md) for architecture, next batches and validation checklist. Local Quarto render and user preview pending; no merge or publication. Brazil-specific content is Phase 2 and not started.
