---
license: cc-by-4.0
language: [en]
pretty_name: "Deal Cost Index: professional fees on US transactions"
tags: [finance, mergers-and-acquisitions, ipo, private-placements, bankruptcy, virtual-data-room, sec-filings]
size_categories: [1K<n<10K]
---

# Deal Cost Index: professional fees on US transactions

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25199840.svg)](https://doi.org/10.5281/zenodo.25199840)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25199840 (all versions: https://doi.org/10.5281/zenodo.25144020).

Fees paid to financial advisors, fairness-opinion providers, underwriters, placement agents, restructuring professionals and virtual data room vendors on US transactions, compiled from 2023–2026 SEC and court filings, published surveys and vendor price lists. Every row keeps a link to its source. It measures professional fees, not purchase prices, valuation multiples or financing costs.

- Website and method: https://dealcostindex.com/ · https://dealcostindex.com/methodology.html
- Data version: **2026.12.3**, released 2026-12-14. The same files are kept unchanged at https://dealcostindex.com/data/export/releases/2026.12.3/
- Licence: CC BY 4.0. Quoted text and figures remain those of the filings, vendors and publications cited in each row.

## Files

| File | Rows | What it holds | Page |
| --- | ---: | --- | --- |
| [`ma_advisor_fees.csv`](data/ma_advisor_fees.csv) | 819 | Financial advisor fees disclosed in US merger proxies (DEFM14A) and tender-offer statements (SC 14D9), 2023–2026. Quote is the sentence stating the fee. Contingent fee is the part payable only if the deal closes, kept only where the quote states it or states the total and the other part. | [ma-advisor-fees.html](https://dealcostindex.com/ma-advisor-fees.html) |
| [`annual_audit_fees.csv`](data/annual_audit_fees.csv) | 9,498 | Audit fees billed by each company's independent accountant, one row per company and fiscal year (2022–2025), from the fee tables in its proxy statements (DEF 14A), with that calendar year's revenue from the company's XBRL filings. Where two proxies report the same year, the later one is used. Total is given only where the four fee categories add up to the printed total. | [](https://dealcostindex.com/) |
| [`ma_transaction_expenses.csv`](data/ma_transaction_expenses.csv) | 41 | Estimated fees and expenses of US mergers as itemized in the merger proxy (DEFM14A), 2023–2026: financial advisory, legal, accounting, printing and solicitation, filing fees and other. Kept only where the items add up to the stated total. Where the proxy combines legal and accounting fees in one line, they stay combined. | [](https://dealcostindex.com/) |
| [`law_firm_engagements.csv`](data/law_firm_engagements.csv) | 1,265 | Every appearance of a law firm in the IPO, M&A and Chapter 11 records: the role, the company or case, the date and size, and an amount only where one is disclosed (the IPO issuer's estimated legal expenses; the partner hourly rate range in a Chapter 11 retention application). M&A filings name counsel but do not disclose counsel fees. | [](https://dealcostindex.com/) |
| [`ipo_costs.csv`](data/ipo_costs.csv) | 502 | US operating-company IPOs priced 2023–2026: underwriting spread from the final prospectus and itemized offering expenses from the last S-1/F-1 before pricing. | [ipo-costs.html](https://dealcostindex.com/ipo-costs.html) |
| [`placement_fees_by_segment.csv`](data/placement_fees_by_segment.csv) | 259 | Placement agent commissions plus finders' fees as a % of amount sold, SEC Form D 2023Q1–2026Q2. '*' means all values. Percentiles only where 5+ raises paid a fee. | [capital-raise-fees.html](https://dealcostindex.com/capital-raise-fees.html) |
| [`placement_agents.csv`](data/placement_agents.csv) | 178 | Broker-dealers named in Form D Item 12 with five or more fee-paying raises, 2023Q1–2026Q2. | [capital-raise-fees.html](https://dealcostindex.com/capital-raise-fees.html) |
| [`chapter11_retention_terms.csv`](data/chapter11_retention_terms.csv) | 96 | Retention terms of debtor professionals in US Chapter 11 cases filed 2023–2026, from court filings. | [restructuring-fees.html](https://dealcostindex.com/restructuring-fees.html) |
| [`benchmarks.csv`](data/benchmarks.csv) | 152 | Published survey, market-report and firm-price benchmarks for deal costs not disclosed in filings. | [diligence-insurance.html](https://dealcostindex.com/diligence-insurance.html) |
| [`advisor_tier_lists.csv`](data/advisor_tier_lists.csv) | 639 | Public lists used to group investment banks, law firms and audit firms into tiers. | [providers.html](https://dealcostindex.com/providers.html) |
| [`data_room_vendors.csv`](data/data_room_vendors.csv) | 25 | Virtual data room vendors: self-description, pricing-page state, pricing unit, security certifications each vendor states, ownership, founding, HQ, official profile links, the use cases and customers each vendor states, and four buyer-fit facts, as published by each vendor (profile fields checked 2026-09-13/14; use-case, customer and buyer-fit fields checked 2026-09-16; pricing-page state as last read successfully between 2026-10-01 and 2026-12-07). | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_plans.csv`](data/vdr_plans.csv) | 164 | Data room plans each vendor lists on its own site: price, currency, billing, billable unit, seat and storage caps, published extras and the page each comes from. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_observations.csv`](data/vdr_observations.csv) | 25 | What each data room vendor's own site states about pricing: disclosure state, pages checked, date of the last successful check, and any third-party estimate kept for quote-only vendors with its source. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`vdr_features.csv`](data/vdr_features.csv) | 360 | Data room features each vendor states on its own website, from a fixed list of 21 checked for every vendor (2026-09-21): one row per feature a vendor states, with the vendor's own words and the page. A feature absent for a vendor means its pages checked did not state it, not that the product lacks it. | [](https://dealcostindex.com/) |
| [`vdr_scenarios.csv`](data/vdr_scenarios.csv) | 1,400 | Fixed data room budget examples and use-case rooms computed with the site's pricing rules (data version 2026.12.3): inputs, plan chosen, billed months, units, totals, conversion rate, limits not checked and source. | [vdr.html](https://dealcostindex.com/vdr.html) |
| [`ma_engagement_terms.csv`](data/ma_engagement_terms.csv) | 10 | How often a US merger proxy or tender-offer statement mentions each term of the financial advisor's engagement, over 660 filings read from EDGAR. A share is a share of filings whose text contains that language; a proxy summarises the engagement letter rather than reproducing it, so a term that is not mentioned is not a term that does not exist. Selectors: tools/research/fetch_engagement_terms.py. | [](https://dealcostindex.com/) |

## Cite

Deal Cost Index, <file name>, data version 2026.12.3, CC BY 4.0, https://dealcostindex.com/

## Limits

Figures are records and projections from public sources, not quotes or advice; see https://dealcostindex.com/terms.html. Named-firm fees reflect specific disclosed engagements, not a firm's pricing. Vendor prices and statements are as published by each vendor on the date shown in each row.
