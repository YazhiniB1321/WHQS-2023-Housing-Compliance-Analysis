# WHQS-2023-Housing-Compliance-Analysis
Welsh Housing Quality Standard compliance analysis using SQL, Power BI and Excel


**Tools:** SQL, Power BI, Excel
**Client:** Bro Myrddin Housing Association
**Date:** March 2026

## Problem
Welsh Government statutory reporting with 60% stock data missing - 
1,004 properties needed compliance analysis.

## What I Did
- Cleaned and validated 1,004-property dataset using SQL CTEs
- Removed 4 ghost rows without touching original data
- Extracted risk flags from 393 free-text assessor notes
- Identified 22 high-risk properties carrying all 3 simultaneous risks
- Built Power BI compliance dashboard for board-level reporting

## Key Findings
- Only 7 properties (0.7%) fully compliant
- 373 failures in Energy & Sustainability
- 22 properties carry Radon + Damp + Fire Safety risks simultaneously
- 607 properties still unassessed

## Tools Used
- SQL - data cleaning, CTE ghost row removal, NULL profiling
- Power BI - compliance dashboard, Key Influencers AI analysis
- Excel - data preparation
