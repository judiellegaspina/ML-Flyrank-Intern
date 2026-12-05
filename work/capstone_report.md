# Refresh Opportunity Ranking for Content Review

## Abstract

This paper asks which content pages should be reviewed first for refresh or protection. It uses the FlyRank anonymized starter data, with 30,000 pseudonymized content-item rows and a 30-day down-trend proxy. It compares a transparent CTR/volume rule with Logistic Regression and uses a seeded client holdout to reduce group leakage. On held-out clients, the model measured Precision@50 of 0.64 versus 0.42 for the fixed rule and 0.511 at random-ranking base rate. These results support human decision-making only: they do not predict future traffic or prove that a refresh will improve it.

## Introduction / Problem statement

Review capacity is limited, so an editor needs an ordered short list rather than a blanket list of every page. The decision is which pages to inspect for refresh, expansion, CTR review, position protection, pruning, or monitoring. A false positive wastes editorial time; a false negative leaves a potentially useful page unreviewed.

## Data

The measured analysis uses the starter CSV: 30,000 rows across 32 pseudonymized clients, one row per pseudonymized content item, with trailing 90-day search/analytics metrics and content metadata. The full FlyRank warehouse release is 104 clients, 519,606 content items, and 78.8 million report-date × client × content facts through June 30, 2026. This capstone does not claim warehouse-scale metrics from the starter run.

Excluded fields include client names, domains, URLs, titles, raw queries, product flags and scores, IDs as features, trend-derived fields, and generated decline labels. Pseudonymous IDs are used only for grouping or client holdout design.

## Methodology

The baseline uses at least 500 impressions, known position 1–20, and CTR below 0.5%. The learned model is Logistic Regression over search volume, competition, CPC, word count, character count, content age, content type, and main intent. Numeric missingness uses median imputation with missingness indicators; categorical missingness uses an unknown category. The split holds out complete clients with seed 42.

The target is the rule-derived `trend_direction == down` proxy. It is a same-snapshot 30-day movement summary, not a future outcome. A controlled feature-leakage test added the trend and overlapping fields back and raised P@50 to 1.00, confirming leakage.

## Results

The client-held-out test had 6,163 rows across 7 clients and a 51.1% positive proxy rate.

| Ranking | P@20 | P@50 | P@100 | Average precision | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Row-random Logistic Regression | 0.700 | 0.720 | 0.700 | 0.636 | 0.625 |
| Client-grouped Logistic Regression | 0.600 | 0.640 | 0.530 | 0.541 | 0.546 |
| Fixed CTR rule | — | 0.420 | — | 0.499 | 0.512 |

Grouping clients reduced P@50 from 0.72 to 0.64. The result is measured but modest; the same-snapshot proxy and moderate ROC-AUC limit the interpretation.

## Limitations & honest framing

The starter snapshot has no future label window, edit interventions, conversion outcomes, or exact future traffic observations. It cannot support causal or recovery claims. Query mix, seasonality, consolidation, SERP changes, and low-volume noise remain alternative explanations.

## Ranked recommendations

- **Refresh and review CTR** — visible pages with known position 1–20 and CTR below 0.5%; check query mix and SERP presentation.
- **Refresh depth and intent** — visible, old, or thin pages; confirm the current intent is fully answered.
- **Protect or review position** — visible pages near positions 1–10; review ranking and internal support.
- **Monitor** — no clear action archetype or too little evidence for a confident review.

A human must review intent, persistence, CTR, rankings, conversions, and consolidation before acting. Publishing, deletion, deindexing, merging, and rewrites must not be automated.

## Reproducibility

Run `pip install -r requirements.txt`, then execute the capstone and W04–W07 notebooks. The client split seed is 42. Notebook links are available in the deployed page and the source repository. Generated queue CSVs are gitignored; metrics JSON and SVG exports are public-safe receipts.

## Acknowledgments & data credit

Built on the FlyRank ML Internship dataset. Data credit: [flyrank.ai](https://flyrank.ai/).
