# Self-Consistency Improves Chain of Thought Reasoning in Language Models
**Authors / Venue / Year / Identifier:** Xuezhi Wang, Jason Wei, Dale Schuurmans, Quoc Le, Ed H. Chi, Sharan Narang, Aakanksha Chowdhery, Denny Zhou (Google Research) / ICLR 2023 (conference paper) / 2023 / arXiv:2203.11171v4 [cs.CL]
**Pages read:** 24 of 24 (read all pages, including appendix, prompt tables and references)

## 1. One-paragraph overview
The paper proposes self-consistency, a decoding strategy that replaces the greedy decoding used in chain-of-thought (CoT) prompting. The model is prompted with the standard few-shot CoT exemplars, samples a diverse set of reasoning paths from its decoder, extracts the final answer from each path, and returns the majority (most consistent) answer. The method needs no training, verifier, re-ranker, or extra annotation. Across four LLMs (UL2-20B, GPT-3 175B, LaMDA-137B, PaLM-540B) and arithmetic, commonsense, and symbolic tasks, it improves over CoT with greedy decoding, often by large margins, and sets new state-of-the-art results on most tasks.

## 2. Problem and motivation
Greedy CoT decoding is repetitive and locally optimal; a single sampled path can contain a reasoning error. The authors hypothesize that a complex problem admits several distinct reasoning paths that reach the same correct answer, while wrong paths scatter across different answers (Section 2). Sampling diverse paths and marginalizing over them exploits this. Reasoning tasks have fixed answers, which makes aggregation possible.

## 3. Method / approach
- **Steps (Fig. 1):** (1) prompt with CoT exemplars; (2) replace greedy decoding with sampling from the decoder to get m candidate pairs (r_i, a_i), where r_i is the reasoning path and a_i the final answer; (3) marginalize out r_i: a* = argmax_a Σ_i 1(a_i = a).
- **Answer parsing:** arithmetic takes the first number after "The answer is"; commonsense takes the full string answer.
- **Aggregation variants (Table 1, PaLM-540B, GSM8K):** unweighted majority vote 74.4; normalized weighted sum 74.1; unnormalized weighted sum 59.9; weighted average 22.1; greedy 56.5. Equation 1 defines the path weight as exp((1/K) Σ_k log P(t_k | prompt, question, t_1..t_{k-1})), i.e. length-normalized log-probability. Majority vote is nearly as good because the normalized path probabilities are similar.
- **Sampling:** temperature sampling (T = 0.5 with top-k = 40 for UL2 and LaMDA; T = 0.7, k = 40 for PaLM; T = 0.7 without top-k for GPT-3); top-k and nucleus sampling are also compatible.
- **No training:** prompting only, no fine-tuning or auxiliary models; the authors describe it as a "self-ensemble" over a single model.
- **Extension (limitation noted):** applies only when the answer comes from a fixed answer set; open-ended generation would need a consistency metric.

## 4. Experimental setup
- **Models:** UL2-20B (open), GPT-3 175B (code-davinci-001 and code-davinci-002 via API), LaMDA-137B, PaLM-540B.
- **Arithmetic:** AddSub, MultiArith, ASDiv, AQuA-RAT, GSM8K, SVAMP.
- **Commonsense:** CommonsenseQA, StrategyQA, ARC (easy and challenge).
- **Symbolic:** last-letter concatenation and coin flip, with out-of-distribution exemplars (2-letter/2-flip prompts tested on 4-letter/4-flip inputs).
- **NLP tasks (Table 5):** ANLI R1-R3, e-SNLI, RTE, BoolQ, HotpotQA.
- **Prompts:** the same 8 manually written CoT exemplars as Wei et al. (2022) for arithmetic; 4-7 exemplars for commonsense; full prompts in appendix A.3.
- **Metrics:** accuracy; results are averaged over 10 runs with 40 sampled paths each (standard deviation ≤ 0.5 for self-consistency).
- **Baselines:** CoT with greedy decoding; previous SOTA (often fine-tuned or verifier-based); sample-and-rank, beam search, prompt-order ensembles, prompt-set ensembles, and model ensembles.

## 5. Key results
- **Arithmetic (Table 2):** PaLM-540B GSM8K 56.5 to 74.4 (+17.9); GPT-3 code-davinci-002 GSM8K 60.1 to 78.0 (+17.9); PaLM AQuA 35.8 to 48.3 (+12.5); PaLM SVAMP 79.0 to 86.6 (+7.6); PaLM MultiArith 94.7 to 99.3; GPT-3 code-davinci-002 MultiArith 96.2 to 100.0. UL2-20B gains are +3 to +6 points; LaMDA-137B gains are +9 to +23.
- **Commonsense/symbolic (Table 3):** PaLM StrategyQA 75.3 to 81.6 (+6.3); PaLM ARC-c 85.2 to 88.7 (+3.5); PaLM CSQA 79.0 to 80.7 (+1.7); GPT-3 code-davinci-002 Coin flip 99.0 to 99.5. SOTA on 5 of 6 listed tasks.
- **Sampling curve (Fig. 2):** on LaMDA-137B, accuracy rises with the number of sampled paths (1, 5, 10, 20, 40) while greedy stays flat.
- **Versus sample-and-rank (Fig. 3):** with equal sample counts, self-consistency is far above sample-and-rank on GSM8K, MultiArith and ARC.
- **Versus beam search (Table 6, UL2-20B):** AQuA 26.9 (sampling, 40 paths) vs 24.2 (beam search using self-consistency) and 10.2 (top beam at size 40). MultiArith 14.7 vs 10.8.
- **Versus ensembles (Table 7, LaMDA-137B):** GSM8K 17.1 (CoT), 18.6 (3 prompt sets), 19.2 (40 prompt permutations), 27.7 (self-consistency).
- **Imperfect prompts and zero-shot (Table 8):** LaMDA with imperfect CoT 14.9 to 23.4; PaLM zero-shot CoT 43.0 to 69.2 (+26.2).
- **Prompt robustness (Table 9):** three hand-written prompt sets give GSM8K 74.4, 72.1, 70.4 with self-consistency vs 56.5, 54.6, 54.0 for CoT.
- **Natural-language tasks (Table 5):** self-consistency beats both standard and CoT prompting on most NLI and QA tasks (e.g., ANLI R1 78.5 vs 68.8 CoT; RTE 86.3 vs 79.1).

## 6. Figures, diagrams and tables
- **Fig. 1:** Top row: prompt to language model to one greedy path, with the answer $14. Bottom row: few-shot Q/A to language model, which samples three diverse paths (answers $18, $26, $18) inside a dashed box, then "marginalize out reasoning paths" aggregates them to the final answer $18.
- **Fig. 2:** Line plots for MultiArith, SVAMP, CommonsenseQA and ARC-challenge (LaMDA-137B). Orange flat line is greedy decoding; blue rising curve with error bars is self-consistency vs number of sampled paths (0-40). Accuracy plateaus after about 10-20 paths.
- **Fig. 3:** Three panels (GSM8K, MultiArith, ARC challenge) comparing self-consistency (blue), sample-and-rank (green) and greedy (orange) on GPT-3 code-davinci-001; self-consistency rises much more steeply.
- **Fig. 4:** Left: GSM8K accuracy vs sampled paths on PaLM-540B under varied temperature, top-k and nucleus settings; all curves converge to about 70-76%. Right: accuracy vs model size (about 1 to 200B) for self-consistency and greedy; the gap widens at larger scale.
- **Fig. 5:** Scatter of consistency (%, x-axis) vs accuracy (%, y-axis) on GSM8K (LaMDA-137B); accuracy rises with consistency, supporting use as an uncertainty estimate.
- **Fig. 6 (appendix):** GSM8K accuracy vs paths on LaMDA-137B for different T and k settings; all reach about 26-28% with more paths, vs about 18% for greedy.
- **Fig. 7 (appendix):** Eight panels (MultiArith, ASDiv, SVAMP, GSM8K, CommonsenseQA, StrategyQA, ARC-easy, ARC-challenge) on LaMDA-137B; the same rising-curve pattern.
- **Fig. 8 (appendix):** Ten panels (AddSub, ASDiv, AQuA, MultiArith, SVAMP, GSM8K, CommonsenseQA, StrategyQA, ARC-easy, ARC-challenge) on PaLM-540B; same pattern, with smaller gaps where greedy is already high.
- **Tables 1-3:** Aggregation strategies (Table 1), main arithmetic results (Table 2), commonsense/symbolic results (Table 3).
- **Table 4 and Tables 12-13:** Qualitative examples where greedy decoding is wrong and two sampled paths are right (e.g., GSM8K bike-trip, StrategyQA Albany).
- **Tables 5-11:** NLP task results, beam search, ensembles, prompt robustness, model ensembles, and combined ensembling.
- **Tables 14-21:** Appendix prompt exemplars (AQuA, ARC, HotpotQA, GSM8K-style arithmetic, ANLI, e-SNLI, RTE, BoolQ).

## 7. Main findings and takeaways
- Sampling diverse reasoning paths and majority voting over their final answers substantially improves CoT accuracy with no training.
- Gains grow with model scale for some tasks and are largest where greedy CoT is weakest (LaMDA-137B, GPT-3 davinci-001).
- Consistency among paths correlates with accuracy, so it can serve as an uncertainty estimate.
- Self-consistency beats sample-and-rank, beam search and prompt or model ensembles at equal compute.
- Performance saturates quickly; 5-10 paths capture most of the gain.

## 8. Limitations / caveats
- **Author-stated:** higher compute cost (multiple sampled paths); only for fixed-answer tasks; LM rationales can be wrong or nonsensical (StrategyQA example in Table 4); LaMDA and PaLM are not publicly available, though prompts are provided.
- **My observations:** Robustness to prompts is tested only with three hand-written CoT sets and number-perturbed exemplars (Table 8, footnote 9), not with paraphrased prompts. Several results rely on closed API models (code-davinci). Language models are poorly calibrated, so consistency is an imperfect confidence signal (the authors note this in footnote 2). The paper reports averages over 10 runs, but the standard deviation for baselines is not always shown. The quoted SOTA baselines include fine-tuned or verifier-based systems, so the comparison is not like-for-like.

## 9. Relevance to a survey on paraphrase robustness in LLMs
- **Sections supported:** uncertainty/LLM-judge (consistency as confidence, Fig. 5); mitigation (aggregating over diverse outputs to reduce sensitivity to a single generation); prompt sensitivity (Table 8 and Table 9, prompt-set and imperfect-prompt robustness).
- **Citation suggestion:** Wang et al. (2023) show that majority voting over sampled reasoning paths improves CoT accuracy across models and tasks, and that answer agreement tracks accuracy. Their robustness tests use perturbed exemplars and alternative prompt sets rather than paraphrases, so the survey should note that gap.

## 10. Notable references worth following up
1. Cobbe et al. (2021), "Training verifiers to solve math word problems" (verifier-based alternative to self-consistency).
2. Wei et al. (2022), "Chain of thought prompting elicits reasoning in large language models" (base CoT method).
3. Radford et al. (2019) / Holtzman et al. (2020), nucleus sampling and related decoding methods.
4. Elazar et al. (2021), "Measuring and improving consistency in pretrained language models" (consistency in factual knowledge extraction).
5. Zhao et al. (2021), "Calibrate before use" (prompt-order sensitivity).
