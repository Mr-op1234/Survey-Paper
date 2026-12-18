# Paraphrase Generation: A Survey of the State of the Art
**Authors / Venue / Year / Identifier:** Jianing Zhou and Suma Bhat (University of Illinois at Urbana-Champaign) / Proceedings of EMNLP 2021 (pp. 5075-5086) / 2021 / ACL Anthology (EMNLP 2021 proceedings; DOI not printed on the pages read)
**Pages read:** 12 of 12 (read all pages, including the reference list and the final page)

## 1. One-paragraph overview
This is a survey of paraphrase generation (producing a sentence that keeps the meaning of an input while changing its wording or structure), with a main focus on neural methods. It covers the datasets commonly used (PPDB, WikiAnswer, MSCOCO, Quora, Twitter URL, ParaNMT), the automatic and human evaluation metrics, traditional approaches (rule-based, thesaurus-based, SMT-based), and neural approaches built on the encoder-decoder architecture and its model-focused and attribute-focused improvements. It ends with a comparison of reported results on Quora and MSCOCO and a list of research directions. The authors state it is the first survey focused on neural paraphrase generation.

## 2. Problem and motivation
Paraphrasing is motivated as useful for language understanding, machine translation, semantic parsing and data augmentation (Section 1). The authors note that earlier surveys cover traditional methods and limited neural work, and that the field has shifted from classical to neural approaches. The stated goal is a timely survey with a main focus on neural methods.

## 3. Method / approach
The paper is a literature survey, not a new method. Its taxonomy is organized by approach family (text section headings):
- **Traditional:** rule-based (hand-crafted or automatically collected phrase rules), thesaurus-based (synonym substitution, then selection by context), and SMT-based (paraphrase as monolingual translation, with the objective p-hat = argmax p(s|t)p(t)).
- **Neural encoder-decoder (Sec. 5.1):** encoder options (LSTM seq2seq, CNN, Transformer, pretrained GPT-2 or BART); decoder uses greedy decoding or beam search. Blocking mechanisms are noted to avoid copying source words.
- **Model-focused improvements (5.2 A):** attention, copy mechanism (pointer networks), VAE (latent z ~ N(mu, sigma) so that multiple paraphrase patterns can be sampled), GAN (with policy gradient for discrete text), and reinforcement learning (to address exposure bias and the mismatch between training loss and evaluation metrics).
- **Attribute-focused improvements (5.2 B):** diversity, syntax control (explicit exemplar-based vs. implicit latent-syntax VAE), word-level, and multi-level (combining word, phrase and sentence granularity).

Figure/diagram content: the paper has no figure, only tables (see Section 6 below).

## 4. Experimental setup
This is a survey, so no experiments were run by the authors. The setup they summarize:
- **Datasets (Table 2):** PPDB (220M pairs, phrasal/lexical), WikiAnswer (18M, questions), MSCOCO (493,186 gold pairs, descriptions), Quora (404,289; 149,263 gold, questions), Twitter URL (2.87M; 116K gold, Twitter), ParaNMT (51.4M, novels/laws, back-translation).
- **Automatic metrics:** BLEU, METEOR, ROUGE-N/L, TER. The authors list what each measures.
- **Human evaluation:** annotators score similarity, clarity and fluency.
- **Reported results (Table 3):** ROUGE-1/2 and BLEU-2/4 on Quora and MSCOCO for the systems listed.

## 5. Key results
- Table 3 (Quora / MSCOCO): Seq2Seq-attn-copy reaches ROUGE-1 61.96 on Quora. SGCP has the best ROUGE-2 on Quora (45.0). FSET has the best BLEU on Quora (BLEU-2 51.03, BLEU-4 33.46). Seq2Seq-LBOW has the best ROUGE-2 on MSCOCO (16.13). SCSVED has the best BLEU-2 on MSCOCO (54.35) and the best BLEU-4 (28.24); FSET has no MSCOCO entry. Several cells are missing because not all papers reported all metrics (the authors state the table is not fully filled).
- Authors' observations (Section 6): attention gives performance close to other models on Quora but better results on MSCOCO; copy mechanism helps Seq2Seq a lot; Transformer outperforms Seq2Seq variants without copy; RL gives a clear advantage through the reward; explicit syntax control beats implicit control on Quora.
- Authors note that BLEU is the most used metric but is limited for paraphrase evaluation ("curse of BLEU on paraphrase evaluation"; Table 5).

## 6. Figures, diagrams and tables
- **Table 1:** Example paraphrase pairs from the datasets (e.g., "How do I improve my English" / "What is the best way to learn English"; a long product-warning sentence paired with a shorter rewording), illustrating lexical and structural variation.
- **Table 2:** Dataset statistics: parallel flag, genre, size, gold-subset size, average words and characters per sentence for PPDB, WikiAnswer, MSCOCO, Quora, Twitter URL and ParaNMT.
- **Table 3:** ROUGE-1, ROUGE-2, BLEU-2, BLEU-4 scores on Quora and MSCOCO for about 13 systems (Seq2Seq, Seq2Seq-attn, Seq2Seq-attn-copy, Seq2Seq-VAE, Transformer, Seq2Seq-LBOW, RbM, DB, DNPG, FSET, SCSVED, SGCP). Best scores are in bold.
- **Table 4:** Matrix of checkmarks: which datasets (WikiAnswer, MSCOCO, Quora, Twitter, ParaNMT) and which metrics (BLEU, METEOR, ROUGE, TER, Human) each of 10 works uses. Only Prakash et al. (2016) used PPDB.
- **Table 5:** Four example outputs from Niu et al. (2020) crossing BLEU (high/low) with quality (high/low), showing that BLEU and quality can disagree.
- No diagrams or model-architecture figures are present in the pages read; the taxonomy is given only in the text headings.

## 7. Main findings and takeaways
- Neural encoder-decoder models with copy, attention, Transformer, RL and multi-granularity control have largely replaced traditional methods.
- Quora is the most used question-paraphrase dataset; MSCOCO is preferred for general sentences because it has less noise than Twitter URL and ParaNMT. The authors recommend combining MSCOCO and Quora.
- BLEU is the most used metric but is unreliable for paraphrase quality; automatic metrics should be combined with human evaluation.
- Open directions: pretrained LMs combined with RL/VAE/GAN, multi-level controllable generation, transfer from text simplification and summarization, stylistic paraphrasing, and better automatic evaluation (e.g., using paraphrase identification).

## 8. Limitations / caveats (author-stated and your own observations)
- Author-stated: Table 3 is not fully filled because papers used different datasets and metrics and many did not release code, so cross-paper comparison is weak.
- Author-stated: the survey is focused on neural methods and does not cover modern LLM-based paraphrase generation or evaluation.
- Own observation: the survey is dated 2021 and predates instruction-tuned LLMs, so it does not cover prompt-level paraphrase sensitivity or robustness of LLMs.
- Own observation: the "state of the art" numbers are copied from original papers under different settings, so they are not directly comparable.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **intro/taxonomy** section (definition of paraphrase, datasets and taxonomy of generation approaches), the **metrics** section (BLEU limitations, Table 5 showing BLEU vs quality mismatch, and the call for paraphrase-identification-based evaluation), and the **datasets** discussion (Table 2 and Table 4). It is not evidence for prompt sensitivity, stance instability, domain NLI/QA or LLM-judge work. Cite as: "Zhou and Bhat (2021) give a taxonomy of neural paraphrase generation and show that BLEU correlates poorly with paraphrase quality, motivating paraphrase-identification-based evaluation."

## 10. Notable references worth following up
1. Prakash et al. (2016), "Neural paraphrase generation with stacked residual LSTM networks" (first seq2seq paraphrase model, arXiv:1610.03098).
2. Niu et al. (2020), "Unsupervised paraphrase generation via dynamic blocking" (source of the Table 5 BLEU vs quality examples).
3. Kazemnejad et al. (2020), "Paraphrase generation by learning how to edit from samples" (FSET, best BLEU on Quora in Table 3).
4. Wieting and Gimpel (2018), "ParaNMT-50M" (large back-translated paraphrase corpus, Sec. 2).
5. Kumar et al. (2020), "Syntax-guided controlled generation of paraphrases" (explicit syntax control, TACL).
