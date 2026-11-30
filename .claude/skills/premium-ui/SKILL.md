---
name: premium-ui
description: Designs or reviews polished, responsive web interfaces with a distinctive visual system, strong information hierarchy and purposeful motion.
---

# Premium UI and Experience Standard

## Design intent
Aim for a coherent product identity, not a generic AI dashboard. Visual decisions must support the product's audience, task and information density.

For OMEGA Infinity, follow ADR-015 and existing tokens:
- Dark Luxury × Digital Precision × Architectural Minimalism.
- Obsidian, graphite, ivory and restrained lime accents through the existing design tokens.
- Hairline separators and surface hierarchy instead of decorative shadows.
- Geist / Inter / Geist Mono roles as already defined.
- Keep the existing light theme as a considered alternative, not a simple color inversion.

## Information architecture
- Establish one clear primary action per view.
- Prioritize scanability, clear grouping and meaningful empty states.
- Keep dense operational data aligned and legible.
- Use progressive disclosure for advanced controls and technical metadata.
- Never use color alone to communicate status.

## Interaction and motion
- Provide clear hover, focus, active, loading, success and error states.
- Use animation for feedback, spatial continuity and hierarchy—not decoration.
- Respect `prefers-reduced-motion`.
- Keep keyboard access, focus order and touch targets usable.

## Responsive and accessible delivery
- Review narrow mobile, tablet and desktop layouts.
- Avoid horizontal overflow, clipped dialogs and hover-only actions.
- Check keyboard navigation, visible focus, contrast and semantic labels.
- Include skeleton/loading, empty, error and populated states.

## Review output
Before implementation, describe the visual direction and the key components. After implementation, inspect screenshots or a live preview when available and list actual checks performed. Do not claim a visual review without seeing the rendered UI.
