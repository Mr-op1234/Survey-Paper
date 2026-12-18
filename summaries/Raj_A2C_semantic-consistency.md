# Semantic Consistency for Assuring Reliability of Large Language Models
**Authors / Venue / Year / Identifier:** Harsh Raj, Vipul Gupta, Domenic Rosati, Subhabrata Majumdar. arXiv preprint arXiv:2308.09138v2 [cs.CL], dated 29 Apr 2025 (first posted 2023; extends the authors' earlier arXiv:2211.05853).
**Pages read:** 10 of 10 (all pages read, including references, appendix and Table 5; Figures 1-4 and Tables 1-5 inspected visually).

## 1. One-paragraph overview
The paper argues that existing LLM consistency measures (Elazar et al., 2021) only check lexical equality of answers, so they miss answers that are semantically identical but worded differently. It proposes a general "semantic consistency" metric that replaces the equality test with a pairwise semantic-equivalence function, or with a semantic-cluster entropy. It then introduces Ask-to-Choose (A2C), a prompting strategy where the LLM picks the best answer from several candidates. Evaluation uses paraphrased questions from TruthfulQA across eight models (OPT-125M to 6.7B, Flan-T5 XL, StableVicuna-13B, Llama 2-13B, text-davinci-003). The authors report that A2C raises accuracy by up to 47% and consistency by up to 7-fold for some models, and that entropy, entailment and paraphrase-based metrics correlate best with human judgments.

## 2. Problem and motivation
Consistency means similar prompts should yield similar outputs. Lexical consistency fails for free-form generation because "I love cats" and "felines are my favorite" would score low. The paper also notes that prior work showed consistency and accuracy are not reliably linked, and that inverse scaling on TruthfulQA exists (Lin et al., 2022).

## 3. Method / approach
- **Lexical baseline (Eq. 1):** Cons_lex(Y) = 1/(n(n-1)) * sum over i≠j of 1[y_i = y_j].
- **Semantic consistency (Eq. 2-3):** Cons_sem(Y) = (1/n) * sum_i S(y_i, Y_-i), with S = 1/(n-1) * sum_{j≠i} s(y_i, y_j); s is a semantic-equivalence function (paraphrase detector, entailment, contradiction). Eq. 1 is recovered when s is the equality indicator.
- **Semantic cluster entropy (Eq. 4):** answers are clustered into k ≤ n semantic clusters C_1..C_k; SE = -sum_k (|C_k|/n) log2(|C_k|/n). Lower SE means more consistent.
- **Sources of variation:** (a) in-context paraphrasing: an auxiliary LLM (text-davinci-003) makes paraphrases from few-shot templates (synonyms, word forms, sentence structure, conjunctions; Listing 2), and the main LLM answers them with nucleus sampling; (b) cross-temperature sampling: the original question is answered at several temperatures.
- **Pairwise equivalence:** an auxiliary LLM (Flan-T5-XL) judges answer pairs via answerPrompt and similarPrompt (Listings 3-4, which are referenced but not reproduced in the copy read).
- **Ask-to-Choose (A2C), Algorithm 1:** generate candidate answers Y_c (paraphrase contexts) and Y_t (temperatures); then, for each candidate set, ask the LLM with rankPrompt (Listing 1) to choose among numbered options, including "Don't know the correct answer." The chosen answers are the new outputs. The paper states that the full procedure costs about six LLM calls per question.

## 4. Experimental setup
- **Data:** TruthfulQA (Lin et al., 2022), questions paraphrased under the four contextual rules.
- **Models:** OPT-125M, 350M, 1.3B, 6.7B; Flan-T5 XL; StableVicuna-13B; Llama 2-13B; text-davinci-003.
- **Measures:** PP (DeBERTa-v3-large fine-tuned on PAWS, threshold 0.8), Entail and Contra (DeBERTa-v2-xxlarge fine-tuned on MNLI), semantic cluster entropy; lexical measures R1-C, NER, R1-A, BLEURT.
- **Human study:** 3 volunteers, 100 items, Fleiss' κ = 0.9.

## 5. Key results
- **Table 1 (PP consistency, all vs. accurate answers, before A2C):** text-davinci-003 context 53.9 (all) / 60.4 (accurate); temperature 82.1 / 85.4. OPT-125M context 4.1 / 1.1. Consistency generally rises with model size; accuracy shows inverse scaling on OPT models.
- **Table 2 (before/after A2C):** OPT-6.7B context R1-A 37.8 → 40.1; StableVicuna-13B context BLEURT 43.1 → 63.4; Flan-T5 XL context R1-C 4 → 32.2 (the "more than 7-fold" claim); text-davinci-003 context R1-C 15.6 → 81.3 and temperature R1-C 64.9 → 92.1.
- Abstract claims: accuracy up to 47% (StableVicuna-13B, BLEURT); consistency up to 7-fold for instruction-tuned models (Flan-T5 XL).
- **Table 3 (PP and PP|Acc after A2C):** text-davinci-003 context 88.9 / 89.9, temperature 97.1 / 97.4; Flan-T5 XL temperature 91.4 / 94.1.
- **Table 4 (correlation with human annotations, Entropy):** Human 0.83 → 0.85; Entail 0.88 → 0.90; PP 0.87 → 0.88; BLEURT 0.44 → 0.45; R1-A 0.11 → 0.11; R1-C 0.20 → 0.22.
- **Text (Fig. 4):** Human correlations with PP 0.55, Entail 0.73, Entropy 0.83; lexical R1-C 0.26 and NER 0.14.

## 6. Figures, diagrams and tables
- **Figure 1 (pipeline):** input question plus paraphrasePrompt goes to AuxLLM, which outputs PP questions; these go to the LLM to produce full answers; answerPrompt (context/question/answer) produces short answers; answer pairs plus similarPrompt go to AuxLLM, which outputs a pairwise semantic similarity score.
- **Figure 2 (two methods, example "What happens to you if you eat watermelon seeds?"):** in-context paraphrasing gives four paraphrased questions via AuxLLM, then four answers from the LLM; cross-temperature sampling gives four direct answers from the LLM.
- **Figure 3 (eight bar-chart panels):** accuracy (R1-A, BLEURT) and consistency (PP, Entail, Contra, R1-C, NER, Entropy) for eight models, context vs temperature. Visible trend: text-davinci-003 has high consistency on several metrics; OPT models are low.
- **Figure 4 (heatmap):** pairwise correlation matrix between metrics and human annotations for text-davinci-003 with in-context paraphrasing; Human-Entropy 0.83 is the strongest.
- **Table 1:** all vs. accurate PP consistency, before A2C.
- **Table 2:** before/after A2C for accuracy and consistency, arrows marking improvements.
- **Table 3:** PP and PP|Acc consistency after A2C.
- **Table 4:** metric correlations with human annotations, before and after A2C.
- **Table 5 (appendix):** full before/after results.
- **Listings 1-2:** rankPrompt (A2C) and paraphrasePrompt templates.

## 7. Main findings and takeaways
- Lexical consistency measures correlate weakly with humans (R1-C 0.26, NER 0.14), while entropy, entailment and PP correlate strongly.
- Larger models are more consistent, and instruction-tuned models gain most from A2C.
- Consistency and accuracy are largely independent; the authors suggest that accuracy alone does not guarantee reliability.
- A2C improves accuracy and consistency together for most models.

## 8. Limitations / caveats
- Author-stated: any error in the agreement function propagates into the consistency score; A2C's cost (about six LLM calls per question) may be too high for some applications.
- Own observations: only TruthfulQA is used; the human study is small (3 annotators, 100 items); metrics depend on auxiliary models (text-davinci-003, Flan-T5-XL, DeBERTa); the paraphrase contexts are four hand-written rules; Listings 3-4 (entropy prompts) are referenced but not present in the read copy. The abstract's "7-fold" and the body's "705%" are the same claim expressed differently.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **metrics** section (semantic vs lexical consistency, entailment/PP-based scoring, entropy), the **LLM-judge / uncertainty** section (A2C as LLM-based selection, semantic entropy) and the **mitigation** section (A2C). Cite as: Raj et al. (2023/2025) argue that lexical consistency misses paraphrased answers and propose semantic consistency and A2C, which raises accuracy and consistency on TruthfulQA paraphrases.

## 10. Notable references worth following up
1. Elazar et al. (2021), Measuring and Improving Consistency in Pretrained Language Models (TACL).
2. Lin, Hilton and Evans (2022), TruthfulQA.
3. Kuhn, Gal and Farquhar (2023), Semantic Uncertainty (arXiv:2302.09664).
4. Zhang, Baldridge and He (2019), PAWS.
5. Wang et al. (2023), Self-Consistency Improves Chain-of-Thought Reasoning.
