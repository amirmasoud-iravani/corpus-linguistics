# Week 5: Sociolinguistics, Language Variation & Online Corpus Tools

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=http%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Prof. Vaclav Brezina & Dr. Andrew Hardie
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Week 5 shifts from building corpora to **sociolinguistics**—exploring how real spoken language varies systematically across gender, age, social class, region, and time. Practically, we also move from desktop tools (`#LancsBox X`) to two fast **web-based corpus platforms**: **[BNClab](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnclab)** (for exploring Spoken BNC1994 vs. Spoken BNC2014) and **[CQPweb](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F)** (for server-side queries over large indexed corpora).

## What You'll Learn

By the end of Week 5, you will be able to:

- Tell the difference between **Labovian variationist variables** and **Biber's functional ("ambient") variables**.
- Spot **confounders (Simpson's paradox)** in corpus data so you don't misread raw demographic charts.
- Analyze British spoken variation across 1994 and 2014 in **[BNClab](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnclab)**.
- Explain **standard vs. non-standard varieties**, **prestige and stigma**, **descriptivism vs. prescriptivism**, and **linguicism**.
- Run standard queries, randomize concordances, and apply **Boolean metadata restrictions** in **[CQPweb](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F)**.

## Quick Warm-Up

Next time you hear someone speak, notice what cues stand out—accent, vocabulary, grammar, or filler words? How easy is it to identify a regional or social variety, and what assumptions do listeners often attach to it?

## 1. Corpus Linguistics Meets Sociolinguistics

Dictionaries show a static snapshot of language, but real speech varies constantly across speakers and settings—and that variation is **systematic, not random**. Comparing **Spoken BNC1994** and **Spoken BNC2014** (recorded 20 years apart) lets us study both social variation and real-time change.

### Two Ways to Study Language Variation

| Feature | Labovian (Variationist) Approach | Biber's Functional ("Ambient") Approach |
| :--- | :--- | :--- |
| **Core Idea** | **Different ways of saying the same thing** (competing variants). | Choices from a wide inventory of features shaped by register/context. |
| **Competition** | Direct alternation in the same grammatical slot. | No direct meaning-preserving competitor. |
| **Example** | Negative concord: *"go out **any** more"* vs. *"go out **no** more"*. | Spoken hedges: *"well, you know, you see, I don't know, I suppose"*. |

### Case Study 1: Gender and Personal Pronouns (Ambient Variation)

Comparing hundreds of speakers across Spoken BNC1994 and Spoken BNC2014 (with 95% confidence intervals) reveals two patterns:
1. **Consistent Gender Gap:** Female speakers use personal pronouns **significantly more often** than male speakers in *both* 1994 and 2014.
2. **Overall 20-Year Drop:** Personal pronoun use dropped for *both* genders from 1994 to 2014—so female speakers in 2014 match the raw rate of male speakers in 1994! Always check historical baselines before interpreting a single number.

### Case Study 2: Possessives (`'s` vs. `of`) & The Confounder Trap (Labovian Variation)

Researchers extracted **>5,000** interchangeable possessives from Spoken BNC1994 and BNC2014 (**2,792 `'s`-genitives** like *the farmer's field* and **2,219 `of`-genitives** like *the field of the farmer*).

- **The Trap (Simpson's Paradox):** Plotting raw `'s`-genitive percentages by age makes it look like `'s` declined across all age groups from 1994 to 2014. Why? **59%** of the 1994 sample had a **human animate possessor** (which strongly triggers `'s`), compared to only **41%** in 2014!
- **What Multivariate Modeling Actually Found:**
  - **Animacy (Strongest internal factor):** Human/animate possessors strongly favor **`'s`** (*Peter's friend*); inanimate pairs favor **`of`** (*the roof of a house*).
  - **Phonology (Final sibilants):** Words ending in `/s, z, ʃ, dʒ/` disfavor `'s` (*the death of Socrates* is easier to say than *Socrates' death*).
  - **Gender:** Significant in **1994** (women favored `'s`), but **disappears in 2014**.
  - **Age & Other Social Factors:** **No significant effect** once internal constraints are controlled.
  - **Real 1994 → 2014 Shift:** The boundary blurred slightly as `'s` expanded into inanimate territory.

> **Why This Matters (Practical & NLP Takeaway):** Never trust raw demographic subgroup charts without checking **internal linguistic confounders**. In NLP, apparent gender or age error gaps in ASR or LLMs are often driven by utterance length, topic, or syntax unless you control for those factors in a multivariate model.

## 2. Hands-On Lab 1: Exploring Spoken English in `BNClab`

**[BNClab](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnclab)** lets you compare Spoken BNC1994 and Spoken BNC2014 visually in your browser (register for full Spoken BNC2014 access at [corpora.lancs.ac.uk/bnc2014/signup.php](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc2014%2Fsignup.php)).

- **Live Search Bar** *(updates as you type)*: Supports single words (`ain't`), phrases, POS patterns (`noun + verb`), semantic categories (colour words), and combined queries (`{colour} is`).
- **Eight Tabs:** `Resources` (PDF worksheets), `Concordance` (color-coded turns + filters), `Gender` (1994 blue vs. 2014 orange bars), `Age` (speaker scatter plot + trend line), `Social Class` (e.g., working-class speakers use `ain't` much more in both years), `Region` (UK maps—e.g., `ain't` concentrated in the South in 1994), `Speakers` (exportable table of 500+ speakers), and `Summary` (automatic **multi-way ANOVA** testing main effects and interactions).

### Practical Activity: *What Does a Dialect Look Like?*

Key concepts: **(Non-)standard varieties** (codified vs. uncodified—both are rule-governed!), **prestige and stigma** (social value, not linguistic superiority), **descriptivism vs. prescriptivism**, and **linguicism** (Trudgill, 2016: discrimination based on dialect/accent).

Try these four tasks in **BNClab** before opening the answer key:
1. Search **`mate`**: check frequency, speaker age, and UK region, then compare with **`bro`** and **`dude`**.
2. Search **`aye`** and list co-occurring regional/non-standard dialect features in the concordances.
3. Explain the difference between standard and non-standard English—and whether "standard" is the same across the whole UK.
4. Reflect on why some UK accents carry prestige while others face stigma.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Dialect Worksheet Answer Key&lt;/strong&gt;&lt;/summary&gt;

1. **`mate`:** **1,079 hits**, informal vocative among friends/younger speakers, peaking in the **Midlands** (whereas **`bro`** and **`dude`** cluster in the **South**).
2. **11 Co-occurring Dialect Features with `aye`:** `mam` (*mum*), `good'un`, `int it` (*isn't it*), `owt` (*something*), `nowt` (*nothing*), `me and Jimmy was`, `we says`, `I says`, `him dad`, `Och` (*well*), and clause-final `like`.
3. **Standard vs. Non-standard:** Standards are socially codified in dictionaries/grammars, not intrinsically "better." Regional standards also exist—in **Standard Scottish English**, `och` and `bairn` are accepted and non-stigmatized.
4. **Prestige & Stigma:** Standardisation follows political power (elevating **Received Pronunciation [RP]** in the UK). In **Howard Giles's (1970s) matched-guise experiment**, listeners rated the exact same lecture as more intelligent in an RP accent than a Birmingham accent; **BBC Voices (Coupland & Bishop, 2007)** confirmed enduring prestige hierarchies, though RP ranked *behind* Scottish and Irish English on social attractiveness.

&lt;/details&gt;

> **Why This Matters (Practical & NLP Takeaway):** Non-standard grammar (`we says`, `int it`) and regional words (`owt`, `nowt`) degrade ASR and parsers trained only on Standard English—and toxicity classifiers can accidentally encode **algorithmic linguicism** against dialect speakers.

## 3. Hands-On Lab 2: Searching Corpora in `CQPweb`

**[CQPweb](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F)** ([create an account](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2Fusr%2Findex.php%3FthisQ%3Dcreate%26uT%3Dy)) is a web interface over **Corpus Workbench (CWB)**—all indexing and searching runs on the server, so you only need a browser.

### Core Workflows (Dr. Andrew Hardie)

1. **Standard Queries:** Choose **Simple query (ignore case)** *(default)*, **Simple query (case-sensitive)** (e.g., `HOWEVER` in BE06 returns just 1 hit vs. 617 case-insensitive), or **CQP syntax**. Use **`Count hits`** for fast frequency checks without loading concordances, and the quick restriction dropdown for broad genres (*Press, General Non-Fiction, Learned, Fiction*).
2. **Concordance Screen:** Displays raw hits, text dispersion (e.g., `{break}` in AmE06 = 232 hits across 162/500 texts), and **normalized frequency per million words (pmw)**. Toggle **KWIC** vs. **Line view**, hover Text IDs for metadata, hover nodes for POS tags, and click nodes for extended context.
   - **Always Randomize Before Sampling:** Click **`Show in random order`** before manually coding a subset of lines—otherwise default corpus order gives you only Section A (*Press/News*)!
3. **Restricted Queries (Boolean Metadata Filters):** On the **Brown Family** corpus (5 metadata columns: Genre, Corpus, Text category, Time period, Regional variety):
   - **Within one column = OR** (leave blank for *any*).
   - **Across different columns = AND** (e.g., `Fiction` + `British English` narrows 756 fiction texts to 504).
   - CQPweb automatically recalculates **pmw** using the exact word count of your restricted subcorpus!

### Practical Activity: Colour Terms & Gender in Spoken BNC2014

Test whether men really use fewer colour terms than women: in **CQPweb (Spoken BNC2014)**, run **Restricted Queries** for `Gender: Male` and `Gender: Female` on basic colours (`red`) and nuanced colours (*crimson, burgundy, turquoise, mauve, teal*). Compare **pmw** (not raw counts!), check lexical range, and inspect concordances to separate literal colours from idioms (*red tape*, *green light*).

## 4. Perspectives from the Field (Expert Interviews)

- **Prof. Miriam Meyerhoff (Variationist Sociolinguistics):** Connects variationism to historical linguistics (*actuation* and *diffusion* of change) and anthropology (speaker agency). Shares fieldwork from **ICE-NZ** dinner parties, 20+ years studying **Bislama** in Vanuatu, and Polish teens acquiring local UK variation. Highlights the trade-off between rich ethnographic metadata and large shared corpora like BNC2014.
- **Prof. Jonathan Culpeper (Historical Pragmatics & Impoliteness):** Reconstructs 1600–1750 speech using "speech-like" genres (court trials, plays, dialogue handbooks, with Merja Kytö). Found Early Modern English used `um` (never `er/erm` because accents were **rhotic**) and anger interjection `fie`. In the 2B-word **Oxford English Corpus**, `shut up` is often friendly banter, and lay metalanguage `rude` (~10,000 hits) dwarfs academic `impoliteness` (~30 hits). Partnered with criminologist Paul Iganski to improve UK police hate-speech victim questionnaires.
- **Dr. Claire Hardaker (Forensic Corpus Pragmatics):** Applies corpus baselines to legal texts (stronger for the defense's *reasonable doubt* than prosecution—e.g., the Unabomber manifesto and the overturned UK *"Twitter Joke Trial"*). Led a £200k ESRC study on online abuse targeting Caroline Criado-Perez, advising Parliament and Ofcom, and highlights two online legal hurdles: **attribution** (*whose fingers were on the keyboard?*) and **jurisdiction**.
- **Dr. Mike Scott (Creator of WordSmith Tools):** Taught himself coding on a TI calculator, 80-column punch cards, and a NewBrain microcomputer before building **MicroConcord (1993)** with Tim Johns and **WordSmith Tools (1996)**. Accidentally invented **KeyWords** on a Saturday morning by comparing a horse-racing article against *The Guardian* (spotting racehorse names *Sunshine* and *Star* → proving minimum frequency cutoffs are essential). Champions language neutrality (*"provide and don't preclude"*) and corpora as engines of empirical humility.

## 5. Check Your Understanding

### Self-Check Quiz

1. **What defines Biber's approach to language variation?** (A) Binary alternations only · (B) Choices from a large inventory of lexico-grammatical features · (C) No frequencies · (D) Regional accents only
2. **What did Case Study 1 find about personal pronouns?** (A) Men use more · (B) No gender difference · (C) Women use significantly more in both BNC1994 and BNC2014 · (D) Pronouns surged in 2014
3. **Which variable affected `'s` vs. `of` in BNC1994 but disappeared in BNC2014?** (A) Age · (B) Final sibilant · (C) Gender · (D) Animacy
4. **Which was NOT a finding of Case Study 2?** (A) Animate possessors favor `'s` · (B) Final sibilants disfavor `'s` · (C) Older speakers use `'s` significantly more than younger speakers · (D) The `'s`/`of` boundary blurred slightly in 2014
5. **How does corpus linguistics help variationist sociolinguistics?** (A) Replaces qualitative reading · (B) Provides large, representative datasets and automated pipelines for multivariate modeling · (C) Removes speaker metadata · (D) Uses newspapers only

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Quiz Answers&lt;/strong&gt;&lt;/summary&gt;

1. **B** · 2. **C** · 3. **C** (Gender) · 4. **C** (Age had no significant effect once animacy was controlled) · 5. **B**

&lt;/details&gt;

### Discussion Prompt

Compare *"this **isn't** so bad"* and *"this **ain't** so bad"*. What social attitudes (prestige, stigma, solidarity, or linguicism) attach to each, and how does BNClab evidence support your view?

## 6. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Ambient Variable** | A register/stylistic feature (like hedges or pronouns) without a single direct competitor (Biber). |
| **Confounder / Simpson's Paradox** | A hidden variable (like possessor animacy) that distorts or reverses a surface trend until controlled. |
| **Linguicism** | Prejudice or discrimination against people based on their accent or dialect (Trudgill, 2016). |
| **Metalanguage** | "Talk about talk"—everyday words speakers use to evaluate language (e.g., `rude` vs. academic `impoliteness`). |
| **Sociolinguistic Variable** | Two or more competing ways of saying the same thing (e.g., `'s` vs. `of` possessives; Labov). |

## 7. Further Reading & Useful Links

- **Tools:** [BNClab](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnclab) | [CQPweb](https://www.google.com/search?q=https%3A%2F%2Fcqpweb.lancs.ac.uk%2F) | [WordSmith Tools](https://www.google.com/search?q=https%3A%2F%2Fwww.lexically.net%2Fwordsmith%2F) | [BNC2014 Project](https://www.google.com/search?q=http%3A%2F%2Fcass.lancs.ac.uk%2Fbnc2014%2F)
- **Key Readings:** Love et al. (2017), *The Spoken BNC2014*, [IJCL](https://www.google.com/search?q=http%3A%2F%2Fwww.jbe-platform.com%2Fcontent%2Fjournals%2F10.1075%2Fijcl.22.3.02lov); Baker (2005), *Public Discourses of Gay Men* ([Ch. 3](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpublications%2Fchpt3-public-discourses)); [CASS Briefings](https://www.google.com/search?q=http%3A%2F%2Fcass.lancs.ac.uk%2F%3Fpage_id%3D956); Hardie (2012), *CQPweb*, IJCL; Culpeper (2011), *Impoliteness*; Meyerhoff (2018), *Introducing Sociolinguistics*; [Spanish Reading (Baker et al.)](https://www.google.com/search?q=http%3A%2F%2Fwww.dissoc.org%2Fediciones%2Fv05n02%2FDS5%282%29Baker%2520et%2520al.pdf).
- **Optional Applied Videos:** [Claire Hardaker — Trolling (YouTube)](https://www.google.com/search?q=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DQo6MTwuoMHQ) | [Elena Semino — Chronic Pain](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fsemino-wk5%2Findex.htm) | [Veronika Koller — End-of-Life Care](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fkoller-wk5%2Findex.htm) | [Paul Rayson — Financial Text Mining](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Frayson-wk5%2Findex.htm) | [Paul Iganski — Hate Speech](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Figanski-wk5%2Findex.htm) | [Tony McEnery — Paralympics](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fmcenery-wk5%2Findex.htm) | [London 2012 Report](https://www.google.com/search?q=https%3A%2F%2Fwww.gov.uk%2Fgovernment%2Fpublications%2Flondon-2012-media-impact-study)
