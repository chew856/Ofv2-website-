# VoltrisAI — Landing page spec

Captured from the 5 reference screenshots (in scroll order). This is the source of
truth for rebuilding `site/index.html`.

---

## 0. Global / chrome

- **Wordmark:** `VoltrisAI` — serif, *italic*, near-black.
- **Sticky top nav.** No visible border on the hero (screenshot 1); a hairline
  bottom border appears once scrolled (screenshots 2–5). Implement border-on-scroll.
- **Nav layout (left → right):**
  - Left: `VoltrisAI` wordmark
  - Center: `Product` · `Pricing` · `Security` · `Customers`
  - Right: `Talk to us`, `Sign in`, then a black pill button `Get Started →`
- Max content width ~1180px, generous side padding. White background throughout.

---

## 1. Hero (screenshot 1)

Two columns: text left, preview card right.

**Left:**
- Eyebrow (uppercase, tracked, gray): `FINANCIAL OS FOR CREATOR AGENCIES`
- H1 (large serif, regular weight): `The money side of your agency, finally under control.`
- Paragraph: `Per-person payouts, every revenue stream, and real profit — calculated automatically and paid in one click. The part that usually lives in a spreadsheet nobody trusts.`
- Buttons: `Get Started →` (black) · `See how it works` (outline)
- Fine print (gray): `No credit card to explore · Cancel anytime`

**Right — preview card** ("Your team"), with 3 window dots + title `Your team`.
Rows = avatar initials + name + role badge:
| Initials | Name  | Badge            | Badge style |
|----------|-------|------------------|-------------|
| AM       | Amir  | `Manager · Full` | black/solid |
| KO       | Koa   | `Chatter · Inbox`| gray        |
| RI       | Rin   | `Model · Earnings`| gray       |
| TS       | Tess  | `VA · Limited`   | gray        |

- **Carousel: 4 dots** under the card, last (4th) active. Card rotates through 4
  preview states (only "Your team" was captured; invent 3 more on-brand:
  payouts run, revenue streams, real profit/margin).

---

## 2. Comparison — "WHY VOLTRISAI" (screenshot 2)

- Eyebrow (centered): `WHY VOLTRISAI`
- H2 (centered serif): `The same payout run, both ways.`
- Sub (centered gray): `One's still fighting a formula. The other already paid everyone.`

Two cards side by side:

**Left card — "The spreadsheet"** with a red `Error` pill (top-right).
- Formula bar: cell ref `B9` | formula `=SUM(B2:B8)` (with text cursor).
- Spreadsheet grid, columns `A | B | C`, row numbers down the left:
  | # | A     | B      | C    |
  |---|-------|--------|------|
  | 2 | Mara  | 2140   | 25%  |
  | 3 | Jonah | 6820   | 70%  |
  | 4 | Tess  | 1500   | flat |
  | 5 | Deno  | 2990   | 25%  |
  | 9 | Total | `#REF!`|      |
- The `#REF!` cell is highlighted with a red error box; row 9 cell is selected.

**Right card — "VoltrisAI"** with a green `All paid ✓` pill (top-right).
- Rows: avatar initials + name + amount + green `✓ Paid` pill:
  | Initials | Name  | Amount  |
  |----------|-------|---------|
  | MA       | Mara  | $2,140  |
  | JL       | Jonah | $6,820  |
  | TS       | Tess  | $1,500  |
  | DK       | Deno  | $2,990  |
- Thick black divider, then `Total paid` ........ `$13,450` (amount in serif, bold).

- Below both cards (centered, muted): `TRUSTED BY AGENCIES MANAGING 2,000+ CREATORS`

---

## 3. Logo strip (screenshot 3, top)

Centered label `TRUSTED BY AGENCIES MANAGING 2,000+ CREATORS` then a row of
muted wordmarks:
`NORTHBOUND` · `Vextra` · `LUXE MGMT` · `Atelier 9` · `Prime Pro`

---

## 4. "THE PLATFORM" — interactive explorer (REDESIGNED)

> The original 6-row accordion was replaced with a two-pane **platform explorer**.
> Eyebrow `THE PLATFORM`; H2 `Every part of the money, in one place.`; sub references
> a model's withdrawal / a chatter's commission / what you still owe this Friday.

- **Left:** 6 numbered serif tabs. Active tab = black + reveals its description + a
  black left accent bar + a thin auto-advance progress bar. Auto-advances ~5.2s;
  click or hover a tab to switch; pauses while the cursor is in the section.
- **Right:** a sticky framed **abstract preview** that swaps per tab. These are
  *illustrative marketing mockups only* — deliberately NOT the real app UI (owner
  asked explicitly not to expose real screens / mechanics). Invented sample data.
- Ends with a **bridge** row → "Set it up in an afternoon…" + Get started (→ #final).

The 6 tabs (real product areas, derived from the actual dashboard):
| # | Tab | What it conveys (abstracted) |
|---|-----|------------------------------|
| 01 | Dashboard | 4 metric tiles: gross revenue, net profit, total payouts, still-owed (dark tile) |
| 02 | Departments | "OF Premium · Models", "Reddit · Marketing", + new-department row |
| 03 | Payouts & splits | roster w/ split (Model % / Chatter comm / VA flat), amounts, Paid·Mark-paid, total owed |
| 04 | Tracking | link rows w/ monochrome spark bars + 7-day % growth, "imported from your export · CSV" |
| 05 | Expenses | due items w/ MONTHLY tag, Log it / Skip, month total |
| 06 | Employees | role-count chips (3 Models / 2 Chatters / 1 VA) + sample roster rows |

### Real product structure (reference — from the owner's actual dashboard, NOT to copy into UI)
Traccr = financial OS for OF/creator agencies. App areas: **Dashboard** (agency rollup:
gross revenue, total payouts, net profit, currently owed, income by department, expenses),
**Departments** (each its own P&L — e.g. *OF Premium*=Models dept w/ sales+withdrawals,
*Reddit*=Marketing dept w/ accounts+income), **Tracking** (CSV import of tracking links,
daily growth per link), **Expenses** (recurring/one-off, categories, methods, due reminders),
**Employees** (roster, roles, pay), **Settings**. Pay models: Models = % share of
withdrawals; Chatters = % commission on sales; VAs = flat rate (e.g. $750/2wk); plus flat-paid.

---

## 5. Final CTA (screenshot 5)

- H2 (large, centered serif): `Take control of the money side.`
- Sub (centered gray): `Set up your agency in minutes and pay your first team in one click.`
- Buttons (centered): `Get Started →` (black) · `Book a demo` (outline)

---

## 6. Footer (screenshot 5)

Left: `VoltrisAI` (serif italic) + `The financial control center for creator agencies.`

Four link columns:
- **PRODUCT:** Features · Integrations · Pricing · Security
- **COMPANY:** Customers · Book a demo · About · Careers
- **RESOURCES:** FAQ · Help center · Support
- **LEGAL:** Privacy · Terms · Security

Bottom bar: `© 2026 VoltrisAI`  (left) ........ `For agency owners` (right)

---

## Interactivity checklist
- [ ] Sticky nav, hairline border appears on scroll
- [ ] Hero preview card carousel (4 states) + clickable dots + auto-rotate
- [ ] Explore rows highlight on hover (move the active fill + black icon square)
- [ ] Smooth-scroll for in-page nav anchors
- [ ] Button + link hover states
