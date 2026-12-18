# Towards LLMs Robustness to Changes in Prompt Format Styles
**Authors / Venue / Year / Identifier:** Lilian Ngweta (Rensselaer Polytechnic Institute), Kiran Kate, Jason Tsay, Yara Rizk (IBM Research) / arXiv preprint (cs.CL), 9 Apr 2025 / arXiv:2504.06969v1 (proposes "Mixture of Formats", MOF)
**Pages read:** 9 of 9 (read all pages, including references, appendix, and all figures and tables)

## 1. One-paragraph overview
The paper studies style-induced prompt brittleness: LLM accuracy changes when only non-semantic formatting of few-shot examples changes (e.g., "Question:" vs "QUESTION:", spacing, separators). It proposes Mixture of Formats (MOF), a few-shot prompting recipe in which every demonstration is written in a different format, and each demonstration is rewritten to a new style by the prompt itself. Inspired by computer-vision work on learning from diverse styles, MOF aims to stop the model from tying a particular style to the target label. On 16 SuperNaturalInstructions tasks with four open LLMs, MOF is compared to traditional few-shot prompts using a spread metric (best minus worst accuracy over 10 format variants).

## 2. Problem and motivation
LLMs are sensitive to meaning-preserving prompt format changes (extra spaces, colon style, example order, choice of examples), which makes them unreliable in high-risk domains such as healthcare. Prior work either searches for the optimal prompt per task (APE, OPRO, ProTeGi, DSPy) or measures brittleness (FormatSpread, PromptEval, multi-prompt evaluation). The authors target mitigation of format-induced brittleness with a cheap, single-prompt method rather than per-task prompt search or costly ensembles (AMA, Template Ensembles).

## 3. Method / approach
- Starting point: a traditional few-shot prompt with 5 demonstrations, built with FormatSpread (Sclar et al., 2024). The paper creates 10 traditional prompt variants per dataset.
- MOF prompt: a modified FormatSpread produces 10 variants in which each of the 5 demonstrations uses a different format, plus an instruction: "Rewrite the example using a different format by only changing non-semantic tokens" (Figure 2).
- Evaluation (Algorithms 1 and 2): build the 10 variants, generate answers, score accuracy for each variant, then report max accuracy (best prompt), min accuracy (worst prompt), spread = max − min, and mean accuracy over all 10 variants.
- Setup: data D = {(X_n, Y_n)}; the paper uses 1,000 samples per dataset and batch size 100.
- Brittleness = spread, in [0, 1]; lower is better.

## 4. Experimental setup
- Models: falcon-11B, Llama-2-13b-hf, Llama-2-13b-chat-hf, Llama-3-70b-instruct.
- Datasets: 16 tasks randomly chosen from SuperNaturalInstructions (Table 3), e.g., task280 (stereotype categorization), task317 (stereotype detection), task1347 (semantic similarity), task1612 (SICK entailment), task1502 (HateXplain tweet type), task161/162/163/158 (letter/word counting), task190 (entailment), task905, task607, task320, task316, task1186, task1284 (quality evaluation).
- Metrics: accuracy per prompt variant; spread (max − min); mean accuracy across 10 variants.
- Baselines: traditional few-shot prompts only. Compared against Auto-CoT, APE, AMA, and Template Ensembles only as discussed, not run.
- Compute: "limited computational resources"; no run-to-run variance or significance test reported.

## 5. Key results
- Spread (Figure 3): MOF has lower or equal spread on most datasets. Examples read from Table 1 for Llama-3-70b-instruct: task1347 spread 0.276 (traditional) vs 0.071 (MOF); task1612 0.215 vs 0.064; task1502 0.223 vs 0.160; task280 0.049 vs 0.020.
- Exceptions where traditional prompts were better (text): task190 (Llama-3-70b), task1612 (Llama-2-13b-chat), task320 (falcon-11B).
- Best/worst prompts (Table 1, Llama-3-70b-instruct): MOF raises Min Accuracy on all six tasks shown, e.g., task280 0.811 → 0.880, task317 0.139 → 0.712, task1612 0.624 → 0.787. Max Accuracy improves on five of six; on task1502 the traditional max (0.666) is higher than MOF (0.639).
- Mean accuracy over 10 variants (Table 2): MOF is higher on most tasks; examples: Llama-3-70b task317 0.154 → 0.770, task280 0.836 → 0.890; Llama-2-13b task280 0.635 → 0.842, task317 0.564 → 0.725; falcon-11B task280 0.727 → 0.802. Traditional wins on some tasks, e.g., Llama-2-13b-chat task280 0.853 vs 0.841 and Llama-3-70b task1502 0.600 vs 0.593.
- Text claims a "46% reduction" in spread on task280 for Llama-2-13b. This is not checkable from Figure 3c, where the bars look much larger (about 0.52 traditional vs about 0.05 MOF); the basis for 46% is unclear.

## 6. Figures, diagrams and tables
- Figure 1: Two-panel pipeline. Top: a plain few-shot prompt ("Answer the following question", three Q/A pairs about Japan's capital, the 42nd US president, and the 2024 Olympics) fed to an LLM, which outputs "France". Bottom: the same content with uppercase QUESTION:/ANSWER: labels is fed to the same LLM, which outputs "Italy". A dashed arrow labeled "Small changes to the prompt format style sometimes change the predicted output" shows the flip.
- Figure 2: Side-by-side conversion. Left "Traditional prompt" (orange box): three plain Q/A examples. Right "MOF prompt" (green box): the first example keeps plain format, the second uses uppercase QUESTION/ANSWER labels, the third uses a lowercase "question:" style, with the instruction to rewrite each example in a different format. Caption lists dataset-specific formats (Passage::, Answer::, SYSTEM REFERENCE, Tweet:/Label:).
- Figure 3: Four bar charts (a) llama-3-70b-instruct, (b) llama-2-13b-chat, (c) llama-2-13b, (d) falcon-11B. X-axis: dataset IDs; y-axis: performance spread (0 to about 0.5–0.7). Orange = traditional, green = MOF. Green bars are mostly shorter; a few tasks show taller green bars.
- Algorithm 1 and Algorithm 2 (Appendix A): Step lists for the traditional and MOF evaluation pipelines. The only difference is that Algorithm 2 uses the modified FormatSpread with diverse styles inside the few-shot examples.
- Table 1: Min/Max accuracy for traditional and MOF prompts on Llama-3-70b-instruct, six tasks (bold = better).
- Table 2: Mean accuracy over 10 variants, four models, five tasks each.
- Table 3: The 16 SuperNaturalInstructions datasets with one-line descriptions.

## 7. Main findings and takeaways
- Style-induced brittleness is real and sizable (spreads up to about 0.5 to 0.7 in Figure 3).
- A simple few-shot change, giving each demonstration a different format, reduces spread on most tasks and raises both min and mean accuracy in many cases.
- MOF gives no free lunch: it is worse on some tasks, and the authors say they have not analyzed why.
- Gains are reported across the four models tested (falcon-11B, two Llama-2-13b variants, Llama-3-70b-instruct), though the gains are not uniform.

## 8. Limitations / caveats
- Author-stated: MOF fails on some datasets and this is left for future work; only few-shot prompting was tested; CoT, APE, AMA and Template Ensembles are not compared experimentally; larger models (GPT-4, Claude 3.5 Sonnet, Falcon 40B, Llama 3.1 405B) are future work.
- Own observations: only 16 tasks, four models, 1,000 samples per task; no variance estimates, confidence intervals or significance tests, though the appendix says "significant" improvements; the spread metric depends on 10 specific variants; Table 2 shows traditional prompts ahead on several tasks; the 46% figure in the text is not clearly reproducible from Figure 3; Table 2 header is lower-case "task" in one panel (minor).

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the prompt sensitivity and mitigation sections, and the taxonomy's format-level (non-semantic) perturbation category. Its spread metric (max − min over format variants) is a useful metric example. Cite as: Ngweta et al. (2025) show that giving each few-shot demonstration a different surface format (MOF) reduces format-induced accuracy spread on most of 16 SuperNaturalInstructions tasks across four LLMs (arXiv:2504.06969).

## 10. Notable references worth following up
1. Sclar et al., 2024. "Quantifying language models' sensitivity to spurious features in prompt design" (FormatSpread, ICLR 2024).
2. Voronov et al., 2024. "Mind your format: Towards consistent evaluation of in-context learning improvements" (arXiv:2401.06766).
3. Polo et al., 2024. "Efficient multi-prompt evaluation of LLMs" (PromptEval, arXiv:2405.17202).
4. Arora et al., 2022. "Ask me anything: A simple strategy for prompting language models" (ICLR 2023).
5. He et al., 2024. "Does prompt formatting have any impact on LLM performance?" (arXiv:2411.10541).
