---
name: monetra-fintech-dashboard-ui
description: Complete, production-ready design system and UI implementation skill for the Monetra fintech dashboard—featuring a soft off-white canvas, electric lime accents, floating pill rails, modular KPI cards, a dark metallic virtual Visa card, and an interactive cash-flow column chart.
version: 2.0.0
---

# Monetra Fintech Dashboard UI

Use this skill when building, refactoring, or auditing web dashboards, personal finance apps, digital wallets, or banking interfaces in the style of the **Monetra** reference design.

---

## 1. Visual Philosophy & Core Aesthetic

- **Calm Canvas, High-Voltage Accents**: Keep ~90% of the viewport neutral (soft off-white, alabaster, and pure white surfaces). Reserve electric lime (`#9CFF2E`) exclusively for primary actions, active data points, and upgrade CTAs.
- **Soft Pill Geometry**: Avoid sharp corners. Cards use generous rounding (`16px–20px`), the outer app shell uses `24px`, and all buttons, icon rails, tooltips, and filter tabs use full pills (`9999px`).
- **Tonal Layering Over Heavy Shadows**: Separate layers using slight background shifts (`#FFFFFF` cards on a `#F8FAF7` shell) and hairline borders (`1px solid rgba(17, 19, 18, 0.05)`) rather than dark drop shadows.
- **Financial Legibility**: Apply `font-variant-numeric: tabular-nums` to every monetary figure, percentage, card number, and chart tick so numbers align cleanly and never jitter during updates or hover states.

---

## 2. Design Tokens (CSS Custom Properties)

Include these tokens at `:root` in your stylesheet or map them directly into `tailwind.config.js`.

```css
:root {
  /* Surfaces & Backgrounds */
  --bg-backdrop: #E9ECEA;           /* Outer frame/viewport backdrop */
  --bg-shell: #F8FAF7;              /* Main app window canvas */
  --bg-surface: #FFFFFF;            /* Primary card background */
  --bg-surface-alabaster: #FCFCFB;  /* Subtle alternating card surface */
  --bg-surface-subtle: #F3F5F3;     /* Action tiles, search input, inactive bars */
  --bg-rail: #F4F6F4;               /* Floating left icon rail container */
  --bg-tooltip: #111312;            /* Floating dark chart popover */

  /* Brand & Accents */
  --accent-lime: #9CFF2E;           /* Primary CTA, active bar, + Add New */
  --accent-lime-alt: #8EF524;       /* Gradient end for active bar / hover */
  --accent-lime-soft: #E9FBD5;      /* Soft lime badge or ring tint */
  --accent-dark: #111312;           /* Active nav circle, headings, dark card base */

  /* Text & Ink */
  --text-primary: #111312;          /* Headings, KPI totals, ink on lime */
  --text-secondary: #6E7470;        /* Subtitles, inactive nav, descriptions */
  --text-muted: #989F9A;            /* Chart axis ticks, placeholders */
  --text-on-dark: #FFFFFF;          /* Card text, dark tooltip text */

  /* Borders & Dividers */
  --border-hairline: rgba(17, 19, 18, 0.05);
  --border-control: rgba(17, 19, 18, 0.08);

  /* Semantic Status */
  --status-positive-text: #16A34A;
  --status-positive-bg: #E8F8EE;
  --status-negative-text: #DC2626;
  --status-negative-bg: #FDECEC;

  /* Category Icon Tints (Smart Wallet) */
  --cat-travel-bg: #EAF3FF;
  --cat-travel-icon: #2F80ED;
  --cat-property-bg: #FFF3E6;
  --cat-property-icon: #F2994A;
  --cat-education-bg: #F2ECFF;
  --cat-education-icon: #8B5CF6;

  /* Typography */
  --font-sans: 'Plus Jakarta Sans', 'Inter', system-ui, -apple-system, sans-serif;

  /* Radii */
  --radius-shell: 24px;
  --radius-card: 20px;
  --radius-card-sm: 16px;
  --radius-tile: 14px;
  --radius-bar: 10px;
  --radius-pill: 9999px;

  /* Elevation */
  --shadow-shell: 0 24px 48px -12px rgba(17, 19, 18, 0.08);
  --shadow-card: 0 4px 16px -4px rgba(17, 19, 18, 0.03);
  --shadow-rail: 0 6px 20px -6px rgba(17, 19, 18, 0.05);
  --shadow-tooltip: 0 8px 20px -4px rgba(17, 19, 18, 0.25);

  /* Spacing & Layout */
  --topbar-height: 68px;
  --rail-width: 64px;
  --right-col-width: 320px;
  --gap-section: 20px;
  --gap-card: 16px;
}
