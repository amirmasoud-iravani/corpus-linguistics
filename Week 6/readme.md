# Week 6: Corpora in Language Testing, Batch R Pipelines & Interdisciplinary Applications

> **Course:** *Corpus Linguistics and New Technologies: Data, Language, Society* (Lancaster University / ESRC Centre for Corpus Approaches to Social Science — CASS)  
> **Audience:** Beginner-to-intermediate Master's students in NLP & Computational Linguistics  
> **Coverage:** Steps 6.1 – 6.18 (Language Assessment Lecture, Quiz, `#LancsBox X: Wizard` Tutorial, Aptis Corpus Worksheet, Readings, Researcher Interviews, and Optional Digital Humanities Modules)

---

## Learning Objectives

By the end of Week 6, you will be able to:

1. Explain the three primary roles of corpora in **language testing and assessment**: describing the **Target Language Use (TLU) domain**, empirically **validating test constructs and proficiency scales**, and supporting **classroom assessment and exam preparation**.
2. Distinguish **diagnostic**, **formative**, **summative**, and **high-stakes** assessment, and evaluate **positive vs. negative washback** in test design.
3. Run large-scale batch queries (KWIC, GraphColl, Text, Words) and execute integrated **R statistical workflows** (ANOVA with Tukey's HSD, Multi-Dimensional Analysis) inside **`#LancsBox X: Wizard`**.
4. Analyze spoken **discourse markers ("smallwords")** in L2 exam speech using authentic data from the **Aptis Corpus**.
5. Connect corpus assessment and interdisciplinary interviews (lexicography, Word Sense Disambiguation, GIS/spatial humanities, and historical text mining) to core NLP challenges: **automated essay/speech scoring (AES/ASS)**, **LLM construct validity and data bias**, **sense-inventory ambiguity**, and **historical spelling normalization**.

---

## 1. Introduction & Warm-Up (Steps 6.1 – 6.2)

Week 6 opens a two-week block on one of corpus linguistics' highest-impact applied domains: **language testing and language learning**. Week 6 focuses on **language testing and assessment**, while introducing batch statistical processing in **`#LancsBox X: Wizard`** and exploring interdisciplinary corpus applications in lexicography, computational semantics, literature, geography, and history.

**Warm-Up Reflection (Step 6.2):**  
Think back to a language exam you have taken as a learner or helped prepare someone for as a teacher. Which tasks felt closely aligned with real-world communication, and which felt artificial or overly narrow?

---

## 2. Lecture: Corpora and Language Assessment (Steps 6.3 – 6.5)

*Instructor: Dana Gablasova*

### 2.1 Part 1: Developing & Validating Language Tests (Step 6.3)

Language assessments span **pedagogical/research** studies, **formative** checks (identifying learner needs during instruction), **summative** evaluations (measuring end-of-unit mastery), and **high-stakes exams** (university admission, professional licensing, or immigration). Across all contexts, the core objective of language assessment is:

> *"the systematic gathering of language-related behaviour in order to make inferences about language ability and capacity for language use."*

Major testing organizations—including **Pearson**, **ETS**, and the **British Council**—now embed corpus linguistics directly into test design. Corpora provide robust quantitative evidence of the **Target Language Use (TLU) domain** (complementing expert interviews and small text samples) and supply authentic material for test-item writing:

| Exam / Project | Corpus & Target Domain | Practical Impact on Test Design |
| :--- | :--- | :--- |
| **TOEFL (late 1990s revision)** | Commissioned corpus of spoken and written university academic registers | Described typical academic lexico-grammatical features to align test tasks with real university discourse. |
| **TOEFL (recent update)** | Corpus of technologically mediated university environments (instructional videos, online discussion posts) | Compared evolving digital academic language against language currently elicited by TOEFL. |
| **PTE Academic (Pearson)** | **PICAE** (Pearson International Corpus of Academic English) across multiple academic genres | Generated an **Academic Collocations List** used both in test construction and in Pearson preparation courses. |

---

### 2.2 Part 2: Proficiency, Test Validation & Classroom Assessment (Step 6.4)

#### Describing L2 Proficiency
Corpus studies identify which linguistic features reliably separate learners at different proficiency levels—informing rating scales, longitudinal progress tracking, and rater-behaviour research. For instance, multiple studies of L2 writing demonstrate that the **type and range of lexical bundles** (recurrent multi-word sequences) strongly differentiate proficiency bands.

#### Validating Tests with Exam Corpora
Test **validation** asks whether a test *"is doing the job"*—specifically, whether test scores generalize to real-world performance. Building **exam corpora** (collections of actual test-taker speech or writing) enables two complementary validation designs:

1. **External Validation (Exam vs. TLU Domain) — Staples et al. (TOEFL iBT):**  
   Compared TOEFL iBT writing tasks against authentic university writing across academic disciplines. While revealing important similarities, corpus analysis uncovered a systematic gap: TOEFL iBT tasks elicited **fewer informational-density features**—specifically fewer **nominalisations**, **attributive adjectives**, and **abstract nouns**—feeding directly back into test revision and score interpretation.
2. **Internal Validation (Cross-Task Comparison) — Trinity Lancaster Corpus (GESE):**  
   Compared **stance-taking** across four speaking tasks in Trinity College London's **Graded Examinations in Spoken English (GESE)** without requiring an external reference corpus. The **monologic task** elicited considerably fewer stance markers than the three **dialogic tasks**, confirming that the tasks evoke distinct, genre-appropriate discourse.

**Key Research Exam Corpora Highlighted:**
- **Guangwai–Lancaster Chinese Corpus** (Lancaster University & Guangdong University of Foreign Studies; freely accessible via Sketch Engine): A rare **non-English** written and spoken L2 exam corpus across proficiency levels.
- **Trinity Lancaster Corpus (TLC)** (Lancaster University & Trinity College London): Over **2,000** transcribed L2 speaking exams from GESE.

#### Classroom Assessment (Diagnostic & Formative)
Teachers can collect local learner corpora and analyze them in tools like `#LancsBox` to profile lexical range/complexity, academic vocabulary, collocations, grammar, and error patterns:
- **Diagnostic assessment:** Conducted at the start of a term or before a pedagogical intervention to map learner needs.
- **Formative assessment:** Conducted before and after teaching a unit—or longitudinally across the year—to measure progress and instructional effectiveness.
- **Practical Tip for Spoken/Handwritten Data:** Electronic essays are straightforward to compile, whereas speech and handwritten scripts require transcription. Turning **transcription into a collaborative classroom activity** (having students transcribe their own recorded conversations or presentations) solves the labour bottleneck while raising learners' awareness of spoken features.

> **NLP Bridge — Automated Essay/Speech Scoring (AES/ASS) & Construct Validity:**  
> Classic AES systems rely on corpus-validated features (lexical bundle diversity, nominalisation density, syntactic complexity) to predict human rater scores. However, Staples et al.'s finding warns NLP researchers that **high correlation with test scores $\neq$ real-world generalization** if the exam prompt itself under-elicits key target-domain features.

---

### 2.3 Part 3: Exam Preparation for L2 Learners (Step 6.5)

Corpus methods help teachers prepare learners for national school-leaving exams (e.g., Germany's *Abitur*) and international proficiency exams (e.g., *IELTS*, *GESE*) across four concrete case studies:

| Exam Context | Challenge Identified | Corpus-Driven Pedagogical Solution |
| :--- | :--- | :--- |
| **Austrian School-Leaving Exam (2009 Reform)** | Added real-world writing genres (**emails, blogs, reports**) alongside familiar essays; teachers needed genre benchmarks for lessons and mock exams. | Teachers ran local corpus analyses and drew on genre studies (e.g., **Jack Grieve et al.**'s blog corpus distinguishing personal vs. expert blogs) to prioritize genre-specific vocabulary and grammar. |
| **IELTS Reading** | High density of unknown vocabulary impeded comprehension. | Teacher compiled a small corpus of IELTS reading passages, generated a **word list**, and built targeted exercises around the **top 100 lexical words**. |
| **IELTS Writing** | Students needed task-relevant grammatical and lexical patterns. | Teacher built a corpus of **50 examiner-written model essays**, analyzed **passive constructions**, and combined corpus-informed exercises with **Data-Driven Learning (DDL)** (students querying the corpus directly). |
| **GESE Speaking (Trinity Lancaster Corpus)** | Needed evidence-based speaking materials for both exam success and general fluency. | Compared more vs. less successful candidates on question-asking, active listening, handling communication breakdowns, and moving from filled/unfilled pauses to active **discourse markers** ([Trinity Lancaster Corpus Classroom Activities](https://www.trinitycollege.com/about-us/research/Trinity-corpus/corpus-resources/classroom-activities)). |

---

## 3. Knowledge Check: Language Assessment Quiz (Step 6.6)

Test your grasp of Steps 6.3–6.5 before opening the answer key.

1. **What is one of the main contributions of corpora to language assessment?**
   - A) Providing arbitrary samples of language use
   - B) Offering insights into target language use for test development
   - C) Replacing traditional approaches to language testing
   - D) Eliminating the need for language teachers

2. **How did the TOEFL test developers use corpora to improve the test in the 1990s?**
   - A) By using corpora to describe typical language features in academic contexts
   - B) By replacing multiple-choice questions with essays
   - C) By adding more questions on casual conversation
   - D) By decreasing the test duration

3. **What role do corpora play in language test validation?**
   - A) They provide automated test scoring
   - B) They reduce the complexity of test questions
   - C) They help increase the number of test questions
   - D) They help compare test language with real-world language use

4. **How does corpus research help distinguish between different levels of language proficiency?**
   - A) By analyzing linguistic features like lexical bundles
   - B) By counting the number of words in student essays
   - C) By evaluating handwriting quality
   - D) By comparing exam scores

5. **What was one of the key challenges teachers faced in Austria after the 2009 educational reform?**
   - A) Understanding different spoken accents in exams
   - B) Preparing students for speaking in front of large audiences
   - C) Introducing students to entirely new grammar structures
   - D) Designing tasks for new writing genres like emails, blogs, and reports

6. **How did the teacher in the IELTS reading preparation class help students tackle the challenge of unknown vocabulary?**
   - A) By translating all unknown words for them
   - B) By creating a small corpus of IELTS readings and generating a word list
   - C) By focusing solely on reading speed
   - D) By eliminating complex words from the text

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Step 6.6 Quiz Answer Key&lt;/strong&gt;&lt;/summary&gt;

1. **B** — Offering insights into target language use for test development.
2. **A** — By using corpora to describe typical language features in academic contexts.
3. **D** — They help compare test language with real-world language use.
4. **A** — By analyzing linguistic features like lexical bundles.
5. **D** — Designing tasks for new writing genres like emails, blogs, and reports.
6. **B** — By creating a small corpus of IELTS readings and generating a word list.

&lt;/details&gt;

---

## 4. Tool Tutorial: `#LancsBox X: Wizard` (Step 6.7)

*Instructor: Vaclav Brezina*

The **Wizard** tool (top-right icon in `#LancsBox X`) is a **meta-tool** sitting above KWIC, GraphColl, Text, and Words. It automates **batch searching** across multiple queries and multiple corpora in parallel background processes, and embeds an **integrated R statistical environment** (`Processing` tab) for statistical modelling and visualization.

### 4.1 The `Data` Tab: Batch Extraction Across Tools

| Tool in Wizard | Batch Workflow & Key Options | Walkthrough Example |
| :--- | :--- | :--- |
| **KWIC** | Paste a multi-line query list (one query per line), select output columns (word, POS tags, contextual metadata like genre), pick an output folder, and run in the background. | **100 queries** across the 100M-word BNC (with POS tags + genre) completed in **under 10 minutes**, saved as Excel-ready spreadsheets. |
| **GraphColl** | Batch-generate collocation tables and network graphs with custom association metrics (e.g., **LogDice** edge length, **MI2**) and top-$N$ filters. | Queried `beautiful` (top 20 collocates, LogDice + MI2); scales effortlessly to 100+ simultaneous graphs. |
| **Text** | Generates **per-text frequency matrices** (file name, token count, absolute/relative frequency, optional lexical density) using Smart Searches (`nouns`, `passives`, etc.) or CQL. | Extracted per-text relative frequencies across **88,000+ files** in BNC2014 in seconds—ideal input for R/Python multivariate models. |
| **Words** | Generates frequency and dispersion lists (queries optional) for unigrams through **5-grams** over word forms, lowercase forms, lemmas, lexemes, POS tags, or semantic categories. | Batch corpus-wide word/n-gram lists with built-in dispersion metrics. |

### 4.2 The `Processing` Tab: Integrated R Statistical Analysis

Load exported `#LancsBox` tables directly into the `Processing` tab to run commented built-in scripts—or write/modify custom R scripts—for **ANOVA**, **correlation matrices**, **cross-tabulation**, **keyword co-occurrence**, and **Multi-Dimensional Analysis (MDA)**:

1. **One-Way ANOVA + Tukey's HSD (`lovely` across BNC2014 genres):**
   - Outputs both the full ANOVA table and **Tukey's HSD** post-hoc pairwise comparisons corrected for multiple testing, complete with confidence-interval plots (**red** intervals exclude zero $\rightarrow$ statistically significant; **blue** intervals cross zero $\rightarrow$ non-significant).
2. **Multi-Dimensional Analysis (MDA):**
   - Loaded a per-text feature matrix of the **67 standard Biber variables** and ran a **6-factor solution** (factor-loading cutoff $|0.35|$, with each variable loading on at most one factor).
   - **Dimension 1** cleanly separates *general/romance fiction* from *academic writing* and *government documents* (with *newspapers* positioned in between); switching to **Dimension 2** reveals narrative/nominalisation contrasts.

> **NLP Bridge — Reproducible Feature Matrices & Multiple-Testing Discipline:**  
> `#LancsBox X: Wizard` bridges corpus linguistics and data science by turning raw text collections into clean document-by-feature matrices (`Text` tool) and enforcing **multiple-comparison correction** (Tukey's HSD) when comparing linguistic features across many genres—protecting against false positives when evaluating dozens of stylistic or linguistic metrics.

---

## 5. Practical Activity: Speaking Skills with the Aptis Corpus (Step 6.8)

*Worksheet: [Learning with the Aptis Corpus — Communicative Strategies and 'Small Words'](https://courses.edx.org/asset-v1:lancasteruniversity+CL01+3T2025+type@asset+block@6.8_Worksheet_-_Aptis_corpus.pdf)*

Spoken language relies heavily on **discourse markers** (often called **"smallwords"**—e.g., *well, oh, so, right, actually, basically, anyway*). Although short and frequently neglected in traditional grammar instruction, they are vital for expressing **attitude/stance**, managing conversational flow, and signalling topic shifts.

### Task 1: `actually` and `well` in Context
Read these 6 authentic Aptis Corpus utterances *with* and *without* `actually` and `well` to observe how they soften claims, signal contrast/clarification, or buy planning time:
1. *"I don't know when was the last time I went to the cinema cos I'm not good at movies and **well actually** I'm not keen on movies and cinema"*
2. *"**actually** I didn't er make outdoor activities when I was a child I was more er erm linked to er music and theatre activities"*
3. *"personally I would prefer the first picture where it is cold because **actually** I like cold"*
4. *"**well** I don't have a lot of friends **actually** I have just one best friend which is like my sister"*
5. *"when I was a kid we used to go outdoors all the time **actually** I don't remember being in my house in the afternoon at all"*
6. *"**well** I **actually** have no favourite singer er because I like a lot of bands a lot of"*

### Task 2: Four Spoken Functions of `well`
In Spoken BNC2014, `well` is one of the highest-frequency smallwords because it is multifunctional. Identify the four discourse functions (two examples each; functions may overlap) across these 8 Aptis utterances:
- **(1)** *"**well** in my country parents and children usually spend time together while they are [...]"*
- **(2)** *"better when you grow up and er it's good for the kid to be with parents to **well** socialise"*
- **(3)** *"er I gave some flowers on my girlfriend **well** then girlfriend now my wife er birthday er she she was very happy about it when"*
- **(4)** *"**well** the best way to travel in my country er I think is by I think is by walking"*
- **(5)** *"I believe that the man's the kid's er father they were playing a er bicycle **well** maybe not a bicycle because the kid is not old enough but the kid is riding"*
- **(6)** *"when they have to decide er a difficult decision and whether to go to college what to choose you know which college is the best option for your **well** career I definitely think that I got that from my parents"*
- **(7)** *"erm I like erm outdoors activities because you can you can share your experiences with another people who are also er practising some sport and **well** erm I think for children doing outdoors activities are very interesting and important"*
- **(8)** *"so I try to er teach them that erm we like erm play football erm and **well** my daughter very really likes er spend time with us"*

### Task 3: Discourse Marker Cloze (`basically`, `oh`, `anyway`)
Each marker—`(a) basically`, `(b) oh`, `(c) anyway`—originally appeared in **two** of the six Aptis sentences below:
1. *"_________ it was er years ago I think er perhaps five years ago I don't remember the last film I saw but it was er it was boring er I really don't remember that's all"*
2. *"...if you are in a city where you almost have all year long a cold weather it makes you a different person ________________ because you have to go indoors a lot..."*
3. *"...there is snow[.] it's like a mountain er in the second there's a there's a beach and it looks like at tropical weather that's ____________ the biggest difference"*
4. *"in this picture we can see there er two people I guess they are probably a mother and her beautiful daughter it's a bit hard to tell the age but ____________ er the daughter is standing at the back of the mother with one hand covering the mother's eyes"*
5. *"__________ the two pictures are so different the first picture maybe at night the second picture maybe at the day"*
6. *"in the second picture you can see the beach and a city near the sea and well it seems that er we are in the spring or summer but er _____________ the the weather is clear the weather is sunny and maybe it is hot"*

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Suggested Functional Analysis for Tasks 2 &amp; 3&lt;/strong&gt;&lt;/summary&gt;

*(Note: The course provides the worksheet as an open discussion task without a separate answer-key PDF; below is a suggested pragmatic analysis.)*

- **Task 2 (`well` — 4 paired functions):**
  - **Turn-opening / framing a response:** **(1)** and **(4)** — opens the answer and signals the speaker is formulating a considered response.
  - **Word-search / hesitation before a lexical choice:** **(2)** (*"to well socialise"*) and **(6)** (*"for your well career"*) — holds the floor while selecting the right word.
  - **Self-repair / qualification / correction:** **(3)** (*"my girlfriend well then girlfriend now my wife"*) and **(5)** (*"a bicycle well maybe not a bicycle"*) — revises or narrows an immediately preceding statement.
  - **Transitioning / concluding / summarizing a point:** **(7)** (*"and well erm I think..."*) and **(8)** (*"erm and well my daughter..."*) — moves from elaboration to a concluding evaluation or personal example.
- **Task 3 (`basically`, `oh`, `anyway`):**
  - **`oh`:** **(1)** (spontaneous recall/reaction opening a turn) and **(5)** (noticing/reacting to the contrast between the two pictures).
  - **`basically`:** **(2)** (distilling the causal takeaway) and **(3)** (*"that's basically the biggest difference"* — summarizing the core point).
  - **`anyway`:** **(4)** (*"hard to tell the age but anyway..."* — dismissing uncertainty and returning to the main description) and **(6)** (*"spring or summer but er anyway..."* — moving past hesitation back to observable facts).

&lt;/details&gt;

---

## 6. Readings & Discussion (Steps 6.9 – 6.10)

### 6.1 Core & Reference Readings (Step 6.9)
- **Core Vocabulary:** Brezina, V., & Gablasova, D. (2015). [*Is There a Core General Vocabulary? Introducing the New General Service List*](http://applij.oxfordjournals.org/content/early/2013/08/25/applin.amt018/suppl/DC1), *Applied Linguistics*, 36(1).
- **Epistemic Stance in Computer-Mediated Assessment:** Gablasova, D., Harding, L., Brezina, V., & Dunlea, J. (2024). [*Expressions of epistemic stance in computer-mediated L2 speaking assessment: A corpus-based approach*](https://www.jbe-platform.com/content/journals/10.1075/ijlcr.00044.gab), *International Journal of Learner Corpus Research*, 10(1), 183–215.
- **Future of Language Testing:** Brunfaut, T. (2023). [*Future challenges and opportunities in language testing and assessment: Basic questions and principles at the forefront*](https://doi.org/10.1177/02655322221127896), *Language Testing*, 40(1), 15–23.
- **Language Testing Curriculum:** Pill, J., Bandman, J., Bottini, R., Brunfaut, T., Davidson, N., Davila Perez, G., Harding, L., Jung, Y., Lestari, S., Ramos Galvez, C., & Rossi, O. (2024). [*Shaping a language testing curriculum: Insights from an oral history of a Masters programme*](https://www.cambridgeenglish.org/Images/717470-silt-volume-55.pdf). In B. Baker & L. Taylor (Eds.), *Language Assessment Literacy and Competence: Vol. 1* (pp. 168–191). Cambridge University Press.
- **General Handbooks:** Winke, P., & Brunfaut, T. (2021), *The Routledge Handbook of Second Language Acquisition and Language Testing*; Fulcher, G., & Harding, L. (2022), *The Routledge Handbook of Language Testing* (2nd ed.).

### 6.2 Discussion Prompt (Step 6.10)
How could you apply corpus techniques (target-domain profiling, learner-corpus error/vocabulary analysis, `#LancsBox X: Wizard`, or DDL) to test or exam preparation in your own teaching, learning, or NLP research context?

---

## 7. In Conversation: Core Interviews (Steps 6.11 – 6.12)

### 7.1 Luke Harding — Language Testing, Washback & AI Literacy (Step 6.11)
*Professor of Language Testing, Lancaster University (interviewed by Vaclav Brezina)*

- **Pathway:** Transitioned from English teaching to an MA and PhD at the University of Melbourne, working on the **Occupational English Test (OET)** for overseas-trained healthcare professionals.
- **Washback & Modern Assessment:** **Washback** is the effect of a test on teaching and learning—either **negative** (teaching to the test, rote grammar, anxiety) or **positive** (motivating broader, curriculum-aligned skills). Alongside exams, the field increasingly explores peer, self-, and portfolio-based assessment and **equality, diversity, and inclusion (EDI)**.
- **Three Uses of Corpora in Language Testing:**
  1. **Describing the TLU domain** (e.g., TOEFL academic corpus).
  2. **Empirical validity backing** via test-taker corpora (e.g., verifying whether Band 8 writers genuinely show higher lexical sophistication than Band 6 writers; TLC and British Council–Lancaster Aptis Corpus).
  3. **Exploratory discovery:** Analyzing the **Aptis** semi-direct (computer-mediated, monologic) speaking corpus revealed surprisingly high levels of **epistemic stance markers**—comparable to human–human tests. Even when speaking to a computer, humans bring a **social frame**, suggesting scoring criteria should reward these pragmatic features to foster positive washback.
- **AI, LLMs & Two Futures:**
  - *Utopian vision:* Gathering naturalistic language data "in the wild" for individualized, learning-centred diagnostic feedback.
  - *Dystopian vision:* Adopting AI/digital tests purely for expediency, narrowing constructs (e.g., dropping **interactional competence** because dialogue systems still lag behind authentic human interaction).
  - **Corpus Literacy $\subset$ Language Assessment Literacy:** Because automated scoring and LLMs depend on training corpora, corpus linguists' disciplined focus on sampling balance and bias is vital for auditing AI assessment systems.
- **Career Advice:** Read *Language Testing* and *Language Assessment Quarterly*; join **ILTA** or **UKALTA**; consider Lancaster's part-time distance MA in Language Testing; and gain hands-on experience actually **developing** a test.

### 7.2 Michael Rundell — The Birth of Corpus Lexicography (Step 6.12)
*Editor-in-Chief, Macmillan Dictionary (interviewed by Tony McEnery) — [Full Conversation](https://www.lancaster.ac.uk/users/moocs/corpus/people/rundell-wk6/index.htm)*

- **Pre-Corpus vs. Corpus Era:** Entered lexicography in **1980** relying on citation slips, existing dictionaries, and personal intuition before joining the pioneering **COBUILD** project at the University of Birmingham in **1982** (later leading dictionaries at Longman and Macmillan).
- **The `represent` Eureka Moment:** Reading dot-matrix printouts of concordances at COBUILD, Rundell noticed that beyond intuitive senses (*signifying*, *representing a constituency*), newspapers overwhelmingly used `represent` as a **copula-like verb** meaning *"is"* (*"this represents an enormous breakthrough"*). Because this usage operated below conscious intuition, prior dictionaries had missed it completely.

---

## 8. Optional Videos & Interdisciplinary Conversations (Steps 6.13 – 6.18)

### 8.1 Optional Research Presentations (Step 6.13)
- **Alistair Baron** — [Spelling Variation in Early Modern English Corpus Texts](https://www.lancaster.ac.uk/users/moocs/corpus/people/baron-wk6/index.htm)
- **Ian Gregory** — [Corpus Linguistics and Geographical Information Systems (GIS)](https://www.lancaster.ac.uk/users/moocs/corpus/people/gregory-wk6/index.htm)
- **Amanda Potts** — [Studying Language Change in Diachronic Corpora](https://www.lancaster.ac.uk/users/moocs/corpus/people/potts-wk6/index.htm)

### 8.2 Adam Kilgarriff — Word Sense Disambiguation & Senseval (Step 6.14)
*[Full Conversation](https://www.lancaster.ac.uk/users/moocs/corpus/people/kilgarriff-wk6/index.htm) (interviewed by Tony McEnery; recorded in memoriam)*

- **From Philosophy & AI to Lexical Semantics:** Studied philosophy, then AI knowledge representation, before completing a PhD challenging the classic NLP framing of **Word Sense Disambiguation (WSD)**.
- **The Sense-Inventory Problem:** Even the textbook WSD example `bank` (*river bank* vs. *money bank*) breaks down under real usage (*bank of clouds*, *blood bank*, and his brother's *"bullet bank"*—both an earthen mound and a storage place). Meaning boundaries are fuzzy and **task-dependent**, meaning no single universal **sense inventory** fits every downstream application.
- **Senseval (1998 $\rightarrow$ SemEval):** Founded the first standardized shared-task evaluation for WSD so competing systems could be benchmarked on identical gold-standard data. Later tasks shifted toward **sentence similarity** and **cross-lingual translation equivalence** to sidestep brittle sense inventories. Highlighted commercial applications in web search disambiguation, **named-entity disambiguation** (*which James Taylor?*), web-as-corpus, and corpus similarity metrics.

### 8.3 Sally Bushell — Literature, Manuscripts & Deep Mapping (Step 6.15)
*Lancaster English Department — [Staff Profile](http://www.lancaster.ac.uk/english-and-creative-writing/about-us/people/sally-bushell) | [Digital Wordsworth](http://www.digitalwordsworth.org/) (interviewed by Tony McEnery)*

- **Triangulating Text, Process & Place:** Researches Romanticism and **William Wordsworth's** manuscripts (Dove Cottage, Lake District; *From Goslar to Grasmere*), layering physical manuscript revisions with the exact geographic locations where poems were conceived.
- **Deep Mapping & Full Digital Annotation:** Draws on David Bodenhamer's **deep mapping** to envision richly layered digital editions linking manuscripts, concordances, imagery, and mobile geo-located literary hotspots.
- **Close Reading vs. Text Mining:** Warns that purely automated "text mining" risks treating literary **texts** as sterile "data" and removing the reader. Both Bushell and McEnery endorse a **cyclical workflow**—oscillating continuously between distant corpus patterns (collocations, concordances) and human close reading.

### 8.4 Ian Gregory — Geographical Information Systems (GIS) & Spatial Humanities (Step 6.16)
*Lancaster History Department — [Staff Profile](http://www.lancaster.ac.uk/people-profiles/Ian-Gregory) (interviewed by Tony McEnery)*

- **From Quantitative GIS to Corpus GIS:** Started mapping structured historical records (19th-century census boundaries and the **mortality transition**, when 1850 infant mortality before age 1 was $\approx 15\%$). When numeric records have blind spots (e.g., breastfeeding campaigns), unstructured historical texts fill the gap.
- **Scaling Up (*Mapping the Lakes* $\rightarrow$ ERC Project):** Piloted manual place-name extraction on two 10,000-word Lake District literary corpora (with Sally Bushell and David Cooper), then partnered with **Andrew Hardie** under an ERC grant to scale automatically to a **1.5M-word** Lake District corpus plus 19th-century British Library newspapers and official reports.
- **Empirical Payoffs:**
  - *Rural Suffolk mortality:* Newspaper place-name searches revealed a local-government drainage failure invisible in census tables.
  - *19th-century cholera:* Comparing newspaper place mentions against actual mortality maps exposed **London reporting bias** and distinguished an actual epidemic from a late-century **cholera panic/scare** (high text volume, minimal deaths due to improved sanitation).
  - Bridges quantitative social science and qualitative humanities, offering low-cost visual "gisting" before launching expensive field surveys.

### 8.5 Michael Hoey — Inside the COBUILD Revolution (Step 6.17)
*(Interviewed by Tony McEnery)*

- **Foundations at Birmingham:** Credits **John Sinclair** (whose 1970 OSTI Report provided the first computational account of collocation) and **Geoffrey Leech** with founding modern corpus linguistics. Appointed English Language Research Officer in 1979, Hoey co-wrote the **1981 £1,000,000 Collins COBUILD proposal** with **Sue (Beryl) Atkins** (a staggering sum compared to LOB's £20,000 budget).
- **Building COBUILD:** Managed early operations alongside Sinclair, Antoinette Renouf, and computer officer Jeremy Clear (later edited by Patrick Hanks). Early corpus builds required taking over **every computer at the University of Birmingham for three weekends**.
- **Lexicographic & Theoretical Breakthroughs:**
  - *Training shock:* Traditional lexicographers (accustomed to Hornby-style introspection and invented examples) struggled most to adapt; straight linguists adapted best.
  - *Sense division:* **Sinclair's collocation litmus test** (two senses require distinct collocational profiles) inspired Hoey's **"drinking problem" syndrome** (lexical priming—senses avoiding each other's collocations and grammar).
  - *Idiom Principle:* Jeremy Clear's text-prediction workshops showed that roughly 4 out of 5 words are highly predictable from local co-text, directly giving rise to Sinclair's **Idiom Principle**.
  - COBUILD alumni ("apostles" like Michael Rundell, Gwyneth/Willie Fox, and Patrick Hanks) subsequently transformed Longman, Macmillan, and Oxford dictionaries—making the OED and COBUILD the two great bookends of 20th-century linguistics.

### 8.6 Stephen Pumfrey — History of Science, EEBO & Semantic Tagging (Step 6.18)
*Lancaster History Department — [Staff Profile](http://www.lancaster.ac.uk/history/about-us/people/stephen-pumfrey) | [EEBO (ProQuest)](https://www.proquest.com/) | [EEBO-TCP](https://quod.lib.umich.edu/e/eebogroup/) (interviewed by Tony McEnery)*

- **Early Modern Mega-Corpora:** Studies 16th–17th-century **natural philosophy** using **Early English Books Online (EEBO)** (1473–1700: **127,000** facsimile books) and **EEBO-TCP** (**44,000** keystroked texts $\approx$ **2 billion words**). Collaborated with **Paul Rayson (UCREL)** to form **CREME** (*Corpus Research in Early Modern English*—reflecting the period's standard spelling of *cream*).
- **Discovering "Unknown Unknowns" via Extensive Reading:**
  - *Patronage tropes:* Classical critic figures **Momus** and **Zoilus** appear almost exclusively in English book prefaces between **1570 and 1610**.
  - *Etymology of `experiment`:* Historically synonymous with *experience*; searching EEBO revealed thousands of hits in **1640s–1650s Puritan sermons** (*"experimental Christianity"*—the lived experience of faith), a genre historians of science had never examined.
  - *Concept of `liberty`:* Conclusions drawn on EEBO v2 (12,500 texts / 600M words) held up on v3 (44,000 texts / 2B words), distinguishing political *liberty of conscience* from religious *liberty from sin*.
- **NLP Pipeline for Historical Corpora:** Combines **variant-spelling normalization** (searching modern forms across 16th/17th-century orthography), **USAS semantic tagging** (with caveats: modern tagsets can misclassify historical meanings, and subcategories like `H1/H2/H3` may be too fine-grained for broad historical queries), collocations, and **date-normalized diachronic frequency curves**.

> **NLP Bridge — Historical NLP & Domain Shift:**  
> Pumfrey's experience with EEBO mirrors a core challenge in historical NLP: off-the-shelf taggers and pretrained language models suffer sharp accuracy drops on pre-standardized orthography and semantic drift (`experiment`, `liberty`). Pairing orthographic normalization (e.g., VARD) with human-in-the-loop semantic auditing remains essential for diachronic text mining.
