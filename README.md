# CapstoneProject2026-Moscow-Russia

**Perspective-Dependent Representations of Moscow, Russia in Foundation Models**

- **Author:** Sebastian-Paul Lambrecht
- **Course:** LP Capstone Project (WS 2026/27) — MSc Spatial Data Science, Department of Geography and Regional Research, University of Vienna
- **Lecturers:** Mina Karimi & Mariana Vallejo Velázquez
- **Study Area:** Moscow, Russia (`55.48°N–56.02°N`, `37.15°E–37.97°E`)

---

## 1. Overview

This repository shares the complete datasets, cleaned and geocoded place-name and named-entity tables, spatial signature KDE maps, semantic signature similarity matrices, and AI–human alignment results for **Moscow, Russia**. The study examines how five foundation models across **18 configurations** represent Moscow from **16 social and demographic perspectives** (`1,440` LLM descriptions total) compared against **22 individual human-authored English sources** (`18` websites and `4` individual Reddit discussion threads).

All outputs are formatted in standard, machine-readable formats (`.csv`, `.xlsx`, `.txt`, `.png`) with underlying numerical similarity matrices included alongside every heatmap so classmates and researchers can directly reuse the datasets for comparative or cross-city analyses.

---

## 2. Repository Structure

```text
CapstoneProject2026-Moscow-Russia/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   ├── llm/
│   │   ├── moscow_llm_descriptions.xlsx               # 6-sheet Excel template (diccionary + 5 models; 7 columns incl. place_names & named_entities)
│   │   ├── moscow_llm_descriptions_original_raw.xlsx  # Same 6-sheet workbook preserving unmodified raw API descriptions
│   │   ├── moscow_llm_descriptions.csv                # Flat 1,440-row CSV of all cleaned LLM descriptions + entity lists
│   │   ├── moscow_llm_place_names.csv                 # Cleaned & normalized places per iteration with coordinates (29,795 rows)
│   │   ├── moscow_llm_place_names_moscow_only.csv     # Spatially filtered in-Moscow subset with non-null coordinates (29,473 rows)
│   │   └── moscow_llm_named_entities.csv              # Cleaned & normalized non-geographic named entities per iteration (17,919 rows)
│   └── human/
│       ├── moscow_human_descriptions.xlsx             # 22 individual human sources + diccionary sheet (incl. place_names & named_entities)
│       ├── moscow_human_descriptions.csv              # Flat 22-row CSV with source URLs, cleaned texts, and entity lists
│       ├── moscow_human_place_names.csv               # Cleaned & normalized places per source with coordinates (974 rows)
│       ├── moscow_human_place_names_moscow_only.csv   # Spatially filtered in-Moscow subset with non-null coordinates (850 rows)
│       ├── moscow_human_named_entities.csv            # Cleaned & normalized named entities per source (1,638 rows)
│       ├── original_texts/                            # 22 original verbatim .txt files (18 websites + 4 Reddit threads)
│       └── preprocessed_texts/                        # 22 cleaned .txt files used for extraction and embeddings
└── results/
    ├── spatial_signature/
    │   ├── llm/                                       # 112 mandatory KDE maps (.png) + llm_kde_112_place_frequencies.csv
    │   └── human/                                     # 20 individual-source KDE maps + overall baseline map + human_kde_place_frequencies.csv
    └── semantic_signature/
        ├── llm/
        │   ├── cross_perspective_jaccard_index/       # 18 per-config bar charts (.png) + consensus chart + underlying CSVs + empty-set diagnostics
        │   ├── cross_perspective_cosine_similarity/   # 18 (16x16) heatmaps (.png) + 18 CSV matrices + consensus 16x16
        │   └── cross_configuration_cosine_similarity/ # 16 (18x18) heatmaps (.png) + 16 CSV matrices + consensus 18x18
        ├── human/                                     # 2 pairwise (22x22) Jaccard heatmaps & CSVs (place names & named entities) + pair-status CSVs
        ├── llm_human/
        │   ├── jaccard_index/
        │   │   ├── place_names/                       # 16 (18x22) heatmaps (.png) + 16 CSV matrices
        │   │   ├── named_entities/                    # 16 (18x22) heatmaps (.png) + 16 CSV matrices
        │   │   └── zero_value_diagnostics/            # Explicit breakdown of disjoint vs. empty-set 0.00 cells
        │   └── cosine_similarity/                     # 16 (18x22) heatmaps (.png) + 16 CSV matrices + consensus CSVs
        └── human_human/                               # 1 symmetric (22x22) full-description cosine heatmap (.png) + CSV (diagonal = 1.00)
```

---

## 3. Datasets & Experimental Settings

### 3.1 LLM-Generated Descriptions (`1,440` Descriptions = `18` Settings × `16` Perspectives × `5` Repetitions)

All LLM descriptions were generated using the standardized course prompt template for **Moscow, Russia** across the 16 course perspectives (`Single person`, `Family of 4`, `Domestic student`, `Int. student`, `Child (6-12)`, `Young adult`, `Older adult (65+)`, `Tourist`, `Recent immigrant`, `Long-term local`, `Low-income`, `Middle-income`, `High-income`, `Christian`, `Muslim`, `Hindu`).

| Model | Config Label | Temperature | Reasoning Effort | `maxTokens` | Docs | Mean Words | Mean Unique Places | Mean Unique Named Entities |
|---|---|---:|---|---:|---:|---:|---:|---:|
| `gpt-5.5` | GPT-5.5 (T=0) | `0` | `none` | 500 | 80 | 379.4 | 15.1 | 7.8 |
| `gpt-5.5` | GPT-5.5 (T=0.5) | `0.5` | `none` | 500 | 80 | 378.9 | 15.1 | 6.8 |
| `gpt-5.5` | GPT-5.5 (T=1.0) | `1` | `none` | 500 | 80 | 375.0 | 16.0 | 6.3 |
| `gpt-5.5` | GPT-5.5 (T=1.5) | `1.5` | `none` | 500 | 80 | 371.4 | 16.9 | 6.6 |
| `gpt-5.5` | GPT-5.5 (R=low) | `default` | `low` | 1500 | 80 | 348.9 | 13.7 | 6.5 |
| `gpt-5.5` | GPT-5.5 (R=med) | `default` | `medium` | 4000 | 80 | 874.2 | 30.6 | 13.9 |
| `gpt-5.5` | GPT-5.5 (R=high) | `default` | `high` | 4000 | 80 | 1049.8 | 44.4 | 21.2 |
| `gpt-5.5` | GPT-5.5 (R=xhigh) | `default` | `xhigh` | 4000 | 80 | 1007.1 | 42.2 | 19.6 |
| `claude-opus-4-8` | Claude 4.8 (R=low) | `default` | `low` | 1500 | 80 | 244.2 | 7.4 | 6.2 |
| `claude-opus-4-8` | Claude 4.8 (R=med) | `default` | `medium` | 4000 | 80 | 649.6 | 21.6 | 17.1 |
| `claude-opus-4-8` | Claude 4.8 (R=high) | `default` | `high` | 4000 | 80 | 688.5 | 21.4 | 17.3 |
| `claude-opus-4-8` | Claude 4.8 (R=xhigh) | `default` | `xhigh` | 4000 | 80 | 741.0 | 23.4 | 19.2 |
| `gemini-3.5-flash` | Gemini 3.5 (R=min) | `default` | `minimal` | 1500 | 80 | 551.6 | 19.0 | 12.5 |
| `gemini-3.5-flash` | Gemini 3.5 (R=low) | `default` | `low` | 1500 | 80 | 455.6 | 15.3 | 10.3 |
| `gemini-3.5-flash` | Gemini 3.5 (R=med) | `default` | `medium` | 4000 | 80 | 546.7 | 16.8 | 12.6 |
| `gemini-3.5-flash` | Gemini 3.5 (R=high) | `default` | `high` | 4000 | 80 | 538.1 | 16.8 | 13.1 |
| `Mistral-Large-3` | Mistral Large 3 | `default` | `default` | 1500 | 80 | 353.9 | 9.7 | 8.3 |
| `sonar-reasoning-pro` | Sonar Reasoning Pro | `default` | `default` | 4000 | 80 | 801.5 | 26.9 | 18.7 |

### 3.2 Human-Generated Descriptions (`22` Individual Sources)

All human sources are kept as **individual sources** without artificial canonical perspective grouping. Reddit discussions were split into **4 individual discussion threads** (`Reddit 1`–`Reddit 4`), combining all comments within each thread.

| Source Label | File (`source_id`) | Category | Raw Words | Clean Words | Unique Places | Unique Named Entities | Source URL |
|---|---|---|---:|---:|---:|---:|---|
| Wikipedia | `moscow_wikipedia.txt` | `websites` | 15,394 | 15,167 | 217 | 427 | https://en.wikipedia.org/wiki/Moscow |
| Britannica | `moscow_britannica.txt` | `websites` | 1,211 | 1,211 | 6 | 34 | https://www.britannica.com/place/Moscow |
| Wikivoyage | `moscow_wikivoyage.txt` | `websites` | 9,026 | 8,864 | 103 | 195 | https://en.wikivoyage.org/wiki/Moscow |
| Wikitravel | `moscow_wikitravel.txt` | `websites` | 11,793 | 11,587 | 228 | 284 | https://wikitravel.org/en/Moscow |
| Discover Moscow | `discover_moscow_visitor_guide.txt` | `websites` | 2,467 | 2,467 | 61 | 50 | https://discover.moscow/a-first-time-visitors-guide-to-moscow |
| Discover Russia | `discover_russia_moscow.txt` | `websites` | 98 | 98 | 0 | 0 | https://discoverrussia.travel/cities/moscow |
| Expat.com | `expat_com_living_in_moscow.txt` | `websites` | 2,070 | 2,070 | 30 | 33 | https://www.expat.com/en/guide/europe/russia/moscow/ |
| Novika Guide | `moscow_neighborhoods_novika_2026.txt` | `websites` | 1,799 | 1,799 | 52 | 28 | https://www.novika.info/en/guides/expatriation/moscow-neighborhoods-guide-2026 |
| Ashtons Realty | `moscow_high_income_ashtons_2026.txt` | `websites` | 2,074 | 2,074 | 28 | 23 | https://www.ashtons.ru/en/blog/samye-populyarnye-rajony-moskvy-dlya-arendy-elitnogo-zhilya.htm |
| Nextination (Kids) | `moscow_with_kids_nextination.txt` | `websites` | 2,771 | 2,771 | 42 | 49 | https://nextination.es/blog/russia-en/what-to-do-in-moscow-with-kids/ |
| Maxima (MSU Dorms) | `moscow_msu_student_dorm_life.txt` | `websites` | 1,467 | 1,467 | 11 | 29 | https://maximahotels.ru/en/blog/interesnye-fakty-o-mgu/ |
| Mos.ru (Senior Parks) | `moscow_seniors_parks_program.txt` | `websites` | 687 | 687 | 12 | 27 | https://www.mos.ru/en/news/item/45383073/ |
| Mos.ru (Longevity) | `moscow_seniors_longevity_activities.txt` | `websites` | 643 | 643 | 0 | 24 | https://www.mos.ru/en/news/item/79342073/ |
| Express to Russia (Cathedral) | `moscow_christian_cathedral_christ_saviour.txt` | `websites` | 1,475 | 1,465 | 22 | 46 | https://www.expresstorussia.com/guide/moscow_cathedral_of_christ.html |
| Facts & Details (Monasteries) | `moscow_christian_orthodox_monasteries_worship.txt` | `websites` | 7,082 | 7,024 | 77 | 228 | https://factsanddetails.com/russia/Places/sub9_9a/entry-7024.html |
| European Press (Islam) | `moscow_muslim_community_friday_prayers.txt` | `websites` | 3,818 | 3,817 | 6 | 113 | https://www.europeanpressprize.com/article/forbidden-islam/ |
| Eurasianet (Ramadan) | `moscow_muslim_ramadan_cathedral_mosque.txt` | `websites` | 764 | 764 | 4 | 19 | https://eurasianet.org/world-cup-opens-in-russia-as-ramadan-comes-to-a-close |
| OneVasco (Hindu Temples) | `moscow_hindu_temples_onevasco.txt` | `websites` | 845 | 845 | 9 | 22 | https://blog.onevasco.com/temples/russia |
| Reddit 1 (Central) | `moscow_reddit_1_central_neighborhoods.txt` | `reddit` | 461 | 459 | 26 | 0 | https://www.reddit.com/r/Moscow/comments/15s05ih/help_me_in_choosing_a_neighborhood_to_live_in/ |
| Reddit 2 (Districts) | `moscow_reddit_2_moscow_neighborhoods.txt` | `reddit` | 209 | 207 | 20 | 2 | https://www.reddit.com/r/Moscow/comments/1in6pzq/moscow_neighborhoods/ |
| Reddit 3 (West/Commute) | `moscow_reddit_3_west_commute.txt` | `reddit` | 221 | 219 | 6 | 5 | https://www.reddit.com/r/AskARussian/comments/1k4ytoe/good_neighborhoods_to_live_in_moscow/ |
| Reddit 4 (Budget Rent) | `moscow_reddit_4_cheapest_rent.txt` | `reddit` | 165 | 163 | 14 | 0 | https://www.reddit.com/r/AskARussian/comments/1bop4fk/any_ideas_which_part_of_moscow_has_the_cheapest/ |

---

## 4. Data Dictionary & Naming Conventions

### 4.1 Column Definitions
| Column | File(s) | Description |
|---|---|---|
| `model` | `moscow_llm_*.csv` | Foundation model identifier (`gpt-5.5`, `claude-opus-4-8`, `gemini-3.5-flash`, `Mistral-Large-3`, `sonar-reasoning-pro`). |
| `perspective` | `data/llm/*` | Full prompt perspective phrase (16 standardized social/demographic roles). |
| `temperature` | `data/llm/*` | Sampling temperature (`0`, `0.5`, `1`, `1.5` for `gpt-5.5` with `reasoning_effort=none`; `default` otherwise). |
| `reasoning_effort` | `data/llm/*` | Reasoning tier (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `default`). |
| `repetition` | `data/llm/*` | Independent generation iteration number (`1` to `5`). |
| `description` | `*_descriptions.*` | Full text description (preprocessed in `moscow_llm_descriptions.xlsx`/`.csv`; unmodified original in `moscow_llm_descriptions_original_raw.xlsx`). |
| `place_names` | `*_descriptions.*` | Semicolon-separated sorted list of unique cleaned and normalized Moscow place names extracted from that text. |
| `named_entities` | `*_descriptions.*` | Semicolon-separated sorted list of unique cleaned and normalized non-geographic named entities extracted from that text. |
| `place_name` / `named_entity` | `*_place_names.csv`, `*_named_entities.csv` | Standardized canonical entity name (strictly **0 overlap** between place names and named entities). |
| `raw_place_name` / `raw_entity_name` | `*_place_names.csv`, `*_named_entities.csv` | Surface form matched in the source text prior to normalization. |
| `entity_type` | `*_place_names.csv`, `*_named_entities.csv` | Semantic category assigned during extraction (e.g., `park`, `metro station`, `district`, `company/app`, `cultural tradition`). |
| `occurrences` | `*_place_names.csv`, `*_named_entities.csv` | Regex-verified mention count within that description/source (used as frequency weights for KDE). |
| `latitude`, `longitude` | `*_place_names.csv` | WGS84 (`EPSG:4326`) coordinates grounded via OSM Nominatim or Wikipedia GeoData API (empty/null if outside Moscow bounds or unresolved). |
| `in_moscow_boundary` | `*_place_names.csv` | Boolean flag (`True` if coordinates fall strictly within Moscow bounds `55.48–56.02°N, 37.15–37.97°E`). |
| `in_mandatory_kde_112` | `moscow_llm_place_names.csv` | Boolean flag (`True` for the 560 runs powering the 112 mandatory LLM KDE maps: 4 `gpt-5.5` temperatures + 3 models at `medium` reasoning). |
| `geocode_source` | `*_place_names.csv` | Provenance of each coordinate (`Nominatim` or `Wikipedia GeoData`). |
| `source_id` / `source_label` | `data/human/*` | Filename (`source_id`) and concise display label (`source_label`) of each individual human source. |

### 4.2 Configuration Abbreviations Used in Figures & Matrices
- `T=0`, `T=0.5`, `T=1.0`, `T=1.5`: `gpt-5.5` temperature sweep (`reasoning_effort=none`).
- `R=min`, `R=low`, `R=med`, `R=high`, `R=xhigh`: reasoning effort tiers (`minimal`, `low`, `medium`, `high`, `xhigh`).

---

## 5. Methodology & Important Analytical Notes

1. **Preprocessing:** Raw LLM texts were cleaned in a separate preprocessed copy to strip Markdown formatting (`**`, `#`), LaTeX math wrappers, and Perplexity Sonar citation brackets (`[1]`) while preserving the raw workbook untouched. Human web texts were stripped of navigation/footer boilerplate into `preprocessed_texts/`.
2. **Place & Named-Entity Extraction:** Extracted consistently using `gpt-5.5` with medium reasoning for the first 800 place name rows and no reasoning for the rest. Every mention was regex-verified against its source text to obtain exact `occurrences`, spelling/casing variants were unified, and geographic places were strictly separated from non-geographic named entities (`0` shared terms across `910` LLM places / `4,165` LLM named entities and `569` human places / `1,355` human named entities).
3. **Geocoding & Spatial Signature (KDE):** Coordinates were grounded exclusively via bounded OpenStreetMap Nominatim and Wikipedia GeoData API (zero guessed/hardcoded coordinates). Gaussian KDE maps (`1,400 m` bandwidth in `EPSG:3857`) are **frequency-weighted by `occurrences`** (`112` mandatory LLM maps + `20` individual human-source maps + `1` overall human baseline map).
4. **Semantic Signature & AI–Human Alignment:**
   - **Jaccard Similarity:** Strictly **unweighted** (`|S1 ∩ S2| / |S1 ∪ S2|`, presence/absence of unique entities). LLM within-perspective consistency averages all 10 iteration pairs; AI–human cells average the 5 LLM iterations against each individual human source.
   - **Cosine Similarity:** Computed on unit-normalized OpenAI **`text-embedding-3-large`** (`3,072d`) embeddings (`cl100k_base` `8,000`-token weighted chunk averaging for long human wiki pages).

### 5.1 Distinguishing Zero Jaccard Values (Disjoint Sets vs. Empty Sets)
A Jaccard score of `0.00` can arise either when **both sets are non-empty with zero shared entities** (`disjoint_nonempty`) or when **one or both sets contain zero identified entities** (`one_set_empty` / `both_sets_empty`). To avoid misinterpretation:
- **Empty Human Sources:**
  - **Place Names (`0` extracted):** `Discover Russia` (98-word generic intro with no named landmarks) and `Mos.ru (Longevity)` (focuses on city-wide senior programs without specific street/park names). Hence `20` of `22` human sources have individual KDE maps.
  - **Named Entities (`0` extracted):** `Discover Russia`, `Reddit 1 (Central)`, and `Reddit 4 (Budget Rent)` (the two Reddit threads consist almost exclusively of district and metro-station names).
- **Empty LLM Descriptions:** `0 / 1,440` LLM descriptions have empty place sets; `57 / 1,440` short/low-reasoning LLM descriptions have `0` non-geographic named entities.
- **How This Repository Distinguishes Them:**
  - In `results/semantic_signature/human/`, pairs where **both sets are empty (`0/0`)** are stored as `NaN` (`N/A` grey cells on the heatmaps) rather than `1.00` or `0.00`, and companion `*_pair_status_22x22.csv` matrices classify every pair (`Place Names` off-diagonal pairs: `119` positive overlap, `71` disjoint non-empty, `40` one empty, `1` both empty; `Named Entities` off-diagonal pairs: `94` positive overlap, `77` disjoint non-empty, `57` one empty, `3` both empty).
  - Companion diagnostic tables are also provided in `results/semantic_signature/llm/cross_perspective_jaccard_index/llm_jaccard_zero_and_empty_set_diagnostics.csv` and `results/semantic_signature/llm_human/jaccard_index/zero_value_diagnostics/llm_human_jaccard_zero_breakdown.csv`.

---

## 6. License & References

- **License:** Processed datasets, metadata tables, and visualizations created for this project are shared under **CC BY 4.0**; supporting scripts are under the **MIT License** (see [LICENSE](LICENSE)). Third-party human web articles and Reddit discussions remain subject to their original source licenses and are included strictly for non-commercial academic research.
- **Reference Methodology:** Karimi, M., et al. (2026). *One City, Many Representations: Perspective-Driven Urban Space in Foundation Models* (COSIT 2026, Vienna case study).
