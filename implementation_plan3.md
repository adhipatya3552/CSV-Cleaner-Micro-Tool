# CSV Cleaner - On-Page SEO Optimization Plan

This plan outlines the systematic implementation of On-Page SEO optimizations for the CSV Cleaner AstroJS project to target the main keyword: `fix csv encoding online` and several key supporting long-tail keywords.

## User Review Required

> [!IMPORTANT]
> - **Default Metadata**: The default `<title>` in `Layout.astro` will be set to: `"Fix CSV Encoding Online — Free Tool | fixcsvencoding.com"`.
> - **Metadata Character Limits**: Every page will receive a unique meta description strictly under 160 characters containing the main keyword naturally.
> - **SEO Copy Section**: A new 700+ word detailed, engaging copy block will be injected into `index.astro` discussing regional file differences, parsing issues, and secure client-side fixing.
> - **FAQ Structured Data**: JSON-LD FAQPage schema script will be added to the homepage to render the 10 requested questions for rich search result snippets.

## Open Questions

None. The list of tasks and target pages is fully specified.

---

## Proposed Changes

### Layout Component

#### [MODIFY] [Layout.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/layouts/Layout.astro)
* Update default props for metadata:
  * Default `title` = `"Fix CSV Encoding Online — Free Tool | fixcsvencoding.com"`
  * Default `description` = `"Fix CSV encoding online for free. Clean messy vendor CSV files, normalize delimiters, fix European decimal separators, and standardise date formats locally."`
* Ensure canonical `<link rel="canonical" href={canonicalUrl} />` exists.
* Verify existing Open Graph and Twitter Card tags use layout values dynamically.

---

### Homepage

#### [MODIFY] [index.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/index.astro)
* Pass page-specific metadata props to `<Layout>`:
  * `title`: `"Fix CSV Encoding Online — Free Tool | fixcsvencoding.com"`
  * `description`: `"Fix CSV encoding online for free. Clean messy vendor CSV files, normalize delimiters, fix European decimal separators, and standardise date formats locally."`
  * `canonicalUrl`: `"https://fixcsvencoding.com"`
* Insert a new **700+ word SEO Content Section** below `<ToolContainer />` and above the FAQ section. The section will cover:
  * *Why Vendor CSV Files Are Messy*
  * *Decoding Encodings (UTF-8, Latin-1, Windows-1252)*
  * *The Delimiter Dilemma (Semicolons vs. Commas)*
  * *Standardizing Inconsistent Date Formats*
  * *Normalizing European Numbers and Decimals*
  * *Why Browser-Based local cleaning is the safest option*
* Add the **JSON-LD FAQ Schema** (`application/ld+json` with `@type: FAQPage`) at the bottom of the file containing the 10 questions and their detailed answers.

---

### Feature Pages

#### [MODIFY] [encoding.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/encoding.astro)
* Update metadata props:
  * `title`: `"Check CSV Encoding Online & Convert to UTF-8 | fixcsvencoding.com"`
  * `description`: `"Check CSV encoding online and convert to UTF-8. Easily fix CSV encoding online to repair garbled text, special characters, and corrupted accents for free."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/features/encoding"`

#### [MODIFY] [delimiter.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/delimiter.astro)
* Update metadata props:
  * `title`: `"CSV Separator Fixer | Semicolon to Comma Converter Online"`
  * `description`: `"Use our CSV separator fixer to convert semicolons, tabs, and pipes to commas. Easily fix CSV encoding online and normalize separator layouts in browser."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/features/delimiter"`

#### [MODIFY] [dates.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/dates.astro)
* Update metadata props:
  * `title`: `"Standardize CSV Date Formats | DD/MM/YYYY to YYYY-MM-DD Online"`
  * `description`: `"Standardize CSV date format in columns to ISO YYYY-MM-DD. Fix CSV encoding online and normalize irregular date layouts locally in your browser for free."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/features/dates"`

#### [MODIFY] [numbers.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/features/numbers.astro)
* Update metadata props:
  * `title`: `"Fix CSV Decimal Separator & Thousands Separator Online"`
  * `description`: `"Fix CSV decimal separator issues and strip thousands separators. Easily fix CSV encoding online and normalize European decimal formats in your browser."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/features/numbers"`

---

### Static Pages

#### [MODIFY] [about.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/about.astro)
* Update metadata props:
  * `title`: `"About CSV Encoding Fixer | Safe & Private CSV Tools"`
  * `description`: `"Learn about our secure tools to fix CSV encoding online. Parse, convert, and clean vendor files without server uploads to keep your private data safe."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/about"`

#### [MODIFY] [privacy.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/privacy.astro)
* Update metadata props:
  * `title`: `"Privacy Policy | CSV Encoding Fixer"`
  * `description`: `"Our privacy policy ensures your data is safe. Fix CSV encoding online with 100% browser-based processing, zero server uploads, and absolute confidentiality."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/privacy"`

#### [MODIFY] [terms-and-conditions.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/terms-and-conditions.astro)
* Update metadata props:
  * `title`: `"Terms and Conditions | CSV Encoding Fixer"`
  * `description`: `"Terms of service for our web utility. Fix CSV encoding online under secure browser-based terms. Free, client-side, and privacy-first formatting tools."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/terms-and-conditions"`

#### [MODIFY] [contact.astro](file:///d:/Builds/personal/csv-cleaner-micro-tool/src/pages/contact.astro)
* Update metadata props:
  * `title`: `"Contact Us | CSV Encoding Fixer"`
  * `description`: `"Get in touch with us for questions or support about our tool to fix CSV encoding online. We value your feedback on our client-side CSV cleaners."`
  * `canonicalUrl`: `"https://fixcsvencoding.com/contact"`

---

### Sitemap Verification

#### [VERIFY] [sitemap.xml](file:///d:/Builds/personal/csv-cleaner-micro-tool/public/sitemap.xml)
* Confirm all `<loc>` urls are configured with `https://fixcsvencoding.com/` as the base domain (already confirmed as correct).

---

## Verification Plan

### Automated/Manual Tests
* Run `npm run build` to ensure all pages compile successfully.
* Verify `<title>`, `<meta name="description">`, `<link rel="canonical">`, and OG/Twitter tags are rendered correctly in generated html.
* Verify that the JSON-LD schema structure parses cleanly and matches the Google Search Console validation requirements.
