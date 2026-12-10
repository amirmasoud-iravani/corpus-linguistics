# Week 8: Spoken Corpora, Bad Language Words (BLWs), BNC64, CQPweb Frequency/Keywords & Course Wrap-Up

> **Course:** *Corpus Linguistics and New Technologies: Data, Language, Society* (Lancaster University / ESRC Centre for Corpus Approaches to Social Science — CASS)
>
> **Audience:** Beginner-to-intermediate Master's students in NLP & Computational Linguistics
>
> **Coverage:** Steps 8.1 – 8.27 (Sociolinguistics of Swearing & the Lancaster Corpus of Abuse, BNC64 Speaker-Level Analysis, CQPweb Frequency Lists & Keywords/Keytags, Readings, Final Assessment, Course Wrap-Up, Interviews with Geoffrey Leech, Douglas Biber & Vaclav Brezina, and Optional Video)

## Learning Objectives

By the end of Week 8, you will be able to:

1. Apply a fine-grained **sociolinguistic and pragmatic annotation schema** (the **Lancaster Corpus of Abuse**, 11 metadata/pragmatic fields and 16 functional categories) to distinguish genuinely abusive speech from emphatic, idiomatic, literal, metalinguistic, and reclaimed uses of **Bad Language Words (BLWs)**.

2. Interpret multi-factor corpus findings across **gender, interactional targeting, offence strength, age, and social class**, while diagnosing **combinatorial data sparsity** in multi-way demographic cross-tabulations and distinguishing **age-grading** from **cohort effects**.

3. Contrast **pooled corpus-level significance testing** (Log-Likelihood) against **speaker-level non-parametric inference** (Mann–Whitney U test, 95% confidence intervals, and robust Cohen's $d$) using **BNC64** to avoid overgeneralizing from prolific outlier speakers.

4. Generate, filter, and compare **frequency lists, keywords, key lemmas, key POS tags, key semantic tags, and exclusive-vocabulary lists** across subcorpora and reference corpora in **CQPweb**.

5. Synthesize foundational corpus linguistics perspectives on **diachronic grammatical change** (Geoffrey Leech), **register variation and Multi-Dimensional Analysis** (Douglas Biber), and **corpus epistemology** (Vaclav Brezina), and map them directly to modern NLP challenges (toxicity classification, speaker-disjoint evaluation, intersectional sparsity, and domain shift).

## 1. Introduction, Content Disclaimer & Warm-Up (Steps 8.1 – 8.3)

Week 8 shifts focus to **spoken conversational English**—specifically the empirical study of **Bad Language Words (BLWs)** in everyday British speech. Studying taboo language reflects the core descriptive ethos of Lancaster University's [Department of Linguistics and English Language](http://www.ling.lancs.ac.uk/) and [CASS](http://cass.lancs.ac.uk/): analyzing language *as it is actually used* rather than prescribing how speakers ought to talk. Alongside the lecture series, this final week introduces **BNC64** for speaker-level sociolinguistic queries and concludes the **CQPweb** tutorial sequence with frequency lists and keyword/keytag analysis.

### Content Disclaimer & Community Rules (Step 8.2)

Because Week 8 examines authentic spoken swearing and slurs, learners follow five guidelines:

1. Use bad language words **only** in steps explicitly marked with the disclaimer.
2. Refer to the **analytical category of insult** rather than repeating the slur itself wherever possible.
3. **Never** direct bad language at other learners.
4. Keep all examples strictly **illustrative and analytical**.
5. Adhering to these four rules keeps scholarly discussion within the course code of conduct.

### Warm-Up Activity: Participant Observation (Step 8.3)

Before diving into the British National Corpus (BNC) findings, act as a **participant observer** in your own everyday life (in any language):

- Record approximately **six real-world instances** of bad language you hear or read.
- For each instance, log the **utterance**, **situational context**, **speaker** (e.g., age, gender, relationship), and **hearer/target**.
- Hold these observations to test against the lecture's 16-category pragmatic framework in Step 8.19.

## 2. Lecture: "A Swearing Extravaganza" (Steps 8.4 – 8.11)

*Instructor: Prof. Tony McEnery*

### 2.1 Part 1: Looking at 'Bad Language' & the Lancaster Corpus of Abuse (Step 8.4)

McEnery uses the term **Bad Language Words (BLWs)** rather than "swear words" because taboo lexemes frequently occur in literal, idiomatic, metalinguistic, or playful contexts that are not acts of swearing.

- **Dataset — Lancaster Corpus of Abuse (LCA):** **8,284** manually annotated instances extracted from the **10,000,000-word** orthographically transcribed spoken component of the **British National Corpus (BNC)** (recorded in the early 1990s).
- **Lexical Scope:** Conventional swear words, animal terms of abuse (*pig*), intellect-based insults (*idiot*), racist slurs, and homophobic slurs.

#### The 11-Field LCA Annotation Schema

Every BLW occurrence in the LCA is coded across 11 speaker, hearer, target, and pragmatic dimensions:

| # | Annotation Field | Values / Coding Scheme |
|---|---|---|
| 1 | **Gender of speaker** | `M` (male), `F` (female), `X` (unknown) |
| 2 | **Social class of speaker** | BNC / UK NRS socio-economic codes (`AB`, `C1`, `C2`, `DE`; Aston & Burnard 1998) |
| 3 | **Age of speaker** | BNC age bands (`U15`, `U25`, `U35`, `U45`, `U60`, `60+`) |
| 4 | **Category of insult** | 16 pragmatic/syntactic function codes (`A`–`X`, detailed below) |
| 5 | **Gender of hearer** | `M`, `F`, `X` |
| 6 | **Person of target** | `1` (first person), `2` (second person), `3` (third person), `X` (unknown/none) |
| 7 | **Metalinguistic usage** | `0` (ordinary use), `1` (mentioning/discussing the word itself) |
| 8 | **Animacy of target** | `+` (animate), `-` (inanimate), `X` (unknown/none) |
| 9 | **Gender of target** | `M`, `F`, `X` |
| 10 | **Number of target** | `1` (singular), `2` (plural), `X` (unknown/none) |
| 11 | **Quotation** | `Q` (quoted speech), `N` (non-quoted), `X` (unknown) |

#### The 16 Pragmatic & Syntactic Category Codes

| Code | Category | Illustrative Example |
|---|---|---|
| `A` | Predicative negative adjective | *"the film is shit"* |
| `B` | Adverbial booster | *"Fucking marvellous"* / *"Fucking awful"* |
| `C` | Cursing expletive | *"Fuck You! / Me! / Him! / It!"* |
| `D` | Destinational usage | *"Fuck off!"* / *"He fucked off"* |
| `E` | Emphatic adverb / adjective | *"He fucking did it"* / *"in the fucking car"* |
| `F` | Figurative extension of literal meaning | *"to fuck about"* |
| `G` | General expletive | *"(Oh) Fuck!"* |
| `I` | Idiomatic 'set phrase' | *"fuck all"*, *"give a fuck"* |
| `L` | Literal usage denoting taboo referent | *"We fucked"* |
| `M` | Imagery based on literal meaning | *"kick shit out of"* |
| `N` | Premodifying intensifying negative adjective | *"the fucking idiot"* |
| `O` | Pronominal form with undefined referent | *"got shit to do"* |
| `P` | Personal insult referring to defined entity | *"You fuck!"* / *"That fuck"* |
| `R` | Reclaimed usage (no negative intent) | e.g., in-group reclaimed usage by African American rappers |
| `T` | Religious oath used for emphasis | *"by God"* |
| `X` | Unclassifiable | Ambiguous or incomplete utterance |

### 2.2 Part 2: Swearing and Gender (Step 8.5)

Contrary to popular stereotypes, the spoken BNC reveals **no statistically significant difference in overall BLW frequency** between male and female speakers. However, disaggregating by **individual word**, **offence strength**, and **pragmatic category** exposes sharp qualitative contrasts.

#### Word-Level Gender Differences (Normalized per Million Words)

| BLW | Female (pmw) | Male (pmw) | Overused By | Log-Likelihood (LL) |
|---|---:|---:|:---:|---:|
| `god` | 459.38 | 172.33 | F | 549.09 |
| `fucking` | 99.77 | 284.10 | M | 350.83 |
| `bloody` | 526.71 | 277.80 | F | 314.15 |
| `fuck` | 32.75 | 68.28 | M | 48.98 |
| `pig` | 11.32 | 1.42 | F | 36.55 |
| `hell` | 146.29 | 114.21 | F | 15.69 |
| `bugger` | 39.48 | 25.00 | F | 13.09 |
| `bitch` | 17.14 | 8.54 | F | 11.82 |
| `pissed` | 24.18 | 13.82 | F | 11.45 |
| `jesus` | 9.79 | 18.70 | M | 10.88 |
| `arsed` | 2.45 | 0.20 | F | 9.44 |
| `cunt` | 5.51 | 11.18 | M | 7.54 |
| `fucker` | 0.61 | 3.25 | M | 7.41 |
| `shit` | 80.19 | 63.81 | F | 7.38 |
| `pissy` | 1.22 | 0.00 | F | 7.35 |

#### Offence Strength: The BBFC 5-Tier "Richter Scale of Offence"

To measure strength objectively rather than by intuition, McEnery maps BLWs onto the British Board of Film Classification's (BBFC) public-perception scale (scored 1 to 5):

| Score | BBFC Tier | Representative BLWs |
|:---:|---|---|
| 1 | **Very Mild** | *bird, bloody, crap, damn, god, hell, hussy, idiot, pig, pillock, sod, son-of-a-bitch, tart* |
| 2 | **Mild** | *arse, balls, bitch, bugger, christ, cow, dickhead, git, jesus, jew, moron, pissed off, screw, shit, slag, slut, sod, tit, tits, tosser* |
| 3 | **Moderate** | *arsehole, bastard, bollocks, gay, nigger, piss, paki, poofter, prick, shag, spastic, twat, wanker, whore* |
| 4 | **Strong** | *fuck* (and inflections) |
| 5 | **Very Strong** | *cunt, motherfucker* |

- **Gender $\times$ Strength Pattern:** Female-overused terms cluster heavily in **Very Mild** (*god, bloody, pig, hell*) and **Mild** (*bugger, bitch, pissed, arsed, shit*). Male-overused terms cluster in **Strong** (*fucking, fuck, fucker*) and **Very Strong** (*cunt*), alongside Mild *jesus*.

#### Gender $\times$ Pragmatic Category

| Category | Male (Raw Freq) | Female (Raw Freq) | Overused By | Log-Likelihood (LL) |
|:---:|---:|---:|:---:|---:|
| `G` (General expletive) | 799 | 1,250 | F | 100.09 |
| `E` (Emphatic adv/adj) | 1,131 | 822 | M | 49.10 |
| `B` (Adverbial booster) | 202 | 115 | M | 24.19 |
| `N` (Premodifying neg. adj) | 413 | 517 | F | 11.65 |
| `L` (Literal taboo referent) | 58 | 90 | F | 6.97 |

### 2.3 Part 3: Swearing and Interaction (Step 8.6)

When swearing is directed at a specific human target, speakers exhibit a strong **intragender swearing norm**—directing BLWs disproportionately at members of their own sex (a pattern far more pronounced among male speakers than female speakers):

| Speaker Gender | Male-Directed | Female-Directed | Row LL |
|---|---:|---:|---:|
| **Male speaker** | 702 | 156 | 375.82 |
| **Female speaker** | 392 | 497 | 12.43 |
| **Column LL** | 89.06 | 187.20 | — |

- **Gender-Exclusive Directed Insults:**
  - *Directed exclusively at females:* `slag` (12), `bird` (10), `tart` (10), `tits` (9), `whore` (8), `tit` (7), `birds` (3), `hussy` (3), `whores` (3), `bitches` (2), `slagged` (2), `tarty` (2).
  - *Directed exclusively at males:* `gay` (19), `christ` (17), `wanker` (16), `prick` (7), `pillock` (4), `poofter` (4), `fucker` (3), `moron` (3), `pissing` (3), `pissy` (2).
- **Targeting by Strength:** Male speakers direct Strong and Very Strong terms (`fucking` 254, `fuck` 33, `fucked` 10, `cunt` 15) overwhelmingly at male targets. Female speakers direct `fucking` (58) primarily at female targets, but `cunt` (8) at male targets.

### 2.4 Part 4: Strength of Swearing by Category (Step 8.7)

Different pragmatic functions systematically attract different offence strengths on the 1–5 BBFC scale:

| Rank | Code | Category | Corpus Frequency | Avg. Strength (1–5) |
|:---:|:---:|---|---:|---:|
| 1 | `D` | Destinational usage | 110 | 3.37 |
| 2 | `C` | Cursing expletive | 105 | 3.10 |
| 3 | `R` | Reclaimed usage | 22 | 3.00 |
| 4 | `P` | Personal insult | 756 | 2.48 |
| 5 | `L` | Literal taboo referent | 144 | 2.41 |
| 6 | `E` | Emphatic adv/adj | 1,948 | 2.29 |
| 7 | `B` | Adverbial booster | 312 | 2.22 |
| 8 | `F` | Figurative extension | 384 | 2.01 |
| 9 | `M` | Literal-meaning imagery | 108 | 1.94 |
| 10 | `O` | Pronominal undefined referent | 36 | 1.79 |
| 11 | `N` | Premodifying neg. adj | 828 | 1.69 |
| 12 | `I` | Idiomatic set phrase | 453 | 1.52 |
| 13 | `A` | Predicative neg. adj | 101 | 1.37 |
| 14 | `G` | General expletive | 2,048 | 1.29 |
| 15 | `T` | Religious oath | 53 | 1.01 |

### 2.5 Part 5: Swearing and Age (Step 8.8)

The BNC groups speakers into six age bands (`U15`: 0–14, `U25`: 15–24, `U35`: 25–34, `U45`: 35–44, `U60`: 45–59, `60+`), while the raw BNC XML also stores exact age in years.

| Age Band | Approx. Frequency (pmw) | Avg. Strength (1–5) | Top 4 Categories (Strength Rank) |
|---|---:|---:|---|
| `U15` (0–14) | ~2,425 | 2.24 | `G` (14), `P` (4), `E` (6), `N` (11) |
| `U25` (15–24) | ~3,300 | 2.31 | `G` (14), `E` (6), `P` (4), `N` (11) |
| `U35` (25–34) | ~1,490 | 2.16 | `E` (6), `G` (14), `P` (4), `N` (11) |
| `U45` (35–44) | ~890 | 1.31 | `G` (14), `E` (6), `N` (11), `P` (4) |
| `U60` (45–59) | ~1,075 | 1.55 | `E` (6), `G` (14), `N` (11), `P` (4) |
| `60+` | ~465 | 1.17 | `E` (6), `G` (14), `N` (11), `I` (12) |

- **Key Pattern:** Both **frequency** and **average offence strength** peak sharply in `U25` (15–24) and `U15` (0–14), then decline steeply with age. By `60+`, personal insults (`P`) drop out of the top four categories entirely, replaced by idiomatic set phrases (`I`).
- **Two Crucial Methodological Caveats:**
  1. **Age-Grading vs. Cohort Effect:** Because the BNC is a single synchronic snapshot, it cannot prove whether speakers swear less as they grow older (**age-grading**) or whether older generations simply belonged to a less-swearing historical cohort (**generational/cohort effect**). Separating the two requires longitudinal or repeated diachronic snapshots at 10–20 year intervals.
  2. **Mild Euphemisms:** Checking whether older speakers substitute mild euphemisms (*sugar, dear, boy, blimey, golly*) yielded very little evidence in any age group.

### 2.6 Part 6: Swearing and Social Class (Step 8.9)

Using UK National Readership Survey (NRS) socio-economic bands (`AB` = higher/intermediate managerial & professional, `C1` = supervisory/clerical, `C2` = skilled manual, `DE` = semi-skilled/unskilled manual & unemployed):

| Social Class | Approx. Frequency (pmw) | Avg. Strength (1–5) | Top 4 Words |
|---|---:|---:|---|
| `AB` | ~1,300 | 1.81 | *god > bloody > fuck > hell* |
| `C1` | ~2,600 | 1.76 | *god > bloody > fuck > hell* |
| `C2` | ~3,320 | 2.16 | *bloody > fuck > god > hell* |
| `DE` | ~5,030 | 2.47 | *fuck > bloody > god > hell* |

- **Non-Monotonic Strength Inversion (`AB > C1`):** Although overall BLW frequency rises monotonically from `AB` to `DE`, `AB` speakers use slightly *stronger* BLWs on average (1.81) than `C1` speakers (1.76). This tracks a category rank inversion: `AB` favors `G > E > P > N` (more personal insults `P`, avg. strength 2.48), whereas `C1` favors `G > E > N > P` (more premodifying negative adjectives `N`, avg. strength 1.69).
- **Targeting Order:** Male targets follow `DE > C2 > AB > C1`; female targets follow `DE > AB > C2 > C1`.

### 2.7 Parts 7–8: Combining Factors & Combinatorial Sparsity (Steps 8.10 – 8.11)

Because the spoken BNC was balanced on single demographic variables marginally rather than on their Cartesian product, a full 3-way cross-tabulation (`Age [6] x Sex [2] x Class [4] = 48 cells`) suffers from severe **data sparsity**:

- Male `AB` aged 25–34: only **2,259 words**
- Male `C1` aged 15–24: only **3,796 words**
- Female `DE` aged 0–14: only **812 words**

To avoid unreliable estimates, McEnery instead computes 2-way interactions (`Age x Sex = 12 cells`, `Class x Sex = 8 cells`) on three high-frequency BLWs (`bloody`, `fucking`, `shit`).

#### Interaction 1: Gender $\times$ Age (pmw)

| Word (Speaker Sex) | `U15` | `U25` | `U35` | `U45` | `U60` | `60+` |
|---|---:|---:|---:|---:|---:|---:|
| `bloody` (Male) | 87.85 | 154.82 | **416.94** | 305.73 | 362.50 | 372.75 |
| `fucking` (Male) | 111.64 | **903.46** | 875.43 | 33.56 | 191.24 | 6.55 |
| `shit` (Male) | 118.06 | 168.97 | 126.62 | 50.09 | 18.98 | 9.70 |
| `bloody` (Female) | 27.95 | 348.99 | 342.30 | 157.57 | **552.81** | 121.49 |
| `fucking` (Female) | 43.39 | **149.99** | 70.23 | 10.04 | 120.28 | 0.00 |
| `shit` (Female) | 37.64 | **208.64** | 7.74 | 9.16 | 26.96 | 1.19 |
| **Combined Total** | 426.53 | 1,934.88 | 1,839.26 | 566.16 | 1,272.77 | 511.69 |

#### Interaction 2: Gender $\times$ Social Class (pmw)

| Word (Speaker Sex) | `AB` | `C1` | `C2` | `DE` |
|---|---:|---:|---:|---:|
| `bloody` (Female) | 69.41 | 323.31 | 441.65 | **716.75** |
| `fucking` (Female) | 4.45 | 60.77 | 86.42 | **242.30** |
| `shit` (Female) | 43.06 | 66.86 | 68.68 | **112.74** |
| *Female Subtotal* | *116.91* | *450.94* | *596.74* | *1,071.78* |
| `bloody` (Male) | 282.85 | **565.88** | 422.63 | 429.23 |
| `fucking` (Male) | 122.75 | 94.72 | 824.39 | **1,080.01** |
| `shit` (Male) | 66.99 | **162.58** | 126.22 | 136.63 |
| *Male Subtotal* | *472.58* | *823.18* | *1,373.24* | *1,645.88* |

- **Sociolinguistic Conclusion:** McEnery emphasizes that swearing patterns are **socially constructed** (shaped by age-specific social norms, class expectations, and gendered conventions)—not biologically or genetically determined.

## 3. BNC64 Search and Compare: Speaker-Level Statistics (Steps 8.12 – 8.14)

Step 8.12 recaps the full MOOC software suite—`#LancsBox`, [USAS](http://ucrel.lancs.ac.uk/usas/), Sketch Engine, CQPweb—and introduces the fifth tool: **[BNC64 Search and Compare](http://corpora.lancs.ac.uk/bnc64/)**.

### Corpus Design & Query Syntax (Step 8.13)

- **Sampling Frame:** **1.5 million words** extracted from the **demographic (informal conversational)** spoken BNC, comprising **64 individual speakers** (32 male, 32 female), balanced across gender, age, socioeconomic status, and UK regions.
- **Query Syntax:**
  - Single words or multi-word phrases
  - Semicolon `;` for multiple expressions (e.g., `old; new`)
  - Wildcards: `?` (any single character), `*` (zero or more characters, e.g., `fuck*`), `@` (any single word)
  - Full regular expressions

### The Critical Statistical Insight: Pooled vs. Speaker-Level Inference

Querying `fuck*` in BNC64 displays two complementary views:
1. **Pooled Group Panels:** Male (blue) vs. Female totals (raw frequency, normalized per 10,000 words, and KWIC concordances).
2. **Individual Speaker Distribution:** All 64 speakers plotted individually (hover for demographics, click for speaker-specific concordances).

This exposes a fundamental statistical trap in corpus linguistics:

| Statistical Test | Unit of Analysis | Result for `fuck*` (Male vs. Female) | Implication |
|---|---|---|---|
| **Log-Likelihood (LL)** | Pooled token counts (treats words as independent) | **Statistically significant** (Male > Female) | Inflated by a handful of prolific male swearers |
| **Mann–Whitney U test** | Individual speakers ($N = 64$) | **No statistically significant gender effect** | Most speakers in *both* groups use strong BLWs rarely or not at all; instead, **age** is statistically significant for both males and females |

BNC64 also reports **"new statistics"**—specifically **mean difference**, **95% confidence intervals (CIs)**, and **robust Cohen's $d$**—encouraging researchers to evaluate effect size and precision alongside $p$-values.

### Practical Activity (Step 8.14)

Use [BNC64](http://corpora.lancs.ac.uk/bnc64/) to test additional bad language words from the lecture (e.g., `bloody`, `shit`, `god`, `hell`, `cunt*`) and evaluate how closely speaker-level patterns in BNC64 align with or nuance the whole-BNC population averages.

## 4. CQPweb: Frequency Lists, Keywords & Keytags (Steps 8.15 – 8.17)

*Instructor: Dr Andrew Hardie (Demo corpus: Brown Family Extended — `6,897,517` tokens, ~142,000 word types; CQPweb v3.0.15)*

### 4.1 Frequency Lists (Step 8.15)

- **Default View:** Whole corpus, word forms sorted by descending frequency (`the` $\approx$ 397,000, followed by `.`, `,`, `of`, `and`, `to`, `in`, `that`). Note that **punctuation always counts as tokens** in CQPweb.
- **Full Download:** Plain-text export downloads the entire frequency list all the way down to **hapax legomena** (words occurring exactly once).
- **Multi-Layer Frequency Lists:**
  - **Word forms:** Raw surface tokens.
  - **POS tags:** E.g., `NN1` (singular common noun) outranks `AT` (articles); 426 tag types appear (including rare encoding artifacts). Clicking a tag opens concordances (e.g., `RG` degree adverbs like *very*, where inspection also catches tagging errors such as *ruddy* misclassified as a proper name).
  - **Semantic tags (USAS):** E.g., `M1` (movement) = ~61,000 hits.
  - **Lemmas:** Grouping inflections collapses forms (e.g., lemma `she` merges `she` + `her`; `PUNC` punctuation lemma is ~2x more frequent than `the`).
- **Subcorpus Comparisons:** Comparing genre subcorpora immediately reveals register profiles—in **Fiction**, punctuation and pronouns (`I, she, you`) surge to the top; in **Learned** academic prose, `the` dominates and personal pronouns disappear from the top ranks.
- **Display, Sort & Filter Controls (Combinable):**
  - Items per page: 50 up to 1,000.
  - Sort order: most frequent, least frequent, or alphabetical (punctuation first, then numerals, with `A` beginning around rank ~13,000).
  - Frequency range filter (e.g., `10` to `10,000`).
  - Pattern filter: `starts with` (*stab*), `ends with` (*ing*), `contains` (*str*), or `exact` (*stress*).

### 4.2 Keywords, Keytags & Exclusive Vocabulary (Step 8.16)

Keyword analysis compares **two frequency lists** to identify items significantly overused or underused in List 1 relative to List 2.

- **Comparison Modes:**
  1. *Subcorpus vs. subcorpus* within the same corpus (e.g., Fiction 1.7M words vs. General Prose 2.8M words).
  2. *Corpus vs. public frequency list* (e.g., written Brown Family vs. half-spoken BNC Sampler, where spoken discourse markers emerge as strong negative keywords: `eh, yeah, you, I, em, oh, mmm, nt, yes`).
- **Default Parameters:** Minimum frequency `5` in both lists, significance threshold `0.01%` (Log-Likelihood $\approx 16+$), **Log-Likelihood** statistic.
  - **`+` (Positive keywords):** Higher relative frequency in List 1 (e.g., `she` occurs ~17,000 times in Fiction vs. ~4,000 in General Prose, LL $\approx 15,500$).
  - **`-` (Negative keywords):** Higher relative frequency in List 2.
  - Every keyword links directly to its KWIC concordance.
- **Beyond Words — Key Lemmas, Key POS Tags & Key Semantic Tags:**
  - *Key POS tags* reveal grammatical register profiles: Fiction overuses past-tense verbs and personal pronouns; Non-fiction overuses singular/plural nouns, `of`, adjectives, and numerals.
  - *Key semantic tags* highlight overarching topical and conceptual domains.
- **Compare Frequency Lists by Filtering (Exclusive Vocabulary):** Instead of statistical keyness, filter for items occurring $\ge 1$ in List 1 and **exactly 0** in List 2 (e.g., Fiction-only forms like *shook, knotted, laughed, stirred, Sam* vs. Learned-only scientific terminology).
- **Lockwords:** CQPweb also supports **lockword** analysis (identifying words whose frequency remains statistically *constant* across two corpora, complementing keywords).
- *(Step 8.17 provides the CQPweb software troubleshooting forum.)*

## 5. Readings, Discussion & Final Assessment (Steps 8.18 – 8.20)

### 5.1 Core & Multilingual Readings (Step 8.18)

1. **Mollin, S. (2007).** [‘The Hansard hazard: gauging the accuracy of British parliamentary transcripts’](https://www.lancaster.ac.uk/users/moocs/corpus/publications/corpora-mollin.pdf). *Corpora*, 2(2), 187–210 ([Corpora journal](http://www.euppublishing.com/journal/cor), Edinburgh University Press). Examines how official parliamentary transcripts edit out spoken disfluencies and features, warning corpus researchers against treating edited transcripts as verbatim speech.
2. **McEnery, T. (2005).** [*Swearing in English: Bad Language, Purity and Power, 1586 to the Present*](https://www.lancaster.ac.uk/users/moocs/corpus/publications/swearing.pdf) (Chapter 2, Routledge; [full book link](http://www.amazon.co.uk/Swearing-English-Language-Routledge-Linguistics-ebook/dp/B000OI0XXM/tag=futur-lan-21)). Presents the full LCA methodology and sociolinguistic analysis covered in Steps 8.4–8.11.
3. **Spanish Reading:** Ballesteros Panizo, M. P., [*Hacia una teoría compleja de la entonación y análisis de la melodía del habla de Navarra*](http://www.unav.edu/publicaciones/revistas/index.php/rilce/article/view/303) (*RILCE*).
4. **Portuguese Reading:** Moniz, H., Mata, A. I., & Trancoso, I. (2011). [“A classificação das disfluências como mecanismos de (dis)fluência e os seus contextos prosódicos”](http://www.clul.ulisboa.pt/files/ana_mata/APL_2011_Moniz_Mata_Trancoso_Vfinalrevista.pdf), *XXVI Encontro Nacional da Associação Portuguesa de Linguística*, Porto.

### 5.2 Discussion & Final Assessment (Steps 8.19 – 8.20)

- **Discussion (Step 8.19):** Evaluate your Step 8.3 Warm-Up examples against the LCA framework. Consider cross-linguistic differences (if your examples are not in English), contextual variables missing from the 11-field schema, and lexical/pragmatic innovations in swearing since the early 1990s BNC recordings.
- **Final Assessment (Step 8.20):** A 10-question summative assessment covering Weeks 1–8; learners require **>50%** to pass for a verified certificate.

## 6. Course Wrap-Up & Learning Journal Analysis (Steps 8.21 – 8.23)

In **Step 8.21 (Final Words from Tony)**, Prof. Tony McEnery points learners toward three next steps for advancing in corpus linguistics:

1. **Foundational Textbook:** Biber, D., Conrad, S., & Reppen, R. (1998), *Corpus Linguistics: Investigating Language Structure and Use* (Cambridge University Press)—complementing the interview with Douglas Biber in Step 8.25.
2. **Open-Access Research:** The [ICAME Journal](https://icame.info/icame-journal/) (available free online) for peer-reviewed English corpus linguistics research.
3. **Programming & Advanced Statistics:** The [work of Stefan Gries](http://www.stgries.info/research/overview-research.html) for corpus programming (R/Python) and statistical modeling.

- **Acknowledgements & Self-Analysis (Steps 8.22 – 8.23):** After thanking the course team and interviewees, **Review Your Journal** invites you to save your 8-week learning journal as a `.txt` file and load it into **`#LancsBox`**—applying frequency lists, concordances, and collocations to analyze your own writing and conceptual progression across the course.

## 7. Researcher Interviews & Optional Video (Steps 8.24 – 8.27)

### 7.1 In Conversation with Geoffrey Leech: Grammatical Change in English (Step 8.24)

*Tony McEnery interviews Emeritus Prof. Geoffrey Leech (joined Lancaster in 1969; [obituary and tributes](http://wp.lancs.ac.uk/geoffreyleech/)).*

- **The Brown Family "Observatory":** Built to match the 1961 American **Brown Corpus** (1M words, 2,000-word written samples), the British **LOB Corpus** (1961) was later paired with 1991 Freiburg counterparts (**Frown** and **FLOB**, Christian Mair & Marianne Hundt), extended backward to **1931** (BLOC/B-LOB) and **1901**, and forward to **2006** (**BE06 / AmE06**, Paul Baker).
- **"Stop-Motion Photography" of Language:** Over 30-year intervals, grammar does not invent new parts of speech or pronouns; instead, change manifests as statistically significant **frequency shifts** across five interacting macro-trends:
  1. **Colloquialisation:** Spoken norms invading printed writing—dramatic rise in contractions (*don't* vs. *do not*) and a corresponding decline in entrenched written constructions like the **passive voice**.
  2. **Proscriptivism (Prescriptivism):** An anti-passive vendetta led by style guides and reinforced by grammar checkers (e.g., Microsoft Word), strongest in American English with British English trailing by roughly 50 years.
  3. **Americanisation:** British English frequently (though not universally) following American grammatical trends.
  4. **Densification:** Packing more information into fewer words via stacked **noun–noun compounds** instead of prepositional phrases (e.g., Leech's Cumbria supermarket headline: *"Cumbria tree killer fungus alert"*—five nouns in a row).
  5. **Grammaticalisation:** Lexical phrases collapsing into grammatical auxiliaries (*going to* $\to$ *gonna*; *want to* $\to$ *wanna*). Consequently, core **modal auxiliaries** (*must, can, will*) are declining sharply in both US and UK English, replaced by **semi-modals** (*have to, need to, going to*), especially in the domain of obligation (*must* $\to$ *have to / need to*).

### 7.2 In Conversation with Douglas Biber: Registers & Multi-Dimensional Analysis (Step 8.25)

*Vaclav Brezina interviews Prof. [Douglas Biber](http://nau.edu/CAL/English/Directory/Douglas-Biber/) (Northern Arizona University; [additional lecture from Doug](https://www.lancaster.ac.uk/users/moocs/corpus/people/biber-wk8/index.htm)).*

- **Origin Story & Centrality of Register:** Working as a full-time computer programmer while hand-annotating fiction for his dissertation (before his advisor Ed Finegan introduced him to corpora in the early 1980s), Biber had already discovered in late-1970s fieldwork on **Somali focus markers** that the same grammatical feature serves dramatically different functions across narrative vs. conversational registers.
- **Online & Hybrid Registers:** Studying web registers via crowdsourcing revealed two major insights:
  1. **Hybrid Registers:** Reader disagreement over a web document's register was not noise—many texts genuinely combine multiple communicative purposes (e.g., informing *and* persuading, just as a *Time* magazine article shifts from reporting facts to arguing opinions). This forces corpus linguists to question monolithic print categories like "magazine" or "newspaper."
  2. **True Random Sampling:** While a random sample of all print texts (including mailbox flyers and post-office notices) is virtually impossible, the web enables genuine random sampling of everyday registers that were previously invisible.
- **Universal Finding from Multi-Dimensional Analysis (MDA):** Across languages and discourse domains, the primary axis of variation (**Dimension 1**) consistently contrasts:
  - **Oral / Clausal discourse:** Rich in finite/dependent clauses, verbs, pronouns, adverbs, and stance features—driven by **real-time online production constraints** (thinking and speaking simultaneously requires verbs and clauses).
  - **Literate / Phrasal discourse:** Fewer verbs, dense nouns, nominalizations, and prepositional/noun-modifying phrases—enabled by offline writing and editing.
  - Remarkably, this dimension recurs *within* conversation alone, *within* written academic articles (humanities = more clausal vs. natural sciences = extremely phrasal), and **diachronically** (18th/19th-century science writing was far more clausal than late-20th-century science writing).
- **Three Priorities for Modern Corpus Linguistics:**
  1. **Research questions first, tools second:** Let linguistic problems drive corpus methodology, not vice versa.
  2. **Bring back the *text*:** Huge "lossy" web corpora bundled with search bars obscure the fact that a corpus is a **collection of texts** belonging to registers; texts should remain the primary unit of analysis.
  3. **Token vs. Type Distributions:** Corpus linguistics faces a unique quantitative challenge unlike fields such as biology (where species in a forest are small and finite): modeling **token rates** alongside **type distributions** (how many distinct words exist in an unbounded domain like academic writing, and how top-$k$ word lists shift with text selection).

### 7.3 In Conversation with Vaclav Brezina: BNC64 & Corpus Epistemology (Step 8.26)

*Tony McEnery interviews [Vaclav Brezina](http://www.lancaster.ac.uk/linguistics/about-us/people/vaclav-brezina) on revisiting swearing via [BNC64](http://corpora.lancs.ac.uk/bnc64/).*

- **Depth vs. Breadth (Individual Variation vs. Population Averages):** Population averages capture overarching patterns, but disaggregating 64 individual speakers reveals that only a **minority** of speakers in either gender use strong BLWs (*fuck, cunt*) frequently. Confusing a few **salient archetypes** with an entire demographic group fuels stereotypes and overgeneralization.
- **Metadata Integrity Matters:** McEnery recounts an early BNC study where `AB` (top managerial) speakers spuriously appeared to swear more than any other class—until Andrew Hardie and Lou Burnard audited and repaired incomplete/erroneous spoken BNC metadata in Oxford, reversing the interpretation even though the raw transcripts hadn't changed.
- **Corpus Epistemology ("Telescopes" & Toolboxes):** Different corpora and statistical lenses reveal different facets of linguistic reality; no single "killer tool" answers every question, so corpus linguists must triangulate methods.
- **Design Trade-Offs (BNC32 $\to$ BNC64):**
  - *Context control:* Restricting BNC64 to the **demographic** (friends-and-family) spoken section holds situational context constant where swearing is most productive, at the cost of generalizability to formal/context-governed speech.
  - *Scaling stability vs. rare words:* Proportional sampling yielded consistent patterns when doubling from **BNC32** (16M/16F) to **BNC64** (32M/32F), but smaller corpora hit a ceiling for low-frequency lexemes (high-frequency `fuck` is well represented in 1.5M words, whereas rare `cunt` still requires the full 10M-word BNC).

### 7.4 Optional Advanced Video (Step 8.27)

- **[Jonathan Culpeper — Language Change](https://www.youtube.com/watch?v=9ZoKZ0x-CWY):** Optional advanced presentation extending the week's historical and diachronic perspective.

## 8. Bridging Week 8 to NLP & Computational Linguistics

| Week 8 Corpus Concept | Direct NLP / CL Counterpart | Practical Takeaway for NLP Practitioners |
|---|---|---|
| **LCA 16-Category Pragmatic Schema** (`G`, `B`, `R`, `L`, `Metalinguistic`, `Quotation`) | **Toxicity, hate-speech & abusive-language detection** | Lexicon/keyword blocklists fail catastrophically on non-abusive uses (*"fucking marvellous"*, reclaimed in-group slurs, quoted/metalinguistic mentions). Models need pragmatic and discourse-level context—and annotation guidelines must explicitly separate lexical taboo from abusive intent to avoid demographic false positives. |
| **BNC64 Mann–Whitney U vs. Pooled Log-Likelihood** | **Hierarchical modeling, cluster-robust inference & speaker-disjoint splits** | Treating tokens as i.i.d. inflates significance when a few prolific speakers/users dominate a class. In both statistical NLP and dataset evaluation, model speaker/author random effects (e.g., mixed-effects models) and enforce **speaker-disjoint / author-disjoint** train–validation–test splits to prevent data leakage. |
| **3-Way BNC Sparsity (`6 x 2 x 4 = 48` cells)** | **Intersectional fairness & subgroup evaluation** | Balancing a dataset marginally (50/50 gender, equal age bands) does *not* guarantee adequate coverage of joint demographic intersections (e.g., Female DE 0–14 = 812 words). Always audit joint subgroup counts before claiming demographic robustness. |
| **Metadata Repair (BNC `AB` class bug) & Mollin's *Hansard Hazard*** | **Data provenance, label noise & ASR/transcript normalization** | Corrupted metadata can invert scientific conclusions even when raw text is untouched; similarly, edited parliamentary transcripts (e.g., Europarl/Hansard) erase spoken disfluencies and cannot substitute for verbatim conversational speech when training ASR or dialogue systems. |
| **Leech's Diachronic Shifts & Biber's Oral/Literate MDA Dimension** | **Temporal domain shift, register-aware pretraining & stylometry** | Language shifts continuously (colloquialisation, densification, modal decline), and web corpora are dominated by **hybrid registers**. Biber's clausal-vs.-phrasal features remain high-signal, interpretable predictors for register classification, readability modeling, style transfer, and AI-generated text detection. |
| **CQPweb Multi-Layer Frequency, Keytags & Lockwords** | **Exploratory Data Analysis (EDA), domain adaptation & feature selection** | Comparing key lemmas, key POS tags, key semantic tags, and exclusive ($f_1 \ge 1, f_2 = 0$) vocabulary provides fast, transparent diagnostics of train/test domain mismatch before fine-tuning neural models. |
