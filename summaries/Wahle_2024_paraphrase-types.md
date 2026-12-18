# Paraphrase Types Elicit Prompt Engineering Capabilities
**Authors / Venue / Year / Identifier:** Jan Philip Wahle, Terry Ruas, Yang Xu, Bela Gipp / EMNLP 2024 (arXiv:2406.19898v6, revised 15 Feb 2026) / 2024 / arXiv:2406.19898
**Pages read:** 30 of 30 (state that you read all pages, including appendices, tables and references)

## 1. One-paragraph overview
The paper asks how linguistic variation in a prompt changes the behaviour of large language models. The authors take 120 tasks from 24 task families of Super-NaturalInstructions, paraphrase each seed prompt with 26 linguistic paraphrase types grouped into six categories (morphology, syntax, lexicon, lexico-syntax, discourse, others, plus extremes), and run five instruction-tuned models on about 3.24 million prompt-example combinations. Performance is measured with ROUGE-L. The main finding is that adapting prompts with specific paraphrase types can raise median task performance, with the largest median gains from lexicon and syntax changes, while the same changes can also hurt, and no single type helps across all tasks. Confounders (prompt length, lexical diversity, proximity to training data, temperature) are analysed and found to explain little.

## 2. Problem and motivation
Prompt performance depends on wording, and it is unclear which linguistic features matter. Prior work examined hand-crafted features on few tasks or few models (Leidinger et al. 2023; Lu et al. 2023). The paper aims for a large-scale, systematic evaluation of paraphrase types (Vila et al. 2014) as a lens on what LLMs value and where they lack robustness. Four research questions: Q1 sensitivity to perturbations, Q2 which changes matter most, Q3 other factors (length, lexical diversity, training-data proximity), Q4 how this varies across models and tasks.

## 3. Method / approach
- Paraphrase generation: gpt-3.5-turbo-16k fine-tuned on the ETPC corpus (Kovatchev et al. 2018), following Wahle et al. (2023), used to produce one paraphrase per paraphrase type for each seed prompt.
- Prompt template (Figure 8): system message plus user message with Instruction, Positive examples, Negative examples, Input, Output. Few-shot count is 3 to 6 examples per task.
- Median gain (Figure 1, Table 8): for each example, take the median ROUGE-L of paraphrases scoring above the original prompt, then average over examples. Median loss uses paraphrases scoring below the original. Maximum potential gain (Figure 9) picks the best paraphrase per example, an upper bound.
- Complexity markers (Appendix B.1): absolute token deviation (Eq. 3), word position deviation (Eqs. 4-5), lexical deviation (Eq. 6). Pearson correlation with performance (Eqs. 7-8).
- Lexical diversity (Appendix B.3): RTTR, Maas, MATTR (window 25), MTLD (threshold 0.72).
- Training-data proximity (Eq. 1): Delta_train = RL(P, T_P) - RL(O, T_O), using BM25 retrieval over FineWeb 350BT.
- Temperature sweep (Eq. 2): 11 temperatures from 0 to 1 for LLaMA 3 70B on title generation and summarization.

## 4. Experimental setup
- Models: LLaMA 3 Instruct 70B and 8B, Command R+ (104B), Mixtral 8x7B Instruct (47B), Gemma Instruct 7B (chosen from the LMSYS leaderboard, 1 May 2024). Temperature 0.2, top-p 0.9, repetition penalty 0.1.
- Data: 120 tasks (5 per family, 24 families) from Super-NaturalInstructions, 200 examples per task, English only.
- Metric: ROUGE-L (argued to correlate with human judgement for these tasks).
- Scale: 26 paraphrase types, 3.24M prompt-example combinations; 40 NVIDIA A100 GPUs, about 2,880 GPU hours, 311 kg CO2e.
- Tasks with unethical content (e.g., toxic detection) were removed because chat models refused them.

## 5. Key results
- Median potential gain (Figure 1): Gemma 7B 13.4%, Command R+ 6.3%, Mixtral 8x7B 6.7%, LLaMA 3 8B 5.5%, LLaMA 3 70B 2.8%.
- Maximum potential gain (Figure 9): Gemma 40.3%, LLaMA 3 8B 21.1%, Command R+ 21.2%, Mixtral 19.6%, LLaMA 3 70B 11.2%.
- By group (Figure 3): median gains are Lexicon +1.26%, Syntax +1.19%, Lexico-Syntax +1.17%, Discourse +1.23%, Extremes +1.12%, Others +1.12%, Morphology +1.07%. Median losses are about -0.85 to -0.89, with Morphology at -0.87 on the figure. Overall median +1.16% gain vs -0.87% loss.
- By task (Figure 4): largest gains in title generation (+6.01%), text completion (+5.86%), question answering (+5.60%). Largest losses in commonsense classification (-4.86%), sentiment analysis (-4.83%), word semantics (-4.82%).
- Task-level (Table 10): morphology gives +26.0% for wrong candidate generation and +21.5% for question generation; lexicon gives +10.8% for summarization.
- Model sensitivity: LLaMA 3 models have average std 0.05 vs 0.10 for others; Command R+ is most sensitive (avg std 0.16).
- Model size (Figure 12): LLaMA 3 8B benefits more than 70B on most tasks.
- Q4: few near-duplicate training matches (ROUGE-L typically below 0.5); no general evidence that closeness to training data drives gains.
- Q6: correlations between complexity markers and performance are near zero (Table 2, overall 0.02).
- Q7: gains are largest at low to medium temperature (up to 0.6 for paraphrased prompts).

## 6. Figures, diagrams and tables
- Figure 1 (bar chart): median potential gain (blue) over baseline (orange) for five models in ROUGE-L; Gemma 7B baseline near 0.15, others 0.55-0.65.
- Figure 2 (pipeline diagram): seed prompt paraphrased into syntax, lexicon, morphology variants, fed into five models (LLaMA 3, Command R+, Mixtral, Gemma), outputs compared to original.
- Figure 3 (bar chart): per-group median gain (green) and loss (red) in percent, for seven groups.
- Figure 4 (horizontal bars): gain/loss for 24 task families, sorted by gain, red left, green right.
- Figure 5 (hexbin + marginal histograms): Delta_train on x-axis vs ROUGE-L task score on y-axis; colour shows density.
- Figure 6 (four scatter panels): lexical diversity metrics (MAAS, MATTR, RTTR, MTLD) vs gain for four task families; light-blue quadrants mark high diversity and high gain.
- Figure 7 (four contour plots): temperature of original vs paraphrased prompt; colour is performance difference.
- Figure 8 (box): the prompt template.
- Figure 9 (bar chart): maximum potential gains per model (Gemma largest).
- Figure 10: NumerSense prompt example with positive and negative examples.
- Figure 11 (diverging bars): gain/loss per individual paraphrase type across 26 types.
- Figure 12 (dot plot): LLaMA 3 8B vs 70B median gain per task.
- Table 1: five paraphrase examples with ROUGE-L scores (e.g., 0.60 to 0.78 for addition/deletion).
- Table 2: Pearson correlations for token, position and lexical deviation vs performance.
- Tables 3, 4-7: prompt lengths and per-task dataset, domain and token statistics.
- Table 8: worked example (Amazon food reviews, LLaMA 3 8B), showing median gain, median loss and max.
- Table 9: count of computed examples per paraphrase type (3.24M total).
- Tables 10-15: gain/loss per task family, paraphrase group and model.

## 7. Main findings and takeaways
Paraphrase types can improve task performance, but gains are inconsistent: the same change can help one task and hurt another. Lexicon and syntax changes show the largest median gains, while morphology changes show the largest per-task gains on some tasks. Smaller models can gain more than larger ones from prompt tuning. Prompt length, lexical diversity and training-data proximity explain little of the variation.

## 8. Limitations / caveats (author-stated and your own observations)
- Authors state that paraphrase generation is imperfect and fine-tuned generators may confuse types (Meier et al. 2025).
- The 26 types are not exhaustive; extremes are underrepresented.
- Median gains are reported, not best-case; best-case gains require unknown selection.
- Limited to English and to five models and one benchmark (ROUGE-L).
- Unethical tasks were removed.
- My observations: the paper's text and tables use "median gain" in different ways in places; Figure 3's Morphology loss label is hard to read at this resolution; Table 1 scores are single runs without variance.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the taxonomy section (paraphrase-type taxonomy with six groups and 26 types), the prompt sensitivity section (large-scale evidence of instability), the stance and domain sections (sentiment and classification drop), and the metrics section (ROUGE-L and lexical diversity measures). Mitigation is weaker: the paper suggests tuning prompts by paraphrase type but does not give a robust selection method. Suggested citation: Wahle et al. (2024) show that paraphrasing prompts into specific linguistic types can raise median ROUGE-L by 1 to 13% but also lower it for other tasks, with no paraphrase type helping consistently.

## 10. Notable references worth following up
1. Vila, Marti and Rodriguez (2014), "Is this a paraphrase? What kind? Paraphrase boundaries and typology" (paraphrase types origin).
2. Meier, Wahle, Ruas and Gipp (2025), "Towards human understanding of paraphrase types in large language models" (accuracy of type-controlled paraphrasing).
3. Leidinger, van Rooij and Shutova (2023), "The language of prompting" (linguistic properties of successful prompts).
4. Lu, Schuff and Gurevych (2023), "How are prompts different in terms of sensitivity?" (prompt sensitivity).
5. Wang et al. (2022b), "Super-NaturalInstructions" (benchmark used).
