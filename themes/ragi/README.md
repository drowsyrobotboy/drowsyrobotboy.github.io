# Ragi

A copper-accented duplicate of the [Naarinja](../naarinja) theme. Layouts, JS and
markup are identical; only the accent color differs.

## Features

- Strict three-color palette: copper `#B87333`, white `#ffffff`, black `#222222`
- Light and dark mode, selected per site via `params.mode`
- Ovo (default) or Courier Prime, selected via `params.font`
- Poster hero on the homepage, dashed-rule header on internal pages
- Giscus comments, themed to follow the site color mode

## Installation

The theme lives in `themes/ragi`. Point a site config at it:

```toml
theme = 'ragi'
```

## Configuration

All palette values are overridable per site, so one theme can serve several
personas without edits:

| Param | Default | Purpose |
|---|---|---|
| `colorAccent` | `#B87333` | accent — links, rules, nav states, hero dot |
| `mode` | `light` | `light` or `dark`; also drives the Giscus theme |
| `colorBg` | `#ffffff` light / `#222222` dark | page background |
| `colorFg` | `#222222` light / `#ffffff` dark | body text |
| `font` | `ovo` | `ovo` or `courier-prime` |
| `shortTitle` | falls back to `title` | name shown in the internal-page header |
| `logo` | — | path under `static/images/` |
| `portrait` | — | homepage hero image |
| `heroRole` | — | role line under the hero name |

### Accent contrast

Copper measures 3.79:1 on white and 4.20:1 on `#222222`. That clears WCAG AA
for large text and UI elements in both modes, but falls short of the 4.5:1 that
small body text needs. Since `a { color: var(--rb-copper) }` styles inline
links, consider an accent nearer 4.5:1 if link text contrast matters for a
given site.

## Relation to Naarinja

Layouts and markup are otherwise identical to Naarinja, with two naming
differences in this copy:

| Naarinja | Ragi |
|---|---|
| `--rb-orange` | `--rb-copper` |
| `data-orange-headings` | `data-copper-headings` |

Rename those back when diffing upstream Naarinja changes against this theme.
