# design10 — Velvana screen designs (identity v2.0), clickable HTML demos

MVP v4 screen designs in the **client's Velvana brand guide v2.0** (`docs/design/design8`), reflecting
the **locked scope** after the 32 client answers (`new_Docs/3`): the 5 packages + 45 services, the
visit/shop place choice, the single per-service dropdown (Q6b), and the quote price-approval flow (Q10b).

## Files (open in a browser)
- `index.html` — landing that links the three demos.
- `customer-app.html` — customer app: onboarding, login/OTP (6 digits), home (packages), sector,
  service detail (place choice + dropdown), request form, confirm, tracking (with quote-approval step),
  invoice/pay, rating, orders (tabs), notifications, profile.
- `provider-app.html` — provider app: login/OTP, registration + documents, pending review, dashboard
  (availability toggle, today's jobs), new offer (countdown, accept/reject), job detail (on the way,
  submit quote), complete (value + photos + cash), earnings, ratings, account.
- `website.html` — public website: hero, packages, how it works, why Velvana, companies + provider CTAs, footer.
- `brand/` — the client's approved logo/symbol SVGs (from design8).

## Notes
- Identity: navy `#0F2C5E`, royal blue `#1E4FA3`, gold `#D9B566`, maroon `#852132`; Cairo (+ Montserrat on web);
  logo used as the client's SVG (never retyped in a font).
- Packages shown in the order after Q4 (المناسبات والفعاليات in place of الشركات, and الشركات moved).
- These are review mock-ups (static clickable), not the final build. After Ahmed's approval they become
  the reference for the Flutter screens and the website build.
