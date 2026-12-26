---
license: cc-by-4.0
language: [en]
pretty_name: "Deal Cost Index: professional fees on US transactions"
tags: [finance, mergers-and-acquisitions, ipo, private-placements, bankruptcy, virtual-data-room, sec-filings]
size_categories: [10K<n<100K]
---

# Deal Cost Index: professional fees on US transactions

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25661632.svg)](https://doi.org/10.5281/zenodo.25661632)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25661632 (all versions: https://doi.org/10.5281/zenodo.25144020).

Professional fees for financial advisors, fairness opinions, underwriters, auditors, law firms, placement agents, restructuring professionals and virtual data rooms, taken or computed from SEC and court filings, published surveys and vendor price lists. Each row for a filing, court case, survey or vendor links to its source; the placement-fee files are computed from the SEC's Form D data sets and carry no link per row. The subject is professional fees, not purchase prices, valuation multiples or financing costs.

- Website and method: https://dealcostindex.com/ · https://dealcostindex.com/methodology.html
- Data version: **2026.12.10**, dated 2026-12-25. The site keeps the same files; its list is https://dealcostindex.com/data/export/releases/2026.12.10/manifest.json
- What each version changed, corrections included: https://dealcostindex.com/methodology.html
- Licence: CC BY 4.0. The licence covers the compilation only; the source documents cited in the rows stay subject to their own terms.

## Files

| File | Rows | What it holds | Page |
| --- | ---: | --- | --- |
| [`ma_advisor_fees.csv`](data/ma_advisor_fees.csv) | 1,200 | Financial advisor fees disclosed in US merger proxies (DEFM14A) and Schedule 14D-9 statements (SC 14D9), 2023–2026. Quote is the sentence stating the fee. Contingent fee is the part payable only if the deal closes, kept only where the quote states it or states the total and the other part. | [ma-advisor-fees.html](https://dealcostindex.com/ma-advisor-fees.html) |
| [`annual_audit_fees.csv`](data/annual_audit_fees.csv) | 9,421 | Audit fees billed by each company's independent accountant, one row per company and fiscal year (2022–2025), from the fee tables or sentences in its proxy statements (DEF 14A), with that calendar year's revenue from the company's XBRL filings. Where two proxies report the same year, the later one is used, unless only the earlier one could be read. Total is given only where the four fee categories add up to the printed total. | [accounting-fees.html](https://dealcostindex.com/accounting-fees.html) |
| [`ma_transaction_expenses.csv`](data/ma_transaction_expenses.csv) | 41 | Estimated fees and expenses of US mergers as itemized in the merger proxy (DEFM14A), 2023–2026: financial advisory, legal, accounting, printing and solicitation, filing fees and other. Kept only where the items add up to the stated total, to within $5. Where the proxy combines legal and accounting fees, or financial and accounting advisory fees, in one line, they stay combined and the note says so. | [ma-advisor-fees.html](https://dealcostindex.com/ma-advisor-fees.html) |
| [`law_firm_engagements.csv`](data/law_firm_engagements.csv) | 1,439 | Every appearance of a law firm in the IPO, M&A and Chapter 11 records: the role, the company or case, the date and size, and an amount only where one is disclosed (the IPO issuer's estimated legal expenses; the partner hourly rate range in a Chapter 11 retention application). M&A filings name counsel but rarely state what counsel is paid; the legal line of the proxies that itemize their expenses is in ma_transaction_expenses.csv. | [legal-fees.html](https://dealcostindex.com/legal-fees.html) |
| [`ipo_costs.csv`](data/ipo_costs.csv) | 446 | US operating-company IPOs priced 2023–2026: underwriting spread from the final prospectus and itemized offering expenses from the last S-1/F-1 before pricing. One row per company; resale registrations, direct listings and later offerings are left out. | [ipo-costs.html](https://dealcostindex.com/ipo-costs.html) |
| [`placement_fees_by_segment.csv`](data/placement_fees_by_segment.csv) | 260 | Placement agent commissions plus finders' fees as a % of amount sold, SEC Form D 2023Q1–2026Q3. '*' means all values. raises_with_fee counts every raise that reported a fee; raises_in_fee_sample counts those whose fee is above 0% and at most 20% of the amount sold, which the percentiles use. Percentiles only where 5+ raises are in the sample. | [capital-raise-fees.html](https://dealcostindex.com/capital-raise-fees.html) |
| [`placement_agents.csv`](data/placement_agents.csv) | 191 | Firms named in Form D Item 12 (Sales Compensation) on five or more raises with a reported fee above 0% and at most 20% of the amount sold, 2023Q1–2026Q3. A raise is counted under the associated broker-dealer where the form lists one, and otherwise under the recipient; names without a company word such as LLC, Inc or Securities, mostly individuals, are left out. | [capital-raise-fees.html](https://dealcostindex.com/capital-raise-fees.html) |
| [`chapter11_retention_terms.csv`](data/chapter11_retention_terms.csv) | 96 | Retention terms of debtor professionals in US Chapter 11 cases filed 2023–2026, from court filings. | [restructuring-fees.html](https://dealcostindex.com/restructuring-fees.html) |
| [`benchmarks.csv`](data/benchmarks.csv) | 152 | Published survey, market-report and firm-price benchmarks for deal costs not disclosed in filings. | [diligence-insurance.html](https://dealcostindex.com/diligence-insurance.html) |
| [`advisor_tier_lists.csv`](data/advisor_tier_lists.csv) | 639 | Public lists used to group investment banks, law firms and audit firms into tiers. | [providers.html](https://dealcostindex.com/providers.html) |
| [`data_room_vendors.csv`](data/data_room_vendors.csv) | 23 | Virtual data room vendors: self-description, pricing-page state, pricing unit, security certifications each vendor states, ownership, founding, HQ, profile links, the use cases and customers each vendor states, and four buyer-fit facts. Most come from each vendor's own site; ownership and HQ can also come from filings, announcements or third-party profiles (use-case, customer and buyer-fit fields last read on the date in fit_checked, situations on the date in situations_checked; pricing-page state as last read successfully between 2026-10-01 and 2026-12-23). | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_plans.csv`](data/vdr_plans.csv) | 166 | Data room plans each vendor lists on its own site: price, currency, billing, billable unit, seat and storage caps, published extras and the page each comes from. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_observations.csv`](data/vdr_observations.csv) | 23 | What each data room vendor's own site states about pricing: disclosure state, pages checked, date of the last successful check, and any third-party estimate kept for quote-only vendors with its source. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_features.csv`](data/vdr_features.csv) | 360 | Data room features each vendor states on its own website or help center, from a fixed list of 21 checked for every vendor (on December 24, 2026): one row per feature a vendor states, with the vendor's own words and the page. A feature absent for a vendor means its pages checked did not state it, not that the product lacks it. | [vdr-features.html](https://dealcostindex.com/vdr-features.html) |
| [`vdr_scenarios.csv`](data/vdr_scenarios.csv) | 1,288 | Fixed data room budget examples and use-case rooms computed with the site's pricing rules (data version 2026.12.10): inputs, plan chosen, billed months, units, totals, conversion rate, limits not checked and source. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`ma_engagement_terms.csv`](data/ma_engagement_terms.csv) | 10 | How often a US merger proxy or Schedule 14D-9 statement mentions each term of the financial advisor's engagement, over 626 filings read in full from EDGAR. A share is a share of filings whose text states that term about a financial advisor; a term a filing does not mention may still exist. Counted by tools/research/count_engagement_terms.py; the counting rules were revised in December 2026. | [ma-engagement-terms.html](https://dealcostindex.com/ma-engagement-terms.html) |

## Cite

Deal Cost Index, `<file name>`, data version 2026.12.10, CC BY 4.0, https://dealcostindex.com/

## Limits

Figures are records from public sources and totals computed from them, not quotes or advice; see https://dealcostindex.com/terms.html. Named-firm fees reflect specific disclosed engagements, not a firm's pricing. Vendor prices and statements are as published by each vendor when its pages were read. vdr_plans.csv, vdr_features.csv and vdr_observations.csv give the date each row was last checked. Vendors change their pages, so a quote may no longer appear on the page it was read from.
