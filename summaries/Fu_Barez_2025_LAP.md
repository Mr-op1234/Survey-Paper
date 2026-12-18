# Same Question, Different Words: A Latent Adversarial Framework for Prompt Robustness
**Authors / Venue / Year / Identifier:** Tingchen Fu, Fazl Barez / arXiv preprint (cs.CL) / 2025 (3 Mar 2025) / arXiv:2503.01345v1
**Pages read:** 15 of 15 (state that you read all pages, including appendix-style reference pages 10-15)

## 1. One-paragraph overview
The paper argues that LLMs are sensitive to semantically equivalent paraphrases of a user query, and that the worst paraphrase often sits far from the original query in hidden-state (embedding) space. It proposes LAP (Latent Adversarial Paraphrasing), a dual-loop training method: the inner loop learns a continuous, latent perturbation that acts as a "latent paraphrase" while a Lagrangian term keeps the language-modeling loss from rising too much; the outer loop fine-tunes the LLM against that perturbation. Experiments on RobustAlpaca (100 cases, 10 paraphrases each) with Llama-3-8b, Mistral-7b-v0.3 and Llama-2-13b show modest gains in worst-case and average win-rate over vanilla SFT and several baselines, without extra paraphrase data or inference-time cost.

## 2. Problem and motivation
- Fig. 1 (Llama-2-13b-chat, RobustAlpaca): the ratio between the highest and lowest ArmoRM reward across paraphrases of the same query is often large; the best reward can be about twice the worst (per the introduction).
- Worst-case paraphrases are model-dependent and hard to detect with perplexity or min-k probability, and prompt engineering or inference-time methods (prompt rewriting, response revision) add cost or are impractical for end users.
- The authors' key observation is that the embedding distance between the original query and a paraphrase predicts the worst case in hidden space, so controlling that geometry might improve robustness.

## 3. Method / approach
- **Observation (Sec. 3.2):** Euclidean (L2) distance between last-token hidden states at layer 20 of Llama-2-13b-chat. Worst-case distance is significantly larger than average pairwise paraphrase distance (student t-test, p<0.05; Fig. 3). Across queries, the worst distance correlates with the performance drop, Spearman coefficient 0.36 (p<0.05; Fig. 2).
- **Latent LAT background:** Perturbation delta inserted after layer l; objective (Eq. 1-2) is a min-max over the LM parameters theta and delta with an L_p-norm ball of radius epsilon.
- **LAP inner loop (Eq. 3-4, 6-8):** maximize ||delta(x)||_p subject to a constraint that the LM loss with the perturbation, J_delta, stays within epsilon of the clean loss J_0. Constraint is converted to a Lagrangian penalty L(delta, lambda) = -||delta||_p + lambda(J_delta - J_0 - epsilon) with lambda >= 0. Updates: delta <- delta - eta * grad_delta L (Eq. 7); log lambda <- log lambda + alpha * lambda * (J_delta - J_0 - epsilon) (Eq. 8).
- **LAP outer loop (Eq. 5):** freeze delta and minimize the LM loss with the perturbation inserted, updating theta.
- **Algorithm 1:** with probability p (Bernoulli sample I) do adversarial training (T inner steps, then outer update); if I=0 or p=0 do supervised fine-tuning on (x, y) with the standard LM loss (Eq. 4 style). Perturbation is inserted into a single layer, following LAT prior work.
- **Training data:** the chosen completions of UltraFeedback-binarized (HuggingFace H4), used as instruction-following data.
- Method is claimed to be backbone-agnostic.

## 4. Experimental setup
- **Models:** Llama-3-8b (main), Mistral-7b-v0.3 (main), Llama-2-13b (larger-backbone check, Table 5; 40 cases sampled from RobustAlpaca).
- **Benchmark:** RobustAlpaca (Cao et al., 2024): 100 cases, each with an original query x0 and 10 GPT-4-generated, human-verified semantic-preserving paraphrases.
- **Metric:** win-rate judged by GPT-4o-mini against the GPT-4 response to the original query. Reported: original win-rate, best win-rate (max over paraphrases), worst win-rate (min), and average win-rate.
- **Baselines (training):** vanilla SFT, Data Augmentation (10k UltraFeedback queries paraphrased by a proprietary LLM), Prompt Consistency (Zhou et al., 2022, divergence loss across paraphrases), LAT (Casper et al., 2024).
- **Baselines (inference-time):** Self-Refinement, Universal Self-Consistency (4 drafts), Mixture-of-Agents (2-layer, 4 SFT models per layer).
- **Downstream checks:** Open LLM leaderboard tasks (MMLU, ARC-E/C, HellaSwag, Winogrande, TruthfulQA; Table 3) and MT-bench (Table 4, GPT-4o-mini judge).
- **Ablations:** lambda=0; p=1 (SFT step removed); p=0 (multi-task on every datapoint).
- **Perturbation position:** layer sweep on Mistral-7b-v0.3 (Fig. 6).
- **Compatibility:** DPO after SFT vs LAP (Table 6).
- Hyperparameters such as epsilon, T, alpha, and learning rate are not stated in the pages I read.

## 5. Key results
- **Table 1 (RobustAlpaca, Llama-3-8b):** LAP original 12.56, best 49.79, worst 1.99, average 15.48. Vanilla SFT: 15.06 / 47.24 / 1.44 / 15.39. LAT average 14.98 (worst 2.04). Data Augmentation average 13.75. Prompt Consistency average 11.64 (worst 3.09, the best worst-case value in the table). USC average 15.22 (best original-model baseline on average).
- **Table 1 (Mistral-7b-v0.3):** LAP original 11.05, best 41.93, worst 1.59, average 14.05. SFT average 12.62; Data Augmentation 12.38; LAT 12.06; USC 12.25 (worst 1.85, the top worst-case value); Self-Refinement 7.40; Mixture-of-Agents 8.18.
- The abstract claims a 0.5% to 4% absolute improvement in worst-case win-rate over vanilla SFT. Table 1 shows LAP worst at 1.99 vs SFT 1.44 (Llama) and 1.59 vs 0.01 (Mistral), but Prompt Consistency and USC have higher worst values on some columns, so the margins are small and not uniform across baselines. The average win-rate gains over SFT are about +0.09 (Llama-3-8b) and +1.43 (Mistral). All numbers are single-run; no variance or significance is reported in the tables.
- **Table 2 (ablation, Llama-3-8b):** full LAP average 17.94, worst 4.98; lambda=0 average 16.68; p=0 average 17.49 (worst 4.67); p=1 average 11.42 (worst 0.30). The authors conclude the lambda constraint and the SFT step both matter.
- **Table 3 (downstream, Llama-3-8b):** LAP average 60.43 vs SFT 59.86; Mistral-7b LAP 58.36 vs SFT 58.72. Differences are small and mixed.
- **Table 4 (MT-bench, Llama-3-8b):** LAP average 4.67 vs SFT 4.69 (LAT 4.72).
- **Table 5 (Llama-2-13b):** LAP original 13.31, best 37.08, worst 4.01, average 14.08 (second best average behind USC 14.81).
- **Table 6 (DPO on top):** SFT+DPO average 24.61 vs LAP+DPO 31.53 (worst 4.83 vs 5.12).
- **Fig. 6:** Layers 12 and 20 give the best best-win-rate and average-win-rate on Mistral-7b-v0.3; average is relatively insensitive to position.

## 6. Figures, diagrams and tables
- **Figure 1:** Histogram of the max/min reward ratio across paraphrases for Llama-2-13b-chat. Bins on the x-axis from [1.0,1.2) to [3.0,7.0); frequency is highest around [1.2,1.4), and the tail is long. Shows reward variability across paraphrases is common.
- **Figure 2:** Scatter of L2 worst-embedding distance (x, roughly 10-35) vs performance difference (y, 0-0.8) with a fitted upward line. Shows a weak-to-moderate positive correlation (Spearman 0.36).
- **Figure 3:** Overlapping histograms of average pairwise paraphrase distance (blue) and original-to-worst distance (red). The red distribution sits to the right with a long tail beyond 25. Shows worst paraphrases lie farther away in embedding space.
- **Figure 4:** Workflow diagram. Left: an inner loop with Step 1 (optimize delta with lambda fixed, using a gradient step) and Step 2 (optimize lambda with delta fixed, log-lambda update). Center: an embedding layer, transformer layers 1 to l (perturbation delta added), and layers l+1 to L, then linear and softmax. Right: an outer loop arrow that updates the LM parameter theta.
- **Figure 5:** Three line plots over 8 adversarial steps for epsilon = 0.01, 0.05, 0.10 on Llama-3-8b. (a) perturbation norm ||delta||_2 rises linearly from 0 to about 0.35. (b) Lagrange multiplier lambda: rises for epsilon=0.01, flat for 0.05, falls for 0.10. (c) objective L(delta, lambda) rises to about 0.025 at step 2 then falls, most steeply for epsilon=0.10.
- **Figure 6:** Line plot of average win-rate (left axis, about 7.5-15) and best win-rate (right axis, about 35-45) against perturbation layer (0-28) for Mistral-7b-v0.3. Best win-rate peaks near layers 12 and 20; average is flat-ish.
- **Algorithm 1:** pseudocode for the LAP loop (sampling I ~ Bernoulli(p), inner loop T steps, outer update, SFT branch).
- **Table 1:** Main RobustAlpaca results for Llama-3-8b and Mistral-7b-v0.3 across training and inference baselines.
- **Table 2:** Ablations (lambda=0, p=1, p=0).
- **Table 3:** Open LLM leaderboard downstream scores for both backbones.
- **Table 4:** MT-bench first turn, second turn, average.
- **Table 5:** Llama-2-13b RobustAlpaca results.
- **Table 6:** SFT+DPO vs LAP+DPO.

## 7. Main findings and takeaways
- Embedding (L2) distance between query and paraphrase is larger for worst-case paraphrases and correlates with performance loss.
- A latent, continuous adversarial paraphrase trained with a Lagrangian language-modeling constraint can improve worst-case and average win-rate over SFT on RobustAlpaca, without extra data or inference cost.
- Gains are modest; best-case and original win-rates are not uniformly improved; baselines like USC on larger models are competitive.
- The method is compatible with DPO and does not hurt MMLU-style or MT-bench performance noticeably.

## 8. Limitations / caveats (author-stated and your own observations)
- Author-stated: only single-layer perturbations are studied; multi-layer, multi-turn dialogue and more models and datasets are left to future work.
- Evaluation depends on one benchmark (RobustAlpaca, 100 cases) and a single LLM judge (GPT-4o-mini), with GPT-4 as the reference.
- Own observations: no seeds, variance or confidence intervals are reported; many differences in Tables 1, 3 and 4 are below 1 point. The worst-case win-rate is very low for all methods (under 5%), so "robustness" gains are small in absolute terms. Hyperparameters (epsilon choice, T, alpha, learning rate, layer choice for main results) are not fully stated in the pages read. The 0.36 correlation is weak.
- The Mixture-of-Agents reference is cited as "Anonymous (2025)" (double-blind placeholder), so its original source is not identified in the paper.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **prompt sensitivity** and **mitigation** sections (and the related-work discussion of query-paraphrase robustness versus template-format robustness). It is also useful for the **metrics** section (worst-case vs best-case vs average win-rate across paraphrases) and the **LLM-judge** discussion (GPT-4o-mini as evaluator). Cite as: Fu and Barez (2025) show that worst-case paraphrases of user queries sit farther from the original query in hidden-state space, and propose LAP, a latent adversarial training method that improves worst-case and average win-rate on RobustAlpaca without extra paraphrase data.

## 10. Notable references worth following up
- Cao et al. (2024), "On the worst prompt performance of large language models" (NeurIPS 2024), the source of RobustAlpaca and worst-prompt analysis.
- Casper et al. (2024), "Defending against unforeseen failure modes with latent adversarial training" (arXiv:2403.05030).
- Sheshadri et al. (2024), "Latent adversarial training improves robustness to persistent harmful behaviors in LLMs" (arXiv:2407.15549).
- Zhou et al. (2022), "Prompt consistency for zero-shot task generalization" (Findings of EMNLP 2022).
- Sclar et al. (2024), "Quantifying language models' sensitivity to spurious features in prompt design" (ICLR 2024).
