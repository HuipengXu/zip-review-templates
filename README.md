# Local SEO report templates for Google Maps

A free worked example for a monthly plumbing client report. The question is simple. When Maps visibility slips in a busy service ZIP, did completed jobs move in the same direction?

[Open the free ZIP Review tool](https://zip-review.pages.dev/?utm_source=github&utm_content=templates) · [Read the comparison method](https://zip-review.pages.dev/compare-maps-scans) · [Preview the client report](https://zip-review.pages.dev/sample-report.pdf)

[![Fictional plumbing client report showing Maps coverage and closed jobs in five service ZIPs](sample-report.jpg)](https://zip-review.pages.dev/?utm_source=github&utm_content=readme_preview)

[Download the free offline kit](https://github.com/HuipengXu/zip-review-templates/releases/download/v1.0.0/ZIP-Review-Free-Kit-v1.0.zip) · [Which export is hardest to get? Join the discussion](https://github.com/HuipengXu/zip-review-templates/discussions/1)

## Try it with a spreadsheet

All the data below is fictional. Keep ZIPs as five-character text. Use the same business, query, point coordinates and comparable scan times.

| File | What goes in it |
| --- | --- |
| [zip-summary.csv](zip-summary.csv) | One row per service ZIP. Matched points, top-three counts for two periods, closed jobs in each period and current revenue in USD. |
| [matched-points.csv](matched-points.csv) | One row per fixed point, a unique ID, a ZIP and the two positions. Missing ranks exclude the pair. |
| [closed-jobs.csv](closed-jobs.csv) | One row per closed job, with service ZIP, closed date and job value. Remove duplicates and personal information first. |

In the summary sheet, the share of matched points ranking in the top three is the sum of top-three counts divided by all matched points. For the five sample ZIPs, use these formulas.

| Calculation | Formula | Result |
| --- | --- | --- |
| Previous coverage | `=SUM(C2:C6)/SUM(B2:B6)` | 51.1% |
| Current coverage | `=SUM(D2:D6)/SUM(B2:B6)` | 62.2% |
| Change for the first ZIP, percentage points | `=100*(D2-C2)/B2` | −33.3 |
| Change in closed jobs for that ZIP | `=F2-E2` | +2 |

In ZIP 78704, jobs increased even though top-three coverage dropped. A repeat scan gives you a better basis for a client conversation. Jobs include all channels. This comparison cannot attribute sales to Google Maps.

## Reproduce the report in your browser

1. Choose **Import CSV** and **Fill sample data**. Use either the ZIP totals or Points + jobs tab.
2. Compare October 5 – November 1 with November 2 – 29, 2026. Both periods have 28 days.
3. Choose **Build report**, inspect 78704 and export a PDF. Your files are processed on your device.

## Feedback

[Share a workflow problem](https://github.com/HuipengXu/zip-review-templates/issues/new/choose). Issues are public. Please use invented numbers and leave out customer details, contact information and real exports.
