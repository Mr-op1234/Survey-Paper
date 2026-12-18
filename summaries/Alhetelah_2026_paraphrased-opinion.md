# Measuring LLMs' Sensitivity to Paraphrased Opinion Prompt
**Authors / Venue / Year / Identifier:** Bushra Alhetelah and Irfan Ahmad (KFUPM, Saudi Arabia) / WASSA 2026, 15th Workshop on Computational Approaches to Subjectivity, Sentiment & Social Media Analysis, pp. 52-59 / 2026 / No DOI or arXiv ID in the PDF. Dataset: Hugging Face `mazew2000/Paraphrased_Opinion_Prompt_Sensitivity_Dataset_POPS`
**Pages read:** 8 of 8 (all pages read, including references; figures and tables inspected as images)

## 1. One-paragraph overview
The paper measures how consistently five LLMs (GPT-3.5 Turbo, Claude 3.7 Sonnet, DeepSeek Reasoner, Gemini 2.0 Flash, LLaMA 3 70B) answer closed-ended opinion questions with Yes/No/Neither when the question is paraphrased. The authors build a dataset of 200 opinion questions, each with five LLM-generated paraphrases that were manually checked, and run all models at temperature 0 with a fixed system prompt. Consistency is measured with a majority-agreement rate, pairwise agreement, and Cohen's kappa against each model's answer to the original question. DeepSeek Reasoner and Gemini 2.0 Flash are most stable, Claude 3.7 Sonnet is internally consistent but disagrees most with other models, and GPT-3.5 Turbo and LLaMA 3 70B are the most sensitive by kappa.

## 2. Problem and motivation
LLMs are used for closed-ended decisions (surveys, screening, triage, public opinion analysis), where a semantically equivalent rewording should not flip the answer. Prior paraphrase-robustness work mostly targets open-ended generation or single domains (psychometrics, political surveys) and single-perspective metrics. The authors say no study had systematically measured Yes/No/Neither consistency under controlled paraphrase across several modern LLM families.

## 3. Method / approach
- **Dataset (POPS):** 200 original opinion questions across technology, public policy, work culture and education. Each has five paraphrases generated with ChatGPT-4o-mini, for 1,200 items total. One author manually checked each paraphrase for intent, framing and decision context. About 7% needed minor manual edits. Only one annotator was used, so no inter-annotator agreement was computed.
- **Prompt protocol:** a fixed system instruction ("You are a strict yes-or-no answerer... answer with exactly 'Yes', 'No', or 'Neither'"). Temperature 0. Requests were sent sequentially in batches of ten, with a 200 ms delay and no parallelism.
- **Metrics:**
  - Consistency Rate, Eq. (1): CR_q = (1/P) Σ_i I(a_{q,i} = a_q^maj), averaged over Q questions, with P = 5.
  - Pairwise Agreement, Eq. (2): PA(M1, M2) = (1/N) Σ_i I(a_i^(M1) = a_i^(M2)).
  - Cohen's kappa, Eq. (3): κ = (p_o − p_e)/(1 − p_e), computed between a model's answers to original and paraphrased prompts.
  - Mean CR with 95% confidence intervals across question groups.

## 4. Experimental setup
- **Models (Table 2):** Claude 3.7 Sonnet, LLaMA 3 70B (open weights, the only one that can be run locally), DeepSeek Reasoner, Gemini 2.0 Flash, GPT-3.5 Turbo. Parameter counts are undisclosed for four of the five models.
- **Perturbations:** LLM-generated paraphrases of the same question (synonym swaps, reordering, rewording), with no separate perturbation taxonomy.
- **Size:** 200 questions, 1,000 paraphrases, 5 models.
- **Metrics reported:** CR (with CIs), PA matrix, and kappa.

## 5. Key results
- **Mean CR (Fig. 1):** DeepSeek Reasoner about 0.91, Gemini 2.0 Flash about 0.90-0.91, Claude 3.7 Sonnet about 0.90, GPT-3.5 Turbo about 0.896, LLaMA 3 70B about 0.885. The y-axis starts at 0.82, which visually exaggerates the gaps. The confidence intervals overlap heavily.
- **Pairwise agreement (Fig. 2):** GPT-3.5 Turbo and LLaMA 3 70B agree most (92.9%). Gemini with LLaMA is 77.9%, Gemini with GPT-3.5 is 78.8%. DeepSeek agrees about 70-71% with most models. Claude agrees only 33-48% with every other model (33.25% with GPT-3.5, 47.58% with DeepSeek, 37.92% with Gemini, 33.75% with LLaMA).
- **Kappa (Fig. 3):** Claude 0.665, Gemini 0.642, DeepSeek 0.638, LLaMA 0.312, GPT-3.5 Turbo 0.307.
- The authors group the models into three profiles: high and stable (DeepSeek, Gemini), high but moderately variable (Claude, GPT-3.5), and lower and highly variable (LLaMA).

## 6. Figures, diagrams and tables
- **Table 1:** One original question ("Do you believe higher education should be provided at no cost to students?") and five paraphrases. Paraphrases vary wording and framing, for example "Should governments eliminate tuition fees...?"
- **Table 2:** Comparison matrix of the five models across parameters, reasoning orientation, context window, cost, latency, fine-tuning, safety and ideal use. Several cells are qualitative or unsupported (e.g., Gemini labelled "Paraphrase-robust").
- **Figure 1:** Bar chart of mean consistency rate per model with 95% CI error bars. Bars sit between about 0.885 and 0.911, on a truncated axis from 0.82 to 0.94.
- **Figure 2:** 5x5 heatmap of pairwise agreement (%), with the diagonal at 100. The Claude row and column are visibly darker (low agreement), and the GPT-3.5/LLaMA cell is brightest off-diagonal.
- **Figure 3:** Bar chart of Cohen's kappa per model. Claude, DeepSeek and Gemini are about 0.64-0.67. LLaMA and GPT-3.5 are about 0.31.

## 7. Main findings and takeaways
- Under greedy decoding, all five models give mostly consistent binary answers to paraphrases (CR about 0.89-0.91).
- Raw consistency and chance-corrected kappa rank the models differently. Raw CR hides a lot of chance agreement for GPT-3.5 and LLaMA.
- Claude's answers are self-consistent but diverge sharply from other models, so ensembles that include Claude need care.
- The authors argue that alignment and reasoning design matter more than parameter count, though parameter counts are not controlled.

## 8. Limitations / caveats (author-stated and your own observations)
- **Author-stated:** only temperature 0 was tested. The paraphrases were LLM-generated and manually checked, which may not capture human linguistic variety. The single annotator gave no inter-annotator agreement. Future work should include multilingual, open-ended and human-authored paraphrases.
- **Own observations:**
  - The "Neither" option is not analysed separately.
  - The text says Claude has "substantial agreement" (kappa 0.665) while also having the lowest pairwise agreement, which is a tension the authors do not resolve.
  - The majority-answer definition for CR is unclear, including whether the original answer counts.
  - The kappa "p_e" calculation is not specified.
  - Fig. 1 differences are about 1-2 points with overlapping CIs, and no significance test is reported.
  - The abstract's claim that alignment and reasoning matter more than model size is not tested, since sizes are undisclosed.
  - The introduction mentions "ethical considerations", but no such section appears.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **prompt sensitivity**, **stance instability** and **metrics** sections (and the taxonomy's closed-ended decision setting). Cite as: Alhetelah and Ahmad (2026) evaluate five LLMs on 200 opinion questions with five paraphrases each, showing high but unequal Yes/No/Neither consistency (CR about 0.89-0.91) and that chance-corrected kappa separates models more clearly than raw consistency.

## 10. Notable references worth following up
1. Haller, Vamvas and Jäger (2024), "Yes, no, maybe? Revisiting language models' response stability under paraphrasing for the assessment of political leaning" (LLM response stability under paraphrase).
2. Errica, Sanvito, Siracusano and Bifulco (2025), "What did I do wrong? Quantifying LLMs' sensitivity and consistency to prompt engineering" (NAACL 2025).
3. Ribeiro, Wu, Guestrin and Singh (2020), "Beyond accuracy: Behavioral testing of NLP models with CheckList".
4. Bhagat and Hovy (2013), "What is a paraphrase?" (Computational Linguistics).
5. Wang et al. (2021), "TextFlint: Unified multilingual robustness evaluation toolkit for natural language processing" (ACL 2021 demos).
