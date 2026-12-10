# Corpus Linguistics: Theory, Methods, and Applications

> **Format:** Self-paced 8-week practical course + planned complementary modules  
> **Core Curriculum Adapted From:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))  
> **Level:** Beginner-friendly (designed for students in Linguistics, NLP & Data Science)

Welcome! This repository is a practical, beginner-friendly guide to **corpus linguistics**—the empirical study of real-world language using large, principled collections of texts (*corpora*).

Right now, the repository centers on a complete **8-week hands-on course** (*Corpus Linguistics and New Technologies: Data, Language, Society*) that takes you from your very first concordance search to statistical collocation networks, discourse analysis, corpus building, sociolinguistics, language testing, learner corpora, and spoken variation. Every week is written in plain English and connects traditional corpus methods directly to modern **Natural Language Processing (NLP)**, **Data Science**, and **Large Language Models (LLMs)**.

At the end of this README, you will also find the **Planned Complementary Updates**—a four-part roadmap of additional modules (covering Python text pipelines, web scraping, RegEx, stylometry, forensic linguistics, and LLMs in depth) that will be added to expand the repository beyond the 8-week course.

## Intended Audience

This repository is built for **students, researchers, and practitioners** who want both the conceptual foundations of corpus linguistics and the practical skills to apply it—no prior coding or advanced statistics background required. It is designed to be followed **sequentially from Week 1 to Week 8**, though every weekly guide can also stand alone as a quick reference.

## 8-Week Course Curriculum

| Week | Module & Link | Core Topics | Tools & Key Corpora |
| :--- | :--- | :--- | :--- |
| **Week 1** | [Foundations of Corpus Linguistics, Concordances, Frequency \& AI](https://www.google.com/search?q=.%2Fweek1_readme.md) | What counts as a corpus, KWIC concordances, semantic prosody, frequency, dispersion, Zipf's Law, corpus tools vs. LLMs, statistical basics | `#LancsBox X`, BNC, *The Times* archive |
| **Week 2** | [Collocations, Keywords, Language Change \& Corpus Statistics](https://www.google.com/search?q=.%2Fweek2_readme.md) | Collocation, four levels of co-occurrence, keywords, lock words, language change, association measures (MI, LL, Delta P), collocation networks | `#LancsBox X` (`GraphColl`), BE06, Brown/LOB family |
| **Week 3** | [Discourse Analysis, Dispersion \& Keywords in Practice](https://www.google.com/search?q=.%2Fweek3_readme.md) | Corpus-assisted (Critical) Discourse Analysis, RASIM UK press case study (1996–2005), *The 9/11 Effect* (1998–2009), dispersion metrics & key clusters | `#LancsBox X` (`Words`), RASIM corpus, BNC |
| **Week 4** | [Building Corpora — Design, Transcription, Annotation, XML \& Research Evaluation](https://www.google.com/search?q=.%2Fweek4_readme.md) | Sampling & representativeness, spoken transcription, 2D learner error tagging, semantic tagging (USAS / `PyMUSAS`), Modest XML, historical normalization (VARD 2), essay evaluation | `#LancsBox X` (DIY corpora), BNC2014, TLC, Guangwai-Lancaster |
| **Week 5** | [Sociolinguistics, Language Variation \& Online Corpus Tools](https://www.google.com/search?q=.%2Fweek5_readme.md) | Spoken variation across gender, age, class, region & time; dialect features; language attitudes; server-side querying | `BNClab`, `CQPweb`, Spoken BNC1994 & BNC2014 |
| **Week 6** | [Corpora in Language Testing, Batch R Pipelines \& Digital Humanities](https://www.google.com/search?q=.%2Fweek6_readme.md) | Corpora in language assessment (TOEFL, Pearson, Trinity, Aptis), spoken "smallwords", batch queries & built-in R scripts, COBUILD lexicography, GIS & historical science | `#LancsBox X: Wizard` (R pipelines), Aptis Corpus |
| **Week 7** | [Learner Corpora, Data-Driven Learning \& Collocations in CQPweb](https://www.google.com/search?q=.%2Fweek7_readme.md) | Second-language (L2) acquisition patterns, corpus-based teaching materials, Data-Driven Learning (DDL), positional collocation analysis (`utterly` vs. `perfectly`) | `TLC Hub`, `CQPweb`, Trinity Lancaster Corpus (4.1M words) |
| **Week 8** | [Spoken Corpora, Bad Language Words, BNC64, CQPweb Keywords \& Course Wrap-Up](https://www.google.com/search?q=.%2Fweek8_readme.md) | Sociolinguistic study of Bad Language Words (BLWs), group averages vs. individual speaker variation, CQPweb frequency lists/keywords/keytags, course capstone | `BNC64`, `CQPweb`, Spoken BNC |

## How Each Weekly Guide Is Structured

Every weekly README follows the same beginner-friendly layout so you always know what to expect:

- **What You'll Learn & Quick Warm-Up:** Clear learning objectives and a short intuition-building exercise before diving into technical terms.
- **Plain-English Core Concepts & NLP Takeaways:** Accessible explanations paired with scannable tables and **Practical & NLP Takeaway** callouts linking linguistic methods to modern data science.
- **Hands-On Lab:** Step-by-step software walkthroughs and worksheets with collapsible `<details>` answer keys so you can test yourself first.
- **Perspectives from the Field:** Curated insights from leading corpus linguists, lexicographers, and digital humanities researchers.
- **Check Your Understanding, Quick Glossary & Further Reading:** Self-check quizzes, discussion prompts, plain-language definitions, and key academic citations.

## Tools & Platforms Used in the Course

All core software and web platforms used across Weeks 1–8 are free for educational use:

- **`#LancsBox X`** (Weeks 1–4, 6): Desktop corpus analysis tool for concordances (`KWIC`), frequency & dispersion (`Words`), collocation networks (`GraphColl`), DIY corpus creation, and automated R pipelines (`Wizard`). Download from [lancsbox.lancs.ac.uk](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Flancsbox%2F).
- **`BNClab`** (Week 5): Free web interface for comparing Spoken BNC1994 and Spoken BNC2014 across demographic groups at [corpora.lancs.ac.uk/bnclab](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnclab).
- **`CQPweb`** (Weeks 5, 7, 8): Server-side corpus query system for searching large annotated corpora, running collocation statistics, and generating keywords and keytags at [cqpweb.lancs.ac.uk](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F).
- **`TLC Hub`** (Week 7): Web platform for exploring the spoken Trinity Lancaster Corpus of L2 English (access details included in Week 7).
- **`BNC64`** (Week 8): Interactive tool for exploring individual speaker variation vs. group averages in spoken British English at [corpora.lancs.ac.uk/bnc64](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F).

## What You Will Be Able to Do After Week 8

By completing the 8-week curriculum, you will be able to:

- Run transparent, reproducible language searches (concordances, frequencies, dispersion, collocations, and keywords) and interpret statistical association measures without falling into common sampling traps.
- Combine quantitative corpus patterns with qualitative close reading to investigate media bias, social attitudes, historical shifts, and spoken variation.
- Design, transcribe, annotate, and structure a small corpus using Modest XML, and critically evaluate corpus-based research claims.
- Apply corpus evidence to language testing, Data-Driven Learning (DDL), and second-language research—and articulate where corpus linguistics complements modern NLP and LLMs.

## Future Complementary Repository Updates (Roadmap)

The 8-week Lancaster course above provides the core practical foundation. Future updates to this repository will add standalone, complementary modules organized into **four parts**—expanding further into theoretical debates, programmatic corpus construction (scraping, RegEx, Python preprocessing, annotation pipelines), broader digital humanities and industry applications, and dedicated deep dives on corpus linguistics in the age of LLMs.

### Part 1 — Theoretical Foundations

The conceptual backbone of the field, providing the vocabulary and debates that underpin all the practical work that follows.

- **1. Defining Corpus Linguistics**
  - 1.1 What Counts as a Corpus
  - 1.2 Core Principles and Assumptions
- **2. Key Concepts**
  - 2.1 Representativeness and Balance
  - 2.2 Sampling and Size
  - 2.3 Annotation Schemes and Standards
- **3. Theoretical Debates**
  - 3.1 Corpus-Based vs. Corpus-Driven Approaches
  - 3.2 Quantitative vs. Qualitative Traditions
  - 3.3 Critiques and Limitations

### Part 2 — Corpus Construction

The hands-on pipeline of building and analyzing a corpus in the order you would actually do it: *collect → clean → enrich → construct/store → analyze*.

- **1. Data Collection**
  - 1.1 Web Scraping & Crawling
  - 1.2 Working with Existing Corpora and Datasets
- **2. Text Preparation**
  - 2.1 RegEx for Pattern Matching and Extraction
  - 2.2 Text Preprocessing (tokenization, normalization, stop-word removal)
- **3. Annotation & Tagging**
  - 3.1 Part-of-Speech Tagging
  - 3.2 Lemmatization and Stemming
  - 3.3 Additional Annotation Layers (parsing, NER, semantic tags)
- **4. Corpus Construction & Management**
  - 4.1 Designing a Purpose-Built Corpus
  - 4.2 Compilation, Documentation, and Metadata
  - 4.3 Storage, Formats, and Management
- **5. Text Analytics**
  - 5.1 Frequency and Distribution
  - 5.2 Concordance and Collocation
  - 5.3 Keyword and Comparative Analysis

### Part 3 — Applications in Digital Humanities and Society

How corpus methods are applied beyond the classroom, in research and in the wider world.

- **1. Digital Humanities**
  - 1.1 Literary and Historical Text Analysis
  - 1.2 Stylometry and Authorship Attribution
  - 1.3 Cultural and Discourse Analysis
- **2. Language Teaching and Lexicography**
  - 2.1 Data-Driven Learning
  - 2.2 Dictionary and Reference Resource Building
- **3. Society and Industry**
  - 3.1 Media, Political, and Social Discourse
  - 3.2 Forensic and Legal Linguistics
  - 3.3 Commercial and Market Applications

### Part 4 — Corpus Linguistics, NLP, and LLMs

Where corpus linguistics meets computational linguistics and natural language processing—and why it still matters in the age of large language models.

- **1. Overlaps with Computational Linguistics and NLP**
  - 1.1 Shared Methods and Tooling
  - 1.2 Diverging Goals and Traditions
- **2. Corpus Linguistics in the Age of LLMs**
  - 2.1 What LLMs Change
  - 2.2 What Corpus Methods Still Offer
  - 2.3 Corpora as Training and Evaluation Data
- **3. Looking Forward**
  - 3.1 Hybrid and Complementary Approaches
  - 3.2 Open Challenges and Opportunities

## Credits & Attribution

The 8-week course materials (`week1_readme.md`–`week8_readme.md`) are adapted from the open corpus linguistics curriculum developed at **Lancaster University** and the **ESRC Centre for Corpus Approaches to Social Science (CASS)**, led by Prof. Vaclav Brezina, Prof. Tony McEnery, Dr. Andrew Hardie, Dr. Dana Gablasova, and Prof. Paul Rayson delivered by Microsoft EDX.
