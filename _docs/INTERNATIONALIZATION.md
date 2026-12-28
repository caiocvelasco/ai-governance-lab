# Internationalization — Phase 1

## Architecture

One Quarto website, domain, source repository and gh-pages deployment. English remains the default; pt-BR pages live under `pt-br/` with a shared language setting in `pt-br/_metadata.yml`. Keep matching filenames and stable explicit heading IDs when cross-page links use fragments. Reuse styles, images and source references. No translation service or additional build dependency.

Each translated pair has reciprocal static `rel="alternate"` links in its HTML head (en and pt-BR). Use localized page titles/descriptions and preserve distinct language URLs; do not point one language's canonical URL at the other. Do not add alternate tags for untranslated pages. Keep the native Quarto navigation with a static PT-BR entry; `_includes/language-navigation.html` localizes labels and uses alternate tags to switch to the corresponding page (or the other home if no pair exists). The script adapts to local previews and never redirects automatically. All 17 paired public pages now have Portuguese counterparts, including the Learning Centre and four project pages. Localized navigation links to them; the footer and native Quarto search UI follow the page language where supported. External sources retain original URLs and titles. Quarto search remains site-wide for now.

## Completed batches

1. Home, About, language navigation, shared metadata and signup link. **Implemented and initial user preview approved.** The existing Google Form is reused and clearly marked as English; do not create a replacement or change consent without the owner's review.
2. Learning Centre overview, Foundations, Landscape & Disciplines, AI Safety, Technical AI Governance, Responsible AI, Agentic AI Governance, Real-world challenges and Glossary. **Implemented:** Portuguese sidebar, shared references and media, English technical terminology where useful, localized navigation and links.
3. Research & Projects overview, Navigating Global AI Governance, remaining published content as appropriate. **Implemented:** the projects overview, research questions, and all four linked project pages, including the three historic concepts. Shared per-project CSS and portrait; no duplicate assets.

## Editorial rules

Natural Brazilian Portuguese, concise and didactic. Preserve distinctions between evidence, illustrative examples, hypotheses, proposals and completed research. Use `governança de IA`, `governança técnica de IA`, `segurança de IA (AI Safety)`, `IA responsável`, `supervisão humana`, `alinhamento de IA`, `responsabilização` and `IA agêntica`. Review context-specific use of AI assurance rather than treating assurance as a single universal translation. Keep both languages aligned when meaningful source content changes.

## Preview and release

The owner approved the complete bilingual preview on 28 December 2026. Following the approved merge to `main`, use:

```bash
git switch main
git pull --ff-only
quarto render
quarto preview
```

 Inspect both language versions, localized Learning Centre sidebar and TOC, nested section selection, glossary anchor links, diagrams, project layouts, language switch, navbar/brand, footer, mobile layout, images and signup. The Google Form remains in English. Check rendered HTML language, head metadata, links and analytics configuration. Before release, run `quarto render`, verify all pages and confirm form access/consent. Publish from `main` using `quarto publish gh-pages` after the final render and checks. Production deployment has not yet been verified.

## Phase 2 and editorial focus (not started)

Brazil-specific content is an editorial/research phase, separate from translation: institutional landscape, law and policy, technical governance and evaluation, socioeconomic impacts, international comparisons. Verify authoritative sources when writing. Do not change the Lab's agenda or assert a research conclusion before evidence. After phase 2, discuss the intended Learn-first focus and a possible site refactor separately with the owner. 
