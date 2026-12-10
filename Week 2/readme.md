# Week 2: Collocations, Keywords, Diachronic Change & Statistical Foundations

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://cass.lancs.ac.uk/))
> **Lead Instructors:** Prof. Tony McEnery & Prof. Vaclav Brezina
> **Target Audience:** Beginner to Intermediate (designed for MSc students in NLP & Computational Linguistics)

## Overview & Learning Objectives

Welcome to **Week 2** of this 8-week course on Corpus Linguistics. In Week 1, we explored raw frequency lists and KWIC concordances—and quickly noticed a core limitation: the top 10 most frequent words in almost any English corpus look virtually identical (`the`, `of`, `and`, `to`, `a`, `in`...). To uncover meaning, discourse framing, and historical shifts at scale, we have to **manipulate frequency statistically**. Week 2 introduces the two workhorse analytical techniques of corpus linguistics—**collocation** and **keywords**—alongside diachronic corpus analysis, collocation networks in `#LancsBox X`, and the foundations of statistical inference.

By the end of Week 2, you will be able to:

- Define **collocation** and distinguish it from **colligation**, **semantic preference**, and **discourse prosody**.
- Configure collocation parameters (**span/window**, **frequency thresholds**, **sentence boundaries**) and explain why **Mutual Information (MI)**, **Dice / Log Dice**, **t-score**, **Log-Likelihood**, and **Delta P** surface very different collocates.
- Identify and interpret **keywords** across two corpora using statistical tests (**chi-square** and **log-likelihood**), dispersion checks, and the four common keyword categories.
- Analyze **diachronic language change** across matched corpora (the Brown family, 1931–2006), distinguishing declining words, emerging/increasing words, and **lock words**.
- Use **`#LancsBox X` GraphColl** to compute association measures, filter collocates by lemma and part of speech, and construct multi-node **collocation networks**.
- Distinguish **descriptive** vs. **inferential statistics**, interpret **$p$-values**, **95% confidence intervals**, and **effect sizes**, and separate statistical significance from linguistic meaningfulness.
- Connect corpus methods to cognitive theory (**Lexical Priming**) and the historical roots of statistical NLP (**LOB**, **CLAWS**, and the **BNC**).

> **Warm-Up Activity (Before You Begin — 2 Minutes):** Without using a dictionary or search engine, write short definitions for two everyday words: **`diamond`** and **`cause`**. Keep your notes—you will test your linguistic intuition against real corpus data at the end of this module.

## 1. Collocation: Words & the Company They Keep

### Why Raw Frequency Isn't Enough

If you rank words by raw frequency in a general English corpus, grammatical function words dominate the top of the list (for example, in the lecture's sample corpus: `1. the (64,420)`, `2. of (31,109)`, `3. and (27,002)`, `4. to (26,062)`, `5. a (21,972)`, `6. in (18,978)`, `7. is (9,961)`, `8. that (9,896)`, `9. was (9,368)`, `10. it (9,298)`). Because top-10 frequency lists look much the same across corpora, corpus linguists examine **how words co-occur with other words** rather than counting words in isolation.

### Formal Definition

> **Collocation:** *"The systematic co-occurrence of words in use"* — identified statistically across text and discourse.

Rooted in J. R. Firth's famous maxim (*"You shall know a word by the company it keeps"*), collocation captures the habitual lexical partnerships that shape a word's meaning and form multi-word building blocks of language—such as `telephone – operator`, `back – front` (*back to front*, *front and back*), and `tell – story` (*tell me a story*).

Consider the word **`diamond`** in the British National Corpus (BNC). Its statistically strong collocates include:

> `multichip`, `solitaire`, `sapphire`, `jubilee`, `bingo`, `bracelet`, `graphite`, `brooch`, `cluster`, `necklace`, `waterfall`, `moth`, `ruby`, `presenter`, `ring`, `earrings`, `eternity`, `pearl`, `paste`, `engagement`, `shaped`, **`tricks`**, `rings`, `tiger`, `pin`, `anne`, `atoms`, `celebrated`, `dogs`, `rough`, `gold`, `dealer`, `shapes`, `mining`, `anniversary`, `victoria`, `neil`, `stone`, `queen`, `wedding`

Most people easily intuit jewelry terms (`ring`, `gold`, `wedding`, `sapphire`), yet corpus evidence immediately surfaces less obvious senses—such as `jubilee` / `anniversary` (60th anniversary), `graphite` / `atoms` (chemistry), `neil` (Neil Diamond), and **`tricks`** (from the card game Bridge, where *diamonds* is a suit used to win tricks).

### Core Collocation Parameters

Before computing collocates, you must specify three operational settings:

1. **Span (Collocation Window):** How many words to the left and right of the target **node** word are counted. A symmetric span of **`±5 words` (`5L–5R`)** is empirically productive in English (narrower windows like `2L–2R` capture tighter syntactic phrases). Notice that collocates can appear on either side of the node—for instance, in BNC concordances of `company`, `keep`/`keeps` occurs both left (*keeps me company*) and right (*a word may be known by the company it keeps*).
2. **Minimum Frequency Threshold:** Setting a floor (e.g., at least `10` co-occurrences in a 100M-word corpus, or `> 5` in `#LancsBox` default settings) filters out chance one-off pairings.
3. **Sentence Boundaries:** Whether the collocation window stops at punctuation/sentence boundaries (Prof. Tony McEnery recommends stopping at sentence boundaries so unrelated sentences do not bleed together, though some researchers allow crossing them).

### Comparing Collocation Statistics: `company` and `love` in the BNC

Ranking collocates by **raw co-occurrence frequency** simply rediscovers function words and punctuation. Choosing an **association measure** balances co-occurrence frequency against **exclusivity** (how uniquely tied two words are compared to their overall corpus frequencies).

#### Case Study A: Collocates of `company` (BNC, Top 10)

| Rank | Raw Frequency (Co-occ. / Corpus Freq.) | Mutual Information — MI (Co-occ. / Corpus Freq. / MI) | Dice Coefficient (Co-occ. / Corpus Freq. / Dice) |
| :--- | :--- | :--- | :--- |
| 1 | `the` (26,151 / 6,041,234) | `ec-listed` (5 / 6 / 8.62) | `insurance` (446 / 7,027 / 0.0190) |
| 2 | `,` (10,307 / 5,014,383) | `anglo-persian` (6 / 8 / 8.47) | `parent` (311 / 3,728 / 0.0143) |
| 3 | `a` (8,314 / 2,164,238) | `worshipful` (34 / 49 / 8.36) | `shares` (340 / 8,386 / 0.0141) |
| 4 | `of` (7,039 / 3,042,376) | `anglo-iranian` (9 / 13 / 8.36) | `record` (350 / 14,808 / 0.0128) |
| 5 | `.` (5,969 / 4,713,133) | `clothworkers` (11 / 17 / 8.26) | `limited` (314 / 10,312 / 0.0125) |
| 6 | `to` (5,553 / 2,593,729) | `'64` (8 / 13 / 8.19) | `says` (482 / 39,194 / 0.0122) |
| 7 | `'s` (4,863 / 783,990) | `2/2` (6 / 12 / 7.89) | `'s` (4,863 / 783,990 / 0.0118) |
| 8 | `and` (4,726 / 2,616,708) | `beller` (5 / 12 / 7.62) | `holding` (261 / 7,963 / 0.0109) |
| 9 | `in` (4,689 / 1,937,819) | `petrobras` (7 / 17 / 7.61) | `has` (1,608 / 256,480 / 0.0109) |
| 10 | `that` (2,619 / 1,118,985) | `d'oyly` (13 / 35 / 7.46) | `private` (287 / 17,572 / 0.0100) |

#### Case Study B: Collocates of `love` (BNC: 22,265 hits in 1,983 texts across 100M words)

| Rank | Raw Frequency (Co-occ.) | MI Score (Score) |
| :--- | :--- | :--- |
| 1 | `of` (3,345) | `affair` (6.3261) |
| 2 | `i` (3,282) | `fallen` (5.8542) |
| 3 | `and` (2,973) | `falling` (5.5687) |
| 4 | `in` (2,879) | `fell` (5.0409) |
| 5 | `to` (2,804) | `fall` (4.9721) |
| 6 | `the` (2,306) | `god` (4.4238) |
| 7 | `you` (2,288) | `making` (3.7614) |
| 8 | `with` (1,947) | `story` (3.5276) |
| 9 | `for` (1,192) | `'d` (3.4879) |
| 10 | `a` (1,151) | `true` (3.3484) |

**Key Practical Lesson:** **MI** measures affinity/exclusivity, but it mathematically **overstates association for very rare words** (e.g., `ec-listed` appearing 5 times out of 6 total corpus occurrences in just 1 text). Always pair MI with a sensible frequency cutoff (e.g., `>= 10`), or use **Dice / Log Dice**, which balances exclusivity with higher-frequency, generalizable collocates (`insurance`, `parent`, `shares`, `limited`).

> **NLP & Computational Linguistics Bridge:** Pointwise Mutual Information (PMI)—the exact same mathematical quantity as corpus MI—is foundational to distributional semantics. Classic word embeddings like Word2Vec Skip-Gram with Negative Sampling (SGNS) implicitly factorize a shifted PMI matrix (Levy & Goldberg, 2014). Understanding MI's low-frequency bias also explains why NLP pipelines apply subsampling, smoothing, or minimum count thresholds when extracting multi-word expressions (MWEs) and training co-occurrence models.

## 2. Beyond Lexical Co-Occurrence: Colligation, Semantic Preference & Discourse Prosody

Before extending collocation to grammar, semantics, and attitude, keep two basic units distinct:
- **Word form:** A word exactly as it appears in running text (e.g., `fighting`, `fought`).
- **Lemma:** The base dictionary headword subsuming its inflectional variants (e.g., `fight`).

Collocation sits at the lexical level, but words also form systematic co-occurrence patterns at three higher levels of abstraction:

| Level | Definition | Course Examples | NLP / CompLing Parallel |
| :--- | :--- | :--- | :--- |
| **Collocation** | Habitual co-occurrence between specific lexical words/lemmas. | `tell – story`, `diamond – ring`, `love – affair` | MWE extraction, bigram/skip-gram PMI |
| **Colligation** | Strong affinity between a word and a **grammatical class** (POS category). | `he` + **verbs**; `Mrs`/`Mr` + **proper nouns**; determiners + **nouns** | POS-conditioned n-grams, dependency templates |
| **Semantic Preference** | Relation between a lemma/word-form and a **set of semantically related words** (Stubbs, 2001, p. 65). | `diamond` + **precious stones** (*pearl, ruby, sapphire*); `glass of` + **drinkable liquids** (*wine, sherry, champagne, beer, water, juice, brandy, milk, whisky, gin, vodka, cider, lager*) | Selectional preferences, semantic frame / slot filling |
| **Discourse Prosody** | Co-occurrence with a related set of words/phrases that **expresses speaker attitude** (often hidden/evaluative; Stubbs, 2001, p. 65; cf. Bill Louw's semantic prosody). | **`CAUSE`** + **negative/unpleasant events** (general corpus: `problem(s)` 1,806, `damage` 1,519, `death(s)` 1,109, `concern` 598, `disease` 591, `cancer` 572, `pain` 514, `trouble` 471; environmental corpus: *blindness, cancer, damage, depletion, harm, loss, ozone, radiation, warning*) | Implicit sentiment analysis, connotation frames, stance detection |

Notice how **`cause`** illustrates why corpus evidence outperforms intuition: dictionary definitions typically describe *cause* as a neutral verb ("to make something happen"), yet real-world usage overwhelmingly pairs it with undesirable outcomes (*accident, anger, chaos, crisis, doubt, hurt, suffering, upset*). Similarly, `happen` often carries a negative discourse prosody (*happen + UNPLEASANT THINGS*).

## 3. Keywords, Diachronic Change & Multi-Methods

### The Keyword Method

A **keyword** in corpus linguistics is not simply a "topic tag" chosen by a human—it is a **statistical discovery**:

1. Build two word frequency lists: typically a smaller **target (specialized) corpus** and a much larger **reference corpus** (or two comparable equal-sized corpora).
2. Run a statistical comparison test—such as **chi-square ($\chi^2$)** or **log-likelihood ($G^2$)**—to identify words whose frequency in the target corpus is **statistically significantly higher** (positive keywords) or lower (negative keywords) than expected compared to the reference corpus.
3. Apply practical safeguards:
   - Set a **statistical significance cutoff** (or inspect the top `10`, `50`, or `100` keywords).
   - Set a **minimum frequency threshold** (e.g., `>= 20` occurrences).
   - Check **dispersion across texts** (e.g., occurring in at least `20` different texts) and inspect **concordances** to verify the keyword is genuinely characteristic of the corpus rather than concentrated in one paragraph of a single document.

#### Four Common Categories of Keywords

| Keyword Type | What It Reveals | Course Examples |
| :--- | :--- | :--- |
| **1. Proper nouns** | Who or where the texts are about. | `Clegg`, `Ghana` |
| **2. Style & genre markers** | Register, formality, or historical era (often grammatical words). | `must`, `betwixt` |
| **3. Spelling idiosyncrasies** | Regional or orthographic conventions (e.g., US vs. UK English). | `color` vs. `colour` |
| **4. "Aboutness" words** | A telegraphic summary of the corpus's core themes. | `politics`, `recipe` |

**Why keywords matter:** Human speakers are notoriously poor at predicting word frequencies accurately due to cognitive biases. Keywords provide **replicable, unbiased signposts** for linguistic, cultural, and discursive analysis.

### Tracking Change Over Time & Lock Words (Baker, 2011)

Keywords can be extended beyond two-corpus comparisons to study **diachronic language change**. Prof. Tony McEnery illustrates this with **Paul Baker (2011)**, *"Times may change but we'll always have money"*, which compares four matched corpora from the **Brown Family** of written, published British English:

- **Corpora:** `1931`, `1961` (LOB), `1991`, and `2006` (built across Lancaster and Freiburg universities)—each `1 million` words (`500` samples of `2,000` words spanning news, general prose, academic writing, and fiction).
- **Method:** Because Baker compared **four** corpora simultaneously rather than two, he used the **Coefficient of Variance** across very frequent words (`> 1,000` occurrences across all corpora) to identify words with the highest and lowest frequency variation over 75 years.

| Trajectory (1931 → 2006) | Linguistic Categories & Examples | Cultural / Linguistic Interpretation |
| :--- | :--- | :--- |
| **Declining Most** | • Terms of address: `Mr`, `Mrs`, `sir`<br>• Stronger modal verbs: `shall`, `must`, `should`<br>• Longer forms: `cannot`, `upon`, `half` | • **Informalization** of British society<br>• **Democratization** (less imposition of strong obligation)<br>• **Densification** (replacing longer forms with compact ones) |
| **Lock Words** *(locked in place)* | • Weaker modality: `can`, `could`, `would`<br>• *Wh-* words: `who`, `what`, `whether`, `where`<br>• Body parts: `hand`, `face`, `head`, `body`, `eyes`<br>• Core nouns: `life`, `world`, `government`, `money` | Enduring structural grammar and constant human/social preoccupations whose frequency stays remarkably steady across decades. |
| **Increasing Most** | • Contracted forms: `it's`, `didn't`, `I'm`, `don't`<br>• Digits over spelled numbers: `34` vs. `thirty four`<br>• Social terms: `family`, `children`, `child`, `people`, `social`, `health`, `help` | • **Densification** (packing more information into fewer characters/words) & informalization<br>• Rising public discourse around health, welfare, and social life |

In the lecture's 1931–2006 trend chart, three words epitomize these trajectories: **`Mrs`** steadily drops (from ~375 down to ~122), **`money`** remains flat as a classic lock word (~306–332), and **`health`** climbs sharply (from ~152 to nearly 500 by 2006).

#### Case Study: `children` — Statistical Keyword Meets Social Salience

`children` ranks among the **top 10 most increasing words** from 1931 to 2006, and concordances reveal a striking shift in framing:
- **1931:** Typically appears inside traditional family groupings (*"women and children"*, *"men, women and children"*).
- **2006 (and 1990s BNC):** Increasingly framed through **moral panics, safeguarding, and policy concerns** (*childhood obesity, paedophiles, poor literacy, poverty, knives, AIDS, adoption, protection from media advertising, parental smoking, asthma, safeguarding and promoting children's welfare*). Children are increasingly positioned as both **victims and threats**—illustrating how a statistical keyword can overlap with a socially prominent cultural keyword carrying interlocking, sometimes contradictory meanings.

### Multi-Methods: Corpora as Part of a Toolbox

Prof. McEnery concludes the lecture series with a crucial methodological reminder: **corpora can answer some questions exceptionally well, and others not at all.** Corpus linguistics should never be isolated from other linguistic, historical, or social-science methods. Think of corpus analysis as one powerful tool in a broader **multi-method toolbox** that meshes **quantitative scale** (patterns impossible to see by hand and eye alone) with **qualitative depth** (close reading of concordances, discourse analysis, ethnography, or experiments).

> **NLP & Computational Linguistics Bridge:** Corpus keyword extraction directly parallels **TF-IDF**, **log-odds ratios with informative Dirichlet priors** (Monroe et al., 2008), and **diachronic lexical semantic change** benchmarks (e.g., SemEval-2020 Task 1). Dispersion filtering is especially valuable in NLP: a single outlier document can easily skew corpus-level TF-IDF or log-likelihood scores unless you also track document frequency.

## 4. Association Measures & Collocation Networks in `#LancsBox X` (GraphColl)

### Seven Criteria for Evaluating Collocations

In `#LancsBox` **GraphColl** (Brezina, McEnery & Wattam, 2015; Gablasova, Brezina & McEnery, 2017), collocation is evaluated across **seven dimensions**:

1. **Distance:** The collocation window/span (e.g., `L5, R5`).
2. **Frequency:** How often the node and collocate co-occur ($O_{11}$).
3. **Exclusivity:** How uniquely the collocate associates with the node relative to its frequency elsewhere.
4. **Dispersion:** How evenly the collocation is distributed across texts and subcorpora.
5. **Directionality (`Delta P`):** Whether the association is symmetrical or asymmetrical—does the node predict the collocate ($P(\text{collocate} \mid \text{node})$) as strongly as the collocate predicts the node ($P(\text{node} \mid \text{collocate})$)?
6. **Type-token distribution:** Competition among different collocate types around the node.
7. **Connectivity (Collocation Networks):** Expanding beyond **first-order collocates** around a single node to compute collocates of collocates (**second-order collocates**) and cross-associations across multiple nodes, revealing the broader semantic network of a discourse.

### Reference Table: 14 Collocation Association Measures in GraphColl

In a standard $2 \times 2$ contingency table for a node and candidate collocate, $O_{11}$ is the observed co-occurrence frequency, $E_{11}$ is the expected co-occurrence frequency by chance, $R_1, R_2$ are row totals, and $C_1, C_2$ are column totals:

| ID | Statistic | Formula | Primary Profile |
| :--- | :--- | :--- | :--- |
| 1 | **Freq. of co-occurrence** | $O_{11}$ | Pure frequency (non-exclusive; surfaces function words) |
| 2 | **MU** | $\frac{O_{11}}{E_{11}}$ | High exclusivity, favors infrequent pairs |
| 3 | **MI (Mutual Information)** | $\log_2 \frac{O_{11}}{E_{11}}$ | High exclusivity, favors infrequent pairs (use freq. cutoff) |
| 4 | **MI2** | $\log_2 \frac{O_{11}^2}{E_{11}}$ | Exclusive + balanced frequency |
| 5 | **MI3** | $\log_2 \frac{O_{11}^3}{E_{11}}$ | Frequent + moderately exclusive |
| 6 | **LL (Log-Likelihood)** | $2 \sum_{i,j} O_{ij} \log \frac{O_{ij}}{E_{ij}}$ | Significance-based; favors frequent, less exclusive pairs |
| 7 | **Z-score** | $\frac{O_{11} - E_{11}}{\sqrt{E_{11}}}$ | Deviation from expected frequency |
| 8 | **T-score** | $\frac{O_{11} - E_{11}}{\sqrt{O_{11}}}$ | Frequent + non-exclusive (high-frequency collocations) |
| 9 | **DICE** | $\frac{2 \times O_{11}}{R_1 + C_1}$ | Exclusive + balanced frequency |
| 10 | **LOG DICE** *(GraphColl default)* | $14 + \log_2 \frac{2 \times O_{11}}{R_1 + C_1}$ | Standardized (max 14), exclusive + balanced frequency; ideal across corpora of different sizes |
| 11 | **LOG RATIO** | $\log_2 \frac{O_{11} \times R_2}{O_{21} \times R_1}$ | Effect-size ratio of relative frequencies |
| 12 | **MS (Minimum Sensitivity)** | $\min\left(\frac{O_{11}}{C_1}, \frac{O_{11}}{R_1}\right)$ | Conservative bidirectional association |
| 13 | **DELTA P** | $\frac{O_{11}}{R_1} - \frac{O_{21}}{R_2} \;;\; \frac{O_{11}}{C_1} - \frac{O_{12}}{C_2}$ | **Directional** (forward & backward predictive power) |
| 14 | **Cohen's $d$** | $\frac{\text{Mean}_{\text{in window}} - \text{Mean}_{\text{outside window}}}{\text{pooled SD}}$ | Standardized effect size across texts |

**Mapping Measures on Frequency vs. Exclusivity:**
- **Exclusive & Infrequent:** `MU`, `MI`
- **Exclusive & Balanced:** `DICE`, `LOG DICE`, `MI2`
- **Frequent & Moderately Exclusive:** `MI3`
- **Frequent & Non-Exclusive:** `LL`, `T-score`, `Raw Freq.`

### Hands-On Walkthrough: GraphColl in `#LancsBox X`

Prof. Vaclav Brezina demonstrates **GraphColl** on the **BNC2014 v2** corpus (`88,171` texts, ~`102M` words) using the search term **`imagination`**:

1. **Search Summary:** `imagination` appears **`1,944` times** (`19` per million words) in `1,277 / 88,171` texts. Out of `4,543` co-occurring words in a default `5L–5R` window, **`34` qualify as collocates** under GraphColl's default filters (`Log Dice > 6`, `Freq > 5`).
2. **Reading the Table & Quick Concordances:** Collocates are sorted by **Log Dice** by default (`captured` is #1 with `Log Dice = 8.8`, followed by `figment`). Hovering over any collocate displays quick concordance lines in context that can be copied (`Ctrl+C` / `Cmd+C`) directly into reports.
3. **Reading the Collocation Graph (4 Visual Channels):**
   - **Center:** The search **node** (`imagination`), acting like a magnet.
   - **Distance (Edge Length):** Closer to the node = stronger association (`captured` and `figment` sit closest).
   - **Left / Right Position:** Collocates appearing mostly before the node sit on the left (*vivid, overactive, stretch, lack, beyond*); collocates appearing mostly after sit on the right (*technologies, captured, invention*).
   - **Circle Size:** Frequency of co-occurrence with the node.
   - **Circle Color (Blue → Red):** Overall frequency of the collocate **anywhere in the corpus**. For example, `beyond` is red because it is a very frequent preposition throughout the corpus—making *beyond imagination* a frequent but non-exclusive pairing.
4. **Switching Units & Filtering by POS:**
   - Default unit is `word (lowercase)`, with options for case-sensitive words, `lemma`, `pos`, `sem`, etc.
   - Switching to **`lemma`** groups inflections and attaches POS tags (e.g., `creativity_N`).
   - Hover over the **Collocate** column header, click the filter icon, type **`_N`** (nouns) or **`_V`** (verbs), check the box, and click **Apply to all** to isolate grammatical collocations.
5. **Building Multi-Node Collocation Networks:**
   - Searching multiple terms in the same graph—e.g., `alcohol` and `[hw="drug" pos="N.*"]` (the noun lemma *drug/drugs*)—generates a **collocation network** with unique collocates at the top/bottom and **shared collocates** bridged in the middle.
   - Clicking the **`i` (information)** icon opens a summary overview table listing all **`17` shared collocates** (*cannabis, drink, smoking, problems, booze, misuse, influence, illicit, reduce*, etc.) and their exact co-occurrence statistics with both nodes.

## 5. Practical Lab: Worksheet 2 (`#LancsBox X` GraphColl)

> **Setup:** Open `#LancsBox X` ([lancsbox.lancs.ac.uk](https://lancsbox.lancs.ac.uk/)), select the **BNC2014 v2** corpus, and open the **GraphColl** tool.

### Task 1: Finding Collocates & Comparing Association Measures

In GraphColl, **remove both default filters** (`Log Dice` and `Frequency`) by clicking the blue filter icons and selecting **`Delete from all`**. Search for each expression below, sort by **Log Dice**, **MI**, and **Freq. (collocation)**, and record the top collocate for each measure:

1. `alcohol`
2. `sex`
3. `[hw="drug" pos="N.*"]` *(CQL query for noun forms of "drug")*
4. `FOOD` *(smart search for the semantic category of food)*

> **Reflection Tip:** Notice any bizarre top MI results? Inspect their corpus frequencies—even a massive MI score is rarely meaningful if a token occurs only once or twice in the entire corpus. Re-apply frequency filters to see how cleanly noise disappears.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 1 Answers (BNC2014 v2)&lt;/strong&gt;&lt;/summary&gt;

| Search Term | Top Log Dice Collocate | Top MI Collocate (Unfiltered) | Most Frequent Collocate |
| :--- | :--- | :--- | :--- |
| `alcohol` | `consumption` | `teetotalers` | `and` |
| `sex` | `sex` | `flowerpot/boiler/suv`, `cumulative`, `gjm` *(etc.)* | `the` |
| `[hw="drug" pos="N.*"]` | `alcohol` | `&investigational` | `the` |
| `FOOD` | `and` | `gene-support` | `the` |

**Why these results happen:** Without a frequency floor, **MI** elevates ultra-rare tokens, typos, and tokenization artifacts (`&investigational`, `flowerpot/boiler/suv`). **Raw frequency** surfaces function words (`the`, `and`). **Log Dice** surfaces meaningful, balanced collocates (`alcohol – consumption`, `drug – alcohol`).

&lt;/details&gt;

### Task 2: Interpreting Collocation Graphs (`alcohol`)

Reset all filters by removing all graphs and starting a new search so the **default filters (`Frequency > 5` & `Log Dice > 6`)** are active.

- **2a.** Before searching, list at least five words you personally associate with `alcohol`.
- **2b.** Search for `alcohol` in GraphColl (default `word (lowercase)`, Log Dice). Which of your 2a associations appear in the graph?
- **2c.** Change the unit setting in the top bar from `word (lowercase)` to `lemma`. How does the graph change?
- **2d.** Click the filter icon on the `Collocate` column, type `_N`, check the box, and click `Apply to all` so only noun lemmas appear. Sort by `Freq (collocation)`. What are the **five most frequent nouns** associated with `alcohol`, and how often do they co-occur? *(Optional: right-click `Freq (collocation)` and assign it to `Edge length` to pull the most frequent nouns closest to the node.)*

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 2 Answers&lt;/strong&gt;&lt;/summary&gt;

- **2b.** Typical top collocates appearing in the BNC2014 graph include: `consumption`, `smoking`, `tobacco`, `alcohol`, `drugs`, `drinking`, `intake`, `drug`, `abuse`, `misuse`, etc.
- **2c.** POS labels (e.g., `_N`, `_V`) are added to each lemma. Words that function as multiple parts of speech—such as `drink`, `abuse`, and `ban`—now split into separate noun vs. verb items in both the table and the graph.
- **2d.** Five most frequent noun lemmas co-occurring with `alcohol` in BNC2014:
  1. **`Drug`** (`274`)
  2. **`Consumption`** (`198`)
  3. **`Alcohol`** (`110`)
  4. **`Use`** (`103`)
  5. **`Tobacco`** (`96`)

&lt;/details&gt;

### Task 3: Creating & Interpreting Collocation Networks

Reset all settings and switch the unit back to **`word (lowercase)`** with default filters (`Frequency > 5`, `Log Dice > 6`). In the same GraphColl workspace, search first for `alcohol` and then for `[hw="drug" pos="N.*"]`.

- **3a.** Record the number of **collocate candidates** (top number) and **collocates matching statistical criteria** (bottom highlighted number) for each node.
- **3b.** Examine the **shared collocates** in the center of the network and open the overview table via the **`i`** icon. How many shared collocates are there, and what semantic/thematic contexts do they fall into?
- **3c.** Interpret your findings from a corpus-based discourse analysis perspective: what discourses around alcohol and drug use appear in BNC2014, and what does this suggest about British society?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Task 3 Answers&lt;/strong&gt;&lt;/summary&gt;

- **3a.** Collocate counts in BNC2014:

| Search Term | Collocate Candidates | Collocates Matching Statistical Criteria |
| :--- | :---: | :---: |
| `alcohol` | `6,354` | `93` |
| `[hw="drug" pos="N.*"]` | `13,927` | `144` |

- **3b.** There are **`17` shared collocates**, clustering into four clear themes:
  - **Consumption:** `drink`, `drinking`, `smoking`
  - **Morality / legality:** `illicit`, `misuse`
  - **Specific substances:** `alcohol`, `cannabis`, `booze`, `cocaine`
  - **Addiction / harm / intervention:** `abuse`, `use`, `addiction`, `misuse`, `problems`, `reduce`
- **3c.** The shared network highlights a strong public discourse centered on **substance abuse, addiction, and harm reduction** rather than purely recreational use. Because alcohol co-occurs tightly alongside illicit substances (`cannabis`, `cocaine`), British public discourse treats alcohol and drugs within a connected framework of social/health problems—indicating both that substance misuse is a prominent concern and that it is openly acknowledged and discussed.

&lt;/details&gt;

## 6. Statistics Meets Corpus Linguistics

In Step 2.19, Prof. Vaclav Brezina introduces how statistics underpins corpus linguistics as an empirical science. Two complementary definitions frame the field:
- **Formal (Diggle & Chetwynd):** *"Statistics is a science of collecting and interpreting data."*
- **Practical (Brezina):** *"Statistics is a discipline which helps us make sense of quantitative data."*

### Three Core Things Statistics Does

1. **Generalize (Averages):** Instead of listing every observation—e.g., adjective frequencies across `11` randomly sampled British fiction writers in the BNC—we summarize the group with a single representative value:
   - **Mean:** Sum of all values divided by the number of observations (`591.41` in the lecture dataset).
   - **Median:** The middle value when observations are sorted (`567` in the lecture dataset), which is robust to extreme outliers.
2. **Find Relationships (Correlation & Regression):** Plotting adjective frequencies (x-axis) against verb frequencies (y-axis) for British fiction writers and fitting a **regression line** reveals an **inversely proportional relationship**—writers who use more adjectives tend to use fewer verbs, and vice versa.
3. **Build Models:** Models use tractable mathematical equations to approximate complex real-world phenomena. For example, approximating the area of Great Britain geometrically—rectangle (poor fit), circle (poor fit), **triangle** (best fit: $\text{Area} = \frac{\text{base} \times \text{height}}{2} \approx 234,000\text{ km}^2$)—gets remarkably close to reality. Models are never perfect, but they capture essential structure in messy linguistic data.

### Descriptive vs. Inferential Statistics & the Four Levels of Analysis

| Level | Statistical Area | Core Question | Typical Tools / Outputs |
| :--- | :--- | :--- | :--- |
| **1. Data Exploration** | Descriptive | *What are the main tendencies and patterns in the data?* | Frequencies, dispersion, means, medians, standard deviations, collocations, visualizations (e.g., **geo-mapping** travel destinations in the BNC: *London* #1, UK cities, *Paris*, *Rome*, *New York*) |
| **2. Evidence Against Chance** | Inferential | *Is the observed difference due to chance, or does it generalize to the population?* | Statistical tests (t-test, ANOVA, $\chi^2$, log-likelihood), **$p$-values**, **95% confidence intervals** |
| **3. Magnitude of Effect** | Effect Sizes | *How large is the difference in standardized terms?* | **Cohen's $d$**, correlation **$r$**, Log Ratio |
| **4. Interpretation** | Linguistic & Social Theory | *Is the effect linguistically and socially meaningful?* | Qualitative concordance reading, sociolinguistic / discourse theory |

### Hypothesis Testing, $p$-Values & Confidence Intervals

Suppose we test the sociolinguistic hypothesis ($H_1$) that men and women use a linguistic feature differently:
1. Formulate the **null hypothesis ($H_0$):** *There is no difference between how men and women use the feature.*
2. Collect data (e.g., male corpus = `16`, female corpus = `14`) and run an appropriate statistical test.
3. Interpret the **$p$-value**—the probability of observing results at least as extreme as yours **if $H_0$ were true**:
   - **$p < 0.05$ (5% cutoff):** Statistically significant evidence to **reject $H_0$**.
   - **$p \ge 0.05$:** Not enough evidence to reject $H_0$. Crucially, **we never "accept" $H_0$**—we simply lack sufficient evidence and may need more data.
4. **Visualizing Inference with 95% Confidence Interval Error Bars:**
   - **No overlap** between two corpora's 95% CI error bars → guaranteed statistically significant difference.
   - **Large overlap** → not statistically significant.
   - **Small overlap** → run a formal statistical test to confirm.

> **Crucial Takeaway for NLP Researchers:** **Statistical significance** ($p$-value), **practical importance** (effect size), and **linguistic meaningfulness** are **three separate dimensions**. On massive modern corpora (100M+ tokens), tiny, trivial differences routinely achieve $p < 0.001$—always report effect sizes and dispersion alongside $p$-values!

## 7. Perspectives from the Field (Practitioner Interviews)

### Prof. Geoffrey Leech: From Filing Cabinets to LOB, CLAWS & the BNC

In an inspiring historical conversation recorded shortly before his passing in August 2014 ([Geoffrey Leech Memorial Website](http://wp.lancs.ac.uk/geoffreyleech/)), Prof. Leech traces the birth of modern corpus linguistics and statistical NLP:

- **1960s Pre-Computer Corpora (UCL):** Senior colleague **Randolph Quirk** launched the *Survey of English Usage*, recording spontaneous speech on reel-to-reel tape (transcribed by **Jan Svartvik** and **Sidney Greenbaum**; colleagues included **David Crystal** and **Norman Fairclough**) and storing the entire paper corpus in **fireproof metal cabinets**—feeding into *A Grammar of Contemporary English*.
- **Building the LOB Corpus (1970s):** Inspired by **Nelson Francis** and **Henry Kučera's** 1M-word American **Brown Corpus**, Leech and colleagues at Lancaster set out to build a matching 1M-word British corpus. After copyright hurdles with 500 publishers and exhausting a £3,200 Longman grant, Norwegian scholar **Stig Johansson** (Oslo) and computational specialist **Knut Hofland** (Bergen) joined forces—creating the **Lancaster–Oslo–Bergen (LOB)** corpus and founding **ICAME** (*International Computer Archive of Modern English*).
- **The Statistical Turn in NLP (`CLAWS`):** Using the tagged Brown Corpus (borrowed on magnetic tape from Francis and Kučera) as a **training corpus**, Leech, **Roger Garside**, and **Ian Marshall** built **CLAWS**. Moving from Greene and Rubin's ~70%-accurate rule-based **TAGGIT** to a **probabilistic/hybrid tagger** boosted POS-tagging accuracy to **~96%**, helping spark the statistical revolution in NLP (documented in *The Computational Analysis of English*, 1987) and leading to collaboration with **Fred Jelinek's** speech/MT group at IBM.
- **The British National Corpus (1991–1995):** A landmark industry–university collaboration (Oxford University Press, Lancaster University for annotation, Longman for spoken data) producing 100M words—including 10M words of transcribed spontaneous speech.

### Prof. Michael Hoey: Lexical Priming & Collocation in the Mind

In his interview ([Michael Hoey Obituary](https://news.liverpool.ac.uk/2021/09/15/obituary-emeritus-professor-michael-hoey/)), Prof. Michael Hoey (*Lexical Priming: A New Theory of Words and Language*, Routledge, 2005) asks a deeper question: *Why do words collocate in the first place?*

- **From Statistics to Psychology:** No corpus represents any single human's exact linguistic experience, yet corpora simulate the cumulative exposure that shapes our mental lexicon. Hoey defines collocation as a **psychological phenomenon**—the product of **memories of how language has occurred to us**—for which corpus statistics provide empirical evidence.
- **Semantic & Repetition Priming:** Psycholinguistic reaction-time experiments (dating to the 1970s) show that seeing `cow` speeds up recognition of `milk`, whereas `horse` slows down `milk` (in Western cultures, though not in Mongolia—proving priming is cultural/experiential). In **repetition priming**, even an arbitrary pair (`onion` → `scarlet`) speeds up recognition on later encounters, showing we store encountered word strings rather than immediately discarding exact wording into abstract rules.
- **Everyday Evidence of Priming:**
  - Explaining fluency on the fly, plagiarism detection, literary allusion, and long-distance lexical cohesion (e.g., Julian Barnes's *Flaubert's Parrot*).
  - **Subconscious collocation:** A Liverpool schoolboy who insisted he had never heard the word `threadbare` still wrote `carpet` as his very first association—its top corpus collocate.
  - **Pragmatic priming in childhood:** Hoey's two-and-a-half-year-old grandson learned to push away books he disliked by saying *"maybe later"*—having absorbed both the collocation and its pragmatic meaning (a polite "no") from his father.
- **Language Learning Implication:** Echoing Krashen's distinction between *knowing a language* (subconscious priming) and *knowing about a language* (explicit grammar/translation rules), over-analytical grammar-translation instruction can hinder spoken fluency when learners lack spoken priming.

## 8. Knowledge Check & Week 2 Discussion Exercise

### Self-Check Quiz (10 Questions)

Test your understanding of Week 2 concepts before expanding the answer key:

1. **What is collocation (a refined definition)?**
   - A) Random variation among words.
   - B) Systematic co-occurrence relationships between words in use.
   - C) A statistic that compares the co-occurrence of two words.
   - D) Equivalence of meaning of two or more words.
2. **Which of these is a prototypical example of a collocation?**
   - A) `tell – story`
   - B) `surprisingly – unsurprisingly`
   - C) `a – the`
   - D) `help – aid`
3. **What is a colligation?**
   - A) A strong affinity of a word for another word.
   - B) A strong affinity of a word for a grammatical class.
   - C) A statistic that compares the co-occurrence of two words.
   - D) A grammatical category of a word.
4. **Which of these is an example of a colligation?**
   - A) `telephone – operator`
   - B) `Mr – proper noun`
   - C) `back – front`
   - D) `SUBJECT – VERB – OBJECT`
5. **What is a semantic preference?**
   - A) A relationship between a word and a set of other words that form a semantic category.
   - B) A relationship between a word and a set of other words that do not form a semantic category.
   - C) A relationship between a word and other words that form a grammatical category.
   - D) A relationship between a word and a set of other words that do not form a grammatical category.
6. **Which of these is an example of semantic preference?**
   - A) `He – verb`
   - B) `DRINKABLE LIQUIDS – PRECIOUS STONES`
   - C) `corpus – linguistics`
   - D) `glass of – DRINKABLE LIQUIDS`
7. **What is discourse prosody?**
   - A) Collocations that reveal speaker socio-economic status.
   - B) The way that words in a corpus can collocate with a related set of words or phrases, often revealing (hidden) attitudes.
   - C) Intonation patterns in speech.
   - D) Two words that do not go together.
8. **Which of these is an example of discourse prosody?**
   - A) `New – York`
   - B) `happen – PRECIOUS STONES`
   - C) `happen – UNPLEASANT THINGS`
   - D) `hair – LENGTH`
9. **What is the keyword method?**
   - A) A method of identifying words that are statistically significantly more frequent in one corpus as compared with another corpus.
   - B) A method of identifying words that speakers find important in a corpus.
   - C) A method of identifying words that are 'key' for a particular corpus.
   - D) A statistical procedure which identifies words which co-occur with other words.
10. **What is a lock word?**
    - A) A type of a keyword.
    - B) A word that has more or less the same frequency over time.
    - C) A word that steadily becomes more frequent.
    - D) A word that steadily becomes less frequent.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answer Key &amp; Explanations&lt;/strong&gt;&lt;/summary&gt;

1. **B** — Collocation is the systematic co-occurrence relationship between words in use (statistics merely operationalize/measure it).
2. **A** — `tell – story` is a classic lexical collocation; `a – the` are function words, `help – aid` are synonyms, and `surprisingly – unsurprisingly` are antonyms.
3. **B** — Colligation captures a word's affinity for a grammatical category (POS class) rather than a specific lexical word.
4. **B** — `Mr – proper noun` pairs a specific word with a grammatical class.
5. **A** — Semantic preference links a word/lemma to a set of words forming a semantic category (Stubbs, 2001).
6. **D** — `glass of – DRINKABLE LIQUIDS` (*wine, water, beer, juice, milk...*).
7. **B** — Discourse prosody reveals evaluative or hidden speaker attitudes through habitual collocation patterns.
8. **C** — `happen – UNPLEASANT THINGS` reflects an evaluative negative prosody (just like `cause`).
9. **A** — The keyword method statistically compares word frequencies across two corpora (e.g., via chi-square or log-likelihood).
10. **B** — Lock words remain steady ("locked in place") in frequency across diachronic time periods (Baker, 2011).

&lt;/details&gt;

### Week 2 Discussion Exercise: Testing Intuition Against Corpus Evidence

Revisit the two dictionary definitions you wrote in the Warm-Up Activity for **`diamond`** and **`cause`**:
1. How well did your definitions capture real-world usage compared to the BNC collocates (e.g., `diamond – tricks`, `jubilee`, `atoms`, and the overwhelmingly negative discourse prosody of `cause`)?
2. How does this gap between human introspection and empirical corpus evidence affect how we design lexicons, annotation guidelines, or evaluation benchmarks in NLP?

## 9. Quick Glossary, Readings & Resources

### Quick Glossary

| Term | Concise Definition |
| :--- | :--- |
| **Collocation** | Systematic, statistically identifiable co-occurrence of words in text and discourse. |
| **Node / Span** | The target search word (**node**) and the window of surrounding words (**span**, e.g., `5L–5R`) examined for collocates. |
| **Association Measure** | A statistic (e.g., `MI`, `Log Dice`, `LL`, `t-score`, `Delta P`) quantifying collocation strength by balancing frequency and exclusivity. |
| **Colligation** | Strong co-occurrence affinity between a word and a grammatical class (e.g., `Mrs` + proper noun). |
| **Semantic Preference** | Co-occurrence between a word/lemma and a set of semantically related words (e.g., `glass of` + drinkable liquids). |
| **Discourse Prosody** | Evaluative or attitudinal meaning carried by a word's habitual collocational environment (e.g., `cause` + negative events). |
| **Keyword** | A word whose frequency is statistically significantly higher (or lower) in a target corpus than in a reference corpus. |
| **Lock Word** | A frequent word whose usage remains steady ("locked in place") across diachronic corpora over time. |
| **Collocation Network** | A graph linking a node to its first-order collocates, second-order collocates, and cross-associations with other nodes. |
| **Lexical Priming** | Hoey's psycholinguistic theory that every encounter with a word primes our memory for its collocates, grammar, and pragmatics. |
| **Effect Size** | A standardized measure (e.g., Cohen's $d$, $r$, Log Ratio) quantifying the *magnitude* of a difference, distinct from a $p$-value. |

### Core & Further Readings

- **Core Reading 1 (Collocation Measures):** Gablasova, D., Brezina, V., & McEnery, T. (2017). [Collocations in Corpus-Based Language Learning Research: Identifying, Comparing, and Interpreting the Evidence](https://onlinelibrary.wiley.com/doi/abs/10.1111/lang.12225). *Language Learning*, 67(S1), 155–179. ([Full text link](http://onlinelibrary.wiley.com/doi/10.1111/lang.12225/full))
- **Core Reading 2 (Diachronic Variation):** Baker, P. (2010). Chapter 3: [Diachronic Variation](https://www.lancaster.ac.uk/users/moocs/corpus/publications/diachronic-variation.pdf), in *Sociolinguistics and Corpus Linguistics*. Edinburgh University Press.
- **Collocation Networks:** Brezina, V., McEnery, T., & Wattam, S. (2015). [Collocations in context: A new perspective on collocation networks](http://www.jbe-platform.com/content/journals/10.1075/ijcl.20.2.01bre). *International Journal of Corpus Linguistics*, 20(2), 139–173.
- **Diachronic Keywords & Lock Words:** Baker, P. (2011). 'Times may change but we'll always have money.' *Journal of English Linguistics*, 4(1), 65–88.
- **Wordlists & Keywords:** Archer, D. (Ed.) (2009). *What's in a Word-list?* Ashgate.
- **Lexical Priming:** Hoey, M. (2005). *Lexical Priming: A New Theory of Words and Language*. Routledge.
- **Advanced Reading 1:** McEnery, T., & Wilson, A. (2001). Chapter 1 of [*Corpus Linguistics*](https://www.lancaster.ac.uk/users/moocs/corpus/publications/corpus-linguistics.pdf). Edinburgh University Press.
- **Advanced Reading 2:** Buchstaller, I. (2011). ['Quotations across the generations: A multivariate analysis of speech and thought introducers across 5 decades of Tyneside speech'](https://www.lancaster.ac.uk/users/moocs/corpus/publications/buchstaller.pdf). *Corpus Linguistics and Linguistic Theory*, 7(1), 59–92. ([DOI: 10.1515/cllt.2011.004](http://www.degruyter.com/view/j/cllt.2011.7.issue-1/cllt.2011.004/cllt.2011.004.xml))
- **Multilingual Collocation Readings (Spanish & Portuguese):**
  - Alonso, M. [Hacia una definición del concepto de colocación: de J. R. Firth a I. A. Mel'čuk](http://ruc.udc.es/dspace/bitstream/handle/2183/5383/RL_1-1.pdf?sequence=1)
  - Corpas, G. [En torno al concepto de colocación](http://www.euskaltzaindia.eus/dok/euskera/11643.pdf)
  - Mendes, A., & Antunes, S. (2016). [Collocations in Portuguese: A corpus-based approach to lexical patterns](http://repositorio.ul.pt/bitstream/10451/30691/1/Mendes_Antunes_collocations_cross_draft_2016.pdf). Helsinki: Société Néophilologique, pp. 141–166.
  - Mota, M. A. (2005). Variação e Mudança linguística, ainda e sempre. *Actas do XX Encontro Nacional da APL*, Lisboa, pp. 127–138; Pereira, L. A. (1994). *Como se combinam as palavras?* Lisboa, FLUL.

### Tools, Optional Videos & Lancaster Programmes

- **Software & Guide:** [`#LancsBox X` & User Guide](https://lancsbox.lancs.ac.uk/) | [ESRC CASS](https://cass.lancs.ac.uk/)
- **Optional Research Talks (Step 2.18):**
  - [Geoffrey Leech — History of Corpus Linguistics](https://www.lancaster.ac.uk/users/moocs/corpus/people/leech-wk1/index.htm)
  - [Richard Xiao — Comparable and parallel corpora](https://www.lancaster.ac.uk/users/moocs/corpus/people/xiao-wk1a/index.htm)
  - [Richard Xiao — Translation universal hypotheses re-evaluated from the Chinese perspective](https://www.lancaster.ac.uk/users/moocs/corpus/people/xiao-wk1b/index.htm)
- **Tributes & Postgraduate Study:** [Geoffrey Leech Memorial Website](http://wp.lancs.ac.uk/geoffreyleech/) | [Michael Hoey Obituary](https://news.liverpool.ac.uk/2021/09/15/obituary-emeritus-professor-michael-hoey/) | Lancaster Distance [MA Programme](https://www.lancaster.ac.uk/study/postgraduate/postgraduate-courses/corpus-linguistics-distance-ma) & [PGCert](https://www.lancaster.ac.uk/study/postgraduate/postgraduate-courses/corpus-linguistics-distance-pgcert/)
# 📚 Corpus Linguistics: Method, Analysis, Interpretation (Week 2)

*Course delivered by Lancaster University (ESRC Centre for Corpus Approaches to Social Science — CASS)*

Welcome to the Week 2 repository module for **Corpus Linguistics**. Building upon the foundational frequency lists introduced in Week 1, this week explores how to manipulate and exploit frequency data to uncover deeper linguistic, cognitive, and social insights. We cover core methodological techniques—**collocation**, **colligation**, **semantic preference**, **discourse prosody**, **keyword analysis**, **diachronic change / lock words**, and **corpus statistics**—alongside the mathematical formulas behind **14 collocation association measures**, practical tutorials and **Worksheet 2** solutions using **`GraphColl`** in `#LancsBox X`, and conversations with pioneering linguists.

---

## 📑 Table of Contents

1. [Collocation, Colligation, and Related Features](#-1-collocation-colligation-and-related-features)
   * [1.1 What is Collocation?](#11-what-is-collocation)
   * [1.2 Setting Collocation Parameters](#12-setting-collocation-parameters)
   * [1.3 Measuring Collocation: Raw Frequency vs. MI vs. Dice (`company`)](#13-measuring-collocation-raw-frequency-vs-mi-vs-dice-company)
   * [1.4 Colligation, Semantic Preference, and Discourse Prosody](#14-colligation-semantic-preference-and-discourse-prosody)
2. [Keywords, Change Over Time, and Lock Words](#-2-keywords-change-over-time-and-lock-words)
   * [2.1 What are Keywords?](#21-what-are-keywords)
   * [2.2 Case Study: Diachronic Change & Lock Words in British English (Baker, 2011)](#22-case-study-diachronic-change--lock-words-in-british-english-baker-2011)
   * [2.3 Corpus Linguistics in a Multi-Method Toolbox](#23-corpus-linguistics-in-a-multi-method-toolbox)
3. [Collocation Theory & The 14 Association Measures (`GraphColl`)](#-3-collocation-theory--the-14-association-measures-graphcoll)
   * [3.1 Seven Criteria for Identifying Collocations](#31-seven-criteria-for-identifying-collocations)
   * [3.2 Mathematical Equations for the 14 Association Measures](#32-mathematical-equations-for-the-14-association-measures)
   * [3.3 Mapping Association Measures by Frequency vs. Exclusivity](#33-mapping-association-measures-by-frequency-vs-exclusivity)
4. [Practical Lab: `GraphColl` Tutorial & Worksheet 2 Solutions](#-4-practical-lab-graphcoll-tutorial--worksheet-2-solutions)
   * [4.1 Step-by-Step Guide & Reading a `GraphColl` Visualization](#41-step-by-step-guide--reading-a-graphcoll-visualization)
   * [4.2 Worksheet 2 Summary & Answers (BNC2014 v2.0)](#42-worksheet-2-summary--answers-bnc2014-v20)
5. [Expert Conversations: History & Cognitive Theory](#-5-expert-conversations-history--cognitive-theory)
   * [5.1 Prof. Geoffrey Leech: The History of Modern Corpora, LOB, CLAWS & BNC](#51-in-conversation-with-prof-geoffrey-leech-the-history-of-modern-corpora-lob-claws--bnc)
   * [5.2 Prof. Michael Hoey: Collocation in the Mind & Lexical Priming](#52-in-conversation-with-prof-michael-hoey-collocation-in-the-mind--lexical-priming)
6. [Statistics Meets Corpus Linguistics](#-6-statistics-meets-corpus-linguistics)
   * [6.1 Three Core Functions of Statistics](#61-three-core-functions-of-statistics)
   * [6.2 Descriptive vs. Inferential Statistics & Hypothesis Testing](#62-descriptive-vs-inferential-statistics--hypothesis-testing)
   * [6.3 Four Levels of Statistical Analysis & Data Visualization](#63-four-levels-of-statistical-analysis--data-visualization)
7. [References & Further Reading](#-7-references--further-reading)

---

## 🔗 1. Collocation, Colligation, and Related Features

*Based on Lectures 2.3 & 2.4 (Transcripts & Slide Handouts) by Prof. Tony McEnery*

While basic frequency lists show the most common words in a corpus, the top 10 words across almost any English corpus are identical grammatical function words (*the, of, and, to, a, in, is, that, was, it*). To uncover how meaning is constructed in discourse, we manipulate frequency data through **collocation**.

### 1.1 What is Collocation?

> *"You shall know a word by the company it keeps."* — J.R. Firth (1957)

**Collocation** is the systematic co-occurrence of words in text and discourse—words that frequently appear in one another's context and, as a consequence, begin to determine or influence one another's meanings (e.g., *telephone–operator*, *back–front*, *tell–story*).

* **Intuition vs. Empirical Reality (`diamond` in the BNC):**
  * While human intuition predicts jewelry and gemstone collocates for `diamond` (*solitaire, sapphire, jubilee, bracelet, brooch, cluster, necklace, ruby, ring, earrings, eternity, pearl, paste, engagement, rough, gold, stone, wedding*), corpus data also surfaces **`tricks`**—highlighting the card game **Bridge**, where *diamonds* are one of the four suits used to win rounds ("tricks").

---

### 1.2 Setting Collocation Parameters

When extracting collocates around a **node word** (the word of interest), analysts configure three key parameters:
1. **Collocation Window (Span):** Typically set at **$\pm 5$ words** ($5$ words to the left and $5$ words to the right of the node), which empirical corpus research has shown to be the most productive window.
2. **Minimum Frequency Threshold:** Often set to a minimum of **$10$ co-occurrences** so that rare, accidental pairings in a $100\text{-million-word}$ corpus are excluded.
3. **Sentence Boundaries:** Analysts decide whether to allow the $\pm 5$ window to cross sentence boundaries or stop at sentence breaks (McEnery prefers stopping at sentence boundaries).

---

### 1.3 Measuring Collocation: Raw Frequency vs. MI vs. Dice (`company`)

Searching for the node word **`company`** (e.g., *keeps the two of us company*, *company keeps his music alive*) demonstrates why raw co-occurrence frequency alone yields mostly punctuation and high-frequency function words, and why statistical **association measures** are essential:

| Rank | 1. Ranked by Raw Co-occurrence Frequency | 2. Ranked by Mutual Information (MI) | 3. Ranked by Dice Coefficient |
| :---: | :--- | :--- | :--- |
| **1** | `the` ($26,151$ coll. / $6,041,234$ corp.) | `ec-listed` ($\text{MI} = 8.62$ \| $5$ coll. / $6$ corp.) | `insurance` ($\text{Dice} = 0.0190$ \| $446$ coll.) |
| **2** | `,` ($10,307$ coll. / $5,014,383$ corp.) | `anglo-persian` ($\text{MI} = 8.47$ \| $6$ coll. / $8$ corp.) | `parent` ($\text{Dice} = 0.0143$ \| $311$ coll.) |
| **3** | `a` ($8,314$ coll. / $2,164,238$ corp.) | `worshipful` ($\text{MI} = 8.36$ \| $34$ coll. / $49$ corp.) | `shares` ($\text{Dice} = 0.0141$ \| $340$ coll.) |
| **4** | `of` ($7,039$ coll. / $3,042,376$ corp.) | `anglo-iranian` ($\text{MI} = 8.36$ \| $9$ coll. / $13$ corp.) | `record` ($\text{Dice} = 0.0128$ \| $350$ coll.) |
| **5** | `.` ($5,969$ coll. / $4,713,133$ corp.) | `clothworkers` ($\text{MI} = 8.26$ \| $11$ coll. / $17$ corp.) | `limited` ($\text{Dice} = 0.0125$ \| $314$ coll.) |
| **6** | `to` ($5,553$ coll. / $2,593,729$ corp.) | `'64` ($\text{MI} = 8.19$ \| $8$ coll. / $13$ corp.) | `says` ($\text{Dice} = 0.0122$ \| $482$ coll.) |
| **7** | `'s` ($4,863$ coll. / $783,990$ corp.) | `2/2` ($\text{MI} = 7.89$ \| $6$ coll. / $12$ corp.) | `'s` ($\text{Dice} = 0.0118$ \| $4,863$ coll.) |
| **8** | `and` ($4,726$ coll. / $2,616,708$ corp.) | `beller` ($\text{MI} = 7.62$ \| $5$ coll. / $12$ corp.) | `holding` ($\text{Dice} = 0.0109$ \| $261$ coll.) |
| **9** | `in` ($4,689$ coll. / $1,937,819$ corp.) | `petrobras` ($\text{MI} = 7.61$ \| $7$ coll. / $17$ corp.) | `has` ($\text{Dice} = 0.0109$ \| $1,608$ coll.) |
| **10** | `that` ($2,619$ coll. / $1,118,985$ corp.) | `d'oyly` ($\text{MI} = 7.46$ \| $13$ coll. / $35$ corp.) | `private` ($\text{Dice} = 0.0100$ \| $287$ coll.) |

* **Key Takeaway:**
  * **Raw Frequency** surfaces ubiquitous function words and punctuation that simply occur everywhere.
  * **Mutual Information (MI)** compares how often two words occur *together* vs. *apart*, highlighting exclusive, high-affinity terms (*ec-listed, anglo-persian, worshipful, clothworkers, d'oyly*), though it overstates very low-frequency items unless a minimum frequency cutoff (e.g., $\ge 10$) is applied.
  * **Dice / Log Dice** balances exclusivity and higher frequency, surfacing core business collocates (*insurance, parent, shares, limited, holding, private*) with less bias toward rare words than MI.

---

### 1.4 Colligation, Semantic Preference, and Discourse Prosody

Looking through the lens of collocation reveals three distinct linguistic phenomena:

1. **Colligation:** The systematic attraction between a word and a **particular grammatical class** rather than an individual word:
   * `he` colligates with **verbs**
   * `Mrs` colligates with **proper nouns**
   * **determiners** colligate with **nouns**
2. **Semantic Preference** *(developed by Bill Louw; Stubbs, 2001: 65)*: The relation between a lemma or word-form and a **set of semantically related words**:
   * `diamond` $\rightarrow$ precious stones (*pearl, ruby, sapphire*).
   * `glass of` (BNC) $\rightarrow$ **drinkable liquids** (*wine, sherry, champagne, beer, poured, water, juice, brandy, milk, whisky/whiskey, orange, lemonade, rum, iced, sipped, gin, vodka, small, port, cider, lager*).
3. **Discourse Prosody** *(Stubbs, 2001: 65)*: How collocates express a **speaker's evaluative attitude** (positive or negative):
   * **Classic Example — `CAUSE` (Stubbs, 2001):** Although dictionaries and schoolchildren define `cause` neutrally ("making something happen"), corpus evidence shows `cause` overwhelmingly co-occurs with **unpleasant/negative outcomes**:
     * *General Corpus:* `problem(s)` ($1,806$), `damage` ($1,519$), `death(s)` ($1,109$), `concern` ($598$), `disease` ($591$), `cancer` ($572$), `pain` ($514$), `trouble` ($471$), plus *accident, anger, chaos, crisis, doubt, hurt, suffering, upset*.
     * *Environmental Corpus:* *blindness, cancer, concern, damage, depletion, harm, loss, ozone, problem, radiation, warning*.

---

## 🔑 2. Keywords, Change Over Time, and Lock Words

*Based on Lectures 2.5, 2.6, & 2.7 (Transcripts & Slide Handouts) by Prof. Tony McEnery*

### 2.1 What are Keywords?

In corpus linguistics, a **keyword** is a word that occurs with unusual frequency (statistically significantly more often) in **Corpus A** (the target/study corpus) when compared against **Corpus B** (the reference corpus).

* **Statistical Tests & Thresholds:**
  * Calculated using significance tests such as **Chi-square ($\chi^2$)** or **Log-likelihood (LL)**, which normalize for corpus size differences.
  * Analysts rank candidates by statistical significance and inspect the **top 10, 50, or 100**.
  * A **minimum frequency threshold** (e.g., $\ge 20$ occurrences) and a **dispersion check** via concordancing (e.g., occurring across at least $20$ texts) ensure keywords are broadly distributed rather than clustered in a single paragraph.
* **Four Common Types of Keywords:**
  1. **Proper Nouns:** Highlighting key actors or places (e.g., comparing British political news to scientific articles surfaces *Clegg* or *Ghana*).
  2. **Markers of Style / Genre:** Often grammatical or archaic words such as *must, betwixt*.
  3. **Spelling / Variety Idiosyncrasies:** e.g., American *color* vs. British *colour*.
  4. **"Aboutness" Words:** Core content nouns and verbs (*politics, recipe*) providing a telegraphic gist of what a corpus is fundamentally about.
* **Why Use Keywords?** Humans have cognitive biases when guessing word frequencies; keyword analysis is objective, replicable, and surfaces unexpected signposts for discourse analysis.

---

### 2.2 Case Study: Diachronic Change & Lock Words in British English (Baker, 2011)

Paul Baker (2011) investigated lexical stability and cultural change across four diachronic corpora from the **Brown Family** (built between Lancaster and Freiburg Universities, each $1\text{ million}$ words of published British English across $500$ samples of $2,000$ words each), covering four sampling points: **1931, 1961, 1991, and 2006**:

```
[ 1931: B-LOB ] ➔ [ 1961: LOB ] ➔ [ 1991: FLOB ] ➔ [ 2006: BE06 ]
```

Using **Coefficient of Variance** on high-frequency words ($>1,000$ total occurrences), Baker categorized words into three trajectories:

| Trajectory | Linguistic Categories & Examples | Cultural / Linguistic Interpretation |
| :--- | :--- | :--- |
| **1. Declining Words**<br>*(More key in 1931)* | • **Terms of Address:** `Mr`, `Mrs` ($\approx 375 \rightarrow \approx 120$), `sir`<br>• **Strong Modal Verbs:** `shall`, `must`, `should`<br>• **Longer Uncontracted Forms:** `cannot`, `upon`, `half` (giving way to contractions) | Shift toward a **more informal** and **more democratic** British society (less comfortable imposing overt, strong obligations on others), plus **densification**. |
| **2. Lock Words**<br>*(Locked in place)* | • **Weaker Modality:** `can`, `could`, `would`<br>• **Wh- Question Words:** `who`, `what`, `whether`, `where`<br>• **Body Parts:** `hand`, `face`, `head`, `body`, `eyes`<br>• **Core Existential/Social Nouns:** `life`, `world`, `government`, `money` ($\approx 305\text{–}330$ steady) | Enduring human constants and core grammatical/existential categories whose frequencies remain remarkably stable across decades. |
| **3. Increasing Words**<br>*(More key in 2006)* | • **Contracted Forms:** `it's`, `didn't`, `I'm`, `don't`<br>• **Numeric Figures:** `34` or `10` instead of *thirty-four* / *ten*<br>• **Social Terms:** `family`, `children`, `child`, `people`, `social`, `health` ($\approx 150 \rightarrow \approx 490$), `help` | **Densification hypothesis** (packing as much information as possible into fewer characters) and rising societal focus on health, social welfare, and family. |

#### Deep Dive: Why is `children` Surging in Frequency?
`children` is among the **top 10 fastest-increasing words** in modern British English, accompanied by a major shift in social discourse:
* **In 1931:** `children` was primarily situated inside the traditional family unit (*"women and children"*, *"men, women and children"*).
* **By 1991–2006:** `children` is increasingly problematized and framed around **moral panics**, threat, and victimhood—collocating with *safeguarding, welfare, supporting, childhood obesity, paedophiles, poor literacy, poverty, knives, AIDS, adoption, protection from the media (advertising), parental smoking, and asthma*.
* **Takeaway:** A statistical keyword in a corpus frequently mirrors a **socially salient keyword** and an emerging dominant discourse in society.

---

### 2.3 Corpus Linguistics in a Multi-Method Toolbox

* Corpora excel at providing empirical insight into the mechanics of language and society on a massive scale—tracking change over time and decoding argumentation strategies—that cannot be achieved by hand and eye alone.
* However, corpora cannot answer *every* research question on their own.
* **The Toolbox Metaphor:** Rather than viewing corpus linguistics in isolation from history, sociology, or other linguistic frameworks, treat it as an indispensable **tool in a methodological toolbox**—one that bridges **quantitative** and **qualitative** analysis and works best when integrated with complementary methods.

---

## 📐 3. Collocation Theory & The 14 Association Measures (`GraphColl`)

*Based on Lecture 2.9 & Handout (`2.9_LancsBox Collocation - handout.pdf`) by Prof. Vaclav Brezina*

### 3.1 Seven Criteria for Identifying Collocations

1. **Distance:** The collocation window / span (default in `#LancsBox X` is $\pm 5$ words: `L5`–`R5`; e.g., `2L`–`2R` in the Wikipedia *love* example).
2. **Frequency:** How often the node and collocate co-occur ($O_{11}$).
3. **Exclusivity:** How uniquely the two words associate compared to their general occurrence in the corpus.
4. **Dispersion:** Distribution of the collocate across different texts and sub-corpora.
5. **Directionality ($\Delta P$ / Delta P):** Tests whether the association is symmetrical or asymmetrical (does the node attract the collocate with the same strength that the collocate attracts the node?).
6. **Type-Token Distribution:** Competition among different collocate types in a given slot.
7. **Connectivity:** Expanding from **first-order collocates** around a central node (`N1`) to **second-order collocates** (`N2`, `N3`, `N4`) to map complex **Collocation Networks** (Brezina, McEnery, & Wattam, 2015).

---

### 3.2 Mathematical Equations for the 14 Association Measures

In a standard $2 \times 2$ collocation contingency table—where $O_{11}$ is the observed co-occurrence frequency inside the window, $E_{11}$ is the expected frequency by chance, $R_1$ is the node frequency, $C_1$ is the collocate frequency, and $R_2, C_2, O_{12}, O_{21}, O_{22}$ represent the remaining table cells—`GraphColl` computes all **14 association measures** automatically:

| ID | Statistic | Equation |
| :---: | :--- | :--- |
| **1** | **Freq. of co-occurrence** | $$O_{11}$$ |
| **2** | **MU ($\mu$)** | $$\frac{O_{11}}{E_{11}}$$ |
| **3** | **MI (Mutual Information)** | $$\log_{2}\frac{O_{11}}{E_{11}}$$ |
| **4** | **$\text{MI}^2$** | $$\log_{2}\frac{O_{11}^{2}}{E_{11}}$$ |
| **5** | **$\text{MI}^3$** | $$\log_{2}\frac{O_{11}^{3}}{E_{11}}$$ |
| **6** | **LL (Log-likelihood)** | $$2 \times \left( O_{11}\log\frac{O_{11}}{E_{11}} + O_{21}\log\frac{O_{21}}{E_{21}} + O_{12}\log\frac{O_{12}}{E_{12}} + O_{22}\log\frac{O_{22}}{E_{22}} \right)$$ |
| **7** | **Z-score** | $$\frac{O_{11} - E_{11}}{\sqrt{E_{11}}}$$ |
| **8** | **T-score** | $$\frac{O_{11} - E_{11}}{\sqrt{O_{11}}}$$ |
| **9** | **DICE** | $$\frac{2 \times O_{11}}{R_{1} + C_{1}}$$ |
| **10** | **LOG DICE** *(Default in `#LancsBox X`)* | $$14 + \log_{2}\frac{2 \times O_{11}}{R_{1} + C_{1}}$$ |
| **11** | **LOG RATIO** | $$\log_{2}\frac{O_{11} \times R_{2}}{O_{21} \times R_{1}}$$ |
| **12** | **MS (Minimum Sensitivity)** | $$\min\left(\frac{O_{11}}{C_{1}},\; \frac{O_{11}}{R_{1}}\right)$$ |
| **13** | **DELTA P ($\Delta P$)** | $$\Delta P_{\text{forward}} = \frac{O_{11}}{R_{1}} - \frac{O_{21}}{R_{2}} \quad ; \quad \Delta P_{\text{backward}} = \frac{O_{11}}{C_{1}} - \frac{O_{12}}{C_{2}}$$ |
| **14** | **Cohen's $d$** | $$\frac{\text{Mean}_{\text{in window}} - \text{Mean}_{\text{outside window}}}{\text{pooled SD}}$$ |

---

### 3.3 Mapping Association Measures by Frequency vs. Exclusivity

Different statistics prioritize different regions of the **Frequency $\times$ Exclusivity** space:

```
                         HIGH EXCLUSIVITY
                                ▲
                                │
                        DICE / LOG DICE / MI2          MU / MI
                                │                 (Exclusive + Rare)
           MI3                  │
    (Frequent + Exclusive)      │
   ◄────────────────────────────┼────────────────────────────►
   FREQUENT                     │                   IN-FREQUENT
                                │
            LL                  │
                                │
      Freq.   T-Score           │
    (Frequent + Non-exclusive)  ▼
                        NON-EXCLUSIVE
```

* *Example (`love` in BNC — $22,265$ hits across $1,983$ texts):*
  * **By Raw Frequency:** `of` ($3,345$), `I` ($3,282$), `and` ($2,973$), `in` ($2,879$), `to` ($2,804$).
  * **By MI Score:** `affair` ($6.33$), `fallen` ($5.85$), `falling` ($5.57$), `fell` ($5.04$), `fall` ($4.97$), `god` ($4.42$), `making` ($3.76$), `story` ($3.53$), `'d` ($3.49$), `true` ($3.35$).

---

## 💻 4. Practical Lab: `GraphColl` Tutorial & Worksheet 2 Solutions

*Based on Tutorial 2.10 & Documents 2.11 / 2.12 (`Worksheet 2.pdf` & `Worksheet 2 - answers.pdf`)*

### 4.1 Step-by-Step Guide & Reading a `GraphColl` Visualization

1. **Running a Search:** Open `#LancsBox X`, select your corpus (e.g., *BNC 2014 v2*), open the **GraphColl** tool, and enter a query (single word, phrase, smart search, or CQL).
2. **Table Metrics & Concordance Preview:**
   * Searching **`imagination`** in BNC2014 v2.0 returns **$1,944$ hits** ($\approx 19\text{ pmw}$ across $1,277 / 88,171$ texts) and $4,543$ co-occurring words, of which **$34$** qualify as statistically significant collocates under default Log Dice thresholds.
   * The table shows exact **positional distribution (`L5` to `R5`)**, and hovering over any collocate displays instant concordance lines (copyable via `Ctrl+C`/`Cmd+C`).
3. **Interpreting the Four Visual Dimensions of the Graph:**
   * **Distance (Edge Length) $\rightarrow$ Association Strength (Log Dice):** The central node (`imagination`) acts like a magnet; the strongest collocates—such as **`captured`** ($\text{Log Dice} = 8.8$) and **`figment`**—are pulled closest to the center.
   * **Left / Right Position $\rightarrow$ Syntactic Position in Text:** Collocates appearing mostly before the node (*vivid, overactive, lack, stretch*) appear on the **left**; those following the node (*captured, technologies, invention*) appear on the **right**.
   * **Circle Size $\rightarrow$ Collocation Frequency:** Larger circles indicate higher co-occurrence frequency with the node.
   * **Circle Color (Blue $\rightarrow$ Red Scale) $\rightarrow$ Overall Corpus Frequency:** Indicates how frequent the word is *anywhere* in the corpus. For example, **`beyond`** is colored **red** because it is a highly frequent preposition throughout the entire BNC, even though *beyond imagination* is also a strong collocation.
4. **Unit & POS Filtering:** Switch the display unit from *Word (lowercase)* to *Case-sensitive* or **`lemma`** (grouping inflectional variants under POS tags, surfacing `creativity_N`), then filter the `Collocate` column by `_N` or `_V`.
5. **Multi-Node Collocation Networks:** Plotting two nodes together (e.g., `alcohol` and `drug`) places collocates unique to each node at the top and bottom, and **shared collocates** in the middle; clicking the overview/intersection icon (`i`) generates a downloadable comparison table.

---

### 4.2 Worksheet 2 Summary & Answers (BNC2014 v2.0)

#### Task 1: Comparing Association Measures (Unfiltered)

| Search Term | Top `log Dice` Collocate | Top `MI` Collocate *(Unfiltered)* | Most Frequent Collocate |
| :--- | :--- | :--- | :--- |
| `alcohol` | `consumption` | `teetotalers` | `and` |
| `sex` | `sex` *(self-collocation)* | `flowerpot / boiler / suv / cumulative / gjm` *(rare artifacts)* | `the` |
| `[hw="drug" pos="N.*"]` | `alcohol` | `&investigational` | `the` |
| `FOOD` *(semantic tag)* | `and` | `gene-support` | `the` |

> ⚠️ **Lesson from Task 1:** When frequency filters are removed, **MI** ranks ultra-rare typos, symbols, or single-occurrence words at the very top—proving why minimum frequency cut-offs (default: $\text{Freq.} > 5$ and $\text{Log Dice} > 6$) are essential.

#### Task 2: Lemma & Part-of-Speech Filtering (`alcohol`)
* Switching from `word (lowercase)` to **`lemma`** attaches POS tags to each lemma and separates grammatical word classes (e.g., noun vs. verb forms of *drink, abuse, ban*).
* Filtering by **`_N`** (nouns only) and sorting by `Freq. (collocation)` reveals the **top 5 noun concepts** associated with `alcohol`:
  1. **`drug`** ($274$ co-occurrences)
  2. **`consumption`** ($198$)
  3. **`alcohol`** ($110$)
  4. **`use`** ($103$)
  5. **`tobacco`** ($96$)

#### Task 3: Multi-Node Collocation Network (`alcohol` + `[hw="drug" pos="N.*"]`)
* **Search Statistics (`word lowercase`, default thresholds):**
  * `alcohol`: $6,354$ total collocate candidates $\rightarrow$ **$93$** matching statistical criteria.
  * `[hw="drug" pos="N.*"]`: $13,927$ total collocate candidates $\rightarrow$ **$144$** matching statistical criteria.
* **Shared Collocates (Click `i` Overview Icon):**
  * There are **$17$ shared collocates** linking `alcohol` and `drug(s)` in the middle of the network, clustering into four discourse themes:
    1. *Consumption:* `drink`, `drinking`, `smoking`
    2. *Morality / Legality:* `illicit`, `misuse`
    3. *Specific Substances:* `alcohol`, `cannabis`, `booze`, `cocaine`
    4. *Addiction & Harm:* `abuse`, `use`, `addiction`, `problems`, `reduce`
  * *Discourse Interpretation:* In contemporary British English (BNC2014), alcohol and drugs are discursively intertwined around shared themes of **substance abuse, addiction, and public health/social harm** across multiple legal and illegal substances.

---

## 🎙️ 5. Expert Conversations: History & Cognitive Theory

### 5.1 In Conversation with Prof. Geoffrey Leech: The History of Modern Corpora, LOB, CLAWS & BNC

*Based on Video 2.15 — Prof. Tony McEnery interviews Prof. Geoffrey Leech (Professor Emeritus, Lancaster University)*

* **1960s — The Pre-Computer *Survey of English Usage* (UCL):**
  * Launched by **Randolph Quirk** (later Lord Quirk) at University College London with researchers **Jan Svartvik**, **Sidney Greenbaum**, **David Crystal**, and student **Norman Fairclough**.
  * Inspired by 1940s/1950s **American Structuralism** (empirical, "bottom-up" data collection prior to grammatical description, contrasting with Chomsky's later "top-down" generative approach).
  * Impromptu spoken conversations were recorded on **reel-to-reel tape**, transcribed by hand onto paper slips, and stored in massive **fireproof metal cabinets**, forming the empirical basis for *A Grammar of Contemporary English* (Quirk et al., 1972) before being computerized in the 1970s.
* **1970s — The Brown Corpus, the LOB Corpus & ICAME:**
  * Moving to Lancaster University (via Norman Fairclough), Leech proposed building a $1\text{-million-word}$ British English corpus matching the sampling frame of **Nelson Francis** and **Henry Kučera's** computerized **Brown Corpus** ($1964$).
  * Starting with a modest $£3,200$ grant from Longman and facing severe publisher copyright hurdles across $500$ texts, the project stalled in 1976 until **Stig Johansson** (University of Oslo) and **Knut Hofland** (University of Bergen) secured Norwegian funding and computing support—completing the **LOB (Lancaster-Oslo/Bergen) Corpus** in 1978 and co-founding **ICAME** (*International Computer Archive of Modern and Medieval English*).
* **1980s — Probabilistic POS Tagging (`CLAWS`) & IBM:**
  * Whereas Brown's rule-based tagger (`TAGGIT` by Greene & Rubin) achieved $\approx 70\%$ accuracy, Lancaster's team (**Roger Garside**, **Geoffrey Leech**, and **Ian Marshall**) used the tagged Brown Corpus (lent on heavy magnetic tape reels) as a training corpus.
  * Combining stochastic/probabilistic transition probabilities with rule-based idiom lists, they created **CLAWS**, pushing automated POS tagging accuracy to **$\approx 96\%$**, and collaborated closely with **IBM** and speech-recognition pioneer **Fred Jelinek**.
* **1990s — The British National Corpus (BNC):**
  * Initiated in 1991 (led by Simon Murison-Bowie at **Oxford University Press** alongside **Lancaster University** for grammatical annotation and **Longman** for the $10\text{-million-word}$ spontaneous spoken component) with UK government and industrial backing, producing the $100\text{-million-word}$ BNC.

---

### 5.2 In Conversation with Prof. Michael Hoey: Collocation in the Mind & Lexical Priming

*Based on Video 2.16 — Prof. Tony McEnery interviews Prof. Michael Hoey (University of Liverpool)*

While corpus linguistics defines collocation statistically, Michael Hoey argues that a corpus simulates collective linguistic exposure rather than any single person's experience. To explain *why* words collocate, Hoey proposes a **psychological theory of collocation**: **Lexical Priming (2005)**.

* **Psycholinguistic Foundations (1970s Priming Experiments):**
  1. **Semantic Priming:** Seeing a first word speeds up or slows down microsecond recognition of a second word:
     * `cow` $\rightarrow$ `milk`: **Speeds up** recognition (closely linked in the mental lexicon).
     * `cathedral` $\rightarrow$ `milk`: **No change**.
     * `horse` $\rightarrow$ `milk`: **Slows down** recognition in Western cultures due to cognitive dissonance (whereas in Mongolia, where mare's milk is consumed, it primes positively—proving priming is rooted in cultural and linguistic experience).
  2. **Repetition Priming:** Presenting an arbitrary pair of words (e.g., `onion` + `scarlet`) speeds up recognition when the exact same pair is presented again much later—demonstrating that **the human brain stores strings of language in the exact order encountered**, rather than immediately stripping sentences down into abstract syntactic rules (contra Steven Pinker).
* **Real-World Evidence of Lexical Priming:**
  * **Literary Allusions, Plagiarism & Long-Range Cohesion:** Recognizing exact wording from years earlier or across chapters of a novel (e.g., Julian Barnes's *Flaubert's Parrot*).
  * **Subconscious Collocation (`threadbare` + `carpet`):** In a Liverpool school workshop run by Tony McEnery, a student insisted he had never heard the word *threadbare*; when told to write down the very first word that came to mind anyway, he wrote **`carpet`**—its #1 statistical collocate in the BNC.
  * **Pragmatic Priming in Childhood (`maybe later`):** Hoey's $2.5\text{-year-old}$ grandson pushed away a disliked book and said *"maybe later"* instead of *"no"*—having subconsciously absorbed from his father that the collocation *maybe + later* functions pragmatically as a polite refusal.
* **Second Language Acquisition & Fluency:**
  * Echoing **Stephen Krashen's** distinction between *knowing a language* (subconscious priming) and *knowing about a language* (conscious grammar rules), over-reliance on analytical grammar-translation methods slows down real-time spoken fluency because learners lack spoken collocational priming.

---

## 📊 6. Statistics Meets Corpus Linguistics

*Based on Lecture 2.19 by Prof. Vaclav Brezina*

* **Formal Definition (Diggle & Chetwynd, 2011):** *"The science of collecting and interpreting data."*
* **Practical Definition (Brezina, 2018):** *"A discipline which helps us make sense of quantitative data whenever we have numbers."*

### 6.1 Three Core Functions of Statistics

1. **Generalise (Central Tendency):** Summarizing a dataset with a single representative number—e.g., adjective frequencies per $10,000$ words across $11$ randomly sampled British fiction writers from the BNC:
   * **Mean:** $\text{Mean} = 591.41$ (sum of all values divided by $11$).
   * **Median:** $\text{Median} = 567$ (the exact middle value when observations are ordered from lowest to highest).
2. **Find Relationships (Correlation & Regression):** Plotting **Adjectives** ($x\text{-axis}$) against **Verbs** ($y\text{-axis}$) across the fiction writers and fitting a **regression line (line of best fit)** reveals an *inversely proportional relationship*: authors who use more adjectives use fewer verbs, and vice versa.
3. **Build Models:** Using simple mathematical equations to approximate complex real-world phenomena—such as estimating the area of Great Britain using Google Maps measurements by fitting a **triangle** rather than a circle or rectangle:
   $$\text{Area} = \frac{\text{height} \times \text{base}}{2} \approx 234,000\text{ km}^2$$

---

### 6.2 Descriptive vs. Inferential Statistics & Hypothesis Testing

| Descriptive Statistics | Inferential Statistics |
| :--- | :--- |
| **Describes** patterns within our sample dataset. | **Infers** whether patterns in our corpus sample generalize to the wider language population. |
| *Tools:* Datasets, frequencies, dispersions, graphs, collocations, means, standard deviations. | *Tools:* Statistical tests, $p\text{-values}$, $95\%$ confidence intervals, null hypotheses ($H_0$). |

#### Five-Step Hypothesis Testing Workflow
1. **Formulate Research Hypothesis ($H_1$):** e.g., *"Men and women use language differently."*
2. **Formulate Null Hypothesis ($H_0$):** The reverse hypothesis stating no difference exists (*"There is no difference between how men and women use language"*).
3. **Collect Corpus Data & Compare:** e.g., observing frequencies of $16$ (Male corpus) vs. $14$ (Female corpus).
4. **Compute the $p$-value:** The probability of seeing values at least as extreme as observed *if the null hypothesis ($H_0$) were true*.
5. **Evaluate Against the Conventional Cutoff ($\alpha = 0.05$ or $5\%$):**
   * **$p < 0.05$:** Result is **statistically significant** $\rightarrow$ reject $H_0$.
   * **$p \ge 0.05$:** Not enough evidence to reject $H_0$ (we **never** "accept" $H_0$; we simply fail to reject it and may collect more data).

---

### 6.3 Four Levels of Statistical Analysis & Data Visualization

| Dimension | Core Question | Key Measures & Visuals |
| :--- | :--- | :--- |
| **1. Data Exploration** | *What are the main tendencies in the data?* | Graphs, means, medians, standard deviations. |
| **2. Inferential Statistics** | *Do we have enough evidence to reject $H_0$?* | Statistical tests, $p\text{-values}$, **$95\%$ Confidence Interval (CI) Error Bars** (*no overlap* = significant; *large overlap* = non-significant; *tiny overlap* = run statistical test). |
| **3. Effect Size** | *How large/strong is the observed effect?* | Standardized magnitude measures: **Cohen's $d$**, Pearson's **$r$**. |
| **4. Interpretation** | *Is the effect socially and linguistically meaningful?* | Connecting findings to social and linguistic theory, plus creative visualizations like **Geo-Mapping** (e.g., plotting travel destinations in the BNC: *London*, UK cities, *Paris, Rome, New York*). |

> ⚠️ **Crucial Principle:** **Statistical significance**, **practical importance (effect size)**, and **linguistic meaningfulness** are three separate dimensions that must be evaluated and interpreted separately.

---

## 📖 7. References & Further Reading

* **Archer, D. (Ed.). (2009).** *What's in a Word-list? Investigating Word Frequency and Keyword Extraction*. Ashgate.
* **Baker, P. (2011).** *Times may change, but we will always have money: Diachronic variation in recent British English*. Journal of English Linguistics, 39(1), 65–88.
* **Brezina, V. (2018).** *Statistics in Corpus Linguistics: A Practical Guide*. Cambridge University Press.
* **Brezina, V., McEnery, T., & Wattam, S. (2015).** *Collocations in context: A new perspective on collocation networks*. International Journal of Corpus Linguistics, 20(2), 139–173.
* **Diggle, P. J., & Chetwynd, A. G. (2011).** *Statistics and Scientific Method: An Introduction for Students and Researchers*. Oxford University Press.
* **Gablasova, D., Brezina, V., & McEnery, T. (2017).** *Collocations in corpus-based language learning research: Identifying, comparing, and interpreting the evidence*. Language Learning, 67(S1), 155–179.
* **Garside, R., Leech, G., & Sampson, G. (Eds.). (1987).** *The Computational Analysis of English: A Corpus-Based Approach*. Longman.
* **Hoey, M. (2005).** *Lexical Priming: A New Theory of Words and Language*. Routledge.
* **Louw, B. (1993).** *Irony in the text or insincerity in the writer? The diagnostic potential of semantic prosodies*. In M. Baker, G. Francis, & E. Tognini-Bonelli (Eds.), *Text and Technology* (pp. 157–176). John Benjamins.
* **Quirk, R., Greenbaum, S., Leech, G., & Svartvik, J. (1972).** *A Grammar of Contemporary English*. Longman.
* **Stubbs, M. (1995).** *Collocations and semantic profiles: On the cause of the trouble with quantitative studies*. Functions of Language, 2(1), 23–55.
* **Stubbs, M. (2001).** *Words and Phrases: Corpus Studies of Lexical Semantics*. Blackwell.
