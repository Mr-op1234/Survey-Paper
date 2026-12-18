# Flip-Flop Consistency: Unsupervised Training for Robustness to Prompt Perturbations in LLMs
**Authors / Venue / Year / Identifier:** Parsa Hejabi, Elnaz Rahmati, Alireza S. Ziabari, Morteza Dehghani (University of Southern California). arXiv:2510.14242v2 [cs.CL]. No venue stated. The arXiv stamp on the PDF reads "5 Oct 2026", which conflicts with the 2025 in the file name; the paper itself gives no year.
**Pages read:** 17 of 17 (read all pages, including the references and appendices, with figures and tables inspected as images)

## 1. One-paragraph overview
The paper proposes Flip-Flop Consistency (F2C), an unsupervised fine-tuning method that makes an LLM's answers stable across semantically equivalent prompt templates without gold labels. F2C takes the majority vote across prompt variations as a pseudo-label, applies a cross-entropy loss on that label (Consensus Cross-Entropy, CCE), and adds a representation-alignment loss that pulls non-confident or non-majority variations toward the distribution of the confident majority variations. Experiments use LoRA on two 3B instruct models (Qwen2.5-3B-Instruct and Llama-3.2-3B-Instruct) across 11 classification datasets with PromptSource templates. F2C raises observed agreement, improves mean F1, and reduces F1 variance across prompts, and it generalizes out of domain and to unseen prompt formats.

## 2. Problem and motivation
LLM predictions can shift sharply under surface-level prompt changes (formatting, casing, separators, paraphrase, option order), which can change reported accuracy by large margins. Prior work reports ranges rather than point estimates, or proposes consistency metrics, but the authors note that few methods actually improve consistency within the model. Prior training-based approaches need labels (SFT), add inference overhead (prompt search, A2C), or hurt performance (swarm distillation, Zhou et al. 2022). The gap the authors target is improving consistency without supervision and without sacrificing task performance.

## 3. Method / approach
- **Setup:** V templates r_v preserve meaning. Per-variation label log-likelihood LL_i[v,c] is length-normalized over answer tokens (Eq. 13). Distribution pi = softmax over labels (Eq. 14); per-variation prediction y_hat = argmax (Eq. 3).
- **Consensus label:** vote counts n_ic (Eq. 4); strict majority c* requires n > V/2 (Eq. 5). Otherwise the example is skipped.
- **CCE loss:** average negative log-likelihood of c* across all variations, applied only when a strict majority exists, weighted by lambda_CCE (Eqs. 6-7).
- **Algorithm 1 (CC/NC split):** margin m_v = LL[v,c*] minus the best non-consensus LL. Case 1: no strict majority, no loss. Case 2: unanimous and median margin >= tau_unanimous (CC = all variations, NC empty). Case 3: split vote; CC = top-k majority voters (k = min(k_max, V-1)), NC = the rest.
- **Loss (Eq. 10):** Case 1: 0. Case 2: L_CCE + L_jsd, where L_jsd = beta_jsd * JSD over CC distributions (Eq. 8). Case 3: L_CCE + L_jsd + L_flip. L_flip = w_flip * mean over NC of KL(q_s || mean of CC) (Eq. 9). w_flip = f_min + (f_max - f_min) * sigmoid(Delta / t), where Delta is the gap in consensus-label log-likelihood between CC and NC.
- **Metrics:** Raw observed agreement P_o = average of P_i, with P_i = (1/(V(V-1))) sum_c n_ic(n_ic-1) (Eq. 11). Mean F1 across variations and sigma_F1 (std dev of F1 across variations) are also reported. Cohen's kappa is omitted because of the prevalence/bias paradox.

## 4. Experimental setup
- **Models:** Qwen2.5-3B-Instruct (main), Llama-3.2-3B-Instruct (replication). LoRA r=16, alpha=32, dropout 0.05, bf16. Trained on Hugging Face transformers and peft.
- **Datasets (11):** ANLI R1/R2/R3, CB, RTE, COPA, HellaSwag, StoryCloze, WSC, WinoGrande, WiC. Templates come from PromptSource (4-15 formats per dataset, Table 4). Official test labels are unavailable, so the official validation split is used for evaluation; validation is a held-out part of the training data.
- **Baselines:** unmodified base model; swarm distillation (Zhou et al. 2022); CCE-only ablation.
- **Perturbations:** the non-adversarial PromptSource template variants.
- **Generalization tests:** cross-dataset transfer (80 source-target pairs, excluding CB, WSC and WiC as sources) and training on a subset of formats (5 or 10) evaluated on held-out formats (Qwen only).

## 5. Key results
- **Table 1 (Qwen, 11 datasets, averaged in text):** F2C raises P_o by +11.62%, mean F1 by +8.94% (better on 9/11 datasets), and lowers across-format sigma_F1 by 3.29%. CCE alone gives +11.68% P_o, +8.36% F1 and 3.05% sigma reduction. Swarm distillation gives -0.38% P_o and +1.40% F1.
- **Table 1 examples:** RTE F1 81.55 (base 77.90); COPA 90.84 (base 81.73); WiC F1 falls to 9.99 (base 11.45).
- **Table 2 (Llama):** F2C improves F1 on 9/11, lowers sigma on 10/11 and raises P_o on 10/11, with average changes of +7.98% F1, -2.98% sigma and +14.21% P_o.
- **Table 3 (cross-dataset, 80 pairs):** mean signed F1 change +7.61 (74 positive, 6 negative); P_o +7.49 (64/16); sigma -2.94 (66/14). Best source is COPA for F1 (+11.84).
- **Figure 2 (unseen formats):** more training formats steadily improve held-out F1 and P_o on ANLI R1 and RTE; ANLI R3 dips at 10 formats but recovers at 15.
- **Table 7 (representation):** across-prompt cosine similarity rises on 10/11 datasets (mean +0.040; WinoGrande +0.170; CB -0.021).
- **Table 5 (pseudo-label quality):** strict-majority labels exist for 7,372 of 7,851 validation examples (93.9%). Aggregate pseudo-label F1 is 59.50, and CB, WSC and WiC have the weakest pseudo-labels.

## 6. Figures, diagrams and tables
- **Figure 1:** Left: three prompt bubbles ("Use your language skills to...", "Apply your understanding to...", "Employ your knowledge to...") feed one LLM box, which outputs bar charts of label probabilities. Right: a scatter of green and red points in embedding space, with a dotted JS-divergence circle around the high-confidence consensus cluster and dashed KL arrows pulling other points toward it. Shows the alignment idea.
- **Figure 2:** Two line plots against number of training formats (Base, 5, 10, 15). Top: held-out F1 with sigma bands for ANLI R1/R2/R3 and RTE. Bottom: observed agreement P_o. Rising curves show more formats help.
- **Figure 3:** Box plots of per-dataset F1 across prompt variations for Qwen. Wide boxes on ANLI, CB and COPA, and narrow boxes on HellaSwag, WSC and WiC.
- **Figure 4:** (a) Horizontal bars of change in across-prompt cosine similarity per dataset, most positive on WinoGrande and negative on CB. (b) Quadrant scatter of within-class vs between-class distance change per dataset.
- **Figures 5, 6, 7:** Heatmaps (training dataset rows x evaluation dataset columns) for cross-dataset change in F1, P_o and sigma. Green is better, red is worse; mostly green.
- **Algorithm 1:** pseudo-code for the CC/NC split and weight computation.
- **Table 1 / 2:** F1, sigma, P_o for base, swarm, CCE and F2C (bold best, orange worst).
- **Table 3:** cross-dataset mean signed deltas and positive/negative counts.
- **Table 4:** dataset sizes, number of formats and labels.
- **Tables 5 and 6:** pseudo-label quality per dataset, and per-dataset hyperparameters (lambda, tau, k_max, f_min, f_max, t, beta).
- **Table 7:** full representation-alignment numbers.

## 7. Main findings and takeaways
- Majority pseudo-labels from prompt variations are usually correct, and reinforcing them while aligning non-majority variations improves agreement and F1 without labels.
- Plain CE on the consensus label raises agreement but can leave the output distribution unaligned. Swarm distillation (pulling toward the uniform average) can reduce agreement, which the authors link to averaging noisy mixtures.
- Gains transfer across datasets and to unseen formats, and more training formats help.

## 8. Limitations / caveats
- **Author-stated:** only two 3B instruct models; OOD and unseen-format experiments run only on Qwen; classification tasks only, not open-ended generation; only non-adversarial PromptSource perturbations; sensitive to the majority being right on small or imbalanced datasets; several hyperparameters, not exhaustively tuned; model selection uses validation F1; no calibration or abstention analysis.
- **My observations:** the evaluation uses the official validation splits, which are small for CB (56) and WSC (95). WiC's F1 is very low for every method, so its comparisons are weak. Table 1 shows that CCE alone beats F2C on some datasets (ANLI R1 F1 58.68 vs 58.43), so the gain comes mainly from the combined objective only on the average. The "Aggregate" pseudo-label F1 in the text and Table 5 are weighted differently and should not be mixed.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports **prompt sensitivity**, **mitigation (training-based, unsupervised)** and **metrics** (P_o and sigma_F1 as consistency measures). It also supports the taxonomy point that surface prompt changes shift accuracy by large margins. Cite as: Hejabi et al. (2025) propose F2C, an unsupervised training method that uses majority-vote pseudo-labels across prompt variations and representation alignment to raise cross-template agreement and reduce variance, evaluated on 11 classification datasets with two 3B models.

## 10. Notable references worth following up
1. Zhou et al. (2022), Prompt consistency for zero-shot task generalization (swarm distillation, the main baseline).
2. Qiang et al. (2024), Prompt perturbation consistency learning for robust LLMs (PPCL).
3. Yang et al. (2024), Enhancing semantic consistency of LLMs through model editing.
4. Chatterjee et al. (2024), POSIX: a prompt sensitivity index for LLMs.
5. Cao et al. (2024), On the worst prompt performance of large language models.
