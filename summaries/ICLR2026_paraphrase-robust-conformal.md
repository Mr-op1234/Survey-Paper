# Paraphrase-Robust Conformal Prediction for Reliable LLM Uncertainty Quantification
**Authors / Venue / Year / Identifier:** Anonymous (double-blind review) / ICLR 2026 submission (under review) / 2026 / No arXiv ID; code link is anonymous (anonymous.4open.science/r/paraphrase_uq-FDD8)
**Pages read:** 29 of 29 (read all pages, including appendices, algorithms, tables and references; figures viewed as images)

## 1. One-paragraph overview
The paper argues that common LLM uncertainty scores (LAC, APS) are not robust to semantically equivalent rewordings of a question, and that they lack distribution-free guarantees when the input is reworded. It proposes "paraphrase-aware" (PA) nonconformity scores: for each question, generate m paraphrases with a local LLM (Qwen2.5-7B-Instruct, m=6), embed them with the LLM's last-token hidden state, map each to a calibrated option distribution with a small MLP proxy, and aggregate the per-option scores (mean, weighted, or worst-case). The PA scores are plugged into split conformal prediction (CP) or quasi-conditional CP (QCCP). On five general MCQA datasets and two medical MCQA datasets, the method holds coverage near the 90% target while producing 2-4x smaller prediction sets than LAC and APS, including under LLM-based rewording.

## 2. Problem and motivation
- LLM token probabilities are often overconfident and miscalibrated. Heuristic measures (entropy, margins, logit ranks) carry no statistical guarantee.
- Conformal prediction gives finite-sample coverage under exchangeability, but exchangeability breaks when test inputs are reworded (Figure 1, Table 1 motivate this).
- Figure 1 shows that a prior, logit-based score on a reworded question gives a larger prediction set {A, B} versus {A} for the original question.

## 3. Method / approach
- **Paraphrase generation:** Qwen2.5-7B-Instruct prompted with "Rephrase the following question in your own words (preserving its meaning)", temperature 1.1; 6 paraphrases per question; duplicates and originals removed (App. D). Appendix B describes a separate reworded-input generator (7 prompt templates, temperature 0.7, top-p 0.9, retry and rule-based fallback, Algorithm 2).
- **Embedding and proxy:** last-layer hidden state at the final token is the LLM embedding E(x). Proxy P_theta is a 2-layer MLP (3584 -> h -> 6, ReLU), trained with L = L_CE + lambda_ECE * L_ECE (soft-binned ECE, 15 bins), Adam, on 23,800 train and 4,200 validation items (Tables 6-9).
- **Three PA scores** (Sec. 3.1), with S_prob = 1 - P(y|E(x)):
  - S_mean(x,y) = (1/m) sum over paraphrases of S_prob(x',y)
  - S_weighted: weights w = exp(-sim(E(x), E(x'))) over paraphrases
  - S_worst(x,y) = max over paraphrases of S_prob(x',y)
- **Calibration:** split CP (global quantile) or QCCP (Gibbs et al. 2025), where thresholds vary by semantic cluster. Clusters come from K-means on all-MiniLM-L6-v2 sentence embeddings with class function phi, and K is chosen by silhouette score.
- **Theory:** Assumption 3.1 (distributional closedness: T(T(x)) =d T(x)) plus Lemma 3.1 and Theorem A.1 give marginal coverage in [1-alpha, 1-alpha+1/(n+1)] for split CP and a QCCP bound. Coverage is shown for normal, fully reworded and semi-reworded settings.
- **Algorithm 1** (Appendix): train proxy on calibration set, then for each test question generate paraphrases, compute S(x,y) for each option, and keep options with S <= the class-specific quantile.

## 4. Experimental setup
- **LLMs:** Qwen2.5-7B-Instruct (main); generalization to Llama-3.1-8B-Instruct and Phi-3-small-8k-Instruct (Table 3); Llama-3.1-8B as paraphrase generator (Table 10-11).
- **Datasets (10,000 MCQA items each, 40/30/30 train/cal/test split):** MMLU (QA), CosmosQA (RC), HellaSwag (CI), HaluDial (DRS), HaluSum (DS) from the LLM-Uncertainty-Benchmark (Ye et al. 2024); MedMCQA and MedQA (medical).
- **Baselines:** LAC (Sadinle et al. 2019) and APS (Romano et al. 2020), both on original-question logits only.
- **Metrics:** Coverage Rate (target 90%, alpha = 0.1) and Set Size (lower is better). Reworded settings: Normal (original test inputs), Full (all inputs reworded), Semi-reworded (calibration on original, test on reworded).
- **Paraphrase quality:** SBERT cosine, BLEU, ROUGE-L (Table 12). For CosmosQA, cosine is about 0.82 (Llama) and 0.75 (Qwen) on original-input paraphrases, and lower on reworded inputs.

## 5. Key results
- **Table 1 (Qwen2.5-7B, split CP, Normal/Full):** PA coverage 89.63/89.23 (QA), 89.77/90.67 (RC), 91.10/90.57 (CI), 90.77/90.77 (DRS), 91.77/90.93 (DS). APS overshoots (95-97%). PA set sizes Full: 2.71, 1.32, 1.97, 2.12, 1.47; LAC Full QA set size 4.79; APS 5.92.
- **Table 2 (semi-reworded):** PA has the smallest sets in all five datasets (split CP set sizes 2.73, 1.21, 2.22, 2.27, 2.06; QCCP 2.71, 1.23, 2.17, 2.28, 2.06). Coverage 83.6-90.1%, with some datasets below target (e.g., DS 83.60).
- **Table 3 (Llama-3.1-8B, MMLU, Full, split CP):** PA coverage 88.53, SS 2.81 (Full 2.59 for Phi-3). Llama LAC SS 5.09 and APS SS 6.00 (Full).
- **Table 4 (medical, split CP, Full):** MedMCQA PA 91.47, SS 3.01; MedQA PA 89.13, SS 4.31. LAC/APS SS 4.4-5.0.
- **Figure 3 / Sec. 5:** proxy raises accuracy (e.g., CI 0.263 -> 0.728, QA 0.287 -> 0.551) and lowers Brier and NLL versus raw logits.
- **Figure 4 and Figure 8:** removing the proxy keeps coverage near 90% but enlarges sets (e.g., QA 3.4 vs 2.2 under split CP).
- **Table 5:** m = 2/4/6 paraphrases; SS falls from 2.42 to 2.25 (marginal, m=6) and coverage rises to 89.63.
- **Figure 6 (MMLU, QCCP, alpha = 0.2/0.05/0.01):** PA tracks the target; at alpha = 0.05, coverage about 95% with SS 2.7.
- **Figure 7 / Table F.10:** Mean score gives the most compact sets (SS about 1.5-1.6); Worst is over-conservative (coverage above 95%, SS about 3.0).
- **Runtime (Table 13):** paraphrase generation dominates (about 2-4.5 s per question); proxy training and PA score calculation are negligible (under 0.2 s and about 0.001 s).

## 6. Figures, diagrams and tables
- **Figure 1:** Two-panel comparison. Left (a, Prior Work): one original question and one reworded question each pass through the LLM to logits and scores; the reworded question gives {A, B} versus {A}. Right (b, Our Framework): original and reworded questions each generate P1-P3 / P1'-P3' paraphrases, each passed through LLM and proxy to score bars, then aggregated to a single invariant set {A}.
- **Figure 2:** Pipeline (numbered 1-6): paraphrases of a question are embedded (pooling), a proxy outputs per-option probabilities, scores are computed, and conditional CP is applied with a class-specific threshold to give the set {Paris}.
- **Figure 3:** Three bar charts (accuracy, Brier, NLL) comparing LLM logits vs MLP proxy across RC, DRS, DS, CI, QA. The proxy is higher on accuracy and lower on Brier and NLL.
- **Figure 4:** Coverage (left) and set size (right) with vs without proxy under QCCP; coverage stays near the dashed 90% line, but set size is larger without the proxy.
- **Figure 5:** Class-conditional coverage per cluster (QCCP) on HellaSwag (left) and HaluDial (right); PA stays nearer 90% than LAC and APS.
- **Figure 6:** Coverage and set size vs alpha on MMLU under QCCP for LAC, APS, PA.
- **Figure 7:** Bars comparing Mean, Weighted and Worst aggregation: coverage (left), set size (right), for split CP and QCCP.
- **Figure 8:** Proxy ablation under split CP (same trend as Figure 4).
- **Figure 9:** Class-level coverage under QCCP for MMLU, CosmosQA and HaluSum (appendix).
- **Figure 10:** Coverage and set size vs alpha on MMLU under split CP (appendix).
- **Table 1-2:** Main coverage and set size tables (Normal / Full / Semi-reworded).
- **Table 3-4:** Cross-LLM (Llama, Phi-3) and medical results.
- **Table 5:** Effect of paraphrase budget m.
- **Tables 6-9:** Hyperparameters (proxy, QCCP, split configuration, datasets).
- **Tables 10-11:** Llama-3.1-8B as paraphrase generator (general and semi-reworded).
- **Tables 12-13:** Paraphrase quality (cosine, BLEU, ROUGE-L) and runtime per stage.
- **Tables 14-16:** Pooling and layer ablation; coverage and set size; score statistics per dataset.
- **Algorithms 1-2:** Paraphrase-robust QCCP procedure; paraphrase generation pipeline.

## 7. Main findings and takeaways
- Holding coverage near 90% while producing the smallest sets is the paper's main claim, supported by Tables 1-4.
- The proxy is needed for compact sets, not for coverage.
- Mean aggregation is the most efficient; Worst is most conservative; Weighted lies between them.
- Paraphrase generator quality affects results (Table 10-11 versus Table 2).

## 8. Limitations / caveats (author-stated and my own observations)
- Author-stated: method is only for finite-label MCQA; extension to free-form generation is future work. Appendix F.11 sketches factuality claims but has no experiments.
- My observations:
  - Table 2 (semi-reworded) shows some coverage below 90% (e.g., DS 83.60, RC 87.03 for PA), which the text describes as "close to 90%".
  - APS and LAC are compared only on original-question logits, so the baselines are weaker than possible reworded-aware baselines.
  - The paper compares against only two CP baselines; it does not compare against the other LLM uncertainty methods in Section 2 because it says they lack CP guarantees.
  - Paraphrase generation is costly (about 2-4.5 s per question) and relies on a local LLM.
  - Several references are duplicates (Quach et al. 2024a and 2024b have the same URL).
  - Only Qwen2.5-7B is used for the main results; the cross-LLM tests are on MMLU and a few datasets.

## 9. Relevance to a survey on paraphrase robustness in LLMs
- **Supports:** uncertainty/calibration (main), metrics (coverage and set size), and mitigation (paraphrase-aware aggregation). It also supports the prompt sensitivity section, since Table 1 and Figure 1 show that rewording changes conformal sets.
- **How to cite:** "Paraphrase-aware conformal prediction (anonymous, ICLR 2026 submission) aggregates proxy-calibrated scores over LLM-generated paraphrases, so that conformal prediction sets stay near 90% coverage and smaller under question rewording." Note that it is under double-blind review and has no arXiv ID.

## 10. Notable references worth following up
1. Gibbs, Cherian and Candes (2025): quasi-conditional CP (QCCP), the core calibration method used.
2. Romano, Sesia and Candes (2020): Adaptive Prediction Sets (APS), a main baseline.
3. Sadinle, Lei and Wasserman (2019): Least Ambiguous Set-valued Classifiers (LAC), a main baseline.
4. Su et al. (2024): "API is enough: conformal prediction for LLMs without logit access" (EMNLP Findings).
5. Ye et al. (2024): Benchmarking LLMs via uncertainty quantification (LLM-Uncertainty-Benchmark), the source of the five general datasets.
