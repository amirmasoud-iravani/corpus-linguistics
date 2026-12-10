# Week 5: Sociolinguistics, Language Variation & Online Corpus Tools

> **Course:** *Corpus Linguistics and New Technologies: Data, Language, Society* (Lancaster University / ESRC Centre for Corpus Approaches to Social Science — [CASS](http://cass.lancs.ac.uk/))  
> **Audience:** Beginner-to-intermediate Master's students in NLP & Computational Linguistics  
> **Coverage:** Steps 5.1 – 5.26 (Lectures, Quizzes, BNClab & CQPweb Tutorials, Dialect Worksheet & Answer Key, Readings, Researcher Interviews, and Optional Resources)

---

## Learning Objectives

By the end of Week 5, you will be able to:

1. Distinguish **Labovian variationist** variables from **Biber's functional/ambient** register variables and explain how corpus linguistics and sociolinguistics reinforce each other.
2. Interpret sociolinguistic corpus findings critically—especially recognizing how **internal linguistic confounders** (e.g., animacy or phonological context) can distort raw demographic comparisons (**Simpson's paradox**).
3. Analyze spoken British English across time (1994 vs. 2014) and speaker demographics (gender, age, social class, region) using **[BNClab](http://corpora.lancs.ac.uk/bnclab)** and **multi-way ANOVA** summaries.
4. Explain key sociolinguistic concepts—**(non-)standard varieties**, **prestige and stigma**, **descriptivism vs. prescriptivism**, and **linguicism**—using empirical spoken corpus evidence.
5. Run standard queries, inspect KWIC/metadata concordances, randomize samples, and construct **Boolean subcorpus restrictions** in **[CQPweb](https://cqpweb.lancs.ac.uk/)**.
6. Connect sociolinguistic corpus research to real-world NLP and computational linguistics challenges: demographic robustness in ASR/LLMs, confounder-aware evaluation, forensic authorship attribution, and pragmatic hate-speech detection.

---

## 1. Introduction & Warm-Up (Steps 5.1 – 5.2)

Week 5 shifts the focus from building corpora (Week 4) to **sociolinguistic analysis**—investigating how language varies systematically across social groups, regions, contexts, and time. This is the core research agenda of Lancaster University's [CASS](http://cass.lancs.ac.uk/).

Practically, Week 5 also transitions from desktop tools (`#LancsBox`) to **web-based corpus environments** that run queries server-side over large, indexed corpora:
- **[BNClab](http://corpora.lancs.ac.uk/bnclab):** A visual sociolinguistic exploration interface for the Spoken BNC1994 and Spoken BNC2014.
- **[CQPweb](https://cqpweb.lancs.ac.uk/):** A scalable web GUI over Corpus Workbench (CWB) / Corpus Query Processor (CQP), used throughout the remainder of the course.

**Warm-Up Reflection (Step 5.2):**  
When you hear someone speak, which linguistic features do you immediately notice (accent/phonology, lexical choices, grammatical patterns, discourse markers)? How easy or difficult is it to identify a specific regional or social variety—and what cues are you actually relying on?

---

## 2. Lecture: Corpus Linguistics & Sociolinguistics (Steps 5.3 – 5.6)

*Instructor: Vaclav Brezina*

### 2.1 Part 1: Two Approaches to Language Variation (Step 5.3)

Dictionaries and traditional grammar books present a **static, prescriptive** snapshot of language. Real-world speech, however, exhibits pervasive **language variation** across speakers (gender, age, region, socioeconomic class) and communicative contexts. Crucially, this is **not free variation**—it is systematically structured by social and linguistic constraints.

Comparing the **Spoken BNC1994** and **Spoken BNC2014** (recorded 20 years apart) enables both synchronic sociolinguistic profiling and diachronic real-time change analysis. Two major analytical traditions guide this work:

| Dimension | Labovian Variationist Approach | Biber's Functional / Register Approach |
| :--- | :--- | :--- |
| **Core Unit** | **Sociolinguistic variable**: *"different ways of saying the same thing"* (meaning-preserving competing variants). | **Ambient variables**: speaker/writer choices drawn from a large inventory of lexico-grammatical features. |
| **Competition** | Direct alternation between variants in a defined envelope of variation. | No direct meaning-preserving competition; features can appear frequently, rarely, or not at all depending on register. |
| **Conditioning Factors** | Both **external (social)** constraints (age, gender, class, region) and **internal (linguistic)** constraints (syntax, semantics, phonology). | Functional communicative demands across registers (e.g., spoken vs. written, informal dialogic vs. formal academic). |
| **Lecture Example** | Negative concord: *"I don't think we should go out **any** more"* vs. *"I don't think we should go out **no** more"*. | Spoken hedges & discourse markers in a BNC utterance: *"well, you know, you see, I don't know, I suppose"* signaling informal dialogic speech. |

> **NLP Bridge — Envelope of Variation vs. Feature Vectors:**  
> Biber's ambient-variable paradigm maps directly onto bag-of-features / stylistic text classification (counting normalized frequencies of POS tags, hedges, or lexical categories across documents). Labov's variationist paradigm maps onto **structured choice modeling** (binary or multinomial logistic regression over exact alternation contexts), which prevents topic or register drift from masquerading as a stylistic shift.

---

### 2.2 Part 2: Case Study 1 — Gender and Personal Pronouns (Step 5.4)

Examining an informal BNC dialogue reveals that **Speaker 1 (female)** uses a notably dense concentration of personal pronouns. Scaling this observation up across hundreds of speakers in Spoken BNC1994 and Spoken BNC2014 (comparing group means with **95% confidence intervals**) yields two core findings:

1. **Consistent Gender Effect:** Female speakers use personal pronouns **significantly more frequently** than male speakers in **both** Spoken BNC1994 and Spoken BNC2014 (non-overlapping 95% CIs within each time period).
2. **Diachronic Drop Across Both Genders:** Overall personal pronoun frequency **decreased** from 1994 to 2014 for both male and female speakers. As a result, male speakers in 1994 and female speakers in 2014 show broadly similar raw frequencies—demonstrating that a single aggregate number cannot be interpreted without considering historical baseline shift and conversational context.

---

### 2.3 Part 3: Case Study 2 — Possessives (`'s` vs. `of`) in Spoken English (Step 5.5)

*Study by Vaclav Brezina, Miriam Meyerhoff, Susan Reichelt, and Dana Gablasova.*

This Labovian variationist case study investigates the choice between two competing English genitive constructions:
- **`'s`-genitive** (possessor + possessum): *the farmer's field*
- **`of`-genitive** (possessum + possessor): *the field of the farmer*

**Dataset & Annotation:**  
Over **5,000** interchangeable genitive instances were extracted from Spoken BNC1994 and Spoken BNC2014—specifically **2,219 `of`-genitives** and **2,792 `'s`-genitives**—and coded manually and semi-automatically for both internal linguistic and external social predictors (requiring weeks of annotation work).

**The Confounder Trap (Why Raw Stratified Plots Mislead):**  
If you simply plot the proportion of `'s`-genitives across speaker age bands (`0–14` up to `75–95`), BNC2014 appears consistently lower than BNC1994 across nearly every age group—tempting an analyst to conclude that `'s`-genitive usage declined over 20 years.

However, checking the internal linguistic composition of the samples exposes a major **confounder**:
- **59%** of the BNC1994 sample involved a **human animate possessor**.
- Only **41%** of the BNC2014 sample involved a **human animate possessor**.

Because human animate possessors strongly trigger the `'s`-genitive, the apparent diachronic drop in raw frequencies was an artifact of topic/sample composition rather than a decline in `'s`-genitive preference.

**Multivariate Statistical Model Findings (Controlling All Constraints Simultaneously):**

| Factor Type | Predictor | Effect on `'s`-genitive vs. `of`-genitive |
| :--- | :--- | :--- |
| **Internal (Semantic)** | **Animacy & Semantic Relation** | `'s`-genitive strongly favours **animate/human possessors** (ownership, kinship: *Peter's friend*); `of`-genitive strongly favours **inanimate + inanimate** pairs (*the roof of a house*). |
| **Internal (Phonological)** | **Final Sibilant** (`/s/, /z/, /ʃ/, /dʒ/`) | Possessors ending in a sibilant **disfavour** `'s`-genitive due to articulatory difficulty (*the death of Socrates* preferred over *Socrates' death*). |
| **External (Social)** | **Speaker Gender** | Statistically significant in **BNC1994** (female speakers preferred `'s` over `of`), but **disappears in BNC2014**. |
| **External (Social)** | **Age & Other Social Variables** | **No significant effect** once internal linguistic constraints are controlled (older speakers do *not* use `'s`-genitives significantly more than younger speakers). |
| **Diachronic Trend** | **1994 $\rightarrow$ 2014 Shift** | **Blurred distinction** in 2014: the same internal constraints still operate, but less dramatically than 20 years earlier, as the `'s`-genitive expands into territory formerly dominated by the `of`-genitive. |

> **NLP Bridge — Confounders, Spurious Correlations & Multivariate Evaluation:**  
> This case study is a textbook demonstration of **Simpson's paradox** in language data. In NLP, naive demographic subgroup evaluations (e.g., measuring LLM or ASR error rates by speaker age or gender without controlling for utterance length, lexical rarity, or syntactic complexity) frequently mistake **distributional confounders** for demographic effects. Controlling internal linguistic features via mixed-effects or multivariate models is essential for valid error analysis.

---

### 2.4 Part 4: Conclusion — Methodological Synergy (Step 5.6)

Combining corpus linguistics and variationist sociolinguistics creates a strong methodological synergy:
- **Corpus linguistics contributes:** Large, representative, machine-readable datasets and automated retrieval/processing pipelines.
- **Variationist sociolinguistics contributes:** Rigorous attention to both social and internal linguistic context, envelope-of-variation design, and **multivariate statistical modelling** (e.g., logistic regression, multi-way ANOVA).

---

## 3. Knowledge Check: Sociolinguistics Lecture Quiz (Step 5.7)

Test your understanding of Steps 5.3–5.6 before checking the answers.

1. **Which of these is true for Biber's approach to variation?**
   - A) Biber focuses exclusively on meaning-preserving binary alternations.
   - B) Biber focuses on speakers'/writers' choices from a large inventory of lexico-grammatical features.
   - C) Biber rejects the use of quantitative corpus frequencies.
   - D) Biber studies only spoken regional dialects.

2. **What are the main findings of Case Study 1 from the lecture?**
   - A) Male speakers use personal pronouns significantly more frequently than female speakers in both corpora.
   - B) There is no statistically significant gender difference in personal pronoun usage.
   - C) Female speakers use personal pronouns significantly more frequently than male speakers in both the BNC 1994 and the BNC 2014.
   - D) Personal pronoun usage increased sharply between 1994 and 2014.

3. **Which of these variables affects the use of `'s`-genitive and `of`-genitive constructions in the BNC 1994, the effect of which, however, disappears in the BNC 2014?**
   - A) Speaker age
   - B) Final sibilant phonology
   - C) Gender
   - D) Possessor animacy

4. **Which of these is NOT one of the findings of Case Study 2 from the lecture?**
   - A) Animate/human possessors strongly favour the `'s`-genitive.
   - B) Final sibilants disfavour the `'s`-genitive.
   - C) Older speakers tend to use `'s`-genitive constructions more frequently than younger speakers.
   - D) The distinction between `'s`-genitive and `of`-genitive constraints became slightly blurred in BNC 2014.

5. **How can corpus linguistics contribute to research on sociolinguistic variation?**
   - A) By replacing qualitative interpretation entirely with raw frequency counts.
   - B) Corpus linguistics provides large, representative data sets and automatic procedures which sociolinguists can use for multivariate approaches to data analysis.
   - C) By eliminating the need to record speaker metadata.
   - D) By focusing only on standardized written newspapers.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Step 5.7 Quiz Answer Key&lt;/strong&gt;&lt;/summary&gt;

1. **B** — Biber focuses on speakers'/writers' choices from a large inventory of lexico-grammatical features (ambient variables across registers).
2. **C** — Female speakers use personal pronouns significantly more frequently than male speakers in both the BNC 1994 and the BNC 2014 (alongside an overall frequency drop from 1994 to 2014).
3. **C** — **Gender** had a significant effect in BNC 1994 (female speakers preferred `'s`), which disappeared in BNC 2014.
4. **C** — **Older speakers tend to use `'s`-genitive constructions more frequently than younger speakers** is *not* a finding; once internal constraints (like possessor animacy) were controlled, age had no significant effect.
5. **B** — Corpus linguistics provides large, representative data sets and automatic procedures which sociolinguists can use for multivariate approaches to data analysis.

&lt;/details&gt;

---

## 4. Spoken BNC2014 & BNClab Tutorial (Steps 5.8 – 5.9)

### 4.1 Spoken BNC2014 (Step 5.8)

The **Spoken BNC2014** was compiled by [CASS](http://cass.lancs.ac.uk/) (Lancaster University) and **Cambridge University Press** to capture real-life, informal contemporary British English conversations. It enables researchers to track word, phrase, and grammatical frequencies alongside rich speaker metadata (gender, age, social class, education, and region).
- Project overview: [BNC2014 Homepage](http://cass.lancs.ac.uk/bnc2014/) | [Spoken BNC2014 Information](http://cass.lancs.ac.uk/?page_id=1386)
- Free academic/learner access registration: [Spoken BNC2014 Sign-Up](http://corpora.lancs.ac.uk/bnc2014/signup.php)

### 4.2 BNClab Interface Walkthrough (Step 5.9)

**[BNClab](http://corpora.lancs.ac.uk/bnclab)** was developed under the ESRC-funded project *'The British National Corpus (BNC) as a sociolinguistic dataset'* (Grant `EP/P001559/1`; team: Vaclav Brezina, Dana Gablasova, Tony McEnery, Miriam Meyerhoff, and Susan Reichelt). It provides instant side-by-side comparison of Spoken BNC1994 and Spoken BNC2014.

**Live Search Bar Capabilities** *(updates live as you type—no need to press Enter)*:
- **Single words:** e.g., `ain't`
- **Multi-word phrases:** exact sequences
- **Part-of-speech (POS) patterns:** e.g., `noun + verb` ($\approx 120,000$ hits such as *Steven started*, *market is*)
- **Semantic categories:** e.g., colour words (*white, black, red, green*)
- **Combined parenthetical queries:** mixing semantic/POS categories with lexical items (e.g., colour word + *is* $\rightarrow$ *yellow is*, *vivid is*, *green is*)

**The Eight BNClab Tabs:**

| Tab | What It Shows & How to Use It | Example Observation (`ain't`) |
| :--- | :--- | :--- |
| **Resources** | Downloadable PDF teaching/learning handouts (A-level English & EFL/ESL). | Ready-made classroom worksheets. |
| **Concordance** | Colour-coded speaker turns, adjustable context-window slider, filter toggles (gender, age, class, region, corpus), and speaker pseudonyms. | Inspect qualitative context and discourse function of each hit. |
| **Gender** | Comparative bar chart: Spoken BNC1994 (blue) vs. Spoken BNC2014 (orange). | Visualizes male vs. female rates across both decades. |
| **Age** | Scatter plot of individual speakers (with pseudonyms) + fitted regression trend line. | Identifies age-grading or apparent-time change. |
| **Social Class** | Breakdown across working class, middle class, students, retired, and unknown. | Working-class speakers use `ain't` markedly more frequently in both 1994 and 2014. |
| **Region** | Side-by-side 1994 and 2014 UK choropleth maps. | In 1994, `ain't` is heavily concentrated in the **South** of England. |
| **Speakers** | Exportable table of $>500$ speakers with both absolute and relative frequencies. | Supports external statistical modelling in R or Python. |
| **Summary** | Automatically runs a **multi-way ANOVA** testing main effects and interaction terms across all social variables. | For `ain't`, significant main effects of **time** and **social class**, plus a significant **gender $\times$ age $\times$ class $\times$ region** interaction. |

---

## 5. Practical Activity: *What Does a Dialect Look Like?* (Steps 5.10 – 5.11)

This guided BNClab worksheet introduces four foundational sociolinguistic concepts:
- **(Non-)standard varieties:** Standard varieties are codified in dictionaries and grammar references; non-standard varieties follow systematic, rule-governed patterns that are not officially codified.
- **Prestige and stigma:** Social value attached to varieties (not intrinsic linguistic quality).
- **Descriptivism vs. prescriptivism:** Describing how language is actually used vs. prescribing how it "ought" to be used.
- **Linguicism** (Trudgill 2016: 124–125): Discrimination against people based on the dialect or language variety they speak.

### Worksheet Tasks (Step 5.10)

1. **Task 1 (`mate`):** Search `mate` in BNClab. How frequent is it, who uses it, where in the UK is it most common, and how does its regional distribution compare with alternatives like `bro` and `dude`?
2. **Task 2 (`aye` concordances):** Inspect concordances of `aye` and identify co-occurring non-standard/regional lexical, grammatical, and discourse features.
3. **Task 3 (Standard vs. Non-standard):** Distinguish standard from non-standard forms and consider whether "standard" is uniform across the UK.
4. **Task 4 (Prestige & Stigma):** Reflect on why certain varieties acquire prestige while others face stigma, referencing historical and experimental sociolinguistic evidence.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Step 5.11 Dialect Worksheet Answer Key &amp; Research Bite&lt;/strong&gt;&lt;/summary&gt;

- **Task 1 (`mate`):**
  - Returns **1,079 results** in the spoken corpus.
  - Functions as an informal vocative primarily among friendship groups and **younger speakers**.
  - Highest regional frequency is in the **Midlands**; by contrast, alternatives **`bro`** and **`dude`** show a distinct regional profile, clustering mainly in the **South**.
- **Task 2 (11 Co-occurring Dialect Features in `aye` Concordances):**
  1. `mam` (*mum*)
  2. `good'un` (*good one*)
  3. `int it` (*isn't it* / analogous to *innit*)
  4. `owt` (*something*)
  5. `nowt` (*nothing*)
  6. `me and Jimmy was` (non-standard subject–verb agreement for *were*)
  7. `we says` (*we say*)
  8. `I says` (*I say*)
  9. `him dad` (non-standard possessive for *his dad*)
  10. `Och` (discourse marker similar to *well*)
  11. Clause-final `like`
- **Task 3 (Standard vs. Non-standard):**
  - "Standard" is socially perceived as "proper" and codified in dictionaries/grammars, whereas non-standard varieties follow systematic internal rules not codified in official standards.
  - Crucially, **regional standards exist**: in **Standard Scottish English**, items such as `och` and `bairn` are accepted and non-stigmatized.
- **Task 4 (Prestige, Stigma & Research Bite):**
  - Standardisation is a **social process**, not a measure of linguistic superiority—varieties associated with politically powerful, high-status, educated groups become codified as standard (Mesthrie, Swann, Deumert & Leap 2000: 20 / 2009). In the UK, the southern seat of government elevated **Received Pronunciation (RP)** to prestige status.
  - **Howard Giles (1970s) Matched-Guise Experiment:** Listeners heard the same lecture delivered in an RP accent vs. a Birmingham accent; listeners rated the RP speaker as significantly more intelligent despite identical content.
  - **BBC Voices / Coupland & Bishop (2007):** Confirmed an enduring prestige hierarchy across UK accents (shifting only gradually among younger speakers), while also revealing a split dimension: RP scored **behind** Scottish and Irish English on **social attractiveness**.

&lt;/details&gt;

> **NLP Bridge — Dialectal Robustness & Linguicism in Speech/Language Models:**  
> Non-standard morphosyntax (`we says`, `me and Jimmy was`, `int it`) and regional lexis (`owt`, `nowt`, `bairn`) routinely degrade ASR word error rates (WER), POS taggers, and dependency parsers trained predominantly on Standard Edited English. Worse, toxicity and professionalism classifiers can encode **algorithmic linguicism**—penalizing non-standard dialect speakers solely for dialectal markers.

---

## 6. CQPweb Tutorials & Practical Activity (Steps 5.12 – 5.17)

*Instructor: Andrew Hardie*

### 6.1 Introduction to CQPweb (Steps 5.12 – 5.13)

**[CQPweb](https://cqpweb.lancs.ac.uk/)** ([create an account here](https://cqpweb.lancs.ac.uk/usr/index.php?thisQ=create&uT=y)) is a web-based graphical interface built on top of **Corpus Workbench (CWB)** and its **Corpus Query Processor (CQP)** search engine.

- **Architecture:** All indexing and querying execute **server-side**; users need only a web browser (no local corpus downloads or high-RAM hardware required).
- **Access & Licensing:** Corpora are permission-controlled per user account (e.g., restricted corpora like the Longman Spoken American Corpus require separate licensing, whereas AmE06 and BE06 are widely accessible). *(Note: The login UI has been updated since the v3.0.5 video, though core query workflows remain identical.)*
- **UI Orientation:** Each corpus can have its own colour theme; the software version (e.g., v3.0.5 / v3.0.15) appears in the footer.
- **Initial Query Examples:** `somewhere` in **AmE06** (73 hits in $\approx 1\text{M}$ words); `however` in **BE06** (617 hits).

---

### 6.2 Standard Queries in CQPweb (Step 5.14)

Demonstrated on **BE06** (v3.0.15), the Standard Query screen provides three query modes and several workflow controls:

| Query Mode | Behaviour | Example (`however` in BE06) |
| :--- | :--- | :--- |
| **Simple query (ignore case)** *(default)* | Case-insensitive literal/wildcard search. | Matches `however`, `However`, and `HOWEVER`. |
| **Simple query (case-sensitive)** | Preserves exact capitalization. | `However` isolates sentence-initial uses; `HOWEVER` returns just **1 hit**. |
| **CQP syntax** | Full positional-attribute and regex CQP query language. | Complex POS, lemma, and structural XML queries. |

**Key Interface Controls:**
- **Hits per page:** Default `50` (adjustable, e.g., `250` for high-frequency function words like `the`, which returns $\approx 58,000$ hits, or $\approx 6\%$ of a 1-million-word corpus).
- **Count hits:** Returns raw and normalized frequencies *without* rendering concordance lines—fast for quantitative checks.
- **Restriction dropdown:** Quickly scopes a query to broad genres (in BE06: *fiction*, *general non-fiction*, *learned/academic* [$\approx 180\text{k}$ words], and *press/news*) or re-applies `Last restrictions`.
- **Reset query** & **Documentation links:** Direct access to corpus documentation (e.g., Paul Baker's BE06 guide) and the *Simple query language* PDF reference.

---

### 6.3 The Concordance Screen (Step 5.15)

Demonstrated with the lemma query `break` in **AmE06** (**232 matches** across **162 of 500 texts**, total corpus size **1,175,000 words**).

- **Normalized Frequency (Per Million Words, pmw):** Automatically displayed in the concordance header:
  $$\text{Frequency}_{\text{pmw}} = \frac{\text{Raw Hits}}{\text{Corpus (or Subcorpus) Size in Words}} \times 10^6$$
- **View Modes:** Toggle between **KWIC view** (Key Word in Context, node centred) and **Line view** (continuous paragraph extract).
- **Text Metadata & Annotation Inspection:**
  - Hovering over a **Text ID** shows a tooltip (word count, broad genre, sample type, text category); clicking opens the full **Text Metadata** page (article title, date, author).
  - Hovering over the **node word** displays its primary annotation (e.g., POS tag separated by `_`); clicking opens the expanded **Context screen**.
- **Randomization (`Show in random order`):** Essential when manually coding a subsample of hits. Without randomization, corpora ordered by genre (e.g., Section A = Press/News first) introduce severe **corpus-order bias** into any top-$N$ sample.
- **Provenance & Caching:** The header logs every applied transformation (e.g., `ordered randomly`) alongside execution time and cache status (e.g., `0.169 seconds`, `retrieved from cache`), supporting reproducible reporting.
- **Navigation & Analysis:** Jump to `first`/`prev`/`next`/`final` or a specific page number; use the **Analysis dropdown** for downstream collocations, frequency breakdowns, and distribution tables.

---

### 6.4 The Restricted Query Option (Step 5.16)

Demonstrated on the **Brown family** corpus, which encodes **5 independent metadata classification schemes**:
1. **Genre** (4 categories)
2. **Corpus** (6 corpora)
3. **Text category** (15 categories)
4. **Time period** (4 periods)
5. **Regional variety** (2 varieties: British vs. American English)

**Boolean Combination Logic:**
- Within a single column (classification scheme), selected checkboxes combine with **OR** (an unchecked column means *any value*).
- Across different columns, selections combine with **AND**.

**Worked Examples:**
- Restricting to **Fiction** selects **756 texts** (of which **746** contain `go`).
- Adding **British English** narrows the intersection to **504 texts**.
- Selecting an empty intersection (e.g., **1931** AND **American English**) cleanly returns *"no texts match those restrictions"*.
- **Critical Statistical Detail:** CQPweb automatically recalculates the **normalized per-million-word frequency** using the exact word count of the **restricted subcorpus**, not the full corpus.

> **NLP Bridge — CWB/CQP Inverted Indexing:**  
> Under the hood, CWB stores each token layer (word, lemma, POS) as compressed integer-encoded positional arrays with inverted indices and XML structural region offsets. This architecture enables sub-second regex and metadata-filtered queries across hundreds of millions of tokens—a classic information-retrieval design that still outperforms naive full-text scans in Python/pandas.

---

### 6.5 Practical Activity: Colour Terms & Gender in Spoken BNC2014 (Step 5.17)

**Research Question:** Do male speakers really use a narrower range of colour terms than female speakers?

**Workflow in CQPweb (Spoken BNC2014):**
1. Open **Restricted Query** and set the speaker metadata filter to `Gender: Male`, then repeat for `Gender: Female`.
2. Query basic colour terms (starting with `red`) and compare **relative frequencies (pmw)** rather than raw counts, since total word counts differ between male and female subcorpora.
3. Expand your query list to secondary and nuanced colour terms (e.g., *crimson, scarlet, burgundy, turquoise, mauve, beige, teal*) to compare **lexical range** (type diversity) as well as token frequency.
4. Inspect **collocates** and concordance lines to see *how* colour terms are used (e.g., literal descriptions of clothing/objects vs. idiomatic or metaphorical uses like *red tape*, *red card*, *green light*).

---

## 7. Readings & Discussion (Steps 5.19 – 5.20)

### 7.1 Core Readings (Step 5.19)

- **Spoken BNC2014 Design:** Love, R., Dembry, C., Hardie, A., Brezina, V., & McEnery, T. (2017). [*The Spoken BNC2014: designing and building a spoken corpus of everyday conversations*](http://www.jbe-platform.com/content/journals/10.1075/ijcl.22.3.02lov). *International Journal of Corpus Linguistics*, 22(3).
- **Companion Volume:** Brezina, V., Love, R., & Aijmer, K. [*Corpus Approaches to Contemporary British Speech*](https://www.amazon.co.uk/Corpus-Approaches-Contemporary-British-Speech/dp/113828727X/ref=sr_1_1?s=books&ie=UTF8&qid=1534683845&sr=1-1&keywords=brezina+love).
- **Corpus-Assisted Discourse & Identity:** Baker, P. (2005). [*Public Discourses of Gay Men*](http://www.amazon.co.uk/Public-Discourses-Routledge-Advances-Linguistics/dp/0415850223/ref=sr_1_1?s=books&ie=UTF8&qid=1389181380&sr=1-1&tag=futur05-21) ([Chapter 3 PDF/Excerpt](https://www.lancaster.ac.uk/users/moocs/corpus/publications/chpt3-public-discourses)), Routledge.
- **Applied Briefings:** [CASS Briefings](http://cass.lancs.ac.uk/?page_id=956) (`@CorpusSocialSci`)—concise summaries of corpus research for policymakers and practitioners.
- **Spanish-Language Reading (CDA + CL Synergy):** Baker, P., Gabrielatos, C., KhosraviNik, M., Krzyżanowski, M., McEnery, T., & Wodak, R. [*¿Una sinergia metodológica útil? Combinar análisis crítico del discurso y lingüística de corpus para examinar los discursos de los refugiados y solicitantes de asilo en la prensa británica*](http://www.dissoc.org/ediciones/v05n02/DS5(2)Baker%20et%20al.pdf).

### 7.2 Discussion Prompt (Step 5.20)

Compare the standard form *"this **isn't** so bad"* with the non-standard form *"this **ain't** so bad"*. What social implications (prestige, stigma, solidarity, covert prestige, or linguicism) attach to each variant, and how can corpus evidence from BNClab or CQPweb ground your argument?

---

## 8. In Conversation: Researcher Interviews (Steps 5.21 – 5.24)

### 8.1 Miriam Meyerhoff — Variationist Sociolinguistics & Mixed Methods (Step 5.21)
*Profile: [Professor Miriam Meyerhoff](https://www.asc.ox.ac.uk/person/professor-miriam-meyerhoff) (Victoria University of Wellington / University of Oxford)*

- **Theoretical Roots:** Variationist sociolinguistics bridges **historical linguistics** (the *actuation* and *diffusion* problems of language change) and **anthropological linguistics** (speaker agency, emotion, aesthetics, and stance). Meyerhoff critiques an overly rigid boundary between "internal" and "external" constraints.
- **Mixed-Methods Loop:** Advocates iterating between quantitative pattern discovery and qualitative ethnographic insight (citing Labov's classic Martha's Vineyard study).
- **Fieldwork & Cross-Linguistic Scope:** Recorded dinner-table conversations for **ICE-NZ**; spent over 20 years in **Vanuatu** researching **Bislama** (comparing township vs. village creole variation) and language documentation; also studied how **Polish teenagers in the UK** acquire local L2 sociolinguistic variation.
- **Corpus Resampling Trade-off:** Large shared corpora like the Spoken BNC2014 maximize statistical power and open shareability, whereas smaller ethnographic datasets capture richer local social-network metadata.

---

### 8.2 Jonathan Culpeper — Historical Pragmatics, Impoliteness & Hate Speech (Step 5.22)
*Profile: [Jonathan Culpeper](http://www.ling.lancs.ac.uk/profiles/jonathan-culpeper) (Lancaster University)*

- **Historical Spoken Proxies:** Because no audio recordings exist from 400 years ago, historical pragmaticians study **speech-like genres**: witness depositions/court records, drama scripts, and didactic or political dialogue handbooks.
- **Pragmatic Noise Across Time:** Early Modern English used pragmatic noises like `oh, ah, ha, um`—notably *without* `er/erm`, because Early Modern English accents were predominantly **rhotic** (so a written `r` would have been pronounced). Historical interjections also shifted lexically (e.g., anger `fie`, disgust `hem` vs. modern `yuck`/`eww`).
- **Impoliteness in the 2-Billion-Word Oxford English Corpus:**
  - Structural constraints on insults: modifier slots such as `you [X] [Y] bastard` typically max out around two pre-modifiers.
  - Context sensitivity: expressions like `shut up` are frequently non-impolite (banter/solidarity) unless exacerbated by contextual cues.
  - **Metalanguage Gap:** In the corpus, the academic term `impoliteness` appears only $\approx 30$ times, whereas everyday `rude` appears $\approx 10,000$ times—a reminder to align search terms with lay metalanguage.
- **Triangulation & Applied Impact:** Combines corpus analysis with rating experiments, interviews, and native-speaker intuition. Collaborated with criminologist **Paul Iganski** and UK police forces to evaluate victim emotional-harm questionnaires in hate-speech cases.

> **NLP Bridge — Pragmatic Toxicity & Keyword Traps:**  
> Culpeper's finding that `shut up` is often non-impolite—and that lay metalanguage (`rude`) dwarfs academic terminology (`impoliteness`)—explains why surface lexicon-based toxicity filters suffer high false-positive rates on banter and reclaimable speech. Context-aware pragmatic modelling and multi-method evaluation (triangulation) are indispensable for hate-speech detection.

---

### 8.3 Claire Hardaker — Forensic Corpus Pragmatics & Online Abuse (Step 5.23)
*Lancaster University*

- **Forensic Corpus Pragmatics:** Analyzes aggression, deception, manipulation, and threats in legal and digital contexts.
- **Evidentiary Role:** Linguistic evidence is weighed alongside non-linguistic evidence and is frequently stronger for the **defence** (casting reasonable doubt) than for the **prosecution** (proving authorship or intent beyond reasonable doubt).
- **Landmark Cases:**
  - **Unabomber (Ted Kaczynski):** Authorship attribution aided by distinctive phraseological patterns in the manifesto.
  - **Paul Chambers ("Twitter Joke Trial"):** Tweeted about *"blowing the airport sky high"* out of frustration over snow closures; conviction was ultimately overturned on appeal (High Court / Supreme Court) once pragmatic/jocular context was considered.
- **Twitter Abuse & Policy Impact:** Led an ESRC **£200,000** grant investigating online abuse directed at **Caroline Criado-Perez** following the July 2012 banknote campaign, mapping threat networks and informing **Ofcom** and the UK **Parliament / House of Lords**.
- **Two Legal Barriers Online:** (1) **Proof / Attribution** (proving who actually sat at a shared device or controlled an account) and (2) **Jurisdiction** (sender, victim, and US-hosted platform servers often sit in different legal jurisdictions).

---

### 8.4 Mike Scott — WordSmith Tools, KeyWords & Corpus Falsification (Step 5.24)
*Profile: [Mike Scott](http://www1.aston.ac.uk/lss/staff-directory/scottmdr/) (Aston University)*

- **Tool Evolution:** Created **MicroConcord** (1993, Oxford University Press, with Tim Johns) and **WordSmith Tools** (1996, OUP), combining **Concord**, **WordList**, and **KeyWords**.
- **Accidental Birth of KeyWords:** Comparing a horse-racing article against *The Guardian* using chi-squared highlighted racehorse names (*sunshine*, *star*)—exposing the need for **minimum frequency thresholds** and giving rise to modern keyness analysis.
- **Design Ethos — "Provide and Don't Preclude":** Built to empower humanities and MA students (inspired by Malaysian student Fadula's textbook vocabulary study) with **language neutrality** rather than locking software to English. User feedback drove features like case toggles, **dispersion plots** (inspired by Alphonse Juilland and Tony McEnery), and document-count columns.
- **From Single Words to Multi-Word & Multimodal Units:** Highlights the field's shift toward collocations, n-grams, skipgrams, and concgrams (building on Sinclair's $\pm 4$ collocation window), the future of **multimodal corpora** (aligned video/audio, e.g., TED talks), and the scientific value of corpora as engines of **falsification**—letting data prove our intuitions wrong.

---

## 9. Optional Videos & Applied Case Studies (Steps 5.25 – 5.26)

Explore how Lancaster researchers apply corpus sociolinguistics, pragmatics, and discourse analysis across healthcare, finance, crime, and media:

- **Claire Hardaker** — [Trolling in Computer-Mediated Communication (YouTube)](https://www.youtube.com/watch?v=Qo6MTwuoMHQ)
- **Elena Semino** — [Chronic Pain Questionnaire & Corpus Analysis](https://www.lancaster.ac.uk/users/moocs/corpus/people/semino-wk5/index.htm)
- **Veronika Koller** — [Metaphor in End-of-Life Care](https://www.lancaster.ac.uk/users/moocs/corpus/people/koller-wk5/index.htm)
- **Elena Semino** — [Metaphor and Cancer](https://www.lancaster.ac.uk/users/moocs/corpus/people/semino2-wk5/index.htm)
- **Amanda Potts** — [*I Think We'd Rather Be Called Survivors*](https://www.lancaster.ac.uk/users/moocs/corpus/people/potts-wk5/index.htm)
- **Paul Rayson** — [Corporate Financial Text Mining](https://www.lancaster.ac.uk/users/moocs/corpus/people/rayson-wk5/index.htm)
- **Paul Iganski** — [A 'Red Line' for Hate Speech?](https://www.lancaster.ac.uk/users/moocs/corpus/people/iganski-wk5/index.htm)
- **Tony McEnery** — [The Paralympics & Disability Media Representation](https://www.lancaster.ac.uk/users/moocs/corpus/people/mcenery-wk5/index.htm)
- **Full Report (Step 5.26):** UK Government — [London 2012 Media Impact Study](https://www.gov.uk/government/publications/london-2012-media-impact-study)
