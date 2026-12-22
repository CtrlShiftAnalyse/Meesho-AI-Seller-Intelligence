# Meesho AI Seller Intelligence
### AI-driven seller segmentation, category benchmarking and brand development strategy

**Abhyuday Gupta** | PGDM 2025–27, Business Analytics & Operations | Jaipuria Institute of Management, Noida  
**Course:** Artificial Intelligence (X0829) | Individual case-based assignment | December 2026

## Business context and research question

The assigned [Mint article by Sowmya Ramasubramanian (1 September 2026)](https://www.livemint.com/companies/news/meesho-wants-its-small-sellers-to-graduate-from-merchants-to-brands-11788258780890.html) describes Meesho's expansion to smaller merchants, AI-supported selling tools and efforts to help merchants develop brands. This independent academic project proposes a decision-support framework for identifying suitable sellers for further business assessment. It does not represent Meesho's internal model or an official partnership recommendation.

**Research question:** How can AI-driven seller segmentation and opportunity scoring help Meesho identify high-potential sellers for brand development and category-level growth?

### Objectives
- Build an independently collected and reconciled seller/product dataset.
- Discover seller segments and benchmark K-Means, PCA + K-Means and Autoencoder + K-Means.
- Compare reconstruction, cluster separation and stability rather than assuming the most complex model is best.
- Prioritize sellers and category-specific leads using transparent business indicators.
- Translate findings into a proposed staged outreach plan.

## Data and collection

| Input CSV | Raw rows | Columns | Purpose |
|---|---:|---:|---|
| Meesho_Final_Raw_Product_Data.csv | 6,481 | 11 | Seller-shop product observations |
| Meesho_Seller_Raw_Data.csv | 800 | 22 | Combined seller observations and identity evidence |
| Meesho_Product_Raw_Consolidated.csv | 716 | 11 | Original category-listing product observations |

The data were collected from publicly observable marketplace pages using Web Scraper browser extension, manual inspection, Python and iterative verification. No Kaggle dataset was used. Seller display names did not consistently match storefront handles; page-level identity evidence and separately verified shop records helped reconcile mappings. A Playwright experiment encountered access denial and was discontinued. Missing and conflicting fields were recorded instead of automatically assuming a genuine zero. Seller totals are raw observations, not unique storefronts. See [dataset documentation](data/DATASET_DOCUMENTATION.md).

## Analytical workflow

1. Blocks 01–05 (including 03B): raw data validation, product/seller cleaning, storefront reconciliation, category mapping and feature engineering.
2. Blocks 06–08: seller and category EDA, correlation analysis, feature selection.
3. Blocks 09–10: train/validation/test partitions, standardization and K-Means baseline.
4. Blocks 11–12: Autoencoder neural networks, PCA benchmarks, hyperparameter evaluation and random-seed stability.
5. Block 13: exploratory model governance and cluster profiling.
6. Blocks 14–16: opportunity scoring, category benchmarking, unique outreach list and managerial plan.

The core model uses seller rating, log catalogue size and log seller rating count. The enriched model includes six additional portfolio indicators (product rating, rating variability, reviews, price, price variation and review participation). The common-core model uses the core features on the enriched-model population to help separate coverage and feature effects. A 70/15/15 split supports reconstruction and cluster evaluation; comparison is exploratory rather than a supervised accuracy test.

## Results and model governance

| Recommended exploratory model | Storefronts | Method | K | Validation silhouette | Test silhouette | Mean seed ARI |
|---|---:|---|---:|---:|---:|---:|
| Core Primary | 494 | PCA + K-Means | 2 | 0.484 | 0.623 | 0.974 |
| Common Core | 278 | K-Means | 4 | 0.340 | 0.236 | 0.962 |
| Enriched | 278 | K-Means | 2 | 0.236 | 0.193 | 1.000 |

Source: [recommended business models](outputs/Meesho_Recommended_Business_Models.csv). Higher silhouette indicates better separation; higher adjusted Rand index (ARI) indicates greater assignment agreement across seeds. Use these metrics together with cluster sizes and interpretability. The core test minimum cluster share was only 6.7%; treat its otherwise favorable result cautiously. The autoencoder produced useful representations but tuned models showed lower seed stability (mean ARI about 0.411–0.461). The final recommendations are exploratory and favor stability, not complexity. No supervised outcome or claim of predictive accuracy is made.

## Opportunity scoring and managerial outcomes

The balanced transparent score weights percentile-normalized quality (55%), rating-count engagement (30%) and reported catalogue size (15%). Alternative quality-focused, assortment-focused and no-catalogue scenarios assess ranking sensitivity. The score is a prioritization index, not a probability of brand success.

| Priority | Storefronts | Suggested action |
|---|---:|---|
| P0 – Manual data review | 51 | Verify identity/metrics before decisions |
| P1 – Strategic priority | 64 | Initial outreach and commercial diligence |
| P2 – High potential | 35 | Assess partnerships and seller support needs |
| P3 – Selective opportunity | 148 | Consider category-specific fit |
| P4 – Lower relative priority | 246 | Monitor and reassess as evidence changes |

**544** observed storefronts across **36** categories; **493** successfully scored (**90.62%**); **99** global P1/P2 candidates. Category-level screening identified nine additional category-leading opportunities outside the global priority group, producing a proposed **108-storefront** strategic outreach pool (64 + 35 + 9). A separate top-three-per-category shortlist contains 107 unique storefronts from 108 seller-category associations. These counts refer to different reporting scopes and should not be interchanged.

The global top group retained 89/99 candidates in the quality-focused scenario, 77/99 in the assortment-focused scenario and 87/99 when catalogue was excluded. Catalogue size alone is not a sufficient proxy for engagement or brand readiness.

## Run the notebook

1. Obtain the repository's three CSVs from `data/`.
2. Open [Google Colab](https://colab.research.google.com/) and upload `notebooks/Meesho_AI_Seller_Intelligence_Final.ipynb`.
3. Use a Python runtime; the notebook imports standard scientific Python packages (see `requirements.txt` for dependencies).
4. Run Block 01. Upload **one requested CSV at each of the three prompts**, using the exact filenames in the table above.
5. Run the remaining blocks sequentially, including 03B. Block 16 creates the final reports ZIP. Model training and tuning can take time; the saved run recorded roughly 14 minutes for Block 12 alone.
6. Existing executed outputs remain visible in the notebook. Environment and hardware differences can affect neural-network results despite seeded runs. This package preserves the original executed notebook; an independent full rerun was not performed during packaging.

## Repository contents

- `notebooks/`: final executed notebook, authoritative analytical implementation.
- `data/`: three CSV inputs and dataset documentation.
- `outputs/`: 22 extracted final CSV reports.
- `visualizations/`: selected figures from the executed notebook.
- `presentation/`: [Final 10-slide presentation](presentation/Meesho_AI_Seller_Intelligence.pptx).
- `documentation/`: sources, research poster and submission checklist.
- `ai_assisted_research/`: optional Gemini exploration, not the evaluated final implementation.

## Responsible AI, limitations and next steps

Generative AI assisted with troubleshooting, workflow suggestions, code and documentation. The author executed and examined the outputs. The separate Gemini notebook is exploratory and contains failed attempts; use the final notebook for results. The sample is non-random, marketplace metrics are proxies, reported catalogue sizes may be capped (1,000+), seller identities and counts may conflict, and the enriched population has narrower coverage. Rating counts are not sales counts. Missing revenue, conversion, profitability, returns, fulfillment and actual brand outcomes prevent predictive or causal conclusions. Some category-to-product matches have limited evidence. Cross-population cluster agreement is low, and the models should not be treated as interchangeable. Proposed outreach requires manual commercial and operational diligence.

## AI Prompt Engineering & Transparency

This project leverages Generative AI for business problem
identification, data acquisition, troubleshooting, feature
engineering, machine learning, model validation and
business intelligence.

The complete phase-wise prompt engineering log is
available here:

[AI Prompt Engineering Log](PROMPTS.md)

Raw data and seller-level reports are included for academic review. Public availability of page contents does not automatically establish redistribution rights; confirm relevant permissions before making these files or the notebook's embedded outputs public. Use a private repository with authorized faculty access if uncertain. Do not publish credentials or personal information.

See [references](documentation/REFERENCES.md).
