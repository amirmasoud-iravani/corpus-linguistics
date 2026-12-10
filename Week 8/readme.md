# Week 8: Spoken Corpora, Bad Language Words, BNC64, CQPweb Keywords & Course Wrap-Up

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=http%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Prof. Tony McEnery, Prof. Vaclav Brezina & Dr. Andrew Hardie
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Welcome to **Week 8**—the final week of the course! This module examines authentic **spoken conversational English** through a famous sociolinguistic case study of **Bad Language Words (BLWs)** in the 10M-word Spoken BNC. You will also learn a crucial statistical lesson using **[BNC64](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F)** (comparing group averages vs. individual speakers), finish your **CQPweb** toolkit with **frequency lists, keywords, and keytags**, and hear closing reflections on language change, register variation, and corpus epistemology from Geoffrey Leech, Douglas Biber, and Vaclav Brezina.

> **Content & Conduct Note:** This module analyzes authentic taboo vocabulary strictly from an objective, descriptive sociolinguistic perspective (McEnery, 2005). All examples are strictly analytical and illustrative; refer to functional categories wherever possible.

## What You'll Learn

By the end of Week 8, you will be able to:

- Use a structured pragmatic annotation scheme (the **Lancaster Corpus of Abuse**, 11 fields & 16 categories) to separate real abuse from emphatic, idiomatic, literal, quoted, or reclaimed uses of **Bad Language Words (BLWs)**.
- Interpret sociolinguistic patterns across **gender, targeting, offense strength, age, and social class**, while spotting **combinatorial data sparsity** and **age-grading vs. cohort effects**.
- Explain why **speaker-level tests** (Mann–Whitney U in **BNC64**) can overturn **pooled corpus-level tests** (Log-Likelihood).
- Generate and compare **frequency lists, keywords, keytags (POS/semantic), lockwords, and exclusive vocabulary** in **CQPweb**.
- Connect Week 8 concepts directly to modern NLP (toxicity detection, speaker-disjoint evaluation, intersectional sparsity, and domain shift).

## Quick Warm-Up: Participant Observation

Before reading the BNC findings, act as a **participant observer**: note **5–6 real-world instances** of bad language you hear or read (in any language), logging the utterance, context, speaker, and hearer/target. You will test your notes against the 16-category framework at the end of the week.

## 1. Case Study: Bad Language Words (BLWs) in Spoken British English

Prof. Tony McEnery uses **Bad Language Words (BLWs)** rather than "swear words" because taboo words often appear in literal, idiomatic, or quoted speech that isn't swearing. The **Lancaster Corpus of Abuse (LCA)** contains **8,284** manually coded instances from the **10M-word Spoken BNC** (early 1990s), annotated across **11 fields** (*speaker gender, class, age; 16-way category; hearer gender; target person, animacy, gender, number; metalinguistic use; quotation*).

### The 16 Pragmatic Categories of BLWs

| Code | Category | Example | Code | Category | Example |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **`A`** | Predicative neg. adj | *"the film is shit"* | **`L`** | Literal taboo referent | *"We fucked"* |
| **`B`** | Adverbial booster | *"Fucking marvellous"* | **`M`** | Literal-based imagery | *"kick shit out of"* |
| **`C`** | Cursing expletive | *"Fuck you!"* | **`N`** | Premodifying neg. adj | *"the fucking idiot"* |
| **`D`** | Destinational | *"Fuck off!"* | **`O`** | Undefined pronominal | *"got shit to do"* |
| **`E`** | Emphatic adv/adj | *"He fucking did it"* | **`P`** | Personal insult | *"You fuck!"* |
| **`F`** | Figurative extension | *"to fuck about"* | **`R`** | Reclaimed (in-group) | Reclaimed non-hostile use |
| **`G`** | General expletive | *"(Oh) Fuck!"* | **`T`** | Religious oath | *"by God"* |
| **`I`** | Idiomatic set phrase | *"fuck all"* | **`X`** | Unclassifiable | Truncated / unclear |

### Key Findings Across Social Factors

1. **Gender & Offense Strength (BBFC 1–5 Scale):**
   - **Myth busted:** There is **no statistically significant difference in overall BLW frequency** between men and women!
   - **Qualitative split:** Using the British Board of Film Classification's 5-tier scale (`1 Very Mild` → `5 Very Strong`), women overuse **Very Mild/Mild** terms (`god` 459.38 vs. 172.33 pmw; `bloody` 526.71 vs. 277.80; `hell`, `shit`, `bugger`, `bitch`, `pissed`, `pig`) and categories `G`, `N`, `L`. Men overuse **Strong/Very Strong** terms (`fucking` 284.10 vs. 99.77; `fuck` 68.28 vs. 32.75; `cunt` 11.18 vs. 5.51; `fucker`) and categories `E`, `B`.
2. **Interaction & Intragender Norms:**
   - Both genders swear overwhelmingly at their **own sex**—especially men (**702** male-directed vs. **156** female-directed, LL = 375.82; women: **497** female-directed vs. **392** male-directed, LL = 12.43).
   - Certain insults are gender-exclusive (female-only targets: `slag, bird, tart, tits, whore`; male-only targets: `gay, christ, wanker, prick, pillock`).
3. **Strength by Category:** Strongest average BBFC scores appear in **`D` Destinational (3.37)**, **`C` Cursing (3.10)**, **`R` Reclaimed (3.00)**, and **`P` Personal insult (2.48)**; mildest in **`T` Religious oath (1.01)** and **`G` General expletive (1.29)**.
4. **Age (`U15` to `60+`):** Both frequency and strength peak in **`U25` (~3,300 pmw, avg. 2.31)** and **`U15` (~2,425 pmw, 2.24)**, falling sharply to **`60+` (~465 pmw, 1.17)**, where personal insults (`P`) drop out of the top 4. *(Caveat: A single 1990s snapshot cannot separate **age-grading** from **generational cohort effects**; mild euphemisms like `blimey`/`sugar` were too rare to explain the drop.)*
5. **Social Class (`AB` → `DE`):** Overall frequency rises monotonically from **`AB` (~1,300 pmw)** → **`C1` (~2,600)** → **`C2` (~3,320)** → **`DE` (~5,030)**. Yet average strength shows a subtle inversion (**`AB` 1.81 > `C1` 1.76**) because `AB` uses slightly more personal insults (`P`) than `C1`.
6. **Combinatorial Data Sparsity & 2-Way Interactions:**
   - Crossing all 3 variables (`6 Ages × 2 Genders × 4 Classes = 48 cells`) creates tiny, unreliable cells (e.g., Female `DE` aged 0–14 = only **812 words**!).
   - Looking at 2-way interactions for `bloody`, `fucking`, and `shit` confirms that patterns are **socially constructed**, not biological: female swearing spikes mainly in `DE` (`1,071.78 pmw`), while male `fucking` is high across both `C2` (`824.39`) and `DE` (`1,080.01`) and peaks sharply in `U25` (`903.46`) and `U35` (`875.43`).

## 2. Hands-On Lab 1: Individual Variation in `BNC64`

**[BNC64 Search and Compare](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F)** is a **1.5M-word** balanced subcorpus of **64 informal conversational BNC speakers** (32 male, 32 female). Query syntax supports `;` (multiple terms like `old; new`), `?` (1 char), `*` (`fuck*`), `@` (1 word), and regex.

### The Crucial Statistical Lesson (`fuck*`)

| Test | Unit of Analysis | Result for `fuck*` (Male vs. Female) | Takeaway |
| :--- | :--- | :--- | :--- |
| **Log-Likelihood (LL)** | Pooled token counts | **Statistically significant** (Male > Female) | Skewed by a few prolific male swearers |
| **Mann–Whitney U Test** | 64 individual speakers | **NOT statistically significant** for gender | Most speakers in *both* groups swear rarely; **age** is significant for both genders |

BNC64 also reports **95% CIs** and **robust Cohen's $d$**. *Try it yourself:* Test `bloody`, `shit`, `god`, `hell`, and `cunt*` in BNC64 and compare speaker-level bars against whole-BNC averages.

## 3. Hands-On Lab 2: `CQPweb` Frequency Lists, Keywords & Keytags

*Demo corpus: Brown Family Extended (~6.9M tokens; punctuation counts as tokens).*

- **Frequency Lists:** Switch views across **Word forms**, **POS tags** (`NN1` #1), **USAS Semantic tags** (`M1` movement), and **Lemmas** (`PUNC` #1; `she` merges *she/her*). Filter by frequency range (`10–10,000`), sort by freq/reverse/alphabetical, filter by patterns (*starts/ends with*, *contains*), and click **`Download whole list`** (down to *hapax legomena*).
- **Keywords & Keytags:** Compare two subcorpora (e.g., Fiction vs. General Prose) or compare against a public reference list (e.g., written Brown vs. half-spoken BNC Sampler, where spoken `eh, yeah, oh, mmm` appear as negative keywords). Default: min freq `5`, **Log-Likelihood** ($p < 0.01\%$, LL $\approx 16+$). Running keyness on **POS tags** or **Semantic tags** exposes register profiles (Fiction = past-tense verbs & pronouns; Non-fiction = nouns, adjectives, `of`).
- **Exclusive Vocabulary & Lockwords:** Filter for freq $\ge 1$ in List 1 and **`0`** in List 2 to find register-exclusive words, or use **lockwords** to find words that stay constant across both corpora.

## 4. Bridging Week 8 to NLP & Data Science

| Week 8 Corpus Concept | Direct NLP Counterpart | Practical Takeaway |
| :--- | :--- | :--- |
| **LCA 16-Category Pragmatic Schema** | Toxicity & hate-speech detection | Keyword blocklists fail on boosters (*"fucking marvellous"*), quotes, and reclaimed speech—models need pragmatic context. |
| **BNC64 Mann–Whitney U vs. Pooled LL** | Speaker-disjoint splits & mixed-effects models | Never treat tokens from one prolific user as independent; always use **speaker/author-disjoint** train/test splits. |
| **48-Cell Sparsity (`6 × 2 × 4`)** | Intersectional fairness evaluation | Marginal 50/50 balance does *not* guarantee adequate joint-subgroup coverage—always audit intersections. |
| **Metadata Bug (`AB` class) & *Hansard Hazard*** | Data provenance & ASR transcripts | Corrupted metadata can invert findings; edited parliamentary transcripts erase spoken disfluencies and cannot replace real speech. |
| **Leech's Shifts & Biber's Oral/Literate MDA** | Temporal drift & register classification | Web corpora are full of **hybrid registers**; clausal vs. phrasal features remain strong signals for style and AI-text detection. |

## 5. Perspectives from the Field (Closing Interviews)

- **Prof. Geoffrey Leech (Grammatical Change):** Using the **Brown Family** (1901–2006) like "stop-motion photography" reveals five interacting grammatical trends: (1) **Colloquialisation** (more contractions, fewer passives), (2) **Prescriptivism** (anti-passive style guides & Word grammar checkers, US leading UK by ~50 years), (3) **Americanisation**, (4) **Densification** (stacked noun compounds like *"Cumbria tree killer fungus alert"*), and (5) **Grammaticalisation** (core modals *must, shall* declining as semi-modals *have to, need to, gonna* rise).
- **Prof. Douglas Biber (Register & Multi-Dimensional Analysis):** Showed that web texts are often **hybrid registers** (blending informing + persuading) and that **Dimension 1** universally contrasts **Oral/Clausal** speech (verbs, pronouns, clauses—shaped by real-time thinking) with **Literate/Phrasal** writing (dense nouns and modifiers—shaped by editing). His 3 priorities: (1) put research questions before tools, (2) keep individual *texts* and registers central, and (3) model both token rates and type distributions.
- **Prof. Vaclav Brezina (`BNC64` & Epistemology):** Explains how a few prolific swearers act as cultural **archetypes** skewing group averages; recalls how repairing corrupted early BNC metadata reversed a spurious `AB`-class swearing result; and reminds us that corpus tools are complementary **"telescopes"**—no single tool answers every question.

## 6. Course Wrap-Up & Capstone Activities

- **Discussion Reflection:** Test your Warm-Up participant-observation notes against the 16 LCA categories—what new slang or contexts have emerged since the 1990s?
- **Capstone Mini-Project (Analyze Your Own Learning Journal!):** Save your 8-week course notes as `.txt` files, load them into **`#LancsBox X`**, and run wordlists, keywords, and collocations to see how your own corpus-linguistics vocabulary evolved!
- **Next Steps Recommended by Prof. Tony McEnery:**
  1. *Textbook:* Biber, Conrad, & Reppen (1998), *Corpus Linguistics: Investigating Language Structure and Use* (CUP).
  2. *Open-Access Journal:* [ICAME Journal](https://www.google.com/search?q=https%3A%2F%2Ficame.info%2Ficame-journal%2F).
  3. *Programming & Stats:* [Stefan Gries's resources](https://www.google.com/search?q=http%3A%2F%2Fwww.stgries.info%2Fresearch%2Foverview-research.html) for corpus analysis in R and Python.

## 7. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Age-Grading vs. Cohort Effect** | Changing language as you grow older (age-grading) vs. keeping your generation's habits (cohort effect). |
| **BLW** | *Bad Language Word* — neutral umbrella term covering taboo words across literal, emphatic, and abusive uses. |
| **Colloquialisation / Densification** | Spoken forms entering writing (contractions) / packing info tightly via noun-noun compounds. |
| **Hybrid Register** | A text (common on the web) blending multiple communicative goals like informing and persuading (Biber). |
| **Keytags** | Statistically over- or under-represented POS or semantic tags comparing two corpora. |
| **Mann–Whitney U Test** | Non-parametric test comparing distributions across individual speakers rather than pooled word counts. |

## 8. Further Reading & Useful Links

- **Tools & Talks:** [BNC64](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F) | [CQPweb](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F) | [ICAME Journal](https://www.google.com/search?q=https%3A%2F%2Ficame.info%2Ficame-journal%2F) | [Douglas Biber Extra Talk](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fbiber-wk8%2Findex.htm) | [Jonathan Culpeper — Language Change (YouTube)](https://www.google.com/search?q=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D9ZoKZ0x-CWY)
- **Core Readings:** Mollin (2007), [The Hansard hazard](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fcorpora-mollin.pdf), *Corpora*; McEnery (2005), [Swearing in English (Ch. 2)](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fswearing.pdf), Routledge; Aston & Burnard (1998), *The BNC Handbook*; Biber (1988), *Variation Across Speech and Writing*; Brezina (2018), *Statistics in Corpus Linguistics*; Leech et al. (2009), *Change in Contemporary English*.
- **Multilingual Readings:** [Spanish (Ballesteros Panizo, RILCE)](https://www.google.com/search?q=http%3A%2F%2Fwww.unav.edu%2Fpublicaciones%2Frevistas%2Findex.php%2Frilce%2Farticle%2Fview%2F303) | [Portuguese (Moniz, Mata, \& Trancoso, 2011)](https://www.google.com/search?q=http%3A%2F%2Fwww.clul.ulisboa.pt%2Ffiles%2Fana_mata%2FAPL_2011_Moniz_Mata_Trancoso_Vfinalrevista.pdf)
