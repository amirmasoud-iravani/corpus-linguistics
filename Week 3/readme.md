# Week 3: Corpus-Based Discourse Analysis, Dispersion & Keywords

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://cass.lancs.ac.uk/))
> **Lead Instructors:** Prof. Tony McEnery & Prof. Vaclav Brezina
> **Target Audience:** Beginner to Intermediate (designed for MSc students in NLP & Computational Linguistics)

## Overview & Learning Objectives

Welcome to **Week 3** of this 8-week course on Corpus Linguistics. Having built our toolkit in Weeks 1 and 2—frequency lists, KWIC concordances, collocations, and keywords—we now put those methods to work on real-world **discourse analysis**. Through a landmark Lancaster University case study on how the UK press represents refugees, asylum seekers, immigrants, and migrants (**RASIM**), you will see how quantitative corpus statistics and qualitative close reading reinforce one another. In the practical lab, you will master the **Words** tool in `#LancsBox X` to measure relative frequency, lexical **dispersion**, annotation units (POS and semantic tags), and **keywords**, and you will explore how corpus methods extend across sociology, corporate finance, and international relations.

By the end of Week 3, you will be able to:

- Explain how **corpus linguistics** complements **(Critical) Discourse Analysis (CDA)** through large-scale pattern detection, gisting ("aboutness"), and **triangulation**.
- Design and iteratively refine a **Boolean/wildcard query** to build a specialized press corpus while filtering out lexical "false friends."
- Distinguish **semantic prosody** from **discourse prosody** and identify how **topoi**, quantity metaphors, and coordinated clusters (*"X and Y"*) construct social framing.
- Combine automated quantitative queries with **manual concordance categorization** to detect stance, indirect framing, and subtle representation biases that bag-of-words methods miss.
- Compute and interpret **relative frequency**, **dispersion metrics** (`Range %`, `SD`, `CV`, `Juilland's D`, `DP`, `ARF`), and **keyword statistics** (`Simple Maths`, `Log-Likelihood`, `Percentage Difference`, `Log Ratio`) in **`#LancsBox X`**.
- Analyze **diachronic discourse shifts** (e.g., the "9/11 effect" in UK press coverage of Islam and Muslims, 1998–2009) and explain how corpus methods apply to **corporate financial narratives** and **international relations**.

> **Warm-Up Activity (Step 3.2 — Before You Begin, ≤ 15 Minutes):** Find a recent online news article (for example, from *The Daily Express*, *The Daily Mail*, or *The Guardian*) that mentions refugees, migrants, or asylum seekers. Spend no more than 15 minutes reading it and noting how these groups are described, what metaphors or labels appear, and what stance the article takes. Keep your notes—you will revisit them in the discussion prompt at the end of this module.

## 1. Corpus Linguistics Meets (Critical) Discourse Analysis

### Why Bring Corpora to Discourse Analysis?

Traditional **Critical Discourse Analysis (CDA)** excels at deep, nuanced qualitative readings of how language reproduces power, ideology, and social attitudes—but because it is labor-intensive, an analyst can typically examine only a handful of texts. That opens traditional CDA to two criticisms: **cherry-picking** (selecting texts that confirm a researcher's preconceptions) and **lack of generalizability** (missing broader, cumulative patterns across thousands of texts).

A **corpus-based approach** addresses these limitations through six core characteristics:

1. **Large amounts of data** (millions of words across thousands of documents).
2. **Frequency** counts (identifying what is pervasive vs. marginal).
3. **Co-occurrence and patterns** (collocations, clusters, and recurrent constructions).
4. **Annotation and grouping** (POS tags, semantic categories, and thematic groupings).
5. **Quantification** (normalized rates and distributional proportions).
6. **Statistical significance** (separating systematic patterns from chance variation).

Drawing on **Baker (2006: 10–21, 175–183)**, combining corpus methods with CDA delivers five concrete advantages:

- **Recognizes the "big picture":** Reveals cumulative, "drip, drip, drip" discourse patterns across years of media coverage.
- **Gisting ("aboutness"):** Keywords and frequencies signpost salient themes and entry points into massive archives.
- **Guides closer qualitative analysis:** Points the analyst toward high-impact lexical patterns that deserve detailed reading.
- **Examines large numbers of instances:** Concordance lines let you inspect hundreds of occurrences of a phrase side by side.
- **Triangulation:** Allows you to cross-check linguistic intuitions and validate findings across multiple methods and data slices.

### Core Discourse & Corpus Concepts

| Concept | Definition | Analytical Role in Week 3 |
| :--- | :--- | :--- |
| **Key word / Key cluster** | A word or 2–3 word sequence significantly more frequent in a target corpus than in a reference corpus (accounting for corpus sizes and probability of chance). | Surfaces thematic differences between tabloids and broadsheets or across time periods. |
| **Collocation** | The co-occurrence of two words above chance within a specified span. | Reveals habitual associations (e.g., water metaphors co-occurring with `refugees`). |
| **Semantic prosody** | *"Consistent aura of meaning with which a form is imbued by its collocates"* (Louw, 1993: 157). | Explains how an ostensibly neutral word acquires positive or negative evaluative coloring. |
| **Discourse prosody** | *"A feature which extends over more than one unit in a linear string"* (Stubbs, 2001: 111–112). | Captures evaluative attitude operating across phrases and clauses in discourse context. |
| **Topos (pl. *topoi*)** | Used broadly in the lecture to mean a recurrent **theme** in the data (in narrow CDA theory, a *"warrant for an argument"*—Reisigl & Wodak, 2001; Wodak & van Dijk, 2000). | Organizes hundreds of statistically significant keywords into interpretable argumentative categories (Number, Abuse, Cost, Threat, Plight). |

> **Bridge to NLP & Computational Linguistics:** In modern NLP, corpus-based CDA directly parallels **computational framing analysis**, **media bias detection**, and **stance detection**. While neural classifiers and contextual embeddings can score document-level sentiment or ideology, they often struggle with *indirect framing*, *negation*, and *reported speech*. The Lancaster workflow—automated statistical signposting followed by systematic manual concordance coding—provides a gold-standard blueprint for building interpretable, error-audited NLP pipelines.

## 2. Case Study: Refugees & Asylum Seekers in the UK Press (1996–2005)

To illustrate corpus-based CDA in practice, Prof. Tony McEnery walks through a major ESRC-funded Lancaster University project examining UK national newspaper representations of **RASIM** — **R**efugee(s), **A**sylum **S**eeker(s), **I**mmigrant(s), and **M**igrant(s).

### Building the Corpus: Query Design & Cleaning

Articles published between **1996 and 2005** were harvested from two commercial news archives: **Nexis (LexisNexis)** and **Factiva**. Rather than guessing search terms purely from intuition, the team derived their query iteratively:

1. **Pilot keyword extraction:** Built a small pilot corpus and compared it against the **BNC Sampler** to discover high-keyness domain vocabulary.
2. **Intuition + expansion:** Combined statistically derived keywords with intuitively identified relevant terms and wildcards (`*` = zero or more characters).
3. **Concordancing false friends:** Inspected concordances of wildcard matches (`deport*`) and discovered noise from unrelated words—specifically Spanish football club names (`deportivo`) and behavior/posture (`deportment`)—which were excluded using `AND NOT`.

The resulting finalized Boolean search query was:

```text
refugee OR asylum OR deport* OR immigr* OR emigr* OR migrant
OR "illegal alien" OR "illegal entry" OR "leave to remain"
AND NOT deportivo AND NOT deportment
```

### Corpus Composition: Tabloids vs. Broadsheets

| Subcorpus | Newspapers Included | Articles | Total Words |
| :--- | :--- | ---: | ---: |
| **Tabloids** | *Express*, *Daily Mail* + *Mail on Sunday*, *Daily Mirror* + *Sunday Mirror*, *People*, *Star*, *Sun* | 50,476 | 29,883,001 |
| **Broadsheets** | *Business*, *Guardian* + *Observer*, *Independent* + *Independent on Sunday*, *Telegraph* + *Sunday Telegraph*, *Times* + *Sunday Times* | 100,242 | 87,001,072 |

> **Methodological Note:** Why is the tabloid corpus less than half the word count of the broadsheet corpus? Not because broadsheets are more obsessed with immigration, nor because tabloids ignore the topic, but simply because **broadsheet articles are substantially longer on average than tabloid articles** (and broadsheets also publish more articles overall). Any comparison between the two must therefore use **normalized (relative) frequencies** or statistical tests that account for corpus size.

### Keywords Analysis: Tabloids vs. Broadsheets

Comparing the Tabloid and Broadsheet corpora against each other with a strict statistical threshold (probability of chance $< 1\text{ in }100\text{ billion}$) reveals sharp thematic divisions. Notice that **Plight** is the *only* category where broadsheets have more keywords than tabloids.

| Thematic Category | Sub-Category | Tabloid Keywords | Broadsheet Keywords |
| :--- | :--- | :--- | :--- |
| **1. Query & Related** | Core labels | `emigrated`, `emigrating`, `immigrant`, `immigrants`, `immigration`, `migrants`, `refugee`, `refugees` | `claimant`, `emigre`, `emigres`, `foreign` |
| **2. Entry** *(All Tabloid)* | General / Mode / Place & Route / Legality | `arrivals`, `arrive`, `arrived`, `arriving`, `passengers`; `eurostar`, `ferries`, `ferry`, `container`, `train(s)`, `truck(er)(s)`, `lorries`, `lorry`; `calais`, `channel`, `chunnel`, `dover`, `eurotunnel`, `heathrow`, `tunnel`; `passport(s)`, `smuggle(d/ing)`, `sneak(ed/ing)`, `stowaway(s)` | *(None)* |
| **3. Topoi** | **Number** | `flood`, `flooding`, `hundreds`, `influx`, `number(s)`, `rocketed`, `swamped`, `thousands` | `dozens` |
| | **Abuse** | `abuse(d/ing)`, `bride(s)`, `cheat(ing/s)`, `marriage(s)`, `married`, `marry(ing)`, `racket(eers)`, `scam(s)`, `wedding(s)` | *(None)* |
| | **Cost & Finances** | *'Their' side:* `benefit(s)`, `handout(s)`, `job(s)`, `scroungers`, `spongers` / *'Our' side:* `cost(ing)`, `expense`, `jobless`, `rocketed`, `strain`, `tax(es)`, `taxpayer(s)` | *(None)* |
| | **Threat** | *Crime:* `crime`, `criminal(s)`, `cronies`, `crooks`, `gang(s)`, `gangmasters`, `gangsters`, `murder(ed/er/ers/ing)` / *Terrorism:* `antiterrorism`, `antiterrorist`, `anthrax`, `extremists`, `fanatic(al/s)` | *(None)* |
| **4. Other** | **Residence** | `citizenship`, `claim(ants/ed/ing/s)`, `permit(s)` | *(None)* |
| | **Legality** | `bogus`, `failed`, `fake`, `false`, `genuine`, `illegal(ly/s)`, `legal(ly)`, `posing` | `authentic`, `legitimacy` |
| | **System Issues** | `crisis`, `laws`, `lax`, `loophole`, `mockery` | *(None)* |
| | **Unwelcome** | `boot(ed)`, `crack`, `crackdown`, `deport(ation/ed/ing)`, `kick(ed)`, `leave` | *(None)* |
| **5. Plight** | Suffering & Geopolitical Causes | `desperate(ly)`, `devastated`, `devastating`, `horrific`, `horrified`, `horror`, `misery`, `tragedy`, `tragic(ally)`, `victim(s)` | `airstrikes`, `ceasefire`, `conflict(s)`, `coup`, `displaced`, `dissident(s)`, `earthquake`, `exile(s)`, `genocide`, `holocaust`, `insurgency`, `massacres`, `militants`, `military`, `militia(men/s)`, `nationalism`, `nationalist`, `occupation`, `occupied`, `rebel(s)`, `sanctions`, `survivors` |

Look closely at the **Plight** row: even when both press types express sympathy, they do so differently. Broadsheets frame plight through **geopolitical and structural causes** (`airstrikes`, `conflict`, `genocide`, `insurgency`, `sanctions`), whereas tabloids rely on **emotionalized adjectives and nouns** (`desperate`, `horrific`, `misery`, `tragic`, `victim`).

## 3. Collocates, Key Clusters & Coordination Bias

Keywords tell us what is *different* between tabloids and broadsheets, but they can hide what both press types *share*. To uncover shared framing, the researchers turned to **collocates** and **key clusters**.

### Collocates of `refugees`: Quantity Metaphors vs. Plight

Examining statistically significant collocates of `refugees` ($p < 1 / 100\text{ billion}$) reveals two dominant semantic domains across *both* tabloids and broadsheets:

- **Quantity metaphors** (depicting people as uncontrollable water, animals, cargo, or invading forces):
  - **Tabloid-only** (10 word forms / 6 headwords): `convoy`, `flock`, `flocking`, `herded`, `overcrowded`, `stormed`, `stream`, `swamp`, `swamping`, `swarmed`.
  - **Broadsheet-only** (8 word forms / 5 headwords): `flocked`, `flooded`, `freight`, `load`, `million`, `numbering`, `streamed`, `swells`.
  - **Shared by both** (6 word forms / 4 headwords): `flood`, `flooding`, `pour`, `poured`, `pouring`, `streaming`.
- **Plight collocates:** Roughly balanced across both press types—Tabloid-only (`24` word forms / `18` headwords), Broadsheet-only (`19` / `14`), and Shared (`19` / `16`).

### Key Clusters with `illegal` & Coordination with `and`

Automated n-gram extraction misses phrases where modifying adjectives intervene between `illegal` and the head noun (e.g., *illegal **Albanian** immigrants*, *illegal **teenage** workers*). The researchers therefore sorted concordances of `illegal` to the right and manually grouped clusters into six categories:

1. **Illegal entry**
2. **Illegal residence**
3. **Illegal means**
4. **Illegal work**
5. **Miscellaneous problems**
6. **Clusters with `and`** — coordinating two nouns to create an implied equivalence and merge distinct discourses:
   - *Tabloid-only:* `immigration and crime`, `immigrants and criminals`, `immigration and fraud`, `immigrants and terrorists`, `immigration and terrorism`
   - *Shared (Tabloids & Broadsheets):* `immigration and smuggling`

| `illegal` Cluster Category | Tabloids (per million words) | Broadsheets (per million words) | Tabloid : Broadsheet Ratio |
| :--- | ---: | ---: | ---: |
| **`illegal` [TOTAL]** | **457.10** | **180.31** | **2.54×** |
| `illegal residence` *(largest gap)* | 325.40 | 121.18 | 2.69× |
| `illegal work` | 18.98 | 8.85 | 2.14× |
| `illegal entry` | 11.91 | 7.62 | 1.56× |
| `illegal means` | 0.57 | 0.10 | 5.70× |

## 4. Close Reading at Scale: `POSE AS` and `suffocated` / `drowned`

Quantitative queries pinpoint *where* to look, but only close concordance reading reveals **who is doing what to whom** and what **stance** the newspaper adopts.

### Case Focus 1: The Expression `POSE AS`

Because `posing` emerged as a tabloid keyword under Legality, the team extracted all concordances of the lemma `POSE AS` (general) and those co-occurring with a RASIM term within a $\pm 25$-word window:

| Metric | Tabloids (per million words) | Broadsheets (per million words) | Approximate Ratio |
| :--- | ---: | ---: | ---: |
| `POSE AS` (general corpus) | 24.19 | 8.66 | ~3× |
| `POSE AS` + RASIM ($\pm 25$ words) | 7.16 | 0.89 | ~8× |

Manual coding of every `POSE AS` + RASIM concordance line uncovered **four distinct discourse patterns** and their stance toward RASIM:

| Pattern | Actor (`X`) | Stance & Framing | Tabloids (%) | Broadsheets (%) | Example Headline / Context |
| :--- | :--- | :--- | ---: | ---: | :--- |
| **1a. `X` pose as RAS to gain entry** *(presented as fact)* | beggars, criminals, crooks, fanatics, gangs, militants, spies, terrorists | Positive to tougher measures; **negative to RASIM** | 51.4% | 58.9% | *The Express* (23 Dec 2003 — Plakici trafficking case); *The Times* (11 Oct 2001 — Sarajevo) |
| **1b. `X` pose as RAS to gain entry** *(reported/questioned view)* | *(same)* | Negative to tougher measures; **positive/neutral to RASIM** | 0.0% | 11.5% | Broadsheet reporting that critiques or distances itself from claims of abuse |
| **2. `X` pose as RASIM to expose system flaws** | police, undercover reporters | Positive to tougher measures; **indirectly negative to RASIM** | 22.9% | 16.7% | *Daily Telegraph* (28 Feb 2005 — BBC Radio Five Live); *The People* (5 Jun 2005); *Sunday Times* (28 Sep 1997) |
| **3. RASIM pose as `X` to exploit system / citizens** | artists, athletes, doctors, EU citizens, nurses, scientists, students, tourists, workers | **Negative to RASIM** | 23.4% | 0.0% | *Daily Star* (1 Dec 2002): *"HUNDREDS of asylum seekers are pouring into Britain posing as nurses"* |
| **4. Criminals pose as `X` to harm/exploit RASIM** | aid workers, peacekeepers | **Positive to RASIM** *(sympathetic to victims)* | 1.9% | 0.0% | *The Daily Mail* (15 Mar 2000 — Serbian soldiers posing as peacekeepers at Srebrenica) |

### Case Focus 2: `suffocated` and `drowned` — Direct vs. Indirect Framing

Even in stories about tragic migrant deaths (such as the Dover lorry suffocations or Channel drownings), newspapers frequently attach negative legality framing—either **directly** (labeling the deceased as `illegal immigrants` or `illegal cargo`, e.g., *The Express*, Nov 2000; *Daily Mail*, Jun 2001) or **indirectly** (embedding the tragedy in references to `sneaking in`, `trafficking`, or a `lax` asylum system, e.g., *The Times*, Sep 2005; *The Guardian*, Feb 2001).

| Framing Type | `suffocated` — Tabloids | `suffocated` — Broadsheets | `drowned` — Tabloids | `drowned` — Broadsheets |
| :--- | ---: | ---: | ---: | ---: |
| **Direct attribution** | 28.3% | 19.6% | 36.2% | 23.3% |
| **Indirect framing** | 17.5% | 26.2% | 17.2% | 15.8% |
| **TOTAL negative framing** | **45.8%** | **45.8%** | **53.4%** | **39.0%** |

### Key Conclusions from the RASIM Case Study

1. **Shared negative prosody (~half of tragedy reports):** Overall, there is no statistically significant difference between tabloids and broadsheets in the total proportion of negative framing around `suffocated` and `drowned`—though broadsheets show a (non-significant) tendency toward *indirect* framing, projecting a humane surface while implying victims bore responsibility for travelling illegally.
2. **Blurring of legal definitions:** Despite distinct dictionary and legal meanings for *refugee*, *asylum seeker*, *immigrant*, and *migrant*, UK press usage blurs them together through shared negative collocates and prosodies—justifying the analytical umbrella **RASIM**.
3. **Differences are largely of degree, not kind:** Tabloids express negative stances more frequently and explicitly, while broadsheets carry the majority of positive/counter-discourse stances—yet both draw on the same reservoir of water metaphors and legality frames.
4. **Limits of the Tabloid/Broadsheet binary:** Grouping newspapers into two macro-categories can mask major variation between individual titles (e.g., *Daily Mirror* vs. *Daily Express*, or *The Guardian* vs. *The Daily Telegraph*).
5. **Hybrid methodology is indispensable:** Automated frequency, keyword, and collocation tools must be paired with manual concordance reading to avoid misinterpreting stance and context.

## 5. Quantitative Foundations: Frequency, Dispersion & Keywords in `#LancsBox X`

In Steps 3.9 and 3.10, Prof. Vaclav Brezina introduces the mathematical foundations behind the **`Words`** tool in `#LancsBox X` using the **BNC2014 (v. 2)** corpus (102 million words).

### Relative Frequency & Zipf's Law

Because corpora vary widely in size, raw (absolute) frequencies cannot be compared directly across corpora. Instead, we compute **Relative Frequency (RF)**:

$$\text{RF} = \frac{\text{absolute frequency}}{\text{number of tokens in corpus}} \times \text{basis for normalization}$$

Common normalization bases are per **10,000 words** (default in `#LancsBox X`) or per **1,000,000 words**. In the classic BNC, the top 10 word forms follow a steep **Zipfian drop-off** dominated by grammatical function words:

| Rank | Word | Absolute Frequency (BNC) | Relative Frequency (per 10,000) |
| ---: | :--- | ---: | ---: |
| 1 | `the` | 6,041,234 | 614.49 |
| 2 | `of` | 3,042,376 | 309.46 |
| 3 | `and` | 2,616,708 | 266.16 |
| 4 | `to` | 2,593,729 | 263.82 |
| 5 | `a` | 2,164,238 | 220.14 |
| 6 | `in` | 1,937,819 | 197.11 |
| 7 | `that` | 1,118,985 | 113.82 |
| 8 | `it` | 1,054,279 | 107.24 |
| 9 | `is` | 990,281 | 100.73 |
| 10 | `was` | 881,473 | 89.66 |

*(Register note: In spoken informal English—such as BNC2014 `informal speech`—the #1 most frequent word is not `the`, but **`I`**.)*

### Dispersion: Measuring Distribution Across Texts

A word occurring 30 times across a 6-section corpus could be evenly spread (`5, 5, 5, 5, 5, 5`) or heavily clumped in a couple of files (`10, 2, 1, 0, 12, 5`). **Dispersion** quantifies how evenly a word is distributed across corpus texts or sections so that a single bursty document does not distort your conclusions.

| Dispersion Metric in `#LancsBox X` | What It Measures | Interpretation |
| :--- | :--- | :--- |
| **Range / Range %** | Number (or percentage) of texts in which the word appears at least once. | Higher % = wider coverage across the corpus. |
| **SD (Standard Deviation)** | Spread of per-text frequencies around the mean. | Higher SD = greater variability across texts. |
| **CV (Coefficient of Variation)** | Standard deviation divided by the mean ($\text{SD} / \mu$). | Scale-independent measure of relative unevenness. |
| **Juilland's $D$** | Normalized dispersion index from $0$ to $1$. | $1$ = perfectly even; $0$ = concentrated in one text. |
| **DP (Deviation of Proportions)** | Sum of absolute differences between expected (text-size) and observed proportions, scaled $0$–$1$. | **$0$ = most equally distributed; $1$ = extremely unequally distributed.** |
| **ARF (Average Reduced Frequency)** | Frequency discounted for burstiness/clumping across corpus chunks. | Closer to raw frequency when evenly dispersed; much lower when clumped. |

### Lexical Units in `#LancsBox X`

What counts as a "word"? In `#LancsBox X`'s Words tool, you can switch the unit dropdown to inspect different levels of linguistic abstraction:

- **Token (running word):** A single occurrence of a word form in a text or corpus.
- **Type:** A unique word form in a corpus (`word (lowercase)` or `word (case sensitive)`).
- **Lemma:** All inflected forms belonging to one stem and one word class—by default in `#LancsBox X`, `headword + POS` (e.g., `go_V` groups `go`, `goes`, `went`, `going`, `gone`).
- **Lexeme:** A lemma paired with a specific meaning/semantic category (headword + POS + semantic tag), distinguishing polysemous senses.
- **Annotation-only units:** `class` (broad word classes), `pos` ([CLAWS7 POS tags](https://ucrel.lancs.ac.uk/claws7tags.html)), and `sem` ([USAS semantic tags](https://ucrel.lancs.ac.uk/usas/USASSemanticTagset.pdf)).

### Keywords & Keyword Statistics

Comparing a **Target Corpus ($C$)** against a **Reference Corpus ($R$)** produces three types of items:

- **Positive Keywords (`Keywords +`):** Occur with considerably higher frequency in $C$ than in $R$ (e.g., academic English `Keywords +`: `this`, `however`, `is`, `press`, `et`, `due`, `also`, `figure`, `order`, `therefore`, `different`, `data`, `p.`, `social`, `model`).
- **Negative Keywords (`Keywords -`):** Occur with considerably higher frequency in $R$ than in $C$.
- **Lockwords:** Occur with comparable frequency in both $C$ and $R$.

`#LancsBox X` supports four statistical measures for keyword calculation:

1. **Simple Maths** *(default)* — ratio of normalized frequencies with a smoothing constant $N$ (prevents division by zero and lets you tune preference toward rare vs. frequent words).
2. **Log-Likelihood ($G^2$)** — statistical significance test of frequency difference.
3. **Percentage Difference (%DIFF)** — effect-size measure showing percentage increase/decrease in relative frequency.
4. **Log Ratio** — binary logarithm ($\log_2$) of the ratio of relative frequencies (every $+1$ point means the word is twice as frequent in $C$ as in $R$).

### `#LancsBox X` Walkthrough Examples (BNC2014 v. 2)

1. **Filtering Core Academic Verbs:** Select `academic prose` → change unit to `lemma` (`335,019` lemmas) → filter Term by `_V` (`17,785` verbs) → filter `Range % >= 10` → yields **`550` core academic verbs** (e.g., *calculate, write, establish, reveal, address, highlight, estimate*).
2. **Building & Comparing Custom Subcorpora:** Open the subcorpus dropdown → `new subcorpus` → select `Genre > elanguage` and `Subgenre > E-mail` (`56,000` words) → click the Keyword icon and select whole `elanguage` as reference corpus → top email keywords emerge immediately (`hi`, `wishes`, `email`, `regards`, `carers`, `corpus`, `dear`, `shall`, `Wednesday`).

> **Bridge to NLP & Computational Linguistics:**
> - **Dispersion (`Range %`, `DP`, `ARF`) vs. TF-IDF:** Document frequency (`df`) in TF-IDF is mathematically identical to `Range`. However, `DP` and `ARF` go further by accounting for unequal document lengths and intra-document burstiness—concepts that also motivate **BM25** saturation and **Dirichlet-multinomial** topic models.
> - **Hapax Legomena & Subword Tokenization:** In Worksheet 3 below, you will see that **488,054 out of 858,450 unique lowercase types (~56.9%)** in BNC2014 occur *only once*. That long Zipfian tail is the exact statistical reason modern LLMs abandoned word-level vocabularies for **BPE / WordPiece / Unigram** subword tokenizers.
> - **Simple Maths & Log Ratio vs. Log-Odds:** `#LancsBox`'s Simple Maths smoothing parameter serves the same variance-stabilizing role as **informative Dirichlet priors in Monroe et al. (2008)** for comparing lexical salience across political or social corpora.

## 6. Practical Lab: Worksheet 3 (`#LancsBox X` Words Tool)

Launch **`#LancsBox X`** ([documentation & download](https://lancsbox.lancs.ac.uk/)), load the **BNC2014 (v. 2)** corpus, and open the **Words** tool. Try each task yourself before opening the collapsible answer keys.

### Task 1: Understanding Frequency (BNC2014 Whole Corpus, `word (lowercase)`)

Find the following values using the `Frequency` column filter:

1. Total number of words (types) in the wordlist.
2. The most frequent word in the wordlist.
3. What types of statistical information are shown for that word.
4. Number of words with frequency $\ge 1000$.
5. Number of words with frequency $\ge 100$.
6. Number of words with frequency $\ge 10$.
7. Number of words with frequency $= 1$ (**hapax legomena**).

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 1 Answers&lt;/strong&gt;&lt;/summary&gt;

1. **858,450** unique lowercase word types
2. **`the`**
3. **Absolute Frequency, Relative Frequency, and Dispersion (`Range`, `CV`, `Juilland's D`, `DP`)**
4. Frequency $\ge 1000$: **7,333** words
5. Frequency $\ge 100$: **32,672** words
6. Frequency $\ge 10$: **120,571** words
7. Frequency $= 1$ (*hapax legomena*): **488,054** words (~56.9% of the entire vocabulary!)

&lt;/details&gt;

### Task 2: Understanding Dispersion (BNC2014 Whole Corpus)

- **2a–2b:** First guess which words appear in most English texts, and estimate the percentage of texts containing `research`, `cake`, `think`, `hitherto`, and `february`.
- **2c:** Sort the Words table by **`Range %`** and record the top 5 words and their percentages.
- **2d:** Search for `research`, `cake`, `think`, `hitherto`, and `february` and note their **`Range %`**.
- **2e:** Note their **`DP` (Deviation of Proportions)** values ($0 =$ most equal, $1 =$ most unequal).

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 2 Answers&lt;/strong&gt;&lt;/summary&gt;

- **2c (Top 5 by `Range %`):** `the` (**99.15%**), `to` (**97.05%**), `a` (**96.78%**), `and` (**96.57%**), `of` (**95.85%**)
- **2d & 2e (`Range %` and `DP` comparison):**

| Word | Range % (Texts) | DP (0 = even, 1 = uneven) |
| :--- | ---: | ---: |
| `think` | 22.65% | 0.52 |
| `research` | 8.86% | 0.77 |
| `february` | 5.11% | 0.88 |
| `cake` | 1.74% | 0.88 |
| `hitherto` | 0.31% | 0.98 |

&lt;/details&gt;

### Task 3: Understanding Units (`class`, `pos`, `sem`, `lemma`)

- **3a:** Switch the unit dropdown to `class`, `pos` ([CLAWS7 tagset](https://ucrel.lancs.ac.uk/claws7tags.html)), and `sem` ([USAS tagset](https://ucrel.lancs.ac.uk/usas/USASSemanticTagset.pdf)) to find the top 5 of each.
- **3b:** Switch the unit to `lemma` and filter the `Term` column for nouns (`_N`), verbs (`_V`), and adjectives (`_J`) to find the top 5 of each.
- **3c:** Interpret what the top 5 nouns reveal about everyday British English discourse.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 3 Answers&lt;/strong&gt;&lt;/summary&gt;

**3a — Top 5 Annotation Categories:**

| Rank | Top 5 Word Classes (`class`) | Top 5 POS Tags (`pos`) | Top 5 Semantic Tags (`sem`) |
| ---: | :--- | :--- | :--- |
| 1 | `SUBST` (nouns/substantives) | `NN1` (singular common noun) | `Z5` (grammatical bin) |
| 2 | `VERB` | `JJ` (general adjective) | `Z8` (pronouns) |
| 3 | `PREP` | `II` (general preposition) | `A3` (being) |
| 4 | `ADJ` | `AT` (article) | `Z99` (unmatched) |
| 5 | `PRON` | `NN2` (plural common noun) | `Z1` (personal names) |

**3b — Top 5 Lemmas by Word Class:**

| Rank | Top 5 Nouns (`_N`) | Top 5 Verbs (`_V`) | Top 5 Adjectives (`_J`) |
| ---: | :--- | :--- | :--- |
| 1 | `year` | `be` | `good` |
| 2 | `time` | `have` | `new` |
| 3 | `people` | `do` | `other` |
| 4 | `thing` | `say` | `great` |
| 5 | `way` | `will` | `high` |

**3c — Interpretation:** The top nouns reflect **time** (`year`, `time`), **people/social actors** (`people`, followed further down by `man`, `woman`), and **general objects/processes** (`thing`, `way`)—core conceptual scaffolding needed across both spoken and written registers.

&lt;/details&gt;

### Task 4: Understanding Keywords (SMS Messages vs. Whole `elanguage`)

1. Create a new subcorpus in BNC2014: `genre > elanguage`, `subgenre > SMS messages`, and record its size.
2. Click the **Keyword** icon and choose **`BNC2014 elanguage`** as the reference corpus.
3. Record the top 10 keywords typical of SMS messages.
4. Identify the #1 keyword and check its meaning in context via a KWIC window.
5. Compare the relative frequency of the #1 keyword in `SMS messages` vs. whole `elanguage`.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 4 Answers&lt;/strong&gt;&lt;/summary&gt;

1. **Subcorpus size:** **228k** tokens
2. **Reference corpus:** `BNC2014 elanguage`
3. **Top 10 SMS keywords:** `u`, `lol`, `haha`, `yeah`, `yep`, `ok`, `yeh`, `tho`, `av`, `oh`
4. **1st keyword:** **`u`** — meaning: **2nd person pronoun `'you'`**
5. **Relative frequency comparison:** **4727.86** (in SMS messages) vs. **302.56** (in whole `elanguage`) — over **15.6×** more frequent in SMS.

&lt;/details&gt;

## 7. Core Reading Deep Dive: The 9/11 Effect & Diachronic Discourse Change

The primary Week 3 reading is **Chapter 4 ("The 9/11 effect: change over time")** from **Baker, Gabrielatos, & McEnery (2013)**, [*Discourse Analysis and Media Attitudes: The Representation of Islam in the British Press*](https://www.lancaster.ac.uk/users/moocs/corpus/publications/chpt4-discourse-analysis) (Cambridge University Press), analyzing UK national press coverage of Muslims and Islam from **1998 to 2009**.

### 1. Frequency Spikes & the "Ratcheting Up" Effect

- **Data-archiving caveat:** Nexis UK did not archive all papers in 1998–2000 (missing *Daily Express*, *The Business*, *Daily Star*, *The Sun*, and *The Daily Telegraph* in 1998; the latter three in 1999; *Daily Star* began Dec 2000; *The Business* ceased in 2008). To normalize for missing sources, the authors tracked the **average number of articles per available newspaper per month**.
- **Ratcheting up:** Prior to 9/11, coverage of Islam had actually been *declining* after a late-1998 Balkans peak. The **9/11 attacks (Sept 2001)** produced the sharpest spike, followed by spikes for the **Iraq invasion (2003)**, **Madrid bombings (2004)**, **7/7 London bombings (2005)**, the **UK veiling debate & Danish Muhammad cartoons (2006)**, and **Somalia (2007)**. Crucially, after each spike, coverage subsided—but never back down to pre-spike baselines, creating a cumulative upward ratchet.

### 2. Measuring `CONFLICT` Across Broadsheets and Tabloids

Because broadsheet articles in the corpus are on average **~80% longer** than tabloid articles, the authors used **two complementary metrics** to avoid skew:

- **% of total words referring to `CONFLICT`** (skewed toward broadsheets).
- **Average number of `CONFLICT` tokens per article** (skewed toward tabloids).

Both metrics agreed: `CONFLICT` vocabulary jumped by **~50% after 2001** (triggered by 9/11), peaked in 2001–2004, and—despite a slight post-2003 decline—remained **at least 20% higher than in 2000** at every point through 2009. The link between Islam/Muslims and conflict is therefore a feature of the **UK national press as a whole**, not exclusively tabloids or broadsheets.

### 3. Diachronic Keyword Sets & Conceptual "Shelf Life"

Comparing each year against the other eleven years captures single-year news spikes, while grouping *all* keywords semantically across years reveals multi-year discourse shifts:

| Semantic Keyword Group | Diachronic Trajectory (1998–2009) | Key Analytical Insight |
| :--- | :--- | :--- |
| **Nationalities** | `Yugoslav` (1998–2002) → `Arab(s)` (2000–2004), `Saudi` (2001–2004), `foreign` (2001–2005) → `British` (2003–2007, 2009) | Shift from **international** contexts (up to 2004/5) to **domestic UK** Muslims after 2005. |
| **Terrorism** | `hijack*` (2000–2002), `terrorist(s)` (2001–2005), `terror(ism)` (2001–2002, 2004–2007) → `counterterrorism` (2007, 2009) | Acute terror vocabulary peaks in 2001–2002 and fades by 2008–2009 as institutional `counterterrorism` emerges. |
| **Immigration** | `refugee(s)` (1999–2002) → `asylum`/`seekers` (2000–2005) → `immigration` (2002, 2004–2007) → `migrant(s)`/`migration` (2006–2009) | Clear lexical succession; `migration` carries slightly more positive/economic prosody. Notably, the explicit phrase *`Muslim immigrants`* **never occurs** in the corpus—links are made implicitly. |
| **Hate & Tolerance** | Absent 1998–2000 → sparse 2001–2003 → surges 2004–2009 (`Islamophobia` 2004–2006, `multiculturalism` 2005–2008, `discrimination` 2006–2009) | **Caution against surface counts:** Of 69 cases where `intolerant` collocates with `Islam`, **62** portray *Islam itself* as intolerant (only 7 refer to intolerance *toward* Islam). Of 100 random hits of `Islamophobia` (out of 1,574), **33** use it sarcastically or deny the concept exists. |
| **Sexuality & Gender** | Present 1998–2000 → **absent 2001–2005** → resurfaces 2006–2009 (`homophobia` key from 2006) | **Mirror image of Terrorism** (9/11 temporarily crowds out other topics). When `homosexuals` returns in 2009, its framing flips: in 2000, only **3/106** cases portrayed Islam as homophobic (vs. 5 equating Muslims & gay people as oppressed minorities); in 2009, **35/106** random cases portrayed Muslims/Islam as homophobic. |
| **Veiling** | Minimal before 2004 → peaks in **2006** (`niqab`, `veil`, `hijab`, `burqa`) | Triggered by House of Commons leader Jack Straw's 2006 article. |
| **Extremism** | `hardliners` (1998, 2000) → `fanatic*` (2001) → `militant*` (2002–2006) → `radical*` (2004–2008) → `extremist*` (2005–2009) | The concept of extremism persists throughout, but the press cycles through shifting labels. |

### 4. Personalization (`Muslim(s)` vs. `Islam(ic)`) & Changing R1 Collocates

- **From abstract religion to personalized people:** Between 1998 and 2001, the press favored abstract terms (`Islam` / `Islamic`) over `Muslim(s)`. Between 2003 and 2006, this ratio reversed—by 2006, there were **nearly two references to `Muslim(s)` for every reference to `Islam(ic)`**.
- **R1 Collocates of `Muslim` (126,913 occurrences):** Top #1 slot alternates exclusively between `community` and `world` (`Muslim world` is #1 in 2001–2003, reflecting 9/11). Other major groups include leadership (`Council`, `leaders`, `cleric`), gender (`women` outnumbers `men` in every year except 2002), and event-driven spikes like **`Muslim convert`** in 2008 (linked to terrorism, cruelty, alcoholism, mental illness, and *"easily led"*—far more negative than the 21 pre-9/11 occurrences).
- **R1 Collocates of `Islamic`:** Carries a consistently **more negative, militant discourse prosody** than `Muslim`. `militants` is in the top 10 every year; `extremists` every year except 2000; `terrorism` enters in 2001 and stays in every top 10 thereafter. Compare collectivizers: `Muslim community` (`8,265`) vs. `Islamic community` (`735`), whereas `Islamic group(s)` and `Islamic regime` (a classic example of **convergence**—Hall et al., 1978—where two negatively loaded words reinforce each other) attract terms like `armed`, `outlawed`, `hardline`, and `oppressive`.

## 8. Expert Interviews: Corpus Linguistics Across Disciplines

Week 3 includes three optional "In Conversation" interviews demonstrating how corpus linguistics solves real-world problems in **sociology/CDA**, **accounting & finance**, and **international relations**.

### Prof. Paul Baker — Corpus-Based Critical Discourse Analysis (Step 3.15)

- **Origin & Scope:** Transitioned from qualitative PhD work on *Polari* and representations of gay men to corpus linguistics when faced with massive archives of newspapers, legal debates, magazines, and **Hansard** (UK Parliamentary debates on fox hunting and equalisation).
- **Tool Ecosystem:** Compares **WordSmith Tools** (powerful, paid, complex), **AntConc** (free, ideal for smaller corpora ~200k words), **COHA** (enormous online historical corpus, limited full-text access), and **Sketch Engine** (especially valuable for CDA because its **Word Sketches** separate verbs positioning a social group as grammatical **agent** vs. **patient**).
- **Strengths & Pitfalls:** Corpora expose the cumulative *"drip, drip, drip"* effect of discourse and reduce cherry-picking. However, analysts can easily under- or over-interpret results if they fail to expand concordance lines (missing negation, e.g., *"people who say X are wrong"*), overlook visual/multimodal elements, or fall into a **"difference mindset"** when using keywords (which can be mitigated by comparing against a third or fourth reference corpus to see *similarities* too).
- **Bias & External Context:** Corpus methods **reduce** researcher bias by degree—they never eliminate it completely, because humans still choose queries, statistical cutoffs, and which top keywords to analyze. Furthermore, a corpus reveals *what* patterns exist, not *why*; explaining findings requires looking outside the text to **conditions of production and reception** (e.g., Press Complaints Commission [PCC] records, attitude surveys, historical events like 9/11) and translating technical findings into accessible visual summaries for policymakers and civil-society groups (such as **Engage** at the UK Parliament).

### Prof. Steve Young — Corporate Financial Narratives (Step 3.16)

- **Why Numbers Aren't Enough:** Accounting and finance historically focused on quantitative tables (20–30 pages at the back of an annual report), ignoring the extensive **narrative sections** at the front, press releases, and investor briefings—yet narratives contextualize (and sometimes *spin*) the numbers, covering unquantifiable issues like strategy, customer satisfaction, and **executive remuneration**.
- **Scaling Up with UCREL:** Traditional manual content analysis capped studies at ~200 chairman statements, attracting skepticism over subjectivity and generalizability. Collaborating with computer scientist **Paul Rayson** (Lancaster) and **Martin Walker / Marty Morgan** (Manchester), Young scaled analysis to thousands—and hundreds of thousands—of corporate disclosures.
- **NLP Pipeline Challenge — Structuring Unstructured PDFs:** Because UK firms have full discretion over annual report layouts and headings, the team built automated parsers to extract and parse the **table of contents**, map section headings across unstructured PDFs, and create an **"X-ray" of each firm's annual report**. This enables cross-sectional comparisons of whether a firm's narrative tone actually aligns with its underlying financial numbers.

### Dr. Basil Germond — International Relations & Maritime Security (Step 3.17)

- **Corpus Design in Political Science:** Investigates how the **European Union**—spanning supranational (**Commission**) and intergovernmental (**Council**) bodies as well as major member states (UK, France, Germany)—represents maritime threats and counter-piracy to normalize geopolitical **power projection** beyond EU borders.
- **Data Challenging Academic Orthodoxy:** In EU security scholarship, the *"comprehensive approach to security"* (combining civilian aid, post-conflict reconstruction, and military tools) is treated as a trademark EU doctrine. Yet Germond's preliminary corpus analysis revealed that this expression was **largely absent** in EU maritime security and piracy texts—forcing a reframing of his hypotheses and illustrating how corpus data confronts disciplinary assumptions.
- **Practitioner Impact:** Naval practitioners actively share unclassified documents and engage with corpus discourse findings because they must align their institutional narratives to justify naval budgets and strategic roles.

## 9. Week 3 Self-Assessment Quiz & Discussion Prompt

### Self-Assessment Quiz (Step 3.8)

Test your understanding of the Week 3 lectures before checking the collapsible answers:

1. What is meant by **triangulation**?
2. What does the **asterisk (`*`)** stand for in corpus search queries?
3. What were the **two large corpora** built for the UK press case study?
4. Why was the **tabloid corpus smaller** in word count than the broadsheet corpus?
5. What does the term **`topoi`** refer to in the lecture?
6. What does the acronym **RASIM** stand for?
7. Which **topos keyword** (under Number) occurred as key in the **broadsheets**?
8. What is the **reported finding** regarding differences between broadsheets and tabloids?
9. Which analytical **method was NOT used** in the Week 3 lecture: *Keywords*, *Collocation*, *Concordancing*, or *Colligation*?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers &amp; Explanations&lt;/strong&gt;&lt;/summary&gt;

1. **Use of a range of methods to explore a problem from different perspectives** (e.g., combining quantitative corpus statistics with qualitative CDA).
2. **Zero or more characters** (wildcard matching—e.g., `deport*` matches *deport, deported, deportation, deporting*, as well as false friends like *deportivo* and *deportment*).
3. **Broadsheets corpus** (`100,242` articles; `87,001,072` words) and **tabloids corpus** (`50,476` articles; `29,883,001` words).
4. **Articles in broadsheets are longer** on average than articles in tabloids.
5. **Key themes in the data** (used broadly in the lecture; in narrow CDA, a warrant for an argument).
6. **Refugee(s), Asylum Seeker(s), Immigrant(s), and Migrant(s)**.
7. **`dozen` / `dozens`** (whereas tabloids used `flood`, `swamped`, `influx`, `hundreds`, `thousands`, `rocketed`).
8. **The differences found between broadsheets and tabloids are a matter of degree** (not an absolute binary opposition).
9. **Colligation** (the lecture used keywords, collocates, key clusters, and concordances, but not colligation).

&lt;/details&gt;

### Reflection & Discussion Prompt (Step 3.14)

Return to the news article you selected in the **Warm-Up Activity (Step 3.2)**:

- Do any of the patterns identified in the 1996–2005 RASIM case study (e.g., quantity/water metaphors, `illegal` clusters, `pose as` framing, emotionalized vs. geopolitical plight, or blurring of legal categories) appear in your contemporary article?
- What *new* lexical features, topoi, or framing strategies are entering RASIM discourse today that were absent from the 1996–2005 dataset?

## 10. References, Tools & Further Reading

### Software & Tagset Documentation
- **`#LancsBox X` Software & Manual:** [https://lancsbox.lancs.ac.uk/](https://lancsbox.lancs.ac.uk/)
- **CLAWS7 Part-of-Speech Tagset:** [https://ucrel.lancs.ac.uk/claws7tags.html](https://ucrel.lancs.ac.uk/claws7tags.html)
- **USAS Semantic Tagset:** [https://ucrel.lancs.ac.uk/usas/USASSemanticTagset.pdf](https://ucrel.lancs.ac.uk/usas/USASSemanticTagset.pdf)

### Core & Supplementary Readings
- **Baker, P. (2006).** *Using Corpora in Discourse Analysis.* London: Continuum.
- **Baker, P., Gabrielatos, C., & McEnery, T. (2013).** *Discourse Analysis and Media Attitudes: The Representation of Islam in the British Press.* Cambridge: Cambridge University Press. ([Chapter 4 excerpt](https://www.lancaster.ac.uk/users/moocs/corpus/publications/chpt4-discourse-analysis) | [Book page](http://www.amazon.co.uk/Discourse-Analysis-Media-Attitudes-Baker-ebook/dp/B00B4V6FR6/tag=futur-lan-21))
- **Gablasova, D., Brezina, V., & McEnery, T. (2017a).** Exploring learner language through corpora: comparing and interpreting corpus frequency information. *Language Learning*, 67(S1), 130–154.
- **Germond-Duret, C., Sanderson, C., & Germond, B. (2024).** [Representation of the sea by HMG: Strategies for communication](https://cass.lancs.ac.uk/wp-content/uploads/2024/09/CASS-BRIEFING-16-Representation-of-the-sea-by-HMG-.pdf). ESRC Centre for Corpus Approaches to Social Science (CASS), Lancaster University.
- **Louw, B. (1993).** Irony in the text or insincerity in the writer? The diagnostic potential of semantic prosodies. In M. Baker, G. Francis, & E. Tognini-Bonelli (Eds.), *Text and Technology*, 157–176.
- **Stubbs, M. (2001).** *Words and Phrases: Corpus Studies of Lexical Semantics.* Oxford: Blackwell.
- **Spanish Reading:** Jiménez Yáñez, R.-M. (2014). [Metadiscurso y persuasión: estudio de editoriales de periódicos españoles sobre la muerte de Osama Bin Laden](http://www.dissoc.org/ediciones/v08n04/DS8%284%29Jimenez.html). *Discurso & Sociedad*, 8(4), 589–622.
- **Portuguese Reading:** Neto, J. G. S., & dos Santos, M. F. S. (2016). [As marcas linguísticas na construção das representações discursivas de vítima em inquéritos policiais](http://ojs.letras.up.pt/index.php/APL/article/view/1579). *Revista da Associação Portuguesa de Linguística*, 2, 351–379.

### Researcher Profiles & Optional Videos
- **Prof. Paul Baker:** [Research Profile](http://www.ling.lancs.ac.uk/profiles/paul-baker) | [Corpus-Based Discourse Analysis Presentation](https://www.lancaster.ac.uk/users/moocs/corpus/people/baker-wk3/index.htm)
- **Prof. Steve Young:** [Research Profile](http://www.lancaster.ac.uk/lums/people/steven-young)
- **Dr. Basil Germond:** [Research Profile](http://www.lancaster.ac.uk/ppr/about-us/people/basil-germond)
