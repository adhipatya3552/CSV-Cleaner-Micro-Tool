# CSV Encoding Fixer - Implementation Plan

CSV Encoding Fixer is a sleek, Vercel-inspired client-side multi-page application (MPA) built using Astro and Tailwind CSS v4. It resolves encoding, delimiter, date formatting, decimal formatting, and whitespace issues entirely inside the user's browser, ensuring absolute data privacy.

## User Review Required

> [!IMPORTANT]
> - **Default-Dark Theme**: The design will follow Vercel's console style with a dark theme as the default. A theme toggle will be provided in the header to switch to light mode, which matches Vercel's white/light-gray layout.
> - **MPA Architecture**: We will build secondary landing pages for SEO (e.g., target phrases like "Fix CSV Encoding", "Change CSV Separator", "Standardize CSV Dates", etc.) while hosting the main interactive tool on the homepage `/`. All pages share a consistent Vercel-like design layout.
> - **Client-side only processing**: There is no backend logic. We will import PapaParse and SheetJS via CDN on the tool page to handle massive files smoothly in-browser.

## Open Questions

None at this stage. The requirements are fully detailed.

---

## Proposed Changes

We will organize the code into the following files:

### CSS and Theme System

#### [MODIFY] [global.css](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/styles/global.css)
- Configure Tailwind CSS v4 to use custom CSS variables.
- Add CSS variables for Vercel's color token system (canvas, canvas-soft, hairline, ink, body, mute, success, warning, etc.) with both light and dark mode mappings.
- Load custom fonts (Inter/Geist and JetBrains Mono) from Google Fonts for styling headlines, body copy, and code labels.

### Layouts

#### [MODIFY] [Layout.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/layouts/Layout.astro)
- Add common SEO headers (meta keywords, description, Open Graph tags, canonical URLs, Twitter cards).
- Support dynamic page titles and descriptions.
- Embed a fast `<script>` in the `<head>` to detect the user's theme preference and prevent flash-of-unstyled-light-mode.
- Provide a clean, sticky header with a Dark Mode toggle and site branding (`fixcsvencoding.com`).
- Include a responsive footer with 4-column links for SEO optimization.

### Core Components

#### [NEW] [StepIndicator.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/components/StepIndicator.astro)
- A clean, step-by-step progress indicator at the top of the utility showing: **Step 1: Upload** → **Step 2: Fix** → **Step 3: Download**.

#### [NEW] [ToolContainer.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/components/ToolContainer.astro)
- The main interactive container wrapping the client-side JavaScript, file inputs, issue switches, live preview, and download button.
- Loads PapaParse and SheetJS asynchronously or via simple `<script>` tags in the page to perform parsing.
- Implements:
  - Drag-and-drop / file-click file reader.
  - Issue Auto-detection (Encoding, Delimiter, Decimal, Date, Thousands, Spaces).
  - Live Preview (first 8 rows, instant updates as switches toggle).
  - Processing (runs raw file clean-up logic to output standard UTF-8, comma-delimited, standardized date/number CSV).
  - Download triggers.

### Pages (MPA Structure for SEO)

#### [MODIFY] [index.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/index.astro)
- The primary homepage, containing:
  - Hero header with Vercel's mesh gradient and sentence-case title.
  - Interactive Tool Container.
  - FAQ section and feature cards explaining how the CSV cleaner works without server upload.
  - Links to specific feature-landing pages for better search crawlability.

#### [NEW] [encoding.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/encoding.astro)
- SEO Landing Page: Focuses on "Fix CSV encoding online" and "Convert CSV to UTF-8". Links back to the homepage tool.

#### [NEW] [delimiter.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/delimiter.astro)
- SEO Landing Page: Focuses on "Normalize CSV delimiter" (semicolon to comma, tab/pipe to comma). Links back to the homepage tool.

#### [NEW] [dates.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/dates.astro)
- SEO Landing Page: Focuses on "Standardize CSV Date Formats". Links back to the homepage tool.

#### [NEW] [numbers.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/numbers.astro)
- SEO Landing Page: Focuses on "Fix CSV decimal separators and thousands separators". Links back to the homepage tool.

#### [NEW] [privacy.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/privacy.astro)
- Detail page on client-side security and data privacy ("Your data never leaves your browser").

---

## Verification Plan

### Automated/Manual Tests
- **File Upload Testing**:
  - Test uploading standard UTF-8 CSVs (should detect no major encoding issues).
  - Test uploading Windows-1252/Latin-1 files with special characters (e.g. `ä`, `ö`, `ü`, `€`, `é`, `ñ`) and toggle encoding conversion.
  - Test uploading semicolon-separated and tab-separated CSVs.
  - Test Excel files `.xlsx` (SheetJS parsing verification).
- **Issue Toggles Verification**:
  - Delimiter correction (check that output uses `,`).
  - Decimal correction (comma `12,34` converted to dot `12.34`).
  - Dates correction (`MM/DD/YYYY` or `DD-MM-YYYY` normalized to `YYYY-MM-DD`).
  - Thousands separator removal (`1.234,56` to `1234.56`).
  - Whitespace removal in numbers (` 123.45 ` to `123.45`).
- **Responsive Layout & Themes**:
  - Verify layout looks stunning and Vercel-like on mobile, tablet, and desktop viewports.
  - Verify that switching themes adjusts color palettes instantly without visual bugs.
