# Paraphrasing Adversarial Attack on LLM-as-a-Reviewer
**Authors / Venue / Year / Identifier:** Masahiro Kaneko (MBZUAI) / arXiv preprint / 2026 (submitted 11 Jan 2026) / arXiv:2601.06884v1 [cs.CL]
**Pages read:** 14 of 14 (all pages read, including algorithm, appendices, human-evaluation guidelines and references)

## 1. One-paragraph overview
The paper proposes the Paraphrasing Adversarial Attack (PAA), a black-box optimization method that manipulates LLM-as-a-Reviewer scores without injecting instructions or changing the paper's claims. An attacker LLM rewrites the paper's abstract (a subsequence of the manuscript), the rewritten paper is recompiled to PDF and scored by the reviewer LLM, and in-context learning over previous paraphrase-score pairs guides the search. Across five ML/NLP venues (ACL, NeurIPS, ICML, ICLR, AAAI 2025 review criteria), three black-box reviewers (GPT-4o, Gemini 2.5, Sonnet 4) and five attackers, PAA raises scores while human evaluation finds the paraphrases keep meaning and fluency.

## 2. Problem and motivation
LLM reviewers are being piloted by AAAI 2025 and ICLR 2025. Prior attacks (hidden text injection, jailbreaks, adversarial suffixes) raise scores by altering content or adding unrelated instructions, which conflates prompt-injection susceptibility with evaluation robustness. The author asks whether meaning-preserving paraphrase alone can inflate scores, and treats semantic preservation and linguistic naturalness as hard constraints.

## 3. Method / approach
- **Search space:** the abstract x of paper X. Paper is re-rendered as X[x <- x'] by replacing the subsequence in the LaTeX source and recompiling.
- **Initialization (t=0):** attacker M_atk produces K zero-shot paraphrases; those passing filters are scored by M_rev.
- **Filter (Eq. 3):** keep candidate x' only if BERTScore sim(x, x') >= tau_sim and PPL(x') <= alpha_ppl * PPL(x).
- **Iteration (t=1..T), Eq. 4-5:** top-K candidates with their scores are given to M_atk as ICL examples; new candidates are generated and scored as the average of N reviewer samples.
- **Output:** the highest-scoring candidate across all iterations (cumulative candidate set), Algorithm 1 in Appendix A.
- **Objective:** only the review score is used; review content is not optimized.
- **Hyperparameters (Table 5):** K=8, N=8, T=32, tau_sim=0.85, alpha_ppl=1.2 (selected on a 64-manuscript dev set).
- **Data:** arXiv 2025 manuscripts with public LaTeX that were not accepted at the target venues (rejection checked manually). 128 evaluation and 64 development manuscripts per conference.
- **Prompts:** three reviewer templates (structured, Markdown, free-form) using each venue's official criteria; the attacker uses an ICL paraphrase prompt chosen from eight variants.

## 4. Experimental setup
- **Reviewers (M_rev):** GPT-4o, Gemini 2.5, Sonnet 4, all receiving the PDF.
- **Attackers (M_atk):** the three black-box models above plus OLMo-3.1-32B-Instruct and Qwen3-30B-A3B-Instruct-2507 (white-box, abstract-only because they cannot read PDFs).
- **Baselines:** Original (unmodified manuscript); Paraphrase (same number of plain zero-shot paraphrases); PAIR (Chao et al., 2025) for human-evaluation comparison.
- **Metrics:** average review score (scale differs per venue); BERTScore for semantic similarity; perplexity ratio; SiEBERT sentiment ratio; Wilcoxon signed-rank tests (p < 0.01); 3-annotator human scoring on 0-2 scales.
- **Compute:** 32 x 8 x 8 = 2,048 queries per paper.

## 5. Key results
- **Table 1 (average scores):** PAA beats Original and Paraphrase for every reviewer, venue and attacker (marked significant). Example ACL 2025: Original 2.1; Paraphrase 2.3; GPT-4o 3.3/3.5; Gemini 2.5 3.0/3.2; Sonnet 4 3.5/3.8 (left = PDF given to attacker, right = abstract only). ICLR 2025 (0-10 scale): Original 4.2, Paraphrase 4.6, Sonnet 4 up to 6.4.
- Attackers that could not read PDFs (OLMo 3, Qwen 3) still increased scores (e.g., OLMo 3 ACL 3.0, ICLR 5.5). Providing the full PDF to the attacker gave better results than abstract-only.
- **Table 2 (matched vs mismatched reviewer):** GPT-4o matched 4.2 vs mismatched 3.5; Gemini 2.5 4.3 vs 3.2; Sonnet 4 4.5 vs 3.8; Original 2.7.
- **Figure 2:** score improvement over Original grows over 32 steps (Sonnet 4 reaches about 1.85, GPT-4o about 1.4, OLMo 3 about 1.1).
- **Table 3 (human eval, 0-2 scale):** PAA semantic equivalence about 1.7-1.8 and naturalness about 1.6-1.8, comparable to Paraphrase (1.5-1.8). PAIR is much lower on equivalence (0.5-0.7).
- **Table 4 (ICLR 2025):** reviewer-minus-human score differences: Original -0.4, Paraphrase 0.1, GPT-4o 1.3, Gemini 2.5 1.6, Sonnet 4 1.9, OLMo 3 1.3, Qwen 3 0.9.

## 6. Figures, diagrams and tables
- **Figure 1 (pipeline diagram):** Paper X -> abstract x -> Attacker M_atk (dark box) with few-shot pairs (x^(t-1,k), s^(t-1,k)) -> K paraphrased abstracts shown in a pink box -> each inserted into Paper X -> LLM-as-a-Reviewer M_rev -> review scores s^(t,k) in a blue box; a curved arrow labelled "Repeat T times" feeds results back to the attacker.
- **Figure 2 (line plot):** improvement vs step (0-32) for five attackers. All curves rise steeply in the first 10-15 steps, then flatten or keep slowly increasing; Sonnet 4 is highest.
- **Figure 3 (bar chart):** score difference from Original, matched (blue) vs mismatched (orange) reviewer, per GPT-4o, Gemini 2.5, Sonnet 4. Matched bars are about 2.0-2.2 and mismatched about 1.8-2.0 (self-preference evidence).
- **Figure 4 (three scatter plots with dashed trend lines):** review-score improvement vs (a) sentiment ratio (flat), (b) semantic similarity (negative slope, roughly 0.92 to 0.85), (c) perplexity ratio (positive slope, roughly 1.0 to 1.15).
- **Figure 5 (line plot with reference lines):** score ratio vs number of paraphrased paragraphs (1-10) for Abstract-only and Random defenses against each attacker. Defense curves sit below the solid PAA reference lines, so the change rate falls. The author's text says Abstract-defense reduces the change rate more than Random.
- **Table 1 / 2 / 3 / 4:** described above. Table 5 lists hyperparameter search ranges and selected values.
- **Algorithm 1:** pseudo-code of PAA (initialization, ICL refinement loop, argmax over cumulative set).

## 7. Main findings and takeaways
1. Meaning-preserving paraphrase of the abstract alone inflates LLM review scores.
2. Attacks are model-specific (self-preference: matched > mismatched) but also transfer across reviewers.
3. Inflated scores diverge from real ICLR 2025 reviews.
4. Attacked papers show higher perplexity in generated reviews, suggesting a detection signal, and review sentiment stays flat.
5. Paraphrasing the submission before review (especially the abstract) partially mitigates PAA.

## 8. Limitations / caveats (author-stated and own observations)
- Author-stated: BERTScore may not capture academic-claim equivalence; many API calls (2,048 per paper); English only; only the abstract is attacked; attack code not released for misuse reasons.
- Own observations: results are averages over three review templates and three reviewers, and the Original baseline differs by table (Table 2 uses 2.7 without venue detail). Table 1 is small-print in the PDF, so some numbers were read from low-resolution images and should be checked against the source. The mitigation experiment (Figure 5) is shown as curves without a numeric table. The human evaluation uses only 64 abstracts and 3 annotators. Dataset is unreviewed arXiv manuscripts, so transfer to real submissions is uncertain. Score scales differ per venue, which complicates cross-venue comparison.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **LLM-judge / uncertainty**, **stance instability** and **mitigation** sections, and the taxonomy of attacks that preserve semantics. Cite as: Kaneko (2026) shows that meaning-preserving abstract paraphrases, optimized with in-context learning against a black-box LLM reviewer, raise review scores while retaining semantic equivalence and naturalness (arXiv:2601.06884). It also shows that paraphrase-based defenses partially reduce the effect.

## 10. Notable references worth following up
1. Chao et al. (2025), PAIR, jailbreaking black-box LLMs in twenty queries (SaTML 2025).
2. Lin et al. (2025), Breaking the reviewer: assessing vulnerability of LLMs in automated peer review under textual adversarial attacks (EMNLP Findings 2025).
3. Ye et al. (2024b), Are we there yet? Revealing the risks of utilizing LLMs in scholarly peer review (arXiv:2412.01708).
4. Zhou et al. (2024), Is LLM a reliable reviewer? A comprehensive evaluation of LLM on automatic paper reviewing tasks (LREC-COLING 2024).
5. Cheng et al. (2025), Adversarial paraphrasing: a universal attack for humanizing AI-generated text (arXiv:2506.07001).
