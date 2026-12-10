# Week 1: Foundations of Corpus Linguistics, Concordances, Frequency & AI

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructor:** Prof. Vaclav Brezina
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Welcome to **Week 1**! Long before modern generative AI and Large Language Models (LLMs), corpus linguistics pioneered the computational study of millions—and now billions—of words of real-world language. This week introduces the core ideas behind corpus linguistics, walks you step by step through your first hands-on searches in **`#LancsBox X`**, explains why transparent corpus tools still matter in the age of ChatGPT, and lays out the basics of statistical thinking and corpus design.

## What You'll Learn

By the end of Week 1, you will be able to:

- Explain what a **corpus** is and check any dataset against its four core criteria (*electronic*, *naturally occurring*, *selective*, *representative*).
- Read **KWIC (KeyWord In Context)** concordances to uncover hidden evaluative patterns (**semantic prosody**).
- Calculate and report **absolute frequency**, **relative (normalized) frequency**, and **text dispersion**, and explain why **Zipf's law** means most words are rare.
- Compare **LLMs (like ChatGPT)** with **corpus tools** in terms of accuracy, transparency, and replicability.
- Install **`#LancsBox X`** and run simple, wildcard, smart, and **Corpus Query Language (CQL)** searches on the **British National Corpus 2014 (BNC2014)**.
- Apply basic **statistical thinking**, choose the right **research design**, and spot **seven common sampling biases**.

## Quick Warm-Up (Before You Begin)

Think of one real-world language question you are curious about—for example, how newspapers talk about climate change, how learners use phrasal verbs, or whether a word sounds positive or negative in everyday speech. Jot down your question and keep a simple learning journal as you go; you will turn it into a mini corpus-design plan at the end of Week 1.

## 1. What Is Corpus Linguistics?

### Defining a Corpus

> *"Corpus linguistics is an approach to the study of language that uses computers to analyse large amounts of language data, both written and spoken, which we call corpora (sg. corpus)."* — Brezina & McEnery (2020, p. 11)

Following McEnery, Xiao, and Tono (2006), a **corpus** is a collection of texts that meets **four essential criteria**:

| Criterion | Plain-English Meaning | Why It Matters in Practice |
| :--- | :--- | :--- |
| **Electronic** | Stored in a machine-readable format (often with XML metadata and linguistic tags). | Lets software search, count, and analyze millions of words in seconds. |
| **Naturally Occurring** | Real-world speech and writing—not invented example sentences or lab prompts. | Shows how people *actually* use language, including idioms and informal speech. |
| **Selective** | Deliberately sampled from a massive population of language use. | Since we cannot record all human language, clear sampling rules are essential. |
| **Representative** | Mirrors the genres, speakers, and balance of the target language variety. | Lets you generalize findings from your sample (corpus) to the broader language. |

### From Hand-Compiled Concordances to `#LancsBox X`

Corpus linguistics has always evolved alongside computing technology (explore the interactive timeline at the [Visual History of Corpus Linguistics Tools](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2Fhistory%2F)):

| Era / Year | Milestone | Why It Was a Breakthrough |
| :--- | :--- | :--- |
| **1737** | **Alexander Cruden's *Concordance to the Holy Scriptures*** | Manually indexed every word in the Bible—working ~18 hours/day (7 am–1 am) for a full year. Software now does this on 100M words in seconds. |
| **1900s** | **Karl Pearson & Mechanical Calculators** | Used a mechanical *Brunsviga* calculator to develop correlation and statistical methods still used in corpus research. |
| **1964** | **Brown Corpus** (Brown University, US) | First major electronic corpus of American English (1 million words across 15 genres), stored on 80-column mainframe punch cards. |
| **1970–1978** | **LOB Corpus** (Lancaster–Oslo/Bergen, UK) | Initiated by Geoffrey Leech (1970) and completed with Stig Johansson and Knut Hofland (1978); 1M words of written British English. *(In 1970, `computer` appeared 6,323 times in The Times—over twice as often as UK PM Edward Heath and 7× more than Apollo 13.)* |
| **1979** | **Microfiche Concordances** | LOB corpus concordances were distributed and read on microfiche readers. |
| **1994** | **BNC1994 & Desktop Tools** | 100M-word British National Corpus (90% written, 10% spoken), analyzed on desktop PCs using *SARA* and the *Longman Mini Concordancer*. |
| **2000s–Present** | **Mega-Corpora & `#LancsBox X`** | Includes **BNC2014** (102M words), **COCA**, **ICE**, **Hansard** (2B words of UK Parliament speeches since 1802), and **The Times Corpus** (since 1785; ~500M words in 1970 alone). **`#LancsBox X`** (redesigned in 2023 at CASS) runs full XML-aware analysis on standard laptops. |

## 2. Core Lens 1: Concordances (KWIC) & Semantic Prosody

Concordances and frequency are the two primary lenses of corpus linguistics: **concordances show a word's meaning in context, while frequency shows its importance.**

### Reading a KWIC Concordance

A **KWIC (KeyWord In Context)** concordance lines up every occurrence of your search term (the **node**) down the center of the screen, with its immediate **left** and **right** context on either side.

**Example:** Searching for the verb phrase `sit through` (*sit, sits, sat, sitting* + `through` within the same sentence) in **BNC2014 (102M words)** returns **148 hits (1.45 per million words)** across **128 of 88,171 texts**:

| Left Context | Node | Right Context |
| :--- | :---: | :--- |
| of my mother having to | **sit through** | this ... this ... filth ...' Ellie glanced |
| theatre and resent having to | **sit through** | the plays. You always seem |
| there—and he was having to | **sit through** | a lecture on sneaking out |
| had even been known to | **sit through** | a four-course dinner in the |
| I wouldn't like to | **sit through** | it again but I cherish |

### Semantic Prosody

Scanning left and right contexts reveals **semantic prosody**—the consistent positive, negative, or neutral "aura" a word picks up from the company it keeps:

- **Left of `sit through`:** *forced to*, *have/had to* (~10% of all hits), *rather than*, *bravely*.
- **Right of `sit through`:** *10 hours of*, *it again*, *a painful lecture*, *those meetings about nothing*, *this filth*.
- **Takeaway:** Even though `sit` and `through` look neutral on their own, `sit through` carries a strong **negative semantic prosody**—we endure boring or unpleasant events we would rather escape.

### Computer-Aided Human Annotation

In `#LancsBox X`, the **Easy Annotations** feature lets you take a random sample of concordance lines (e.g., 10 or 100), create your own color-coded labels (such as `Negative` [Red], `Neutral` [Amber], `Positive` [Green]), inspect expanded context, tag each line, and let the software tally the counts automatically.

## 3. Core Lens 2: Frequency, Dispersion & Zipf's Law

> *"If asked what is the one benefit that corpora can provide and that cannot be provided by other means, I would reply 'information about frequency'."* — Geoffrey Leech (2011, p. 7)

### Absolute Frequency, Relative Frequency & Dispersion

Because corpora come in different sizes, raw counts alone can mislead you. Always report **three numbers together**:

1. **Absolute (Raw) Frequency:** Total number of hits in the corpus (e.g., `148` hits for `sit through`).
2. **Relative (Normalized) Frequency:** Scaled to a standard baseline—typically **per 1,000,000 words** for large corpora, or per 10,000 / 1,000 words for smaller ones:

$$\text{Relative Frequency} = \frac{\text{Absolute Frequency}}{\text{Total Tokens in Corpus}} \times \text{Normalization Basis}$$

   *Worked example (`sit through` in BNC2014):*

$$\frac{148}{102,000,000} \times 1,000,000 \approx 1.45 \text{ per million words (pmw)}$$

3. **Dispersion:** How widely an expression is spread across texts (e.g., `128 / 88,171` texts). A word appearing 500 times in a single article is very different from a word appearing once in 500 different articles.

### Zipf's Law & Why "Words Are Rare"

**Zipf's Law** shows that in every natural language corpus, word frequency drops off sharply with rank:
- The **2nd** most frequent word appears about **1/2** as often as the 1st.
- The **3rd** most frequent word appears about **1/3** as often as the 1st, and so on.

In the ~100M-word BNC, grammatical function words dominate the very top (`the` ≈ 6,041,234; `of` ≈ 3,042,376; `and` ≈ 2,616,708; `was` ≈ 881,473), while even common content words (`people` ≈ 121,591) sit much lower—followed by a massive "long tail" of rare words.

This creates **data sparsity** (Brezina, 2018, Table 1.3):

| Expression | BE06 (1M words) | BNC (100M words) | EnTenTen13 (20B words) |
| :--- | ---: | ---: | ---: |
| `co-pilot` (noun, incl. plural) | 0 | 69 | 7,887 |
| `rater` (noun, incl. plural) | 0 | 11 | 7,832 |
| `beautiful memories` | 0 | 1 | 2,552 |
| `somewhat humorously` | 0 | 0 | 90 |
| `uninhabitably` | 0 | 0 | 4 |

> **Golden Rule:** Unless your corpus contains the *entire* population (e.g., the complete works of Shakespeare), **absence of evidence is not evidence of absence**.

## 4. Corpus Linguistics in the Age of AI & LLMs

In *Corpus linguistics and AI* (Brezina, 2025), Prof. Brezina explains why generative AI complements—rather than replaces—corpus linguistics.

### Form vs. Meaning: Two Classic Thought Experiments

- **Turing's Imitation Game (1950):** Focuses on outward behavior—if you cannot tell machine text from human text, it passes the functional test.
- **Searle's Chinese Room (1980):** A person following symbol-matching rules in a closed room can produce fluent Chinese output without understanding Chinese. Modern LLMs manipulate symbols (`0`s and `1`s) at huge scale without lived social grounding.
- **The Computer-to-Computer Risk:** If humans exit the loop and future AI models train recursively on AI-generated text, social meaning fades and models risk **model collapse** (Shumailov et al., 2024).

### Three Ways to Analyze Language

Suppose a short text contains four occurrences of the word `good`:
1. *"'This is **good**,' said the Mad Hatter."*
2. *"I cannot say that this would be **good**."*
3. *"Many claim that this is **good**; I don't agree with them."*
4. *"**Good**? That's a laugh!"*

| Approach | How It Works | Result on the 4× `"good"` Text | Strengths & Limits |
| :--- | :--- | :--- | :--- |
| **1. Simple Form Matching** | Counts dictionary words out of context. | Wrongly scores as **Positive**. | Fast, but blind to negation, irony, and quotes. |
| **2. Black-Box LLMs (ChatGPT)** | Generates probabilistic answers from prompts. | Prompt-sensitive: first scores *"Mad Hatter"* as **Positive**, then flips to **Negative** when nudged. | Flexible, but non-deterministic and not replicable. |
| **3. Corpus Linguistics** | Computer-aided human reading of concordances. | Inspects all 4 lines in context → accurately scores **Negative**. | Transparent, evidence-based, and fully replicable. |

### Why "ChatGPT-logy Is Bad Science"

Updating Adam Kilgarriff's (2007) warning (*"Googleology is bad science"*), relying blindly on a single opaque tool breaks scientific rigor. Two quick empirical checks prove why:

1. **Hallucinated Frequencies:** Asked how often `people` and `time` appear in BNC2014, ChatGPT confidently guessed `people` ≈ 2,500 pmw and `time` ≈ 2,400 pmw (even reversing their order). Actual `#LancsBox X` data: **`time` = 164,614 (1,609.05 pmw)** and **`people` = 125,080 (1,222.62 pmw)**.
2. **Invented Collocations:** Asked what `education and courage` means, ChatGPT happily defined it and invented a motto. Actual corpus check: **`0` occurrences** in BNC2014 (102M words)—it was a fake distractor item from Brezina & Gablasova's (2024) frequency dictionary!

> **Why This Matters (Practical & NLP Takeaway):** Keep **raw empirical data** separate from **interpretation** (like stars in the sky vs. constellations). Use LLMs for brainstorming or coding support, but always verify frequencies, quotes, and usage patterns in transparent corpus tools.

## 5. Hands-On Lab: Getting Started with `#LancsBox X`

### Step 1: Installation & Setup

1. Download the free installer for **Windows 10/11**, **macOS**, or **Linux** from [lancsbox.lancs.ac.uk](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2F) *(Chrome OS is not supported)*.
2. Install in your default **Users** directory so the app has read/write permissions, and approve any first-launch OS security prompt.
3. **Workspace basics:** `#LancsBox X` includes four main tools—**KWIC** (concordances), **Text** (full texts), **GraphColl** (collocation networks), and **Words** (wordlists & keywords). Hold `Ctrl` (or `Cmd`) and click multiple tool tabs to search them all simultaneously.
4. **Loading corpora:** Download pre-tagged corpora from the **Corpus Hub** (such as **BNC2014 v2.0 CLAWS7** and **Hansard**), import your own `.txt`/`.xml` files, or use the built-in **Web Scraper** from seed URLs.

### Step 2: Four Levels of Search

| Search Level | Example | What It Matches |
| :--- | :--- | :--- |
| **1. Simple** | `love`, `new zealand` | Case-insensitive exact words or phrases. |
| **2. Wildcard** | `research*`, `*ment`, `research and *` | `*` matches zero or more characters (`research, researcher, researching`). |
| **3. Smart Search (ALL CAPS)** | `PASSIVE`, `TIME`, `FOOD`, `ADJECTIVE research` | Pre-built grammatical constructions or USAS semantic categories. |
| **4. CQL (Corpus Query Language)** | `[hw="sit" pos="V.*"] through within <s/>` | Exact token-level patterns in `[ ]` using `word`, `hw` (headword/lemma), `pos` (CLAWS7 tag), and `sem` (USAS tag). |

#### Beginner CQL Cheat Sheet

```cql
/* Headword starting with "new" */
[hw="new.*"]

/* "walk" only as a noun */
[word="walk" pos="N.*"]

/* Case-sensitive search for capitalized "Cat" (use double equals ==) */
[word=="Cat"]

/* Verb forms of "sit" + "through" inside the same sentence */
[hw="sit" pos="V.*"] through within <s/>

/* Passive voice (be + 0 to 3 adverbs + past participle) */
[pos="VB.*"] [pos="R.*"]{0,3} [pos="V.N"]

/* Spoken passive allowing hesitations ("er" / "erm") */
[pos="VB.*"] [word="er|erm"]{0,3} [pos="R.*"]{0,3} [pos="V.N"]

/* Punctuation search (wrap in / / and escape regex symbols with \) */
/punc="\?|\.|,|;"/
```

### Step 3: Quick KWIC Walkthrough (`study` in BNC2014 v2.0)

1. Search `study` → **32,530 hits (317.97 pmw)** across **6,177 / 88,171 texts** (displayed in random order by default). Hover over stats or lines to copy-paste into reports.
2. **Sort** by clicking `Left` (*case study*) or `Right` (*study conducted*).
3. **Filter context:** Hover over `Right` → click Filter → set `R1` to `R5` → type `participants` → **382 hits (3.73 pmw)** in **240 texts**.
4. **Show tags:** Open `Detail` to display inline `pos` (`NN1` = singular noun) and `sem` (`P1` = Education).
5. **Filter by metadata:** Add `Genre` and `Date` columns. Notice `study` is rare in *Informal speech* (**487 hits; 44.15 pmw**) but over 4× the corpus average in *Academic prose* (**1,298.97 pmw**). Filtering `2017–2020` isolates **2,398 hits**.
6. **Summary Table (top-right icon):** Automatically counts frequent L1–L3 / R1–R3 chunks (*in the present*, *aim of this*, *was to investigate*) and ranks genres by relative frequency.

### Step 4: Worksheet 1 Practice (BNC2014 v2.0 CLAWS7)

Try these four tasks in **KWIC** before opening the answer key:

- **Task 1 (Basic & Smart Searches):** Record relative frequency (per 1M) and text count for: `research`, `research*`, `research and *`, `*ment`, `ADJECTIVE research`, `FOOD`, `SWEARWORDS`, `[hw="walk"]`, and `[hw="walk" pos="V.*"]`.
- **Task 2 (Testing Intuition):** Guess which particles follow the verb *carry*, then run `[hw="carry" pos="V.*"] PARTICLE` (sort by `Node`) and `[hw="carry" pos="V.*"] out NOUN`.
- **Task 3 (Context Filters):** Search `new` + filter `york` (`anywhere RIGHT`); `old` + filter `f*` (`R1`); `time` + filter `this` (`L1`) and `was` (`R2`).
- **Task 4 (Write CQL Queries):** Find (1) `"English"` as a noun; (2) `"English"` as an adjective; (3) any noun starting with `z`; (4) `"English"` (adj) + plural common noun (`NN2`); (5) `"English"` (noun) right after a full stop.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Worksheet 1 Answer Key (BNC2014 v2.0 CLAWS7)&lt;/strong&gt;&lt;/summary&gt;

#### Task 1 Answers
| Search Term | Relative Freq. (per 1M) | Texts (out of 88,171) |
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
- **Most frequent:** **`carry out`** (6,690 hits / 3,786 texts), followed by **`carry on`** (3,461 / 2,300), `over` (200), `in` (197), `around` (133), `off` (104), `through` (93), `along` (40), `about` (28), `round` (21).
- **Common nouns after *carry out*:** *work, tests, surgery, routine, research, projects, interviews, attacks, maintenance, investigations, analysis, improvements*.

#### Task 3 Answers
| Search Term | Filter(s) | Hits (per 1M) | Texts |
| :--- | :--- | ---: | ---: |
| `new` | `york` (`anywhere RIGHT`) | 7,021 (68.63) | 3,655 |
| `old` | `f*` (`R1`) | 3,001 (29.33) | 2,048 |
| `time` | `this` (`L1`) + `was` (`R2`) | 458 (4.48) | 394 |

#### Task 4 Answers
1. `[word="English" pos="N.*"]`
2. `[word="English" pos="J.*"]`
3. `[word="z.*" pos="N.*"]`
4. `[word="English" pos="J.*"] [pos="NN2"]`
5. `/punc="\."/ [word="English" pos="N.*"]`

&lt;/details&gt;

### Beginner Troubleshooting FAQ

- **Is `#LancsBox 6.0` the same as `#LancsBox X`?** No—`#LancsBox X` is the newer release used throughout this course with updated CQL, Smart Searches, Corpus Hub, and Summary Tables.
- **Why did searching `carry` give different results than `[hw="carry"]`?** Typing `carry` only matches the exact word form *carry*; `[hw="carry"]` includes inflections (*carries, carried, carrying*).
- **What does clicking the `Node` column header do?** It sorts concordances alphabetically by the matched node form (useful for wildcards, lemmas, or Smart Searches). If every node is identical, clicking it randomizes the order.
- **Technical issues (OS/Java crashes or right-to-left scripts)?** Report them at the [#LancsBox Helpdesk](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2Fhelpdesk%2Fen%2F).

## 6. Statistical Foundations & Corpus Design (Brezina, 2018, Ch. 1)

Corpus linguistics follows Karl Popper's scientific principle of **falsifiability**: claims about language should be testable, transparent, and replicable.

### Data Tables, Variables & Distributions

In corpus statistics, each **row** is a case (e.g., a text, speaker, or token) and each **column** is a variable:

| Variable Type | What It Represents | Corpus Example |
| :--- | :--- | :--- |
| **Nominal** | Unordered categories | Speaker gender, genre |
| **Ordinal** | Ranked categories | Proficiency (`Beginner < Intermediate < Advanced`), frequency rank |
| **Scale** | Measurable numeric values | Relative frequency per 1,000 or 1M words |

- **Central Tendency & Spread:** Use the **Mean** and **Standard Deviation (SD)** for symmetric data, but remember that language frequencies are usually **positively skewed**—so the **Median** and **Interquartile Range (IQR)** are safer against extreme **outliers** (valid unusual values). Always check for **rogue values** (typos or tagging errors) and fix them first.
- **Why Boxplots Beat Bar Charts:** A bar chart shows only one number per group, hiding spread and outliers. A **boxplot** (with means and individual points) displays median, IQR, whiskers, mean, and outliers in the same space.

### Four Dimensions of Corpus Analysis

Never confuse a tiny *p*-value with real-world importance—on 100M-word corpora, trivial differences can be "statistically significant." Always check all four levels:

1. **Data Exploration:** Inspect patterns visually (boxplots, histograms, scatterplots) and numerically (means, medians, SDs).
2. **Inferential Statistics:** Test whether a sample difference generalizes to the population (*p*-values, **95% Confidence Intervals**).
3. **Effect Size:** Measure *how big* the difference is (e.g., Cohen's $d$ or Pearson's $r$: $0.1$ small, $0.3$ medium, $0.5$ large).
4. **Linguistic Interpretation:** Explain what the pattern actually means in real-world language and society.

### Three Research Designs & Seven Biases to Watch Out For

- **Three Research Designs:** (1) **Whole-corpus** (comparing aggregate totals), (2) **Individual text/speaker** (one row per text/speaker—enables dispersion and *t*-tests), and (3) **Linguistic feature** (one row per concordance hit coded for context).
- **Seven Corpus Biases:** (1) *Text sample bias* (sampling only beginnings/ends), (2) *Topic bias / "whelk problem"* (one niche topic inflating rare words), (3) *Non-coverage bias* (ignoring private speech/emails), (4) *Traditional text type bias* (ignoring blogs/social media), (5) *Legal/copyright bias*, (6) *Practicality bias* (over-scraping easy sites), and (7) *Self-selection bias* (volunteers only).

### Mini Case Study: Do Fiction Writers Use More Adjectives Than Academics?

Testing a novelist's claim on BNC Fiction (432 texts, 16.08M words) vs. BNC Academic (501 texts, 15.62M words) using an **individual text design** flipped intuition completely: **academics use significantly more adjectives** (**857** vs. **575** per 10,000 words; $t(714.67) = -26.78, p < .001$, large effect size $r = .708$, non-overlapping 95% CIs).

## 7. Perspectives from the Field (Practitioner Interviews)

- **Prof. Elena Semino (Director of CASS) — Healthcare Communication:** Showed how corpus linguistics bridges quantitative medical trials and qualitative patient narratives. Auditing the 78 pain words in the **McGill Pain Questionnaire** against the 2B-word **Oxford English Corpus** revealed massive familiarity gaps (*hot/cold* vs. obscure *rasping, taut, lancinating*) and **collocation bias**—patients pick strong collocates of *pain* (*sharp, throbbing*) regardless of intended pain severity.
- **Ruth Avon (Senior Audio Transcriber, CASS) — Spoken Corpus Transcription:** Transcribing 1 hour of audio takes **~8 hours on average** (up to 12 hours for overlapping dialogue) using **Express Scribe** and a 3-pedal USB foot pedal. Her **3-Round Workflow**: (1) fast draft for content and rhythm → (2) detailed pass applying strict conventions (pauses, overlaps, fillers, timestamps) → (3) visual/structural audit (catching closed brackets or `;` typed instead of `:` in speaker tags `E:`/`S:` and avoiding "expectation bias").
- **Prof. Tony McEnery (Lancaster University) — From Symbolic AI to Empirical Corpora:** Moved from brittle 1980s rule-based AI to statistical corpus models after reading Garside, Leech, & Sampson (1987), which reached **96–97% accuracy** on unseen text. Recalls early 1992 labs on the 50k-word *Longman Mini Concordancer* (where student Ilka Mindt built a corpus of Chomsky's own writing to test his claims) and leaves beginners with one golden rule: *"We must never mistake reality for the model. If the model clashes with reality, reality isn't wrong—the model is."*

## 8. Check Your Understanding

### Self-Assessment Quiz

1. **What are concordances in corpus linguistics?**
   - A) A count of how often a word occurs per million words.
   - B) A display of a search term centered in its immediate left and right context.
   - C) An electronic dictionary.
   - D) A collection of books or newspapers.
2. **What is the main reason for using corpora?**
   - A) Other language methods are unreliable.
   - B) Computers always confirm our intuitions.
   - C) Computers help us discover real usage patterns that are hard to spot by hand.
   - D) Corpora can answer every possible language question.
3. **Why is frequency important in corpus linguistics?**
   - A) It shows how prominent or important a word or feature is in actual usage.
   - B) It measures software speed.
   - C) It dictates dictionary definitions.
   - D) It replaces qualitative reading.
4. **What is the difference between absolute frequency and relative frequency?**
   - A) They are the same thing.
   - B) Absolute frequency is always higher.
   - C) Relative frequency applies only to grammar words.
   - D) Absolute frequency is the raw count; relative frequency normalizes it for corpus size.
5. **According to Zipf's law, how are words distributed in a corpus?**
   - A) Roughly equally.
   - B) Every word appears often enough in any corpus.
   - C) Content words outnumber function words.
   - D) Word frequencies drop rapidly with rank, leaving a huge long tail of rare words.
6. **What is the BNC2014?**
   - A) A large general corpus of contemporary British English (~102M words).
   - B) A small corpus of essays.
   - C) A spoken-only corpus.
   - D) A newspaper-only corpus.
7. **What is *semantic prosody*?**
   - A) How evenly a word is spread across texts.
   - B) The rhythm of spoken sentences.
   - C) The typical positive, negative, or neutral evaluative aura a word gets from its context.
   - D) A type of punctuation error.
8. **What is the core warning behind *"Googleology / ChatGPT-logy is bad science"*?**
   - A) AI will replace all linguists.
   - B) Relying blindly on a single opaque, non-replicable tool undermines scientific rigor.
   - C) AI tools can never be used in research.
   - D) Corpora should never use computational methods.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. **B** — Concordances (KWIC) show a search term centered in its surrounding context.
2. **C** — Corpora reveal empirical usage patterns that intuition alone misses.
3. **A** — Frequency measures how common and prominent a feature is in real use.
4. **D** — Absolute = raw hits; relative = normalized (e.g., per million words) so different corpus sizes can be compared fairly.
5. **D** — Frequencies fall steeply with rank (2nd ≈ 1/2 of 1st, 3rd ≈ 1/3, etc.).
6. **A** — BNC2014 (~102M words, written + spoken) is a large general corpus of modern British English.
7. **C** — Semantic prosody is the evaluative attitude a word picks up from its typical co-text (like `sit through` + unpleasant events).
8. **B** — Transparent, replicable evidence and human critical judgment are essential for good science.

&lt;/details&gt;

### Mini-Project Design Prompt

Revisit your warm-up question and draft a 200-word **Corpus Design Proposal** covering: (1) your research question, (2) which corpus you would use or build (and how big it needs to be given Zipf's law), (3) which tags/CQL queries you need, and (4) which of the 7 sampling biases you must watch out for.

## 9. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Concordance (KWIC)** | A table showing every hit of a search term (**node**) centered between its left and right context. |
| **Corpus** (*pl.* **corpora**) | A principled, electronic collection of naturally occurring texts representing a language or variety. |
| **CQL** | *Corpus Query Language* — bracketed syntax (`[hw="walk" pos="V.*"]`) for precise grammatical/semantic searches. |
| **Dispersion** | How evenly a word is spread across different texts, speakers, or genres. |
| **POS Tagging** | Labeling each word with its grammatical part of speech (e.g., CLAWS7 `NN1`, `V.*`). |
| **Relative Frequency** | Raw hit count normalized to a standard scale (e.g., per million words) for fair comparison. |
| **Semantic Prosody** | The positive, negative, or neutral evaluative coloring a word acquires from its usual context. |
| **Zipf's Law** | The rule that a few function words occur constantly while most content words are rare. |

## 10. Further Reading & Useful Links

- **Software & Guides:** [#LancsBox X Download \& Manual](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2F) | [#LancsBox Helpdesk](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2Fhelpdesk%2Fen%2F) | [Visual History of Corpus Tools](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2Fhistory%2F)
- **Statistics & Transcription:** [Lancaster Stats Tools Online](https://www.google.com/search?q=https%3A%2F%2Fcorpus-stats.lancs.ac.uk%2F) | [Lancaster Spoken Language Transcription Guidelines](https://www.google.com/search?q=https%3A%2F%2Fwww.jbe-platform.com%2Fcontent%2Ftable%2F10.1075%2Fijlcr.19001.gab.app3-tab1%3Ffmt%3Dahah%26fullscreen%3Dtrue%26lang%3Den)
- **Key Readings:**
  - Brezina, V. (2025). Corpus linguistics and AI: `#LancsBox X` in the context of emerging technologies. *International Journal of Language Studies*, 19(2), 75–90. [DOI](https://www.google.com/search?q=https%3A%2F%2Fdoi.org%2F10.5281%2Fzenodo.15250820)
  - Brezina, V. (2018). *Statistics in Corpus Linguistics: A Practical Guide* (Ch. 1). Cambridge University Press.
  - Kilgarriff, A. (2007). Last words: Googleology is bad science. *Computational Linguistics*, 33(1), 147–151.
  - McEnery, T., & Brezina, V. (2022). *Fundamental Principles of Corpus Linguistics*. Cambridge University Press.
  - McEnery, T., Xiao, R., & Tono, Y. (2006). *Corpus-Based Language Studies*. Routledge.
- **Research Centre & Study:** [ESRC CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F) | Lancaster Online [MA](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fstudy%2Fpostgraduate%2Fpostgraduate-courses%2Fcorpus-linguistics-distance-ma%2F) & [PGCert](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fstudy%2Fpostgraduate%2Fpostgraduate-courses%2Fcorpus-linguistics-distance-pgcert%2F) in Corpus Linguistics
