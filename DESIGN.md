# Personal website design system

## Intent
An editorial academic portfolio with the restraint and precision of scientific instruments. The content is the interface: personal identity, research, publications and working software. Do not turn the site into a marketing landing page.

## Visual rules
- White and cool neutral backgrounds, near-black text, one brand accent: #60377f. Use the accent for links and active states, not decoration.
- Use system sans-serif for navigation and identity, Georgia or a Chinese serif fallback for scholarly titles, and monospace/tabular figures for years and metrics.
- Use a consistent editorial grid, generous whitespace and fine dividers. No gratuitous badges, card nesting, purple-blue gradients, neon or decorative blur.
- Use the actual portrait, project logos, screenshots and verified figures. Never fabricate academic results, awards, authorship or repository statistics.
- Preserve the existing academic archive, project routes and DOI links. Prefer SCI articles before conference papers in selected publications.

## Interaction rules
- Each interaction should serve a concrete purpose. Navigation follows the visible section; filters expose their selected state; focus remains visible.
- Use CSS transitions around 160–260 ms with restrained easing. Do not hide content until animation starts. Respect prefers-reduced-motion.
- Use a physical reference when a precision control is appropriate (e.g. a ruler or instrument dial). Do not add ornamental WebGL, liquid glass, idle motion or animated counters to scholarly content.
- Use real measurements and units in any scientific chart. Add WebGL only when a specific optical or geometric interaction requires it.

## Engineering
- Keep the static GitHub Pages architecture; no new runtime dependency for cosmetic changes.
- Homepage-specific styles belong in editorial.css; shared archive/detail styles must not be changed accidentally.
- Maintain readable typography, touch targets, keyboard navigation and responsive layouts at 320, 375, 768, 1024 and 1440 px.
- Test links, mobile menu, scroll navigation, keyboard focus, project filters, API failure fallback and reduced motion before deployment.
- For redesigns, use a branch and review changes before merging into main.
