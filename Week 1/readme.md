# Week 1: Foundations of Corpus Linguistics, Frequency, Concordancing & AI

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)  
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://cass.lancs.ac.uk/))  
> **Lead Instructor:** Prof. Vaclav Brezina  
> **Target Audience:** Beginner to Intermediate (designed for MSc students in NLP & Computational Linguistics)

---

## Overview & Learning Objectives

Welcome to **Week 1** of this 8-week course on Corpus Linguistics. Long before the current wave of generative AI and Large Language Models (LLMs), corpus linguistics pioneered the computational analysis of millions—and now billions—of words of real-world language. For NLP and computational linguistics students, corpus linguistics provides the empirical, transparent, and linguistically grounded methodology that complements modern machine learning pipelines.

By the end of Week 1, you will be able to:

- Define what a **corpus** is and explain its four core criteria (*electronic*, *naturally occurring*, *selective*, *representative*).
- Trace the historical evolution of corpus linguistics from manual concordances and punch cards to modern billion-word corpora and `#LancsBox X`.
- Analyze word meaning and usage patterns using **KWIC (KeyWord In Context)** concordances and identify **semantic prosody**.
- Compute and report **absolute frequency**, **relative (normalized) frequency**, and **text dispersion**, and explain why **Zipf's law** drives data sparsity in NLP.
- Critically evaluate the strengths and limitations of **LLMs vs. corpus tools** using empirical evidence, replicability, and transparency.
- Install and run **`#LancsBox X`** to execute simple, wildcard, smart, and **Corpus Query Language (CQL)** searches on the **British National Corpus 2014 (BNC2014)**.
- Apply foundational **statistical thinking**, **research designs**, and **bias-awareness** principles to corpus-based research.

> **Warm-Up Reflection (Before You Begin):** Think of a specific question you want to investigate about real-world language (e.g., how a term is framed in news media, how a grammatical construction varies across registers, or how learners use collocations). Keep structured notes as you go—you will revisit this question in the Week 1 Design Exercise at the end of this module.

---

## 1. What Is Corpus Linguistics?

### Formal Definition

> *"Corpus linguistics is an approach to the study of language that uses computers to analyse large amounts of language data, both written and spoken, which we call corpora (sg. corpus)."* — Brezina & McEnery (2020, p. 11)

More formally, McEnery, Xiao, and Tono define a **corpus** as a collection of **electronic**, **naturally occurring** texts (written or spoken) that are **selected** to be **representative** of a particular language or language variety.

| Pillar | What It Means | Why It Matters in NLP & Linguistics |
| :--- | :--- | :--- |
| **Electronic** | Stored in machine-readable format (often with XML metadata and linguistic annotation). | Enables fast, reproducible querying, tagging, and statistical analysis at scale. |
| **Naturally Occurring** | Real-world speech and writing—not contrived sentences or lab-elicited experimental data. | Captures authentic language variation, idioms, and discourse patterns as actually used. |
| **Selective** | Deliberately sampled from a massive population of language production. | Because we cannot record all human language, principled sampling frames are essential. |
| **Representative** | Mirrors the characteristics and genre balance of the target language or variety. | Allows valid generalizations from the corpus (sample) to the broader language (population). |

### Historical Milestones

Corpus linguistics has always evolved alongside computing technology. Explore the interactive timeline at the [Visual History of Corpus Linguistics Tools](https://lancsbox.lancs.ac.uk/history/).

| Era / Year | Milestone | Significance |
| :--- | :--- | :--- |
| **Pre-computational (1737)** | **Alexander Cruden's *Concordance to the Holy Scriptures*** | Manually indexed every word in the Bible—working ~18 hours/day (7 am–1 am) for 1 year. Today, software does this in seconds. |
| **1900s** | **Mechanical Calculating Machines** | Karl Pearson used a Brunsviga calculator to lay the groundwork for modern statistical analyses used across corpus linguistics. |
| **1964** | **Brown Corpus** (Brown University, Providence, RI) | First major electronic corpus of American English (1 million words across 15 genres), processed on mainframe punch cards. |
| **1970–1978** | **LOB Corpus** (Lancaster–Oslo/Bergen) | Initiated by Geoffrey Leech at Lancaster (1970) and completed with Stig Johansson in Norway (1978); 1M words of written British English. |
| **1979** | **Microfiche Concordances** | LOB corpus concordances distributed and inspected on microfiche readers. |
| **1994** | **BNC1994 & Desktop Tools** | 100M-word British National Corpus analyzed on desktop computers (e.g., *Sara*, *Longman Mini Concordancer*). |
| **2000s–Present** | **Multi-Billion-Word & Specialized Corpora** | Includes **BNC2014** (102M words), **COCA** (American English), **ICE** (International Varieties), **Hansard Corpus** (2B words of UK Parliament speeches since 1802), and **The Times Corpus** (all issues since 1785; ~500M words in 1970 alone). |
| **2015–2023+** | **`#LancsBox` → `#LancsBox X`** | Developed at CASS, Lancaster University; redesigned in 2023 with full XML metadata support to analyze millions/billions of words on standard laptops. |

---

## 2. Core Lens 1: Concordances (KWIC) & Semantic Prosody

Concordances and frequency are the two primary lenses through which corpus linguists observe language data: **concordance reveals a word's meaning in context, while frequency reveals its importance.**

### KWIC (KeyWord In Context)

A **concordance** displays every occurrence of a search term (the **node**) centered in a table, flanked by its immediate **left** and **right** co-text.

**Example:** Searching for the phrasal verb `sit through` (including *sit, sits, sat, sitting*) within a single sentence in **BNC2014 (102M words)**:

```text
Freq.: 148 (1.45 per million) | Texts: 128 / 88,171
```

| Left Context | Node | Right Context |
| :--- | :---: | :--- |
| of my mother having to | **sit through** | this ... this ... filth ...' Ellie glanced |
| theatre and resent having to | **sit through** | the plays. You always seem |
| together rather than having to | **sit through** | I don't know yeah |
| there—and he was having to | **sit through** | a lecture on sneaking out |
| had even been known to | **sit through** | a four-course dinner in the |
| I wouldn't like to | **sit through** | it again but I cherish |
| you'd asked me to | **sit through** | a Test Match. 'I think |

### Semantic Prosody

By sorting and scanning left and right contexts, subtle evaluative patterns emerge—a phenomenon called **semantic prosody** (the typical positive, negative, or neutral associations a word carries in authentic usage).

For `sit through` in BNC2014:
- **Typical Left Context:** *bravely*, *rather than*, *forced to*, *had to* (~10% of all instances are preceded by *have/had to*).
- **Typical Right Context:** *10 hours of*, *it again*, *the painful lecture*, *those meetings about nothing*.
- **Insight:** `sit through` carries a strong **negative semantic prosody**—we endure boring, lengthy, or unpleasant events that we would rather avoid.

### Computer-Aided Human Annotation

In `#LancsBox X`, the **Easy Annotations** feature lets analysts define custom coding schemes (e.g., `Evaluation`: **Negative [Red]**, **Neutral [Amber]**, **Positive [Green]**), draw a random sample of concordance lines (e.g., $n = 10$ or $n = 100$), inspect expanded context, label each line, and let the software automatically tally category frequencies.

---

## 3. Core Lens 2: Frequency, Dispersion & Zipf's Law

> *"If asked what is the one benefit that corpora can provide and that cannot be provided by other means, I would reply 'information about frequency'."* — Geoffrey Leech (2011, p. 7)

### Absolute vs. Relative Frequency

To compare word usage fairly across corpora or subcorpora of different sizes, always report **both** absolute and relative frequency (alongside text dispersion):

1. **Absolute (Raw) Frequency:** Total number of occurrences (hits) of a linguistic item in a corpus.
2. **Relative (Normalized) Frequency:** Frequency scaled to a standard basis (typically **per 1,000,000 words** for large corpora, or **per 10,000 / 1,000 words** for smaller texts).

$$\text{Relative Frequency} = \frac{\text{Absolute Frequency}}{\text{Number of Tokens in Corpus}} \times \text{Basis for Normalization}$$

**Worked Example (`sit through` in BNC2014):**

$$\text{Relative Frequency} = \frac{148}{102,000,000} \times 1,000,000 \approx 1.45 \text{ per million words}$$

3. **Dispersion:** How evenly an expression is distributed across texts, genres, or speakers (e.g., `128 / 88,171` texts). A high raw frequency concentrated in a single text signals topic skew rather than general usage.

### Zipf's Law & Data Sparsity

**Zipf's Law** states that in any natural language corpus (regardless of size), word frequency drops inversely with rank:
- The **2nd** most frequent word occurs roughly **1/2** as often as the 1st.
- The **3rd** most frequent word occurs roughly **1/3** as often as the 1st, and so on.

In a ~100M-word English corpus (BNC):

| Rank / Type | Word | Approximate Absolute Frequency |
| :--- | :--- | ---: |
| 1 (Function word) | `the` | 6,041,234 |
| 2 (Function word) | `of` | 3,042,376 |
| 3 (Function word) | `and` | 2,616,708 |
| Top Grammatical | `was` | 881,473 |
| Content word (long tail) | `people` | 121,591 |

**Key Takeaway for NLP — "Words Are Rare":** Grammatical (function) words dominate the top of every wordlist, while content words and multi-word expressions fall rapidly into a massive long tail. This causes **data sparsity**, illustrated in Brezina (2018, Table 1.3):

| Expression | BE06 (1M words) | BNC (100M words) | EnTenTen13 (20B words) |
| :--- | ---: | ---: | ---: |
| `co-pilot` (noun, incl. plural) | 0 | 69 | 7,887 |
| `rater` (noun, incl. plural) | 0 | 11 | 7,832 |
| `beautiful memories` | 0 | 1 | 2,552 |
| `somewhat humorously` | 0 | 0 | 90 |
| `uninhabitably` | 0 | 0 | 4 |

> **Golden Rule:** *Unless a corpus represents the entire population (e.g., the complete works of Shakespeare), **the absence of evidence is not the evidence of absence.***

---

## 4. Corpus Linguistics in the Age of AI & LLMs

In *Corpus linguistics and AI: #LancsBox X in the context of emerging technologies* (Brezina, 2025), Prof. Brezina situates corpus linguistics alongside generative AI and LLMs.

### Theoretical Debate: Form vs. Meaning

- **Turing's Imitation Game (1950):** Frames intelligence functionally—if an interrogator cannot distinguish machine output from human output, there is no practical difference.
- **Searle's Chinese Room (1980):** A person following formal symbol-matching rules in a room can produce fluent Chinese responses without understanding Chinese. LLMs operate on a vastly larger, more flexible scale, yet still manipulate formal representations (0s and 1s) rather than grounding meaning in lived social interaction.
- **Brezina's Extreme Case:** If humans are removed from both ends of the loop (computer talking to computer), communication may remain functional, but **social meaning disappears**—and training LLMs recursively on AI-generated text risks **model collapse** (Shumailov et al., 2024).

### Three Approaches to Language Modelling

| Approach | Mechanism | Strengths & Limitations | Example: 4× `"good"` in a Text |
| :--- | :--- | :--- | :--- |
| **1. Simple Form Matching** | Dictionary lookup (e.g., lexicon-based sentiment analysis) | Fast and transparent, but blind to negation, irony, and discourse context. | Counts 4× `"good"` → wrongly scores text as **Positive**. |
| **2. Black-Box ML / LLMs** | Neural / generative models (e.g., ChatGPT) | Flexible synthesis of large data, but **indeterministic**, opaque, and non-replicable. | Prompt-sensitive: first scores *"'This is good,' said the Mad Hatter"* as **Positive**, then flips to **Negative** when prompted to consider irony. |
| **3. Corpus Linguistics** | Computer-aided human analysis of words in context | **Transparent evidence** interpreted in **functional context**; fully replicable. | Inspecting all 4 concordance lines (*"...said the Mad Hatter"*, *"I cannot say that this would be good"*, *"Many claim that this is good; I don't agree"*, *"Good? That's a laugh!"*) → accurately concludes **Negative**. |

### Why "ChatGPT-logy Is Bad Science"

Paraphrasing Adam Kilgarriff's classic 2007 warning (*"Googleology is bad science"*), delegating linguistic analysis uncritically to a single opaque tool undermines scientific rigor. Two empirical demonstrations from Week 1:

1. **Hallucinated Corpus Frequencies:**
   - When asked how frequent `people` and `time` are in BNC2014, ChatGPT confidently claimed `people` ≈ **2,500/M** and `time` ≈ **2,400/M** (even getting the relative order backwards).
   - **Actual BNC2014 data in `#LancsBox X`:** `time` = **164,614** (**1,609.05/M**) and `people` = **125,080** (**1,222.62/M**).
2. **Fabricated Collocational Validity:**
   - When asked *"what does `education and courage` mean?"*, ChatGPT obligingly defined both concepts and invented a motto (*"We need education to understand the world, and courage to change it"*).
   - **Actual corpus check:** `education and courage` has **0 occurrences** in BNC2014 (102M words) and only ~26 mostly punctuation-split or idiosyncratic hits on Google—it is a **non-collocational distractor** from Brezina & Gablasova's *A Frequency Dictionary of Multi-Word Expressions in British English*.

> **Core Principle (Data vs. Interpretation):** Like stars in the night sky (raw data points) versus constellations (cultural/human interpretations), scientific inquiry must keep **raw empirical data** distinct from **human interpretation**. AI and LLMs **complement**, but do not replace, transparent and replicable corpus analysis.

---

## 5. Hands-On with `#LancsBox X`: Setup, KWIC & CQL

[`#LancsBox X`](https://lancsbox.lancs.ac.uk/) is a free, cross-platform corpus analysis and visualization tool developed at Lancaster University.

### Installation & Troubleshooting

1. Download the free installer for **Windows 10/11**, **macOS**, or **Linux** from [lancsbox.lancs.ac.uk](https://lancsbox.lancs.ac.uk/) *(Note: Chrome OS is not supported)*.
2. Install in the default **Users** directory so the application has read/write permissions.
3. If your OS shows a security warning on first launch, grant permission to run (`#LancsBox X` is safe academic software).
4. For technical issues, consult the [`#LancsBox` Helpdesk](https://lancsbox.lancs.ac.uk/helpdesk/en/).

### Workspace & Adding Corpora

- **Core Tools:** `KWIC` (concordances), `Text` (full-text discourse view with circle-size visualization), `GraphColl` (collocation tables & interactive networks), and `Words` (wordlists, n-grams, keywords, and Zipfian plots).
- **Simultaneous Search:** Hold `Ctrl` (or `Cmd`) and click multiple open tool windows to query them all at once.
- **Loading Data:**
  - **Corpus Hub:** Download pre-annotated corpora directly, including **BNC2014 (2.0 CLAWS7)** (102M words) and the **Hansard Corpus** (2B words).
  - **Custom Data:** Import your own text files in any language with automatic POS, lemma/headword, syntax, and semantic annotation.
  - **Web Scraping:** Build a custom web corpus directly from seed URLs by specifying page count and crawl depth.

### Four Levels of Search in `#LancsBox X`

| Search Type | Syntax / Example | What It Matches |
| :--- | :--- | :--- |
| **Simple Search** | `love`, `new zealand` | Case-insensitive exact words or multi-word phrases. |
| **Wildcards** | `new*`, `*ment`, `research and *` | `*` matches zero or more characters (e.g., `new*` → *new*, *newspaper*). |
| **Smart Searches** | `PASSIVE`, `TIME`, `FOOD`, `ADJECTIVE NOUN VERB` | Typed in **ALL CAPS**; matches predefined grammatical constructions or USAS semantic fields. |
| **CQL (Corpus Query Language)** | `[hw="sit" pos="V.*"] through within <s/>` | Token-level attribute queries using square brackets `[ ]` and regex inside `" "`. |

### CQL Quick-Reference Cheat Sheet

Each pair of square brackets `[ ]` specifies one token and its attributes (`word`, `hw` = headword/lemma, `pos` = CLAWS7 part-of-speech tag, `sem` = USAS semantic tag).

```cql
/* Headword starting with "new" */
[hw="new.*"]

/* "walk" specifically as a noun */
[word="walk" pos="N.*"]

/* Case-sensitive search for "Cat" (double equals ==) */
[word=="Cat"]

/* All verb forms of "sit" followed by "through" within the same sentence */
[hw="sit" pos="V.*"] through within <s/>

/* Underlying CQL for the smart search PASSIVE (be + 0–3 adverbs + past participle) */
[pos="VB.*"] [pos="R.*"]{0,3} [pos="V.N"]

/* Extended passive query for spoken data (allowing hesitation markers "er" / "erm") */
[pos="VB.*"] [word="er|erm"]{0,3} [pos="R.*"]{0,3} [pos="V.N"]

/* Punctuation search using forward slashes (escape regex metacharacters with \) */
/punc="\?|\.|,|;"/
```

### KWIC Workflow Walkthrough (`study` in BNC2014)

When searching `study` in **BNC2014 (2.0 CLAWS7)**:
- **Overview Stats:** `32,530` hits (`317.97` per million) across `6,177 / 88,171` texts (hover over stats to copy-paste directly into reports).
- **Sorting:** Click `Left` (*a study*, *case study*) or `Right` (*study by*, *study conducted*) to surface immediate patterns.
- **Context Filtering:** Filter the `Right` column for `participants` in positions `R1–R5` → `382` hits (`3.73/M`) in `240` texts.
- **Annotation Display:** Open `Detail` in the menu to toggle inline `POS` (e.g., `NN1` singular noun) and `Semantic` tags (e.g., `P1` Education).
- **Metadata Filtering:** Add `Genre` and `Date` columns:
  - *Informal speech:* `487` hits (`44.15/M`) — far below corpus average.
  - *Academic prose:* `1,298.97/M` — over 4× the corpus average.
  - *Date filter (1 Jan 2017 – 2020):* `2,398` hits.
- **Summary Table:** Click the Summary Table icon (top right) to automatically quantify L1–L3 / R1–R3 n-grams (e.g., *in the present*, *aim of this*, *was to investigate*) and inspect a full genre breakdown sorted by relative frequency.

---

## 6. Practical Lab: Worksheet 1 (KWIC & CQL)

Open **`#LancsBox X`**, load **BNC2014 (`2.0 CLAWS7`)** in the **KWIC** tool, and complete the four tasks below.

### Task 1: Searching Corpora
Run each query and record its **relative frequency (per 1M)** and **text dispersion**:

| Search Term | Search Type | Occurrences (per 1M) | Texts |
| :--- | :--- | :---: | :---: |
| `research` | Simple word | | |
| `research*` | Wildcard (prefix) | | |
| `research and *` | Phrase + wildcard | | |
| `*ment` | Wildcard (suffix) | | |
| `ADJECTIVE research` | Smart search + word | | |
| `FOOD` | Semantic smart search | | |
| `SWEARWORDS` | Semantic smart search | | |
| `[hw="walk"]` | CQL (headword) | | |
| `[hw="walk" pos="V.*"]` | CQL (headword + POS) | | |

### Task 2: Testing Intuitions About Language Patterns
1. **Before searching:** List the particles (e.g., *up*, *out*) you think typically follow the verb *carry*, guess which is most frequent, and list nouns we typically *carry out*.
2. **Verify in BNC2014:**
   - Run `[hw="carry" pos="V.*"] PARTICLE` and sort by **Node** to list all particles.
   - Check absolute frequency and text count for `[hw="carry" pos="V.*"]` + each particle (*about, along, around, in, off, on, out, over, round, through*).
   - Run `[hw="carry" pos="V.*"] out NOUN` and sort by **Node** to see what nouns actually follow *carry out*.

### Task 3: Filtering Concordances
Search for each node word, apply the specified positional filter(s), and note the hits (per 1M) and texts:

| Search Term | Filter(s) | Occurrences (per 1M) | Texts |
| :--- | :--- | :---: | :---: |
| `new` | `york` `[anywhere RIGHT]` | | |
| `old` | `f*` `[in R1 position]` | | |
| `time` | `this` `[in L1]` AND `was` `[in R2]` | | |

### Task 4: Writing Advanced CQL Queries
Write CQL queries for BNC2014 to find:
1. All instances of `"English"` as a noun (POS starting with `N`).
2. All instances of `"English"` as an adjective (POS starting with `J`).
3. All nouns starting with the letter `z`.
4. All instances of `"English"` as an adjective followed by any plural common noun (`NN2` in CLAWS7).
5. All instances of `"English"` as a noun occurring immediately after a full stop.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to View Worksheet 1 Answer Key (BNC2014 v2.0 CLAWS7)&lt;/strong&gt;&lt;/summary&gt;

#### Task 1 Answers
| Search Term | Occurrences (per 1M) | Texts |
| :--- | ---: | ---: |
| `research` | 308.39 | 7,809 |
| `research*` | 375.81 | 8,702 |
| `research and *` | 23.34 | 1,480 |
| `*ment` | 3,584.55 | 49,023 |
| `ADJECTIVE research` | 89.02 | 3,375 |
| `FOOD` | 5,023.35 | 38,518 |
| `SWEARWORDS` | 813.88 | 8,565 |
| `[hw="walk"]` | 303.44 | 8,278 |
| `[hw="walk" pos="V.*"]` | 254.42 | 7,213 |

#### Task 2 Answers
- **Particles with *carry*:** *about, along, around, back, down, in, off, on, out, over, round, through, up*.
- **Most frequent combination:** **`carry out`** (6,690 hits / 3,786 texts), followed by **`carry on`** (3,461 / 2,300), `over` (200 / 184), `in` (197 / 174), `around` (133 / 127), `off` (104 / 101), `through` (93 / 91), `along` (40 / 38), `about` (28 / 27), `round` (21 / 21).
- **Common nouns after *carry out*:** *work, tests, surgery, routine, research, projects, interviews, attacks, maintenance, investigations, analysis, improvements*, etc.

#### Task 3 Answers
| Search Term | Filter(s) | Occurrences (per 1M) | Texts |
| :--- | :--- | ---: | ---: |
| `new` | `york` `[anywhere RIGHT]` | 7,021 (68.63) | 3,655 / 88,171 |
| `old` | `f*` `[in R1]` | 3,001 (29.33) | 2,048 / 88,171 |
| `time` | `this` `[L1]` + `was` `[R2]` | 458 (4.48) | 394 / 88,171 |

#### Task 4 Answers
1. `[word="English" pos="N.*"]`
2. `[word="English" pos="J.*"]`
3. `[word="z.*" pos="N.*"]`
4. `[word="English" pos="J.*"] [pos="NN2"]`
5. `/punc="\."/ [word="English" pos="N.*"]`

&lt;/details&gt;

---

## 7. Statistical Foundations & Corpus Design

*Synthesized from Brezina (2018), Chapter 1: "Introduction: Statistics Meets Corpus Linguistics" and [Lancaster Stats Tools Online](https://corpus-stats.lancs.ac.uk/).*

### Scientific Rigor & Statistical Thinking

Following Karl Popper's criterion of **falsifiability**, corpus linguistics treats claims about language as empirical hypotheses that must be tested systematically against transparent, replicable data. Statistics provides mathematical models (such as means or regression lines) to uncover patterns in complex quantitative data.

### Dataset Structure & Variable Types

In corpus statistics, a **dataset** is a table where each **row = a case** (e.g., a text, speaker, or linguistic occurrence) and each **column = a variable**:
- **Linguistic variables:** Frequencies or properties of linguistic features (e.g., relative frequency of *I* per 1,000 words).
- **Explanatory (independent) variables:** Contextual metadata (e.g., genre, publication date, speaker gender, proficiency level).

| Variable Type | Description | Corpus Example |
| :--- | :--- | :--- |
| **Nominal** | Unordered categories (numbers are arbitrary labels). | Speaker gender (`0 = male`, `1 = female`), genre. |
| **Ordinal** | Categories with an inherent rank order. | L2 proficiency (`1 = pre-intermediate`, `2 = intermediate`, `3 = advanced`), wordlist rank. |
| **Scale** | Measurable quantities supporting arithmetic (`+`, `-`, `×`, `÷`). | Relative word frequency per 1,000 or 1M words. |

### Central Tendency, Dispersion & Outliers

- **Measures of Central Tendency:** **Mean** ($\bar{x}$, sensitive to outliers), **Median** (middle value, robust to extreme values), and **20% Trimmed Mean**.
- **Measures of Dispersion:** **Range** ($\max - \min$), **Interquartile Range (IQR)** (middle 50% of values; robust to outliers), and **Standard Deviation (SD)**.
- **Outlier vs. Rogue Value:** Always inspect extreme values before modeling. An **outlier** is a genuine, valid data point that stands out; a **rogue value** is a measurement, typing, or POS-tagging error that must be corrected.
- **Skewness:** Unlike many natural variables that follow a bell-shaped **normal distribution**, linguistic frequency data is typically **positively skewed** (most texts have low counts, with a long right tail).

### Four Dimensions of Corpus Analysis

Never conflate **statistical significance**, **practical importance**, and **linguistic meaningfulness**—in massive corpora, even trivial differences can yield tiny *p*-values.

| Dimension | Core Question | Key Concepts / Metrics |
| :--- | :--- | :--- |
| **1. Data Exploration** | What are the main tendencies in the data? | Boxplots, histograms, scatterplots, means, medians, SDs. |
| **2. Inferential Statistics** | Is the sample difference likely real in the population, or due to sampling error? | Null Hypothesis ($H_0$), Alternative Hypothesis ($H_1$), *p*-value (e.g., $p < .05$), **95% Confidence Intervals** (non-overlapping CIs indicate group differences). |
| **3. Effect Size** | How *large* (practically important) is the effect? | Standardized measures: Cohen's $d$, odds ratio, $r$ (guidelines: $0.1$ small, $0.3$ medium, $0.5$ large). |
| **4. Linguistic Interpretation** | Is the effect linguistically or socially meaningful? | Grounding statistical patterns back in discourse, register, and social context. |

### Corpus Design, Research Designs & Seven Types of Bias

Corpora vary along key design axes: **General** vs. **Specific**, **Synchronic** (one time point) vs. **Diachronic** (across time), and **Sample-based** vs. **Population-based** (where all texts exist, e.g., all plays by Shakespeare, so inferential statistics can be skipped). Traditional general corpora use a **sampling frame** (e.g., the Brown family's 15 genres × 500 texts × 2,000 words = 1M words), whereas **Web as Corpus** initiatives crawl online text at massive scale (though omitting face-to-face speech).

**Seven Corpus Biases to Guard Against:**
1. **Text sample bias:** Sampling only beginnings or ends of texts (which have distinct discourse structures).
2. **Topic bias ("whelk problem"):** Over-representing one topic so rare domain words appear artificially frequent.
3. **Non-coverage bias:** Favoring "visible" published texts over private letters, emails, or everyday speech.
4. **Traditional text type bias:** Ignoring emerging digital genres (blogs, social media, forums).
5. **Legal considerations bias:** Restricting sampling to out-of-copyright or Creative Commons texts.
6. **Practicality bias:** Over-sampling texts simply because they are easy to scrape or download.
7. **Self-selection bias:** Relying on volunteers (e.g., only highly motivated students submitting essays).

**Three Corpus Research Designs:**
1. **Whole-Corpus Design:** Unit of analysis = entire corpus or large subcorpus (ignores internal text-level variation).
2. **Individual Text / Speaker Design:** Unit of analysis = each text or speaker (enables dispersion, boxplots, and *t*-tests across authors).
3. **Linguistic Feature Design:** Unit of analysis = each individual token/construction occurrence (e.g., coding every passive as short vs. long *by*-passive, spoken vs. written, and genre).

### Effective Visualization & Mini Case Study

- **Why Boxplots Beat Bar Charts:** A bar chart comparing 3 corpora displays only 3 numbers, hiding dispersion and outliers. A **boxplot** (with overlaid means and individual data points) uses the same space to show ~46 pieces of information (median, IQR, whiskers, mean, and outliers).
- **Other Key Plots:** **Histograms** (distribution shape of one variable), **Error Bars** (95% CIs for population inference), **Scatterplots & Matrices** (relationships between 2+ scale variables, e.g., inverse relationship between `the` and `I` in spoken BNC64), and **Geomapping**.
- **Case Study — *Do fiction writers use more adjectives than academics?*** (Brezina, 2018, §1.6):
  - **Data:** BNC Fiction (16.08M words, 432 files) vs. BNC Academic (15.62M words, 501 files), using an **individual text design**.
  - **Finding:** Contrary to a novelist's intuition, **academics use significantly more adjectives** (**857** vs. **575** per 10,000 words; $t(714.67) = -26.78, p < .001$, large effect size $r = .708$, non-overlapping 95% CIs, and greater stylistic homogeneity among fiction writers).

---

## 8. Perspectives from the Field (Practitioner Interviews)

Week 1 includes three interviews illustrating how corpus methods operate in real-world research and data construction:

- **Prof. Elena Semino (Director of CASS) — Real-World Applications & Healthcare Communication:**
  - Shows how corpus linguistics bridges the divide between **quantitative** medical research (e.g., randomized controlled trials) and **qualitative** narrative research by letting analysts zoom seamlessly from billion-word statistics down to individual patient interactions.
  - **McGill Pain Questionnaire Study:** Analyzing its 78 pain descriptors in the 2-billion-word **Oxford English Corpus** revealed massive familiarity gaps (everyday *hot/cold* vs. rare *rasping*, *taut*, and *lancinating*) and **collocation bias**—patients disproportionately pick strong collocates of *pain* (*sharp*, *throbbing*) regardless of intended pain intensity.
  - Highlights other CASS projects: online cancer forums, L2 learner exam corpora (**Trinity Lancaster Corpus**), Shakespeare's lexical innovation (e.g., converting *incarnadine* from adjective to verb in *Macbeth*), financial report risk analysis, and EEG studies of collocations in the brain.

- **Ruth Avon (Audio Transcriber, CASS — 8.5 Years) — Building Spoken Corpora:**
  - Spoken corpora depend on meticulous human transcription ("detective work"): transcribing **1 hour of audio takes ~8 hours on average** (ranging from 4–5 hours up to 12 hours for fast, overlapping dialogic speech).
  - **The 3-Stage "Rounds" Workflow:** (1) Fast first draft capturing content and speaker rhythm → (2) Detailed pass applying strict transcription conventions (contractions, false starts, fillers, unclear speech, timestamps) → (3) Visual/structural quality check (matching brackets, speaker IDs like `E:`/`S:`, avoiding Word auto-correcting authentic spoken repetitions).
  - **Practical Toolkit:** *Express Scribe* software + a 3-pedal USB foot pedal (play, rewind, fast-forward), reusable document templates, a searchable regional/domain vocabulary bank, and the [Lancaster Spoken Language Transcription Guidelines](https://www.jbe-platform.com/content/table/10.1075/ijlcr.19001.gab.app3-tab1?fmt=ahah&fullscreen=true&lang=en).

- **Prof. Tony McEnery (Lancaster University) — From Symbolic AI to Empirical Corpus Linguistics:**
  - Recounts his journey from undergraduate law and coding Super Basic on a Sinclair QL to discovering Garside, Leech, and Sampson's *Computational Analysis of English* (1987). While 1980s **symbolic AI** relied on brittle hand-crafted logic rules, Lancaster's statistical corpus approach achieved **96–97% accuracy** on unseen, naturally occurring text.
  - Reflects on early corpus teaching with the 50,000-word *Longman Mini Concordancer*, the interdisciplinary nature of linguistics (straddling humanities, social sciences, and computing), and a core scientific maxim:
    > *"We must never mistake reality for the model. If the model clashes with reality in economics or linguistics or politics, reality isn't wrong—the model is."*

---

## 9. Knowledge Check & Week 1 Discussion Exercise

### Self-Assessment Quiz

1. **What are concordances in corpus linguistics?**
   - A) A measurement of how often a word occurs per million words.
   - B) A particular format of display of an expression of interest in its immediate context.
   - C) An electronic database similar to a dictionary.
   - D) A large collection of words such as a collection of books, newspapers, or magazines.

2. **What is the main reason for using corpora?**
   - A) Other methods of language analysis are not reliable.
   - B) Computers can confirm our intuitions about language.
   - C) Computers can help us discover interesting patterns in language which would be difficult to spot otherwise.
   - D) With corpora we can answer all research questions about language.

3. **Why is frequency important in corpus linguistics?**
   - A) It reveals how important a word, expression, or feature is in usage.
   - B) It measures how quickly software can process queries.
   - C) It determines the correct meaning of a word in a dictionary.
   - D) Corpus linguists like boasting about it.

4. **What is the main difference between absolute frequency and relative frequency?**
   - A) There is no difference; these are two terms for the same thing.
   - B) Absolute frequency is always higher than relative frequency.
   - C) Relative frequency only applies to grammatical words.
   - D) Absolute frequency shows the number of occurrences in a corpus; relative frequency normalizes this against corpus size.

5. **According to Zipf's law, how are words typically distributed in a corpus?**
   - A) All words occur with roughly equal frequency.
   - B) All words occur with sufficient frequencies in corpora of any size.
   - C) Content words are always more frequent than grammatical words.
   - D) Words occur with rapidly diminishing frequencies.

6. **What is the BNC2014?**
   - A) A large general corpus of current British English.
   - B) A corpus of different genres of English writing.
   - C) A large spoken corpus of British English.
   - D) A specialized corpus representing the language of newspapers.

7. **What does the term *semantic prosody* refer to in corpus linguistics?**
   - A) The frequency with which a word occurs across different texts and genres.
   - B) The rhythm or sound pattern of a word in spoken discourse.
   - C) The typical positive or negative associations of a word in context.
   - D) This term doesn't exist in corpus linguistics.

8. **What key warning is emphasized by Adam Kilgarriff's argument *"Googleology is bad science"* and its parallel *"ChatGPT-logy is bad science"*?**
   - A) Emerging technologies will eventually replace human linguists.
   - B) Relying solely on a single technological tool without human control undermines scientific rigor.
   - C) Google and ChatGPT cannot be used at all in linguistic research.
   - D) Corpus linguistics should avoid incorporating any AI-based methods.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to View Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. **B** — Concordances (KWIC) display a target expression centered in its immediate left and right context.
2. **C** — Corpora allow computational discovery of usage patterns that human intuition alone misses.
3. **A** — Frequency indicates how prominent or important a word, phrase, or grammatical feature is in usage.
4. **D** — Absolute frequency is the raw hit count; relative frequency normalizes it (e.g., per million words) to compare corpora of different sizes.
5. **D** — Word frequencies drop sharply with rank (2nd ≈ 1/2 of 1st, 3rd ≈ 1/3, etc.), leaving most content words rare.
6. **A** — The BNC2014 (~102M words, written + spoken) is a large general corpus of current British English.
7. **C** — Semantic prosody captures the typical evaluative (positive, negative, or neutral) aura a word acquires from its recurring co-text.
8. **B** — Uncritical reliance on an opaque, non-replicable tool without human analytical oversight compromises scientific validity.

&lt;/details&gt;

### Week 1 Discussion & Mini-Project Design Prompt

Revisit your warm-up research question and draft a short **Corpus Design Proposal** (200–300 words) addressing:
1. **Research Question & Hypothesis:** What linguistic pattern or NLP phenomenon will you investigate?
2. **Corpus Selection & Size:** Would you use an existing general corpus (e.g., BNC2014), a specialized corpus, or build your own (via web scraping or transcription)? How large must it be given Zipf's law?
3. **Annotation & Query Strategy:** What annotation layers (POS, lemma, USAS semantic tags, XML metadata) and CQL queries will you need?
4. **Research Design & Bias Check:** Which design fits best (whole-corpus, individual text/speaker, or linguistic feature), and which of the 7 sampling biases must you mitigate?

---

## 10. Quick Glossary, Readings & Resources

### Core Terminology

| Term | Definition |
| :--- | :--- |
| **Collocate** | A word that systematically co-occurs with a node word within a defined window. |
| **Concordance (KWIC)** | Display of all occurrences of a search term (node) centered in its immediate left and right context. |
| **Corpus** (*pl.* **corpora**) | A principled, machine-readable collection of naturally occurring written or spoken texts representative of a language or variety. |
| **CQL** | *Corpus Query Language* — formal bracketed syntax using regex and linguistic attributes (`word`, `hw`, `pos`, `sem`) for precise searches. |
| **Dispersion** | How widely and evenly a linguistic feature is distributed across texts, speakers, or genres in a corpus. |
| **Node** | The target word, phrase, or grammatical structure being searched in a concordance. |
| **POS Tagging** | Automatic or manual annotation of each token with its grammatical word class (e.g., CLAWS7 tags `NN1`, `NN2`, `V.*`). |
| **Semantic Prosody** | The consistent positive, negative, or neutral evaluative meaning a word acquires through its typical collocational context. |
| **Semantic Tagging** | Annotating words with semantic domain categories (e.g., the USAS tagset in `#LancsBox X`, such as `P1` Education or `E2` Emotion). |
| **Text** | The basic structural unit of a corpus; a corpus is a collection of multiple texts. |

### Core Readings

- **Brezina, V. (2025).** Corpus linguistics and AI: `#LancsBox X` in the context of emerging technologies. *International Journal of Language Studies*, 19(2), 75–90. DOI: [10.5281/zenodo.15250820](https://doi.org/10.5281/zenodo.15250820)
- **Brezina, V. (2018).** *Statistics in Corpus Linguistics: A Practical Guide* (Chapter 1: Statistics Meets Corpus Linguistics). Cambridge University Press.
- **Kilgarriff, A. (2007).** Last words: Googleology is bad science. *Computational Linguistics*, 33(1), 147–151.
- **McEnery, T., & Brezina, V. (2022).** *Fundamental Principles of Corpus Linguistics*. Cambridge University Press.
- **Brezina, V., & Gablasova, D. (2024).** *A Frequency Dictionary of Multi-Word Expressions in British English*. Routledge.

### Tools & Further Links

- **Software & Manual:** [`#LancsBox X`](https://lancsbox.lancs.ac.uk/) | [`#LancsBox` Helpdesk](https://lancsbox.lancs.ac.uk/helpdesk/en/)
- **Interactive Timeline:** [Visual History of Corpus Linguistics Tools](https://lancsbox.lancs.ac.uk/history/)
- **Statistics Companion:** [Lancaster Stats Tools Online](https://corpus-stats.lancs.ac.uk/)
- **Spoken Transcription:** [Lancaster Spoken Language Transcription Guidelines](https://www.jbe-platform.com/content/table/10.1075/ijlcr.19001.gab.app3-tab1?fmt=ahah&fullscreen=true&lang=en)
- **Research Centre & Credit-Bearing Study:** [CASS Research Centre](https://cass.lancs.ac.uk/) | Lancaster Online [MA in Corpus Linguistics](https://www.lancaster.ac.uk/study/postgraduate/postgraduate-courses/corpus-linguistics-distance-ma/) & [PGCert in Corpus Linguistics](https://www.lancaster.ac.uk/study/postgraduate/postgraduate-courses/corpus-linguistics-distance-pgcert/)
