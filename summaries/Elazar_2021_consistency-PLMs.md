# Measuring and Improving Consistency in Pretrained Language Models
**Authors / Venue / Year / Identifier:** Yanai Elazar, Nora Kassner, Shauli Ravfogel, Abhilasha Ravichander, Eduard Hovy, Hinrich Schütze, Yoav Goldberg / Transactions of the ACL, vol. 9, pp. 1012-1031 / 2021 / DOI 10.1162/tacl_a_00410
**Pages read:** 20 of 20 (state that you read all pages, including figures, tables, references and Appendices A-B)

## 1. One-paragraph overview
The paper asks whether pretrained masked language models (BERT, BERT whole-word-masking, RoBERTa, ALBERT) give consistent factual predictions when the same fact is queried with meaning-preserving paraphrases. The authors build PARAREL, a manually curated set of 328 cloze-style paraphrase patterns for 38 T-REx relations, and use it in a zero-shot probe. All models show poor consistency with high variance across relations. Representation analysis (t-SNE, V-measure) shows that encodings cluster by pattern rather than by subject entity. The authors then add a KL-divergence consistency loss on top of MLM continued pretraining for BERT. This improves consistency on 25 held-out relations, with a drop in some other measures.

## 2. Problem and motivation
PLMs are increasingly used as knowledge bases (Petroni et al., 2019), so a model should give the same answer to queries with the same intent (e.g., "Homeland premiered on [MASK]" vs. "Homeland originally aired on [MASK]"). Accuracy alone does not capture contradictory predictions (Figure 1). Consistency is also needed in other tasks, and the authors argue it should be built in during pretraining because fine-tuning propagates pretraining behavior.

## 3. Method / approach
- **Definitions (Sec. 3.1-3.2):** A model is consistent if, for a relation r_i, it predicts the same object for all quasi-paraphrase cloze-patterns P_i filled with each subject in D_i (Figure 2). Non-contradictory predictions are allowed for N-M relations, and determinism (same order of results) is measured separately.
- **Restricted candidates:** Output vocabulary is restricted to the gold objects of the relation from the KB, which makes the task easier.
- **PARAREL construction (Sec. 4):** (1) start from LAMA base patterns; (2) add LPAQA patterns, keeping only correct paraphrases; (3) add patterns found via SPIKE search over Wikipedia; (4) add expert-written paraphrases. Each relation's patterns are compared to its base pattern. Mean 8.63 patterns per relation (min 2, max 20).
- **Metrics (Sec. 5.2):** Consistency = fraction of pattern pairs that agree, over all KB tuples, for n(n-1)/2 pairs. Accuracy = acc@1 with the original LAMA patterns. Consistent-Acc = an object counts as correct only if all patterns predict it correctly.
- **Consistency loss (Sec. 8.1):** L_c = sum over pattern pairs of two-sided KL divergence between softmax distributions restricted to the k relation candidates. Total loss L = lambda * L_c + L_MLM, with batches of 8 tuples per relation.

## 4. Experimental setup
- **Models:** BERT base/large, BERT-wwm base/large, RoBERTa base/large, ALBERT base/xlarge, plus RoBERTa variants trained on 1M, 10M, 100M and 1B tokens (Table 4). Majority-class baseline.
- **Data:** T-REx triples (26,813 tuples after single-token filtering), 38 relations (3 poorly defined ones removed from LAMA's 41).
- **Annotation:** NLP graduate students judged 156 paraphrase candidates and 61 controls; agreement 95.5% (paraphrases) and 98.3% (controls).
- **Perturbations:** Paraphrase types from Bhagat and Hovy (2013) plus new types (Appendix B; 100 sampled pairs). Synonym substitution (41) and function-word variation (16) are most common.
- **Continued training (Sec. 8.2):** Base BERT; relations original-language, named-after, original-network held out for test (25 relations test). Lambda in {0.1, 0.5, 1}, 3 epochs.

## 5. Key results
- **Extractability (Table 2):** All models get 100% Succ-Patt. Succ-Objs ranges from 45.8% (ALBERT-base) to 65.7% (BERT-large), so much of T-REx knowledge is not extracted by any pattern.
- **Accuracy / Consistency / Consistent-Acc (Table 3):** Accuracy 29.8-48.7%. Consistency is highest for BERT-large (61.1%). Consistent-Acc is highest for BERT-large (29.5%) and lowest for RoBERTa-base (16.4%). The text reports strong accuracy-consistency correlations ranging from 67.3% (RoBERTa-base) to 82.1% (BERT-large), all with small p-values. Consistency varies widely by relation (e.g., BERT-large 92% on capital-of, 44% on owned-by).
- **Data size (Table 4):** RoBERTa-base-1M reaches 37.1% consistency, versus 29.8% (10M) and 31.5% (100M). The 1B model reaches 50.6% consistency and 18.0% Consistent-Acc.
- **Determinism (Sec. 6.2):** 52.9% (BERT-large) and 44.6% (RoBERTa-base) on N-M relations.
- **Syntax (Table 5):** BERT-large is 67.5% when only syntax differs and 78.7% when syntax and lexical choice are identical. RoBERTa-large is best on Diff-Syntax (69.7%).
- **Improved BERT (Table 7, 25 test relations):** BERT-ft gets Consistency 64.0% (vs. 58.2% BERT-base), Accuracy 47.4% (vs. 45.6%), and Consistent-Acc 33.2% (vs. 27.3%). McNemar's test p << 0.01. Ablations: no consistency loss (-consistency) 60.9%; loss on full vocabulary (-typed) 62.0%; no MLM (-MLM) 80.8% consistency but Accuracy 16.9%, Consistent-Acc 9.1%.
- **Downstream (Sec. 8.3):** SQuAD and paraphrased SQuAD performance is on par with the baseline. The authors state this is not a gain.

## 6. Figures, diagrams and tables
- **Figure 1:** Two-panel diagram. Each panel has a cloud for a model answer for a paraphrase pair. For Homeland (left), "Showtime" and "ABC" are linked by a red "Inconsistent" arrow. For Seinfeld (right), "NBC" and "NBC" are linked by a green "Consistent" arrow. Shows a model contradicting itself on paraphrases.
- **Figure 2:** Framework diagram. The left column shows data pairs D_i (KB triples such as (Homeland, Showtime)). The right column shows cloze patterns P_i (e.g., "X originally aired in Y"). Subjects are substituted into all patterns, which produces the [MASK] queries shown in the middle.
- **Figure 3:** t-SNE of BERT-large last-layer encodings for the capital relation. Points are colored by subject and shaped by pattern. Clusters follow shape (pattern), not color (subject), which shows pattern-driven rather than knowledge-driven representations.
- **Table 1:** PARAREL statistics: 38 relations, 328 patterns, 2-20 patterns per relation (avg 8.63), avg 4.74 syntactic and 6.03 lexical variations.
- **Table 2:** Extractability (Succ-Patt, Succ-Objs, Unk-Const, Know-Const) per model.
- **Table 3:** Accuracy, Consistency and Consistent-Acc per model.
- **Table 4:** RoBERTa trained on 1M, 10M, 100M and 1B tokens.
- **Table 5:** Consistency with only syntax differing (Diff-Syntax) and with no change (No-Change).
- **Table 6:** Example predictions of BERT-large-cased on three patterns per subject-object pair. Correct predictions are blue, incorrect red.
- **Table 7:** Consistency-loss model vs. baselines and ablations (25 test relations).
- **Table 8:** Paraphrase types with example patterns, relation type and counts from 100 pairs.

## 7. Main findings and takeaways
- PLMs are not consistent. Even BERT-large reaches only 61.1% consistency, and Consistent-Acc is 29.5%.
- Consistency and accuracy are correlated, but consistency also varies strongly across relations.
- Representations cluster by pattern rather than by entity, so knowledge is not encoded in a clean way.
- Models are brittle to syntax (tense, word order), not only lexical substitution.
- A simple consistency loss plus MLM can improve consistency on unseen relations.

## 8. Limitations / caveats (author-stated and your own observations)
- Authors note that the loss gains do not transfer to SQuAD or paraphrased SQuAD, so downstream benefit is unproven.
- Consistency is measured on a restricted candidate set, which makes the task easier. The authors say consistency would be lower without restriction.
- Only BERT base is used for continued training, and lambda is tuned minimally.
- N-M relations are excluded from consistency. Determinism is reported only in summary.
- Pattern counts are small for some relations (min 2). The paper does not discuss the effect of this on the results.
- Mine: Table 4 shows the 1M-token model beats larger ones, but the authors attribute this to fewer parameters and their interpretation is speculative. Also, Table 3 Consistency and Table 7 numbers come from different relation sets, so they are not directly comparable.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **prompt sensitivity** and **taxonomy** sections (paraphrase types in Table 8, consistency definitions in Sec. 3), and the **metrics** section (Consistency vs. Consistent-Acc). It also supports **mitigation** (the KL consistency loss). Cite as: Elazar et al. (2021) show that masked LMs give inconsistent factual predictions across meaning-preserving cloze paraphrases, and they propose PARAREL to measure this (TACL 9:1012-1031).

## 10. Notable references worth following up
1. Petroni et al. (2019), "Language Models as Knowledge Bases?" (EMNLP-IJCNLP) - origin of the LAMA probe.
2. Jiang et al. (2020), "How Can We Know What Language Models Know?" (TACL) - LPAQA paraphrase mining.
3. Ribeiro et al. (2019), "Are Red Roses Red?" (ACL) - consistency of QA models.
4. Li et al. (2019), "A Logic-Driven Framework for Consistency of Neural Models" (EMNLP-IJCNLP).
5. Kassner and Schütze (2020), "Negated and Misprimed Probes for Pretrained Language Models" (ACL).
