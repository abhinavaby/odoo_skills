---
name: vektora-studio-dashboard
description: A clean, corporate-modern agency and finance dashboard design system featuring a deep navy sidebar frame, crisp inset white workspace, emerald green primary actions, tabbed project progress tables, a multi-segment donut statistic card, and dual-series cashflow line charts.
---

# Vektora Studio Dashboard UI/UX Skill

This skill defines the visual language, color token architecture, layout grid, component specifications, and data visualization rules for building the **Vektora** agency & financial management dashboard. Use this guide when generating React/Tailwind, HTML/CSS, or UI prototypes for project tracking, studio operations, and cashflow monitoring.

---

## 1. Visual Identity & Aesthetic

* **Style**: Clean Corporate SaaS / Agency Operations.
* **Surface Philosophy**: A deep navy application shell (`#052054`) frames a bright, softly rounded inset workspace (`#F4F7FC`). Inside, pure white (`#FFFFFF`) elevated cards with subtle borders/shadows organize project tables, statistics, cashflow charts, and payment logs cleanly.
* **Hierarchy**: Visual hierarchy is guided by the **deep navy vs. light workspace contrast**, **emerald green primary CTAs** (`View all`, active tabs, progress bars), and structured horizontal alignment.

---

## 2. Color Palette

### Core Surfaces & Shell
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `shell-navy` | `#052054` | Outer frame, left sidebar navigation rail |
| `sidebar-active` | `#122D63` | Active sidebar navigation item background pill |
| `canvas-bg` | `#F4F7FC` | Main inset workspace background behind cards |
| `card-bg` | `#FFFFFF` | Project summary, Statistic, Cashflow, and Recent payment cards |
| `surface-subtle` | `#F3F6FA` | Search input background, subtle icon backgrounds, highlight column |
| `border-subtle` | `#E5E9F2` | Table dividers, tab underlines, outlined button borders |

### Brand, Accent & Semantic Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `accent-green` | `#10B981` | `View all` buttons, active tab underline, task progress fill, Income line |
| `accent-green-soft` | `#E6F8F2` | Mini icon badge background (`Project`, `Employee`) |
| `accent-yellow` | `#FACC15` | `Outcome` line in Cashflow chart, `Web Development` donut segment |
| `accent-blue` | `#0F52BA` | `Product Design` donut segment |
| `accent-cyan` | `#7DD3FC` | `Visual Identity` donut segment |

### Typography Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `text-primary` | `#0F172A` | Page title, card headings, KPI values, project & client names |
| `text-secondary` | `#64748B` | Table headers, dates, subtitles, inactive tabs, axis labels |
| `text-sidebar` | `#94A3B8` | Inactive sidebar links, section headers (`Studio`, `Finance`) |
| `text-inverse` | `#FFFFFF` | Brand logo, active sidebar link, `View all` button text |

---

## 3. Typography

* **Font Family**: Clean geometric sans-serif (`Plus Jakarta Sans`, `Inter`, or `DM Sans`).
* **Scale & Weights**:
  * **Page Title** (`Dashboard`): `20px–22px`, Bold (`700`), tracking `-0.02em`.
  * **Card Title** (`Project summary`, `Statistic`, `Cashflow`, `Recent payment`): `15px–16px`, SemiBold (`600`).
  * **KPI Metric Value** (`38`, `24`): `18px–20px`, Bold (`700`), `tabular-nums`.
  * **Table Cell / List Text**: `12px–13px`, Medium/Regular (`400–500`).
  * **Helper / Date / Axis Text**: `10px–11px`, Regular/Medium (`400–500`).

---

## 4. Layout & Grid Architecture

### Overall Shell
* **Outer Frame**: Deep navy (`#052054`) desktop container (`rounded-2xl` / `16px–20px`).
* **Sidebar**: Fixed width (`200px–220px`), `#052054` background, containing:
  * **Top**: White geometric `V` mark + bold `Vektora` wordmark.
  * **Middle**: Primary `Dashboard` link + grouped sections:
    * `Studio` (`Project`, `Timesheet`, `Team`)
    * `Finance` (`Cashflow`, `Payroll`, `Banking`)
  * **Bottom**: `Setting` link anchored at bottom.
* **Main Inset Workspace**: Soft light blue-gray (`#F4F7FC`) rounded panel (`rounded-2xl`) taking up remaining width inside the navy frame.

### Top Header Bar
* **Left**: `Dashboard` title + wide rounded `General search...` input bar (`bg-white`).
* **Right**: Circular notification bell button (`bg-white`) + user profile pill (Circular avatar + `Arka Maulana` + `Project Manager` + chevron).

### Main Content Grid (2-Row Asymmetric Grid)
Use a 12-column CSS grid (`gap: 18px`):

* **Row 1**:
  * **Project summary** (`8` columns): Tabbed data table card with progress bars.
  * **Statistic** (`4` columns): Donut chart card with quarter filter and 2 bottom summary counters.
* **Row 2**:
  * **Cashflow** (`7` columns): Dual-series smooth line chart card.
  * **Recent payment** (`5` columns): Clean 4-row payment log card.

---

## 5. Component Specifications

### Sidebar Navigation
* **Active Item**: Rounded rectangle (`rounded-lg` / `8px`), translucent lighter navy fill (`#122D63`), crisp white icon & bold text.
* **Section Headers** (`Studio`, `Finance`): `10px–11px`, muted `#64748B`, generous top spacing.

### Project Summary Table
* **Header**: `Project summary` title left; `Export` (white outlined pill) + `View all` (solid emerald `#10B981` pill) right.
* **Tabs**: Horizontal tab strip (`Ongoing`, `Negotiation`, `Finished`). Active tab uses `#10B981` text and a `2px` bottom emerald underline.
* **Columns**: `Project name`, `Project type`, `Team` (overlapping `24px` circular avatars), `Start date`, `End date`, `Task progress`.
* **Task Progress Bar**: Slim horizontal track (`4px` height, `#E5E9F2`), emerald `#10B981` fill, right-aligned percentage (`80%`, `35%`, `74%`, `46%`).

### Statistic Card
* **Header**: `Statistic` title left + subtle outlined dropdown (`Q4 2021 ⌄`) right.
* **Body**: Left-aligned thick donut chart; right-aligned vertical dot legend (`Product Design`, `Web Development`, `Visual Identity`, `Illustration`).
* **Footer Counters**: `2`-column horizontal split featuring tinted green square icon badge (`36px x 36px`, `rounded-lg`) + bold count (`38`, `24`) + muted label (`Project`, `Employee`).

### Recent Payment Card
* **Header**: `Recent payment` title left + solid emerald `View all` button right.
* **Row Layout**: Clean stacked rows with circular avatar (`32px`) + Name & Company, Amount & Method (`$6800,50` / `PayPal`), Project Type & Duration, Date & Time, and vertical overflow icon (`⋮`).

---

## 6. Data Visualization Guidelines

### 1. Cashflow (Dual-Series Smooth Line Chart)
* **Series Colors**:
  * **Income**: Smooth `#10B981` emerald line (`2px` stroke).
  * **Outcome**: Smooth `#FACC15` yellow line (`2px` stroke).
* **Legend**: Aligned top-right with small colored dots (`Income`, `Outcome`).
* **Highlight & Tooltip**:
  * Subtle translucent light-blue vertical highlight band behind the active month (`May`).
  * Small green circular marker on the line with a crisp white floating popover card (`$5240.00` / `12 Project`).
* **X-Axis**: Compact month labels (`Jan` – `Dec`).

### 2. Statistic (Donut Chart)
* **Style**: Clean thick ring chart with inner white cutout, no heavy borders.
* **Segment Colors**: Deep Blue (`#0F52BA`), Bright Yellow (`#FACC15`), Soft Cyan (`#7DD3FC`), and Emerald Green (`#10B981`).

---

## 7. Spacing & Responsive Rules

* **Card Border Radius**: `14px–16px` (`rounded-2xl`) for all cards; `8px` (`rounded-lg`) for buttons and nested controls.
* **Grid Gap**: `18px` consistently across rows and columns.
* **Desktop (`>= 1280px`)**: Persistent navy sidebar + `8/4` top row + `7/5` bottom row.
* **Tablet (`768px – 1279px`)**: Collapsible icon-only navy sidebar; all cards expand cleanly to full width or `2`-column pairs.
* **Mobile (`< 768px`)**: Slide-out navigation drawer; `Project summary` table scrolls horizontally inside its card.
