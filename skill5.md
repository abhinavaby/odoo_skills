---
name: dealdeck-admin-dashboard
description: A clean, modern SaaS analytics and admin dashboard design system featuring soft rounded cards, a vibrant electric indigo primary accent, pill-shaped status badges, and high-contrast data visualizations.
---

# DealDeck Admin Dashboard UI/UX Skill

This skill defines the visual language, layout architecture, component patterns, and data visualization rules for building the **DealDeck** style admin dashboard. Use this guide when generating React/Tailwind, HTML/CSS, or design prototypes that require a crisp, uncluttered analytics interface.

---

## 1. Visual Identity & Aesthetic

* **Style**: Modern SaaS / Soft Minimalism.
* **Surface Philosophy**: A soft cool-gray canvas background (`#F3F4F9`) paired with pure white (`#FFFFFF`) elevated cards with generous rounded corners and very subtle or zero drop shadows.
* **Hierarchy**: Visual hierarchy is achieved primarily through **color blocking** (a single vibrant primary KPI card), **typographic weight**, and **pill-shaped badges**, rather than heavy borders or dark shadows.

---

## 2. Color Palette

### Core Surfaces
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `canvas-bg` | `#F3F4F9` | Main application background behind all cards |
| `surface-card` | `#FFFFFF` | Sidebar, KPI cards, chart cards, header action buttons |
| `surface-subtle` | `#F4F5F7` | Neutral icon containers, inactive dropdown pills |
| `surface-dark` | `#11131A` | Promo/Upgrade card, chart hover tooltips |

### Brand & Accents
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `primary-blue` | `#3F51F5` | Active navigation pill, hero KPI card, primary chart series, CTA buttons |
| `primary-blue-light` | `#5E6FF7` | Gradient highlight on active buttons / hero card |
| `primary-blue-soft` | `#8D98FA` | Secondary overlapping data bubbles |

### Semantic Status Colors
| Token | Background Hex | Text Hex | Usage |
| :--- | :--- | :--- | :--- |
| `status-positive` | `#7CF07D` | `#0E3B10` | Positive growth pills (e.g., `+2,08%`, `+12,4%`) |
| `status-negative` | `#F24E4E` | `#FFFFFF` | Negative trend pills (e.g., `-2,08%`, `-1,04%`) |

### Typography Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `text-primary` | `#111827` | Headings, primary KPI numbers, active labels |
| `text-secondary` | `#6B7280` | Subtitles, card descriptions, nav section labels, axis labels |
| `text-muted` | `#9CA3AF` | Dates, comparison labels ("vs last month") |
| `text-inverse` | `#FFFFFF` | Text inside the primary blue card, dark promo card, and dark tooltip |

---

## 3. Typography

* **Font Family**: Clean geometric sans-serif (`Plus Jakarta Sans`, `Inter`, or `DM Sans`).
* **Scale & Weights**:
  * **Page Title**: `24px–28px`, Bold (`700`), tracking `-0.02em`.
  * **Card Title**: `16px–18px`, SemiBold (`600`).
  * **KPI Metric Value**: `28px–32px`, Bold (`700`), `tabular-nums`.
  * **Subtitle / Helper Text**: `12px–13px`, Regular (`400`), `#6B7280`.
  * **Navigation Section Header**: `11px`, Medium (`500`), Uppercase, tracking `0.06em`, `#9CA3AF`.
  * **Navigation Item**: `14px`, Medium (`500`).
  * **Badge / Pill Text**: `11px–12px`, SemiBold (`600`).

---

## 4. Layout & Grid Architecture

### Overall Shell
* **Outer Frame**: Rounded container (`24px`–`32px` radius if framed on desktop) on `#F3F4F9` canvas.
* **Sidebar**: Fixed width (`240px–260px`), pure white (`#FFFFFF`), `24px` border-radius or full-height left rail, internal padding `24px`.
* **Main Workspace**: Flex-grow area with `24px–32px` padding.

### Top Header Bar
* **Left**: Page title ("Sales Report") + Subtitle date ("Friday, December 15th 2023").
* **Right**: Horizontal cluster (`gap: 12px`) containing:
  * Circular icon button (`40px x 40px`, white bg): Search icon.
  * Circular icon button (`40px x 40px`, white bg): Notification bell with subtle red dot indicator.
  * User Profile Pill: Circular avatar (`40px`) + Name (`SemiBold 14px`) + Role (`Regular 12px`).

### Main Content Grid (Bento / Dashboard Grid)
Use a 12-column CSS grid with `20px` gap:
* **Left/Center Zone (8 columns)**:
  * **Top**: 2x2 Grid of **KPI Summary Cards**.
  * **Bottom**: Full-width **Customer Habits** grouped vertical bar chart card.
* **Right Zone (4 columns)**:
  * **Top**: **Product Statistic** radial progress/donut chart card with category legend list.
  * **Bottom**: **Customer Growth** overlapping bubble chart card with country progress bars.

---

## 5. Component Specifications

### Cards
* **Border Radius**: `20px` (`rounded-2xl` / `rounded-[20px]`).
* **Padding**: `20px–24px`.
* **Background**: `#FFFFFF` (Default) or `#3F51F5` with subtle gradient (Hero KPI card).
* **Border**: None (rely on `#FFFFFF` vs `#F3F4F9` contrast).

### Sidebar Navigation
* **Brand Header**: Geometric logo mark (`32px`) + Bold wordmark (`DealDeck`).
* **Menu Groups**: Divided into `MENU`, `FINANCIAL`, and `TOOLS`.
* **Active Item**: Full-width pill (`rounded-xl` / `12px`), `#3F51F5` background, white icon & text, subtle blue glow shadow (`0 8px 16px -4px rgba(63, 81, 245, 0.3)`).
* **Inactive Item**: Transparent background, `#4B5563` icon & text.
* **Bottom Promo Card**: Dark `#11131A` card (`rounded-2xl`), small white circular icon container at top-left, white heading ("Upgrade Pro"), muted description, full-width primary blue pill button (`Upgrade $30`).

### KPI Summary Cards
* **Header Row**: Square rounded icon badge (`40px x 40px`, `rounded-xl`) on left + Trend pill badge on right.
* **Body**: Metric label (`13px`) + Large bold number (`28px–32px`) alongside a compact muted comparison string (`Products vs last month`).
* **Hero Variant (Total Sales)**: `#3F51F5` background, white icon badge (`bg-white`), dark icon, white text.
* **Standard Variant**: `#FFFFFF` background, `#F4F5F7` icon badge, dark text.

### Dropdown Filter Pills
* Compact pill (`rounded-full` or `rounded-xl`), `#F4F5F7` background, `12px` medium text (e.g., `Today`, `This year`), paired with a small chevron-down icon.

### Badges / Trend Pills
* Fully rounded (`9999px`).
* Padding: `4px 10px`.
* Font: `11px`, SemiBold (`600`), tabular numbers.
* Green (`#7CF07D`) for positive trends; Red (`#F24E4E`) for negative trends.

---

## 6. Data Visualization Guidelines

### 1. Customer Habits (Grouped Bar Chart)
* **Shape**: Thick vertical bars with fully rounded pill tops and bottoms (`border-radius: 9999px`).
* **Series Colors**:
  * Series A ("Seen product"): Neutral light gray (`#E5E7EB`).
  * Series B ("Sales"): Primary electric blue (`#3F51F5`).
* **Legend**: Positioned above chart on left with small circular dots.
* **Y-Axis**: Minimal labels (`0K`, `10K`, `20K`, `40K`, `60K`) in muted gray; no heavy vertical or horizontal gridlines.
* **Interactive Tooltip**: Dark rounded popover (`#11131A`, `rounded-xl`) with white text, colored dot indicators per series, and bold tabular numbers.

### 2. Product Statistic (Concentric Radial Arcs)
* **Shape**: Open circular/arc progress rings with rounded stroke caps (`stroke-linecap: round`).
* **Colors**: Primary Blue (`#3F51F5`), Alert Red (`#F24E4E`), and light gray track backgrounds (`#E5E7EB`).
* **Callout**: Large bold center-right total (`9.829`), subtitle (`Products Sales`), and positive trend pill (`+5,34%`).
* **Legend List**: Stacked rows with Category Icon + Name (left), Bold Count + Trend Pill (right).

### 3. Customer Growth (Bubble Chart + Progress List)
* **Left Side (Visual)**: Overlapping circular bubbles sized proportionally to value, shaded in varying opacities/tints of `#3F51F5`, containing centered white bold numbers.
* **Right Side (Breakdown)**: Stacked country rows featuring a circular flag icon, country name, and a slim rounded horizontal progress bar (`4px` height, `#E5E7EB` track, `#3F51F5` fill).

---

## 7. Spacing & Responsive Rules

* **Standard Gap**: `20px` between cards; `16px` inside cards between sections.
* **Desktop (`>= 1280px`)**: Full sidebar + 8/4 bento grid.
* **Tablet (`768px – 1279px`)**: Collapsible/icon-only sidebar; stack the right 4-column widgets below the main 8-column area in a 2-column row.
* **Mobile (`< 768px`)**: Slide-out drawer for navigation; all KPI cards stack 1 or 2 per row; charts span 100% width.
