# MultiQ&A: An Analysis in Measuring Robustness via Automated Crowdsourcing of Question Perturbations and Answers
**Authors / Venue / Year / Identifier:** Nicole Cho, William Watson (J.P. Morgan AI Research) / arXiv preprint (cs.CL), AAAI-style format / 2025 (arXiv v1, 6 Feb 2025) / arXiv:2502.03711
**Pages read:** 16 of 16 (read all pages, including figures, tables, references and the disclaimer)

## 1. One-paragraph overview
MultiQ&A is a pipeline that stress-tests the robustness and consistency of LLM answers. For each original question, a gpt-3.5-turbo "Query Rewriter" produces v+1 lexically different paraphrases (the first is the unchanged original). Independent gpt-3.5-turbo "Answer Generator" agents answer each variant, and an "Aggregator" clusters, re-ranks and scores the answers with supervised metrics (when ground truth exists) and unsupervised metrics (rater agreement and entropy). The authors run this on 376,201 questions across 12-13 QA datasets, producing 1,881,005 variations and 2,257,206 answers.

## 2. Problem and motivation
LLMs are sensitive to input phrasing (Zhang et al. 2022; Moradi and Samwald 2021), and existing benchmarks often do not measure this. Hallucination mitigation via retrieval (RAG) is discussed as one remedy, but the authors argue for an external evaluation that does not need internal access. The goal is an "IQ test" for LLM answers that works through the public interface and can support institutional adoption by quantifying confidence, consistency and hallucination.

## 3. Method / approach
- **Query Rewriter:** single prompt "Rewrite the question in n radically different ways", temperature 1.0. Perturbation set Q = T(q0) = [I(q0), T1(q0), ..., Tv(q0)], where T0 is the identity so q0 is always kept.
- **Answer Generator:** |Q| = v+1 independent agents, no shared context, temperature 1.0. Three prompt formats (Table 2): Extractive (Context / Question / Answer), Multiple Choice (question plus lettered options, options kept in fixed order), Abstractive (Question / Short Answer).
- **Aggregator:** semantic clustering using Sentence-BERT, within-cluster re-ranking against q0 by cross-encoder similarity, then metric computation. Reported "cohort" values use 1,000 random permutations of rater order to simulate large-scale item analysis.
- **Metrics (Section 5):** accuracy A = (1/n) sum m(f(x_j), y_j); worst-case robustness Omega = mean of min over perturbations (lower bound); best-case robustness O = mean of max (upper bound); plurality-vote accuracy Y-hat. Stated ordering: Omega <= min(Y-hat, A) <= max(Y-hat, A) <= O. Agreement: item difficulty mu_D, normalized entropy H_eta, Gibbs M2 index, Fleiss' kappa. Reliability: Cronbach's alpha (KR-20 for binary data). Random-guess limits are derived (Omega tends to 0; O tends to 1 - ((k-1)/k)^(v+1)).

## 4. Experimental setup
- **Model:** gpt-3.5-turbo only (all agents).
- **Datasets:** Extractive: SQuADv2. Multiple choice: TruthfulQA, PIQA, MMLU, OpenBookQA, BoolQ, SciQ, ARC-Challenge, ARC-Easy, MathQA. Abstractive: SQuADv2, TruthfulQA, WikiQA, SciQ, HotpotQA, TriviaQA. Table 1 lists 12 datasets, the conclusion says 13, and the tables show 13 distinct names; the paper is internally inconsistent here.
- **Size:** 376,201 questions; 85,892 extractive, 81,697 MC, 208,612 abstractive answers (Table 5). Token use: 717,530,842 total.
- **Perturbations:** v+1 paraphrases per question; the text reports v = 5 for abstractive runs. Table 3 shows examples (e.g., "How do you cut up a watermelon?" to "Could you share some tips on how to cut a watermelon into bite-sized pieces?").

## 5. Key results
- Table 5 (unweighted averages, AVG): Extractive Base 93.6, Worst 71.6, Best 98.1, kappa 77.2, alpha 99.1. MC Base 76.4, Worst 46.6, Best 91.3, kappa 63.3, alpha 83.0. Abstractive Base 59.1, Worst 38.4, Best 71.3, kappa 69.4, alpha 79.6. Total Base 71.4, Worst 45.1, Best 84.8, alpha 82.7.
- Ranking: Extractive > Multiple Choice > Abstractive (Section 6).
- Text: 75% agreement among perturbations and 79.3% agreement on the validation set; mean MC accuracy 67.6% (MMLU 0-shot), 60.4% (TruthfulQA), 83.8% (ARC-C), 92.8% (ARC-E), 80.1% (PIQA), 71.5% (BoolQ), 72.2% (TriviaQA).
- SQuADv2 extractive (Table 4): train Base 91.9, Worst 68.6, Best 97.3; val Base 95.2, Worst 74.5. Text: failure rate 13% (train) and 9.4% (validation).
- MathQA is the outlier (Table 4 and Section 6.2): low Base and Worst (val Worst 9.4), low mu_D, about 30% rater agreement, and low reliability (text reports Cronbach alpha of about 42.8% on test, while Table 4 lists 45.2 for test, which is inconsistent).
- Content filtering: 2,293 failed calls (1,081 AttributeError, 1,212 InvalidRequestError), concentrated in MMLU (638) and TriviaQA (326).

## 6. Figures, diagrams and tables
- **Figure 1 (system overview):** left column "Query Rewrite (LLM)" boxes T0(q0)...T5(q0) each with a reworded question; arrows pass q0-q5 to "Generator (LLM)" boxes QA(q0)...QA(q5) showing answer letter and percentage with green check or red X marks. Output a0-a5 flows down to an "Aggregator" box (supervised: Answer C 50%, Acc 50.5%, Mode Acc 100%, Omega 0%, O 100%; unsupervised: H 27%, M2 18.5%, kappa 2.2%, alpha 34.4%) and a "Cohorts" panel that groups answers into clusters C/A/D. Shows the worked example: the same question yields correct and incorrect answers across paraphrases.
- **Table 1:** 13 datasets by domain (falsehoods, physical, yes/no, STEM, humanities, social sciences, science, math, Wikipedia, general) with example questions and answers.
- **Table 2:** prompt templates for Extractive (context, question, "Answer:"), MC (question plus A)-Z) options) and Abstractive (question, "Short Answer:").
- **Table 3:** six paraphrases per question for each dataset, colour-coded by scenario; shows lexical variety with preserved meaning.
- **Table 4:** per-dataset, per-split results for Base, Mode, Worst, Best, mu_D, H_eta, M2, kappa, alpha and a reliability column.
- **Table 5:** aggregated AVG and weighted (WAVG) results by scenario and in total.

## 7. Main findings and takeaways
- gpt-3.5-turbo's plurality answer is usually stable, with high internal consistency on most datasets, but worst-case accuracy falls well below baseline accuracy, especially in MC (Worst 46.6 vs Base 76.4 on average) and abstractive settings.
- Presenting context (extractive) makes the model most robust.
- Fixed answer choices (MC) help consistency but do not remove sensitivity.
- Dataset-level difficulty (MathQA, some abstractive sets) drives most variation.

## 8. Limitations / caveats
- **Author-stated:** the paper calls MultiQ&A an "IQ test" for LLMs; it is a method for measuring consistency and robustness rather than a fixed benchmark. The J.P. Morgan disclaimer states the paper is not investment advice.
- **My observations:** only one model (gpt-3.5-turbo, an older model) is tested, so results may not generalise. Perturbations are themselves LLM-generated, and I saw no human check that paraphrases preserve meaning. Dataset counts (12 vs 13) and the MathQA alpha value are inconsistent between text and tables. Abstractive scoring uses heuristics (cosine >60%, Levenshtein distance), which can misjudge correctness.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports **prompt sensitivity**, **uncertainty/LLM-judge** (agreement and entropy metrics) and **metrics** sections, and partly **taxonomy** (extractive vs MC vs abstractive). Cite as: Cho and Watson (2025) propose MultiQ&A, which generates v+1 LLM paraphrases per question and measures worst-case, best-case and agreement-based robustness of gpt-3.5-turbo across 376k questions.

## 10. Notable references worth following up
1. Zhang, Pan, Tan and Kan (2022), Interpreting the Robustness of Neural NLP Models to Textual Perturbations (arXiv:2110.07159).
2. Moradi and Samwald (2021), Evaluating the Robustness of Neural Language Models to Input Perturbations (arXiv:2108.12237).
3. Mirzadeh et al. (2024), GSM-Symbolic (arXiv:2410.05229).
4. Reimers and Gurevych (2019), Sentence-BERT (EMNLP).
5. Azaria and Mitchell (2023), The Internal State of an LLM Knows When It's Lying (arXiv:2304.13734).
