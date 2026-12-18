---
description: Recreate the supplied minimalist personal finance dashboard
  with a soft neutral canvas, white rounded workspace, vivid lime
  rewards card, and clear financial widgets.
name: premium-personal-finance-dashboard
---

# Premium Personal Finance Dashboard --- Design Skill

## 1. Design Goal

Recreate the supplied reference as a polished personal finance / digital
banking dashboard. The design is calm, friendly, minimal, and premium
rather than a conventional enterprise ERP dashboard.

The reference is a personal wealth overview with: - A personalized
greeting and compact top navigation. - A prominent active-balance panel
with currency selection. - A bright lime rewards panel. - Spending,
earning, and transaction cards. - Small, purposeful charts and
transaction status indicators.

Prioritize fidelity to the reference's layout, proportions, restrained
typography, soft surfaces, and lime-green accent.

## 2. Visual Identity

### Color palette

  Purpose                  Color
  ------------------------ -----------
  Outer page canvas        `#D6D6D6`
  Main dashboard surface   `#F7F7F7`
  Primary card             `#FFFFFF`
  Primary text             `#151515`
  Secondary text           `#858585`
  Muted labels             `#A0A0A0`
  Divider / track          `#EAEAEA`
  Main lime accent         `#A8ED63`
  Deep green action        `#14552B`
  Positive amount          `#23965A`
  Negative amount          `#D65C5C`
  Soft green surface       `#E9F8D9`

Use lime selectively for the rewards panel, selected navigation, chart
progress, and a few key actions. Keep most of the interface white and
neutral.

Do not introduce purple, blue gradients, neon glows, glassmorphism, or
unrelated accent colors.

## 3. Layout and Composition

### Overall frame

-   Design for a desktop-first dashboard, approximately 1440 × 900.
-   Use a soft grey page background.
-   Center a large white/off-white application canvas with generous
    outer margins.
-   The dashboard canvas should have rounded corners (approximately
    24--30px).
-   Use a compact, consistent spacing system.
-   Keep the content grid aligned and visually balanced.

### Main grid

The reference uses: 1. A compact top navigation row. 2. A wide top
content row with a larger balance card and a narrower rewards card. 3. A
bottom row of three cards: Spending, Earning, and Transactions.

Maintain this hierarchy. Do not replace it with a generic sidebar-based
admin dashboard.

## 4. Top Navigation

Include: - Small circular user avatar. - Personalized greeting,
e.g. "Hello, Siburian". - Navigation tabs: Overview, Wealth, Cards,
Tools. - Search icon. - Notification icon with a small count badge.

### Styling

-   Minimal horizontal header.
-   No heavy navigation bar background.
-   Selected tab uses a small lime pill.
-   Inactive tabs use muted grey text.
-   Icons should be simple and consistent.
-   Keep header height compact.

## 5. Active Balance Card

This is the primary financial summary card.

Include: - Currency selector with USD, IDR, and MYR options. - Account
number and copy action. - "Active Balance" label. - Large balance value,
e.g. `$92,142.10`. - Small visibility/eye control. - Primary action:
Transfer Balance. - Secondary action: Request Balance. - Small overflow
menu. - Circular lime action button with a diagonal arrow.

### Behavior

-   Currency selection changes the displayed balance and currency label.
-   Copy action copies the account number.
-   Visibility action masks/unmasks the balance.
-   Transfer and request actions open their respective flows or dialogs.
-   Overflow menu exposes relevant account actions.

Use a white card with subtle borders or shadow. The balance should be
the strongest typographic element on the page.

## 6. Rewards Card

Create a bright lime-green rewards panel on the upper right.

Include: - Priority badge with plus control. - Overflow menu. - "Your
Rewards" label. - Large rewards amount, e.g. `$12,172.07`. - Small
monthly growth indicator. - Two compact lower panels: - Dolby Points /
points balance. - Voucher / voucher count. - Small visibility icons
where shown in the reference.

### Styling

-   Main surface: `#A8ED63`.
-   Dark green text for labels and controls.
-   Slightly lighter translucent sub-panels.
-   Rounded corners consistent with the other cards.
-   Keep the card bold but not visually noisy.

## 7. Spending Card

Create a compact spending summary card.

Include: - Section icon and "Spending" title. - Month selector,
e.g. April. - Circular progress / donut visualization. - Central
spending amount, e.g. `$916.10`. - Percentage change indicator. - Short
note about rent spending. - Small category breakdown: - Rent. -
Transport. - Food. - Entertainment.

### Chart rules

-   Use a thin circular track.
-   Use lime for the active portion.
-   Keep the center label readable.
-   Avoid 3D effects, thick gradients, or decorative chart labels.

## 8. Earning Card

Create an earnings breakdown card.

Include: - Section icon and "Earning" title. - Small target or reference
amount in the top-right. - Large total earning amount,
e.g. `$7,110.12`. - Month-over-month percentage change. - Horizontal
category breakdown: - Investment. - Salary. - Freelance. - Others. -
Amount aligned to the right of each category. - Progress bars showing
each category's relative contribution. - A compact percentage marker on
the leading category, as shown in the reference.

Keep bars thin and neutral, with a restrained green highlight.

## 9. Transactions Card

Create a recent transactions list.

Include: - Section icon and "Transactions" title. - Overflow menu. - A
pending transaction confirmation row with approve and dismiss
controls. - Transaction rows with: - Merchant/service icon. - Merchant
or transaction title. - Short date/time or category subtitle. - Amount
aligned right. - Positive amounts in green. - Negative amounts in muted
red.

Example transaction types: - Subscription payment awaiting
confirmation. - Salary payment. - Online purchase. - Wallet or payment
refund.

Use subtle separators and compact row heights. Avoid heavy table
borders.

## 10. Component Styling

### Cards

-   White backgrounds for standard cards.
-   Border radius around 18--22px.
-   Very subtle shadow or thin neutral border.
-   Consistent padding.
-   Avoid excessive nested cards.

### Buttons

-   Primary action: deep green fill with white text.
-   Secondary action: white fill with thin grey-green border.
-   Icon-only action: circular or softly rounded surface.
-   Lime circular action button for the prominent arrow action.

### Badges

-   Small pill shapes.
-   Muted backgrounds.
-   Short labels.
-   Use green for positive states and red only for negative states.

### Icons

Use a consistent outline icon family such as Lucide. Do not use emoji,
random icon styles, or decorative 3D artwork.

## 11. Typography

Use a clean sans-serif family such as Inter.

-   Greeting: 18--22px, medium.
-   Card headings: 14--16px, medium.
-   Main balance: 38--44px, regular/medium.
-   Rewards and earnings values: 26--32px.
-   Labels and metadata: 10--12px.
-   Transaction titles: 12--14px.

Use black/dark charcoal for important figures and muted grey for
secondary labels. Avoid excessive bold weights.

## 12. Interaction Requirements

All visible controls should work.

Implement: - Overview / Wealth / Cards / Tools tab navigation. - Search
interaction. - Notification popover. - Currency switching. - Balance
visibility toggle. - Copy account number. - Transfer and request balance
dialogs. - Rewards priority action. - Rewards and points visibility
controls. - Spending period selector. - Transaction approve / dismiss
actions. - Transaction detail view. - Overflow menus.

Provide clear hover, focus, disabled, loading, success, and error
states.

Do not leave controls as decorative mock buttons.

## 13. Responsive Behavior

Desktop: - Preserve the two-row card composition. - Keep balance and
rewards side by side. - Keep spending, earning, and transactions in a
three-column row.

Tablet: - Allow the top cards to stack or use a 60/40 grid. - Reflow the
lower cards into two columns. - Keep transaction details readable.

Mobile: - Stack all cards vertically. - Keep the greeting and navigation
compact. - Use a horizontally scrollable tab row if necessary. - Ensure
buttons are touch-friendly. - Prevent horizontal page overflow.

## 14. Technical Recommendations

Suggested stack: - React - TypeScript - Tailwind CSS - Lucide React -
Recharts (only if needed for chart elements) - React Router - Backend
API appropriate to the project

Suggested component structure:

``` text
src/
├── components/
│   ├── DashboardHeader.tsx
│   ├── BalanceCard.tsx
│   ├── CurrencySelector.tsx
│   ├── RewardsCard.tsx
│   ├── SpendingCard.tsx
│   ├── SpendingDonut.tsx
│   ├── EarningCard.tsx
│   ├── EarningsBreakdown.tsx
│   ├── TransactionsCard.tsx
│   └── TransactionRow.tsx
├── pages/
│   └── Overview.tsx
├── services/
├── hooks/
├── types/
└── App.tsx
```

Keep components reusable, typed, and separated from API/business logic.
Use realistic sample data only for prototypes; connect financial values
to verified backend data in production.

## 15. Anti-Patterns to Avoid

Do not: - Add a dark left sidebar. - Turn the layout into a generic ERP
admin template. - Use purple or blue as dominant accents. - Add large
decorative charts. - Use excessive gradients or glassmorphism. - Add
glowing borders or neon effects. - Use oversized headings. - Fill empty
space with decorative shapes. - Add random icons or emoji. - Make every
card identical. - Invent financial data in a live product.

Do: - Preserve the clean two-row composition. - Keep the balance card
visually dominant. - Make the lime rewards panel the primary accent. -
Use subtle neutral surfaces. - Keep charts small and purposeful. -
Maintain precise alignment and whitespace.

## 16. Final Quality Checklist

-   [ ] Main canvas has a soft grey outer background.
-   [ ] Dashboard frame is centered with rounded corners.
-   [ ] Header has avatar, greeting, tabs, search, and notifications.
-   [ ] Balance card is the largest top-left element.
-   [ ] Currency selector and account number are present.
-   [ ] Transfer and request actions are visible.
-   [ ] Rewards card uses the vivid lime accent.
-   [ ] Spending card has a circular progress chart.
-   [ ] Earning card has horizontal category bars.
-   [ ] Transactions card has compact merchant rows.
-   [ ] Positive and negative amounts use distinct restrained colors.
-   [ ] All controls have meaningful interactions.
-   [ ] Responsive layouts are tested.
-   [ ] No generic AI dashboard decorations are present.

## 17. Final Design Standard

Treat the supplied screenshot as the primary visual reference. Match its
layout, proportions, spacing, typography, card hierarchy, and color
balance as closely as possible.

The result should feel like a premium digital banking / personal wealth
product: calm, confident, minimal, and highly usable.

**Do not reinterpret this as an enterprise ERP dashboard. Preserve the
personal finance dashboard concept and its distinctive lime-green
rewards treatment.**
