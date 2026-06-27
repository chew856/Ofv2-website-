# OFV2 — VoltrisAI

The financial OS / control center for creator agencies. This folder holds the
recovered design info, the written spec, and the rebuilt interactive landing page.

## Folder structure

| Folder         | Contents                                                        |
|----------------|-----------------------------------------------------------------|
| `docs/`        | Full written spec of every page section + recovery notes        |
| `site/`        | The rebuilt interactive site (`index.html`)                     |
| `screenshots/` | Drop the 5 original reference screenshots here (1–5, in order)   |
| `assets/`      | Any logos / images / fonts used by the site                     |

## Status (2026-06-23)

- [x] Recovered context + saved everything to disk so nothing is lost
- [x] Wrote full landing-page spec from the 5 screenshots → `docs/landing-page-spec.md`
- [x] Built `site/index.html` — single self-contained interactive page
- [x] Hero reworked → calm "Your team" card (roles + platforms, Live pulse, drift, activity ticker)
- [x] Explore section: REVERTED to original accordion (owner wanted home page unchanged);
      each of the 6 rows now LINKS to its own page
- [x] Added sub-pages: product / integrations / security / pricing / customers / contact .html
      + shared `site/page.css` (matches home aesthetic)
- [x] Sub-pages rebuilt: each a UNIQUE editorial layout (not boxy/samey), compact mastheads
      (no giant headers), and a connected endcap on every page = Book-a-demo / View-pricing
      + a big "→ Next section" link. Flow: Product→Integrations→Security→Pricing→Customers→Talk-to-us→(loop)
- [ ] Owner review of the 6 sub-pages; refine copy/content per direction
- [x] Built `get-started.html` — premium 5-step onboarding (dark rail + step tracker):
      1 Account · 2 Plan · 3 Overview · 4 Payment · 5 Download (macOS / Windows / web)
- [x] Interconnected funnel: pricing tiers link `get-started.html?plan=starter|studio|agency`;
      onboarding reads the param, pre-selects that plan (+ "carried over" chip) and carries the
      price through Overview → Payment. All home/sub-page "Get Started" CTAs → get-started.html.
      Deep-link/resume supported via `#s=N`.

## Brand quick reference

- **Name:** Traccr  (renamed from "VoltrisAI"; wordmark is upright serif, NOT italic)
- **Tagline:** "The financial control center for creator agencies."
- **Positioning eyebrow:** FINANCIAL OS FOR CREATOR AGENCIES
- **Domain context:** models & chatters across OnlyFans, Fansly, Fanvue, Reddit, MYM
- **Hero visual:** calm "Your team" card — roster with role (Model/Chatter/Manager) + platforms,
  a "Live" pulse, a drifting row highlight, avatar presence dots, and a live activity ticker
- **Contact:** info@voltrisai.com
- **Type:** Single-page interactive marketing site (HTML/CSS/JS)
- **Fonts:** Headlines + wordmark = serif (Georgia / Tailwind default `font-serif`,
  regular weight, high contrast, *italic* for the logo). Body/nav/UI = system sans
  (`-apple-system` / SF on macOS). No external web fonts required.
- **Palette:** near-black `#0a0a0a` on white; secondary gray `#6b7280`; muted
  `#9ca3af`; hairline borders `#e5e7eb`; light card fill `#f5f5f5`; success green
  (bg `#ecfdf3`, text `#16a34a`); error red (bg `#fef2f2`, text `#dc2626`).

See `docs/landing-page-spec.md` for the exact, section-by-section content.
