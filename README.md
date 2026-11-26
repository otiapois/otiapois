# otiapois

Building **browser-local, zero-upload utilities** for document workflows and messy spreadsheet hygiene — engineered so sensitive files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Active Focus

- **ArabiForm** *(in active development)* — Client-side Arabic & Unicode AcroForm batch PDF studio (CSV / Excel `.xlsx` → deterministic ink-bounds preflight, full harakat & descender preservation, leading-zero protection, ZIP & merged printable PDF export).
- **ImportMedic** *(in active development)* — Browser-local CSV import fixer for Shopify, QuickBooks, Stripe & PayPal with lossless untouched-column preservation and downloadable audit trails.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'`), offline fonts/workers, and automated browser network assertions.
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), or unsupported XFA/encrypted PDFs.
- **Real-environment verification**: Every release is verified against real golden fixtures, headless browser E2E, and pixel-level visual checks.
