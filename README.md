SkyGeni – Sales Intelligence Challenge


Executive Summary

The CRO reports declining win rates despite healthy pipeline volume.

This project investigates whether the decline is structural, segment-driven, or perception-based, and builds a lightweight Sales Decision Intelligence system to help leadership identify revenue leakage and proactively intervene on at-risk deals.

Key Findings

Win rate fluctuates within a relatively stable range.

Minimal performance variation across segments suggests systemic efficiency issues.

Sales cycle length alone is not predictive of win/loss.

Custom metrics reveal hidden portfolio-level risk.

A Deal Risk Scoring engine converts insights into daily action.

The focus is business usefulness, not model complexity.

Approach
1. Problem Framing

Defined the real business issue as a sales efficiency and decision intelligence gap rather than a simple win rate decline.

2. Exploratory Data Analysis

Win rate trend analysis

Segment performance breakdown

Sales cycle comparison

Rep-level variance

3. Custom Metrics

Deal Velocity Score
Measures quality-adjusted sales efficiency combining outcome, deal size, and cycle efficiency.

Risk Exposure Ratio
Measures percentage of pipeline revenue concentrated in below-average win rate segments.

4. Decision Engine (Option A – Deal Risk Scoring)

Built a rule-based risk scoring model that:

Scores deals 0–100

Categorizes deals into Low / Medium / High risk

Provides actionable prioritization guidance

5. System Design

Designed a lightweight architecture:

CRM → Data Warehouse → Risk Engine → Alerts → Dashboard

Includes:

Nightly data sync

Daily risk scoring

Alert generation

Drift monitoring considerations