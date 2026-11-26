# 📚 Corpus Linguistics: Method, Analysis, Interpretation (Week 1)

*Course delivered by Lancaster University (ESRC Centre for Corpus Approaches to Social Science — CASS)*

Welcome to the Week 1 repository module for **Corpus Linguistics and New Technologies: Data, Language, Society**. This introductory module establishes the theoretical, historical, and methodological foundations of corpus linguistics—guiding learners from foundational principles to empirical applications in public discourse analysis, sociolinguistics, healthcare, language learning, and language testing. We define what a corpus is, trace the discipline's evolution from 18th-century hand-compiled concordances and 1960s mainframe punch cards to modern billion-word datasets, examine core analytical lenses (**concordance**, **frequency**, **dispersion**, **Zipf's law**, and **semantic prosody**), evaluate the relationship between **corpus linguistics and generative AI/LLMs**, and walk through hands-on practical labs, worksheets, statistical research design, and community research in **`#LancsBox X`**.

---

## 📑 Table of Contents

1. [What is Corpus Linguistics? Definitions & Historical Milestones](#-1-what-is-corpus-linguistics-definitions--historical-milestones)
   * [1.1 Defining a Corpus](#11-defining-a-corpus)
   * [1.2 Historical Milestones: From Cruden's Bible to `#LancsBox X`](#12-historical-milestones-from-crudens-bible-to-lancsbox-x)
2. [Core Analytical Lenses: Concordance, Frequency, and Meaning](#-2-core-analytical-lenses-concordance-frequency-and-meaning)
   * [2.1 Concordances (KWIC), Semantic Prosody & Annotation](#21-concordances-kwic-semantic-prosody--annotation)
   * [2.2 Absolute Frequency, Relative Frequency, Dispersion & Zipf's Law](#22-absolute-frequency-relative-frequency-dispersion--zipfs-law)
   * [2.3 Search Precision: Simple, Wildcard, Smart, and CQL Queries](#23-search-precision-simple-wildcard-smart-and-cql-queries)
3. [Corpora and Artificial Intelligence (LLMs)](#-3-corpora-and-artificial-intelligence-llms)
   * [3.1 Theoretical Frameworks: Turing's Imitation Game vs. Searle's Chinese Room](#31-theoretical-frameworks-turings-imitation-game-vs-searles-chinese-room)
   * [3.2 Three Approaches to Language Modelling](#32-three-approaches-to-language-modelling)
   * [3.3 Empirical Tests: Why ChatGPT Cannot Replace Corpus Tools](#33-empirical-tests-why-chatgpt-cannot-replace-corpus-tools)
4. [Practical Lab: Getting Started & Using the `KWIC` Tool in `#LancsBox X`](#-4-practical-lab-getting-started--using-the-kwic-tool-in-lancsbox-x)
   * [4.1 Installation, Workspace Setup & Adding Corpora](#41-installation-workspace-setup--adding-corpora)
   * [4.2 Mastering the `KWIC` Tool & Summary Tables](#42-mastering-the-kwic-tool--summary-tables)
   * [4.3 Worksheet 1 Summary & CQL Reference Guide](#43-worksheet-1-summary--cql-reference-guide)
5. [Foundations of Corpus Statistics & Research Design (Brezina, 2018, Ch. 1)](#-5-foundations-of-corpus-statistics--research-design-brezina-2018-ch-1)
   * [5.1 Corpus Linguistics as a Scientific Method](#51-corpus-linguistics-as-a-scientific-method)
   * [5.2 Corpus Design, Sampling Frames, and Seven Types of Bias](#52-corpus-design-sampling-frames-and-seven-types-of-bias)
   * [5.3 Three Core Research Designs & The Four Dimensions of Analysis](#53-three-core-research-designs--the-four-dimensions-of-analysis)
   * [5.4 Case Study: Do Fiction Writers Use More Adjectives Than Academics?](#54-case-study-do-fiction-writers-use-more-adjectives-than-academics)
6. [Expert Conversations: Healthcare Discourse, Transcription & Lancaster Origins](#-6-expert-conversations-healthcare-discourse-transcription--lancaster-origins)
   * [6.1 Prof. Elena Semino: Healthcare Communication & The McGill Pain Questionnaire](#61-in-conversation-with-prof-elena-semino-healthcare-communication--the-mcgill-pain-questionnaire)
   * [6.2 Ruth Avon: The Art and Science of Spoken Corpus Transcription](#62-in-conversation-with-ruth-avon-the-art-and-science-of-spoken-corpus-transcription)
   * [6.3 Prof. Tony McEnery: Forty Years at Lancaster, Symbolic AI vs. Corpora, and CASS](#63-in-conversation-with-prof-tony-mcenery-forty-years-at-lancaster-symbolic-ai-vs-corpora-and-cass)
7. [Community Research Showcase, Troubleshooting FAQ & Study Pathways](#-7-community-research-showcase-troubleshooting-faq--study-pathways)
   * [7.1 Cohort Research Projects](#71-cohort-research-projects)
   * [7.2 Software & Methodology FAQ](#72-software--methodology-faq)
   * [7.3 Further Study at Lancaster University & Core References](#73-further-study-at-lancaster-university--core-references)

---

## 🏛️ 1. What is Corpus Linguistics? Definitions & Historical Milestones

*Based on Lectures 1.1, 1.5, & 1.24 by Prof. Vaclav Brezina*

### 1.1 Defining a Corpus

According to **McEnery, Xiao, and Tono (2006)** (and **Brezina & McEnery, 2020**), a **corpus** (plural: **corpora**) is:

> *"A collection of electronic, naturally occurring texts (written or spoken) which are selected to be representative of a particular language or language variety."*

This definition rests on **four essential criteria**:
1. **Electronic (Machine-Readable):** Stored digitally so specialized software can search, annotate, and quantify patterns across millions or billions of words.
2. **Naturally Occurring:** Captures authentic language produced in real-world social contexts (conversations, books, newspapers, web pages), rather than artificial sentences invented by a linguist or elicited in a lab.
3. **Selected (Sampled):** Because daily global language production runs into trillions of words, corpus builders sample systematically according to explicit design principles.
4. **Representative:** Designed to reflect the target language or language variety on a smaller scale.

---

### 1.2 Historical Milestones: From Cruden's Bible to `#LancsBox X`

*(Explore the interactive visual timeline at [lancsbox.lancs.ac.uk/history](https://lancsbox.lancs.ac.uk/history/))*

* **1737 — Alexander Cruden's *Complete Concordance to the Holy Scriptures*:**
  * In the pre-computational era, Scottish scholar Alexander Cruden manually indexed every word of the Bible—working **18 hours a day (7:00 AM to 1:00 AM) for a full year**. Modern corpus tools perform the same task on $100\text{ million}$ words in seconds.
* **1900s — Karl Pearson & Mechanical Calculating Machines:**
  * Statistician Karl Pearson used a mechanical *Brunsviga* calculator to lay the groundwork for correlation and statistical modeling still used in corpus linguistics today.
* **1964 — The Brown Corpus (American English):**
  * Compiled at Brown University (Providence, Rhode Island) by Nelson Francis and Henry Kučera ($1\text{ million}$ words across $500$ texts of $2,000$ words each), stored on **80-column mainframe punch cards**.
* **1970–1978 — The LOB Corpus & Computing at Lancaster:**
  * Six years after Lancaster University was founded (1964; Bailrigg House remains its oldest campus building), **Geoffrey Leech** initiated a British English counterpart to the Brown Corpus in 1970—the same year *computer* (singular/plural) appeared **$6,323$ times** in *The Times*, more than twice as often as UK Prime Minister Edward Heath ($>3,000$ mentions across $\approx 300$ articles) and over seven times more than Apollo 13 ($833$ mentions across $264$ articles).
  * Facing severe funding shortages and copyright negotiations across $\approx 500$ publishers, the project was rescued by **Stig Johansson** (Oslo) and **Knut Hofland** (Bergen), resulting in the $1\text{-million-word}$ **Lancaster-Oslo/Bergen (LOB) Corpus** in 1978.
* **1979 — Microfiche Concordances:**
  * LOB concordances were distributed and read on **microfiche readers**.
* **1994 — The Original British National Corpus (BNC1994):**
  * A $100\text{-million-word}$ corpus of late-20th-century British English ($90\%$ written, $10\%$ spoken), analyzed on desktop computers running the **SARA** software.
* **2014–2023+ — The BNC2014, Global Reference Corpora & `#LancsBox X`:**
  * Lancaster University compiled the **$100\text{-million-word}$ BNC2014** ($102\text{M}$ tokens in v2.0 across $88,171$ files), analyzed and visualized on standard laptops using **`#LancsBox X`** alongside landmark resources such as **London-Lund**, **COBUILD**, **ANC**, **COCA**, **ICE**, the **Wellington Corpus**, **Hansard** ($2\text{B}$ words, 1802–present), and **The Times Corpus** (1785–present; the year 1970 alone approaches $500\text{M}$ words).

---

## 🔬 2. Core Analytical Lenses: Concordance, Frequency, and Meaning

*Based on Lectures 1.5, 1.6, & 1.7 by Prof. Vaclav Brezina*

> *"If asked what is one benefit that corpora can provide and that cannot be provided by other means, I would reply 'information about frequency.'"* — **Geoffrey Leech**

> **Take-Home Message 1:** *Concordance and frequency are the two primary lenses of corpus linguistics—revealing a word's **meaning** and its **importance**.*

### 2.1 Concordances (KWIC), Semantic Prosody & Annotation

* **Concordance / KWIC (KeyWord In Context):** Displays every occurrence of a search term (**node**) aligned down a central column, flanked by its immediate **Left (L)** and **Right (R)** context.
* **Semantic Prosody (Louw, 1993; Sinclair):** The consistent evaluative aura (negative, neutral, or positive) a word or phrase acquires from the words that routinely surround it in context.
  * *Case Example (`sit through` in BNC2014):* Searching for the lemma `sit` (as a verb) followed by `through` within a single sentence (`[hw="sit" pos="V.*"] through within <s/>`) yields $148$ hits ($1.45\text{ pmw}$) across $128$ texts.
  * Inspecting the left and right context reveals a strong **negative semantic prosody**: people are *"forced to"*, *"have to"*, *"had to"* ($\approx 10\%$ of all hits), *"rather than"*, or *"bravely"* sit through *"10 hours of it"*, *"it again"*, *"a painful lecture"*, *"those meetings about nothing"*, *"a bad play"*, or *"this ... filth"*.
* **Qualitative Concordance Annotation in `#LancsBox X`:**
  1. Filter or draw a **random sample** of concordance lines (e.g., $10$ lines or a full subset).
  2. Define a custom qualitative coding scheme (e.g., `Evaluation`: 🔴 `Negative`, 🟡 `Neutral`, 🟢 `Positive`), removing unused default levels.
  3. Open the annotation view, inspect expanded context, and click single or multiple concordance lines to assign categories; `#LancsBox X` tabulates category frequencies automatically.

---

### 2.2 Absolute Frequency, Relative Frequency, Dispersion & Zipf's Law

> **Take-Home Message 2:** *Always report frequency using **both** absolute and relative values—and remember that **words are rare** (Zipf's Law).*

| Metric | Definition | Analytical Value |
| :--- | :--- | :--- |
| **Absolute (Raw) Frequency** | The exact count of hits/occurrences of a word or phrase in a corpus (e.g., $148$ hits for `sit through`). | Shows exact sample size of observed instances. |
| **Relative (Normalized) Frequency** | Frequency scaled to a standard basis (typically **per $1,000,000$ running words**), shown in parentheses in `#LancsBox X`. | Estimates occurrence probability and allows fair comparison across corpora or genres of different sizes. |
| **Dispersion / Distribution** | How an expression is spread across different texts, genres, and registers (e.g., $128$ texts out of $88,171$). | Distinguishes widespread usage from spikes concentrated in just a few texts. |

#### Relative Frequency Equation

$$\text{Relative Frequency} = \left( \frac{\text{Absolute Frequency}}{\text{Number of Tokens in Corpus}} \right) \times \text{Basis for Normalisation (e.g., } 1,000,000\text{)}$$

* *Example:* For `sit through` in the $102\text{-million-word}$ BNC2014:
  $$\text{rf}_{\text{per } 1\text{M}} = \left( \frac{148}{102,000,000} \right) \times 1,000,000 = 1.45\text{ per million words}$$

#### Zipf's Law (George Kingsley Zipf)
Detailed in *Statistics in Corpus Linguistics: A Practical Guide* (2018), **Zipf's Law** states that in any natural language corpus (regardless of size), word frequencies follow a steep hyperbolic power-law curve inversely proportional to rank:
* The **2nd** most frequent word occurs roughly **$\frac{1}{2}$** as often as the 1st.
* The **3rd** most frequent word occurs roughly **$\frac{1}{3}$** as often as the 1st (and the $n^{\text{th}}$ word roughly $\frac{1}{n}$ as often).
* *BNC2014 Illustration ($100\text{M}+$ words):*
  * Rank 1: `the` $\approx 6,041,234$ hits
  * Rank 2: `of` $\approx 3,042,376$ hits ($\approx \frac{1}{2}$ of `the`)
  * Rank 3: `and` $\approx 2,616,708$ hits
  * Lower down: `was` ($881,473$), high-frequency content words (`people` at $121,591$, `time`, `year`), followed by an enormous "long tail" of mid- and low-frequency words.
* **Implication:** Because grammatical function words monopolize the top of every frequency list and individual content words are rare, linguists require **large corpora** (millions or billions of words) to observe reliable patterns.

---

### 2.3 Search Precision: Simple, Wildcard, Smart, and CQL Queries

> **Take-Home Message 3:** *`#LancsBox X` supports four tiers of search precision (case-insensitive by default)—from simple words to full Corpus Query Language (CQL).*

| Search Tier | Syntax Examples | What It Retrieves |
| :--- | :--- | :--- |
| **1. Simple & Phrase** | `love` / `new zealand` / `I love going` | Case-insensitive exact word forms or multi-word expressions. |
| **2. Wildcards** | `research*` / `new*` / `*ment` | `*` matches zero or more characters (`research, researches, researcher, researching`; `new, newspaper`; nouns ending in `-ment`). |
| **3. Smart Searches (ALL CAPS)** | `PASSIVE` / `TIME` / `FOOD` / `ADJECTIVE NOUN VERB` / `ADJECTIVE research` | Pre-built syntactic and USAS semantic queries (`PASSIVE` matches *be* + $0\text{–}3$ adverbs + past participle; `TIME` / `FOOD` match semantic fields). |
| **4. Corpus Query Language (CQL)** | `[word="new" & pos="J.*"]`<br>`[sem="E2.*"]`<br>`[hw="sit" pos="V.*"] through within <s/>` | Token-level attribute queries enclosed in square brackets `[ ]` using regular expressions (`hw` = headword/lemma, `pos` = CLAWS7 POS tag, `sem` = USAS semantic tag, `within <s/>` = sentence boundary constraint). |

---

## 🤖 3. Corpora and Artificial Intelligence (LLMs)

*Based on Lecture 1.8, Kilgarriff (2007), & Brezina, V. (2025), "Corpus linguistics and AI: #LancsBox X in the context of emerging technologies", International Journal of Language Studies, 19(2), 75–90.*

> **Final Message:** *Corpus linguistics remains essential. AI and Large Language Models (LLMs) are valuable tools that **complement, not replace**, corpus analysis—because **transparency, replicability, and critical evaluation** remain crucial.*

### 3.1 Theoretical Frameworks: Turing's Imitation Game vs. Searle's Chinese Room

Echoing Adam Kilgarriff's (2007) warning that *"Googleology is bad science"*, Brezina (2025) cautions against delegating analytical agency to a single black-box tool (*"ChatGPT-ology is bad science"*) by contrasting two foundational thought experiments:
1. **Alan Turing's Imitation Game (1950):** Argues for *functional equivalence*—if a human interrogator cannot distinguish a machine's text responses from a human's, the machine passes the test of intelligent interaction.
2. **John Searle's Chinese Room Argument (1980):** A person who knows no Chinese sits inside a closed room matching incoming Chinese symbols to outgoing Chinese symbols using an English rulebook. To outsiders, the room appears to "understand" Chinese, yet inside there is **pure syntactic symbol manipulation (`0`s and `1`s) without semantic understanding**.
3. **The Extreme Chinese Room (Computer-to-Computer Loop):** When human readers and writers are engineered out entirely—with AI models generating synthetic text (projected to account for $60\%\text{–}90\%$ of web text) and future LLMs training recursively on AI-generated outputs (risking **model collapse**, Shumailov et al., 2024)—**form is severed from social meaning**. True meaning is grounded in human social interaction (*Wittgenstein's language games*).

---

### 3.2 Three Approaches to Language Modelling

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 1. Linguistically Simple Form-Matching (e.g., Basic Sentiment Dictionaries)│
│    • Counts positive/negative words out of context.                        │
│    • Fails on negation, sarcasm, and reported speech.                      │
├────────────────────────────────────────────────────────────────────────────┤
│ 2. Complex Machine Learning / LLMs (e.g., ChatGPT)                         │
│    • Indeterministic "black-box" models: outputs depend heavily on prompt  │
│      phrasing, cannot be transparently traced to exact sources, and are    │
│      not strictly replicable.                                              │
├────────────────────────────────────────────────────────────────────────────┤
│ 3. Corpus Linguistics (#LancsBox X — Computer-Aided Human Analysis)        │
│    • Transparent, replicable empirical evidence interpreted within its     │
│      full functional, social, and discourse context by a human analyst.    │
└────────────────────────────────────────────────────────────────────────────┘
```

#### The `"good"` Context Illustration
Imagine a document containing four occurrences of the adjective `good`:
1. *"'This is **good**,' said the Mad Hatter."*
2. *"I cannot say that this would be **good**."*
3. *"Many claim that this is **good**; I don't agree with them."*
4. *"**Good**? That's a laugh!"*

* **Simple Sentiment Analysis:** Sees $4\times \text{good}$ $\rightarrow$ falsely classifies the text as **Positive**.
* **ChatGPT (Non-Deterministic):** Initially classifies *"‘This is good,’ said the Mad Hatter"* as positive, then completely reverses its answer to negative/ironic when nudged by the user.
* **Corpus Concordancing:** Inspecting all four lines in context immediately reveals that $4\times \text{good} =$ **strongly Negative**.

---

### 3.3 Empirical Tests: Why ChatGPT Cannot Replace Corpus Tools

| Benchmark Test | ChatGPT Output | Empirical Corpus Reality (`#LancsBox X` / BNC2014 / Web) |
| :--- | :--- | :--- |
| **1. Relative Frequency Comparison:**<br>*"How frequent is `people` per million words, and is it more frequent than `time`?"* | Confidently cites BNC1994, BNC2014, and COCA, claiming `people` ($\approx 2,500\text{ pmw}$) is slightly more frequent than `time` ($\approx 2,400\text{ pmw}$) in BNC2014. | **Hallucinated / Far Off:** In BNC2014 ($102\text{M}$ words), `time` occurs **$164,614$ times ($1,609.05\text{ pmw}$)** and `people` occurs **$125,080$ times ($1,222.62\text{ pmw}$)**—`time` is substantially more frequent! |
| **2. Collocational Reality Check:**<br>*"What does `education and courage` mean / is it a real collocation?"* | Defines both words, invents philosophical interpretations, and generates a motto-like quote as if it were an established English phrase. | **Non-Collocational Foil:** Appears **$0$ times ($0\text{ pmw}$)** across all $88,171$ texts of the BNC2014 and only $\approx 26$ accidental/punctuated hits on the entire Google web index. *(From Brezina & Gablasova, 2024, Frequency Dictionary of Multi-Word Expressions)* |

---

## 💻 4. Practical Lab: Getting Started & Using the `KWIC` Tool in `#LancsBox X`

*Based on Tutorials 1.11 & 1.12 by Prof. Vaclav Brezina*

### 4.1 Installation, Workspace Setup & Adding Corpora

1. **Download:** Visit **[lancsbox.lancs.ac.uk](https://lancsbox.lancs.ac.uk)** (auto-selects free installers for Windows, macOS, and Linux, alongside manuals, tutorial videos, exercises, and the helpdesk).
2. **Multi-Window Workspace:**
   * Launches with the **KWIC** tool and a pre-installed example corpus.
   * Combine windows for **KWIC**, **Text**, **GraphColl**, and **Words** simultaneously; hold `Ctrl` (or `Cmd`) + Click multiple tool tabs to highlight and search across all active tools at once.
3. **Three Ways to Add Corpora:**
   * **Corpus Hub:** One-click download of major tagged corpora (e.g., *BNC2014 v.2 CLAWS7*, *Hansard Corpus*).
   * **Load Your Own Data:** Select local `.txt`/`.xml` files, name the corpus, pick the language, and enable grammatical (POS), headword, syntactic, and semantic annotation.
   * **Built-in Web Scraper:** Enter corpus name, language, seed URLs, maximum websites to scrape, and external link crawl depth, then click **Create corpus**.

---

### 4.2 Mastering the `KWIC` Tool & Summary Tables

*(Worked example searching `study` in BNC2014 v2.0)*

* **Basic Summary Metrics & Hover Preview:**
  * **Absolute Frequency:** **$32,530$ hits**; **Relative Frequency:** **$317.97\text{ pmw}$**; **Text Distribution:** **$6,177 / 88,171$ texts** (displayed in random order by default).
  * Hover over any concordance line for a copy-pasteable expanded paragraph context (`Ctrl+C` / `Cmd+C`), or open the **Text** tool for full-text inspection.
* **Sorting & Context Filtering:**
  * Click **Left** (surfacing *a study, another study, case study*) or **Right** (*study and, study at, study by, study conducted*) to sort alphabetically by immediate context.
  * **Column Filters:** Hover over the **Right** header $\rightarrow$ click **Filter** $\rightarrow$ set span `R1` to `R5` (1 to 5 words right) $\rightarrow$ type `participants` $\rightarrow$ click **Apply**. Isolates **$382$ hits ($3.73\text{ pmw}$)** across **$240$ texts**.
* **Displaying Linguistic Annotation (`Detail` Menu):**
  * Open **Detail** in the top menu and toggle on `pos` (`study_NN1`, singular noun) and `sem` (`P1` = Education).
* **Metadata Columns & Filtering (`Genre` and `Date`):**
  * Add `genre` and `date` columns from corpus metadata to sort or filter:
    * **Filter by Genre:** *Informal speech* yields **$487$ hits ($44.15\text{ pmw}$)** (well below the $317.97\text{ pmw}$ average), whereas *Academic prose* reaches **$1,298.97\text{ pmw}$** (over $4\times$ the corpus average).
    * **Filter by Date:** Use the date picker (e.g., `2017-01-01` to `2020`) to isolate recent usage (**$2,398$ hits**).
* **Summary Table (Top-Right Icon):**
  * Automatically quantifies recurring **left/right $n$-gram chunks** and metadata (copyable via `Ctrl+C` / `Cmd+C`):
    * *Left Context Chunks:* `the`, `this` (1-word); `in this`, `in the`, `of the`, `the present`, `the current` (2-word); `in the present`, `in the current`, `used in this`, `aim of this`, `according to a`, `results of this` (3-word).
    * *Right Context Chunks:* `of`, `the`, `was`, `in` (1-word); `of the`, `was found`, `that in`, `published in`, `showed that` (2-word); `published in the`, `was approved by`, `has shown that`, `is the first`, `was to investigate`, `was to determine` (3-word).
    * *Genre Breakdown:* Automatically ranks genres by relative frequency, showing `study` peaks in *Academic prose*, followed by *Magazines* and *Newspapers*, and is rarest in *Informal speech* and *Written-to-be-spoken*.

---

### 4.3 Worksheet 1 Summary & CQL Reference Guide

*Based on Documents 13 & 14 (`Worksheet_1.pdf` & `Worksheet_1_answers.pdf` — BNC2014 2.0 CLAWS7)*

#### Task 1 & Task 3 Reference Results (BNC2014 2.0)

| Query / Filter | Relative Freq. (per 1M) | Texts (out of 88,171) |
| :--- | :---: | :---: |
| `research` | $308.39$ | $7,809$ |
| `research*` | $375.81$ | $8,702$ |
| `research and *` | $23.34$ | $1,480$ |
| `*ment` | $3,584.55$ | $49,023$ |
| `ADJECTIVE research` | $89.02$ | $3,375$ |
| `FOOD` *(semantic smart search)* | $5,023.35$ | $38,518$ |
| `SWEARWORDS` *(semantic smart search)* | $813.88$ | $8,565$ |
| `[hw="walk"]` *(all lemmas: noun + verb)* | $303.44$ | $8,278$ |
| `[hw="walk" pos="V.*"]` *(verb lemma only)* | $254.42$ | $7,213$ |
| `new` + Filter `york` `[anywhere RIGHT]` | $68.63$ ($7,021$ hits) | $3,655$ |
| `old` + Filter `f*` `[in R1 position]` | $29.33$ ($3,001$ hits) | $2,048$ |
| `time` + Filter `this` `[L1]` & `was` `[R2]` | $4.48$ ($458$ hits) | $394$ |

#### Task 2: Testing Intuitions on Phrasal Verbs (`carry` + Particle)
* Searching `[hw="carry" pos="V.*"] PARTICLE` reveals $12$ particles: *about, along, around, back, down, in, off, on, out, over, round, through, up*.
* **Most frequent particle:** **`carry out`** ($6,690$ hits across $3,786$ texts), followed by **`carry on`** ($3,461$ hits across $2,300$ texts), whereas `carry round` ($21$) and `carry about` ($28$) are rare.
* Searching `[hw="carry" pos="V.*"] out NOUN` reveals typical objects: *work, tests, surgery, routine, research, projects, interviews, attacks, maintenance, investigations, analysis, improvements*.

#### Task 4: Essential CQL Syntax Cheatsheet

| Research Goal | CQL Query |
| :--- | :--- |
| `"English"` as a Noun (`N.*`) | `[word="English" pos="N.*"]` |
| `"English"` as an Adjective (`J.*`) | `[word="English" pos="J.*"]` |
| Any noun starting with the letter `z` | `[word="z.*" pos="N.*"]` |
| `"English"` (Adj) + plural common noun (`NN2`) | `[word="English" pos="J.*"] [pos="NN2"]` |
| `"English"` (Noun) immediately after a full stop | `/punc="\."/ [word="English" pos="N.*"]` |
| Passive with $0\text{–}3$ adverbs in between | `[pos="VB.*"] [pos="R.*"]{0,3} [pos="V.N"]` |
| Spoken passive allowing `er`/`erm` hesitations | `[pos="VB.*"] [word="er\|erm"]{0,3} [pos="R.*"]{0,3} [pos="V.N"]` |

---

## 📊 5. Foundations of Corpus Statistics & Research Design (Brezina, 2018, Ch. 1)

*Based on Reading 17: Brezina, V. (2018), Statistics in Corpus Linguistics: A Practical Guide, Chapter 1, Cambridge University Press.*

### 5.1 Corpus Linguistics as a Scientific Method

* **Falsifiability & Empirical Evidence (Karl Popper):** Scientific claims about language must be testable against systematically collected empirical data and capable of being falsified (unlike purely introspective claims or poetic metaphors).
* **Transparency & Replicability:** Researchers must document their corpora and methods openly so follow-up studies can verify or challenge results (avoiding "black-box" proprietary corpora locked behind corporate walls).
* **Descriptive vs. Inferential Statistics:**
  * *Descriptive Statistics:* Summarizes a dataset using central tendency (**Mean**, **Median**, **20% Trimmed Mean**) and spread (**Range**, **Interquartile Range [IQR]**, **Standard Deviation [SD]**). Note: linguistic frequency distributions are typically **positively skewed**, making the **median** and **IQR** far more robust to extreme **outliers** (or data-entry **rogue values**) than the mean.
  * *Inferential Statistics:* Tests whether patterns observed in a corpus **sample** generalize to the wider **population** via Null-Hypothesis Significance Testing (**NHST**, $p < 0.05$) and **$95\%$ Confidence Intervals (CIs)**.

---

### 5.2 Corpus Design, Sampling Frames, and Seven Types of Bias

Because true random sampling of all human language is impossible, builders use a stratified **sampling frame** (such as the **Brown Family Sampling Frame**: $500$ text samples of $2,000$ words each across $15$ genre categories `A–R` $= 1\text{M}$ words) while guarding against **seven major biases**:

1. **Text Sample Bias:** Sampling only beginnings or endings of texts overrepresents introductory or concluding formulas (e.g., *in sum, to conclude*).
2. **Topic Bias (The "Whelk Problem"):** Including too many texts on a single niche topic artificially inflates topic-specific words in small corpora.
3. **Non-Coverage Bias:** Over-relying on visible, published texts while ignoring private letters, emails, or casual speech.
4. **Traditional Text Type Bias:** Relying solely on 1960s print categories while omitting emerging digital registers (blogs, tweets, forums).
5. **Legal Considerations Bias:** Restricting selection purely to out-of-copyright or Creative Commons texts.
6. **Practicality Bias:** Over-sampling texts simply because they are easy to scrape or download.
7. **Self-Selection Bias:** Relying purely on voluntary contributors (e.g., only highly motivated students submitting essays).

> **Crucial Principle on Corpus Size & Data Sparsity:** Unless a corpus captures the entire population (e.g., the complete works of Shakespeare), **absence of evidence is not evidence of absence**. Rare words (like *uninhabitably*, which occurs $0$ times in BE06 and BNC1994, and only $4$ times in the $20\text{-billion-word}$ *EnTenTen13*) require massive corpora.

---

### 5.3 Three Core Research Designs & The Four Dimensions of Analysis

1. **Three Research Designs (Data Shapes):**
   * **Whole Corpus Design:** Compares aggregate frequencies across entire corpora or large sub-corpora.
   * **Individual Text/Speaker Design:** Each row in the spreadsheet is an individual text or speaker, enabling distribution/dispersion modeling (boxplots, $t$-tests, ANOVA).
   * **Linguistic Feature Design:** Each row is a single concordance token coded for contextual variables (e.g., short passive vs. long `by`-passive across speech vs. writing).
2. **Four Separate Dimensions of Corpus Analysis:**
   1. **Data Exploration:** What are the main tendencies? (*Boxplots, scatterplots, means, medians, SDs*).
   2. **Inferential Statistics:** Do we have enough evidence against $H_0$? (*$p$-values, $95\%$ CIs*).
   3. **Effect Size:** How large is the difference in standardized terms? (*Pearson's $r$: $0.1 = \text{small}$, $0.3 = \text{medium}$, $0.5 = \text{large}$; or Cohen's $d$*).
   4. **Linguistic / Social Interpretation:** Is the difference meaningful in linguistic and social reality?

---

### 5.4 Case Study: Do Fiction Writers Use More Adjectives Than Academics?

* **Hypothesis ($H_1$):** A novelist claims academic writing is dry because academics use fewer adjectives than fiction writers.
* **Data:** BNC Academic sub-corpus ($501$ texts, $15.62\text{M}$ words) vs. BNC Fiction sub-corpus ($432$ texts, $16.08\text{M}$ words).
* **Findings:**
  * Boxplots, non-overlapping $95\%$ CIs, and an independent samples $t$-test ($t(714.67) = -26.78, p < .001$) **falsify $H_1$ in the opposite direction** with a **large effect size ($r = .708$)**.
  * Academic writers use an average of **$857$ adjectives per $10,000$ words**, compared to **$575$ per $10,000$ words** in fiction—over $280$ more adjectives per $10,000$ words! (Fiction writers are also much more homogeneous in their adjective rates, whereas academic prose spans a wider range).

---

## 🎙️ 6. Expert Conversations: Healthcare Discourse, Transcription & Lancaster Origins

### 6.1 In Conversation with Prof. Elena Semino: Healthcare Communication & The McGill Pain Questionnaire

*Based on Video 1.20 — Prof. Vaclav Brezina interviews Prof. Elena Semino (Director of CASS, Lancaster University)*

* **Sensitive & Stigmatized Communication:**
  * Semino's research spans healthcare communication, metaphors of illness (e.g., cancer patients' online forums and end-of-life care), and stylistic analyses of narratives featuring neurodivergent or stigmatized protagonists (autism spectrum disorder, schizophrenia).
* **Case Study: Auditing the McGill Pain Questionnaire with the $2\text{-Billion-Word}$ Oxford English Corpus:**
  * The **McGill Pain Questionnaire** (created in the 1970s) asks chronic pain patients to select from **$78$ pain descriptors** grouped into $20$ categories intended to measure **pain intensity**.
  * Analyzing all $78$ words in the $2\text{B}$-word Oxford English Corpus revealed two major linguistic flaws:
    1. **Extreme Frequency Disparities:** Everyday words like `hot` and `cold` appear hundreds of thousands of times, whereas obscure words like `rasping`, `taut`, or `lancinating` are virtually unknown to ordinary patients.
    2. **Collocational Interference:** Within intensity groups, patients overwhelmingly select whichever word collocates most strongly with `pain` in everyday English (e.g., `sharp` or `throbbing`) regardless of whether it represents the mildest or most severe intensity level—distorting intensity diagnosis.
  * **Impact:** Provides empirical evidence to advise clinicians on the questionnaire's limits and design new, corpus-informed diagnostic tools.
* **Bridging Quantitative & Qualitative Medical Research:** Corpus linguistics bridges the divide in medicine between quantitative **Randomized Controlled Trials (RCTs)** and qualitative **patient narrative studies**, while supporting diverse CASS projects (media representations of obesity, first-person psychosis accounts, L2 exam corpora, Shakespeare's lexicon—showing `incarnadine` already existed as an adjective before Shakespeare converted it into a verb in *Macbeth*—corporate financial reporting, and EEG studies of collocation processing in the brain).

---

### 6.2 Ruth Avon: The Art and Science of Spoken Corpus Transcription

*Based on Video 1.21 — Prof. Vaclav Brezina interviews Ruth Avon (Senior Audio Transcriber, CASS)*

* **The "Rounds" Workflow (8–12 Hours per 1 Hour of Audio):**
  1. **Round 1 (First Draft — *What* is said):** Create file IDs matching the audio and transcribe as rapidly as possible without pausing excessively, tuning into speaker accents, fillers, and topic context.
  2. **Round 2 (Detailed Linguistic Pass — *How* it is said):** Re-listen carefully while strictly applying the **Lancaster Spoken Language Transcription Guidelines**—resolving unclear speech, distinguishing a possessive `'s` from a false start, marking overlapping speech, contractions, foreign words, pauses, and inserting timestamps.
  3. **Round 3 (Visual & Structural Audit):** Scan the transcript visually to ensure every opened bracket is closed, timestamps align, and speed-typing errors (such as typing a semicolon `;` instead of a colon `:` in speaker tags `E:` / `S:`) are eliminated so XML/corpus parsers do not break.
* **Practical Tools & Tips for Spoken Transcription:**
  * **Hardware & Software:** Use **Express Scribe** paired with a **three-pedal USB foot pedal** (Play, Fast-Forward, Rewind) and timestamp hotkeys; occasionally speeding playback up slightly can make slurred speech easier to parse than slowing it down.
  * **Maintain a Searchable Term Bank:** Keep a running reference glossary of recurring regional place names, cultural festivals, proper nouns, and dialect spellings for consistency across transcribers.
  * **Avoid "Expectation Bias":** Always transcribe *exactly what was uttered*, not a sound-alike or what you predict the speaker meant to say.

---

### 6.3 Prof. Tony McEnery: Forty Years at Lancaster, Symbolic AI vs. Corpora, and CASS

*Based on Video 1.22 — Prof. Vaclav Brezina interviews Prof. Tony McEnery (Lancaster University)*

* **From Law & Symbolic AI to Corpus Linguistics (1983–Present):**
  * Arrived at Lancaster in October 1983 (initially to study Law before switching to Linguistics under pragmatics pioneer **Jenny Thomas**, and teaching himself procedural programming on a **Sinclair QL**).
  * After an IT conversion MSc at Leicester, McEnery worked at Liverpool University building **Symbolic AI** expert systems for Social Security benefits—hand-coding brittle logical rules that broke whenever real human phrasing varied slightly.
  * **The 1987 Conversion Moment:** Browsing Parry's bookshop in Liverpool, McEnery discovered Garside, Leech, and Sampson's *The Computational Analysis of English* (1987), realizing that statistical corpus models achieved **$96\text{–}97\%$ accuracy** on unseen texts. Soon after, **Geoffrey Leech** conducted an impromptu "ambush interview" during a PhD supervision in Jenny Thomas's office and hired McEnery onto Lancaster's IBM treebank project.
* **Teaching Milestones & Public Research Leadership:**
  * In Autumn 1992, McEnery introduced Lancaster's first undergraduate corpus labs using the **Longman Mini Concordancer** ($30\text{k–}50\text{k}$ word limit, keyboard-driven menus), where student **Ilka Mindt** famously built a corpus of Noam Chomsky's writings to test Chomsky's own syntactic claims.
  * Later served as Director of Research at both the **AHRC** and **ESRC**, spearheading UK Doctoral Training Centres and demonstrating how corpus linguistics straddles the Humanities, Social Sciences, and Computing.
  * **Closing Principle:** *"We must never mistake reality for the model. If a linguistic or economic model clashes with empirical reality, reality isn't wrong—the model is."*

---

## 🌍 7. Community Research Showcase, Troubleshooting FAQ & Study Pathways

### 7.1 Cohort Research Projects

* **Social Media, Discourse & Representation:** Anti-migrant sentiment and hate speech in Libyan dialect Arabic on Facebook (`Al_Zwawi`); public conflation of *autistic meltdown* and *temper tantrum* (`ElizabethODonovan`); misogynistic language in film/TV transcripts (`Tibahaider123`); streaming platform feedback (`Yi970912`); and language around home, farm, and wild animals in conservation (`an_nguyenh54`).
* **Healthcare & Clinical Linguistics:** Multilingual (English, Urdu script/Romanised, Quranic Arabic) forum corpus on antenatal anxiety in Pakistan (`Faiza_0808`); perceptions and pain descriptions among Kerala nurses in the US (`renee5646`, `heyakate`); and Jeffersonian transcription of aphasic speech (`ElizabethODonovan`).
* **Education (TESOL/EAP) & AI:** Modal verbs in Japanese EFL textbooks vs. native corpora (`mariko_53`); learner corpora, Data-Driven Learning (DDL), and Academic Word List (AWL) collocations (`heyakate`, `QD_2504_SF4R`); and syntax/semantics of ChatGPT student responses (`xtiancuaderno`).
* **Dialectology, Historical & Workplace:** Generational vocabulary change in Hainanese (`YawTsek`); spoken Najdi Arabic noun phrase morphosyntax (`mfaalshahrani1`); German and Latin lexical similarities (`Marcos-Escobedo`); W.E.B. Du Bois political theory concordances (`RobertWms`); and corporate values across company websites vs. HR policies (`eloiseleeson-smith`).

---

### 7.2 Software & Methodology FAQ

* **Is `#LancsBox 6.0` the same as `#LancsBox X`?**
  * No; `#LancsBox X` is the newer release used throughout this course with updated CQL, Smart Searches, Corpus Hub, and Summary Tables.
* **Why did searching `carry` give different results in the activity?**
  * Typing `carry` only searches the exact word form *carry*. To include inflected forms (*carries, carried, carrying*), use lemma/headword search (`[hw="carry"]`) or Smart Search.
* **What does sorting by the `Node` column do?**
  * It sorts concordance lines alphabetically by the word form in the node position (useful when your query matches multiple word forms via wildcards, lemmas, or Smart Searches); if every node is identical, clicking `Node` resets/randomizes the order.
* **Where do I report OS/Java crashes or script rendering issues?**
  * For issues like Alpine Linux OpenJDK `libprism_es2.so` crashes, macOS installation blocks, or blank Arabic script lines in KWIC, use the helpdesk form at **[lancsbox.lancs.ac.uk](https://lancsbox.lancs.ac.uk)**.

---

### 7.3 Further Study at Lancaster University & Core References

#### Postgraduate Study Pathways (Video 1.23)
Lancaster University offers part-time, distance-learning postgraduate degrees in Corpus Linguistics (**1-year Postgraduate Certificate** and **2-year MA in Corpus Linguistics**). Learners who complete this MOOC qualify for a **£500 tuition fee discount** and direct credit exemption from the introductory module via the **MOOC Entry Route**.

#### Core References Cited in Week 1
* **Brezina, V. (2018).** *Statistics in Corpus Linguistics: A Practical Guide*. Cambridge University Press.
* **Brezina, V. (2025).** *Corpus linguistics and AI: #LancsBox X in the context of emerging technologies*. International Journal of Language Studies, 19(2), 75–90.
* **Brezina, V., & Gablasova, D. (2024).** *A Frequency Dictionary of Multi-Word Expressions in British English: Core Vocabulary and Exercises for Learners*. Routledge.
* **Brezina, V., & McEnery, T. (2020).** *Introduction to corpus linguistics*. In N. Tracy-Ventura & M. Paquot (Eds.), *The Routledge Handbook of Second Language Acquisition and Corpora* (pp. 11–22). Routledge.
* **Brezina, V., & Platt, W. (2024).** *#LancsBox X* [Software]. Lancaster University. [lancsbox.lancs.ac.uk](https://lancsbox.lancs.ac.uk)
* **Garside, R., Leech, G., & Sampson, G. (Eds.). (1987).** *The Computational Analysis of English: A Corpus-Based Approach*. Longman.
* **Kilgarriff, A. (2007).** *Last words: Googleology is bad science*. Computational Linguistics, 33(1), 147–151.
* **McEnery, T., & Brezina, V. (2022).** *Fundamental Principles of Corpus Linguistics*. Cambridge University Press.
* **McEnery, T., & Hardie, A. (2011).** *Corpus Linguistics: Method, Theory and Practice*. Cambridge University Press.
* **McEnery, T., Xiao, R., & Tono, Y. (2006).** *Corpus-Based Language Studies: An Advanced Resource Book*. Routledge.
* **Searle, J. R. (1980).** *Minds, brains, and programs*. Behavioral and Brain Sciences, 3(3), 417–424.
* **Shumailov, I., et al. (2024).** *AI models collapse when trained on recursively generated data*. Nature, 631(8022), 755–759.
* **Turing, A. M. (1950).** *Computing machinery and intelligence*. Mind, 59, 433–460.
