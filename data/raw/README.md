
# Raw Dataset

## Overview

This directory contains the original, uncleaned perfume sales dataset used in the Perfume Business Sales Analysis project.

The dataset represents fictional sales transactions recorded during June 2025.

## Dataset Details

| Attribute | Description |
|---|---|
| File name | Uncleaned_Perfume_V2.CSV |
| Original records | 231 rows |
| Actual transactions | 199 |
| Columns | 7 |
| Unique perfume products | 15 |
| Reporting period | 1–30 June 2025 |
| Delimiter | Semicolon (;) |

## Data Fields

- Order ID
- Customer Name
- Perfume Name
- Unit Price
- Quantity Sold
- Total Price
- Order Date

## Initial Data Quality Observations

An initial inspection identified the following issues:

- 32 completely blank rows.
- 11 missing unit prices among actual transactions.
- 8 missing total prices among actual transactions.
- 7 zero unit-price entries requiring investigation.
- Inconsistent capitalization in customer names.
- Order dates initially stored as text.

## Purpose

The raw dataset is preserved in its original state to maintain data integrity and provide a reference point for the subsequent cleaning and transformation process.

**Note:** This dataset contains fictional customer and transaction information.
