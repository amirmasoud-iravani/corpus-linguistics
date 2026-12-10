# Week 7: Learner Corpora, Data-Driven Learning & Collocations in CQPweb

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=http%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Dr. Dana Gablasova & Dr. Andrew Hardie
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Week 7 completes the applied language block, moving from testing to **language learning and teaching**. You will explore how **learner corpora**—especially Lancaster's 4.1M-word spoken **Trinity Lancaster Corpus (TLC)**—uncover systematic second-language (L2) patterns, how teachers design **corpus-based materials** and **Data-Driven Learning (DDL)** activities, and how to run statistical **collocation analysis** in **CQPweb** through a hands-on L1 vs. L2 study of `utterly` and `perfectly`.

## What You'll Learn

By the end of Week 7, you will be able to:

- Explain how **Second Language Acquisition (SLA)** and **corpus linguistics** study systematic L2 variation using **comparative learner corpus analysis** (L2 vs. L1 and L2 vs. L2).
- Explore spoken L2 English interactively using **TLC Hub**.
- Design **corpus-informed**, **corpus-based**, and **Data-Driven Learning (DDL)** activities scaffolded for beginner to advanced learners.
- Run and interpret **collocation analysis** in **CQPweb** (window spans, Log-Likelihood, anti-collocation, dispersion, and positional thinning).
- Compare near-synonyms (`utterly` vs. `perfectly`) across L1 (**BE06**) and L2 (**Longman Learners' Corpus**) writing.

## Quick Warm-Up

Have you ever used a corpus (or concordance examples) to learn or teach a language? Where do you think real corpus examples help learners most—and where might raw data overwhelm beginners?

## 1. Corpora in Language Learning Research & Learner Corpora

Both **corpus linguistics** (patterns of language use) and **SLA** (patterns of language learning) focus on **systematic variation**—L2 learner errors and choices are not random noise; they reflect L1 background, proficiency, task, and instruction.

Corpora help SLA research in three ways: (1) going beyond single-speaker intuition (Durant, 2005), (2) verifying findings on large L1 and L2 datasets, and (3) providing **frequency and context** information that guides what learners encounter, process, and need to learn first.

### The Comparative Approach & Major Learner Corpora

Learner corpus research compares **L2 vs. L1** (against a target benchmark) or **L2 vs. L2** (across proficiency levels, L1s, or tasks). Current gaps in the field: *English* dominates other languages, *written* corpora outnumber spoken/multimodal ones, and *cross-sectional* snapshots outnumber longitudinal studies.

| Learner Corpus | Mode | Size | Key Focus |
| :--- | :--- | :--- | :--- |
| **ICLE** | Written | Multi-million | University EFL essays across multiple L1s |
| **Longman Learner Corpus (LLC)** | Written | ~10M words | Diverse L1s & levels (Beginner–Advanced) |
| **Cambridge Learner Corpus (CLC)** | Written | Multi-million | Error-coded Cambridge exam scripts |
| **LINDSEI** | Spoken | 1.5M words | Spoken L2 interviews across L1s |
| **Trinity Lancaster Corpus (TLC)** | Spoken, interactive | **4.1M words** | Largest spoken L2 English corpus (GESE exams; ~2,000 speakers, ages 8–72, CEFR B1–C2, 12 L1s) |

**Three Key Findings from TLC:**
1. **Proficiency & Politeness:** Higher-proficiency learners soften disagreements much more effectively.
2. **Task Sensitivity:** Advanced speakers systematically shift language across 4 speaking tasks.
3. **L1 Transfer:** Speakers' first language shapes spoken L2 phrasal verb frequency and choice (Marin Cervantes & Gablasova, 2017).

## 2. Corpus-Based Teaching Materials & Data-Driven Learning (DDL)

Using corpus data in class offers two big benefits—**exposure to authentic language** and **active discovery learning**—boosting retention, autonomy, and confidence.

### Case Study: Teaching Spoken Disagreement (Gablasova & Brezina, 2017)

Disagreeing is socially face-threatening, so skilled speakers soften it with hedges (*I think*, *I'm not sure*), delays (*erm*, *well*, `<.>`), and laughter (`<laugh>`). In TLC, mitigated disagreements climb with proficiency: **~38%** (Lower-intermediate) → **~40%** (Intermediate) → **~54%** (Advanced)—even though lower-level learners *already knew* the hedging words! The gap was pragmatic, not vocabulary.

Teachers apply corpus findings at three levels:
1. **Corpus-informed:** Teacher checks corpus data behind the scenes to plan lessons.
2. **Corpus-based:** Curated concordance lines (e.g., ranking 12 real TLC disagreements from *very successful* to *quite unsuccessful*) or extended dialogue transcripts.
3. **Data-Driven Learning (DDL)** *(coined by Tim Johns, 1980s)*: Learners search corpus data directly themselves. Meta-analyses show strong learning gains (Boulton & Cobb, 2017), but beginners can feel lost with truncated lines (Gilquin & Granger, 2010). Fix this by giving **written + oral instructions**, training learners in **software, concordance reading, and spotting real patterns** (Sripicharn, 2010), and scaffolding from **controlled printed worksheets** to **independent queries** (using friendly platforms like **BNClab**, `#LancsBox X`, or CQPweb).

> **Why This Matters (Practical & NLP Takeaway):** The TLC disagreement gap shows why surface n-gram features miss pragmatic skill in **Automated Speaking Assessment** and **Grammatical Error Correction (GEC)**—learners already use tokens like *I think*, so models must track discourse context and turn position.

## 3. Hands-On Lab 1: Exploring `TLC Hub` & CQPweb Collocations

### 3.1 Quick Tour of `TLC Hub`

Visit `http://corpora.lancs.ac.uk/trinity` (password: `Lancaster1964`) to explore >4M words of spoken L2 English without complex query syntax. Searching `"I think"` immediately reveals higher usage among **younger speakers**, **higher-proficiency speakers**, and **speakers from China** compared to India.

### 3.2 Statistical Collocation in `CQPweb` (Dr. Andrew Hardie)

From any CQPweb query result, select **Collocations → Go**. CQPweb compares token frequencies inside your chosen window (default max `±5`) against the whole-corpus (or subcorpus) frequency list. *(Note: On huge restricted subcorpora like 325M-word EEBO subsets, CQPweb falls back to the main-corpus frequency list for speed; CQPweb also now includes **Log Ratio**.)*

**Reading the Results Table (Demo: verb `happen`, 1,788 hits, window `-3` to `+3`):**
- **Word:** Case-insensitive (capitalization shown is just whichever variant appeared first).
- **Expected vs. Observed:** For `what`, Expected = **18.9**, Observed = **554** (~30× higher!) → **Log-Likelihood = 2,721** (#1). Even though `to` has more raw hits, `to` is so common overall (159,000) that `what` wins on statistical evidence.
- **In no. of texts (Dispersion):** `what` appears in **426 / 1,000 texts**, confirming it is widespread, not clumped in one file.
- **Anti-collocation (Negative LL):** CQPweb adds a minus sign when $O < E$ to flag words that *avoid* the node (e.g., `the` and `of` around verb `happen`).
- **Detailed View & Positional Thinning:** Click any collocate (`what`) to compare 6 statistics (**Dice, LL, t-score, z-score, $\text{MI}^3$, MI**) and see exact position counts (`-3`: 51, **`-2`: 267**, **`-1`: 225**, `+1`: 0, `+2`: 8, `+3`: 3). Clicking a count (**collocation thinning**) opens those exact lines—showing that rare `+2` hits are separated by punctuation or `and` (a new clause, not a true post-verbal collocate!).

## 4. Hands-On Lab 2: `utterly` vs. `perfectly` in L1 & L2 Writing

Dictionaries define both **`utterly`** and **`perfectly`** as *"completely"*, yet they behave very differently. Compare them in **CQPweb** across **BE06** (1M-word L1 written British English) and the **Longman Learners' Corpus (LLC)** (Beginner vs. Advanced L2 writing):

1. **Task 1 (L1 in BE06):** Record normalized frequencies (pmw) of `utterly` and `perfectly`, and sort concordances to check their semantic prosody.
2. **Task 2 (L2 in LLC):** Compare Beginner (`perfectly`: 9.64; `utterly`: 0) and Advanced (`perfectly`: 21.14; `utterly`: 5.83) rates against BE06, and inspect all **8 advanced L2 lines of `utterly`** (*utterly differents, disagree, dissatisfied [×2], impoverished, incorrect, reject, with it and modern*).
3. **Task 3 (Teaching):** How should instruction differ for beginners vs. advanced learners?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Official Answer Key&lt;/strong&gt;&lt;/summary&gt;

| Word | LLC Beginner (pmw) | LLC Advanced (pmw) | BE06 L1 (pmw) |
| :--- | :---: | :---: | :---: |
| **`perfectly`** | 9.64 | 21.14 | **47.95** |
| **`utterly`** | 0 | 5.83 | **28.77** |

- **Semantic Prosody (BE06):** `utterly` strongly leans **negative** (*utterly lost, miserable, hostile*); `perfectly` strongly leans **positive** (*perfectly honest, calm, reasonable*), though both can appear in neutral contexts.
- **Proficiency Trend & Quality:** Beginners haven't adopted `utterly` yet; advanced learners still underuse both relative to L1 writers, but mirror the L1 ratio (`perfectly > utterly`)—and **6 of their 8 `utterly` uses** pair with negative collocates, showing they have picked up its negative semantic prosody!
- **Teaching Focus:** Help **beginners** build basic adverb range; teach **advanced learners** rarer near-synonyms (`utterly`) along with their **semantic prosody** and collocations.

&lt;/details&gt;

## 5. Perspectives from the Field (Expert Interviews)

- **Costas Gabrielatos (Edge Hill University):** Applies **Contrastive Interlanguage Analysis (CIA)** to build pedagogical grammars. Shows how learner errors stem from both **L1 transfer** (French *en fait* → overusing *in fact*; Greek single present tense → overusing *-ing*) and **flawed textbooks** (*good learners faithfully copying bad input*). Warns against the **"oranges and grapefruits"** mistake of comparing 16-year-old L2 novices directly against professional adult writers in the BNC.
- **Chris Tribble (King's College London & Lancaster):** Advocates **"corpus methods"** over dropping a massive general corpus into every classroom. Recommends small, locally relevant **apprentice corpora** (e.g., 200k–500k words of student essays or 20–30 PDF journal articles from a student's own field) compared against **BAWE/MICASE** using lexical bundles and accessible tools (**AntConc**, **WordSmith**, **Compleat Lexical Tutor**, **BYU Corpora**).
- **Patrick Hanks (Wolverhampton & UWE; 1940–2024):** Managed **COBUILD** under John Sinclair (*"every distinction in meaning is associated with a distinction in form"*) and built the **Pattern Dictionary of English Verbs (PDEV)**. Developed the **Theory of Norms and Exploitations (TNE)** separating conventional **norms**, creative **exploitations** (*maiden uncle*, *ambushing merrily*), and **errors**—and presciently warned that web-crawled **computer-generated marketing text** degrades corpus quality (foreshadowing modern AI data-contamination concerns).
- **Elaine Boyd (Trinity College London):** Explains how Trinity's performance-based **GESE** exams (with **12 micro-grades** subdividing CEFR bands and authentic two-way dialogue) partnered with Lancaster to build the **Trinity Lancaster Corpus**, supporting examiner training, test validation, and open SLA research.

## 6. Check Your Understanding

### Self-Check Quiz

1. **Which approach is standard in learner corpus research?** (A) Historical · (B) Comparative (L2 vs. L1 / L2 vs. L2) · (C) Introspective
2. **What are the two main benefits of using corpus data with learners?** (A) Faster memorization & less prep · (B) Exposure to authentic language & discovery learning · (C) Auto-grading & no grammar
3. **The Trinity Lancaster Corpus is a corpus of...** (A) Written academic L1 English · (B) Spoken, interactive L2 English · (C) L1 child speech
4. **Data-Driven Learning (DDL) means...** (A) Teachers hide examples · (B) Learners work directly with corpus data · (C) AI writes textbooks
5. **What did Gablasova & Brezina (2017) find about L2 disagreement?** (A) Beginners lacked hedging words · (B) Advanced learners never disagreed · (C) Disagreement became more polite/mitigated as proficiency rose

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. **B** · 2. **B** · 3. **B** · 4. **B** · 5. **C** (~38% → ~40% → ~54%)

&lt;/details&gt;

### Discussion Prompt: Your Dream Learner Corpus

If you could build any learner corpus, what language(s), modes (spoken/written/multimodal), speaker metadata, and research or teaching/NLP goals would it serve?

## 7. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Anti-Collocation** | Words that systematically *avoid* occurring near a node (flagged with negative LL in CQPweb). |
| **CIA** | *Contrastive Interlanguage Analysis* — comparing L2 vs. L1 or L2 vs. L2 learner corpora. |
| **Collocation Thinning** | Filtering a concordance to show only hits where a chosen collocate appears in a specific slot. |
| **DDL** | *Data-Driven Learning* — learners exploring corpus data directly to discover patterns (Tim Johns). |
| **TNE** | *Theory of Norms and Exploitations* — Patrick Hanks's framework separating norms, creative exploitations, and errors. |

## 8. Further Reading & Useful Links

- **Projects & Tools:** [Corpus for Schools](https://www.google.com/search?q=http%3A%2F%2Fwww.lancaster.ac.uk%2Fcorpusforschools) | [Spoken Learner Corpus Project](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2Fcass-projects%2Fthe-spoken-learner-corpus-slc-project%2F) | [Trinity College London](https://www.google.com/search?q=http%3A%2F%2Fwww.trinitycollege.com%2F)
- **Core Readings:** Gablasova et al. (2017), [Epistemic stance in spoken L2](https://www.google.com/search?q=https%3A%2F%2Facademic.oup.com%2Fapplij%2Farticle%2F38%2F5%2F613%2F2952204), *Applied Linguistics*; McEnery et al. (2019), [Learner Corpora \& SLA](https://www.google.com/search?q=https%3A%2F%2Fwww.cambridge.org%2Fcore%2Fservices%2Faop-cambridge-core%2Fcontent%2Fview%2F9043EF90E605FCE276CEF6C375A4C9C8%2FS0267190519000096a.pdf%2Fcorpus_linguistics_learner_corpora_and_sla_employing_technology_to_analyze_language_use.pdf), *ARAL*; Johns (1990), [From Printout to Handout](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Ftim-johns.pdf); [Corpora \& Language Teaching (TESL-EJ)](https://www.google.com/search?q=https%3A%2F%2Fwww.tesl-ej.org%2Fej32%2Fa1.html); Boulton & Cobb (2017), *Language Learning*; Gablasova, Brezina, & McEnery (2019), *IJLCR*; O'Keeffe & Walsh (2012), [CLLT](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fokeeffe.pdf).
- **Optional Talks & Multilingual:** [Vaclav Brezina — New GSL (YouTube)](https://www.google.com/search?q=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DUDSqTsEPziU) | [Detmar Meurers — CompLing \& ICALL](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fmeurers-wk7%2Findex.htm) | [Spanish (Corpas)](https://www.google.com/search?q=http%3A%2F%2Fwww.trans.uma.es%2Ftrans_05.html) | [Portuguese (Antunes et al., COPLE2)](https://www.google.com/search?q=http%3A%2F%2Fojs.letras.up.pt%2Findex.php%2FAPL%2Farticle%2Fdownload%2F1586%2F1409) | [Portuguese (Pinto, 2012)](https://www.google.com/search?q=http%3A%2F%2Fwww.clul.ulisboa.pt%2Ffiles%2Fjorge_pinto%2FJorge_Pinto_Artigo_Diacritica_26-1.pdf)
