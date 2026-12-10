# Week 2: Collocations, Keywords, Language Change & Corpus Statistics

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Prof. Tony McEnery & Prof. Vaclav Brezina
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

In Week 1, we saw a quick limitation of basic frequency lists: the top 10 words in almost any English corpus are always the same grammar words (`the`, `of`, `and`, `to`, `a`, `in`...). To uncover real meaning, hidden attitudes, and historical change, we need to **compare frequencies statistically**. Week 2 introduces the two workhorse tools of corpus linguistics—**collocations** and **keywords**—alongside tracking language change over time, building visual collocation networks in **`#LancsBox X` (`GraphColl`)**, and understanding core statistics.

## What You'll Learn

By the end of Week 2, you will be able to:

- Define **collocation** and tell it apart from **colligation**, **semantic preference**, and **discourse prosody**.
- Set up collocation parameters (**window/span**, **minimum frequency**, **sentence boundaries**) and choose the right **association measure** (`Log Dice`, `MI`, `Log-Likelihood`, `t-score`, `Delta P`).
- Extract and interpret **keywords** across two corpora, and recognize the four common types of keywords.
- Track **language change over time** across matched corpora (1931–2006), distinguishing declining words, rising words, and **lock words**.
- Use **`#LancsBox X` (`GraphColl`)** to filter collocates by lemma/POS and build multi-node **collocation networks**.
- Explain **descriptive vs. inferential statistics**, **$p$-values**, **95% confidence intervals**, and **effect sizes** in plain English.

## Quick Warm-Up (2 Minutes)

Without checking a dictionary, write a 1-sentence definition for two everyday words: **`diamond`** and **`cause`**. Save your notes—you will test your intuition against real 100M-word corpus data at the end of this module.

## 1. Collocation: Words and the Company They Keep

> *"You shall know a word by the company it keeps."* — J. R. Firth (1957)

**Collocation** is the systematic, habitual co-occurrence of words in real text and speech (such as `tell – story`, `telephone – operator`, `back – front`).

**Intuition vs. Corpus Data (`diamond` in the BNC):** Most people immediately think of jewelry words (`ring`, `gold`, `sapphire`, `wedding`). Looking at real collocates in the 100M-word BNC also surfaces `jubilee` (60th anniversary), `graphite` / `atoms` (chemistry), `neil` (Neil Diamond), and **`tricks`**—from the card game Bridge, where *diamonds* is a suit used to win tricks!

### Three Settings You Must Choose First

1. **Window Span:** How many words left and right of your target **node** word to check. **`±5 words` (`5L–5R`)** is the standard default in English; narrower spans (`2L–2R`) focus on tight phrases.
2. **Minimum Frequency:** A floor (e.g., `> 5` in `#LancsBox X`, or `>= 10` in a 100M-word corpus) so one-off accidents don't clutter your results.
3. **Sentence Boundaries:** Whether to stop at periods/sentence breaks (recommended by Prof. McEnery so unrelated sentences don't mix).

### Why Statistics Matter: Comparing Measures on `company` and `love` (BNC)

If you rank collocates by **raw co-occurrence count**, you just get punctuation and grammar words (`the`, `,`, `a`, `of`, `.`). **Association measures** solve this by balancing *how often* two words appear together against *how exclusive* that pairing is.

#### Top 10 Collocates of `company` (BNC)

| Rank | Raw Co-occurrence | Mutual Information (MI) | Dice Coefficient |
| :---: | :--- | :--- | :--- |
| 1 | `the` (26,151) | `ec-listed` (MI 8.62; 5/6) | `insurance` (0.0190; 446) |
| 2 | `,` (10,307) | `anglo-persian` (MI 8.47; 6/8) | `parent` (0.0143; 311) |
| 3 | `a` (8,314) | `worshipful` (MI 8.36; 34/49) | `shares` (0.0141; 340) |
| 4 | `of` (7,039) | `anglo-iranian` (MI 8.36; 9/13) | `record` (0.0128; 350) |
| 5 | `.` (5,969) | `clothworkers` (MI 8.26; 11/17) | `limited` (0.0125; 314) |
| 6 | `to` (5,553) | `'64` (MI 8.19; 8/13) | `says` (0.0122; 482) |
| 7 | `'s` (4,863) | `2/2` (MI 7.89; 6/12) | `'s` (0.0118; 4,863) |
| 8 | `and` (4,726) | `beller` (MI 7.62; 5/12) | `holding` (0.0109; 261) |
| 9 | `in` (4,689) | `petrobras` (MI 7.61; 7/17) | `has` (0.0109; 1,608) |
| 10 | `that` (2,619) | `d'oyly` (MI 7.46; 13/35) | `private` (0.0100; 287) |

*(Similarly, for `love` in the BNC [22,265 hits], raw frequency gives `of, I, and, in, to`, whereas MI gives `affair [6.33], fallen [5.85], falling [5.57], fell [5.04], fall [4.97], god [4.42], making [3.76], story [3.53], 'd [3.49], true [3.35]`.)*

**Beginner Rule of Thumb:** **MI** loves rare, ultra-exclusive pairs (and can elevate typos unless you set a minimum frequency). **Dice / Log Dice** (the `#LancsBox X` default) gives the cleanest balance of exclusivity and everyday usefulness (`insurance`, `parent`, `shares`, `limited`).

> **Why This Matters (Practical & NLP Takeaway):** Corpus MI is the exact same math as **Pointwise Mutual Information (PMI)** in NLP—and classic word embeddings like Word2Vec implicitly factorize a shifted PMI matrix (Levy & Goldberg, 2014). Seeing MI's rare-word bias explains why NLP pipelines always use frequency cutoffs or smoothing.

## 2. Four Levels of Co-Occurrence

First, keep two basic units straight: a **word form** is a word as spelled in text (`fighting`, `fought`), while a **lemma** is the dictionary base form (`fight`). Beyond simple word-to-word collocation, patterns operate at three higher levels:

| Level | Plain-English Meaning | Course Examples |
| :--- | :--- | :--- |
| **Collocation** | Specific word + specific word. | `tell – story`, `diamond – ring`, `love – affair` |
| **Colligation** | Specific word + **grammatical class (POS)**. | `he` + **verbs**; `Mrs`/`Mr` + **proper nouns**; determiners + **nouns** |
| **Semantic Preference** | Word/lemma + **group of semantically related words** (Stubbs, 2001). | `diamond` + **precious stones** (*pearl, ruby, sapphire*); `glass of` + **drinkable liquids** (*wine, water, beer, juice, milk, whisky...*) |
| **Discourse Prosody** | Word + evaluative context revealing **speaker attitude** (Stubbs, 2001). | **`CAUSE`** + **bad things** (general BNC: `problem(s)` 1,806, `damage` 1,519, `death(s)` 1,109, `concern` 598, `disease` 591, `cancer` 572, `pain` 514, `trouble` 471; environmental texts: *harm, depletion, radiation*). Similarly, `happen` often pairs with unpleasant events. |

## 3. Keywords, Language Change & Lock Words

### How Keywords Work

In corpus linguistics, a **keyword** is not a tag chosen by a human—it is a **statistical discovery**. You compare word frequencies in a **target corpus** against a **reference corpus** using a statistical test (**chi-square $\chi^2$** or **log-likelihood $G^2$**):

- **Positive keywords:** Statistically much more frequent in your target corpus.
- **Negative keywords:** Statistically much less frequent in your target corpus.
- **Safety checks:** Always apply a minimum frequency (e.g., $\ge 20$), check **dispersion** across texts (so one weird article doesn't skew the list), and inspect concordances.

Keywords usually fall into **four buckets**: (1) **Proper nouns** (*Clegg*, *Ghana*), (2) **Style/genre markers** (*must*, *betwixt*), (3) **Regional spellings** (*color* vs. *colour*), and (4) **"Aboutness" words** (*politics*, *recipe*) that summarize what the corpus is about.

### Tracking 75 Years of British English (Baker, 2011)

Paul Baker (2011) compared four matched 1M-word corpora from the **Brown Family** of published British English—**1931 (B-LOB), 1961 (LOB), 1991 (FLOB), and 2006 (BE06)**—using the **Coefficient of Variance** on high-frequency words ($>1,000$ total hits):

| 1931 → 2006 Trend | Examples | What It Shows About Society & Language |
| :--- | :--- | :--- |
| **Declining Most** | `Mr`, `Mrs` (~375 → ~122), `sir`; strong modals `shall`, `must`, `should`; longer forms `cannot`, `upon`, `half` | **Informalization** and **democratization** (less rigid hierarchy and less imposition of strong obligation). |
| **Lock Words** *(steady across decades)* | Weaker modals `can`, `could`, `would`; *wh-* words (`who`, `what`, `where`); body parts (`hand`, `face`, `eyes`); `life`, `world`, `government`, `money` (~306–332) | Enduring grammatical structures and constant human concerns that stay "locked in place." |
| **Increasing Most** | Contractions (`it's`, `didn't`, `I'm`, `don't`); digits (`34` vs. *thirty-four*); social terms (`family`, `children`, `people`, `social`, `health` [~152 → ~490], `help`) | **Densification** (packing more info into fewer words) and growing public focus on health, family, and welfare. |

**Spotlight on `children`:** Ranking in the top 10 fastest-rising words, `children` shifted dramatically in context: in **1931**, it sat mostly in traditional family phrases (*"women and children"*); by **2006**, concordances were packed with **safeguarding, policy, and moral panics** (*childhood obesity, paedophiles, poverty, knives, AIDS, protection from media advertising, asthma*), positioning children simultaneously as victims and threats.

**The Toolbox Principle:** Corpora excel at large-scale pattern discovery, but cannot answer every question alone. Combine corpus statistics with close qualitative reading, history, or experiments as part of a **multi-method toolbox**.

## 4. Association Measures & Collocation Networks (`GraphColl`)

`#LancsBox X` **GraphColl** evaluates collocations across **seven criteria**: (1) **Distance** (span), (2) **Frequency**, (3) **Exclusivity**, (4) **Dispersion**, (5) **Directionality** (`Delta P`—does A predict B as strongly as B predicts A?), (6) **Type-token distribution**, and (7) **Connectivity** (linking first-order and second-order collocates into **collocation networks**).

### Quick Reference: The 14 Association Measures in `GraphColl`

In a $2 \times 2$ contingency table, $O_{11}$ is observed co-occurrence, $E_{11}$ is expected co-occurrence by chance, $R_1, R_2$ are row totals, and $C_1, C_2$ are column totals:

| # | Measure | Formula | Best Used For |
| :---: | :--- | :--- | :--- |
| 1 | **Raw Freq.** | $O_{11}$ | Pure co-occurrence count (surfaces grammar words) |
| 2 | **MU ($\mu$)** | $\frac{O_{11}}{E_{11}}$ | Exclusive + rare pairs |
| 3 | **MI** | $\log_2 \frac{O_{11}}{E_{11}}$ | Exclusive + rare pairs (pair with freq. cutoff) |
| 4 | **$\text{MI}^2$** | $\log_2 \frac{O_{11}^2}{E_{11}}$ | Exclusive + balanced frequency |
| 5 | **$\text{MI}^3$** | $\log_2 \frac{O_{11}^3}{E_{11}}$ | Frequent + moderately exclusive |
| 6 | **Log-Likelihood (LL)** | $2 \sum_{i,j} O_{ij} \log \frac{O_{ij}}{E_{ij}}$ | Statistical significance; favors frequent pairs |
| 7 | **Z-score** | $\frac{O_{11} - E_{11}}{\sqrt{E_{11}}}$ | Deviation from expected count |
| 8 | **T-score** | $\frac{O_{11} - E_{11}}{\sqrt{O_{11}}}$ | Frequent + non-exclusive pairs |
| 9 | **Dice** | $\frac{2 \times O_{11}}{R_1 + C_1}$ | Exclusive + balanced frequency |
| 10 | **Log Dice** *(Default)* | $14 + \log_2 \frac{2 \times O_{11}}{R_1 + C_1}$ | Standardized (max 14), balanced, comparable across corpus sizes |
| 11 | **Log Ratio** | $\log_2 \frac{O_{11} \times R_2}{O_{21} \times R_1}$ | Effect-size ratio of relative frequencies |
| 12 | **MS (Min. Sensitivity)** | $\min\left(\frac{O_{11}}{C_1}, \frac{O_{11}}{R_1}\right)$ | Conservative bidirectional association |
| 13 | **Delta P ($\Delta P$)** | $\frac{O_{11}}{R_1} - \frac{O_{21}}{R_2} \;;\; \frac{O_{11}}{C_1} - \frac{O_{12}}{C_2}$ | **Directional** forward & backward prediction |
| 14 | **Cohen's $d$** | $\frac{\text{Mean}_{\text{in}} - \text{Mean}_{\text{out}}}{\text{pooled SD}}$ | Standardized effect size across texts |

## 5. Hands-On Lab: `GraphColl` Walkthrough & Worksheet 2

Open **`#LancsBox X`**, load **BNC2014 v2.0**, and open **GraphColl**.

### How to Read a `GraphColl` Network (`imagination` Demo)

Searching `imagination` returns **1,944 hits (19 pmw)** across 1,277 texts and **34 significant collocates** under default filters (`Log Dice > 6`, `Freq > 5`):
- **Distance to center:** Closer = stronger association (`captured` [Log Dice 8.8] and `figment` sit closest).
- **Left vs. Right position:** Words usually appearing *before* the node sit on the left (*vivid, overactive, beyond*); words usually *after* sit on the right (*captured, technologies, invention*).
- **Circle size:** How often the pair co-occurs.
- **Circle color (Blue → Red):** Overall corpus frequency (`beyond` is red because it is a very common preposition everywhere).
- **Hover** over any collocate for instant concordance lines (`Ctrl+C`/`Cmd+C` to copy). Switch unit to **`lemma`** and filter the `Collocate` column by `_N` or `_V` to isolate nouns or verbs.

### Worksheet 2 Practice Tasks

- **Task 1 (Comparing Measures Unfiltered):** Remove both default filters (`Delete from all`), search `alcohol`, `sex`, `[hw="drug" pos="N.*"]`, and `FOOD`, and note the #1 collocate under **Log Dice**, **MI**, and **Freq. (collocation)**.
- **Task 2 (Lemma & POS Filtering):** Reset to default filters (`Freq > 5`, `Log Dice > 6`). List 5 words you associate with `alcohol`, search `alcohol`, switch to **`lemma`**, filter `Collocate` by `_N`, and list the top 5 noun lemmas by co-occurrence frequency.
- **Task 3 (Multi-Node Network):** Reset to `word (lowercase)` with default filters. Search `alcohol` and then `[hw="drug" pos="N.*"]` in the same graph. Record candidate vs. significant collocate counts, click the **`i`** icon to inspect the **shared collocates**, and group them into themes.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Worksheet 2 Answer Key (BNC2014 v2.0)&lt;/strong&gt;&lt;/summary&gt;

#### Task 1 Answers (Unfiltered)
| Search Term | Top Log Dice | Top MI (Unfiltered) | Most Frequent |
| :--- | :--- | :--- | :--- |
| `alcohol` | `consumption` | `teetotalers` | `and` |
| `sex` | `sex` | `flowerpot/boiler/suv`, `cumulative`, `gjm` | `the` |
| `[hw="drug" pos="N.*"]` | `alcohol` | `&investigational` | `the` |
| `FOOD` | `and` | `gene-support` | `the` |

*Takeaway:* Without a frequency floor, MI elevates ultra-rare tokens and artifacts (`&investigational`), raw frequency surfaces grammar words (`the`, `and`), and Log Dice surfaces meaningful collocates (`alcohol – consumption`).

#### Task 2 Answers (`alcohol`)
- **Top collocates in graph:** `consumption`, `smoking`, `tobacco`, `alcohol`, `drugs`, `drinking`, `intake`, `drug`, `abuse`, `misuse`.
- **Switching to `lemma`:** Adds POS tags (`_N`, `_V`) and splits multi-class words like `drink`, `abuse`, and `ban` into separate noun and verb nodes.
- **Top 5 Noun Lemmas (`_N`):** 1. **`drug`** (274), 2. **`consumption`** (198), 3. **`alcohol`** (110), 4. **`use`** (103), 5. **`tobacco`** (96).

#### Task 3 Answers (`alcohol` + `[hw="drug" pos="N.*"]`)
- **Counts:** `alcohol` = **6,354** candidates → **93** significant collocates; `drug (noun)` = **13,927** candidates → **144** significant collocates.
- **17 Shared Collocates** (4 themes):
  - *Consumption:* `drink`, `drinking`, `smoking`
  - *Legality/Morality:* `illicit`, `misuse`
  - *Specific substances:* `alcohol`, `cannabis`, `booze`, `cocaine`
  - *Addiction/Harm:* `abuse`, `use`, `addiction`, `problems`, `reduce`
- **Discourse Insight:** British public discourse tightly links alcohol with illicit drugs around shared themes of **addiction, misuse, and harm reduction**.

&lt;/details&gt;

## 6. Statistics Meets Corpus Linguistics

Statistics helps us make sense of numbers in **three practical ways**:
1. **Generalize (Averages):** Summarize a group with one value—e.g., across 11 BNC fiction writers, the **Mean** adjective rate is `591.41` and the **Median** (middle value, safer against outliers) is `567`.
2. **Find Relationships:** Plotting adjectives vs. verbs across writers with a **regression line** reveals an inverse relationship (more adjectives → fewer verbs).
3. **Build Models:** Simple math approximates messy reality—like modeling the area of Great Britain as a triangle ($\frac{\text{base} \times \text{height}}{2} \approx 234,000\text{ km}^2$).

### Descriptive vs. Inferential Statistics & Hypothesis Testing

- **Descriptive statistics** summarize your sample (frequencies, dispersion, means, medians, collocations, visualizations like geo-mapping BNC travel destinations: *London, Paris, Rome, New York*).
- **Inferential statistics** test whether a sample difference generalizes to the wider population:
  1. Set up the **Null Hypothesis ($H_0$):** *"There is no difference between Group A and Group B."*
  2. Run a statistical test and check the **$p$-value** (the chance of seeing your result if $H_0$ were true).
  3. If **$p < 0.05$**, reject $H_0$ (statistically significant). If **$p \ge 0.05$**, we fail to reject $H_0$—we **never "accept" $H_0$**; we simply lack enough evidence.
  4. **Reading 95% Confidence Interval (CI) Error Bars:** No overlap = guaranteed significant; large overlap = not significant; tiny overlap = run a formal test.

> **Why This Matters (Practical & NLP Takeaway):** Always evaluate **statistical significance ($p$-value)**, **effect size (Cohen's $d$, $r$, Log Ratio)**, and **linguistic meaning** separately—massive corpora can make tiny, unimportant differences look "significant."

## 7. Perspectives from the Field (Practitioner Interviews)

- **Prof. Geoffrey Leech — Birth of LOB, CLAWS & the BNC:** Traced corpus linguistics from Randolph Quirk's 1960s *Survey of English Usage* (reel-to-reel tapes and fireproof filing cabinets at UCL) to building the 1M-word **LOB Corpus** with Stig Johansson and Knut Hofland (founding **ICAME**). In the 1980s, Leech, Roger Garside, and Ian Marshall built the probabilistic POS tagger **CLAWS** (trained on the Brown Corpus), jumping from ~70% accuracy (`TAGGIT`) to **~96%**, partnering with Fred Jelinek at IBM, and later helping build the 100M-word **BNC** with Oxford University Press and Longman.
- **Prof. Michael Hoey — Lexical Priming:** Asked *why* words collocate and proposed **Lexical Priming (2005)**: our brains store memories of word strings and contexts we encounter, not just abstract rules. In psycholinguistic experiments, `cow` speeds up `milk`, while `horse` slows it down in Western cultures (but not in Mongolia—proving priming is cultural). Real-world proof: a Liverpool schoolboy who claimed he didn't know `threadbare` still wrote `carpet` as his first association; Hoey's 2.5-year-old grandson used *"maybe later"* as a polite *"no"* after hearing his dad say it.

## 8. Check Your Understanding

### Self-Check Quiz (10 Questions)

1. **What is collocation?** (A) Random word variation · (B) Systematic co-occurrence of words in use · (C) A statistical test · (D) Word synonyms
2. **Which is a classic collocation?** (A) `tell – story` · (B) `surprisingly – unsurprisingly` · (C) `a – the` · (D) `help – aid`
3. **What is colligation?** (A) Word + word affinity · (B) Word + grammatical class (POS) affinity · (C) A frequency statistic · (D) A tense marker
4. **Which is an example of colligation?** (A) `telephone – operator` · (B) `Mr – proper noun` · (C) `back – front` · (D) `SUBJECT – VERB – OBJECT`
5. **What is semantic preference?** (A) Word + semantically related group of words · (B) Word + unrelated words · (C) Word + POS class · (D) Word + random punctuation
6. **Which is an example of semantic preference?** (A) `He – verb` · (B) `DRINKABLE LIQUIDS – PRECIOUS STONES` · (C) `corpus – linguistics` · (D) `glass of – DRINKABLE LIQUIDS`
7. **What is discourse prosody?** (A) Speaker accent · (B) Collocating with a set of words that reveals evaluative/hidden attitude · (C) Spoken pitch · (D) Words that never co-occur
8. **Which is an example of discourse prosody?** (A) `New – York` · (B) `happen – PRECIOUS STONES` · (C) `happen – UNPLEASANT THINGS` · (D) `hair – LENGTH`
9. **What is the keyword method?** (A) Statistically identifying words significantly more frequent in one corpus than another · (B) Asking speakers which words feel important · (C) Tagging topics by hand · (D) Finding adjacent word pairs
10. **What is a lock word?** (A) A password-protected corpus term · (B) A word whose frequency stays steady over time · (C) A fast-rising word · (D) A disappearing word

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answer Key&lt;/strong&gt;&lt;/summary&gt;

1. **B** · 2. **A** (`tell – story`) · 3. **B** · 4. **B** (`Mr – proper noun`) · 5. **A** · 6. **D** (`glass of – DRINKABLE LIQUIDS`) · 7. **B** · 8. **C** (`happen – UNPLEASANT THINGS`) · 9. **A** · 10. **B**

&lt;/details&gt;

### Discussion Prompt: Intuition vs. Corpus Evidence

Look back at your Warm-Up definitions of **`diamond`** and **`cause`**. What did your intuition miss compared to real BNC collocates (`diamond – tricks`, `jubilee`, `atoms`; `cause` + negative events), and what does that mean for writing dictionaries or building NLP datasets?

## 9. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Association Measure** | A statistic (`Log Dice`, `MI`, `LL`, `t-score`, `Delta P`) scoring how strongly two words collocate. |
| **Colligation** | A word's strong preference for a grammatical class (e.g., `Mrs` + proper noun). |
| **Collocation Network** | A visual graph linking one or more nodes to their shared and unique collocates. |
| **Discourse Prosody** | Evaluative speaker attitude carried by a word's habitual collocates (e.g., `cause` + negative events). |
| **Effect Size** | A standardized measure (Cohen's $d$, $r$, Log Ratio) showing *how large* a difference is. |
| **Keyword** | A word occurring statistically much more (or less) often in a target corpus than in a reference corpus. |
| **Lexical Priming** | Hoey's theory that every encounter with a word primes our memory for its collocates and grammar. |
| **Lock Word** | A frequent word whose usage stays stable across decades (e.g., `money`, `life`). |
| **Semantic Preference** | A word's affinity for a semantic group (e.g., `glass of` + drinkable liquids). |

## 10. Further Reading & Useful Links

- **Software:** [#LancsBox X \& Manual](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2F) | [ESRC CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F)
- **Core Readings:**
  - Gablasova, D., Brezina, V., & McEnery, T. (2017). [Collocations in Corpus-Based Language Learning Research](https://www.google.com/search?q=https%3A%2F%2Fonlinelibrary.wiley.com%2Fdoi%2Fabs%2F10.1111%2Flang.12225). *Language Learning*, 67(S1), 155–179.
  - Baker, P. (2010). [Diachronic Variation](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fdiachronic-variation.pdf) (Ch. 3), *Sociolinguistics and Corpus Linguistics*.
  - Baker, P. (2011). 'Times may change but we'll always have money.' *Journal of English Linguistics*, 39(1), 65–88.
  - Brezina, V., McEnery, T., & Wattam, S. (2015). [Collocations in context: A new perspective on collocation networks](https://www.google.com/search?q=http%3A%2F%2Fwww.jbe-platform.com%2Fcontent%2Fjournals%2F10.1075%2Fijcl.20.2.01bre). *IJCL*, 20(2), 139–173.
  - Hoey, M. (2005). *Lexical Priming: A New Theory of Words and Language*. Routledge.
  - McEnery, T., & Wilson, A. (2001). Ch. 1 of [Corpus Linguistics](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fcorpus-linguistics.pdf).
  - Buchstaller, I. (2011). [Quotations across the generations](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fbuchstaller.pdf). *CLLT*, 7(1), 59–92.
- **Optional Talks & Tributes:** [Geoffrey Leech — History of CL](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fleech-wk1%2Findex.htm) | [Richard Xiao — Comparable \& Parallel Corpora](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fxiao-wk1a%2Findex.htm) | [Geoffrey Leech Memorial](https://www.google.com/search?q=http%3A%2F%2Fwp.lancs.ac.uk%2Fgeoffreyleech%2F) | [Michael Hoey Obituary](https://www.google.com/search?q=https%3A%2F%2Fnews.liverpool.ac.uk%2F2021%2F09%2F15%2Fobituary-emeritus-professor-michael-hoey%2F)
