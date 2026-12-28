# Internationalization — Phase 1

## Architecture

One Quarto website, domain, source repository and gh-pages deployment. English remains the default; pt-BR pages live under `pt-br/` with a shared language setting in `pt-br/_metadata.yml`. Keep matching filenames and stable explicit heading IDs when cross-page links use fragments. Reuse styles, images and source references. No translation service or additional build dependency.

Each translated pair has reciprocal static `rel="alternate"` links in its HTML head (en and pt-BR). Use localized page titles/descriptions and preserve distinct language URLs; do not point one language's canonical URL at the other. Do not add alternate tags for untranslated pages. Keep the native Quarto navigation with a static PT-BR entry; `_includes/language-navigation.html` localizes labels and uses alternate tags to switch to the corresponding page (or the other home if no pair exists). The script adapts to local previews and never redirects automatically. Portuguese pages link explicitly to English sections until translated. Quarto search remains site-wide for now.

## Planned batches

1. Home, About, language navigation, shared metadata and signup link. **Implemented on feature/pt-br; local preview pending.** The existing Google Form is reused and clearly marked as English; do not create a replacement or change consent without the owner's review.
2. Learning Centre overview, Foundations, Landscape & Disciplines, AI Safety, Technical AI Governance, Responsible AI, Agentic AI Governance, Real-world challenges and Glossary. Add Portuguese sidebar in the shared configuration, use shared references and media, retain English terminology when useful. Translate resource descriptions, not original source titles. Update navigation map and links.
3. Research & Projects overview, Navigating Global AI Governance, remaining published content as appropriate. Identify any intentionally untranslated legacy material and label links. Update navigation map and links.

## Editorial rules

Natural Brazilian Portuguese, concise and didactic. Preserve distinctions between evidence, illustrative examples, hypotheses, proposals and completed research. Use `governança de IA`, `governança técnica de IA`, `segurança de IA (AI Safety)`, `IA responsável`, `supervisão humana`, `alinhamento de IA`, `responsabilização` and `IA agêntica`. Review context-specific use of AI assurance rather than treating assurance as a single universal translation. Keep both languages aligned when meaningful source content changes.

## Preview and release

```bash
git fetch origin
git switch feature/pt-br
quarto preview
```

If the branch is not yet local: `git switch --track origin/feature/pt-br`. Inspect the home and About in both languages, language switch, navbar/brand, footer, mobile layout, image, explicit English links and signup. Check rendered HTML language, head metadata, links and analytics configuration. Before release, run `quarto render`, verify all pages and confirm form access/consent. Merge only after owner review; publish from main using the established workflow.

## Phase 2 (not started)

Brazil-specific content is an editorial/research phase, separate from translation: institutional landscape, law and policy, technical governance and evaluation, socioeconomic impacts, international comparisons. Verify authoritative sources when writing. Do not change the Lab's agenda or assert a research conclusion before evidence. 
