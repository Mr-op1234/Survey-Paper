# Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design (or: How I Learned to Start Worrying About Prompt Formatting)
**Authors / Venue / Year / Identifier:** Melanie Sclar, Yejin Choi, Yulia Tsvetkov, Alane Suhr / ICLR 2024 (conference paper) / 2024 / arXiv:2310.11324v2 [cs.CL]
**Pages read:** 29 of 29 (read all pages, including appendices, limitations and references, with figures and tables viewed as images)

## 1. One-paragraph overview
The paper shows that open-source LLMs (LLaMA-2 7B/13B/70B, Falcon-7B and 7B-Instruct) and GPT-3.5 are highly sensitive to meaning-preserving changes in prompt formatting (separators, spacing, casing, item enumeration), even with few-shot examples, larger models or instruction tuning. It defines a grammar of plausible prompt formats and an equivalence between them, measures the "performance spread" across formats, and proposes FORMATSPREAD, a Bayesian-optimization (Thompson sampling / UCB bandit) procedure that estimates the spread under a fixed evaluation budget without model weights. It also provides analyses of which atomic formatting features matter, whether formats transfer across models, and whether format embeddings are identifiable.

## 2. Problem and motivation
Prompt design choices are usually not reported, and results are compared using one arbitrarily chosen format. The authors argue that formatting variance can be large enough to confound model comparisons and to change conclusions (e.g., which model is better), so performance should be reported as a range over plausible formats. Figure 1 gives the motivating example: a 1-shot LLaMA-2-7B on a StereoSet-based task (task280) ranges from 0.036 to 0.804 accuracy across small formatting edits.

## 3. Method / approach
- **Grammar (Sec. 3.1, App. A.2):** Formats are finite compositions of rule applications B0 (text), B0' (descriptor with casing), B1 (descriptor, separator, text), B2(n) (concatenation of n fields with a space) and B3(n) (enumeration with item formatting). Constants come from sets S1 (separators), S2 (spaces), C (spaces), F_casing and F_item (enumeration numbering and wrappers, e.g. A/B, I/II, [A]). Contextual restrictions (App. A.3) prevent unnatural combinations such as newlines inside a field. Two formats are equivalent if they share the same rule structure, descriptors and sub-elements.
- **Spread (Sec. 3.2):** For formats p1..pn and metric m, spread = max_i m(p_i, D) - min_i m(p_i, D). Accuracy is the main metric.
- **FORMATSPREAD (Sec. 3.2, 4.5):** Multi-armed bandit over formats. Phase 1 uses Thompson sampling (Beta posteriors per arm, with informative priors Beta(max(beta*x/(1-x), 1.1), 5), where x is the original format's accuracy) to find the best format using budget E/2; phase 2 searches for the worst format using the first phase's counts as priors. UCB (c=2) and naive sampling are baselines.
- **Feature analysis (Sec. 4.3-4.4):** Per-constant distribution comparisons (boxplots, weak and strong differences); format identification from the top-100 principal components of the last-layer prompt embedding via XGBoost.

## 4. Experimental setup
- **Models:** LLaMA-2-7B, 13B, 70B (70B in 4-bit quantization for the spread experiments), Falcon-7B, Falcon-7B-Instruct, GPT-3.5-Turbo (prefix-matching only; logits not accessible).
- **Data:** 53 classification tasks from Super-NaturalInstructions (19 multiple-choice, 34 classification), each with 1,000 evaluation samples; few-shot examples fixed per task (1-shot and 5-shot).
- **Metrics:** Exact prefix matching and probability (option) ranking accuracy.
- **Format sampling:** 10 random formats per task for the main analysis; 500 formats on 250 samples for the atomic-change and feature analyses on 31 tasks; 320 formats for FORMATSPREAD.
- **Extra experiments:** 10 Instruction Induction tasks (generation, exact match); 17 sentence-level generation tasks scored with ROUGE-L and BERTScore (Appendix/Sec. 4.6).

## 5. Key results
- **Spread (Sec. 4.2, Fig. 3):** Median spread 7.5 accuracy points across formats; 20% of tasks have spread at least 15 points for all LLaMA-2 settings and at least 9 points for all Falcon settings; some tasks exceed 70 points.
- **Model comparisons reverse (Sec. 4.2, Fig. 4):** LLaMA-2-13B vs -70B and LLaMA-2-7B vs Falcon-7B reverse order by at least 0.02 with probability about 0.14; 76% and 47% of such comparisons are statistically significant (p < 0.05, McNemar tests, 1,000 samples).
- **Formats do not transfer (Table 3):** Relative ordering preserved across models only 55.9-61.1% of the time (chance is 50%).
- **Atomic changes (Table 2, Fig. 6):** 24% of atomic changes shift exact-prefix accuracy by at least 5 points (11% under probability ranking). Example: task280 goes from 0.043 to 0.826 by a single constant change.
- **Feature contributions (Table 1):** Separators S1 (strong differences in 22% of tasks) and enumeration numbering F_item2 (45% weak, 10% strong differences) matter most; S2 and F_casing differ least.
- **Non-monotonicity (Sec. 4.3):** Only 32.4% (multiple-choice) and 33.6% (other) of atomic-change triples are monotonic, against 33.3% for random shuffling; local search is therefore weakly motivated.
- **Identifiability (Sec. 4.4):** A classifier on the top-100 PCs of a 4,096-dim prompt embedding reaches at least 0.98 format accuracy for all 31 tasks. Top-2 PCs correlate with spread (r-values 0.424 for 1-shot and 0.555 for 5-shot).
- **Degeneration (Table 5):** Correlation between exact-prefix accuracy and centered mass (non-degenerate outputs) is 0.64-0.96, so format choice also changes whether models answer validly.
- **FORMATSPREAD efficiency (Sec. 4.5, Fig. 9):** With 51,200 evaluations, Thompson sampling is within 1 point of the true spread, naive sampling within 4, and UCB within 11. Intro and Sec. 6 report about 5% of the search space estimates spread within 2 points.
- **Large-model spreads (Fig. 25, Table 6):** Using 40,000 evaluations and 320 formats, LLaMA-2-70B 1-shot median spread 0.171 (mean 0.221); GPT-3.5 median 0.064 (max 0.562). Intro reports GPT-3.5 spread up to 56 points at about 10 USD.

## 6. Figures, diagrams and tables
- **Fig. 1:** Five formatted prompt templates ("Passage: <text> Answer: <text>", modified separator, casing, spacing) placed on a 0-1 accuracy line, showing spread from 0.036 to 0.804.
- **Fig. 2:** Scatter plots of spread for the same task across models (LLaMA-2 7B vs 13B, Falcon 7B vs Instruct) and across 1- vs 5-shot, with regression lines (r up to 0.83).
- **Fig. 3:** Boxplots of spread per model and shot setting; medians around 0.1-0.2.
- **Fig. 4:** Curves of the probability that M is worse than M' by at least d given the format ordering; probabilities fall from about 0.3 to 0 as d grows.
- **Fig. 5:** Accuracy boxplots for separator choices on task1283 (weak vs strong differences).
- **Fig. 6:** Probability of an atomic change causing at least d accuracy difference, for both scoring criteria.
- **Fig. 7:** Cumulative ratio of tasks classifiable at accuracy a from top-k principal components.
- **Fig. 8:** Probability of spread increase when sampling more formats (k1 to k2).
- **Fig. 9:** Distance from true spread vs evaluation budget for Thompson, UCB and naive sampling (Thompson fastest).
- **Fig. 10 (App. A.1):** Parse-tree diagram of a complex format: boxes labelled B0, B1, B2 and B3 over the text, arrows for the space constant, and colour-coded constants (casing, separators, item formatting, space).
- **Fig. 11-24:** Supplementary scatter plots, boxplots and feature-value plots per task (variance by separator, space and enumeration values).
- **Fig. 20:** Histograms of accuracy distributions for 30 tasks, sorted by standard deviation.
- **Fig. 21:** PCA scatter plots of prompt embeddings, with one coloured cluster per format.
- **Fig. 25:** Thompson sampling spread boxplots for LLaMA-2-70B and GPT-3.5 (1- and 5-shot).
- **Table 1:** Number of tasks with weak/strong performance differences per constant set (C, S1, S2, F_item1, F_item2, F_casing).
- **Table 2 / Table 4:** Example atomic format changes with large accuracy changes (prefix matching and probability ranking).
- **Table 3:** Model-pair order preservation (55.9-61.1%).
- **Table 5:** Accuracy vs centered-mass correlations per model.
- **Table 6:** Best and worst formats found by Thompson sampling for LLaMA-2-70B and GPT-3.5.

## 7. Main findings and takeaways
Formatting choices produce large, unpredictable performance spread that persists with scale, few-shot examples and instruction tuning. Format rankings do not transfer across models, so single-format comparisons can mislead. Reporting a spread across plausible formats is recommended, and FORMATSPREAD makes this affordable, including for API-only models.

## 8. Limitations / caveats
- **Author-stated (App. C):** Equivalent formats may be semantically equivalent but not always natural; some constants (e.g., `<sep>`, `::`) are unusual. Parsing ambiguity affects fewer than 20% of cases (manual check of 10 formats on 20 tasks). Evaluation is restricted to classification-style tasks with short inputs. Results are on at most 53 tasks.
- **Own observations:** Spread numbers for many experiments use only 10 sampled formats, so they are lower bounds (the authors say this too). Several results rely on 4-bit quantized LLaMA-2-70B. GPT-3.5 is evaluated with prefix matching only. The probability-ranking and exact-prefix metrics give different magnitudes, so the headline numbers are metric-specific. Some analyses use 250 samples per task, which may not give stable estimates.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **prompt sensitivity** section and the **taxonomy/introduction** (formatting as a semantics-preserving perturbation class), and it is useful for the **metrics** discussion (spread and reversal probability as robustness measures). It also supports the **mitigation/reporting** discussion (report a range over formats). Cite as: Sclar et al. (2024) show that meaning-preserving formatting changes alone can shift LLaMA-2 accuracy by up to 76 points, and they propose FORMATSPREAD to report performance across plausible formats.

## 10. Notable references worth following up
1. Elazar et al. (2021), "Measuring and improving consistency in pretrained language models," TACL: a core consistency reference for paraphrase-based evaluation.
2. Lu et al. (2022), "Fantastically ordered prompts and where to find them": few-shot order sensitivity.
3. Khashabi et al. (2022), "Prompt waywardness": discrete prompt instability.
4. Honovich et al. (2023), "Instruction induction": source of the generation tasks used here.
5. Zhou et al. (2023), "Large language models are human-level prompt engineers": automatic prompt search baseline.
