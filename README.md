# otiapois

Building **browser-local, zero-upload utilities** for document workflows and messy spreadsheet hygiene — engineered so sensitive files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Featured Projects

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v0.1.0`) — Client-side Arabic & Unicode AcroForm batch PDF studio (CSV / Excel `.xlsx` → deterministic ink-bounds preflight, full harakat & descender preservation, leading-zero protection, live PDF canvas preview, ZIP & merged printable PDF export).
- **ImportMedic** *(M2 in progress — public release pending independent verification)* — Browser-local CSV import fixer & Shopify supplier-to-baseline scoped price diff studio with lossless untouched-column preservation and downloadable audit trails.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'`), bundled offline fonts/workers, and automated browser network assertions.
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), or unsupported XFA/encrypted/signed PDFs.
- **Real-environment verification**: Every release is verified against real golden fixtures, headless Microsoft Edge E2E, and 4x PyMuPDF pixel-level visual checks.
