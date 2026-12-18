# Is This a Paraphrase? What Kind? Paraphrase Boundaries and Typology
**Authors / Venue / Year / Identifier:** Marta Vila, M. Antònia Martí, Horacio Rodríguez / Open Journal of Modern Linguistics, vol. 4, pp. 205-218 / 2014 / DOI 10.4236/ojml.2014.41016
**Pages read:** 14 of 14 (all pages read, including references)

## 1. One-paragraph overview
The paper argues that no precise, commonly accepted definition of paraphrase exists, which has hindered computational work on paraphrasing. It first surveys how paraphrase is characterized in linguistics (Meaning-Text Theory, Systemic-Functional Grammar, transformational and generative approaches, Martin, Fuchs, Milićević) and in NLP (generation, distributional, third-vertex, and similarity-based notions, plus earlier typologies). It then proposes (a) a view of paraphrase boundaries as task-dependent points on a continuum between identity and non-similarity, illustrated with three borderline cases (content loss, pragmatic knowledge, grammatical features) and a discussion of how paraphrase relates to coreference and textual entailment; and (b) a three-level, linguistically grounded typology of 24 paraphrase types in 5 classes, validated through annotation of more than 5,700 pairs from three corpora (PAN-PC-10 and MSRP in English, WRPA in Spanish).

## 2. Problem and motivation
Paraphrase has no precise definition; "approximate sameness of meaning" is vague (how approximate? what is meaning?). NLP typically relies on partial, ad hoc notions (string overlap, distributional hypothesis, semantic similarity, bidirectional entailment), which limits progress. The authors aim to give NLP more rigorous paraphrase knowledge by (i) defining where paraphrase boundaries lie and (ii) providing a comprehensive, hierarchical, linguistically justified typology beyond flat lists.

## 3. Method / approach
- **Boundaries (Sec. 3.1):** Paraphrase is treated as a continuum; boundaries depend on task and objectives (Fuchs' "distortion threshold"). Three borderline cases are discussed: content loss (deletion and generalization, e.g. "pilot" to "commander"; recoverability via Generative Lexicon qualia), pragmatic knowledge (e.g. "Close the door please" vs. "There is air flow", which are excluded since the typology relies on semantic content), and grammatical features (person, number, tense changes, with only some cases counted as paraphrases).
- **Typology (Sec. 3.2):** Built from prior typologies (Mel'čuk, Milićević, Dras, Bhagat, Fujita, Martin, Levin, Culicover, Honeck). Organized as class > subclass > type (three levels), with 24 types. The unit of classification is the "atomic paraphrase phenomenon", an autonomous reorganization driven by one linguistic mechanism (its "trigger"). Classes are defined by trigger: morpholexicon-based (trigger at the morpholexicon level), structure-based (different structural organization), semantics-based (semantic level). Two further classes, miscellaneous and paraphrase extremes, are not tied to a single level. Types are coarse, stable, and general; prototypes (concrete realization patterns) are an open, more language-dependent set.
- **Validation:** Empirical validation by manual corpus annotation (Vila et al., submitted; annotation guidelines at clic.ub.edu). Types were also tested in automatic plagiarism detection (Barrón-Cedeño et al., 2013).

## 4. Experimental setup
No learning model or benchmark experiment is reported. Setup is corpus annotation: more than 5,700 paraphrase pairs from P4P (PAN-PC-10, English), MSRP-A (Microsoft Research Paraphrase corpus, English), and WRPA-A (Wikipedia Relational Paraphrase Acquisition, Spanish). Examples in the typology mostly come from P4P and MSRP-A. Annotation details and inter-annotator measures are deferred to the unpublished submitted paper.

## 5. Key results
- A 24-type, 5-class typology (Tables 1 and 2) with a three-level hierarchy, validated on more than 5,700 pairs in two languages.
- Addition/deletion is stated to be one of the most frequent types in the annotated corpora (citing Vila et al., submitted); no counts are given in this article.
- Types are described as stable; prototypes (Table 3) are open-ended.
- Typology has been tested in plagiarism detection "with promising results" (Barrón-Cedeño et al., 2013), as stated by the authors.

## 6. Figures, diagrams and tables
The article contains **no figures or diagrams**; the structure is conveyed through three tables and numbered examples (1)-(19).
- **Table 1, Paraphrase typology (1):** A three-column hierarchy (class | subclass | type), with examples (a)/(b). Classes and types:
  - *Morpholexicon-based changes*
    - Morphology-based: Inflectional changes; Modal-verb changes; Derivational changes
    - Lexicon-based: Spelling changes; Same-polarity substitutions; Synthetic/analytic substitutions; Opposite-polarity substitutions; Converse substitutions
  - *Structure-based changes*
    - Syntax-based: Diathesis alternations; Negation switching; Ellipsis; Coordination changes
    - Discourse-based (continued in Table 2): Subordination-and-nesting changes; Punctuation changes; Direct/indirect-style alternations; Sentence-modality changes; Syntax/discourse-structure changes
- **Table 2, Paraphrase typology (2):** Continues the structure-based discourse subclass, then:
  - *Semantics-based changes* (one class, no subclass; example "tropical" / "appearance")
  - *Miscellaneous changes*: Change of format; Change of order; Addition/deletion
  - *Paraphrase extremes*: Identical; Entailment; Non-paraphrase
  - Total: 3+5+4+5+1+3+3 = 24 types across 5 classes (plus the two non-trigger groupings).
- **Table 3, Prototypes for synthetic/analytic substitutions:** Five prototype patterns under the one type: (1) compounding/decomposition (e.g. "wildlife television documentaries" / "television documentaries about wildlife"); (2) alternations affecting genitives and possessives (e.g. "Tina's birthday" / "the birthday of Tina"); (3) synthetic/analytic superlative alternation ("smarter than everybody else" / "the smartest"); (4) light/generic element addition/deletion ("boast" / "speak boastfully"); (5) specifier addition/deletion ("fog" / "wall of fog"). The authors state this list is illustrative, not exhaustive.
- **Numbered examples (1)-(19):** Illustrate content loss, pragmatic knowledge, grammatical-feature cases, and the coreference/entailment contrasts (e.g. (17)-(19)).

## 7. Main findings and takeaways
- Paraphrase boundaries are task-dependent; a single binary "paraphrase / non-paraphrase" label hides real gradations (content loss, pragmatic knowledge, grammatical change).
- Paraphrase phenomena should be described by linguistic mechanisms (triggers), not by surface lists.
- Coreference and textual entailment overlap with paraphrase but differ in essence (meaning vs. discourse referents; unidirectional vs. bidirectional entailment).
- Types are general and stable; prototypes are open and more language-specific.

## 8. Limitations / caveats
- Author-stated: the boundary definitions are acknowledged as a step rather than a final answer; the in-depth study of prototype definition and fine-grained classification of syntax/discourse and semantics-based changes is left to future work.
- Own observations: the typology is validated on only three corpora and two languages; annotation statistics (agreement, per-type counts) are not in this article and rely on an unpublished submitted paper. Several cited key sources are not directly available here. The paper is a linguistics article with no computational experiments, and pragmatic and common-sense paraphrases are explicitly excluded, which narrows the scope for LLM evaluation.

## 9. Relevance to a survey on paraphrase robustness in LLMs
Supports the **intro/taxonomy** section and the framing of paraphrase as a graded phenomenon. The 24-type typology and the content-loss and pragmatic-knowledge boundary cases can justify a taxonomy of perturbation types (lexical, syntactic, discourse, and extremes such as entailment or non-paraphrase) used to test prompt sensitivity or stance stability. Cite as: Vila, Martí and Rodríguez (2014) provide a linguistically grounded, hierarchical typology of 24 paraphrase types and show that paraphrase boundaries depend on task, which motivates graded rather than binary paraphrase tests.

## 10. Notable references worth following up
1. Vila, Bertran, Martí & Rodríguez (submitted), Corpus Annotation with Paraphrase Types (annotation scheme and inter-annotator agreement; not available online).
2. Barrón-Cedeño, Vila, Martí & Rosso (2013), Plagiarism Meets Paraphrasing, Computational Linguistics 39(4): application of the typology.
3. Androutsopoulos & Malakasiotis (2010), A Survey of Paraphrasing and Textual Entailment Methods, JAIR 38.
4. Madnani & Dorr (2010), Generating Phrasal and Sentential Paraphrases: A Survey of Data-Driven Methods, Computational Linguistics 36(3).
5. Potthast, Stein, Barrón-Cedeño & Rosso (2010), An Evaluation Framework for Plagiarism Detection (PAN-PC-10 corpus), COLING 2010.
