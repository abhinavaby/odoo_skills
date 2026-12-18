---
name: corporate-enterprise-erp-dashboard
description: Build a premium, realistic enterprise ERP dashboard using warm ivory, forest green, burnt orange and muted teal, based on the supplied dashboard reference.
---

# Corporate Enterprise ERP Dashboard — Design Skill

## 1. Design Vision

Build a premium, production-quality ERP administration dashboard inspired by the supplied corporate enterprise dashboard reference.

The interface should resemble commercially developed enterprise software, not a generic AI-generated SaaS template.

### Design philosophy

- Sophisticated corporate appearance.
- Warm, neutral visual identity.
- Strong information hierarchy.
- Functional, data-driven components.
- Professional typography.
- Clean and consistent spacing.
- Realistic business information.
- Minimal decorative elements.

The dashboard should feel trustworthy, mature and suitable for real business operations.

---

## 2. Visual Identity and Color System

Use a completely different visual identity from conventional blue-and-purple SaaS dashboards.

### Primary color palette

| Element | Color |
|---|---|
| Main background | #F5F0E8 |
| Card background | #FFFCF7 |
| Sidebar | #1E302B |
| Primary text | #202A26 |
| Secondary text | #69746D |
| Forest green | #29483D |
| Burnt orange | #C45B2D |
| Muted teal | #397B80 |
| Borders | #E5DDD2 |
| Success | #36845B |
| Warning | #D99A37 |
| Critical | #C94B43 |

### Color application

- Ivory should dominate the main workspace.
- Forest green should establish navigation and important structural elements.
- Burnt orange should highlight primary actions and selected navigation.
- Muted teal should represent secondary information and analytics.
- Red should be reserved for critical alerts.
- Green should represent positive financial or operational status.

Avoid excessive gradients, neon colors, purple and glowing effects.

---

## 3. Typography

Use a professional typography system.

Recommended fonts:
- Inter for body text and interface elements.
- Manrope for headings and section titles.
- Optional editorial serif typography for the main page heading, if it remains readable.

### Typography hierarchy

- Main page heading: 32–38px.
- Section headings: 18–22px.
- KPI values: 26–30px.
- Body text: 13–15px.
- Metadata: 11–12px.

Use consistent font weights:
- 400: Regular.
- 500: Medium.
- 600: Semibold.
- 700: Bold.

Avoid oversized typography and unnecessary decorative fonts.

---

## 4. Overall Dashboard Architecture

The desktop dashboard consists of three primary areas:

1. Left navigation sidebar.
2. Top navigation header.
3. Main business workspace.

Prioritize a 1440px desktop viewport while supporting other screen sizes.

### A. Left Sidebar

Create a fixed dark forest-green sidebar.

Recommended width: 200px.

Include:

- Odoo-style logo placement.
- Overview.
- Sales.
- CRM.
- Procurement.
- Inventory.
- Finance.
- People.
- Projects.
- Reports.
- Settings.

### Sidebar styling

- Background: #1E302B.
- Navigation text: #F5F3ED.
- Icons: Muted white.
- Active item: Burnt orange background.
- Active text: White.
- Simple Lucide icons.
- Expandable menu items.
- Consistent spacing.

At the bottom, include:
- A compact promotional image or business information panel.
- Application version.
- System status indicator.

Do not overcrowd the sidebar.

---

## 5. Top Navigation Header

Create a clean horizontal header.

Include:

- Breadcrumb navigation.
- Global search.
- Keyboard shortcut hint (Ctrl + K).
- Notification icon.
- Notification count.
- User profile image.
- Administrator name and role.
- Profile dropdown.

The header should use a warm white background and subtle bottom border.

Keep it compact and aligned.

---

## 6. Main Workspace — Company Overview

### Page heading

Display:

**Company overview**

Subtitle:

Operations snapshot · December 2026

Include a date range selector on the right.

Use a strong editorial heading with a professional appearance.

### KPI Cards

Create four primary KPI cards.

#### Card 1 — Net Revenue
- Value: ₹28.6L
- Growth: +8.4%
- Comparison: vs last month
- Icon: TrendingUp

#### Card 2 — Open Orders
- Value: 186
- Growth: +5.1%
- Comparison: vs last month
- Icon: ShoppingCart

#### Card 3 — Inventory Value
- Value: ₹42.8L
- Growth: +2.3%
- Comparison: vs last month
- Icon: Package

#### Card 4 — Receivables
- Value: ₹6.2L
- Change: -1.2%
- Comparison: vs last month
- Icon: Wallet

### KPI styling

- White/ivory card backgrounds.
- Subtle borders.
- Small corner radius.
- Consistent padding.
- Large numerical values.
- Restrained colored icon containers.
- Small trend indicators where useful.

Do not put unnecessary graphs inside every card.

---

## 7. Revenue and Orders Analytics

Create a large business analytics section.

Title: Revenue & Orders Trend.

Include:
- Revenue trend.
- Orders trend.
- Current month.
- Previous month.
- Weekly data points.
- Chart legends.
- Revenue values in Indian rupees.

### Chart styling

- Forest green or muted teal for current period.
- Burnt orange for previous period.
- Light gridlines.
- Minimal axis labels.
- Clear tooltips.
- Responsive chart dimensions.

Provide tabs for:
- Revenue.
- Orders.

Charts should represent meaningful business data.

---

## 8. Receivables Ageing

Create a financial information panel.

Title: Receivables Ageing.

Display a structured table:

| Age Bucket | Amount | Percentage |
|---|---:|---:|
| 0–30 days | ₹1,80,000 | 29% |
| 31–60 days | ₹1,45,000 | 23% |
| 61–90 days | ₹1,12,000 | 18% |
| Above 90 days | ₹1,85,000 | 30% |
| Total | ₹6,20,000 | 100% |

Requirements:
- Clear table headers.
- Right-aligned monetary values.
- Proper spacing.
- Highlight the total row.
- View Report navigation.

---

## 9. Purchase Approvals Queue

Create an operational approval panel.

Display:

| Vendor | Amount | Priority | Status |
|---|---:|---|---|
| Global Traders | ₹1,20,000 | High | Pending |
| TechNova Ltd. | ₹95,000 | Medium | Pending |
| Bright Systems | ₹72,500 | Low | Pending |
| Prime Industries | ₹60,000 | Medium | Review |

Include:
- Vendor information.
- Amount.
- Priority badges.
- Approval status.
- View All action.

Use restrained status colors.

High-priority requests should be visually noticeable without making the entire section look alarming.

---

## 10. Inventory Exceptions

Create a dedicated inventory alert table.

Title: Inventory Exceptions.

Columns:
- SKU.
- Product.
- Stock Level.
- Status.

Example records:

| SKU | Product | Stock | Status |
|---|---|---:|---|
| STK-001 | Wireless Mouse | 8 | Low Stock |
| STK-012 | Mechanical Keyboard | 12 | Low Stock |
| STK-018 | USB-C Hub | 20 | Reorder |
| STK-027 | Monitor 24" | 3 | Critical |

Use:
- Red badges for critical stock.
- Orange badges for reorder warnings.
- Product thumbnails only when useful.
- View All action.

---

## 11. Recent Business Activity

Create a chronological business activity timeline.

Example events:

- 2:45 PM — New sales order #SO-1047 placed by TechNova Ltd.
- 1:30 PM — Inventory updated for Wireless Mouse (+50).
- 12:20 PM — Payment received from Global Traders.
- 11:10 AM — New employee added: Sneha R Nair.

Requirements:
- Time labels.
- Activity descriptions.
- Small colored timeline indicators.
- Subtle dividers.
- View All navigation.

Do not overuse timeline animations.

---

## 12. AI Assistant Panel

Include a compact AI assistant in the lower-right dashboard area.

### Visual direction

- Light warm ivory or soft forest-green treatment.
- Clean input field.
- Simple assistant icon.
- Online status.
- Subtle accent details.
- No glowing AI effects.

### Suggested queries

- Show sales summary.
- Low stock alerts.
- Top customers.

### Functionality

- Text input.
- Send button.
- Loading state.
- Response area.
- Suggested prompts.
- Error handling.

The AI assistant should support ERP operations without dominating the dashboard.

---

## 13. Component Design Standards

### Cards

- Background: #FFFCF7.
- Border: 1px solid #E5DDD2.
- Border radius: 10–14px.
- Subtle shadows only.
- Consistent internal spacing.

### Tables

- Clear column hierarchy.
- Consistent row heights.
- Right-aligned numerical values.
- Subtle row dividers.
- Readable status badges.
- Hover highlighting.

### Buttons

Primary:
- Forest green or burnt orange.
- White text.
- Clear hover state.

Secondary:
- Transparent or ivory background.
- Thin neutral border.
- Dark text.

Danger:
- Restrained red.

### Icons

Use Lucide React.

Recommended icons:
- LayoutDashboard.
- ShoppingCart.
- Package.
- Wallet.
- Users.
- FileText.
- ChartNoAxesCombined.
- Settings.
- Truck.
- ClipboardCheck.

Never use emoji as interface icons.

---

## 14. Interaction Requirements

The dashboard must be functional.

Implement:

- Sidebar navigation.
- Expandable navigation groups.
- Global search.
- Date range selection.
- KPI detail navigation.
- Analytics tabs.
- Chart tooltips.
- Purchase approval actions.
- Inventory detail navigation.
- Notification dropdown.
- Profile dropdown.
- AI assistant interaction.
- View All navigation.
- Loading and empty states.
- Error feedback.

Every visible button must perform a meaningful action.

Avoid decorative or non-functional controls.

---

## 15. Technical Implementation

Recommended technology stack:

- React.
- TypeScript.
- Tailwind CSS.
- Lucide React.
- Recharts.
- React Router.
- Node.js.
- Express.js.
- PostgreSQL.
- Prisma ORM.

### Suggested project structure

```text
src/
├── components/
│   ├── Sidebar.tsx
│   ├── Header.tsx
│   ├── KPISection.tsx
│   ├── RevenueChart.tsx
│   ├── ReceivablesAgeing.tsx
│   ├── PurchaseApprovals.tsx
│   ├── InventoryExceptions.tsx
│   ├── RecentActivity.tsx
│   └── AIAssistant.tsx
├── pages/
│   ├── Overview.tsx
│   ├── Sales.tsx
│   ├── CRM.tsx
│   ├── Procurement.tsx
│   ├── Inventory.tsx
│   ├── Finance.tsx
│   ├── People.tsx
│   ├── Projects.tsx
│   └── Reports.tsx
├── services/
├── hooks/
├── types/
├── layouts/
└── App.tsx
```

### Architecture principles

- Use reusable components.
- Separate UI from business logic.
- Keep API calls in service modules.
- Use typed interfaces.
- Implement proper authentication and authorization.
- Use server-side validation.
- Handle loading, error and empty states.
- Use realistic backend-driven data.

---

## 16. Responsive Design

Desktop:
- Fixed sidebar.
- Multi-column workspace.
- Full analytics and table visibility.

Tablet:
- Collapsible sidebar.
- Responsive card grid.
- Tables with controlled horizontal scrolling.

Mobile:
- Drawer navigation.
- Single-column layout.
- Stacked KPI cards.
- Responsive charts.
- Touch-friendly controls.

Avoid horizontal page overflow.

---

## 17. Anti-AI Design Rules

These rules are mandatory.

### Never use

- Purple/violet AI SaaS color palettes.
- Excessive gradients.
- Neon or glowing borders.
- Random floating shapes.
- Unnecessary glassmorphism.
- Emoji icons.
- Decorative 3D illustrations.
- Excessive card nesting.
- Unnecessary graphs.
- Oversized rounded containers.
- Generic AI-generated dashboard layouts.

### Always use

- Realistic enterprise data.
- Consistent spacing.
- Functional tables.
- Meaningful charts.
- Natural typography.
- Restrained colors.
- Strong information hierarchy.
- Practical navigation.
- Purposeful visual elements.

---

## 18. Final Quality Checklist

Before delivering the dashboard, verify:

- [ ] Warm ivory background is consistent.
- [ ] Forest-green sidebar is implemented.
- [ ] Burnt-orange accents are balanced.
- [ ] Muted teal is used appropriately.
- [ ] Typography looks professional.
- [ ] KPI cards display realistic data.
- [ ] Revenue analytics are readable.
- [ ] Receivables table is aligned.
- [ ] Purchase approvals are functional.
- [ ] Inventory alerts are visible.
- [ ] Recent activity is chronological.
- [ ] AI assistant works.
- [ ] Navigation is functional.
- [ ] All visible controls work.
- [ ] Responsive design is tested.
- [ ] No generic AI decorations remain.

---

## 19. Final Design Standard

The final product must look like a premium commercial ERP platform suitable for an enterprise environment.

Use inspiration from:
- Odoo's modular business applications.
- SAP Fiori's enterprise usability.
- Stripe's financial data presentation.
- Linear's interface consistency.

Do not copy these products directly.

### Priority order

1. Business functionality.
2. Information hierarchy.
3. Enterprise usability.
4. Visual consistency.
5. Premium aesthetics.

**Final instruction:** Treat the supplied dashboard image as the primary visual reference. Reproduce its visual identity, layout proportions, spacing, typography and component hierarchy as closely as possible while implementing a genuinely functional ERP application. Do not replace the design with a generic dashboard template.
