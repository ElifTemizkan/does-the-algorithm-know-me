# does-the-algorithm-know-me
Does the algorithm know me before I do? A DSA 210 project analyzing my YouTube, Instagram and TikTok data.
# Does the Algorithm Know Me Before I Do?

*A DSA 210 (Introduction to Data Science) project — Sabancı University, Fall 2026*

## The Question
Recommendation algorithms on YouTube, Instagram and TikTok constantly build a model of who I am.
This project asks: **do these algorithms pick up on my new interests before I actively look for them — or do they just follow what I search?**

## Motivation
As someone interested in digital marketing, I want to understand how platforms profile users from the inside — using my own data as the case study.

## Data
All data is my own, exported directly from each platform:

| Source | How it was obtained | What it contains |
|---|---|---|
| YouTube | Google Takeout (JSON) | Watch & search history |
| Instagram | Accounts Center → Download your information (JSON) | Ads, inferred interests, activity |
| TikTok | Settings → Download your data (JSON) | Watch history, searches, likes, ad interests |

**Privacy:** Raw exports contain sensitive personal information and are **not** uploaded to this repository (see `.gitignore`). Only anonymized, aggregated data is shared in `data/processed/`.

## Planned Analysis
1. **Exploratory Data Analysis:** viewing patterns over time and across platforms
2. **Hypothesis Testing:** does searching for a topic significantly increase related recommendations/ads afterwards?
3. **Lead–lag analysis (time series):** for each new interest, who moves first — me or the algorithm?
4. **Machine Learning:** clustering my real interests vs. the interests platforms assign me; classifying watches as self-chosen vs. recommended
5. **Causal reasoning:** treating searches as "interventions" on the algorithm

## Status
Data requested from all three platforms — analysis in progress.
