# Week 3: Discourse Analysis, Dispersion & Keywords in Practice

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Prof. Tony McEnery & Prof. Vaclav Brezina
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

In Weeks 1 and 2, you built your core toolkit: concordances, frequencies, collocations, and keywords. Now we put those tools to work on real-world **discourse analysis**. Through a landmark Lancaster University case study on how UK newspapers represent refugees, asylum seekers, immigrants, and migrants (**RASIM**), you will see how quantitative corpus statistics and qualitative close reading reinforce one another. In the hands-on lab, you will master the **Words** tool in **`#LancsBox X`** to measure dispersion, linguistic units, and keywords, and explore how corpus methods apply to media studies, corporate finance, and international relations.

## What You'll Learn

By the end of Week 3, you will be able to:

- Explain how **corpus linguistics** strengthens **(Critical) Discourse Analysis (CDA)** through large-scale pattern detection, gisting ("aboutness"), and **triangulation**.
- Build and clean a **Boolean/wildcard query** to collect a specialized press corpus while filtering out unrelated "false friends."
- Distinguish **semantic prosody** from **discourse prosody** and spot **topoi** (recurrent themes), quantity metaphors, and coordinated clusters (*"X and Y"*).
- Combine automated queries with **manual concordance reading** to detect stance and subtle indirect framing.
- Compute and interpret **relative frequency**, **dispersion** (`Range %`, `SD`, `CV`, `Juilland's D`, `DP`, `ARF`), and **keyword statistics** (`Simple Maths`, `Log-Likelihood`, `%DIFF`, `Log Ratio`) in **`#LancsBox X`**.
- Analyze how media discourse shifts over time (e.g., the "9/11 effect" in UK press coverage of Islam and Muslims, 1998–2009).

## Quick Warm-Up (≤ 15 Minutes)

Find one recent online news article (for example, from *The Daily Express*, *The Daily Mail*, or *The Guardian*) mentioning refugees, migrants, or asylum seekers. Spend up to 15 minutes noting what labels, metaphors, and stance the article uses. Keep your notes for the reflection prompt at the end of Week 3.

## 1. Corpus Linguistics Meets (Critical) Discourse Analysis

Traditional **Critical Discourse Analysis (CDA)** excels at deep qualitative close reading of power and ideology in text—but because it is done by hand, analysts can only read a handful of articles, risking **cherry-picking** and limited generalizability.

Adding corpus linguistics (Baker, 2006) solves this in five practical ways:
1. **Shows the "big picture":** Exposes cumulative, *"drip, drip, drip"* patterns across thousands of texts.
2. **Gisting ("aboutness"):** Keywords quickly point you to the main themes in a huge archive.
3. **Guides close reading:** Highlights which phrases deserve detailed manual inspection.
4. **Scales up qualitative checks:** Concordances let you inspect hundreds of examples side by side.
5. **Triangulation:** Cross-checks intuitions using multiple methods and data slices.

### Core Discourse Concepts

| Concept | Plain-English Definition | Role in Week 3 |
| :--- | :--- | :--- |
| **Keyword / Key Cluster** | A word or 2–3 word phrase significantly more common in a target corpus than in a reference corpus. | Reveals thematic differences between tabloids and broadsheets. |
| **Collocation** | Two words co-occurring above chance within a set window. | Surfaces habitual pairings (e.g., water metaphors with `refugees`). |
| **Semantic Prosody** | The consistent positive or negative aura a word gets from its collocates (Louw, 1993). | Explains how neutral-looking words carry evaluative coloring. |
| **Discourse Prosody** | Evaluative attitude extending across multi-word strings in discourse (Stubbs, 2001). | Captures framing across full phrases and clauses. |
| **Topos (pl. *topoi*)** | A recurrent theme or argument warrant in discourse (Reisigl & Wodak, 2001). | Groups hundreds of keywords into clear themes (Number, Abuse, Cost, Threat, Plight). |

> **Why This Matters (Practical & NLP Takeaway):** In NLP, corpus-based CDA parallels **framing analysis**, **media bias detection**, and **stance detection**. Automated classifiers often miss *indirect framing*, *negation*, and *reported speech*—so pairing automated signposting with manual concordance auditing is a gold-standard workflow.

## 2. Case Study: Refugees & Asylum Seekers in the UK Press (1996–2005)

Prof. Tony McEnery walks through an ESRC-funded Lancaster project examining UK newspaper representations of **RASIM** (**R**efugees, **A**sylum **S**eekers, **I**mmigrants, and **M**igrants) across 1996–2005 (harvested from **LexisNexis** and **Factiva**).

### Step 1: Building a Clean Search Query

Instead of guessing search terms, the team built a small pilot corpus, extracted keywords against the **BNC Sampler**, expanded with wildcards (`*` = zero or more characters), and checked concordances to filter out **"false friends"**—specifically Spanish football clubs (`deportivo`) and behavior (`deportment`) matched by `deport*`:

```text
refugee* OR asylum OR deport* OR immigr* OR emigr* OR migrant*
OR "illegal alien" OR "illegal entry" OR "leave to remain"
AND NOT deportivo AND NOT deportment
```

### Step 2: Tabloids vs. Broadsheets Corpus

| Subcorpus | Newspapers Included | Articles | Total Words |
| :--- | :--- | ---: | ---: |
| **Tabloids** | *Express*, *Daily Mail* (+ *Mail on Sunday*), *Daily Mirror* (+ *Sunday Mirror*), *People*, *Star*, *Sun* | 50,476 | 29,883,001 |
| **Broadsheets** | *Business*, *Guardian* (+ *Observer*), *Independent* (+ *Sunday*), *Telegraph* (+ *Sunday*), *Times* (+ *Sunday*) | 100,242 | 87,001,072 |

*Why is the tabloid corpus smaller in word count?* Simply because **broadsheet articles are longer on average** than tabloid articles—not because tabloids ignore immigration. That is why every comparison uses normalized frequencies or statistical tests.

### Step 3: Keywords & Themes (*Topoi*)

Comparing Tabloids against Broadsheets at a strict cutoff ($p < 1 / 100\text{ billion}$) reveals a striking split. **Plight** is the *only* theme where broadsheets have more keywords than tabloids:

| Theme (*Topos*) | Tabloid Keywords | Broadsheet Keywords |
| :--- | :--- | :--- |
| **Query & Labels** | `emigrated/ing`, `immigrant(s)`, `immigration`, `migrants`, `refugee(s)` | `claimant`, `emigre(s)`, `foreign` |
| **Entry** *(All Tabloid)* | `arrivals`, `arrive(d/ing)`, `passengers`; `eurostar`, `ferry/ies`, `container`, `train(s)`, `truck(er)(s)`, `lorry/ies`; `calais`, `channel`, `chunnel`, `dover`, `eurotunnel`, `heathrow`, `tunnel`; `passport(s)`, `smuggle(d/ing)`, `sneak(ed/ing)`, `stowaway(s)` | *(None)* |
| **Number** | `flood`, `flooding`, `hundreds`, `influx`, `number(s)`, `rocketed`, `swamped`, `thousands` | `dozens` |
| **Abuse** | `abuse(d/ing)`, `bride(s)`, `cheat(s/ing)`, `marriage(s)`, `married`, `marry(ing)`, `racket(eers)`, `scam(s)`, `wedding(s)` | *(None)* |
| **Cost & Finances** | *Their side:* `benefit(s)`, `handout(s)`, `job(s)`, `scroungers`, `spongers` · *Our side:* `cost(ing)`, `expense`, `jobless`, `rocketed`, `strain`, `tax(es)`, `taxpayer(s)` | *(None)* |
| **Threat** | *Crime:* `crime`, `criminal(s)`, `cronies`, `crooks`, `gang(s)`, `gangmasters`, `gangsters`, `murder(ed/er/s/ing)` · *Terrorism:* `antiterrorism`, `antiterrorist`, `anthrax`, `extremists`, `fanatic(al/s)` | *(None)* |
| **Legality, System & Unwelcome** | `citizenship`, `claim(ants/ed/ing/s)`, `permit(s)`; `bogus`, `failed`, `fake`, `false`, `genuine`, `illegal(ly/s)`, `legal(ly)`, `posing`; `crisis`, `laws`, `lax`, `loophole`, `mockery`; `boot(ed)`, `crack(down)`, `deport(ation/ed/ing)`, `kick(ed)`, `leave` | `authentic`, `legitimacy` |
| **Plight** | `desperate(ly)`, `devastated/ing`, `horrific`, `horrified`, `horror`, `misery`, `tragedy`, `tragic(ally)`, `victim(s)` | `airstrikes`, `ceasefire`, `conflict(s)`, `coup`, `displaced`, `dissident(s)`, `earthquake`, `exile(s)`, `genocide`, `holocaust`, `insurgency`, `massacres`, `militants`, `military`, `militia(men/s)`, `nationalism/ist`, `occupation/ed`, `rebel(s)`, `sanctions`, `survivors` |

Notice how even **Plight** is framed differently: broadsheets focus on **geopolitical causes** (`airstrikes`, `genocide`, `sanctions`), while tabloids rely on **emotional adjectives** (`desperate`, `horrific`, `tragic`).

## 3. Collocates, Key Clusters & Close Concordance Reading

Keywords show what is *different*, while collocates and concordances show what *both* press types share.

### Collocates of `refugees`: Quantity Metaphors & Plight

Across both tabloids and broadsheets ($p < 1 / 100\text{ billion}$), `refugees` attracts:
- **Quantity/Water/Animal Metaphors:** Tabloid-only (10 forms: `convoy`, `flock/ing`, `herded`, `overcrowded`, `stormed`, `stream`, `swamp/ing`, `swarmed`); Broadsheet-only (8 forms: `flocked`, `flooded`, `freight`, `load`, `million`, `numbering`, `streamed`, `swells`); Shared by both (6 forms: `flood`, `flooding`, `pour`, `poured`, `pouring`, `streaming`).
- **Plight Collocates:** Roughly balanced—Tabloid-only (24 forms), Broadsheet-only (19), Shared (19).

### Key Clusters with `illegal` & Forced Equivalence (`and`)

Because adjectives often sit between `illegal` and a noun (*illegal **Albanian** immigrants*), researchers manually sorted `illegal` concordances to the right. Overall, `illegal` appeared **2.54× more often** in tabloids (**457.10 pmw**) than broadsheets (**180.31 pmw**), led by `illegal residence` (325.40 vs. 121.18 pmw), `illegal work` (18.98 vs. 8.85), `illegal entry` (11.91 vs. 7.62), and `illegal means` (0.57 vs. 0.10).

Crucially, coordinated **`and` clusters** merge distinct discourses into one implied threat: *Tabloid-only:* `immigration and crime`, `immigrants and criminals`, `immigration and fraud`, `immigrants and terrorists`, `immigration and terrorism`; *Shared:* `immigration and smuggling`.

### Close Reading at Scale: `POSE AS` and `suffocated` / `drowned`

- **`POSE AS`:** Appears ~3× more in tabloids overall (24.19 vs. 8.66 pmw) and **~8× more** near RASIM terms (7.16 vs. 0.89 pmw). Manual coding uncovered four patterns:
  1. **`X` pose as RAS to enter** (criminals, terrorists, spies): *As fact* (51.4% Tabloids, 58.9% Broadsheets); *Questioned/reported view* (**0.0% Tabloids**, **11.5% Broadsheets**).
  2. **Police/reporters pose as RASIM to expose flaws:** 22.9% Tabloids, 16.7% Broadsheets.
  3. **RASIM pose as nurses/students/workers to exploit citizens:** **23.4% Tabloids**, **0.0% Broadsheets**.
  4. **Criminals pose as aid workers/peacekeepers to harm RASIM:** 1.9% Tabloids, 0.0% Broadsheets.
- **`suffocated` & `drowned` (Tragedy Reports):** Even when reporting migrant deaths (e.g., Dover lorry suffocations, Morecambe Bay drownings), roughly half of reports attach negative legality framing—either **directly** (*"58 illegal immigrants suffocated"*, *"illegal cargo"*) or **indirectly** (*sneaking in*, *trafficking*, *lax laws*):

| Framing Type | `suffocated` (Tabloids / Broadsheets) | `drowned` (Tabloids / Broadsheets) |
| :--- | :---: | :---: |
| **Direct attribution** | 28.3% / 19.6% | 36.2% / 23.3% |
| **Indirect framing** | 17.5% / 26.2% | 17.2% / 15.8% |
| **TOTAL negative framing** | **45.8% / 45.8%** | **53.4% / 39.0%** |

**Main Conclusions:** (1) UK press blurs legal labels into one negative **RASIM** umbrella; (2) differences between tabloids and broadsheets are mostly **of degree, not kind** (both use water metaphors and legality framing); (3) macro-groups hide variation between individual papers (e.g., *Guardian* vs. *Telegraph*); and (4) automated counts must always be paired with manual concordance reading.

## 4. Hands-On Lab: Frequency, Dispersion & Keywords in `#LancsBox X` (`Words` Tool)

### Key Concepts Behind the `Words` Tool

- **Four Word Units:** **Token** (each running word), **Type** (unique word form), **Lemma** (base headword + POS, e.g., `go_V`), and **Lexeme** (lemma + semantic tag). You can also switch directly to `class`, `pos` ([CLAWS7](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fclaws7tags.html)), or `sem` ([USAS](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fusas%2FUSASSemanticTagset.pdf)).
- **Relative Frequency (per 10,000 default in `#LancsBox` tutorials):** For example, `of` in the BNC occurs 3,049,564 times in 98,542,825 tokens → **309.46 per 10,000 words**. *(Note: In BNC2014 `informal speech`, the #1 word is **`I`**, not `the`!)*
- **Dispersion Metrics** (checking whether a word is evenly spread or clumped in one file):
  - **`Range` / `Range %`:** Number or % of texts containing the word (higher = wider spread).
  - **`SD` / `CV`:** Standard deviation and coefficient of variation across texts.
  - **`Juilland's D`:** $1$ = perfectly even; $0$ = clumped in one text.
  - **`DP` (Deviation of Proportions):** **$0$ = most even; $1$ = most uneven** (accounts for unequal text lengths).
  - **`ARF` (Average Reduced Frequency):** Frequency discounted for clumping/burstiness.
- **Keywords & Lockwords:** Comparing a target corpus ($C$) against a reference corpus ($R$) surfaces **Positive Keywords** (more common in $C$), **Negative Keywords** (more common in $R$), and **Lockwords** (similar in both). `#LancsBox X` computes **Simple Maths** *(default)*, **Log-Likelihood ($G^2$)**, **%DIFF**, and **Log Ratio** ($\log_2$ ratio—each $+1$ means twice as frequent).

> **Why This Matters (Practical & NLP Takeaway):** `Range` is identical to document frequency (`df`) in TF-IDF, while `DP` and `ARF` address unequal document lengths and burstiness (just like BM25). And as Worksheet 3 shows, **~56.9% of unique word types in BNC2014 occur only once** (*hapax legomena*)—the exact statistical reason modern LLMs use subword tokenizers (BPE/WordPiece) instead of word-level vocabularies.

### Quick `#LancsBox X` Workflows (BNC2014 v2.0)

1. **Core Academic Verbs:** Select `academic prose` → unit `lemma` (335,019 lemmas) → filter `Term` by `_V` (17,785 verbs) → filter `Range % >= 10` → yields **550 core academic verbs** (*calculate, establish, reveal, highlight, estimate*).
2. **Custom Subcorpus Keywords:** Click `new subcorpus` → `Genre > elanguage` + `Subgenre > E-mail` (56,000 words) → click Keyword icon → choose whole `elanguage` as reference → top email keywords appear (`hi`, `wishes`, `email`, `regards`, `dear`, `shall`, `Wednesday`).

### Worksheet 3 Practice (`#LancsBox X` Words Tool, BNC2014 v2.0)

- **Task 1 (Frequency, `word lowercase`):** Find (1) total types, (2) #1 word, (3) stats shown, and counts of types with freq $\ge 1000$, $\ge 100$, $\ge 10$, and $= 1$ (*hapax legomena*).
- **Task 2 (Dispersion):** Sort by `Range %` for the top 5 words, then record `Range %` and `DP` for `think`, `research`, `february`, `cake`, and `hitherto`.
- **Task 3 (Units):** Find the top 5 for `class`, `pos`, and `sem`, then switch to `lemma` and filter `_N`, `_V`, and `_J` for the top 5 nouns, verbs, and adjectives.
- **Task 4 (SMS Keywords):** Create subcorpus `elanguage > SMS messages`, compare against whole `BNC2014 elanguage`, record the top 10 keywords, and compare the #1 keyword's relative frequency across both.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Worksheet 3 Answer Key (BNC2014 v2.0)&lt;/strong&gt;&lt;/summary&gt;

- **Task 1:** Total types = **858,450** | #1 word = **`the`** | Stats = Absolute Freq, Relative Freq, Dispersion (`Range`, `CV`, `Juilland's D`, `DP`) | $\ge 1000$: **7,333** | $\ge 100$: **32,672** | $\ge 10$: **120,571** | $= 1$: **488,054** (~56.9%).
- **Task 2:** Top 5 by `Range %`: `the` (99.15%), `to` (97.05%), `a` (96.78%), `and` (96.57%), `of` (95.85%).
  - Content words (`Range %` / `DP`): `think` (**22.65% / 0.52**), `research` (8.86% / 0.77), `february` (5.11% / 0.88), `cake` (1.74% / 0.88), `hitherto` (**0.31% / 0.98**).
- **Task 3:**
  - `class`: `SUBST`, `VERB`, `PREP`, `ADJ`, `PRON` | `pos`: `NN1`, `JJ`, `II`, `AT`, `NN2` | `sem`: `Z5`, `Z8`, `A3`, `Z99`, `Z1`.
  - Lemmas — Nouns (`_N`): `year`, `time`, `people`, `thing`, `way` (time, people, general entities); Verbs (`_V`): `be`, `have`, `do`, `say`, `will`; Adjectives (`_J`): `good`, `new`, `other`, `great`, `high`.
- **Task 4:** SMS size = **228k** tokens | Top 10: `u`, `lol`, `haha`, `yeah`, `yep`, `ok`, `yeh`, `tho`, `av`, `oh` | #1 keyword = **`u`** (*you*) at **4,727.86** vs. **302.56** in whole `elanguage` (>15.6× higher).

&lt;/details&gt;

## 5. Core Reading Deep Dive: *The 9/11 Effect* (1998–2009)

In Chapter 4 of *Discourse Analysis and Media Attitudes* (Baker, Gabrielatos, & McEnery, 2013), the authors analyze a **143-million-word** UK press corpus on Islam and Muslims across **1998–2009**:

- **The "Ratcheting Up" Effect:** Accounting for Nexis archiving gaps in 1998–2000 by tracking average articles per available paper per month, coverage spiked dramatically at **9/11** (~325 articles/month/paper) and spiked again for **Iraq (2003)**, **Madrid (2004)**, **7/7 London (2005)**, **veiling & Danish cartoons (2006 — annual peak ~24,500 articles)**, and **Somalia (2007)**. After each shock, volume never dropped back to pre-9/11 baselines.
- **`CONFLICT` Across the Whole Press:** Because broadsheet articles are ~80% longer, the authors tracked both `% of words` and `tokens per article`. Both surged by **~50% after 2001** and stayed at least **20% above 2000 levels** through 2009 across tabloids and broadsheets alike.
- **Shifting Diachronic Keywords:**
  - *Nationalities:* `Yugoslav` (1998–2002) → `Arab/Saudi/foreign` (2000–2005) → `British` (post-7/7 domestic focus).
  - *Extremism labels:* `hardliners` (1998) → `fanatic*` (2001) → `militant*` (2002–2006) → `radical*` (2004–2008) → `extremist*` (2005–2009).
  - *Caution against surface counts:* Of 69 `intolerant` + `Islam` hits, **62** portray *Islam itself* as intolerant; in 100 random hits of `Islamophobia`, **33** use it sarcastically or deny it exists. Sexuality/gender vanished during 2001–2005 (crowded out by terrorism) and flipped when returning in 2009 (**35/106** hits portraying Muslims as homophobic vs. **3/106** in 2000).
- **Personalization (`Muslim` vs. `Islamic`):** By 2006, `Muslim(s)` outnumbered `Islam(ic)` by nearly **2:1**. `Muslim` (126,913 hits) collocates with `community` (8,265), `world` (5,081), `women`, `leaders`, while `Islamic` carries a consistently more militant prosody (`Jihad`, `militants`, `extremists`, `terrorists`, `Islamic regime`).

## 6. Perspectives from the Field (Expert Interviews)

- **Prof. Paul Baker (Corpus-Assisted CDA):** Moved from qualitative PhD work on *Polari* to large press and **Hansard** archives. Compares tools (*WordSmith*, *AntConc*, *COHA*, and *Sketch Engine*'s Word Sketches for agent vs. patient roles). Warns against missing negation in narrow windows or falling into a "difference mindset" with keywords. Corpus methods *reduce* bias—they don't eliminate it—and explaining *why* patterns occur requires external context (like Press Complaints Commission records and attitude surveys) plus clear visuals for policymakers (e.g., presenting with ENGAGE at the UK Parliament).
- **Prof. Steve Young (Corporate Finance):** Traditional accounting studied only the 20–30 pages of numbers at the back of annual reports, ignoring front-end narratives and executive pay disclosures. Partnering with Paul Rayson (Lancaster) and Martin Walker (Manchester), Young built automated PDF Table-of-Contents parsers to "X-ray" thousands of UK annual reports and test whether narrative spin matches financial reality.
- **Dr. Basil Germond (International Relations):** Analyzed EU and national (UK, France, Germany) maritime security and counter-piracy texts. Contrary to IR textbook orthodoxy treating the *"comprehensive approach to security"* as the EU's trademark, corpus data revealed it was **largely absent** in maritime piracy texts—forcing a rethink of academic assumptions while engaging naval practitioners.

## 7. Check Your Understanding

### Self-Assessment Quiz

1. What is meant by **triangulation**?
2. What does the **asterisk (`*`)** stand for in corpus search queries?
3. What were the **two large corpora** built for the UK press case study?
4. Why was the **tabloid corpus smaller** in word count than the broadsheet corpus?
5. What does the term **`topoi`** refer to in the lecture?
6. What does the acronym **RASIM** stand for?
7. Which **Number keyword** occurred as key in the **broadsheets**?
8. What is the main finding about differences between broadsheets and tabloids?
9. Which method was **NOT** used in the Week 3 lecture: *Keywords*, *Collocation*, *Concordancing*, or *Colligation*?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. Using multiple methods (e.g., quantitative corpus statistics + qualitative CDA) to examine a problem from different angles.
2. **Zero or more characters** (wildcard).
3. **Broadsheets** (100,242 articles; 87,001,072 words) and **Tabloids** (50,476 articles; 29,883,001 words).
4. **Broadsheet articles are longer** on average than tabloid articles.
5. **Key recurrent themes** in the data (or argument warrants in narrow CDA).
6. **Refugee(s), Asylum Seeker(s), Immigrant(s), and Migrant(s)**.
7. **`dozens`** (vs. tabloid `flood`, `swamped`, `thousands`, `influx`).
8. Differences are mostly a **matter of degree**, not an absolute binary split.
9. **Colligation**.

&lt;/details&gt;

### Reflection Prompt

Revisit the news article you read in the **Quick Warm-Up**: Which 1996–2005 RASIM patterns (water metaphors, `illegal` clusters, `pose as` framing, emotional vs. geopolitical plight) still appear today, and what *new* framing strategies do you notice?

## 8. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **ARF** | *Average Reduced Frequency* — frequency adjusted downward when hits clump together in a few spots. |
| **DP** | *Deviation of Proportions* — dispersion index from $0$ (perfectly even) to $1$ (heavily clumped). |
| **Hapax Legomena** | Words that occur **exactly once** in a corpus (~56.9% of types in BNC2014). |
| **Lexeme** | A lemma paired with a specific meaning/semantic tag (headword + POS + semantic category). |
| **Topos (pl. *topoi*)** | A recurring thematic frame or argument warrant in discourse (e.g., Number, Cost, Threat, Plight). |
| **Triangulation** | Combining multiple methods (such as statistics + close reading) to cross-check findings. |

## 9. Further Reading & Useful Links

- **Tools & Tagsets:** [#LancsBox X](https://www.google.com/search?q=https%3A%2F%2Flancsbox.lancs.ac.uk%2F) | [CLAWS7 POS Tagset](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fclaws7tags.html) | [USAS Semantic Tagset](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fusas%2FUSASSemanticTagset.pdf) | [ESRC CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F)
- **Key Readings:**
  - Baker, P. (2006). *Using Corpora in Discourse Analysis*. Continuum.
  - Baker, P., Gabrielatos, C., KhosraviNik, M., Krzyżanowski, M., McEnery, T., & Wodak, R. (2008). A useful methodological synergy? *Discourse & Society*, 19(3), 273–306.
  - Baker, P., Gabrielatos, C., & McEnery, T. (2013). *Discourse Analysis and Media Attitudes* ([Ch. 4 excerpt](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fchpt4-discourse-analysis)). Cambridge University Press.
  - Gabrielatos, C. (2007). Selecting query terms to build a specialised corpus. *ICAME Journal*, 31, 5–43.
  - Germond-Duret, C., Sanderson, C., & Germond, B. (2024). [Representation of the sea by HMG](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2Fwp-content%2Fuploads%2F2024%2F09%2FCASS-BRIEFING-16-Representation-of-the-sea-by-HMG-.pdf). CASS Briefing 16.
  - Louw, B. (1993). Irony in the text or insincerity in the writer? In *Text and Technology*, 157–176.
  - Stubbs, M. (2001). *Words and Phrases*. Blackwell.
- **Multilingual & Profiles:** [Spanish Reading (Jiménez Yáñez, 2014)](https://www.google.com/search?q=http%3A%2F%2Fwww.dissoc.org%2Fediciones%2Fv08n04%2FDS8%25284%2529Jimenez.html) | [Portuguese Reading (Neto \& dos Santos, 2016)](https://www.google.com/search?q=http%3A%2F%2Fojs.letras.up.pt%2Findex.php%2FAPL%2Farticle%2Fview%2F1579) | [Paul Baker](https://www.google.com/search?q=http%3A%2F%2Fwww.ling.lancs.ac.uk%2Fprofiles%2Fpaul-baker) | [Steve Young](https://www.google.com/search?q=http%3A%2F%2Fwww.lancaster.ac.uk%2Flums%2Fpeople%2Fsteven-young) | [Basil Germond](https://www.google.com/search?q=http%3A%2F%2Fwww.lancaster.ac.uk%2Fppr%2Fabout-us%2Fpeople%2Fbasil-germond)
