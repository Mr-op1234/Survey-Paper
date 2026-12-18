# Prompt Consistency for Zero-Shot Task Generalization
**Authors / Venue / Year / Identifier:** Chunting Zhou, Junxian He, Xuezhe Ma, Taylor Berg-Kirkpatrick, Graham Neubig (CMU, USC ISI, UC San Diego) / arXiv preprint (no conference venue stated in the paper) / 2022 / arXiv:2205.00049v2 [cs.CL], 27 Dec 2022
**Pages read:** 14 of 14 (all pages read, including Tables 5-6 in the appendix and the full reference list)

## 1. One-paragraph overview
The paper asks whether unlabeled data can improve prompt-based zero-shot task generalization of pretrained language models. It proposes prompt consistency regularization: for each unlabeled input, several synonymous task prompts are applied, and the model is trained so that its predictions under one prompt are distilled into the prediction under another (pairwise "swarm distillation"). The method is built on T0-3B (and T0-11B for scale checks), uses LoRA with bottleneck dimension 1 to limit catastrophic forgetting and collapse, and uses an unsupervised checkpoint-selection criterion based on Fleiss' kappa. Across 11 datasets from 4 NLP tasks, it improves ensemble accuracy over T0-3B on 9 of 11 datasets (as the paper states), by up to 10.6 points on RTE.

## 2. Problem and motivation
Zero-shot performance of prompt-based PLMs is far below supervised performance, and model predictions are empirically sensitive to the wording of the prompt (citing Jiang et al., 2020). Standard consistency regularization (perturbing examples) is well studied in semi-supervised learning, but the authors target consistency across prompts instead. Prompts are cheap to write (and the P3 pool has thousands), while labels are expensive, so they want a fully unsupervised method that needs only unlabeled inputs.

## 3. Method / approach
- **Setup (Sec. 2, Eq. 1):** Prompts are pairs (r_x, r_y) of input and target templates plus metadata. For classification, q(y|x,r) normalizes p_theta over the label set.
- **Swarm distillation loss (Eq. 2):** L = -E_{x~p_d} E_{r(i),r(j)~p(r)} E_{y~q^(y|x,r(i))} [log p_theta(r_y^(j)(y) | r_x^(j)(x))]. A pseudo-target is produced by prompt i (soft, not gradient-propagated) and distilled into prompt j. Prompts are sampled as k random pairs per batch, and every prompt acts as both teacher and student, hence "swarm".
- **Unlabeled data scenarios:** (1) training-time tuning using the unlabeled training split; (2) test-time tuning using unlabeled test inputs (the validation split, per footnote 4).
- **Parameter-efficient tuning:** LoRA on all feed-forward weight matrices, with B (or A) zero-initialized so the initial model equals T0. Full fine-tuning collapses (Table 6).
- **Unsupervised model selection (Eqs. 3-6):** Fleiss' kappa over prompt agreements, computed on the unlabeled data of the training split. Checkpoints are chosen after kappa stops decreasing monotonically.
- **Datasets:** Table 5 gives sizes, e.g. RTE 2,490 train / 277 validation / 10 prompts; ANLI R1-R3 with 15 prompts each; COPA 8 prompts; WIC 10 prompts. Training uses at most 10,000 training examples.

## 4. Experimental setup
- **Models:** T0-3B (main), T0-11B (one dataset per task, one seed). Baseline: T0 (re-run with released weights). Ablation baseline: self-distillation (r^(i)=r^(j)).
- **Datasets (11, 4 tasks):** NLI: ANLI R1/R2/R3, CB, RTE. Sentence completion: COPA, HellaSwag, Story Cloze. Coreference: WSC, Winogrande. WSD: WIC. All are unseen by T0.
- **Metrics:** Accuracy, reported as ensemble (averaged output distributions over prompts; primary metric) and median over prompts. Mean and std over 3 seeds. Fleiss' kappa for prompt consistency.
- **Hyperparameters:** LoRA bottleneck 1, dropout 0.3, alpha 4 (3B) / 2 (11B); peak LR 3e-5 (3B) / 5e-5 (11B); Adam; 16 examples per gradient accumulation step; up to 1,500 steps. Hardware: 1 A40 (3B), 4 A40 with DeepSpeed (11B).

## 5. Key results
- **Table 1 (T0-3B, validation split, ensemble accuracy):** RTE 64.6 -> 75.2 (training-time and test-time, +10.6); ANLI R1 34.6 -> 38.5 (test-time); ANLI R2 33.7 -> 37.7; COPA 78.0 -> 83.0; HellaSwag 27.8 -> 33.7; WIC 50.3 -> 55.5. Losses: WSC drops 69.2 -> 57.7 (test-time), ANLI R3 34.7 -> 34.1. CB is unchanged at 46.4 (test-time).
- **Table 2 (T0-11B, test-time):** WSC 63.5 -> 65.4; RTE 83.8 -> 86.6; HellaSwag 34.4 -> 45.0 (+10.6); WIC 57.2 -> 62.1.
- **Table 3 (distribution shift, T0-3B):** Training on MNLI or QNLI and evaluating on RTE/ANLI helps in most cases (e.g. RTE 64.6 -> 75.5 with MNLI; ANLI R2 33.7 -> 38.5 with MNLI). QNLI causes a mild drop on RTE (72.9) and ANLI R3 (34.4).
- **Table 4 (Fleiss' kappa):** Average kappa rises from 0.384 to 0.440 (+14.6% relative); 8 of 11 datasets improve; CB, ANLI R1, and ANLI R2 fall.
- **Table 6 (ablation, training-time):** Full fine-tuning collapses (e.g. CB 8.9); LoRA + model selection gives the best average (RTE 75.2, CB 47.6, WIC 55.4).
- **Figure 3:** Oracle checkpoint selection beats T0-3B on all 11 datasets; kappa-selected checkpoints fail mainly on WSC.

## 6. Figures, diagrams and tables
- **Figure 1 (p.2):** Pipeline diagram. An unlabeled sentence (sentiment example) goes through four synonymous prompts into a shared PLM; the four predicted label words (Positive/Negative/Happy/Good) are linked by dashed red arrows showing pairwise distillation. Three numbered steps: sample prompt pairs, pseudo soft target from r^(i), distill to r^(j).
- **Figure 2 (p.4):** LoRA schematic in the FFN sublayer. Frozen pretrained weight W (grey) in parallel with low-rank A (red, down-projection) and B (red, up-projection), summed into h_o. Only A and B are trained.
- **Table 1 (p.6):** Accuracy for T0-3B, self-distillation, and swarm distillation (train and test), with mean/std and deltas vs baseline; the main evidence for the method.
- **Table 2 (p.7):** T0-11B vs swarm distillation on WSC, RTE, HellaSwag, WIC.
- **Table 3 (p.7):** Ensemble accuracy under distribution shift (MNLI/QNLI training, RTE/ANLI evaluation).
- **Table 4 (p.8):** Fleiss' kappa per dataset, T0-3B vs swarm distillation.
- **Figure 3 (p.8):** Grouped bar chart: T0-3B, swarm with kappa-selected checkpoint, swarm with oracle checkpoint, per dataset. Oracle is highest on most datasets, with a large gap on WSC (about 70.8 vs 58.3 kappa-selected).
- **Figure 4 (p.8):** Two line plots. (a) Accuracy vs number of prompts (0-10) on COPA (about 78 to 85) and ANLI R2 (about 33.7 to 38.5); gains saturate around 4 prompts. (b) Accuracy vs unlabeled examples (0-500) on WIC (50.3 at 0 to about 55 after 10) and ANLI R2 (about 35 to 37.7); saturates quickly.
- **Table 5 (p.13, appendix):** Dataset statistics: train/validation sizes, number of labels, and number of prompts per dataset.
- **Table 6 (p.14, appendix):** Ablation: full fine-tuning vs +LoRA, with and without unsupervised model selection.

## 7. Main findings and takeaways
- Prompt consistency can be optimized without labels and without any pretraining objective, and it improves zero-shot accuracy on most of 11 datasets.
- Gains come with more consistent predictions across prompts (Fleiss' kappa rises on 8 of 11 datasets).
- LoRA plus an unsupervised kappa-based checkpoint selection is needed to avoid collapse.
- Few unlabeled examples (10 to a few hundred) and few prompts (about 4) suffice to get most of the gain.

## 8. Limitations / caveats (author-stated and own observations)
- **Author-stated:** No labeled dev set, so model selection relies on kappa, which fails on some datasets (WSC drops by about 10 points). Performance saturates with more unlabeled data, so the method does not scale like pretraining. Applied only to classification tasks in the main experiments. Potential misuse of prompts is noted in the ethics statement.
- **Own observations:** Main results use T0-3B with 3 seeds; T0-11B uses one dataset per task and one seed. "Test" results are on the validation split (footnote 4), so the naming can confuse readers. Table 1 shows CB unchanged and ANLI R3 and WSC worse, so "9 of 11" is the paper's count and is not directly visible from the test column. Scale is limited (3B and 11B). Figure 4 values are read from plot labels and are approximate.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports **mitigation** (unsupervised consistency regularization across prompts) and **prompt sensitivity** (motivation, citing Jiang et al. 2020), and also **metrics** (Fleiss' kappa as a cross-prompt agreement measure). Cite as: Zhou et al. (2022) propose swarm distillation, an unsupervised pairwise loss that makes T0 predictions consistent across synonymous prompts, improving zero-shot accuracy on 9 of 11 datasets.

## 10. Notable references worth following up
1. Elazar et al., 2021, "Measuring and improving consistency in pretrained language models" (TACL 9:1012-1031). Closest prior work on prompt/relation-level consistency.
2. Jiang et al., 2020, "How can we know what language models know?" (TACL 8:423-438). Evidence that prompt wording changes predictions.
3. Sanh et al., 2022, "Multitask prompted training enables zero-shot task generalization" (ICLR). The T0 base model.
4. Hu et al., 2022, "LoRA: Low-rank adaptation of large language models" (ICLR). Parameter-efficient tuning used here.
5. Bach et al., 2022, "PromptSource" (ACL 2022 demo). Source of the public prompt pool used for training.

## Term check
The paper itself uses the term **"swarm distillation"** (Introduction: "We refer to our method as swarm distillation"). The abstract does not use it (it says "prompt consistency"), but the tables label the method "Swarm Dist.".
