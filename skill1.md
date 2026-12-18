---

# Premium Enterprise ERP Dashboard — Design Skill

## 1. Design Objective

Build a premium, professional, production-quality ERP dashboard inspired by the provided Odoo dashboard design.

The interface must look like a real enterprise software product designed by an experienced UI/UX designer.

**Core design philosophy:**

- Professional, clean and functional.
- Human-designed, not AI-generated.
- Information-dense but not cluttered.
- Consistent spacing and alignment.
- Clear visual hierarchy.
- Realistic business data and interactions.
- Premium enterprise aesthetics.

Do not create a generic AI SaaS dashboard.

## 2. Visual Identity

### Color Palette

Use a light theme with navy, white, red and blue.

| Element         | Color   |
| --------------- | ------- |
| Main background | #F5F7FB |
| Sidebar         | #14233F |
| Primary navy    | #172B4D |
| Primary blue    | #2457C5 |
| Accent red      | #D92736 |
| Card background | #FFFFFF |
| Primary text    | #17243B |
| Secondary text  | #64748B |
| Borders         | #E2E8F0 |
| Success         | #15965A |
| Warning         | #E5A126 |

### Color Rules

- White should dominate the workspace.
- Navy should establish structure and navigation.
- Blue should represent primary actions and selected states.
- Red should be used for important alerts and selected highlights.
- Green should only represent positive status or growth.
- Avoid excessive gradients.
- Never use purple or violet as the primary accent.
- Avoid neon colors and glowing effects.

## 3. Typography

Use:

- Inter as the primary font.
- Font weights: 400, 500, 600 and 700.
- Clear heading hierarchy.
- Readable table typography.
- Consistent numerical formatting.

Avoid oversized headings and decorative typography.

## 4. Main Dashboard Layout

The dashboard must have three major structural areas:

### A. Left Sidebar

A fixed dark navy sidebar.

Navigation items:

1. Dashboard
2. Sales
3. Inventory
4. Purchase
5. Accounting
6. HR
7. Projects
8. Documents
9. Settings

Requirements:

- White or muted navigation icons.
- Active navigation item highlighted with a red background.
- Simple Lucide icons.
- Expandable navigation sections.
- Consistent icon sizing.
- Logo at the top.
- Version information at the bottom.
- Optional promotional section at the bottom.

### B. Top Navigation Bar

Include:

- Global search.
- Keyboard shortcut hint (Ctrl + K).
- Notification icon.
- Notification count.
- User profile image.
- User name and role.
- Profile dropdown.

The header must remain clean and compact.

### C. Main Workspace

Include:

**Page heading**

- Personalized welcome message.
- Short business activity description.
- Date range selector.

**KPI cards**

Create four cards:

1. Total Sales
2. Total Orders
3. Revenue
4. Active Customers

Each KPI card should contain:

- Relevant icon.
- Metric title.
- Large numerical value.
- Percentage change.
- Comparison with previous period.
- Small trend visualization where useful.

Do not use decorative graphs without business meaning.

## 5. Business Performance Section

Create a large analytics card.

Include:

- Sales performance chart.
- Current month versus previous month.
- Week-based or month-based filtering.
- Tabs for Sales, Purchases and Inventory.
- Chart legends.
- Proper axis labels.

Use blue for the current period and red for the previous period.

Charts must communicate actual business information.

## 6. Upcoming Tasks

Create a dedicated tasks panel.

Example tasks:

- Review pending purchase orders.
- Approve employee leave requests.
- Check low-stock items.
- Verify customer payments.

Each task must display:

- Task title.
- Due date and time.
- Department.
- Status or priority.
- Navigation to the relevant module.

## 7. Bottom Dashboard Sections

### Top Products

Display:

- Product thumbnail.
- Product name.
- Units sold.
- Growth percentage.

### Recent Activities

Display a chronological activity timeline.

Example:

- New order placed.
- Inventory updated.
- Invoice paid.
- New employee added.

### AI Assistant

Include a compact assistant panel in the lower dashboard area.

Requirements:

- Dark navy background.
- Simple chatbot icon.
- Online/offline status.
- Text input.
- Send button.
- Suggested business queries.

Example queries:

- Show sales summary.
- Show low-stock alerts.
- Show top customers.

The assistant must feel like an integrated ERP feature, not the main focus of the interface.

## 8. Components and Styling

### Cards

- White backgrounds.
- Subtle borders.
- Small corner radius.
- Very light shadows.
- Consistent padding.
- No excessive glassmorphism.

### Buttons

- Primary blue buttons.
- Secondary outlined buttons.
- Red buttons only for important destructive or urgent actions.
- Consistent hover and focus states.

### Tables

- Clear column headers.
- Proper row spacing.
- Subtle dividers.
- Status badges.
- Hover highlighting.
- Pagination where necessary.

### Icons

Use Lucide icons.

Avoid:

- Emoji.
- Random icon combinations.
- Decorative 3D illustrations.
- AI-generated-looking abstract icons.

## 9. Interaction Requirements

The dashboard must be functional, not just a static visual.

Implement:

- Working sidebar navigation.
- Search interaction.
- Date range filtering.
- Functional dashboard tabs.
- Notification dropdown.
- User profile dropdown.
- Interactive KPI cards where appropriate.
- Chart updates when filters change.
- Task navigation.
- Product detail navigation.
- AI assistant input and response states.

All buttons must have meaningful actions.

Do not create buttons that only look clickable.

## 10. Responsive Design

Prioritize desktop displays because this is an ERP administration interface.

Desktop:

- Fixed sidebar.
- Full-width workspace.
- Multi-column dashboard layout.

Tablet:

- Collapsible sidebar.
- Adjusted card grid.
- Scrollable tables when necessary.

Mobile:

- Drawer navigation.
- Single-column cards.
- Responsive charts.
- Touch-friendly controls.

Never allow horizontal page overflow.

## 11. Anti-AI Design Rules

These rules are mandatory.

DO NOT:

- Use excessive gradients.
- Use purple/violet AI SaaS palettes.
- Add random decorative graphics.
- Add unnecessary floating cards.
- Use oversized rounded containers everywhere.
- Use emoji as icons.
- Add decorative graphs to every card.
- Use excessive glassmorphism.
- Use unnecessary glowing borders.
- Fill every empty space with decoration.
- Make all cards visually identical without hierarchy.

DO:

- Maintain realistic spacing.
- Use consistent alignment.
- Make tables and data readable.
- Use restrained colors.
- Prioritize business information.
- Create natural visual hierarchy.
- Make every section serve a business purpose.
- Use realistic enterprise terminology.

## 12. Technical Implementation Guidelines

Recommended stack:

- React
- TypeScript
- Tailwind CSS
- Lucide React
- Recharts
- React Router
- PostgreSQL
- Node.js
- Express.js

Architecture:

- Reusable components.
- Modular page structure.
- Separate UI and business logic.
- Centralized API services.
- Proper loading states.
- Error handling.
- Consistent data models.

Suggested components:

```text
src/
├── components/
│   ├── Sidebar.tsx
│   ├── Topbar.tsx
│   ├── KPICard.tsx
│   ├── PerformanceChart.tsx
│   ├── UpcomingTasks.tsx
│   ├── TopProducts.tsx
│   ├── RecentActivities.tsx
│   └── AIAssistant.tsx
├── pages/
│   ├── Dashboard.tsx
│   ├── Sales.tsx
│   ├── Inventory.tsx
│   ├── Purchase.tsx
│   ├── Accounting.tsx
│   ├── HR.tsx
│   └── Settings.tsx
├── services/
├── hooks/
├── types/
└── App.tsx
```

## 13. Final Quality Checklist

Before completing the implementation, verify:

- [ ] Dashboard matches the supplied design direction.
- [ ] Navy sidebar and light workspace are consistent.
- [ ] Red and blue accents are balanced.
- [ ] KPI cards display realistic data.
- [ ] Charts are meaningful and readable.
- [ ] Tables are properly aligned.
- [ ] Navigation works.
- [ ] Search works.
- [ ] Filters work.
- [ ] AI assistant has a functional interaction.
- [ ] Responsive layouts work.
- [ ] No unnecessary animations.
- [ ] No emoji or generic AI decorations.
- [ ] No broken buttons or placeholder interactions.
- [ ] Consistent typography and spacing.

## 14. Final Design Standard

The finished product should feel like a commercially developed enterprise ERP platform.

Take inspiration from:

- Odoo's modular navigation.
- Stripe's clean data presentation.
- Linear's interface consistency.
- SAP Fiori's enterprise usability.

Do not copy their interfaces directly.

**Priority order:**

1. Functionality.
2. Information hierarchy.
3. Usability.
4. Visual consistency.
5. Premium aesthetics.

The result must look credible in a competitive Odoo hackathon presentation.
