---
name: niond-sales-analytics-dashboard
description: A fresh, modern SaaS sales analytics dashboard design system featuring pastel-tinted KPI cards (lavender, sky blue, mint green), electric lime-green action buttons, a teal promo card, crisp white data surfaces, and a clean 2-zone workspace layout.
---

# Niond Sales Analytics Dashboard UI/UX Skill

This skill defines the visual language, color token architecture, layout grid, component specifications, and data visualization rules for building the **Niond** Sales Analytics dashboard. Use this guide when generating React/Tailwind, HTML/CSS, or UI prototypes that require a bright, approachable, and structured sales management interface.

---

## 1. Visual Identity & Aesthetic

* **Style**: Soft Pastel Modern SaaS / Bright Editorial Analytics.
* **Surface Philosophy**: A soft cool off-white canvas (`#F3F5F7`) supports crisp pure white (`#FFFFFF`) elevated cards with generous rounded corners (`16px–20px`). Key performance indicators stand out immediately through **soft pastel color blocking** (Lavender, Sky Blue, Mint Green), while primary interactive actions use a punchy **electric lime-green** (`#D2F865`).
* **Hierarchy**: Visual hierarchy is achieved through **pastel vs. white surface contrast**, **high-contrast lime CTA pills**, and **generous internal padding** rather than heavy drop shadows or dark borders.

---

## 2. Color Palette

### Core Surfaces & Layout
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `canvas-bg` | `#F3F5F7` | Main workspace background behind cards |
| `sidebar-bg` | `#FFFFFF` | Left navigation rail |
| `card-bg` | `#FFFFFF` | Chart, meeting, team, analysis link, and table cards |
| `surface-subtle` | `#F4F5F7` | List item pills inside Team Member & More Analysis, header icon buttons |
| `border-subtle` | `#E5E7EB` | Faint table row dividers and subtle borders |

### Pastel KPI Card Surfaces
| Token | Hex | Icon Tint / Subtext | Usage |
| :--- | :--- | :--- | :--- |
| `kpi-lavender` | `#C7BEFE` | `#1E1B4B` / `#4338CA` | `Total Earning` KPI card |
| `kpi-sky` | `#A6CAFF` | `#0C2A4D` / `#1D4ED8` | `Average Earning` KPI card |
| `kpi-mint` | `#91E8BA` | `#064E3B` / `#047857` | `Conversation Rate` KPI card |

### Brand, Accent & Action Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `accent-lime` | `#D2F865` | Active sidebar pill, `Export`, `Share`, `Upgrade Now` buttons, brand badge |
| `accent-teal` | `#15989B` | `Upgrade to Pro` promo card background |
| `accent-teal-dark` | `#0E7A7D` | Subtle line-art illustration accents inside promo card |
| `accent-black` | `#111315` | `Click for meeting link` CTA button, Niond logo mark |
| `accent-blue-soft` | `#A6C8FF` | `Add more member` button background |

### Typography Colors
| Token | Hex | Usage |
| :--- | :--- | :--- |
| `text-primary` | `#111827` | Page title, KPI values, card headings, store names |
| `text-secondary` | `#6B7280` | Subtitles, date text, axis labels, table headers, inactive nav |
| `text-muted` | `#9CA3AF` | Helper text, role subtitles |
| `text-inverse` | `#FFFFFF` | Text inside the teal promo card and black meeting button |

---

## 3. Typography

* **Font Family**: Clean geometric sans-serif (`Plus Jakarta Sans`, `Poppins`, or `Inter`).
* **Scale & Weights**:
  * **Page Title** (`Dashboard`): `24px–26px`, Bold (`700`), tracking `-0.02em`.
  * **KPI Metric Value** (`242.65K`, `17.347K`, `74.86%`): `24px–28px`, Bold (`700`), `tabular-nums`.
  * **Card Title** (`Regular Sell`, `Top Store`, `Daily Meeting`, `Team Member`): `16px–18px`, SemiBold (`600`).
  * **Button Text** (`Export`, `Share`, `Upgrade Now`): `12px–13px`, SemiBold (`600`).
  * **Helper / Date / Axis Text**: `11px–12px`, Regular/Medium (`400–500`).

---

## 4. Layout & Grid Architecture

### Overall Shell
* **Outer Frame**: Rounded desktop container (`24px` radius if framed).
* **Sidebar**: Fixed width (`220px–240px`), pure white (`#FFFFFF`), containing:
  * **Top**: Brand logo mark (angled black slash bars) + bold `Niond` wordmark.
  * **Middle**: Primary vertical menu (`Dashboard`, `Statistics`, `Transaction`, `My Team`, `Sell Reports`, `Settings`).
  * **Bottom**: Centered user profile avatar + name (`Nora Watson`, `Sales Manager`) + `Log Out` link.
* **Main Workspace**: Flex-grow area on `#F3F5F7` canvas with `24px–28px` padding.

### Top Header Bar
* **Left**: `Dashboard` title + date subtitle (`14th Aug 2023`).
* **Right**: Horizontal cluster (`gap: 12px`) featuring:
  * Rounded-square message icon button (`40px x 40px`, white bg).
  * Rounded-square notification bell icon button (`40px x 40px`, white bg).
  * User profile cluster (circular avatar + `Nora Watson` + `Sales Manager`).

### Main Content Grid (2-Zone Asymmetric Layout)
Use a 12-column CSS grid (`gap: 20px`):

* **Left / Center Zone (9 columns)**:
  * **Row 1**: `3`-column equal grid of **Pastel KPI Cards** (`Total Earning`, `Average Earning`, `Conversation Rate`).
  * **Row 2**: Split row (`8` / `4` internal ratio):
    * **Regular Sell** (White grouped vertical bar chart card).
    * **More Analysis** (Compact heading + 2 clickable pill action rows + brand attribution).
  * **Row 3**: Full-width **Top Store** clean data table card.

* **Right Utility Zone (3 columns)**:
  * Vertical stack of 3 cards (`gap: 20px`):
    1. **Upgrade to Pro** (Teal `#15989B` promo card).
    2. **Daily Meeting** (White card with video icon, attendee avatars, and black CTA button).
    3. **Team Member** (White card with scrollable/stacked member rows and blue `Add more member` button).

---

## 5. Component Specifications

### Sidebar Navigation
* **Active Item**: Rounded pill (`rounded-xl` / `12px`), electric lime-green (`#D2F865`) background, crisp dark icon & medium-bold dark text.
* **Inactive Item**: Transparent background, `#374151` icon & text.

### Pastel KPI Cards
* **Border Radius**: `18px–20px` (`rounded-2xl`).
* **Structure**:
  * **Header**: Small circular dark icon badge (`20px–22px`, translucent dark tint) + concise label (`Total Earning`).
  * **Value**: Large centered/left-aligned bold figure (`242.65K`).
  * **Footer**: Tiny muted comparison line (`From the running month`, `+6.04% greater that last month`).

### Action Buttons
* **Lime Primary Pill** (`Export`, `Share`, `Upgrade Now`): `#D2F865` bg, `#111827` bold text, `rounded-lg` (`8px–10px`), compact padding (`6px 14px`).
* **Dark CTA Pill** (`Click for meeting link`): `#111315` bg, `#FFFFFF` text, `rounded-lg`.
* **Soft Blue Add Button** (`Add more member`): `#A6C8FF` bg, `#1D4ED8` / `#1E3A8A` text, circular white `+` icon on left, full width.

### More Analysis Action Rows
* **Surface**: Pure white `#FFFFFF` pill card (`rounded-xl`), subtle border or shadow.
* **Layout**: Small icon left + label (`Store Sell Ratio`, `Top item sold`) + chevron right (`>`).

### Top Store Table
* **Header**: `Top Store` title left + Lime `Share` button right.
* **Columns**: `Store Name`, `Location`, `Sell`, `Amount`.
* **Styling**: Minimalist layout with faint horizontal dividers (`1px solid #F1F5F9`), generous row height, no vertical borders.

### Team Member Rows
* **Surface**: Soft gray pill (`#F8F9FA`, `rounded-xl`, padding `8px 10px`).
* **Layout**: Circular avatar (`32px`) + Name (`SemiBold 12px`) + Role (`Regular 10px`, muted) + right chevron (`>`).

---

## 6. Data Visualization Guidelines

### Regular Sell (Grouped Vertical Bar Chart)
* **Shape**: Slim vertical bars (`6px–8px` width) with rounded top corners (`rounded-t-md`).
* **Series Colors**:
  * Series A (Primary): Soft Lavender (`#C7BEFE`).
  * Series B (Secondary): Soft Mint Green (`#91E8BA`).
* **Axes**:
  * **Y-Axis**: Minimal labels (`20k`, `30k`, `40k`, `50k`) in muted gray; ultra-faint horizontal gridlines.
  * **X-Axis**: Compact day abbreviations (`Sun`, `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`).
* **Controls**: Top-right lime `Export` button.

---

## 7. Spacing & Responsive Rules

* **Card Border Radius**: `18px–20px` (`rounded-2xl`) for main cards; `10px–12px` for nested pill items and buttons.
* **Grid Gap**: `20px` consistently across main columns and rows.
* **Desktop (`>= 1280px`)**: Full sidebar + 9/3 asymmetric grid layout.
* **Tablet (`768px – 1279px`)**: Collapsible/icon-only sidebar; right utility zone wraps below the main 9-column zone as a 3-column horizontal row.
* **Mobile (`< 768px`)**: Slide-out navigation drawer; KPI cards stack `1` or `2` per row; `Top Store` table scrolls horizontally inside its card.
