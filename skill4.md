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
```

### Typography Scale

| Role | Size | Weight | Line Height | Tracking | Extras |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Greeting / Page Title | `24px–28px` | `600–700` | `1.2` | `-0.02em` | `--text-primary` |
| Hero KPI (Cash Flow) | `28px–36px` | `700` | `1.15` | `-0.03em` | `tabular-nums` |
| Smart Wallet Total | `24px–28px` | `600–700` | `1.2` | `-0.02em` | `tabular-nums` + muted `USD` |
| Micro-KPI Value | `20px–24px` | `600` | `1.25` | `-0.01em` | `tabular-nums` |
| Card Title | `14px–15px` | `600` | `1.4` | `0` | `--text-primary` |
| Body / Descriptions | `12px–13px` | `400` | `1.45` | `0` | `--text-secondary` |
| Button / Pill Label | `12px–13px` | `600` | `1` | `0` | `--text-primary` on lime |
| Micro Labels & Ticks | `11px` | `500` | `1.2` | `0.01em` | `--text-muted` |

---

## 3. Layout Architecture (3-Zone Desktop Shell)

Outer container: `max-width: 1440px`, `border-radius: 24px`, `background: var(--bg-shell)`, `box-shadow: var(--shadow-shell)`, internal padding `20px 24px`.

### Zone 1: Top Navigation Bar (`height: 68px`)
- **Left**: Brand mark (`32px × 32px` rounded-lg electric lime icon badge with dark geometric symbol) + `Monetra` wordmark (`18px`, Bold).
- **Center**: Segmented horizontal navigation (`Dashboard`, `Analytics`, `Payments`, `Cards`, `Transaction`).
  - Active item: `--text-primary`, `font-weight: 600`.
  - Inactive items: `--text-secondary`, `font-weight: 500`, subtle dark hover.
- **Right**: Utility icon buttons (`36px × 36px` circles for Notifications bell and Settings gear) + circular user/brand avatar (`36px`, lime/emerald gradient fill).

### Zone 2: Left Floating Icon Rail (`width: 64px`)
Two detached vertical pill groups (`padding: 8px`, `border-radius: 9999px`, `background: var(--bg-rail)` or `#FFFFFF` with `--shadow-rail`):
1. **Primary Modules (Top Pill)**:
   - Dashboard grid (**Active state**: `40px` solid `#111312` circle with `#9CFF2E` or `#FFFFFF` icon)
   - Wallet / Cards
   - Analytics / Chart
   - Schedule / Activity Timer
   - Transactions / Ledger
   - Settings
2. **Footer Utilities (Bottom Pill)**:
   - Preferences / Gear
   - Help / Question circle
   - Logout / Exit icon

### Zone 3: Main Content Area (Asymmetric 2-Column Split)
Grid template: `grid-template-columns: minmax(0, 1fr) var(--right-col-width); gap: var(--gap-section);`

#### Left/Center Column (~70% width)
Vertical stack (`gap: 18px`):
1. **Header Row**:
   - Left: Greeting (`Good morning, Oripio`) + subtitle (`Stay on top of your tasks, monitor progress, and track status.`).
   - Right: Compact pill search input (`Search product`, `width: 220px`, `height: 40px`, magnifying glass icon, `#FFFFFF` fill, hairline border).
2. **Upper KPI Grid** (`grid-template-columns: 1.15fr 1fr 1fr; gap: 16px;`):
   - **`Smart Wallet` Card** (spans 2 rows vertically):
     - Header: `Smart Wallet` + subtitle (`Effortless saving goals.`) on left; `+ Add New` lime pill button on right.
     - Hero figure: `19,820.00 USD` + `Total Saving` micro caption.
     - Bottom row: 3 equal category quick tiles (`Travel`, `Property`, `Education`), `12px–14px` radius, `#F3F5F3` fill, tinted circular icons (`--cat-*-bg` / `--cat-*-icon`).
   - **`2×2` Micro-KPI Cards** (each has circular tinted icon, label, overflow `...` button, bold `tabular-nums` value, and trend delta):
     - `Current Balance` (`$7,000.75`, positive green delta `% ↗`)
     - `Savings` (`$5,300.50`, positive green delta `% ↗`)
     - `Income` (`$28,750.75`, positive green delta `% ↗`)
     - `Expenses` (`$21,450.00`, negative coral/red delta `% ↘`)
3. **Lower Analytics Card (`Cash Flow`)**:
   - Top row: Title `Cash Flow` + hero total (`$342,323.44`) on left; timeframe dropdown pill (`Yearly ⌄`) on right.
   - Series filter tabs: `Income` (active pill), `Expense`, `Savings`.
   - Vertical column chart (`Jan`–`Dec`):
     - Y-axis ticks (`0k`, `5k`, `10k`, `15k`, `20k`, `35k`) in `--text-muted`; no heavy gridlines.
     - Inactive bars: `#F1F3F1`, rounded top corners (`10px 10px 4px 4px`).
     - Active/focused bar (e.g., `Aug`): `linear-gradient(180deg, #9CFF2E 0%, #8EF524 100%)`.
     - Floating callout pill: `#111312` background, `#FFFFFF` bold text (`$8,689.20`), downward pointer triangle centered above the active bar.

#### Right Rail (~30% width, `320px`)
Vertical stack (`gap: 16px`):
1. **`Quick send` Card**:
   - Title + short caption (`View your income in a certain period of time`).
   - Horizontal strip of 6 circular avatars (`36px`, active contact with lime ring) + trailing chevron `>`.
2. **Virtual Card + Actions Card**:
   - **Virtual Visa Card** (`aspect-ratio: 1.586 / 1`, `border-radius: 16px`):
     - Dark metallic obsidian base (`#111312`) with soft emerald/lime ambient radial glow in the top-left corner.
     - EMV chip icon (top-left), `VISA` logo (top-right).
     - Masked number: `••••  ••••  3892  7835` (`tabular-nums`, letter-spacing `0.12em`).
     - Footer row: Holder (`Robart Esperanza`), `Valid Thru` (`18/90`), `CVV` (`235`).
   - **Dual Action Buttons** (`grid-template-columns: 1fr 1fr; gap: 10px`):
     - `Deposit`: Full pill, `--accent-lime` fill, `#111312` bold text.
     - `Transfer`: Full pill, `--bg-surface-subtle` fill, `#111312` bold text.
   - **`Quick Action` Grid**:
     - Section label + 3 equal rounded tiles (`12px–14px` radius, `#F3F5F3` fill): `Received` (`↓`), `Request` (`↑`), `More` (`⋮`).
3. **Promo Card (`Starter Plan`)**:
   - Bold title (`Starter Plan`) + 2-line muted description (`Upgrade to the enterprise plan & get attractive discounts`).
   - Full-width electric lime pill CTA (`Upgrade Plan`).

---

## 4. Interaction States & Micro-Animations

- **Primary Lime Buttons**:
  - Hover: Shift background to `#8EF524` + subtle lift (`transform: translateY(-1px)`).
  - Active: `transform: scale(0.98)`.
  - Focus-visible: `outline: 2px solid #111312; outline-offset: 2px;`.
- **Cash Flow Bar Chart**:
  - Hovering or clicking any month smoothly transitions its fill (`transition: background 180ms ease`) to `--accent-lime` and repositions the `#111312` callout pill with the month's exact formatted value.
- **Cards & Quick Tiles**:
  - Subtle surface shift on hover (`#FFFFFF` → `#F8FAF7`, `#F3F5F3` → `#EAECE9`) in `150ms ease`.
- **Reduced Motion**: Wrap transforms and transitions inside `@media (prefers-reduced-motion: no-preference)`.

---

## 5. Implementation Rules & Responsive Behavior

- **Responsive Breakpoints**:
  - `>= 1280px` (Desktop): Full 3-zone shell with left rail and asymmetric 2-column workspace.
  - `1024px–1279px` (Small Desktop): Slightly tighter right rail (`290px`) and `16px` gutters.
  - `< 1024px` (Tablet): Collapse floating left rail into a bottom bar or drawer; stack the right rail below the main grid as a 2-column sub-grid (`Quick send` + `Virtual Card` side by side).
  - `< 640px` (Mobile): Single-column stack; `2×2` micro-KPIs stay 2-column; `Cash Flow` chart scrolls horizontally if bar width drops below `28px`.
- **Data Formatting**: Format all currency with locale grouping and consistent decimals (`$19,820.00`); keep `tabular-nums` enabled everywhere.
- **Accessibility**:
  - Always maintain `>= 4.5:1` contrast (use `#111312` ink on `#9CFF2E` backgrounds—**never** white text on lime).
  - Add descriptive `aria-label` attributes to all icon-only rail buttons, overflow `...` menus, and top bar controls.
  - Expose chart bar values via `aria-label` (e.g., `"August income: $8,689.20"`) or a visually hidden data table.
