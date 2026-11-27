# otiapois

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v1.5.0`) — Browser-local Arabic & Unicode AcroForm studio: **Visual Flat-PDF Field Designer** (turn any flat PDF into a reusable AcroForm template without Acrobat), **Bulk Filled PDF Form Extractor** (1–200 filled PDFs → UTF-8 CSV / text-typed `.xlsx`), true glyph ink-bounds preflight with full harakat & BiDi preservation, leading-zero protection, multi-sheet `.xlsx` picker, interactive canvas field click-to-map, Arabic text hygiene & undo, local vector ISO 18004 QR stamps, bilingual print watermarks, A4 2-up print imposition with cut marks, bilingual cover manifests, and SHA-256 chain-of-custody receipts. Verified with 160 Vitest tests, 25,160 deterministic fuzz cases, 4x PyMuPDF pixel checks, and 122 Microsoft Edge E2E scenarios.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v1.5.0`) — Browser-local CSV repair workbench (**Shopify, QuickBooks 3/4-col, Xero, FreshBooks, Stripe, PayPal**) with exact integer-cent **Running-Balance Chain Verification**, plus an agency-grade multi-platform Price, Inventory, Promo & Migration studio (**Shopify, Shopify Markets, WooCommerce, BigCommerce**) featuring 6-direction **Cross-Platform Catalog Migration**, **Supplier Delta Comparator**, multi-sheet `.xlsx` supplier picker, multi-supplier conflict resolution, tiered cost-bracket pricing, manual FX, 50,000-row 60fps Web Worker scale, standalone "Verify Before Import" inspector, paired bit-for-bit Rollback CSVs, offline HTML sign-off reports, and SHA-256 custody digests. Verified with 666 Vitest tests, 25,220 deterministic fuzz cases, and 168 Microsoft Edge E2E scenarios.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), one-cent payment reconciliation errors, conflicting supplier prices, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is verified against real golden fixtures, tens of thousands of seeded fuzz cases, headless Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4x PyMuPDF pixel checks.
