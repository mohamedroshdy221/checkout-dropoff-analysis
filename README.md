# Checkout Drop-off & Journey Analysis

> 🚧 **Status: in progress.** Sections below are filled in as the analysis is completed.

## Business question

Where do shoppers leave the purchase funnel, where do they go next, and what would fixing the biggest leak be worth?

## TL;DR

_To be added: 3–4 headline findings with numbers and the top recommendation._

## Data

- **Source:** Google Analytics 4 obfuscated sample e-commerce dataset (Google Merchandise Store), public in BigQuery: `bigquery-public-data.ga4_obfuscated_sample_ecommerce`
- **Period:** 1 Nov 2020 – 31 Jan 2021
- **Note:** the data is obfuscated by Google and contains placeholder values, so absolute numbers are illustrative; the method is what matters.

## Scope

- Funnel: view item → add to cart → begin checkout → add shipping info → add payment info → purchase
- Breakdowns: device, traffic source / medium, new vs returning users
- Paths: where users go after leaving each funnel step

## Data quality checks

_To be added: event coverage, missing / placeholder values, duplicate events, session and user ID consistency._

## Method

_To be added: session reconstruction, funnel definition, path extraction (SQL), Sankey visualisation (Python)._

## Findings

_To be added._

## Estimated impact

_To be added: conversion and revenue value of closing the biggest gap (labelled as an estimate, with assumptions)._

## Recommendations

_To be added._

## Limitations

_To be added._

## How AI was used

_To be added: where AI tools helped (e.g. drafting queries) and how the output was checked._

## Repository structure

```
sql/         BigQuery queries (quality checks, funnel, paths)
notebooks/   Python analysis and Sankey diagrams
images/      charts used in this README
```

## Tools

BigQuery SQL · Python (pandas, Plotly)
