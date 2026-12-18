# NEXA December Advantage 2026 — Rukmani Motors

Standalone GitHub Pages campaign calculator for NEXA Rukmani Motors, Bhawarkuan, Indore.

## Customer journey
1. December campaign landing page and countdown to 31 December 2026.
2. Select one of seven NEXA models.
3. Select the exact model variant from the Rukmani Motors price master dated 23-Nov-2026.
4. Select With Exchange or Without Exchange.
5. Enable Corporate Offer only when the customer is eligible.
6. Review December vs tentative January 2027 savings and share the estimate through WhatsApp.

## Included data
The calculator contains 87 variant records across Baleno, Fronx, Grand Vitara, XL6, Jimny, Invicto and e VITARA. It uses the supplied Rukmani Motors Indore price list (23-Nov-2026) and consolidated December offer sheet.

## Calculation
Estimated December advantage is calculated as:

(December applicable offers − January tentative applicable offers)
+ expected vehicle price increase
+ expected registration increase
+ expected old-vehicle value reduction (only when exchange is selected).

Exchange benefits are excluded when the customer selects Without Exchange. Corporate benefits are included only when the eligibility toggle is enabled.

## Offer-validity warning
The supplied consolidated offer sheet labels the consumer-offer figures as **1–10 December 2026**. The website displays an explicit warning to confirm any extension before quoting those consumer benefits for bookings after 10 December. January 2027 prices and adjustments are indicative, not confirmed future prices. Exchange valuation, eligibility, stock and final on-road pricing remain subject to dealership confirmation.

## Deployment
This repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`. In repository Settings → Pages, set the source to **GitHub Actions** once. After that, every commit to `main` will deploy automatically.

## Branding
The NEXA/Rukmani logo and showroom photograph supplied in this conversation are embedded in the self-contained campaign page.
