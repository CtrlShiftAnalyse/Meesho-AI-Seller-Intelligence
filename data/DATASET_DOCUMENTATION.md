# Dataset documentation

## Provenance and scope
Independent academic collection of publicly observable Meesho listings and storefront records, using browser-based collection, manual inspection and Python consolidation. The original category sample contains 716 product observations across 36 categories. The extended shop sample contains 6,481 product observations. The seller raw file contains 800 observations from repeated collection/verification phases; rows are not unique sellers. The reconciled analytical master contains 544 distinct storefronts. The 494-seller core subset and 278-seller enriched/common-core subsets have different feature coverage. No actual sales, revenue, profitability or brand conversion outcome is supplied.

## Files
| File | Grain | Rows | Columns |
|---|---|---:|---:|
| Meesho_Final_Raw_Product_Data.csv | Raw seller-shop product observation | 6,481 | 11 |
| Meesho_Product_Raw_Consolidated.csv | Raw original category-listing product observation | 716 | 11 |
| Meesho_Seller_Raw_Data.csv | Seller observation from a collection phase | 800 | 22 |

The consolidated category file was copied from the provided file with a duplicate-download suffix and renamed to the notebook's expected filename; contents were preserved.

## Product dataset dictionary
Both product CSVs contain the shared fields below. Two dataset-specific fields are identified explicitly.

| Field | Meaning |
|---|---|
| web_scraper_order | Scraper observation identifier/order; not a sales rank |
| web_scraper_start_url | Source listing/shop URL used for collection |
| product_link | Product URL captured by the scraper |
| product_link-href | Additional product hyperlink (extended shop product file only) |
| product_name | Displayed product name |
| product_price_raw | Displayed price text, cleaned to INR where interpretable |
| product_rating | Displayed product rating |
| available_sizes_raw | Available size text |
| seller_name | Displayed seller name; not necessarily unique |
| seller_rating | Displayed seller rating (original category file only) |
| seller_ratings_raw | Raw seller rating/count text |
| product_ratings_reviews_raw | Raw product rating/review count text |

## Seller dataset dictionary
| Field | Meaning |
|---|---|
| collection_phase | Source collection/recovery phase |
| consolidation_input_file | Input CSV used for consolidation |
| web_scraper_order | Scraper observation identifier/order |
| web_scraper_start_url | Source URL used by scraper |
| seller_name | Observed seller display name |
| seller_metrics_raw | Raw seller rating, ratings and/or followers text |
| seller_total_products_raw | Raw reported product-count text |
| seller_url | Observed storefront URL |
| seller_handle | Storefront handle, where available |
| seller_id | Seller identifier from captured source data, where available |
| seller_rating | Seller's displayed average rating, where available |
| rating_count | Observed seller rating count |
| products_sold | Source field, not a verified transaction or revenue measure; do not interpret without validation |
| source_product_url | Product used to recover or verify seller identity |
| source_file | Source data/export filename |
| existing_v6_name_match | Indicator of match with earlier V6 seller-name evidence |
| expected_seller_name | Candidate seller name expected from prior source |
| status | Collection/recovery status |
| followers | Observed follower count |
| total_products | Reported catalogue count |
| shop_header_product_count | Reported shop-header product count |
| shop_listing_product_count | Reported shop-listing product count |

## Relationships and preparation
The original category listing sample establishes category links and candidate sellers; seller-shop products expand portfolio evidence; storefront observations provide seller identity and business metrics. Do not join solely on raw seller name. Blocks 02–04 normalize and reconcile URLs/handles/names, resolve identity evidence and map sellers to categories. Blocks 05–08 derive seller features, explore distributions and associations, then select model inputs. Retain missing/uncertain data and review flags rather than interpreting missing values as zeros. Treat some displayed catalogue counts (e.g., 1,000+) as lower bounds. The code is the exact authority for all parsing, deduplication and reconciliation rules.

## Derived features
Core features: business seller rating, log catalogue size and log seller rating count. Enriched model also uses average product rating, product rating standard deviation, log median product review count, log median product price, price coefficient of variation and review participation rate. The common-core model uses the three core features on the same 278-storefront population as the enriched model. These are marketplace indicators, not sales outcomes.

Opportunity score uses percentile-normalized quality, engagement and catalogue components. The balanced weights are 55%, 30%, 15%; alternative scenarios test sensitivity. The final priority labels are exploratory business categories; manual review is explicitly retained.

## Quality limitations
- Non-probability category/product sampling; not representative of the whole Meesho seller population.
- Repeated raw observations, missing values, conflicting seller identity and count signals.
- Product rating, seller rating, count and followers reflect observed marketplace evidence, not verified turnover or conversion.
- Product availability, prices and ratings are snapshot observations and can change.
- Reported large catalogue values may be lower bounds; sample sizes and product match evidence vary.
- No actual post-outreach outcomes, margin, returns, fulfillment or proven causal effect.
- Smaller complete-case enriched sample may differ systematically from the core population.

## Access
Data and seller-level outputs are intended for assignment assessment. Check applicable redistribution permissions before public release; use a private repository accessible to faculty if uncertain. Review all raw and embedded output content for personal/confidential fields before external sharing. Do not infer any official endorsement by Meesho.
