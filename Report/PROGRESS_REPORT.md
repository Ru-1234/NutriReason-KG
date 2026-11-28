# NutriReason - Progress Report (Iteration 1 + Iteration 2 status)

Team: krr-08-nutrireason | Course: AI-3001 Knowledge Representation & Reasoning | Instructor: Ms. Mehreen Javaid

## 0. Team

| Member | Roll no. | GitHub username |
|---|---|---|
| Muhammad Zamin | 24i-0002 | `zamin-muhammad` |
| Romaisa | 24i-0061 | `Ru-1234` |
| Maham Anjum | 24i-0053 | `mahamanjum99` |

---

# PART A - ITERATION 1 (Knowledge Graph Construction & Symbolic Reasoning)

## A1. Completed work
- **Competency questions:** 14 CQs and a CQ-to-KG mapping table. Coverage: 7 multi-hop, 9 inference, 7 aggregation/filtering and 5 LLM-difficult questions (most CQs belong to more than one category).
- **Ontology (T-Box):** 12 core classes (plus allergen and condition subclasses and 3 inferred classes), 11 object properties, 5 datatype properties and reasoning constructs RC1-RC6 (subclass hierarchy, hasValue restriction, transitive property, inverse properties, property chain, and rules R1-R5). File: `Ontology/nutrireason_tbox.ttl`, viewed in Protege.
- **RDF knowledge graph (A-Box):** built by `build_kg.py` from D1-D4 (see A3). File: `RDF_Knowledge_Graph/abox.ttl`. Total triples: 42,424 (T-Box + A-Box; `abox.ttl` alone: 42,027). Confirmed in GraphDB 11.5.1 after the Iteration 2 reload (`Results/00_import_count.png`); matches the offline rdflib check.
- **GraphDB:** graph loaded into the `nutrireason` repository (reloaded with the cleaned KG in Iteration 2, ruleset "No inference" so all inferred triples come from our rules); visual graph screenshots in `Visualization/`.
- **Rules:** `rules_graphdb.ru` (SPARQL equivalents of R1-R5) run in GraphDB: +7,609 inferred triples, 50,033 total (confirmed in GraphDB, `Results/03_import_count_AFTER_rules_executed.png`; Iteration 1 was +7,673 before the allergen clean-up, see B2).
- **SPARQL:** 14 queries (CQ1-CQ14), 3 inference demos (INF1-INF3) and a sanity query; outputs in `Results/`.

## A2. SPARQL feature coverage
| Required feature | Where |
|---|---|
| Basic graph patterns | CQ4, CQ5, CQ9 |
| FILTER | CQ2, CQ6, CQ9, CQ12, CQ13 |
| OPTIONAL | CQ9, CQ13 |
| UNION | CQ1, CQ2 (via binds), CQ8, 00_sanity_check |
| Aggregation (COUNT/AVG/GROUP BY) | CQ4, CQ5, CQ11, CQ6 (MAX, GROUP_CONCAT) |
| Multi-hop traversal | CQ1, CQ6, CQ8, CQ12, CQ14 |
| Property paths | CQ7 (`partOfCategory+`), CQ1 (`rdfs:subClassOf*`), CQ8 (`hasIngredient/containsAllergen`) |
| Inference-dependent | CQ1, CQ3, CQ8, CQ10, CQ12, CQ14, INF1-3 (0 rows before the rules run) |

## A3. Data cleaning / transformation (`build_kg.py`)
Full description: `Report/DATA_PIPELINE.md`.
- All CSVs read as text; headers and cells trimmed, whitespace collapsed, exact duplicate rows dropped.
- **D3 (USDA):** rows with missing or negative Calories/Sodium/Sugar removed; duplicate IDs and duplicate names removed; decimals normalised to 2 places (`xsd:decimal`). 5,140 of 7,058 rows kept.
- **D1:** rows without Food or Group dropped; plurals folded (almonds -> almond); allergen keys matched from the food name first, then from the Allergy label; Group -> Type -> Class chain linked with `partOfCategory`. Labels that are not food allergens are skipped (added in Iteration 2).
- **D2:** one `nr:Dish` per product (259 dishes); ingredients from Main Ingredient / Sweetener / Fat-Oil / Seasoning; an ingredient reuses the USDA food node when the match is unique, otherwise a new `ing:` node (averaged nutrients if several USDA matches); allergens not explained by any ingredient are asserted on the dish.
- **D4:** five rules -> `nr:DietaryRule` nodes with threshold, action and guideline source.

## A4. URI design
- **Vocabulary (T-Box, hash namespace):** `http://example.org/nutrireason#` (prefix `nr:`), e.g. `nr:unsafeFor`, `nr:Hypertension`.
- **Instances (A-Box, slash namespace):** `http://example.org/nutrireason/resource/<kind>/<slug>` with kinds `food, dish, ingredient, group, type, class, allergen, rule`.
- **Slug:** lower-case ASCII with underscores (`Almond Cookies` -> `dish/almond_cookies`). Slugs are readable, stable and have no spaces. Schema and data are kept apart, and the same label in different kinds never clashes (`group/dairy` vs `type/dairy`).

## A5. Incomplete work at the Iteration 1 deadline
- Non-allergen labels from D1 were still in the graph (fixed in Iteration 2, see B2).
- `GlutenAllergen` was not linked to any condition and this was not documented (documented in Iteration 2).

## A6. Issues faced
- The D1 `Allergy` column also contains labels that are not food allergens (Sugar, Insulin, Thyroid, Ochratoxin, Aquagenic Urticaria, Hypersensitivity). In Iteration 1 they became `nr:Allergen` nodes and showed up in CQ11. **Fixed in Iteration 2** (see B2).
- D1 groups some poultry under "Offal"; the group label is taken as given.
- OWL is open-world: "safe" is implemented with `FILTER NOT EXISTS` and only trusted for foods that have a D1 group (CQ3, CQ10).
- GraphDB does not run SWRL, so R1-R5 are re-implemented as SPARQL INSERT rules.
- R5 makes every dish with table salt unsafe for hypertension (salt has 38,758 mg sodium per 100 g, although dishes use little of it), so CQ6 is dominated by salt.

## A7. Iteration 1 member contributions
| Member | GitHub | Tasks | Deliverables | Representative commits |
|---|---|---|---|---|
| Muhammad Zamin | `zamin-muhammad` | Finalised the 14 competency questions and checked category coverage (multi-hop, inference, aggregation/filtering, LLM-difficult); prepared the CQ-to-KG mapping table; coordinated with Romaisa and Maham so every CQ is answerable from the KG; dataset selection | Competency_Questions.pdf, CQ_to_KG_Mapping.pdf | (submitted as PDFs, not committed) |
| Romaisa | `Ru-1234` | Ontology design in Protege (classes, object/datatype properties, domain/range, subclasses, T-Box/A-Box split, reasoning constructs RC1-RC6); data cleaning; RDF transformation (`build_kg.py`); URI design | `nutrireason_tbox.ttl`, `abox.ttl`, cleaned datasets, `DATA_PIPELINE.md` (transformation + URI design) | `35d482f` datasets + build_kg.py; `2023cff` ontology + A-Box; `f2babb7` report docs + Protege screenshots; `4983e0e` plural-stripping fix, nut keywords, rule order; `e78fb1e` README |
| Maham Anjum | `mahamanjum99` | GraphDB repository, import and 500+ triple check, graph visualisation; 14 SPARQL queries covering all required features; 3 symbolic inference examples (explicit facts -> rule -> inferred fact) | GraphDB screenshots, visualisation, `.rq` queries, query results, `INFERENCE_EXAMPLES.md` | `5d31592` SPARQL CQ1-CQ14 + inference demos; `97edcb2` GraphDB results, inference screenshots, visual graph |

---

# PART B - ITERATION 2 (Modern KG Reasoning & KG-Grounded LLM) - current status

## B1. Planned work division
| Member | Assigned part |
|---|---|
| Romaisa | Modern KG reasoning (Option A: link prediction with KG embeddings) + Iteration 1 fixes |
| Maham | KG retrieval layer (entity linking, SPARQL templates, explicit/inferred tags, insufficient-evidence detection) + GraphDB reload |
| Zamin | LLM application + UI + 10-CQ evaluation + explainability examples |

## B2. Completed so far
**Iteration 1 fixes (Romaisa):**
- `build_kg.py` now skips D1 labels that are not food allergens (`NON_ALLERGEN_LABELS`: Sugar, Insulin, Thyroid, Ochratoxin, Aquagenic Urticaria, Hypersensitivity, and a bare "Allergy"). This affected 18 D1 foods and removed 64 incorrect inferred triples (7,673 -> 7,609).
- Fixed a naming bug that shortened "Oral Allergy Syndrome" to "Oral Syndrome", and could create an empty allergen URI from a bare "Allergy" label.
- Documented in the T-Box why `GlutenAllergen` triggers no condition (scope is four conditions; D4 has no gluten rule).
- Rebuilt `abox.ttl` (42,027 triples) and `inferred.ttl`, re-ran all 18 queries, and updated `README.md`, `DATA_PIPELINE.md`, `INFERENCE_EXAMPLES.md` and this report. CQ11 now lists only real allergens (Dairy 137, Wheat/Gluten 59, Chicken 44, ...).

**GraphDB reload with the cleaned KG (Maham):**
- Recreated the `nutrireason` repository in GraphDB 11.5.1 (ruleset "No inference"), imported the updated T-Box + A-Box and confirmed **42,424** triples; ran `rules_graphdb.ru` and confirmed **50,033** (+7,609), the same as the offline rdflib check.
- Sanity query after the rules: Food 5,235, Dish 259, Ingredient 239, FoodGroup 33, DietaryRule 5, Allergen 37, unsafeFor 2,071, HighSodiumFood 902, HighSugarFood 669, LowSugarFood 3,602 (matches `Results/00_sanity_check.csv`).
- Re-ran CQ1-CQ14 and INF1-INF3 in GraphDB; results match the CSVs in `Results/` (CQ11: Dairy 137, Wheat/Gluten 59, Chicken 44, no "Sugar"). CQ1 returns 0 rows before the rules run.
- Retook all screenshots (import count, sanity before/after, CQ1 before rules, rules executed, CQ1-CQ14, INF1-INF3) and the visual graph (Chicken Satay -> Peanut butter -> Peanut -> Nut allergy). No `.rq` file needed changes: the queries are unchanged, only the data changed.

**Retrieval layer (Maham):**
- Added `evaluation/check_routes.py`: one line per question (route type, sufficient, number of facts, a hash of all retrieved facts and paths, linked entities) for the 10 evaluation CQs and 12 extra questions, without calling the LLM. Run before and after every retriever change; the 10 CQ lines must stay identical (`evaluation/results/routes_before.txt`, `routes_after.txt`).
- **Fix A (unknown dish/food):** "Can I eat dragon fruit curry if I have a nut allergy?" was `sufficient = True` (the word "fruit" linked the food group, 35 unrelated nut-allergy facts were retrieved); "Is unicorn stew ok for hypertension?" returned the 12 saltiest foods. New route `unknown_item`: when content words stay unexplained and no dish/food/ingredient/allergen is linked, the retriever returns no facts, `sufficient = False`, and a reason naming the unmatched words. Now X1-X4 are insufficient.
- **Fix B (sugar above the limit):** "Which foods have sugar above the diabetes limit?" returned the profile of the ingredient Sugar. New route `above_limit`: threshold read from the rule node (22.5 g sugar / 600 mg sodium), count of all foods above it (669 for sugar), the 15 highest with exact values, `unsafeFor` links and the rule -> ADA guideline chain.
- With a fixed hash seed, all 10 CQ lines are identical before and after the fixes. Write-up: `Report/RETRIEVAL.md`.

**First working version of the full pipeline (committed by Zamin):**
- `reasoning/materialize.py` keeps rule-inferred triples in a separate `inferred.ttl`. `reasoning/link_prediction.py` runs TransE and RotatE (PyKEEN) against a popularity baseline: Exp 1 hides 15% of `containsAllergen` links on the explicit graph; Exp 2 hides 15% of `unsafeFor` links on the materialised graph. Predictions are labelled "PREDICTION (not a fact)".
- `retrieval/retriever.py`: entity linking, SPARQL templates, explicit/inferred tags, insufficient-evidence flag.
- `app/llm.py` (Groq, `openai/gpt-oss-120b`, temperature 0) and `app/streamlit_app.py`.
- `evaluation/run_eval.py`, `unseen_check.py`, `explainability.py`, `manual_review.md`, and the report builder.

**Link prediction (Romaisa):**
- Re-ran `reasoning/link_prediction.py` (TransE, RotatE, popularity baseline; 3 random seeds, 200 epochs, embedding dimension 100) on the cleaned KG. The earlier numbers are kept in `reasoning/results/metrics_before_kg_fix.md` for comparison.
- **Fixed bug B1 (type-constrained prediction).** The old sample predictions ranked every entity, so most top-1 "predictions" were the food itself (TransE gives every food the same score for itself, −‖r‖), a food group, or a class. The new `candidate_tails()` allows only instances of the relation's `rdfs:range` class: the 45 allergens or the 4 health conditions. The head itself and links already in training are excluded. Sample predictions now come from both TransE and RotatE. After the fix, no row predicts the head itself. For RotatE the hidden allergen is at rank 1 for 16 of 20 test foods and in the top 3 for all 20.
- **Added type-constrained metrics** next to the original ones (the original rows are unchanged). The popularity baseline already ranks only real allergens/conditions, so this is the fair comparison.
- **Analysed Experiment 2** (`reasoning/exp2_analysis.py`, `Report/LINK_PREDICTION.md` section 7). All 2,071 `unsafeFor` links are rule-derived, and each is explained by another triple in the same graph. For 1,571 of them (76%), a `HighSugarFood`/`HighSodiumFood` type triple stays in training. Random guessing among the 4 conditions already gives MRR 0.544.
- **Exp 3: real KG completion** (`reasoning/exp3_completion.py`). RotatE was trained on the whole explicit graph and suggested allergens for the 289 foods that have no allergen but do have another link (food group, ingredients, dishes). The 10 most confident predictions were checked by hand: 3 plausible, 6 unsure, 1 not plausible. All 10 are group analogies (e.g. radish/turnip/watercress → Cruciferous; artichoke/chicory → LTP, copied from lettuce). None of the 289 top-1 scores reaches the median score of known allergen links (−8.92 best vs −7.01 median), so these are weak suggestions. They are labelled PREDICTION and never added to the KG.
- `Report/LINK_PREDICTION.md`: how the code works (every function, TransE vs RotatE, filtered ranking, MRR/Hits@k), the B1 fix, the Exp 2 analysis and Exp 3. This is the draft of the report section.

| Experiment | Model | MRR all entities (mean ± std) | MRR type-constrained | Hits@1 | Hits@3 | Hits@10 |
|---|---|---|---|---|---|---|
| Exp 1 `containsAllergen` (explicit graph, 148 test links) | RotatE | **0.612 ± 0.017** | **0.852 ± 0.014** | 0.329 | 0.899 | 0.966 |
| | TransE | 0.315 ± 0.013 | 0.618 ± 0.021 | 0.059 | 0.518 | 0.750 |
| | Popularity baseline | 0.420 ± 0.052 | 0.420 ± 0.052 | 0.259 | 0.489 | 0.793 |
| Exp 2 `unsafeFor` (materialised graph, 310 test links) | RotatE | 0.662 ± 0.037 | **0.994 ± 0.006** | 0.376 | 0.999 | 1.000 |
| | TransE | 0.535 ± 0.027 | 0.959 ± 0.008 | 0.189 | 0.871 | 0.942 |
| | Popularity baseline | **0.731 ± 0.015** | 0.731 ± 0.015 | 0.510 | 0.986 | 1.000 |

Hits@k columns are for ranking against all entities. Random-guess MRR (type-constrained): Exp 1 0.098, Exp 2 0.544.

Before vs after the KG clean-up (MRR, all entities): Exp 1 RotatE 0.602 -> 0.612, TransE 0.303 -> 0.315; Exp 2 RotatE 0.566 -> 0.662, TransE 0.521 -> 0.535. RotatE clearly beats the baseline in Exp 1 in both evaluations (0.612 vs 0.420; type-constrained 0.852 vs 0.420).

10-CQ evaluation: LLM only 0/10 correct, KG-grounded 10/10. Answers with unsupported claims: 9/10 vs 1/10. This is a development-set score, because the same CQs were used to debug the retriever (see `evaluation/manual_review.md`).

## B3. Known issues
- **Exp 2 is a negative result (analysed, kept in the report).** Against all entities, the baseline has the best MRR (0.731 vs 0.662). That comparison was unequal: the baseline effectively ranks among 4 conditions, while the models rank among all 5,871 entities. Type-constrained, the models are near-perfect (RotatE 0.994), but only because the links are produced by our own rules and leak through `HighSugarFood`/`HighSodiumFood` type triples. So Exp 2 does not show that embeddings find new knowledge. For `unsafeFor`, symbolic rules are the right tool. Possible redesign (not done): remove the type triples and R5 links from training.
- **TransE Hits@1 = 0.059 in Exp 1 (below the baseline):** TransE struggles with many-to-one and one-to-many relations (many foods -> one allergen, one food -> several allergens). RotatE handles these better. RotatE also uses a stronger loss (self-adversarial sampling), so part of the gap may come from the training setup.
- **Stale numbers (resolved):** the 10-CQ evaluation, unseen check and explainability examples were re-run on the cleaned KG (`0c988dd`, `692e062`; CQ11 expected answer no longer lists Sugar) and the PDF was rebuilt (`8c8e149`).
- **Retrieval output depends on the Python hash seed:** a few templates take example rows from SPARQL queries without `ORDER BY` (e.g. the first ingredient of a dish, `LIMIT 5`), and rdflib returns such rows in an order that changes between Python processes. Two runs of the same code can therefore send slightly different example facts to the LLM (same route, same counts). `check_routes.py`, `run_eval.py` and `explainability.py` now fix `PYTHONHASHSEED=0` (`d382b5c`, `0c988dd`).
- **Workload:** the first versions of all three Iteration 2 components were committed from one account in a single session. Each member is taking ownership of their assigned part and committing their own improvements before the deadline (brief §6.2, §7).

## B4. Remaining work
| Task | Owner | Status |
|---|---|---|
| Re-run `link_prediction.py` on the fixed KG; update metrics and predictions | Romaisa | Done |
| Fix B1 (type-constrained predictions) and add type-constrained metrics | Romaisa | Done |
| Analyse Exp 2 (negative result) | Romaisa | Done |
| Exp 3: real KG completion (predict allergens for foods that have none, check the top 10 by hand, label as PREDICTION) | Romaisa | Done |
| Write the "Modern KG reasoning" report section with citations (Bordes et al. 2013 TransE; Sun et al. 2019 RotatE; Ali et al. 2021 PyKEEN; Rossi et al. 2021) | Romaisa | Done (`Report/LINK_PREDICTION.md`, report Section 6) |
| Reload GraphDB with the updated T-Box/A-Box and rules; fresh screenshots | Maham | Done |
| Retrieval regression check (`check_routes.py`); Fix A (unknown dish/food -> insufficient); Fix B (sugar-above-limit list route); retrieval report section (`Report/RETRIEVAL.md`) | Maham | Done |
| `evaluation/retrieval_failures.md`; safe-for ranking (lowest sugar first) | Maham | Not done (optional improvement) |
| Re-run the 10-CQ evaluation and explainability examples on the fixed KG; update the comparison table | Zamin | Done (`0c988dd`, `692e062`) |
| 3-5 minute demo video (stored externally) | All | Done ([Google Drive](https://drive.google.com/file/d/1Mpqh_K3ebIQO9KjlcuHim3WxUbskyMRz/view?usp=sharing), `DEMO.md`) |
| Final consolidated PDF, contribution table with commit links, final commit hash, instructor repo access | All | Done (`Report/NutriReason_KG_Report.pdf`) |

## B5. Iteration 2 member contributions
| Member | GitHub | Work done | Representative commits |
|---|---|---|---|
| Romaisa | `Ru-1234` | Iteration 1 KG fixes (non-allergen labels, naming bug, gluten scope); rebuilt KG and inferred graph; re-ran queries; updated docs and this report; re-ran link prediction on the cleaned KG with before/after comparison; fixed B1 (type-constrained predictions) and added type-constrained metrics; wrote how-it-works note; analysed Exp 2; Exp 3 KG completion with manual check | `c4f7f35` KG fix + rebuilt A-Box, inferred graph and query results; `a0f5c60` docs + progress report; `0e680d0` link prediction re-run; `7fc2577` B1 fix + type-constrained metrics + how-it-works note; `54b49e7` Exp 2 analysis + Exp 3 KG completion; `c10cc04` demo video link |
| Muhammad Zamin | `zamin-muhammad` | First version of the link prediction, retrieval, LLM app, evaluation and report builder (AI-assisted) | `928916c` link prediction + materialisation; `10ce4f4` retrieval layer; `1f5e592` LLM client + Streamlit app; `1fc1f50` 10-CQ evaluation + explainability; `fa870c4` README + report builder; `b0724ea` report PDF; Iteration 2: `0c988dd` evaluation fixes (B3, B7, hash seed), `692e062` re-run on cleaned KG, `99e7c20` app screenshot, `5aa754d` merged report, `8c8e149` rebuilt PDF |
| Maham Anjum | `mahamanjum99` | Reloaded GraphDB with the cleaned KG, confirmed triple counts (42,424 -> 50,033), re-ran all 18 queries and retook all GraphDB screenshots and the visual graph; updated `INFERENCE_EXAMPLES.md` and this report; retrieval regression check (`check_routes.py`), Fix A (unknown dish/food -> insufficient evidence), Fix B (sugar-above-limit route), `Report/RETRIEVAL.md` | `28074ee` GraphDB reload + screenshots; `633d428` GraphDB counts in docs; `09b710d` check_routes.py baseline; `4ed7469` Fix A + Fix B; `d382b5c` fixed hash seed, before/after re-check; `380a18c` RETRIEVAL.md; `ce6b0e8` retrieval progress in this report |
