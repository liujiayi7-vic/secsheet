# SecSheet — SEC EDGAR 10-K / 10-Q to Excel (.xlsx) Chrome Extension

> **Export SEC EDGAR financial statements into clean, formula-ready multi-sheet Excel (`.xlsx`) workbooks with automatic math reconciliation — 100% locally in your browser.**

- **Official Website:** [https://secsheet.liujiayi.org/](https://secsheet.liujiayi.org/)
- **Chrome Web Store:** [Install SecSheet on Chrome](https://chromewebstore.google.com/detail/jbmgjamjdfbnjipkoebmbbbaoeihiegi)
- **Privacy Policy:** [https://liujiayi7-vic.github.io/secsheet-privacy/](https://liujiayi7-vic.github.io/secsheet-privacy/)

---

## Why SecSheet?

Copy-pasting financial statements from `sec.gov` into Excel almost always breaks column alignment (`$` and `%` split into separate columns), pastes accounting negatives like `(1,234)` as text strings that break `=SUM()`, and fails on modern Inline XBRL (`/ix?doc=`) pages.

**SecSheet** solves this directly inside Chrome (~50 KB, zero external dependencies):

- **Direct `FilingSummary.xml` Support:** Reads SEC EDGAR's standardized report index on both Inline XBRL (`/ix?doc=`) and classic HTML filings so you can select Income Statement, Balance Sheet, Cash Flows, and Footnotes in one click (with a DOM fallback for 8-Ks and S-1s).
- **Formula-Ready `.xlsx` Workbooks:** Merges split `$` / `%` / `(` / `)` cells, converts `(1,234)` into true Excel numeric `-1234`, freezes header rows, auto-sizes columns, and applies accounting formatting & double-underlined `Total` rows.
- **Automatic Math Reconciliation:** Cross-checks reported `Total` rows against component line items and writes a `Summary & Audit` cover sheet flagging discrepancies.
- **Instant Local Quick Ratios:** Computes YoY Revenue Growth, Gross / Operating / Net Margins, Free Cash Flow, and Liabilities/Assets right in the popup.
- **One-Click Google Sheets & CSV Export:** Copy clean TSV directly to Google Sheets or download UTF-8 CSV.
- **Optional BYOK AI Brief:** Disabled by default. Optionally plug in your own OpenAI, Google Gemini, DeepSeek, or OpenRouter API key to run a forensic MD&A red-flag scan locally from your browser.

---

## Privacy & Pricing

- **100% Local Processing:** All SEC filing parsing, math reconciliation, ratio calculation, and `.xlsx` generation run locally inside Chrome. No browsing history or filing data is collected.
- **Free Tier:** 3 exports/day + unlimited quick ratios & math checks (no account required).
- **Optional Pro:** Unlimited exports & bulk multi-statement downloads via [secsheet.liujiayi.org](https://secsheet.liujiayi.org/).

---

## Companion Extension: SnapSheet (Free, Any Website)

Need to export tables from Wikipedia, financial dashboards, or modern React ARIA grids (`role="table"` / `role="grid"`) outside of `sec.gov`?

Try **[SnapSheet — Webpage Table to Excel (.xlsx) & CSV](https://chromewebstore.google.com/detail/ibaaechofnkedpeknijmegbhkcmcfafn)**: 100% free, ~30 KB, zero `<all_urls>` host permissions (`activeTab` only).
