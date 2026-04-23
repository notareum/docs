# Brand Assets

Official Notareum brand assets for integrations, blog posts, conference talks, and product listings. All assets are released under the MIT license matching the rest of the project, subject to the usage guidelines below.

## Download

- Brand asset repository: https://github.com/notareum/brand-assets

Each release contains:

- `logo/` (SVG + PNG at 1x, 2x, 3x)
- `wordmark/` (SVG + PNG at 1x, 2x, 3x)
- `palette/` (Adobe Swatch Exchange and CSS variables)
- `typography/` (font links and specimens)
- `templates/` (social cards, slide templates)
- `README.md` (same guidance as this page)

## Logo

### Primary mark

The Notareum logo exists in two variants:

- **Light mode** (dark-on-light)
- **Dark mode** (light-on-dark)

Use the variant that matches the background luminance. Do not render the light-mode logo on a light background or the dark-mode logo on a dark background.

### Wordmark

The wordmark ("Notareum") accompanies the mark for longer-form materials. Headline weight only; do not re-set the wordmark in other typefaces.

### Clearspace

Maintain clearspace equal to the height of the mark's primary glyph on all sides. Do not place other graphical elements, text, or borders inside the clearspace zone.

### Minimum size

- Primary mark: 24 px or 6 mm, whichever is larger.
- Wordmark: 72 px or 18 mm, whichever is larger.

Smaller renderings degrade legibility and should be avoided.

## Color palette

The Notareum palette is neutral, high-contrast, and engineered for accessibility.

| Role | Name | Hex | Use |
|---|---|---|---|
| Primary | Slate 950 | `#0F172A` | Headlines, primary UI elements, dark backgrounds |
| Accent | Teal 500 | `#14B8A6` | Links, highlights, verification badges |
| Background | Off White | `#FAFAFA` | Default light backgrounds |
| Muted | Slate 500 | `#64748B` | Secondary text, borders, disabled states |

### Supporting tones

Gradients across Slate 50 → 950 and Teal 50 → 900 are available in the brand repository for extended UI work. Prefer Slate variants for surfaces and Teal variants for accents; avoid introducing unrelated hues.

### Accessibility

The palette satisfies WCAG 2.1 AA contrast ratios for body text:

- Slate 950 on Off White: 16.93:1
- Slate 500 on Off White: 4.53:1
- Teal 500 on Off White: 2.83:1 (use for non-text UI, or overlay as link text at large sizes only)
- Off White on Slate 950: 16.93:1

Do not use Teal 500 for body copy on Off White. Use Slate 950 or Slate 700 for body text.

### CSS variables

```css
:root {
  --nota-primary: #0f172a;
  --nota-accent: #14b8a6;
  --nota-background: #fafafa;
  --nota-muted: #64748b;
}

:root[data-theme="dark"] {
  --nota-primary: #fafafa;
  --nota-accent: #14b8a6;
  --nota-background: #0f172a;
  --nota-muted: #94a3b8;
}
```

## Typography

### Primary typeface

**Inter** for UI, marketing, and documentation body copy.

- Weights in use: 400 (regular), 500 (medium), 600 (semibold), 700 (bold).
- Italic variants as needed.
- Open source under the SIL Open Font License.
- Download: https://rsms.me/inter

### Monospace typeface

**JetBrains Mono** for code blocks, identifiers, and technical UI.

- Weights in use: 400 (regular), 500 (medium).
- Ligatures disabled in code samples for maximum token fidelity.
- Open source under the SIL Open Font License.
- Download: https://www.jetbrains.com/lp/mono

### Font stack

```css
:root {
  --nota-font-sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --nota-font-mono: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
}
```

## Do

- Use the exact mark and wordmark supplied in the brand repository.
- Maintain clearspace around the mark.
- Pair the logo with the official palette.
- Use the light-mode logo on light backgrounds and dark-mode on dark.
- Describe Notareum as "the Notareum Protocol" in first mention, "Notareum" thereafter.
- Reference integrations as "built on Notareum" or "verified by Notareum".

## Don't

- Do not alter the logo (no color changes, no outlines, no drop shadows, no rotations).
- Do not re-set the wordmark in another typeface.
- Do not combine the Notareum mark with your own logo in a way that implies endorsement or a formal partnership that does not exist.
- Do not place the logo on photographic backgrounds without sufficient contrast treatment.
- Do not use outdated palette values (pre-alpha drafts exist online; ignore them).
- Do not claim the Notareum name for derivative products or forks; rename forks clearly.

## Usage examples

### Acceptable

- "Our wallet integrates the Notareum Protocol for verified address sharing."
- "Verified by Notareum" badge next to a confirmed resource in your UI.
- A footer link: "Powered by Notareum" routing to docs.

### Not acceptable

- "Notareum Premium by <Your Company>" (combines the name to suggest an official tier).
- Embedding the logo inside a product icon.
- Using the palette in a competitor's marketing context.

## File naming

When downloading assets, the repository uses this naming convention:

```
logo-light-24.svg
logo-light-24@2x.png
logo-light-24@3x.png
logo-dark-24.svg
wordmark-light-72.svg
social-card-og-1200x630.png
slide-template-16-9.pptx
```

Size tokens (`24`, `72`, `1200x630`) indicate the intended minimum usage size in pixels.

## Licensing

All brand assets are MIT-licensed. The license text is bundled in `LICENSE` at the brand asset repository root. Attribution is not required by the license but is appreciated.

Fonts are licensed under their respective upstream licenses (Inter and JetBrains Mono both under the SIL Open Font License) and are not redistributed inside the brand asset repository; use the official upstream sources.

## Press contact

For partnership or press inquiries involving Notareum branding, contact `press@notareum.org`. Ecosystem collaborations, co-marketing, and conference representation are coordinated through that address.

## Related pages

- [Community](community.md)
- [Whitepaper](whitepaper.md)
- [Security Disclosure](security-disclosure.md)
