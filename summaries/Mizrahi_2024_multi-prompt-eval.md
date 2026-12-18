# State of What Art? A Call for Multi-Prompt LLM Evaluation
**Authors / Venue / Year / Identifier:** Moran Mizrahi, Guy Kaplan, Dan Malkin, Rotem Dror, Dafna Shahaf, Gabriel Stanovsky / arXiv:2401.00595v3 [cs.CL] (preprint, 6 May 2024) / 2024 / arXiv:2401.00595
**Pages read:** 15 of 15 (state that you read all pages)

## 1. One-paragraph overview
The paper argues that evaluating an LLM against a single instruction template per task gives brittle and unreliable results. The authors generate over 200 automatic instruction paraphrases per task for 39 tasks from LMentry, BBL and BBH using GPT-3.5-Turbo with three prompting methods, manually validate and filter them, and then evaluate 16 open-source instruction-tuned LLMs on about 6.5M instances. They show that absolute scores and model rankings change substantially across paraphrases, and propose multi-prompt metrics (MaxP, AvgP, CPS) matched to different use cases. A small-scale check on four OpenAI models shows the same sensitivity.

## 2. Problem and motivation
Benchmarks such as BIG-bench, HELM and MMLU use one instruction template per task, and many closed-model papers do not disclose their templates. The authors argue this makes conclusions about a model's capability depend on an arbitrary phrasing. They frame two needs: LLM developers care about robustness across prompts (average performance), while downstream integrators care about the best-performing prompt (maximum performance).

## 3. Method / approach
- **Paraphrase generation (Sec. 4.1):** three methods with GPT-3.5-Turbo, each seeded with the original template: (1) instruction-template rephrasing; (2) Chain-of-Thought, which first produces a task description and then templates; (3) Gradual template generation, which splits CoT into three LLM calls.
- **Manual validation:** every automatic paraphrase was checked and filtered by one annotator. A second annotator labelled 375 paraphrases (15 per task) for agreement (Table 3).
- **Result of validation:** about 240 validated paraphrases per LMentry task and 175 per BBH task.
- **Metrics (Sec. 5):** with model M, task T, template set I_T and per-template score eps(M,T,i):
  - MaxP = max over i of eps(M,T,i) (for a fixed downstream prompt).
  - AvgP = mean over i of eps(M,T,i) (for robustness).
  - Saturation Sat = 1 - (MaxP - AvgP); Combined Performance Score CPS = Sat x MaxP.
- **Ranking agreement:** Kendall's W across templates (Table 4) and Kendall's tau-b between two template rankings (Fig. 2).
- **Divergence:** the number of standard deviations by which a template's score deviates from the model's mean (Fig. 3).

## 4. Experimental setup
- **Tasks:** 39 total. 10 LMentry tasks (the 10 lowest-scoring in the original paper), 14 BIG-bench Lite tasks (with the 7-12 human-written paraphrases from Sun et al. 2023), 15 BIG-bench Hard classification/multiple-choice tasks.
- **Models:** 16 open-source instruction-tuned models (Table 1): Flan-T5 (80M to 11B), T0/T0pp (3B, 11B), Alpaca (7B, 13B), Vicuna, Airoboros, UltraLM, Nous-Hermes (LLaMA 13B), Falcon-Instruct 7B, MPT 7B, Minotaur 15B. Closed API models were left out of the main study for cost and prompt-rewriting reasons.
- **Scale:** each template evaluated on 100 sampled task instances. Total is more than 6.5M instances (footnote 2: 240 x 16 x 100 x 10 + 175 x 11 x 100 x 15).
- **Metrics:** exact string match for BBH; the official evaluation script for LMentry. Accuracy or F1 for the aggregate metrics.
- **Prompt perturbations:** the paraphrase types above (rephrasing, CoT, gradual), plus word-level edits in Table 5/Table 7 (e.g. "excludes" to "lacks", "include" to "have").
- **OpenAI check (Sec. 7):** davinci, text-davinci-002, text-davinci-003 and GPT-3.5-Turbo on four LMentry tasks, with a randomised estimate of average performance (20 repeats).

## 5. Key results
- **Paraphrase validity (Table 2):** 90.00% of LMentry paraphrases (2186/2429) and 84.47% of BBH paraphrases (2209/2615) were correct.
- **Human agreement (Table 3):** 86.0% (LMentry) and 86.7% (BBH) of 375 doubly annotated paraphrases were correct; agreement (accuracy) .953 / .916; Cohen's kappa .774 / .491.
- **Ranking instability (Table 4):** Kendall's W ranges from .271 (weak) to .913 (strong). Friedman test shows significant differences in 21 of 25 tasks. Template pairs have negative tau in 15 of 25 tasks (Sec. 4.2).
- **Pairwise examples (Fig. 2):** minimal-tau pair tau = -0.2 (LMentry), -0.267 (BBH), -0.638 (BBL).
- **Single-template ranking example:** on BBH geometric shapes, T0pp ranks 1st on P1 and 9th on P2.
- **Absolute-performance sensitivity:** Flan-T5-large drops 28% on average for "excludes" to "lacks", while Flan-T5-XL gains 46% on the same edit (text, Sec. 4.2). Table 5 shows per-prompt examples of the same type (e.g. flan-t5-xl .19 to .81 on excludes to lacks).
- **Metric results (Fig. 6):** on the LMentry rhyming task Falcon-7B and Vicuna-13B rank top on MaxP (0.74) but have AvgP of 0.17 and 0.15.
- **Filtering effect (Table 6):** Kendall tau before/after filtering: LMentry .963 (max), .978 (avg), .948 (combined); BBH .991, .983, .966. Manual filtering barely changes rankings.
- **OpenAI models (Fig. 7, Table 7):** the original prompt is below the estimated max for all four LMentry tasks; text-davinci-002 exceeds 90% max accuracy on 8 of 10 tasks. Average performance of originals is lower than the benchmark prompts in 72.5% of cases (for davinci, the originals average 21 more points).
- **Metric agreement with original ranking:** average-metric agreement in only 5 of 10 tasks, max-metric in 4 of 10 (Sec. 7.1).

## 6. Figures, diagrams and tables
- **Figure 1:** four OpenAI model bar charts (LMentry homophones, 100 samples) for paraphrases P1-P4 with example prompt boxes beneath. Shows the same model being best on one paraphrase and worst on another.
- **Figure 2:** three paired bar charts (LMentry, BBH, BBL), each with the two prompt boxes below. Models are ordered by P1 performance; P2 bars are scattered, showing rank reshuffling.
- **Figure 3:** heatmap of model x LMentry task (T1-T10) divergence in standard deviations; dark red cells mark |divergence| > 1 std.
- **Figure 4:** heatmap of average performance differences for the most common minimal edits (rows, e.g. "+ 'using'", "excludes -> omits") across models (columns).
- **Figure 5:** bar chart of % paraphrases with accuracy above 5% for T5 models (blue, near 100%) vs LLaMA models (purple, 50-90%).
- **Figure 6:** grouped bars for Original, MaxP, AvgP and CPS across models on LMentry (rhyming word), BBH (movie recommendation), BBL (known unknown).
- **Figure 7:** MaxP grouped bars for four OpenAI models on four LMentry tasks; solid = original prompt, semi-transparent = best paraphrase.
- **Table 1:** the 16 evaluated models, sizes and base families.
- **Table 2:** counts of automatic and correct paraphrases per method and benchmark.
- **Table 3:** human evaluation agreement (accuracy and Cohen's kappa).
- **Table 4:** Kendall's W and Friedman p-values for all 25 tasks.
- **Table 5:** LMentry prompt pairs with minor wording changes and large accuracy gaps (open models).
- **Table 6:** Kendall tau before/after filtering per metric.
- **Table 7:** LMentry minimal pairs with large gaps for OpenAI models.

## 7. Main findings and takeaways
- Single-template evaluation gives unreliable rankings and absolute scores; minor wording changes can flip rankings.
- Different metrics (MaxP, AvgP, CPS) produce different rankings, so the metric should match the use case.
- Automatic paraphrasing with light validation is reliable enough; manual filtering barely changes rankings.
- Closed OpenAI models are also prompt-sensitive.

## 8. Limitations / caveats (author-stated and your own observations)
- Paraphrases come from one LLM (GPT-3.5-Turbo) and one annotator; only a 375-item subset was double-annotated.
- Main study uses 16 open-source models; closed models are only evaluated on four LMentry tasks (small scale).
- Only 100 instances per template in the main study; the OpenAI average is a randomised estimate.
- Possible training-data leakage was not fully ruled out, which the authors partly address with post-training BBL paraphrases.
- Own observation: the text's 28%/46% figures for Flan-T5 do not map directly to the single-prompt numbers in Table 5; the source of these averages is not fully explained.
- Own observation: the LMentry evaluation script was found to have an error on one task ("ends with word"), which the authors exclude in Table 6.
- Own observation: the metric definitions (Sat, CPS) are heuristic and not justified theoretically.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports **prompt sensitivity**, **metrics**, and **taxonomy/intro** sections. It is the main empirical reference for showing that wording changes alone move LLM scores and rankings, and it proposes multi-prompt metrics. Cite as: Mizrahi et al. (2024) show that single-instruction evaluation gives unstable rankings, with Kendall's W often well below 0.85 across instruction paraphrases, and propose MaxP, AvgP and CPS as multi-prompt alternatives.

## 10. Notable references worth following up
1. Zhu et al. (2023), PromptBench: robustness of LLMs on adversarial prompts (arXiv:2306.04528).
2. Sun, Shaib and Wallace (2023), Evaluating the zero-shot robustness of instruction-tuned language models (ICLR 2024).
3. Efrat, Honovich and Levy (2023), LMentry benchmark (Findings of ACL 2023).
4. Sclar et al. (2023), Quantifying language models' sensitivity to spurious features in prompt design (ICLR 2024).
5. Voronov, Wolf and Ryabinin (2024), Mind your format: towards consistent evaluation of in-context learning improvements (arXiv:2401.06766).
