# Week 6: Corpora in Language Testing, Batch R Pipelines & Digital Humanities

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Dr. Dana Gablasova & Prof. Vaclav Brezina
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Week 6 opens a two-week applied block on **language testing and language learning**, starting with **language assessment**. You will see how major exam boards (TOEFL, Pearson, Trinity, British Council) and classroom teachers use corpora to design fair tests, validate scores, and prepare students. In the practical lab, you will learn how to run batch queries and built-in **R statistical scripts** inside **`#LancsBox X: Wizard`**, analyze real spoken **"smallwords"** from the **Aptis Corpus**, and hear from pioneers in lexicography (COBUILD), Word Sense Disambiguation, literary mapping, GIS, and historical science.

## What You'll Learn

By the end of Week 6, you will be able to:

- Explain the three roles of corpora in **language testing**: mapping the **Target Language Use (TLU) domain**, **validating exams**, and supporting **classroom assessment & exam prep**.
- Distinguish **diagnostic**, **formative**, **summative**, and **high-stakes** assessment, plus **positive vs. negative washback**.
- Run batch searches and integrated **R analyses** (ANOVA with Tukey's HSD, Multi-Dimensional Analysis) in **`#LancsBox X: Wizard`**.
- Analyze spoken **discourse markers ("smallwords")** like `well`, `actually`, `basically`, `oh`, and `anyway` in the **Aptis Corpus**.
- Connect corpus testing and digital humanities interviews to NLP challenges (automated scoring validity, WSD sense inventories, and historical spelling shift).

## Quick Warm-Up

Think of a language exam you have taken or helped someone prepare for. Which tasks felt close to real-world communication, and which felt artificial? What resources did you use to guess which vocabulary or genres would appear?

## 1. Corpora in Language Testing & Assessment

Language assessment is *"the systematic gathering of language-related behaviour in order to make inferences about language ability."* It spans **diagnostic** (start-of-term needs), **formative** (ongoing progress checks), **summative** (end-of-unit grading), and **high-stakes** exams (university admissions, licensing, visas).

### Role 1: Describing the Target Language Use (TLU) Domain

Major exam boards build corpora of real-world target environments (like university classrooms) so exams reflect authentic communication rather than guesswork:

| Exam | Corpus Built | Practical Impact |
| :--- | :--- | :--- |
| **TOEFL (1990s revision)** | **T2K-SWAL** (spoken & written university registers) | Described real academic grammar/lexis to align TOEFL tasks with university life. |
| **TOEFL (digital update)** | Instructional videos & online discussion posts | Checked how well TOEFL reflects tech-mediated university communication. |
| **PTE Academic (Pearson)** | **PICAE** (Pearson International Corpus of Academic English) | Built the **Academic Collocations List** for both test writing and prep courses. |

### Role 2: Proficiency Scales, Test Validation & Classroom Assessment

- **Measuring Proficiency:** Corpus studies show that the variety and range of **lexical bundles** (multi-word sequences) reliably separate L2 writing proficiency bands.
- **External Validation (Exam vs. Real World) — Staples et al. (TOEFL iBT):** Comparing TOEFL iBT essays against real university papers found that TOEFL elicited **fewer informational-density features** (fewer nominalisations, attributive adjectives, and abstract nouns)—giving test designers concrete feedback.
- **Internal Validation (Task vs. Task) — Trinity Lancaster Corpus (GESE):** Comparing 4 speaking tasks showed the **monologic task** elicited far fewer stance markers than the **3 dialogic tasks**, confirming the tasks test distinct skills. *(Key exam corpora: **Trinity Lancaster Corpus** [>2,000 spoken exams] and **Guangwai–Lancaster Chinese Corpus** [spoken & written L2 Chinese].)*
- **Classroom Assessment Tip:** Teachers can analyze student essays in `#LancsBox X` for diagnostic/formative checks. For spoken tasks, turn **transcription into a student activity**—students transcribe their own recordings, saving teacher time while noticing their own spoken patterns.

> **Why This Matters (Practical & NLP Takeaway):** In **Automated Essay/Speech Scoring (AES/ASS)**, matching human test scores isn't enough if the exam prompt itself under-elicits real-world features (construct validity).

### Role 3: Preparing Students for Exams

- **Austrian *Matura* Reform (2009):** Added **emails, blogs, and reports**; teachers used local corpora and Grieve et al.'s blog research to teach the new genres.
- **IELTS Reading:** A teacher compiled past passages, made a wordlist, and taught the **top 100 lexical words**.
- **IELTS Writing:** A teacher built a corpus of **50 examiner model essays**, analyzed passives, and used **Data-Driven Learning (DDL)**.
- **Trinity GESE Speaking:** Comparing high- vs. low-scoring speakers in TLC produced free [classroom activities](https://www.google.com/search?q=https%3A%2F%2Fwww.trinitycollege.com%2Fabout-us%2Fresearch%2FTrinity-corpus%2Fcorpus-resources%2Fclassroom-activities) focusing on question-asking, active listening, and discourse markers.

## 2. Hands-On Lab 1: Batch Queries & R Pipelines in `#LancsBox X: Wizard`

The **Wizard** icon (top-right in `#LancsBox X`) is a **meta-tool** that runs batch jobs in the background across huge corpora (like BNC2014's 88,000+ files) and includes a built-in **R statistical environment**.

### The `Data` Tab (Batch Extraction)

| Tool | What Wizard Automates | Demo Example |
| :--- | :--- | :--- |
| **KWIC** | Paste 100 queries (1 per line), pick POS/Genre columns, export Excel-ready tables in background. | 100 BNC queries finished in **< 10 minutes**. |
| **GraphColl** | Batch-generate collocation tables and network graphs (e.g., Log Dice + MI2, top 20). | Scales effortlessly to 100+ nodes at once. |
| **Text** | Exports **per-text relative frequency matrices** across all files using Smart Searches or CQL. | Built an 88,000-row BNC2014 matrix in seconds for R/Python. |
| **Words** | Batch 1-grams to 5-grams (word, lemma, POS, sem) with dispersion stats. | Corpus-wide n-gram lists across multiple corpora. |

### The `Processing` Tab (Built-in R Scripts)

Load a `Text` output table into `Processing` to run editable, commented R scripts:
1. **ANOVA + Tukey's HSD (`lovely` across BNC2014 genres):** Prints the ANOVA table plus pairwise **Tukey's HSD** comparisons corrected for multiple testing, with visual 95% CI bars (**red** = excludes zero / significant; **blue** = crosses zero / not significant).
2. **Multi-Dimensional Analysis (MDA):** Ran a **6-factor solution** (loading cutoff $|0.35|$) on the **67 Biber variables**: **Dimension 1** cleanly separates *fiction/romance* from *academic/government writing* (with *newspapers* in between).

## 3. Hands-On Lab 2: Spoken "Smallwords" in the Aptis Corpus

Spoken English relies on **discourse markers ("smallwords")**—like *well, oh, actually, basically, anyway*—to express stance, manage turns, and buy planning time. (Worksheet: [Aptis Corpus PDF](https://www.google.com/search?q=https%3A%2F%2Fcourses.edx.org%2Fasset-v1%3Alancasteruniversity%2BCL01%2B3T2025%2Btype%40asset%2Bblock%406.8_Worksheet_-_Aptis_corpus.pdf).)

- **Task 1 (`actually` & `well`):** Read authentic Aptis utterances with and without these words (e.g., *"**well** I don't have a lot of friends **actually** I have just one best friend"*) to notice how they soften claims and signal contrast.
- **Task 2 (Four Functions of `well`):** Match these 8 Aptis utterances into 4 paired functions:
  1. *"**well** in my country parents and children usually spend time together..."*
  2. *"...it's good for the kid to be with parents to **well** socialise"*
  3. *"er I gave some flowers on my girlfriend **well** then girlfriend now my wife..."*
  4. *"**well** the best way to travel in my country er I think is by walking"*
  5. *"...they were playing a er bicycle **well** maybe not a bicycle..."*
  6. *"...which college is the best option for your **well** career..."*
  7. *"...practising some sport and **well** erm I think for children..."*
  8. *"...play football erm and **well** my daughter very really likes..."*
- **Task 3 (Cloze — `basically`, `oh`, `anyway`):** Each word fits **two** of these 6 blanks:
  1. *"___ it was er years ago I think er perhaps five years ago..."*
  2. *"...it makes you a different person ___ because you have to go indoors a lot..."*
  3. *"...that's ___ the biggest difference"*
  4. *"...it's a bit hard to tell the age but ___ er the daughter is standing at the back..."*
  5. *"___ the two pictures are so different..."*
  6. *"...seems that er we are in the spring or summer but er ___ the weather is clear..."*

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Suggested Functional Analysis (Tasks 2 &amp; 3)&lt;/strong&gt;&lt;/summary&gt;

- **Task 2 (`well`):**
  - *Opening/framing a response:* **(1)** & **(4)**
  - *Word-search / hesitation:* **(2)** (*to well socialise*) & **(6)** (*for your well career*)
  - *Self-repair / correction:* **(3)** (*girlfriend well then girlfriend now my wife*) & **(5)** (*bicycle well maybe not a bicycle*)
  - *Transitioning to a summary/conclusion:* **(7)** & **(8)**
- **Task 3:** **`oh`** → **(1), (5)** (spontaneous recall/reaction) | **`basically`** → **(2), (3)** (summarizing the core point) | **`anyway`** → **(4), (6)** (moving past uncertainty back to main description).

&lt;/details&gt;

## 4. Perspectives from the Field (Expert Interviews)

- **Prof. Luke Harding (Language Testing & Washback):** Explains **positive vs. negative washback** (how tests shape classroom teaching) and EDI. In the **Aptis** computer-mediated speaking test, corpus analysis surprisingly revealed high **epistemic stance** even when speaking to a computer—humans still bring a social frame! Warns against adopting AI tests purely for speed (which risks dropping real **interactional competence**) and argues **corpus literacy** is vital for auditing biased AI training data.
- **Michael Rundell & Prof. Michael Hoey (The COBUILD Revolution):** Before 1980, dictionaries relied on paper slips and intuition. Building on **John Sinclair's 1970 OSTI Report**, Hoey and Sue Atkins won a £1M Collins grant (1981) to launch **COBUILD** (crashing Birmingham's mainframe before processing text in blocks). Traditional lexicographers struggled to adapt, while linguists thrived: reading dot-matrix printouts, Rundell discovered that newspapers overwhelmingly used `represent` as a copula meaning *"is"* (*"this represents a breakthrough"*)—missed by every prior dictionary! Jeremy Clear's text-prediction workshops directly inspired Sinclair's **Idiom Principle**.
- **Dr. Adam Kilgarriff (Word Sense Disambiguation & Senseval):** Showed why textbook WSD (`bank` = river vs. money) fails on real fuzzy polysemy (*bank of clouds*, *blood bank*, *"bullet bank"*). Founded **Senseval (1998 → SemEval)** for fair WSD benchmarking, proving no single universal **sense inventory** fits every NLP task.
- **Prof. Sally Bushell (Literature & Deep Mapping):** Studies William Wordsworth's manuscripts ([Digital Wordsworth](https://www.google.com/search?q=http%3A%2F%2Fwww.digitalwordsworth.org%2F)), combining manuscript revisions, concordances, and geographic locations (**deep mapping**). Advocates a **cyclical workflow** between corpus patterns and close reading.
- **Prof. Ian Gregory (Historical GIS):** Combines corpus linguistics with **GIS** (with Andrew Hardie) across a 1.5M-word Lake District corpus and 19th-century British newspapers—solving a rural Suffolk infant-mortality puzzle via drainage reports and separating real **cholera** deaths from a late-19th-century **cholera media panic** (high news volume, near-zero UK deaths).
- **Dr. Stephen Pumfrey (History of Science & EEBO):** Uses **EEBO-TCP** (44,000 books, ~2B words, 1473–1700) with UCREL's **VARD** + **USAS** to discover "unknown unknowns"—finding the patronage trope *Momus/Zoilus* peaked strictly in 1570–1610, and discovering thousands of 1640s–1650s uses of `experiment` inside **Puritan sermons** (*"experimental Christianity"*), a religious bridge historians of science had completely missed.

## 5. Check Your Understanding

### Self-Check Quiz

1. **What is a main contribution of corpora to language assessment?** (A) Arbitrary text samples · (B) Insights into target language use for test development · (C) Replacing teachers · (D) Eliminating tests
2. **How did TOEFL use corpora in the 1990s?** (A) Described real academic language features · (B) Dropped essays · (C) Tested casual slang only · (D) Shortened the exam
3. **What role do corpora play in test validation?** (A) Auto-grading only · (B) Reducing question difficulty · (C) Adding more questions · (D) Comparing exam language against real-world language use
4. **How does corpus research distinguish proficiency levels?** (A) Analyzing features like lexical bundles · (B) Word count alone · (C) Handwriting · (D) Comparing exam fees
5. **What challenge followed Austria's 2009 school-leaving exam reform?** (A) Accents · (B) Public speaking · (C) Brand-new grammar · (D) Teaching new genres like emails, blogs, and reports
6. **How did the IELTS reading teacher tackle unknown vocabulary?** (A) Translating every word · (B) Building a small IELTS corpus and wordlist · (C) Speed-reading only · (D) Deleting hard words

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. **B** · 2. **A** · 3. **D** · 4. **A** · 5. **D** · 6. **B**

&lt;/details&gt;

### Discussion Prompt

How could you use corpus techniques (TLU profiling, learner wordlists, `#LancsBox X: Wizard`, or DDL) to improve exam preparation or evaluation in your own teaching, learning, or NLP work?

## 6. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Deep Mapping / Corpus GIS** | Layering text concordances and place names onto geographic maps to study spatial history/literature. |
| **Lexical Bundle** | A frequent, recurring multi-word sequence (e.g., *on the other hand*) tied to register and proficiency. |
| **MDA (Multi-Dimensional Analysis)** | Biber's factor-analysis method grouping dozens of linguistic features into major register dimensions. |
| **Smallwords (Discourse Markers)** | Short spoken words (*well, oh, actually, anyway*) that manage conversation flow and speaker stance. |
| **TLU Domain** | *Target Language Use* domain—the real-world setting a language test aims to represent. |
| **Washback** | The positive or negative effect a language exam has on classroom teaching and student learning. |

## 7. Further Reading & Useful Links

- **Core Readings:** Brezina & Gablasova (2015), [New General Service List](https://www.google.com/search?q=http%3A%2F%2Fapplij.oxfordjournals.org%2Fcontent%2Fearly%2F2013%2F08%2F25%2Fapplin.amt018%2Fsuppl%2FDC1), *Applied Linguistics*; Gablasova et al. (2024), [Epistemic stance in Aptis](https://www.google.com/search?q=https%3A%2F%2Fwww.jbe-platform.com%2Fcontent%2Fjournals%2F10.1075%2Fijlcr.00044.gab), *IJLCR*; Brunfaut (2023), [Future of language testing](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.1177%2F02655322221127896), *Language Testing*; Pill et al. (2024), [Language testing curriculum](https://www.google.com/search?q=https%3A%2F%2Fwww.cambridgeenglish.org%2FImages%2F717470-silt-volume-55.pdf); Staples et al. (2013); Kilgarriff (1997), *I don't believe in word senses*; Gregory & Hardie (2011).
- **Optional Talks & Links:** [Alistair Baron — Early Modern Spelling](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fbaron-wk6%2Findex.htm) | [Ian Gregory — Corpus GIS](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fgregory-wk6%2Findex.htm) | [Amanda Potts — Diachronic Corpora](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fpotts-wk6%2Findex.htm) | [Michael Rundell](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Frundell-wk6%2Findex.htm) | [Adam Kilgarriff](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fkilgarriff-wk6%2Findex.htm) | [EEBO-TCP](https://www.google.com/search?q=https%3A%2F%2Fquod.lib.umich.edu%2Fe%2Feebogroup%2F)
