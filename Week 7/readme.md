# Week 7: Corpora in Language Learning, Learner Corpora & Statistical Collocation in CQPweb

> **Course:** *Corpus Linguistics and New Technologies: Data, Language, Society* (Lancaster University / ESRC Centre for Corpus Approaches to Social Science — CASS)  
> **Audience:** Beginner-to-intermediate Master's students in NLP & Computational Linguistics  
> **Coverage:** Steps 7.1 – 7.23 (Language Learning & DDL Lectures, Quiz, TLC Hub & CQPweb Collocation Tutorials, `utterly`/`perfectly` Practical Worksheet + Answer Key, Readings, Corpus for Schools, Researcher Interviews, and Optional Advanced Resources)

## Learning Objectives

By the end of Week 7, you will be able to:

1. Explain how **Second Language Acquisition (SLA)** and **corpus linguistics** intersect to study systematic L2 variation through **comparative learner corpus analysis** (L2 vs. L1 and L2 vs. L2).
2. Evaluate the design, metadata, and empirical applications of major learner corpora—especially the **Trinity Lancaster Corpus (TLC)** of spoken L2 English—and query learner speech directly via **TLC Hub**.
3. Design **corpus-informed**, **corpus-based**, and **Data-Driven Learning (DDL)** teaching interventions across the convergent-to-divergent activity continuum.
4. Configure and interpret **proximity-based statistical collocation analysis** in **CQPweb**, including frequency-list scaling on restricted subcorpora, **Log-Likelihood** significance and **anti-collocation**, **text dispersion**, positional collocate profiles, and **collocation thinning**.
5. Diagnose near-synonym usage and **semantic prosody** (`utterly` vs. `perfectly`) across L1 (**BE06**) and L2 (**Longman Learners' Corpus**) writing, and connect learner corpus research, **Contrastive Interlanguage Analysis (CIA)**, and **Theory of Norms and Exploitations (TNE)** to core NLP tasks.

## 1. Introduction & Warm-Up (Steps 7.1 – 7.2)

Week 7 completes the two-week applied block begun in Week 6, shifting focus from *language testing* to **language learning and learner corpora**—one of the core research strands at Lancaster University's Centre for Corpus Approaches to Social Science (CASS). On the practical side, you will explore spoken L2 data through the **Trinity Lancaster Corpus (TLC Hub)** and master **collocation analysis in CQPweb**, applying both to a comparative L1/L2 near-synonym study.

**Warm-Up Reflection (Step 7.2):**
1. Do you have experience using corpora in language learning or teaching?
2. Do you think corpora can be useful for language learning and teaching—and where might raw corpus data fall short?

## 2. Lecture: Corpora and Language Learning (Steps 7.3 – 7.6)

*Instructor: Dr Dana Gablasova*

### 2.1 Part 1: Corpora and Language Learning Research (Step 7.3)

Corpus linguistics and Second Language Acquisition (SLA) share a foundational focus on **patterns**: corpus linguistics uncovers *patterns of language use*, while SLA investigates how L2s are acquired and which internal and external factors shape *patterns in language learning*.

A central SLA principle is **systematic variation** (Tarone 1988; Ellis 1985, 2008): L2 learner output is not random noise. Studying systematic variation reveals what learners know and struggle with, isolates influencing variables (L1 background, proficiency, task, instruction), and directly informs pedagogy and assessment.

Corpora make three major contributions to language learning research:

1. **Empirical evidence beyond reference books and native-speaker intuition:** Traditional grammars and single-speaker judgments are incomplete and idiosyncratic. As **Durant (2005: 42)** notes, an individual's intuition reflects *"one particular speaker's repertoire and awareness... Idiosyncrasies of personal history"*; *"Only with data from many native speakers can variant modes combine into an overall, polyphonic image of a public language."*
2. **Large datasets for statistical verification:** Corpora enable large-scale quantitative testing and replication of smaller-scale SLA studies by combining two complementary sources of evidence:
   - **Native/L1 speaker corpora** (representing the target variety or expert benchmark).
   - **Learner/L2 speaker corpora** (capturing authentic learner production).
3. **Frequency information and contextualised use:** Unlike static dictionaries or grammar books, corpora quantify overall frequency, co-occurrence (collocation), genre typicality, and contextual probability. Frequency has direct consequences for:
   - **Processing:** Frequent patterns are encountered more often and processed faster.
   - **Production:** Frequent expressions are needed more often in real communication.
   - **Acquisition & mental representation:** Shapes acquisition order and the balance between implicit and explicit learning.
   - **Curricular sequencing:** Guides which items and constructions teachers should prioritize first.

### 2.2 Part 2: Learner Corpora (Step 7.4)

Learner corpora are principled collections of L2 production structured around interaction mode (spoken, written, online, multimodal), genres, elicitation tasks, and rich speaker metadata (L1 background, proficiency level, age, and learning history).

The standard methodology is the **comparative approach**:
- **L2 vs. L1:** Comparing learner output against a native/expert target benchmark.
- **L2 vs. L2:** Comparing learner subgroups across proficiency levels, L1 backgrounds, or communicative tasks.

**Current Field Trends & Gaps:**
- **Target language:** English far outweighs other languages.
- **Mode:** Written learner corpora far outnumber spoken and multimodal corpora.
- **Time span:** Cross-sectional designs (different learners at different proficiency levels) far outnumber longitudinal designs (tracking the same learners over time).

| Learner Corpus | Mode | Approximate Size | Key Characteristics |
| :--- | :--- | :--- | :--- |
| **ICLE** (International Corpus of Learner English) | Written | Multi-million (subcorpora by L1) | Argumentative essays by university-level EFL learners across multiple L1s |
| **Longman Learner Corpus (LLC)** | Written | ~10M words | Written English across diverse L1 backgrounds and proficiency levels (Beginner–Advanced) |
| **Cambridge Learner Corpus (CLC)** | Written | Multi-million | Exam scripts from Cambridge English assessments, error-coded |
| **LINDSEI** (Louvain International Database of Spoken English Interlanguage) | Spoken | **1.5M words** | Spoken L2 interviews across multiple L1 backgrounds |
| **Trinity Lancaster Corpus (TLC)** | Spoken, interactive | **4.1M words** (>4M) | Largest spoken L2 English corpus; built by Lancaster University + Trinity College London from **GESE** exams |

#### Case Study: The Trinity Lancaster Corpus (TLC)
- **Source:** Graded Examinations in Spoken English (**GESE**), jointly developed by Lancaster University and Trinity College London.
- **Scale & Diversity:** **4.1M words** from **1,900** (slides) to **>2,000** (TLC Hub) L2 speakers; ages **8 to 72**; three main CEFR bands (**B1, B2, C1/C2**); **2–4** interactive speaking tasks per speaker; **12** L1 and cultural backgrounds.
- **Three Comparative TLC Findings:**
  1. **Proficiency vs. Pragmatics (Disagreement):** Higher-proficiency speakers employ significantly more politeness and mitigation strategies when disagreeing (less blunt, more indirect).
  2. **Task Sensitivity (4 Speaking Tasks):** Advanced L2 speakers systematically shift linguistic and pragmatic strategies across different communicative tasks.
  3. **L1 Background vs. Phrasal Verbs:** Speakers' L1 significantly shapes both the frequency and choice of spoken L2 phrasal verbs (**Marin Cervantes & Gablasova 2017**; **Gablasova, Brezina & McEnery 2019**).

### 2.3 Part 3: Developing Corpus-Based Teaching Materials (Step 7.5)

Using corpus data with learners delivers two overarching pedagogical benefits, each operating across cognitive, pedagogical, and motivational dimensions:

| Benefit | Cognitive Dimension | Pedagogical Dimension | Motivational Dimension |
| :--- | :--- | :--- | :--- |
| **Exposure to Authentic Language** | Supports implicit, automatized, fluent acquisition of collocations and patterns | Mirrors real users and settings, easing classroom-to-real-world transfer | Builds confidence and readiness for authentic communication |
| **Discovery Learning** | Active problem-solving produces deeper, longer-retained knowledge | Fosters independent, autonomous learning habits | Empowers learners through self-directed, rewarding exploration |

**Three-Stage Material Development Cycle:**
1. **Investigate target/expert use** in an L1 or expert corpus.
2. **Investigate L2 learner difficulty** in a learner corpus.
3. **Select salient patterns and authentic examples** to design targeted teaching materials.

#### Case Study: Teaching Disagreement in Spoken English (Gablasova & Brezina 2017)
Disagreement is frequent in real interaction yet socially face-threatening ("negative" speech act). Effective speakers soften disagreement using **mitigating politeness strategies**:
- **Hedging:** *I think, I'm not sure, actually, would depend*
- **Delays and hesitations:** *erm, well*, micro-pauses (`<.>`)
- **Paralinguistic softeners:** `<laugh>`

In TLC, the proportion of disagreements containing mitigating features rises sharply with proficiency:

| Proficiency Level | Disagreements with Mitigating Features |
| :--- | :--- |
| **Lower-intermediate** | **~38%** |
| **Intermediate** | **~40%** |
| **Advanced** | **~54%** |

Crucially, this gap is statistically significant *even though lower-proficiency learners already possessed the hedging words in their vocabulary*—the gap is pragmatic, not purely lexical.

**Three Types of Corpus-Driven Teaching Materials:**
1. **Corpus-informed:** The teacher consults corpus evidence behind the scenes to decide what to teach, how to sequence items, and which errors to address.
2. **Corpus-based (Patterns):** Curated or lightly adapted corpus lines—e.g., 12 authentic TLC disagreement examples (A–L, ranging from mitigated *"I agree with this point but don't you think maybe..."* to blunt *"no way"* and *"I think he's stupid"*) that learners rate on a 1–5 scale (*very successful* to *quite unsuccessful*).
3. **Corpus-based (Contextualised Use):** Extended authentic transcripts—e.g., a TLC dialogue on *prolonging life expectancy over 100* featuring Speaker 2 (a 16-year-old male Indian L2 speaker) using natural mitigation (*"erm <.> I'm not really sure"*, *"well I agree but..."*).

### 2.4 Part 4: Data-Driven Learning (DDL) (Step 7.6)

Coined by **Tim Johns in the 1980s**, **Data-Driven Learning (DDL)** refers to **learner-mediated (direct) use of corpora**, where learners act as linguistic researchers inspecting corpus data themselves to induce patterns.

- **Empirical Evidence & Practical Friction:** A landmark meta-analysis (**Boulton & Cobb 2017**) reports robust positive learning gains from DDL, while **Gilquin & Granger (2010)** document real-world friction: *teachers* cite preparation time, training needs, and computer logistics; *learners* often struggle with truncated concordance lines and unfamiliar vocabulary.

**Four Levels of Effective Learner Preparation:**
1. **Reflecting on aims:** Match the task to audience (proficiency, L1, discipline), target linguistic feature, learner needs, and goal (introducing, developing, or correcting misuse).
2. **Clear instructions:** Provide **both written and oral** instructions—essential for lower-proficiency learners.
3. **Structured training (Sripicharn 2010):** Explicitly train learners in three competencies:
   - Operating corpus software/interfaces.
   - Reading and interpreting concordance lines.
   - Interpreting quantitative results (distinguishing real patterns from noise).
4. **Activity continuum and data access:** Scaffold learners progressively from **controlled, teacher-directed convergent tasks** (often printed, preselected, cleaner concordances suited to lower proficiency) toward **learner-directed divergent tasks** (autonomous, personally relevant queries with higher cognitive and statistical demands). Direct access can use full corpus platforms (**CQPweb**, **Sketch Engine**, **`#LancsBox`**, **COCA**) or guided web platforms like **BNClab** (e.g., querying `sick` yields **663 results / 48.41 pmw**, paired with sociolinguistic worksheets such as *Why are people judged by the way they speak?*).

#### Lecture Reference List (Steps 7.3 – 7.6)
- Boulton, A., & Cobb, T. (2017). Corpus use in language learning: A meta-analysis. *Language Learning*, 67(2), 348–393.
- Durant, A. (2005). *Meaning in the Media*.
- Ellis, R. (1985; 2008). *Understanding Second Language Acquisition* / *The Study of Second Language Acquisition*.
- Gablasova, D., & Brezina, V. (2017). Disagreement in L2 spoken English: From learner corpus research to corpus-based teaching materials.
- Gablasova, D., Brezina, V., & McEnery, T. (2019). The Trinity Lancaster Corpus: Development, description and application. *International Journal of Learner Corpus Research (IJLCR)*, 5(2), 126–160.
- Gilquin, G., & Granger, S. (2010). How can data-driven learning be used in language teaching?
- Marin Cervantes, I., & Gablasova, D. (2017). Phrasal verbs in L2 spoken English.
- Sripicharn, P. (2010). How can we prepare learners for using language corpora?
- Tarone, E. (1988). *Variation in Interlanguage*.

> **NLP & Computational Linguistics Bridge:**  
> Learner corpus research maps directly onto **Grammatical Error Correction (GEC)**, **Native Language Identification (NLI)**, and **Automated Speaking Assessment (ASA)**. The TLC disagreement study illustrates a classic **pragmatic-competence gap** that surface-level lexical/n-gram features miss: lower-proficiency learners already have the tokens (*I think, maybe*) in their vocabulary distribution, so detecting pragmatic mitigation requires discourse-level sequence modeling (hedging + hesitation markers + turn-initial position). Likewise, the field's imbalance (`English > other languages`, `written > spoken`, `cross-sectional > longitudinal`) mirrors the exact data bottlenecks in multilingual GEC and speech-based L2 assessment benchmarks.

## 3. Week 7 Knowledge Check Quiz (Step 7.7)

Test your understanding of Steps 7.3–7.6 before expanding the answer key.

1. **Which approach is commonly used in corpus-based research using learner corpora?**
   - A) Historical approach
   - B) Comparative approach
   - C) Introspective approach
2. **What are the two major benefits when using corpus data with language learners?**
   - A) Faster memorization and reduced teacher workload
   - B) Exposure to authentic language and discovery learning
   - C) Automated grading and elimination of grammar instruction
3. **The Trinity Lancaster Corpus is a corpus of...**
   - A) Written academic L1 English
   - B) Spoken, interactive L2 English
   - C) Longitudinal L1 child language acquisition
4. **Data-driven learning (DDL) is a teaching approach in which...**
   - A) Teachers summarize corpus statistics without showing learners any examples
   - B) Learners work with corpus data directly
   - C) Algorithms automatically generate textbooks from web text
5. **In a study on expression of disagreement in L2 spoken English, Gablasova & Brezina (2017) found:**
   - A) Lower-proficiency learners lacked the vocabulary needed for hedging
   - B) Disagreement frequency dropped to zero at advanced proficiency
   - C) The expression of disagreement became more polite with increasing proficiency

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answer Key &amp; Explanations&lt;/strong&gt;&lt;/summary&gt;

1. **B — Comparative approach.** Learner corpus research routinely compares L2 vs. L1 corpora (target benchmark) or L2 vs. L2 corpora (across proficiency levels, L1s, or tasks).
2. **B — Exposure to authentic language and discovery learning.** Both operate across cognitive, pedagogical, and motivational dimensions.
3. **B — Spoken, interactive L2 English.** Compiled from Trinity College London's GESE speaking exams (>4M words, ~2,000 L2 speakers).
4. **B — Learners work with corpus data directly.** Coined by Tim Johns in the 1980s to describe learner-mediated exploration of corpus data.
5. **C — The expression of disagreement became more polite with increasing proficiency.** Mitigated disagreements rose from ~38% (lower-intermediate) and ~40% (intermediate) to ~54% (advanced).

&lt;/details&gt;

## 4. Hands-On Tool Tutorials (Steps 7.8 – 7.11)

### 4.1 Exploring the Trinity Lancaster Corpus via TLC Hub (Step 7.8)

**TLC Hub** provides a BNClab-style web interface for exploring spoken L2 English without needing command-line or CQP syntax:
- **Platform URL:** `http://corpora.lancs.ac.uk/trinity`
- **Access Password:** `Lancaster1964`
- **Dataset Scope:** >4 million words from >2,000 L2 speakers across countries including Argentina, China, Italy, Mexico, Russia, Spain, and Sri Lanka.
- **Walkthrough Query (`"I think"`):** Comparing sociolinguistic and learner variables in TLC Hub shows that `"I think"` is used more frequently by:
  - **Younger speakers** than older speakers.
  - **More proficient speakers** than lower-proficiency speakers.
  - **Speakers from China** compared to **speakers from India**.
- **Open-Access Reference:** Gablasova, D., Brezina, V., & McEnery, A. (2019). *The Trinity Lancaster Corpus: Development, description and application.* *International Journal of Learner Corpus Research*, 5(2), 126–160.

### 4.2 CQPweb Collocation Analysis — Part 1: Options & Frequency-List Scaling (Steps 7.9 – 7.10)

*Instructor: Andrew Hardie (optional track if working exclusively in `#LancsBox`)*

Week 7 introduces statistical collocation in **CQPweb**. Starting from **any** query result (e.g., `something`, a POS tag, or a multi-word phrase), select **Collocations** from the concordance menu and click **Go**.

**How CQPweb Computes Collocations:**
1. It compiles a **collocation database**—a frequency table of all tokens occurring within the window around your node query.
2. It compares those observed window frequencies against a **reference frequency list** (the whole corpus or active subcorpus).

**Key Settings on the Collocation Options Screen:**
- **Include Annotation:** Word forms are always included. The primary annotation (usually POS tag) is checked by default. Any additional word-level annotations you want to inspect on the results screen (e.g., `lemma`, `simple tag`) must be checked here, at a small computational cost.
- **Maximum Window Span:** Defaults to `±5` (demo raised to `±6`). This sets the *hard ceiling* for the interactive `From`/`To` span selector on the results screen (which defaults to `3L–3R`).

**Subcorpus Frequency-List Scaling (Restricted Queries):**  
When running collocations on a **restricted query** (a custom subcorpus), CQPweb must decide whether to compile an exact subcorpus frequency list or approximate using the whole-corpus frequency list:

| Subcorpus Size Tier | Demo Example | CQPweb Behavior | Speed vs. Accuracy Trade-Off |
| :--- | :--- | :--- | :--- |
| **Small** (~3.4M words) | Standard restricted subset | Compiles subcorpus frequency list on the fly | Brief wait; exact subcorpus baseline |
| **Medium** (27.5M words) | EEBO 1500–1549 (lemma `happen`) | Warns of multi-minute wait & disk usage; lets user choose compile-and-cache vs. main-corpus approximation | Main-corpus (1.2B words) runs in **12.451s**, but is valid only if word frequencies are roughly homogeneous across periods |
| **Huge** (325M words) | EEBO 1600–1649 | Blocks on-the-fly compilation entirely | Forces main-corpus frequency list to protect server resources |

> **Update Note (Step 7.10):** Since the tutorial video was recorded, CQPweb added the **Log Ratio** effect-size statistic alongside its existing significance and association measures.

### 4.3 CQPweb Collocation Analysis — Part 2: Interpreting the Results & Detailed View (Step 7.11)

*Instructor: Andrew Hardie — Demo Query: verb `happen` (`1,788` matches; `2,996` unique token types in the collocation database; default display span `-3` to `+3`)*

CQPweb's collocation engine is **query-agnostic**: whether your node is a word, a POS tag, or a 3-word phrase, the results table follows the same structure.

| Column | Meaning | Demo Example (`happen` as verb) |
| :--- | :--- | :--- |
| **No.** | Display rank under the currently selected statistic | `1` (`what`), `2` (`to`) |
| **Word** | Collocate type (**case-insensitive**; all case variants are merged, and displayed capitalization is simply whichever variant appeared first in the database—e.g., lowercase `what` at #1 vs. capitalized `Whatever` at #10) | `what`, `to`, `Whatever` |
| **Total no. in whole corpus** | Baseline frequency in the corpus (or subcorpus, if a subcorpus frequency table was used) | `what`: ~12,000; `to`: `159,000` |
| **Expected collocate frequency** | Count expected within the node window if the word were distributed completely evenly by chance | `what`: **18.9** |
| **Observed collocate frequency** | Actual count within the node window (clickable link -> opens thinned concordance across all positions) | `what`: **554** (~30–40x expected) |
| **In no. of texts** | Dispersion: how many texts containing the node also contain this collocate in the window | `what`: **426 / 1,000** texts |
| **Log-likelihood value** | Default sorting statistic measuring *amount of evidence* that Observed $\neq$ Expected | `what`: **2,721** |

**Key Analytical Principles Demonstrated in Step 7.11:**
- **Raw frequency vs. statistical evidence:** `to` (#2) has a *higher* observed collocate frequency and occurs in *more* texts than `what` (#1), yet ranks lower in Log-Likelihood because `to` is drastically more common overall (`159,000`), inflating its expected frequency.
- **Dispersion sanity check:** Comparing `In no. of texts` (`426`) to `Observed collocate frequency` (`554`) confirms that `what + happen` is genuinely spread across the corpus rather than concentrated in a single idiosyncratic file.
- **Log-Likelihood thresholds & signed anti-collocation:** Standard significance thresholds sit around $G^2 > 3.84$ ($p < 0.05$), $6.63$ ($p < 0.01$), and $15.13$–$16+$ ($p < 0.0001$). Near the middle of the list, low-evidence items drop toward zero (e.g., `your`: $E = 8.9, O = 11 \Rightarrow \text{LL} = 0.4$). Mathematically, Log-Likelihood is non-negative, but **CQPweb attaches a minus sign when $O < E$** to flag **anti-collocation (avoidance)**—e.g., `man` (slight negative), an item with $E = 42.6$ vs. $O = 16$, down to the strongest avoiders of verb `happen`, `the` and `of`, with negative scores in the hundreds.

#### Detailed Collocate Screen & Collocation Thinning
Clicking a collocate word (e.g., `what`) opens the **Detailed Information** screen with two panels:
1. **Multi-Statistic Comparison Table:** Displays all six built-in measures simultaneously for the active span (`-3` to `+3`): **Dice coefficient**, **Log-Likelihood**, **t-score**, **z-score**, **$\text{MI}^3$ (Mutual Information cubed)**, and **MI (Mutual Information)**.
2. **Positional Distribution Table (`-3` to `+3`):** Breaks down exact counts, text dispersion, and percentage share per offset relative to `happen` (mirroring WordSmith's positional view):

| Position Relative to `happen` | `-3` | `-2` | `-1` | `+1` | `+2` | `+3` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Observed Count of `what`** | `51` | `267` (~48%) | `225` (~40%) | `0` | `8` | `3` |
| **Typical Pattern** | *what _ _ happen* | *what _ happen* | *what happened* | *(none)* | *happen [punct/and] what* | *happen _ _ what* |

Clicking any positional count performs **collocation thinning**, returning a standard concordance filtered to only those matches with the collocate bolded in context (e.g., `225` hits for `what` at `-1` out of `1,788` total). Inspecting the rare right-hand hits (`+2`: `happen _ what`) reveals that the intervening token is almost always punctuation or `and`, proving that `what` actually belongs to a **separate clause** rather than forming a true post-verbal collocation.

> **NLP & Computational Linguistics Bridge:**  
> CQPweb's collocation pipeline exposes the exact statistical machinery behind distributional semantics. Word2Vec's Skip-Gram with Negative Sampling (SGNS) implicitly factorizes a shifted **PMI** matrix (Levy & Goldberg 2014), whereas CQPweb lets you compare **effect-size** measures (MI, Dice, Log Ratio) against **significance/frequency-weighted** measures (Log-Likelihood, t-score, $\text{MI}^3$) side by side. Meanwhile, CQPweb's **text-dispersion check** plays the same role as **document frequency (DF)** in TF-IDF—preventing bursty, single-document terms from dominating lexical associations—and **positional thinning** demonstrates why unordered bag-of-words windows blur syntactic clause boundaries that dependency-based embeddings or self-attention heads must separate.

## 5. Practical Activity: Near-Synonyms `utterly` vs. `perfectly` in L1 & L2 Writing (Steps 7.12 – 7.14)

This CQPweb worksheet applies Dr Gablasova's comparative methodology to two near-synonymous degree adverbs—**`utterly`** and **`perfectly`**—across two written corpora:
- **British English 2006 (BE06):** 1M-word corpus of written British English (L1 benchmark).
- **Longman Learners' Corpus (LLC):** Written English from L2 learners across L1 backgrounds and proficiency levels (Beginner vs. Advanced).

Both adverbs mean *"completely / to a high degree"* in the *Oxford Advanced Learner's Dictionary* (OALD), yet they are rarely interchangeable.

### Worksheet Tasks (Step 7.12)
- **Task 1 (L1 Analysis in BE06):** Query `utterly` and `perfectly` in BE06 on CQPweb. Record their **normalised frequencies (per million words)** and use the **Sort** function to inspect their surrounding lexical contexts.
- **Task 2 (L2 Analysis in LLC):**
  1. Complete the comparative frequency table (normalised per 1M words) by adding your BE06 figures alongside the LLC Beginner and Advanced counts.
  2. Describe the frequency trend as L2 proficiency increases.
  3. Inspect all **8 concordance lines** of `utterly` produced by advanced learners in LLC (*utterly differents*, *utterly disagree*, *utterly dissatisfied* [x2], *utterly impoverished*, *utterly incorrect*, *utterly reject*, *utterly with it and modern*) and compare their usage against BE06.
- **Task 3 (Pedagogical Reflection):** Are `utterly` and `perfectly` equally problematic for beginner and advanced learners? How should teaching focus differ by level?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Official Teacher Answer Key (Step 7.13)&lt;/strong&gt;&lt;/summary&gt;

#### Task 1 & Task 2.1 — Normalised Frequency Comparison (per 1 Million Words)

| Target Word | LLC: Beginner | LLC: Advanced | BE06 (L1 Written) |
| :--- | :---: | :---: | :---: |
| **`perfectly`** | `9.64` | `21.14` | **`47.95`** |
| **`utterly`** | `0` | `5.83` | **`28.77`** |

#### Task 1(b) — Semantic Prosody in L1 English (BE06)
- **`utterly`** strongly exhibits **negative semantic prosody** (e.g., *utterly lost*, *utterly miserable*, *utterly hostile*).
- **`perfectly`** strongly exhibits **positive semantic prosody** (e.g., *perfectly honest*, *perfectly calm*, *perfectly reasonable*).
- Both adverbs can also occur in **neutral contexts**, so semantic prosody is a strong probabilistic tendency rather than an absolute rule.

#### Task 2.2 — Proficiency Trend
- **Beginners:** Very infrequent adverb use overall (typical of early proficiency); `perfectly` (`9.64 pmw`) has entered their repertoire, whereas `utterly` (`0 pmw`) has not.
- **Advanced learners:** Use both adverbs, though still at substantially lower rates than L1 writers (`21.14` vs. `47.95`; `5.83` vs. `28.77`). Crucially, their **relative ratio** (`perfectly` much more frequent than `utterly`) mirrors the L1 pattern.

#### Task 2.3 — Qualitative Comparison of Advanced L2 `utterly` Concordances
- Although advanced learners underuse `utterly` quantitatively, **6 of the 8 instances** occur with unmistakably negative collocates (*disagree, dissatisfied, impoverished, incorrect, reject*). This indicates that advanced learners have acquired—consciously or unconsciously—the target **negative semantic prosody** of `utterly`.

#### Task 3 — Differentiated Pedagogical Interventions
- **Beginners:** Focus on expanding overall lexical range and introducing adverbs into their active repertoire.
- **Advanced learners:** Target less frequent, more specialized near-synonyms (like `utterly`) and explicitly teach **semantic prosody** and collocational restrictions so learners move beyond safe high-frequency intensifiers.

&lt;/details&gt;

*(Step 7.14 is a course troubleshooting forum for CQPweb/software technical issues.)*

## 6. Readings, Corpus for Schools & Discussion (Steps 7.15 – 7.17)

### 6.1 Core & Multilingual Readings (Step 7.15)
- **Spoken Learner Corpus & Epistemic Stance:** Gablasova, D., Brezina, V., McEnery, T., & Boyd, E. (2017). [Epistemic stance in spoken L2 English: The effect of task and speaker style](https://academic.oup.com/applij/article/38/5/613/2952204). *Applied Linguistics*, 38(5), 613–637.
- **Learner Corpora & SLA Overview:** McEnery, T., Brezina, V., Gablasova, D., & Banerjee, J. (2019). [Corpus Linguistics, Learner Corpora, and SLA: Employing Technology to Analyze Language Use](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/9043EF90E605FCE276CEF6C375A4C9C8/S0267190519000096a.pdf/corpus_linguistics_learner_corpora_and_sla_employing_technology_to_analyze_language_use.pdf). *Annual Review of Applied Linguistics*, 39, 74–92.
- **Foundational DDL Classic:** Johns, T. (1990). [From Printout to Handout: Grammar and Vocabulary Teaching in the Context of Data-driven Learning](https://www.lancaster.ac.uk/users/moocs/corpus/publications/tim-johns.pdf). *CALL Austria*, 10, 14–24.
- **Open-Access Classroom Reflection:** [Corpora and Language Teaching: Just a fling or wedding bells?](https://www.tesl-ej.org/ej32/a1.html) (*TESL-EJ*).
- **Spanish Reading:** Corpas, G. *Compilación de un corpus ad hoc para la enseñanza de la traducción inversa especializada* — [http://www.trans.uma.es/trans_05.html](http://www.trans.uma.es/trans_05.html).
- **Portuguese Readings:**
  - Antunes, S., Mendes, A., Gonçalves, A., Janssen, M., Alexandre, N., Avelar, A., Castelo, A., Duarte, I., Freitas, M. J., Pascoal, J., & Pinto, J. (2016). [Apresentação do corpus de português língua estrangeira / língua segunda – COPLE2](http://ojs.letras.up.pt/index.php/APL/article/download/1586/1409). *Revista da Associação Portuguesa de Linguística*, 1, 85–103.
  - Pinto, J. (2012). [Transferências lexicais na aquisição de português como língua terceira ou língua adicional. Um estudo com alunos universitários em Marrocos](http://www.clul.ulisboa.pt/files/jorge_pinto/Jorge_Pinto_Artigo_Diacritica_26-1.pdf). *Diacrítica*, 26(1), Série Ciências da Linguagem, 171–187.

### 6.2 Corpus for Schools (Step 7.16)
The **[Corpus for Schools](http://www.lancaster.ac.uk/corpusforschools)** project brings corpus linguistics, applied linguists, classroom teachers, and materials writers together to build corpus-based teaching materials and direct-access online platforms for **A-level English Language** and **EFL/ESL** classrooms.

### 6.3 Discussion Prompt: Your Dream Learner Corpus (Step 7.17)
1. **Design:** If you could build any learner corpus, what language(s), learner profiles, modes, metadata, and scale would it cover?
2. **Application:** What research questions or teaching/NLP applications would you use it for? *(NLP angle: consider longitudinal multimodal data with aligned audio, ASR transcripts, L1 metadata, and teacher-annotated pragmatic/discourse tags.)*

## 7. Researcher Interviews (Steps 7.18 – 7.21)

### 7.18 Costas Gabrielatos (Edge Hill University)
*Profile: [Costas Gabrielatos's research](https://ehu.ac.uk/gabrielatos) — Interviewed by Tony McEnery*

- **Pedagogical Grammar vs. Reference Grammar:** Gabrielatos (a former language teacher and teacher trainer who first discovered corpora at **TaLC 1997**) focuses on using corpora to design **pedagogical grammars**, syllabi, and coursebooks—selecting and sequencing what learners actually need. He cautions against L1-mediated grammars that draw false parallels across languages (e.g., mapping English tense-aspect onto Greek creates misleading "false friends").
- **Target Norms vs. World Englishes:** While acknowledging indigenized varieties ("appropriating" English in postcolonial contexts like Indian or Singaporean English), he argues that EFL learners (e.g., a 12-year-old in Greece studying English for work/study) should target a range of educated L1 varieties rather than a hybrid L1/L2 interlanguage.
- **Materials-Induced Errors & Contrastive Interlanguage Analysis (CIA):** Echoing Sylviane Granger's **CIA** framework, Gabrielatos highlights two sources of systematic learner deviation:
  1. **L1 interference:** e.g., French L1 speakers overusing *in fact* due to high-frequency French *en fait* (De Cock, Granger & McEnery), or Greek L1 learners overusing the English present progressive (*I am going to school* for habitual *I go*) because modern Greek has only one present tense.
  2. **Overdrilled/flawed teaching materials:** When textbooks over-emphasize `-ing` + auxiliary or present non-corpus-informed modality rules, **good learners faithfully replicate bad input**—and then get blamed for the textbook's mistakes.
- **The "Oranges and Grapefruits" Caveat:** Comparing a corpus of 16-year-old L2 novices directly against the BNC confounds **L1 vs. L2** with **novice teenager vs. professional adult writer**.
- **Morphological vs. Cognitive Complexity:** Corpus frequency alone cannot dictate syllabus order; what looks morphologically simple may be cognitively complex, requiring tight collaboration between corpus linguistics and SLA.

### 7.19 Chris Tribble (King's College London & Lancaster University)
*Profile: [Chris Tribble's research](https://kclpure.kcl.ac.uk/portal/christopher.tribble.html) — Interviewed by Vaclav Brezina*

- **"Corpus Methods" vs. "The Corpus":** Tribble challenges John Sinclair's early vision of "a corpus in every classroom." Dropping the BNC or Bank of English into a classroom often disappoints teachers: users either **drown in data** or find their specialized term missing. He also warns against generalizing spoken-corpus findings (e.g., ELF research by Jenkins & Seidlhofer) onto written academic English, which has distinct grammar and lexis.
- **Small, Locally Relevant Apprentice Corpora:** For EAP and advanced writing, Tribble advocates building small, targeted collections of graded student writing—like his own **King's Apprentice Writing Corpus** (200k–500k words)—and benchmarking them against external academic corpora (**BAWE**, **MICASE**) using Biber/Hyland **n-gram (lexical bundle)** analysis (e.g., published writing uses *in such a case*, whereas students rely on *for example let's*). Paired with **Systemic Functional Linguistics (SFL)** and **Vygotskian scaffolding**, corpus data powers the text-deconstruction phase.
- **Student-Built Micro-Corpora & TaLC Evolution:** Master's students can convert 20–30 PDF journal articles from their own discipline into plain text (work pioneered by Maggie Charles, John Swales, and David Lee) to guide their academic writing. Tracing the **TaLC** conference from its 1994 Lancaster launch to its 20th anniversary in 2014, Tribble notes a shift from expert-only theory to practical classroom adoption enabled by accessible tools: **AntConc** (Laurence Anthony), **WordSmith Tools** (Mike Scott), **MonoConc Pro** (Mike Barlow), **Compleat Lexical Tutor**, **WebCorp** (Aston University), **BYU Corpora** (Mark Davies), and the **Leeds BNC interface**.

### 7.20 Patrick Hanks (University of Wolverhampton & UWE)
*Profile: [Patrick Hanks's research](https://www.patrickwhanks.com/) — Interviewed by Tony McEnery (Note: Patrick Hanks passed away on 1 February 2024)*

- **From Pre-Corpus Lexicography to COBUILD:** Hanks edited the pre-corpus *Collins English Dictionary* (1979)—innovating by defining contemporary usage rather than etymology (traditional dictionaries still defined *camera* as a "small room" or papal treasury)—before becoming project manager on the landmark **COBUILD** dictionary under **John Sinclair** (using a 7.5M -> 18M-word corpus built by Antoinette Renouf). Working on COBUILD felt *"like opening a window every morning on fresh snow."*
- **Sinclair's Principle & Phraseological Definitions:** Guided by Sinclair's maxim—*"every distinction in meaning is associated with a distinction in form"*—COBUILD abandoned traditional Leibnizian "necessary and sufficient conditions" in favor of full-sentence **phraseological definitions** (defining *blow* inside *when you blow your nose...*).
- **Data Quality Warning:** While web crawlers make massive corpora trivial to build, Hanks warns that corpora stuffed with **computer-generated marketing text** degrade linguistic evidence—*more data is not automatically better data*.
- **Theory of Norms and Exploitations (TNE) & PDEV:** At Wolverhampton, Hanks developed the **Pattern Dictionary of English Verbs (PDEV)** (1,000 verbs analyzed out of ~6,000), backed by a semantic-type **ontology** (clustering words like *shoes, sandals, boots, slippers* under `Footwear` that share argument slots). Core insight: **isolated words are multiply ambiguous, whereas patterns are uniquely meaningful.** TNE distinguishes three phenomena:
  1. **Norms:** Conventional, prototypical usage patterns.
  2. **Exploitations:** Deliberate, rule-governed creative violations for rhetorical or figurative effect (e.g., *maiden aunt* -> comical *maiden uncle*; transitive *ambush [object]* -> BNC's intransitive *driving about the desert ambushing merrily*).
  3. **Errors:** Unintended mistakes.
- **Psycholinguistics & Pedagogy:** Hanks notes strong resonance with Michael Hoey's **Lexical Priming** (while remaining agnostic about mental processes) and sees pattern-based **lexical syllabi** as powerful tools against L1 transfer (e.g., reinforcing *furniture* as a mass noun rather than *furnitures*).

### 7.21 Elaine Boyd (Trinity College London)
*Links: [Trinity College London](http://www.trinitycollege.com/) | [Spoken Learner Corpus Project Website](https://cass.lancs.ac.uk/cass-projects/the-spoken-learner-corpus-slc-project/) — Interviewed by Vaclav Brezina*

- **Performance-Driven Exam Heritage:** Trinity College London began with music and drama exams before adding English in the 1920s. That heritage shaped **GESE** around *what candidates can actually perform* rather than static knowledge: candidates choose their own discussion topic and engage in authentic two-way dialogue requiring **active listening**.
- **Micro-Grades & Progression:** Because Trinity routinely records all spoken exams, partnering with Lancaster (initiated via Dr Dianne Wall) unlocked thousands of authentic interactions. GESE's **12 micro-grades** subdivide each CEFR band into 2–3 steps, enabling fine-grained tracking of learner progression.
- **Dual Impact (Testing + Research):** Recording both candidate *and* examiner supports **examiner training**, test refinement, regional teacher development, and open SLA research—while helping testing boards navigate the classic tension between **validity** (real-world transferable tasks) and **reliability** (standardisation).

> **NLP & Computational Linguistics Bridge:**  
> These four interviews anticipate major contemporary NLP debates. Hanks's warning about web-crawled **computer-generated marketing text** directly foreshadows modern concerns over **synthetic/AI-generated data contamination** and model collapse in LLM pretraining corpora. His **PDEV semantic-type ontology** parallels computational lexical resources like **FrameNet**, **PropBank**, and **VerbNet**, while TNE's *Norm vs. Exploitation* boundary maps onto **metaphor/figurative-language detection** and **out-of-distribution (OOD) pragmatic reasoning**. Finally, Gabrielatos's *"oranges and grapefruits"* caveat is a textbook reminder of **confounded evaluation baselines** in NLP—benchmarking L2 learners or domain-specific models against unstratified general corpora conflates proficiency, age, genre, and register.

## 8. Optional Advanced Materials (Steps 7.22 – 7.23)

### 8.1 Optional Research Talks (Step 7.22)
- **Vaclav Brezina:** [The New General Service List](https://www.youtube.com/watch?v=UDSqTsEPziU) (YouTube) — corpus-based core vocabulary lists for language learning.
- **Detmar Meurers:** [Computational Linguistics, Language Learning & Data-Driven Research](https://www.lancaster.ac.uk/users/moocs/corpus/people/meurers-wk7/index.htm) — directly bridges corpus linguistics, **language modelling**, **machine learning**, and **intelligent computer-assisted language learning (ICALL)**.

### 8.2 Further Reading for Advanced Learners (Step 7.23)
- O'Keeffe, A., & Walsh, S. (2012). [Applying corpus linguistics and conversation analysis in the investigation of small group teaching in higher education](https://www.lancaster.ac.uk/users/moocs/corpus/publications/okeeffe.pdf). *Corpus Linguistics and Linguistic Theory*, 8(1), 183–208. Published by [De Gruyter](http://www.degruyter.com/) — DOI: [10.1515/cllt-2012-0007](http://www.degruyter.com/view/j/cllt.2012.8.issue-1/cllt-2012-0007/cllt-2012-0007.xml).
