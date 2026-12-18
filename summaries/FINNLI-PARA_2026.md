# Same Meaning, Different Wording: Evaluating Paraphrase Robustness in Financial Natural Language Inference
**Authors / Venue / Year / Identifier:** Yike Li (Swarthmore College), Adam Poliak (Bryn Mawr College). Proceedings of the 11th Workshop on Financial Technology and Natural Language Processing (FinNLP), pp. 424-433, Association for Computational Linguistics, October 2026. No arXiv or DOI identifier is printed on the pages read.
**Pages read:** 10 of 10 (read all pages, including the prompt appendix and references)

## 1. One-paragraph overview
The paper introduces FINNLI-PARA, a paraphrased version of the FinNLI financial NLI benchmark (Magomere et al., 2025). For each FinNLI hypothesis in the 1,247-example test set, the authors generate three paraphrases (lexical, syntactic, plain-language), giving 3,741 paraphrased hypotheses. A human audit of 1,755 pairs finds that 98.35% of paraphrases keep the original NLI label. Eleven model-prompt configurations (two fine-tuned encoders, three instruction-tuned LLMs under up to three prompting setups) are then evaluated on the original and paraphrased sets. Paraphrasing lowers macro-F1 by 1.5-3.4 points and flips 7.9-12.3% of predictions, so strong aggregate FinNLI scores do not imply robustness to rewording.

## 2. Problem and motivation
Financial NLI benchmarks carry one hypothesis per example, so high macro-F1 does not show whether a model's predictions survive equivalent rewordings of the same financial claim. The authors argue this matters in finance, where quantities, comparatives, modality and temporal relations must stay fixed while wording varies across reports, filings and earnings calls. The paper positions itself as a complement to aggregate benchmark scores (Section 1, Section 2).

## 3. Method / approach
- **Source data:** The FinNLI training split is left unchanged. The 1,800-example development split was used to validate the paraphrasing procedure, then the procedure was applied to the 1,247 test examples (Section 3).
- **Controlled generation:** Three variants per hypothesis. Lexical changes word choice while keeping sentence structure. Syntactic changes structure, voice or clause organization. Plain-language restates the proposition more directly. Paraphrasing is done independently of any evaluated model (Section 2).
- **Generator:** Qwen3 8B run locally via Ollama, temperature 0.8, top-p 0.9, top-k 40. The prompt (Appendix A) gives the hypothesis only, not the premise or gold label, and requires preserving named entities, numbers, percentages, currencies, units, negation, modality, comparatives, quantifiers and tense, with output as JSON.
- **Metrics:** Macro-F1 on original and paraphrased sets; prediction-change rate (share of original-paraphrase pairs with different predicted labels); "harmful" changes (correct to incorrect) and "helpful" changes (incorrect to correct).

## 4. Experimental setup
- **Models:** Encoders RoBERTa-Large and BART-Large-MNLI, fine-tuned on the FinNLI training split with Magomere et al. hyperparameters. LLMs Phi-3 14B, Llama 3.3 70B and Mistral Medium 3.5, all run locally via Ollama.
- **Prompts for LLMs:** ZS (zero-shot), ZSAG (zero-shot with annotation guidelines), FSAG (few-shot with guidelines). Prompts are copied from Magomere et al. (Appendix A). Encoders have no prompt.
- **Data:** 1,247 test examples and 3,741 paraphrases. The human audit covers a stratified sample of 585 examples (1,755 pairs).
- **Human audit:** The first author judged meaning and label preservation; the second author spot-checked and adjudicated ambiguous cases. Only one main annotator.

## 5. Key results
- **Table 1:** RoBERTa-Large drops 73.58 to 70.86 macro-F1 (-2.71), with 12.16% prediction change. BART-Large-MNLI drops 74.26 to 71.65 (-2.61), with 11.20% change. Best original F1 is Mistral Medium 3.5 FSAG at 79.38 (paraphrase 77.32, -2.05, 11.28% change). Smallest drop is Mistral Medium 3.5 ZSAG (-1.50). Largest drop is Phi-3 14B ZSAG (-3.41, 12.16% change). Prediction-change range across all configurations is 7.91% (Llama 3.3 70B ZS) to 12.27% (Mistral ZSAG).
- **Table 2:** Human quality. Lexical: 97.27% semantic equivalence, 99.15% label preservation. Syntactic: 96.24%, 98.12%. Plain-language: 94.19%, 97.78%. Overall 95.90% semantically equivalent and 98.35% label-preserving.
- **Table 3 (transitions across 11 configurations):** Entailment to neutral 29.42%, neutral to entailment 27.69%, contradiction to neutral 18.79%, neutral to contradiction 14.79%, entailment to contradiction 4.18%, contradiction to entailment 5.15%. About 90.7% of changes cross the neutral boundary.
- **Text, Section 5:** Averaged across systems, 6.3% of pairs go correct to incorrect and 3.9% go incorrect to correct. Of changed pairs, 58.3% are harmful, 35.7% helpful, 6.0% between two incorrect labels. Syntactic paraphrases give the largest net harm (3.2 points), versus about 2.0 for lexical and plain-language.
- **Sensitivity check:** Restricting to human-validated paraphrases still gives 8.7-13.5% prediction change.

## 6. Figures, diagrams and tables
- **Figure 1 (page 1):** Example with a premise about a 10% stock price rise if a merger is approved, and an original hypothesis. Three stacked rows show lexical, syntactic and plain-language paraphrases, each with an "Entailment" pill label. Shows that all four hypotheses share the same label.
- **Figure 2 (page 3):** Grouped bar chart. X-axis: lexical, plain-language, syntactic. Y-axis: prediction-change rate (%), roughly 0-16. Bars are colored by gold label (entailment green, contradiction orange, neutral blue) with standard-error bars. Neutral is consistently the tallest bar, and the syntactic neutral bar is the highest of the chart. Exact values are small and only partly legible.
- **Table 1 (page 3):** Per-system and per-prompt original F1, paraphrase F1, delta F1, prediction-change %, harmful % and helpful %. Covers 2 encoders and 9 LLM configurations.
- **Table 2 (page 4):** Human semantic-equivalence and label-preservation rates per paraphrase type.
- **Table 3 (page 4):** 3x3 transition matrix (original label rows, paraphrased label columns) with percentages summing to 100.02 due to rounding.
- **Appendix A prompts (pages 8-10):** Paraphrase generation prompt with strict preservation rules and JSON output; ZS, ZSAG and FSAG classification prompts, with FSAG showing three worked examples.

## 7. Main findings and takeaways
- Strong FinNLI performance does not guarantee robustness to paraphrase. The strongest LLM configuration still changes about 11% of predictions.
- Neutral hypotheses are the least stable, and most changes involve the neutral class.
- Changes are more often harmful than helpful. Contradiction to neutral is more frequent than neutral to contradiction.
- Syntactic reformulations cause the most damage. Lexical changes are the most benign.
- Prompt guidance (ZSAG, FSAG) generally raises F1 but does not consistently reduce prediction change.

## 8. Limitations / caveats
- **Author-stated:** One LLM (Qwen3 8B) generates all paraphrases. Lexical, syntactic and plain-language categories are operational, not perfectly isolated. Validation is by a single main annotator, not independent multiple annotators. FinNLI's license restricts redistributing derivative text, so only code, prompts and metadata will be released. The public FinNLI test set contains only the Llama-generated portion of the full test set (footnote 1).
- **Own observations:** Section 5 refers to "Llama 3.1 70B" while Table 1 lists Llama 3.3 70B, so the model version is inconsistent in the text. The paper does not report variance across seeds or significance tests for the F1 drops. Figure 2 values are hard to read exactly. The human audit covers only about 585 of 1,247 examples.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **domain NLI** section and the **prompt sensitivity / metrics** section: it provides a human-validated paraphrase benchmark, prediction-change and harmful/helpful metrics, and an analysis of label-transition asymmetries. It also informs the **stance instability** discussion, since neutral labels flip most. Cite as: Li and Poliak (2026) introduce FINNLI-PARA, a human-validated paraphrase extension of FinNLI, and show that eleven model-prompt configurations change 7.9-12.3% of predictions under meaning-preserving rewording despite high original F1.

## 10. Notable references worth following up
1. Magomere et al. (2025), FinNLI: Novel dataset for multi-genre financial natural language inference, Findings of NAACL 2025 (the source benchmark).
2. Verma et al. (2023), Evaluating paraphrastic robustness in textual entailment models, ACL 2023 (closest method precedent using a T5 paraphraser).
3. Srikanth et al. (2024), How often are errors in natural language reasoning due to paraphrastic variability?, TACL 12.
4. Zgreabăn et al. (2025), MERGE: Minimal expression-replacement generalization test for NLI, arXiv:2510.24295.
5. Proebsting and Poliak (2025), Biases in large language model-elicited text: A case study in natural language inference, COLING 2025.
