# POSIX: A Prompt Sensitivity Index For Large Language Models
**Authors / Venue / Year / Identifier:** Anwoy Chatterjee, H S V N S Kowndinya Renduchintala, Sumit Bhatia, Tanmoy Chakraborty (IIT Delhi / Adobe Inc.) / arXiv preprint (venue not stated in the PDF) / 2024 / arXiv:2410.02185v2 [cs.CL], 4 Oct 2024
**Pages read:** 16 of 16 (all pages read, including references, appendices and all figures)

## 1. One-paragraph overview
The paper proposes POSIX (Prompt Sensitivity Index), a metric for how much an LLM's output likelihoods change when a prompt is replaced by an intent-preserving variant. For a set of N intent-aligned prompts, it averages the length-normalized absolute log-likelihood ratio of each response under the other prompts. The index is designed to capture four factors (response diversity, response-distribution entropy, semantic coherence, variance in confidence) and works for both MCQ and open-ended generation. The authors evaluate 8 open models (LLaMA-2, LLaMA-3, Mistral, OLMo; base and instruct/chat variants) on MMLU and Alpaca, with extra experiments on BBH, few-shot settings, FLAN tuning and model scale.

## 2. Problem and motivation
Benchmarks such as MMLU and BBH report accuracy on a single prompt template, and accuracy is a poor proxy for sensitivity: a model that consistently gives the same wrong answer is treated the same as one that gives a different wrong answer each time. Exact match is also brittle for correct answers with different wording. Prior sensitivity measures (performance spread from Sclar et al. 2023, variation ratio from Lu et al. 2023) rely on accuracy or are limited to deterministic tasks. The authors ask how to measure sensitivity of an LLM to intent-preserving prompt changes using the response set, so that open-ended generation is also covered (Section 1, Section 2).

## 3. Method / approach
- **Intent-aligned prompts:** prompts that elicit responses from the same underlying goal despite wording, template or minor spelling differences (Def. 3.1, 3.2).
- **Index for one prompt set (Def. 3.3):** with X = {x_i} (N prompts) and Y = {y_i} (the model's response to each prompt),
  psi_{M,X} = 1/(N(N-1)) * sum_i sum_{j≠i} (1/L_{y_j}) * |log( P_M(y_j|x_i) / P_M(y_j|x_j) )|,
  where L_{y_j} is the token count of y_j (length normalization). The ratio removes dependence on overall probability scale; the absolute log makes it symmetric.
- **Dataset-level index (Def. 3.4):** POSIX_{D,M} = (1/M) * sum_i psi_{M,X_i} over M prompt sets.
- **Design rationale (Section 3.3):** each of the four factors is argued to push psi up (more distinct responses, higher entropy, lower semantic similarity via GTE-large embeddings, higher variance of log-likelihoods even for identical strings).
- **Complexity (Limitations):** O(M N^2) log-likelihood comparisons.

## 4. Experimental setup
- **Models (8):** LLaMA-2 7B (base, chat), LLaMA-3 8B (base, instruct), Mistral 7B (base, instruct), OLMo 7B (base, instruct). Extra: LLaMA-2-13B, OLMo-1B, Llama-2-7b-FLAN and Mistral-7B-FLAN (FLAN-only tuned), LLaMA-2 7B/13B and OLMo 1B/7B for scale.
- **Datasets:** MMLU (about 14,000 prompt-response pairs, 57 domains, MCQ, 5 output tokens); Alpaca (5,000 open-ended questions, 30 output tokens); BBH (2,700 samples from 23 tasks, template variation only, Appendix E).
- **Variants:** 60 variants per prompt, equal thirds of (a) spelling errors (insertion, omission, transposition, keyboard-adjacent substitution on 1, 2, 4 or 8 tokens; 20 variants), (b) 20 prompt templates (designed via the grammar of Sclar et al. 2023; Tables 4-5), (c) 20 GPT-3.5-Turbo paraphrases. A "Mixture" set of 21 prompts is sampled from the three categories.
- **Metric:** POSIX / psi with mean and standard deviation over prompt sets; 8 A100 80GB GPUs.

## 5. Key results (concrete numbers from the PDF)
- **Table 1 (zero-shot POSIX, MMLU / Alpaca, Mixture column):** MMLU mixture ranges from 0.444 (LLaMA-2-7b-chat) to 1.413 (OLMo-7B-Instruct); OLMo-7B-Base 1.134 and Mistral-7B-Instruct 0.886. Alpaca mixture ranges from 0.239 (LLaMA-3-8b) to 0.62 (OLMo-7B-Instruct).
- **Template variation on MMLU:** largest category for MCQ. LLaMA-2-7b 1.12, Mistral-7B-Instruct 1.464, OLMo-7B-Base 1.672 versus paraphrases of 0.11-0.19 for most models.
- **Paraphrases on Alpaca:** largest for most models (e.g., LLaMA-2-7b-chat 0.66, LLaMA-3-8b-chat 0.413), except OLMo-7B-Instruct (spelling-error and paraphrase values 0.646 and 0.633, template 0.192).
- **Instruct vs base (Section 5.2):** chat/instruct versions are less sensitive than base on MMLU templates, except Mistral (1.222 base vs 1.464 instruct). In other categories and on Alpaca, instruct versions are usually more sensitive. Figure 2 shows the same trend.
- **Few-shot (Table 2, MMLU):** LLaMA-2-7b prompt-template POSIX drops from 1.12 (0-shot) to 0.513 (1-shot), 0.482 (2-shot), 0.554 (3-shot). Mistral-7B-Instruct drops from 1.464 to 1.387, 1.128 and 1.101. Paraphrase values for LLaMA-2-7b fall from 0.16 to 0.035 with one exemplar.
- **FLAN (Table 3):** Mistral-7B-FLAN template POSIX on MMLU is 0.668, and LLaMA-2-7b-FLAN is 0.229, versus 1.12 for the base model.
- **Scale (Figures 3-4, Table 7-8):** 7B is more sensitive than 1B on MMLU for OLMo, but comparable on Alpaca. LLaMA-2-13B is not uniformly less sensitive than 7B (e.g., Table 7 gives mixture 0.677 for the 13B base versus 0.821 for the 7B base in Table 1; Table 8 gives 0.592 for chat-13B paraphrases on Alpaca).
- **BBH (Table 9):** OLMo-7B-Instruct 1.304, OLMo-7B-Base 1.029, LLaMA-2-7b 0.729, LLaMA-3-8b 0.58.
- **Correlations (Figure 1, MMLU; Figure 7, Alpaca):** psi increases with number of unique responses, response entropy and log-probability variance, and decreases with average cosine similarity.

## 6. Figures, diagrams and tables
- **Table 1:** POSIX per model (8 rows) x 4 variation types x 2 datasets (MMLU, Alpaca); mixture is the average of the three categories.
- **Figure 1 (4 panels, MMLU):** scatter/box plots of psi versus (a) number of unique responses, (b) response distribution entropy, (c) average cosine similarity, (d) log-probability variance. Panels (a), (b), (d) rise, panel (c) falls.
- **Figure 2:** box plots of psi per model on MMLU (a) and Alpaca (b); OLMo-7B-Instruct has the highest median and widest spread.
- **Table 2:** few-shot (0-3 shot) POSIX for LLaMA-2 and Mistral on MMLU.
- **Table 3:** POSIX for FLAN-tuned LLaMA-2-7b and Mistral-7B.
- **Figure 3:** box plots for OLMo 1B vs 7B (MMLU mixture).
- **Figure 4:** box plots for LLaMA-2 7B vs 13B (base and chat) on MMLU (a) and Alpaca (b).
- **Figure 5 and Table 9:** BBH box plots and table for 7B models.
- **Figure 6:** box plots for OLMo 1B/7B and LLaMA-2 7B/13B on BBH.
- **Figure 7:** Alpaca correlation plots (same four factors as Figure 1).
- **Figures 8 and 9:** box plots per variation type (spelling, templates, paraphrases, mixture) for MMLU and Alpaca respectively. Each is a 4-row grid of box plots, one row per variation type.
- **Tables 4-5:** the 20 MMLU templates and 20 Alpaca templates (seeds 0-19), e.g. "Q:{}\nA:", "Question:{}\nAnswer:".
- **Tables 6-8:** OLMo-1B and LLaMA-2-13B (base/chat) POSIX values on MMLU and Alpaca.

## 7. Main findings and takeaways
- Larger parameter count or instruction tuning does not reliably reduce sensitivity; the effect depends on the model family and variation type.
- Even one few-shot exemplar strongly reduces sensitivity; more exemplars give diminishing returns.
- Template changes dominate sensitivity on MCQ tasks; paraphrasing dominates on open-ended generation (except OLMo).
- Sensitivity and accuracy are separate properties.

## 8. Limitations / caveats
- **Author-stated:** computational cost O(M N^2) log-likelihood comparisons. Some GPT-3.5-Turbo paraphrases of MMLU were harmful or biased, mostly from moral_scenarios; these were removed.
- **Observations:** variance (standard deviations) is often as large as the means (e.g., Table 1 entries such as 0.527 +/- 0.485), so differences between models are not tested for significance. Many experiments use only one template set, one seed, and a single prompt-generation model (GPT-3.5-Turbo). Instruct vs base comparisons are confounded with alignment procedures. BBH uses only template variation. Several conclusions rest on single models per family (e.g., Mistral-FLAN). The index depends on the model's log-probabilities, so it is not directly comparable across models with different tokenizers. Figures 1 and 7 show weak fits at the extremes (e.g., panel 7(c) at cosine similarity near 0.75).

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **prompt sensitivity** and **metrics** sections, and the taxonomy of variation types (spelling, template, paraphrase, mixture). It also supports the point that accuracy alone misses sensitivity. Cite as: Chatterjee et al. (2024) introduce POSIX, a log-likelihood-based index that measures LLM sensitivity to intent-preserving prompt variations, and show that paraphrases matter most for open-ended generation while templates matter most for MCQs.

## 10. Notable references worth following up
1. Sclar et al. (2023), Quantifying language models' sensitivity to spurious features in prompt design (arXiv:2310.11324).
2. Lu et al. (2023), How are prompts different in terms of sensitivity? (arXiv:2311.07230).
3. Mizrahi et al. (2024), State of what art? A call for multi-prompt LLM evaluation (arXiv:2401.00595).
4. Polo et al. (2024), Efficient multi-prompt evaluation of LLMs (arXiv:2405.17202).
5. Zhu et al. (2023), PromptBench: Towards evaluating the robustness of LLMs on adversarial prompts (arXiv:2306.04528).
