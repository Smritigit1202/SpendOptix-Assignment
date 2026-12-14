# SpendOptix | Inventory a Media Planner Can Trust

**Product Management Take-Home Assignment**  
**Author:** Smriti Aggarwal  
**Date:** 14 December 2026

---

## Project Overview

How can a media planner know whether the advertising inventory they are evaluating is accurate, audience-relevant and actually available to buy?

This project examines a sample inventory dataset of 16 publishers and apps to identify data-quality issues, investigate publisher and seller transparency, and propose a more reliable inventory discovery experience.

The objective is not simply to clean a spreadsheet. It is to understand how unreliable inventory data can affect campaign planning, audience forecasting, budget allocation and activation — and how a product like SpendOptix can address these problems.

## What This Project Covers

### 1. Inventory Data Audit

Reviewed the 16 inventory records to identify and prioritise issues affecting media-planning decisions.

Key areas examined:
- Publisher and property duplication.
- Language and content classification inconsistencies.
- Platform, environment and format mismatches.
- Floor CPM patterns.
- Missing reach sources, measurement periods and audience attributes.
- Audience-data limitations affecting campaign targeting.

A cleaned dataset was created while preserving original supplier-provided values. Suggested corrections and unresolved issues are recorded separately rather than silently replacing source data.

### 2. Public Seller Verification

Selected three inventory records — Facebook, Dainik Bhaskar and Way2News — to investigate supply transparency using public information.

The verification workflow includes:
- Retrieving ads.txt and app-ads.txt files.
- Extracting DIRECT and RESELLER declarations.
- Looking up Google seller IDs against Google's sellers.json.
- Recording retrieval results and verification limitations.

**Key results:**
- Bhaskar: 225 DIRECT and 590 RESELLER records retrieved.
- Way2News: 1,171 DIRECT and 6,147 RESELLER records retrieved.
- Facebook: The attempted ads.txt URL returned HTTP 200 but contained no parseable seller records.

These checks establish what was declared in the retrieved files. They do not independently establish active supply, live impression delivery or buying availability through a specific DSP.

### 3. Product Proposal: Planner Search

Designed a proposed search experience for the following campaign requirement:

**Hindi news | Mobile | Uttar Pradesh | Women aged 25–34 | Floor CPM below ₹100**

The proposal focuses on:
- Distinguishing confirmed attributes from provisional evidence.
- Showing missing audience information instead of generating unsupported estimates.
- Separating seller authorisation from actual buying availability.
- Making data confidence and verification status visible.
- Ranking eligible inventory by audience fit and cost, rather than price alone.

### 4. Python-Based Checks

The Jupyter notebook includes Python workflows for:
- Data-quality checks and publisher grouping.
- Language and metadata audits.
- Cleaning and exporting the inventory dataset.
- Retrieving and parsing seller files.
- Resolving Google seller accounts.
- Building a preliminary planner-search shortlist.

---

## Repository Structure

| File | Description |
|---|---|
| [`SpendOptix take-home - Product summary.pdf`](./SpendOptix%20take-home%20-%20Product%20summary.pdf) | Final product and inventory audit summary. |
| [`spendoptix_final_(1).ipynb`](./spendoptix_final_%281%29.ipynb) | Python notebook containing the analysis, verification workflow and planner-search logic. |
| [`spendoptix_cleaned.csv`](./spendoptix_cleaned.csv) | Cleaned inventory dataset with audit status, suggested values and next actions. |
| [`verification_summary.csv`](./verification_summary.csv) | Summary of public seller-file retrieval checks. |
| [`google_sellers.csv`](./google_sellers.csv) | Google seller-account lookup results. |
| [`evidence_log.csv`](./evidence_log.csv) | Public sources reviewed, findings and evidence limitations. |
| [`assumptions.txt`](./assumptions.txt) | Assumptions and interpretation notes used in the analysis. |

---

## Methodology

The analysis follows four principles:

**1. Preserve source data**

Original values are retained so that every suggested correction can be traced back to the supplier-provided record.

**2. Separate evidence from assumptions**

An app listing, a publisher website and a seller authorisation file provide different types of evidence. None should automatically be treated as proof of every inventory attribute.

**3. Do not manufacture audience insights**

Separate age and gender percentages cannot establish an age-by-gender audience intersection. Missing geographic or demographic reach is explicitly identified as unavailable.

**4. Distinguish authorised supply from available supply**

ads.txt and app-ads.txt provide information about declared seller relationships. Actual programmatic buying availability requires additional validation through the relevant buying platform or a test deal.

---

## Key Product Insight

An inventory catalogue should not make every record appear equally reliable.

I propose an inventory-level trust framework with three states:

| Status | Meaning |
|---|---|
| **Verified** | Required attributes have supporting evidence. |
| **Provisional** | Some attributes appear relevant but require confirmation. |
| **Insufficient Data** | Critical targeting or supply information is unavailable. |

This makes uncertainty visible to the planner and helps prevent misleading campaign recommendations.

## Tools & Technologies

- Python
- Pandas
- Requests
- Jupyter Notebook / Google Colab
- Public publisher ads.txt and app-ads.txt files
- Google sellers.json



The findings should therefore be interpreted as an initial inventory audit and product proposal, not a complete certification of publisher inventory.

---

## Final Thought

**The goal is not to show planners more inventory. It is to help them make better decisions with the inventory they can trust.**

A useful inventory platform should explain what is available, what is verified, what remains uncertain and what needs to happen next.
