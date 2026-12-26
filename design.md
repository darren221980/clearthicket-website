# Design: Clear Thicket

The shared design system for the studio and its Android app pages.

## System

- Genre: editorial, with product-led application showcases and long-form documents.
- Homepage: a split introduction followed by a catalogue of the apps.
- Palette: the existing named themes in `themes.css`. Forest is the studio palette; app-specific palettes carry their own identities.
- Surfaces: dark, matte backgrounds, lighter tonal wells and subtle rules.
- Accents: the original theme's soft primary colour, used for links, actions and focus states.
- Typography: Manrope for display and body text, with a single colour per heading.

## Tokens

`tokens.css` defines the shared roles, type and spacing. The theme supplies its colours.

- Paper: `--color-paper`, `--color-paper-2`, `--color-paper-3`
- Ink: `--color-ink`, `--color-ink-2`, `--color-muted`
- Action and focus: `--color-accent`, `--color-accent-ink`, `--color-focus`
- Shape: `--radius` for controls, `--radius-lg` for visual wells
- Layout: `--container`, `--gutter`, `--gap-columns`

## Controls

- Primary actions use a solid soft-primary fill and dark ink.
- Secondary actions use a rule or an underlined text link.
- Controls use a visible focus outline, at least 44px of usable height where appropriate, and keyboard-accessible native elements.

## Layout and motion

Use a centred, capped container and a left-aligned reading order. Show actual app icons and screenshots. Prefer ruled lists and asymmetric compositions to repeated cards. Stack columns at smaller widths. Content remains visible with scripting disabled and reduced-motion preferences are respected.

## Exports

`tokens.css` and `base.css` supply the shared foundation. `style.css` implements the studio's layout and chrome. `app-showcase.css` and `document.css` handle the layouts for app showcases and long-form support and policy pages. BreatheRun uses its ocean palette and equivalent styles in its own folder.
