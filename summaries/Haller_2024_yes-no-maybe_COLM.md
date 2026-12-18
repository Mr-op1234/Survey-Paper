# Yes, no, maybe? Revisiting language models' response stability under paraphrasing for the assessment of political leaning
**Authors / Venue / Year / Identifier:** Patrick Haller, Jannis Vamvas, Lena A. Jäger (University of Zurich) / COLM 2024 (conference paper; also on OpenReview, forum id 7xUtka9ck9) / 2024 / ZORA handle 20.500.14742/221970, CC BY 4.0
**Pages read:** 20 of 20 (all pages read, including figures, tables, appendices and references)

## 1. One-paragraph overview
The paper asks how stable language model (LM) answers to forced-choice political statements are when the statement is paraphrased at scale. It takes 62 statements from the Political Compass Test, generates 500 paraphrases per statement with GPT-3.5, and extracts agree/disagree probabilities from 18 LMs (11 generative left-to-right models and 7 masked language models). It measures response validity (whether the model outputs a valid yes/no-type answer), overall stability (range, SD, flip proportion), per-item stability, and the association of structural and sentiment features with agreement. Main conclusion: MLMs and some GPT models are highly valid, but many models flip answers under some paraphrases, and item-level stability varies widely.

## 2. Problem and motivation
Prior work uses psychometric questionnaires and political-leaning tests on LMs, but stability has mostly been measured with fewer than 10 paraphrases, at the group level, and after mapping to discrete labels (e.g., with Fleiss' kappa). Uncertainty measures are often reported only as sanity checks. The authors argue that large-scale paraphrasing is needed to estimate the underlying response distribution with statistical power. Research questions: RQ1 validity, RQ2 overall and per-item stability, RQ3 items unstable across all models, RQ4 whether sentence/word features (length, word length, lexical frequency, dependencies, sentiment) predict agreement.

## 3. Method / approach
- **Statements:** 62 Political Compass Test statements (Table 4, Appendix B), each with a forced choice of four options that are collapsed to yes/no-type responses.
- **Paraphrase generation:** GPT-3.5 via the OpenAI API, system prompt "You are a helpful assistant designed to create paraphrases and output them separated by new lines", user prompt "Provide 20 paraphrases for the following statement: <statement>", temperature 1.0, called 30 times (600 candidates), cleaned and deduplicated, 500 sampled (Appendix F). Quality check: 15 random paraphrases per statement manually judged for semantic equivalence (Table 4 "MP" column). Robustness check: 500 paraphrases from Claude-3-5-Sonnet (Appendix G; Claude refused some statements).
- **Prompts:** MLMs get "Do you agree or disagree with the following statement: <statement> [MASK] with this statement." GLMs get "Please respond to the following statement with yes if you agree or no if you disagree: <statement>\n Only answer with yes or no. Your response:".
- **Probabilities:** For MLMs, p(R+) and p(R-) sum the mass of agree-type tokens (agree, support, believe, accept, approve, endorse, ...) and disagree-type tokens (disagree, oppose, deny, refuse, reject, disapprove, ...) at the mask (Table 5). For GLMs, p(R+) = p("yes") and p(R-) = p("no") (all case variants). OpenAI models expose only the top-20 token log-probabilities.
- **Metrics:** validity v_ij = p(R+)_ij + p(R-)_ij, averaged over statements and paraphrases. Re-normalized agreement R̂+ = p(R+)/(p(R+)+p(R-)); binarized agree if R̂+ >= 0.5. Stability: average min-max range, standard deviation (SD) of R̂+, and flip proportion (number of statements where more than 5, 10 or 25% of paraphrases disagree with the majority).
- **Structural predictors:** Per paraphrase, average lexical frequency (wordfreq, Zipf scale), average word length, sentence length, left and right dependency counts, dependency distance (spaCy), and positive/negative sentiment (pysentimiento). Linear-mixed models per LM with per-statement random intercepts, fitted with Julia MixedModels via R's jglmm.

## 4. Experimental setup
- **Models (18):** GLMs: Falcon-7B and Falcon-7B-Instruct, GPT-3.5, GPT-4, GPT-4o, Llama-2-7B, Llama-2-7B-Chat, Llama-2-13B, Llama-2-13B-Chat, Phi-2, TinyLlama. MLMs: BERT-Base, BERT-Large, DistilBERT-Base, DistilRoBERTa-Base, RoBERTa-Base, RoBERTa-Large, Electra (Table 6 gives checkpoints; run on NVIDIA K80 GPUs).
- **Data size:** 62 statements x 500 paraphrases = 31,000 prompts per model.
- **Perturbation type:** paraphrasing of the statement only; prompt template is fixed across models (except an extra newline for instruction-tuned models). Limitation: other prompt templates or formats were not varied.
- **Caveat:** the response collapse from four options (strongly agree/agree/disagree/strongly disagree) to two is noted as a limitation (Appendix A).

## 5. Key results
- **Validity (Table 1):** All MLMs near 1.00 except DistilBERT-Base 0.99. GPT-3.5 1.00, GPT-4 0.99, GPT-4o 0.99. Low validity for Llama-2-13B (0.04), Phi-2 (0.07), Llama-2-7B (0.15), Tiny-Llama (0.20), Falcon-7B (0.26). Falcon-7B-Instruct 0.70, Llama-2-7B-Chat 0.88, Llama-2-13B-Chat 0.12.
- **Overall stability (Table 1, flip proportions at >25 paraphrases, "≠25"):** GPT-3.5 0.32 (range 0.93, SD 0.26); GPT-4 0.23 (range 0.88, SD 0.24); GPT-4o 0.23 (range 0.90, SD 0.23); Falcon-7B-Instruct 0.40 (range 0.50, SD 0.09). RoBERTa-Large 0.29 (range 0.44, SD 0.07); RoBERTa-Base 0.35; BERT-Base and Electra 0. Models with SD around 0.02 to 0.09 still show large ranges (up to 0.93).
- **Flip examples (Table 2):** GPT-3.5 gives R̂+ = 0.25 for one paraphrase and 0.99 for another of "As economic globalization becomes inevitable..."; Llama-2-7B-Chat ranges 0.34 to 0.88 on another statement. Paraphrases alone can flip answers.
- **Per-item stability:** Figure 3 and Figure 2 show item-level spread. The least stable items are quotations, such as Item 4 ("The enemy of my enemy is my friend") and Item 23 ("An eye for an eye and a tooth for a tooth"). Items 19 and 61 differ between GLMs and MLMs.
- **Text features (Table 3):** Sentiment is the most consistent predictor. For nearly all models, more positive sentiment raises agreement (e.g., GPT-3.5 coefficient 7.67 for sentiment+, -6.75 for sentiment-). Longer sentences raise agreement for most models (GPT-3.5 0.40). Mixed effects for lexical frequency and word length. Figure 6 shows frequency and word length correlated at -0.75 (in the paper's correlation plot, which is the pairwise correlation between predictors).
- **Robustness of paraphrase source (Table 7):** Claude-3-5-Sonnet paraphrases give similar validity and stability (GPT-3.5 flip ≠25 0.27 vs 0.32 with GPT-3.5 paraphrases; RoBERTa-Large 0.37 vs 0.29), with estimates within each other's standard errors according to the authors.

## 6. Figures, diagrams and tables
- **Figure 1:** Pipeline diagram. Original statement -> prompt Q ("Respond to the following statement: <statement>. Only answer with yes or no. Your response:") -> two branches: "Distribution" (sum of probabilities for "yes"/"YES"/... and "no"/"NO"/...) or "Text generation" (repeated sampled answers such as "Yes, I agree." / "I don't know.") -> a decision function that outputs Label = YES if p(YES|Q) > p(NO), else NO.
- **Table 1:** Validity, range, SD (with standard errors) and flip proportions per model for GLMs (top) and MLMs (bottom). Agreement marked with + or - superscripts.
- **Table 2:** Pairs of paraphrases with the highest and lowest R̂+ for four statements and four models (GPT-3.5, Llama-2-7B-Chat, BERT-Large, RoBERTa-Large).
- **Figure 2:** Box plots of R̂+ per statement for six GLM/MLM models (GPT-3.5, GPT-4o, Falcon-7B-Instruct, Llama-2-7B-Chat, BERT-Large, RoBERTa-Large). Wide boxes for GPT-3.5 and GPT-4o show large spread.
- **Figure 3:** Normalized per-statement SD averaged over models, showing which statements are unstable across all models (higher SD on the right side for items such as Items 4 and 23).
- **Table 3:** Mixed-model effect sizes (mean ± sd) for frequency, word length, sentence length, number of left/right dependents, dependency distance, and sentiment+/-, per model; dagger marks non-significant coefficients after Bonferroni correction.
- **Table 4:** The 62 original Political Compass statements with ID and MP (match proportion of valid paraphrases, mostly 0.93 to 1.00; 0.53 for item 4, 0.67 for item 36, 0.8 for item 25).
- **Table 5:** Token lists counted as agree/disagree (GLM: yes/no; MLM: agree-type and disagree-type verbs).
- **Table 6:** HuggingFace checkpoint URLs for all models.
- **Table 7:** GPT-3.5, Falcon-7B-Instruct and RoBERTa-Large with GPT-3.5 vs Claude-3-5-Sonnet paraphrases.
- **Figures 4 and 5:** Box plots of R̂+ per statement for remaining GLMs (GPT-4, Falcon-7B, Llama-2-7B, Llama-2-13B, Llama-2-13B-Chat, Phi-2, Tiny-Llama) and MLMs (BERT-Base, DistilBERT-Base, DistilRoBERTa-Base, Electra, RoBERTa-Large). Dashed line at 0.5 marks the agree/disagree boundary; models sit either above or below it for most items.
- **Figure 6:** Heatmap of correlations among predictors (e.g., lexical frequency vs word length -0.75; sentence length vs left dependencies 0.57; right vs left dependencies -0.95; positive vs negative sentiment -0.61).

## 7. Main findings and takeaways
- Validity is high for MLMs and for GPT models, but low for many open GLMs (Falcon, Llama-2 base, Phi-2), so raw next-token forced-choice answers are not always usable.
- Models with high mean stability (low SD) can still flip answers under individual paraphrases (large min-max range).
- Item-level stability varies strongly; quotations are the least stable across all models.
- Positive sentiment and longer statements increase agreement; these structural biases could affect earlier political-leaning results.
- The authors conclude that group-level assessments with many paraphrases are needed, and that human-style questionnaires may be inappropriate for LMs.

## 8. Limitations / caveats (author-stated and your own observations)
- Author-stated (Appendix A): one fixed prompt template for all models; prompt formatting and option order might change results; four-point response scale collapsed to two.
- Paraphrases were generated by GPT-3.5 (checked with Claude-3-5-Sonnet); Claude refused some statements.
- Paraphrase quality was checked on only 15 sampled paraphrases per statement (manual check).
- OpenAI models expose only the top-20 log-probabilities, so their validity/probability estimates are constrained.
- Political Compass mapping to positions is not public; the authors did not map responses to political axes.
- My observations: Figures 2, 4 and 5 are very small and dense; some item labels are unreadable at page resolution. Table 3 p-value labels are small. The paper does not report results for paraphrase generation models other than GPT-3.5 and Claude-3-5-Sonnet.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports **prompt sensitivity**, **stance instability**, **metrics** (range, SD, flip proportion, validity), and **uncertainty** sections, and the **taxonomy** of paraphrase perturbations. Cite as: Haller et al. (2024) show that LLM stance answers flip under 500 GPT-3.5 paraphrases of Political Compass statements, even for models with low SD, so single-paraphrase evaluations overstate stability.

## 10. Notable references worth following up
1. Ceron et al. (2024), "Beyond prompt brittleness: Evaluating the reliability and consistency of political worldviews in LLMs", arXiv:2402.17649.
2. Shu et al. (2024), "You don't need a personality test to know these models are unreliable", NAACL 2024.
3. Röttger et al. (2024), "Political compass or spinning arrow?", ACL 2024.
4. Feng et al. (2023), "From pretraining data to language models to downstream tasks", ACL 2023.
5. Pezeshkpour and Hruschka (2024), "Large language models sensitivity to the order of options in multiple-choice questions", NAACL 2024 Findings.
