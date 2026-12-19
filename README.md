# WFH Survival — E-Commerce Academic Project

Academic e-commerce project built around **PrestaShop** and deployed on a temporary Microsoft Azure Virtual Machine using Docker containers.

## What the Project Is
**WFH Survival** is a concept online store focused on work-from-home equipment and desk setups. The goal of the assignment was to set up a working storefront, configure commercial and UX features, test real user flows, and document the deliverable for presentation.

## Key Features & Setup
- **Bilingual Storefront (EL/EN):** Product catalog organized into categories, variants, pricing, and promotional coupons.
- **WFH Setup Finder Quiz:** Interactive guided product-selection flow to help visitors narrow down their setup.
- **Catalog & Operations:** Checkout/shipping/payment configuration, back-office role/access testing, and catalog export support.
- **Hosting Stack (As Deployed):** PrestaShop application container backed by a database container (MariaDB) and a reverse proxy (Caddy) for HTTPS access on Azure.

## QA, Limitations & Learnings
- Performed end-to-end functional checks across storefront navigation, variants, coupons, and quiz flows.
- Documented real platform quirks, edge cases, and workarounds discovered during testing rather than hiding them.
- Handled practical constraints around access/roles, presentation readiness, and temporary cloud credits.

## Repository Contents
- `compose.yaml` — Sanitized container setup (credentials and personal details removed).
- `Caddyfile` — Reverse proxy routing configuration used for the temporary domain.
- `docs/screenshots/` — 7 screenshots capturing the storefront, product/variant views, quiz, flows, and deliverable state.

## Status & Notes
- The live Azure deployment (`wfh-survival.austriaeast.cloudapp.azure.com`) was temporary for academic evaluation and credit management and is scheduled for decommissioning.
- Sensitive credentials, database dumps, and personal identifiers are intentionally excluded.
