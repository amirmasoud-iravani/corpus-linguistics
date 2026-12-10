# Week 4: Building Corpora — Design, Development, Annotation, XML Encoding & Research Evaluation

> **Course:** *Corpus Linguistics and New Technologies: Data, Language, Society* — Lancaster University (ESRC Centre for Corpus Approaches to Social Science, CASS)  
> **Target Audience:** Beginner-to-intermediate Master's students in NLP and Computational Linguistics  
> **Core Tools Covered:** `#LancsBox X` (`My data`, `Text`, `Web`), USAS Semantic Tagger / `PyMUSAS`, CLAWS, Wmatrix, VARD 2, ELAN, XML

Week 4 shifts from analyzing ready-made corpora to **building, encoding, annotating, and critically evaluating** your own corpus data. Using three flagship Lancaster University projects—the **British National Corpus 2014 (BNC2014)**, the **Trinity Lancaster Corpus (TLC)**, and the **Guangwai-Lancaster Chinese Learner Corpus (CLC)**—alongside deep dives into **XML encoding**, **semantic annotation (USAS)**, **historical/noisy-text normalization (VARD 2)**, **multimodal sign-language corpora (BSL)**, and **academic essay evaluation (BE06 vs. AmE06)**, this week lays out the complete engineering and methodological pipeline behind high-quality linguistic datasets.

---

## Learning Objectives

By the end of Week 4, you will be able to:

1. **Design** a representative, balanced, and unbiased corpus sampling frame tailored to a specific research question.
2. **Develop** spoken and written corpora—including consistent, comparable transcription conventions, ethical data collection, and boilerplate cleaning.
3. **Annotate** corpora at multiple linguistic levels: part-of-speech (CLAWS), semantic fields (USAS / `PyMUSAS`), and learner error coding (Guangwai-Lancaster 2D scheme).
4. **Encode** corpus structure, annotations, and metadata cleanly using **Modest XML**, avoiding common parser-breaking pitfalls.
5. **Normalize** spelling variation in historical and noisy social-media texts (VARD 2) and evaluate normalization pipelines with **precision** and **recall**.
6. **Build and inspect** manual and web-crawled mini-corpora in **`#LancsBox X`** using the `My data`, `Web`, and `Text` tools.
7. **Critically evaluate** corpus-based research arguments, spotting concordance-unchecked artifacts, statistical misinterpretations, and sampling limitations.

---

## Warm-Up Activity (4.2): Your Personal Corpus

Before collecting external data, audit the text you already produce:

1. Look through your computer's hard drive for documents you have written (essays, emails, notes, code documentation). What time span and genres do they cover?
2. Select roughly **12 files** from a single genre and import them into `#LancsBox X`.
3. Check the total token count and compare it with your intuition—this provides an immediate baseline for what a small, specialized "DIY corpus" looks like in practice.

---

## 1. Corpora as Samples of Language (4.3 & 4.24)

### 1.1 "A Drop in the Ocean": Why Sampling Beats Exhaustiveness

Every day, humans produce an astronomical volume of language. As Dr. Vaclav Brezina illustrates in *A Drop in the Ocean* (4.24):

- An average person utters roughly **16,000 words per day**.
- Across ~400 million L1 English speakers plus hundreds of millions of L2 speakers, daily spoken English production alone reaches the order of **trillions ($10^{12}$) of words**—comparable to the grains of sand on a beach.

Capturing all of it is neither possible nor necessary. Two analogies capture why statistical sampling works:

- **Wine tasting (4.3):** A single small sip is sufficient to judge the quality of a bottle—provided the wine is well-mixed.
- **Ocean water testing (4.24):** A single test tube of seawater from Morecambe Bay tested with litmus paper reveals a pH of ~8 (slightly basic) and tracks coastal acidification over time without pouring the entire Irish Sea into the lab.

**Empirical proof of concept (4.24):** Using just **five 1-million-word samples** of written British English (5 million words total across 1931–2016), corpus linguists tracked a steady **55% decline** in the modal verb *must* over 85 years—evidence of a broad pragmatic shift toward less direct obligation (*"You must do it"* $\rightarrow$ *"You might like to do it"*).

> **Corpus Size & Granularity:** Corpora range from tens of thousands to billions of words. Size is fundamentally a question of **granularity**—the rarer or more fine-grained the linguistic phenomenon you study, the larger the sample required.

### 1.2 Criteria for a Good Corpus & Corpus Typology

Drawing on Sinclair (1991, 2004), Biber (1993: 247), and Brezina (4.3, 4.24, and optional slides), a well-built corpus must satisfy five core properties:

| Property | Core Question | Operational Meaning |
| :--- | :--- | :--- |
| **Representative** | Does the sample mirror the target population? | Covers the full range of linguistic variation relevant to the research question (*"the color of the sample matches the color of the population"*). |
| **Balanced** | Are genres/registers proportionally weighted? | Text-type proportions reflect design goals and enable comparability with existing reference corpora. |
| **Reliable (Unbiased)** | Is the data clean and systematically collected? | Consistent transcription/encoding, minimal noise, and randomized sampling to avoid cherry-picking. |
| **Contextualised** | Is rich metadata preserved? | Captures speaker demographics, register, date, and provenance (typically in XML headers or linked tables). |
| **Available** | Can others verify and reuse it? | Ethically cleared, documented, and formatted in open standards so the research community can replicate findings. |

#### Main Types of Corpora (4.24)

| Corpus Type | Purpose | Course Example |
| :--- | :--- | :--- |
| **General corpus** | Represents a broad language variety across many genres and registers | **BNC2014** (~100M words, British English) |
| **Specialised corpus** | Focuses on a single genre, domain, or communicative context (typically smaller) | **ADVICe** (~160k words, NZ academic supervision) |
| **L2 / Learner corpus** | Captures second- or additional-language production across proficiency levels | **Trinity Lancaster Corpus (TLC)** (>4M words) |
| **Historical / Diachronic corpus** | Samples language across historical periods to track change over time | **The Times Corpus**, **EEBO** (>1B words) |
| **Parallel / Translation corpus** | Aligns source texts with their translations for contrastive & translation studies | Multilingual legislative/literary parallel corpora |

### 1.3 Three Flagship Case Studies Framing Week 4

| Pipeline Stage | Flagship Corpus | Scale & Scope | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **1. Design** | **British National Corpus 2014 (BNC2014)** | ~100M words (90% written / 10% spoken), 2010–2017 | Stratified random sampling, explicit register balance, bias monitoring |
| **2. Development** | **Trinity Lancaster Corpus (TLC)** | >4M words of spoken L2 English | Consistent, comparable transcription ("Three C's"), XML + POS post-processing |
| **3. Annotation** | **Guangwai-Lancaster CLC** | 1.2M words, 1,492 L2 Chinese speakers (107 countries) | 2D error taxonomy (4 types $\times$ 5 levels) encoded in XML |

> **NLP & Computational Linguistics Bridge:** Modern NLP often treats "web-scale" as a proxy for representativeness (e.g., Common Crawl). Corpus linguistics reminds us that uncurated billion-token dumps are heavily skewed toward SEO spam, boilerplate, and specific demographics. Even for LLM pretraining and evaluation benchmarks, **data mixture design** (stratification by domain/register) and **deduplication/noise filtering** matter far more than raw token volume alone.

---

## 2. Corpus Design: British National Corpus 2014 (4.4)

Designed at Lancaster University to update the original early-1990s **BNC1994**, the **BNC2014** illustrates systematic large-scale corpus design through four defining words:

1. **British:** Spoken data from UK speakers; written data anchored to UK locations and domains (e.g., British universities, `.uk` forums).
2. **National:** A large general corpus spanning a wide spectrum of everyday genres and registers.
3. **Corpus:** Systematically designed and robustly sampled (not an ad hoc web dump).
4. **2014:** The mid-sampling point for material collected across **2010–2017**.

### Sampling Frame, Collection Channels & Outputs

- **Genre Balance:** **90% Writing / 10% Speech** across seven macro-categories: *Academic prose*, *Newspapers*, *Magazines*, *Fiction*, *E-language*, *Speech*, and *Other* (e.g., government documents, TV scripts).
- **Sampling Strategy:** **Stratified random sampling** combined with **bias monitoring**—for instance, randomly ordering regional, mass-market, and serious newspapers to prevent editorial or outlet skew.
- **Four Data Sources:**
  1. Web crawling
  2. Data from publishers
  3. Data from authors
  4. **PPSR** (*Public Participation in Scientific Research*) — volunteers recording everyday conversations and contributing them to researchers.
- **Released Subcorpora from the BNC2014 Data Pool:**
  - *Spoken BNC2014*
  - *Written BNC2014*
  - *BNC2014 Baby+* (a 5-million-word genre-balanced sample ideal for classroom and rapid prototyping use)

### Challenges vs. Opportunities

| Challenges in Large-Scale Corpus Design | Opportunities Created by BNC2014 |
| :--- | :--- |
| Regional and social variation across the UK | Modernized update to the 1990s BNC1994 |
| Register variation and maintaining genre balance | Empirical baseline for current British English |
| Defining and representing "British English" | Rethinking sampling frames for digital/e-language |
| Capturing ongoing linguistic and social change | Greater statistical sophistication in corpus analysis |
| Navigating copyright and licensing restrictions | Free, open-access research resource |

---

## 3. Corpus Development & Spoken Transcription (4.5, 4.21)

Building a spoken corpus is orders of magnitude more labor-intensive than collecting written text, requiring ethical recruitment, audio recording, standardized transcription, anonymization, and structural/linguistic post-processing.

### 3.1 Case Study: The Trinity Lancaster Corpus (TLC)

Developed jointly by **Trinity College London** (international exam board) and **Lancaster University (CASS)**, the TLC is the largest corpus of spoken L2 English (**>4 million running words**).

- **Rich Speaker Metadata (Sampling Frame):** Collected via background questionnaires—country of origin, L2 proficiency level, gender, age, first language (L1), educational background, and prior exposure to English.
- **Transcription Economics:**
  - TLC production pipeline: `1,500 words/hour` $\rightarrow$ `40,000 words/week` $\rightarrow$ `1,500,000 words/year`.
  - Individual academic project benchmark (**ADVICe**, Brezina's NZ academic supervision corpus of ~160,000 tokens from 49 speakers): **25 hours of audio** at **7–10 hours of transcription per 1 hour of speech** $\approx$ **250 hours** of manual transcription (using tools like *VoiceWalker*).

### 3.2 The Three "C's" of Spoken Transcription

1. **Capture speech:** Preserve authentic spoken features—overlaps, backchannels (`mhm`, `yeah`), filled pauses/hesitations (`er`, `erm`), false starts (`Au-Au-August`), truncated words (`resem=`), and silent pauses.
2. **Consistent:** Apply identical orthographic and markup rules across every transcriber and file in the corpus.
3. **Comparable:** Align conventions with major reference corpora (e.g., Spoken BNC2014, LINDSEI, CHILDES CHAT) so cross-corpus comparisons remain valid.

### 3.3 Lancaster Spoken Language Transcription Guidelines (Quick Reference)

*Cite as:* Gablasova, D., Brezina, V., & McEnery, T. (2019). The Trinity Lancaster Corpus: Development, description and application. *International Journal of Learner Corpus Research*, 5(2), 126–158. (Consulted standards: LINDSEI, CHILDES CHAT, BNC Burnage 1993, Crowdy 1995.)

| Feature | Convention / Tag | Example / Rule |
| :--- | :--- | :--- |
| **Speaker turns** | `E:` (Examiner), `S:` (Candidate) | Every turn starts on a new line with speaker prefix |
| **Timestamps** | Every 10th line (`H:MM:SS.d`) | `0:03:43.4` |
| **Exam segments** | Structural angle-bracket markers | `<GREET>`, `<PRESENT>`, `<DISC>`, `<TASK>`, `<LISTEN>`, `<CONV>` |
| **Reading aloud** | `<reading>...</reading>` | Distinguishes read passages from spontaneous speech |
| **Pauses** | `<.>` ($\le 3\text{s}$), `<pause=N>` ($> 3\text{s}$) | `<pause=20>` for a 20-second pause |
| **Filled pauses** | Standardized closed set only | `ah`, `er`, `erm`, `huh`, `mm`, `oh`, `uhu` |
| **Non-verbal events** | Meta-linguistic tags | `<laugh>`, `<cough>`, `<clears throat>` |
| **Unclear speech** | Guess or timestamp | `<unclear=lift>` or `<unclear=38.2>` |
| **Foreign words** | `<foreign=...>` | `<foreign=empresario>` |
| **Mispronunciation** | `<misp=spoken, intended>` | `<misp=liquorice, lyrics>` (only when it yields a different word) |
| **False starts & truncations** | Hyphenation / `=` suffix | `Au-Au-August`; `resem=` |
| **Anonymization** | `<name>` (XML: `<anon type="name" />`) | Anonymize person names; keep place names and public authors |
| **Punctuation** | `?` only (no `.` or `,`) | Used strictly for complete surface questions (Yes/No, Wh-, Tag) |
| **Contractions & numbers** | Accepted colloquial forms; spell out numbers | `cos, dunno, gonna, gotta, kinda, lotta, sorta, wanna, yeah`; spell out `okay` and all numbers |
| **Learner grammar** | **Never correct** | Transcribe verbatim to preserve authentic L2 interlanguage |

### 3.4 Post-Processing into XML + POS Tags

Raw transcripts are converted into machine-readable XML embedding speaker metadata, anonymization, pauses, and CLAWS part-of-speech tags:

```xml
<text id="6_CH_1" task="conversation" proficiency="B2">
  <u who="6_CH_1_S" role="student">
    I_PNP 'm_VBB fine_AJ0 thank_VVB you_PNP
    <pause length="short" />
    how_AVQ are_VBB you_PNP ?_PUN
  </u>
</text>
```

> **NLP Bridge:** Commercial ASR models (e.g., Whisper) aggressively normalize speech—deleting disfluencies (`erm`, false starts), hallucinating punctuation, and smoothing non-standard learner grammar. For SLA research, sociolinguistics, or conversational discourse modeling, **verbatim orthographic transcription** (or disfluency-preserving ASR fine-tuning) is essential so the linguistic signal is not erased before analysis.

---

## 4. Corpus Annotation: Error Tagging & Semantic Tagging (4.6, 4.11, 4.22)

### 4.1 Learner Error Annotation: Guangwai-Lancaster CLC (4.6)

Developed by **Vaclav Brezina** (Lancaster) and **Hai Xu** (Guangdong University of Foreign Studies), the **Guangwai-Lancaster Chinese Learner Corpus** contains **1.2 million words** from **1,492 L2 Chinese speakers** across **107 countries** and **3 proficiency levels**, fully error-tagged in XML (e.g., `<error level="form" type="omit" target="着"/>`) and hosted on [Sketch Engine](https://www.sketchengine.eu/guangwai-lancaster-chinese-learner-corpus/).

Drawing on Dulay, Burt, & Krashen (1982), Ellis & Barkhuizen (2005), and Granger (2013), the corpus uses a **2-Dimensional Error Coding Scheme** crossing **4 Error Types** with **5 Linguistic Levels** (*Orthography*, *Punctuation*, *Lexico-Grammar*, *Collocation*, *Meaning*):

| Error Type | XML Tag | Linguistic Level | Example from Scheme |
| :--- | :--- | :--- | :--- |
| **1. Omission** | `<punct>` | Punctuation (omission only) | `<punct>。</punct>` |
| | `<oms>` | Lexico-Grammar (character omission) | `中国是<oms>有</oms>魅力的国家` |
| **2. Incorrect inclusion** | `<incl>` | Lexico-Grammar (redundant word/measure) | `比较<incl>很</incl>多`; `10<incl>个</incl>年` |
| **3. Linguistic anomaly** | `<orth>` | Orthography (incorrect strokes) | `拿出十<orth>块</orth>钱` |
| *(incorrect form / unclear meaning)* | `<errf>` | Lexico-Grammar (wrong character/form) | `<errf>汉子</errf>` (for 汉字) |
| | `<col=target>` | Collocation (unnatural word pairing) | `<col=古代史>享受</col>` |
| | `<meaning>` | Meaning (uninterpretable/unclear stretch) | `<meaning>...</meaning>` |
| **4. Wrong order** | `<wo>` | Lexico-Grammar (misordered chars/words) | `<wo>鲜新</wo>`; `<wo>学习努力</wo>` |

### 4.2 Automatic POS & Semantic Annotation: CLAWS, USAS, Wmatrix & `PyMUSAS` (4.11, 4.22)

In 4.11 and 4.22, **Prof. Paul Rayson** (Director of UCREL, Lancaster University) explains how computational linguistics and corpus linguistics combine in a layered annotation pipeline:

1. **POS Tagging with [CLAWS](https://ucrel.lancs.ac.uk/claws/)** (*Constituent Likelihood Automatic Word-tagging System*, developed since the early 1980s by Roger Garside & Geoffrey Leech; CLAWS4 tagged the 100M-word BNC):
   - Simply assigning each word its most frequent tag (unigram baseline) already reaches **~90% accuracy**.
   - Combining **probabilistic tag-sequence transitions** (learned from manually annotated training corpora such as the 1M-word Brown Corpus) with **contextual disambiguation rules** pushes English POS accuracy to **~97%**.
2. **Semantic Field Tagging with [USAS](https://ucrel.lancs.ac.uk/usas/)** (*UCREL Semantic Analysis System*, developed since 1990):
   - Operates **on top of POS tags** to assign coarse-grained **semantic fields** (broader than dictionary Word Sense Disambiguation, finer than a generic thesaurus).
   - **Lexicon:** >56,000 single-word entries + **~19,000 multi-word expressions (MWEs)**. MWEs—idioms (*living the life of Riley*), compound nouns (*riding boots*), phrasal verbs (*stubbed out*), and proper names (*United States of America*)—account for **~16% of running text** in English.
   - **Hybrid Disambiguation (~91–92% accuracy on English):**
     1. *POS filtering:* Knowing *spring* is a verb rules out "metal coil" and "river source"; knowing *bank* is a verb points to `M1` (movement) rather than `I1` (money) or `W3` (geographical).
     2. *Domain promotion:* Contextually dominant topics boost matching senses.
     3. *Approximate sense frequency ranking:* More common senses rank first.
     4. *Auxiliary verb detection:* Distinguishes auxiliary *is* (`Z5` Grammatical bin) from main-verb *is* (`A3+` Being).
   - **Multilingual & Open-Source Ecosystem:** Extended via bootstrapping and native-speaker collaboration to Finnish (with a **compound-splitting engine**), Russian, Italian, Chinese, Portuguese, Dutch, French, Spanish, Indonesian, Welsh, Arabic, and Urdu. Available in Python via **`PyMUSAS`** (`pip install pymusas`).

#### USAS Demo Walkthrough (4.11)

Input sentence: *"Work is expected to start for the road next year"*

| Token / MWE | USAS Tag | Semantic Field Meaning | Disambiguation Note |
| :--- | :--- | :--- | :--- |
| `Work` | `I3.1` | Work and employment: Generally | Disambiguated via noun POS + context |
| `is` | `Z5` | Grammatical bin | Auxiliary verb (`Z5`), not main verb *be* (`A3+`) |
| `start` | `T2+` | Time: Beginning | Positive pole (`+`) of `T2` (Beginning/ending) |
| `road` | `M3` | Movement/transportation: land | Land transport infrastructure |
| `next year` | `T1.1.3` | Time: General: Future | Matched as an **MWE** (`[...]`), overriding standalone `year` (`T3`) |

*Output formats:* **Vertical** (ranked candidate tags per token), **Horizontal** (`word_TAG`), and **XML** (combining POS + semantic attributes).

#### The 21 Major USAS Semantic Domains (232 Hierarchical Sub-Tags Total)

| Code | Major Semantic Domain | Code | Major Semantic Domain |
| :--- | :--- | :--- | :--- |
| **A** | General & Abstract Terms | **N** | Numbers & Measurement |
| **B** | The Body & The Individual | **O** | Substances, Materials, Objects & Equipment |
| **C** | Arts & Crafts | **P** | Education |
| **E** | Emotional Actions, States & Processes | **Q** | Linguistic Actions, States & Processes |
| **F** | Food & Farming | **S** | Social Actions, States & Processes |
| **G** | Govt. & The Public Domain | **T** | Time |
| **H** | Architecture, Buildings, Houses & The Home | **W** | The World & Our Environment |
| **I** | Money & Commerce | **X** | Psychological Actions, States & Processes |
| **K** | Entertainment, Sports & Games | **Y** | Science & Technology |
| **L** | Life & Living Things | **Z** | Names & Grammatical Words (`Z0`–`Z99`) |
| **M** | Movement, Location, Travel & Transport | | |

### 4.3 Key Semantic Domains with [Wmatrix](https://ucrel.lancs.ac.uk/wmatrix/) & Real-World Applications (4.22)

**Wmatrix** wraps CLAWS + USAS inside a web interface so researchers can compute **keyness over semantic fields** (and POS tags), not just surface word forms. Real-world deployments highlighted by Paul Rayson include:

- **Electronic dictionaries (*Benedict* project, Finland):** Context-sensitive dictionary sense lookup.
- **Human translation support (Russian):** Retrieving corpus examples of tricky MWEs.
- **Legacy software engineering:** Automatically gisting massive documentation for legacy systems (e.g., air traffic control) to extract key concepts, actors, and actions.
- **Healthcare & metaphor research (with Elena Semino):** Surfacing high-frequency metaphor domains in end-of-life care discourse.
- **Market research & social science surveys:** Systematically analyzing open-ended interview transcripts rather than cherry-picking quotes.
- **Online child protection:** Combining word-frequency, POS/stylistic, and semantic profiles ("frequency fingerprints") achieved **94% accuracy** in distinguishing adult vs. child and male vs. female participants in online chat rooms.

> **Cyclical Analysis vs. "Culturomics" (4.22):** Both Rayson and McEnery emphasize that automatic semantic keyness is a **starting point**, not a substitute for reading. Effective corpus analysis is **cyclical**: use quantitative gisting to locate salient domains, then zoom back into concordances and full texts for close qualitative interpretation.

---

## 5. Corpus Encoding & Modest XML (4.23 Optional Lecture — Andrew Hardie)

### 5.1 Encoding, Markup, Annotation & Metadata

Dr. Andrew Hardie distinguishes four terms that are frequently conflated:

| Concept | Definition | Examples |
| :--- | :--- | :--- |
| **Corpus Encoding** | Everything required to convert a text "in the wild" into a digital corpus file | Scanning, OCR, UTF-8 character encoding, markup design |
| **Markup** | Preserving **non-linguistic/structural** features of the original text | Paragraphs (`<p>`), sentences (`<s>`), headings, page breaks (`<pb/>`), overlaps, anonymization |
| **Annotation** | Adding the **results of linguistic analysis** not present in the raw text | POS tags (`<w c5="AJ0" hw="ill" pos="ADJ">ill</w>`), semantic tags, pragmatic speech acts, learner errors |
| **Metadata** | **Data about the data** (provenance, authorship, speaker demographics) | Stored in an XML `<header>` (best for archiving/distribution) or a **relational database** (best for fast querying inside a corpus tool) |

### 5.2 Historical Evolution & The Rules of Well-Formed XML

Corpus formats evolved from ad hoc early encodings (original LOB corpus) $\rightarrow$ **COCOA references** (*Oxford Concordance Program*, 1980; *Helsinki Corpus*, e.g., `<O 1640-1710>`) $\rightarrow$ **SGML** (ISO 1986; BNC v1; HTML 1991) $\rightarrow$ **XML** (*eXtensible Markup Language*, W3C 1995–1998; BNC XML Edition). Unlike HTML (a fixed tag set), XML is a **meta-framework** for defining your own tag vocabulary.

#### Seven Strict Rules of Well-Formed XML

1. **Perfect nesting:** `<p><s>Text.</s></p>` is valid; `<p><s>Text.</p></s>` is illegal.
2. **No unclosed elements:** Every region tag `<x>...</x>` must close; single-point tags self-close with a trailing slash (`<pb n="12"/>`, `<omission/>`).
3. **Single root element:** The entire file must sit inside one outermost pair of tags (e.g., `<text>...</text>`).
4. **Whitespace is insignificant:** Spaces, tabs, and newlines are treated identically—never rely on blank lines alone to encode paragraph breaks.
5. **Paired, straight-quoted attributes:** Always `attribute="value"` on start/point tags (never end tags), using `"straight quotes"`, never `“curly quotes”`.
6. **XML declaration & comments:** Optional header `<?xml version="1.0" encoding="UTF-8"?>`; comments `<!-- ignored by parsers -->` cannot appear inside tags.
7. **Escape special characters as entities:**

| Character | XML Entity | Where Required |
| :--- | :--- | :--- |
| `<` (less-than) | `&lt;` | Everywhere in text content |
| `>` (greater-than) | `&gt;` | Everywhere in text content |
| `&` (ampersand) | `&amp;` | Everywhere in text content |
| `"` (double quote) | `&quot;` | Inside attribute values |
| `'` (apostrophe) | `&apos;` | Inside attribute values |

> **Well-Formedness vs. Validation:** Opening an `.xml` file in a web browser checks **well-formedness** (XML syntax rules). **Full validation** against a **DTD** (*Document Type Definition*) or **XML Schema** checks domain rules—e.g., catching `<s><p>Text.</p></s>`, which is syntactically well-formed XML but structurally invalid because a sentence cannot contain a paragraph.

### 5.3 Heavy Standards (TEI / XCES) vs. "Modest XML for Corpora"

Formal standards like **TEI** ([tei-c.org](http://www.tei-c.org), used by the BNC) and **XCES** ([xces.org](http://www.xces.org)) span hundreds of pages—ideal for major digital editions and national archives, but overkill for individual researchers. Hardie recommends **Modest XML for Corpora** (~16 pages covering 99% of corpus needs):

- **De facto standard elements:** `<text>`, `<p>`, `<s>`, `<u>`, `<unclear>`, `<pause>`, `<voc>`, `<event>`.
- **De facto standard attributes:** `id` (unique identifier), `n` (sequence number), `who` (speaker ID).

### 5.4 Three Classic XML Pitfalls to Avoid

1. **Multiple analyses on one element:** Never repeat an attribute (`func="greeting" func="question"` is illegal) and never use numbered subscripts (`func1="..." func2="..."` makes querying painful). Instead, use child point elements:
   ```xml
   <u who="SP001">
     <func name="greeting"/>
     <func name="question"/>
     Hello, how are you?
   </u>
   ```
2. **Repeating speaker metadata on every utterance:** Avoid `<u who="Mary" sex="F" age="18">` on every turn. Store only `<u who="SP001">` inline and link `SP001` to a header or relational metadata table.
3. **"Plain text is not so plain":** Feeding unescaped plain text containing statistical expressions like `(p < 0.05)` into XML-aware tools (CLAWS, CWB) causes the parser to mistake `< 0.05` for an unclosed XML tag, corrupting downstream tokenization and annotation. **Always escape `<`, `>`, and `&` as entities.** (As seen in Week 4's Student Essay 1, uncleaned `&amp;` entities even leak into keyword lists as fake words like `amp`!)

---

## 6. Practical Lab: Building & Exploring Your Own Corpus in `#LancsBox X` (4.7–4.10)

### 6.1 Five Tips for Building Your Own Corpus (4.7)

1. **Start with design:** Decide whether you need a general or specialized corpus and define inclusion/exclusion criteria up front.
2. **Keep detailed notes:** Log every design decision, source URL, date range, and excluded file for reproducibility.
3. **Save texts as separate files:** Keeping one article/transcript per file enables **dispersion** and per-text distribution analysis (concatenating everything into one file destroys document-level variance).
4. **Check data accuracy:** Re-listen to spoken recordings against transcripts; strip HTML tags, navigation menus, ads, and boilerplate from web texts (and check smart quotes vs. straight quotes and whitespace).
5. **Select suitable tools:** Use `#LancsBox X` (built-in CLAWS7/USAS tagging + `Text` tool), AntConc, Wmatrix, BootCaT (seed-based web crawling), or MyMorph (batch format conversion to `.txt`).

### 6.2 Worksheet 4 Walkthrough: Manual & Web Corpora in `#LancsBox X`

#### Task 1 — Manual Newspaper Mini-Corpus (`4.8` & Worksheet 4)
1. Pick a focused topic (e.g., `"climate change"`, `"healthy lifestyle"`) and an online newspaper (`guardian.co.uk`, `dailymail.co.uk`, `telegraph.co.uk`, `nzherald.co.nz`, `chinadaily.com`).
2. Query Google using the `site:` operator with **no space** after the colon:
   ```text
   "healthy lifestyle" site:guardian.co.uk
   ```
3. Copy-paste **10–20 articles** into **separate `.txt` files** saved with **UTF-8 encoding** (using Notepad++, Sublime Text, or VS Code), stripping menus, related links, and ads.

#### Task 2 — Uploading & Automatic Tagging (`My data`)
1. In `#LancsBox X`, open **`My data`** and import your folder (supports `.txt`, `.doc`, `.pdf`, etc.).
2. Enable optional automatic **Grammatical (CLAWS7)** and **Semantic (USAS)** tagging.
3. Hover over the corpus summary to verify **space tokens**, **grammar tokens**, and **texts**.
   - *Reference benchmark (BNC2014 v2):* `99,949,544` space tokens vs. `102,305,246` grammar tokens (higher because contractions like *don't* split into grammatical tokens `do` + `n't`) across `88,171` texts.

#### Task 3 — Exploring Per-Text Variation with the `Text` Tool (4.9)
- **Overview Table:** Lists every file with token count, metadata columns, and two length-stabilized lexical diversity metrics:
  - **`MATTR50`**: *Moving Average Type-Token Ratio* computed across a sliding 50-token window (removes raw TTR's sensitivity to document length).
  - **`MTLD`**: *Measure of Textual Lexical Diversity*.
- **Interactive Bubble Graph:** Visualizes document-level relative frequency (RF) across files—color-coded from **blue (low RF)** to **red (high RF)**; for very large corpora it defaults to a random sample of `1,000` files and can be reordered by RF.
- **Full-Text Viewer & Search:** Click any text to read it with optional POS/semantic annotation overlays (copyrighted texts display dashes), or search terms across texts (e.g., `technology` occurs in `5,194 / 88,171` BNC2014 files).

#### Tasks 4–5 — Automatic Web Corpus (`Web`)
1. Select **`add corpora > Web`** in `#LancsBox X`.
2. Enter a seed URL such as `https://en.wikipedia.org/wiki/Linguistics`.
3. Enable Grammatical & Semantic tagging (e.g., name it `Wiki_linguistics_tagged`), then explore corpus size and search terms (`language`, `corpus linguistics`) across `KWIC`, `Words`, `GraphColl`, and `Text`.

---

## 7. Research Spotlights & Expert Interviews (4.12, 4.19–4.21)

### 7.1 Transnational EMI Academic Writing Corpus (4.12 — Dr. Dana Gablasova)
A British Council-funded project developing a corpus toolkit for student academic writing in **English-Medium Instruction (EMI)** contexts across **six partner universities**:
- **Thailand:** Thammasat University (TU), Prince of Songkla University (PSU)
- **China:** Xi'an Jiaotong University (XJTU), Xi'an Jiaotong-Liverpool University (XJTLU)
- **Italy:** Università degli Studi di Milano (UniMi), Università di Torino (UniTo)

### 7.2 Multimodal & Sign Language Corpora (4.19 — Kearsy Cormier, DCAL / UCL)
- **[BSL Corpus Project](https://bslcorpusproject.org/):** Video corpus of **249 deaf signers** of British Sign Language across **8 UK regions**, balanced for age, gender, and native vs. non-native signing background (~95% of deaf signers are born into hearing families, producing rich sociolinguistic variation and school-based varieties called **"schoolects"**).
- **Key Findings:** 25,000 annotated signs for lexical frequency; phonological variation in the "1" handshape (*think*, *what*, *tell*); massive lexical variation across semantic fields (e.g., **over 20 distinct signs for the color *purple***—far more than any prior dictionary documented).
- **Annotation & Computational Loop:** Because sign languages lack a standard writing system, all annotation is video-based using **[ELAN](https://archive.mpi.nl/tla/elan)** (Max Planck Institute for Psycholinguistics). Annotated sign corpora train **automatic sign language recognition** and **signing avatars**, which in turn can accelerate future semi-automatic corpus annotation.

### 7.3 Historical & Noisy-Text Spelling Normalization (4.20 — Alistair Baron, Lancaster SCC)
- **The Problem:** Pre-standardized historical English (1500–1700, e.g., Early Modern English) and modern user-generated text (Twitter/social media, e.g., *pleeeeeease*) exhibit massive spelling variation (*witch* spelled with `vv`, `y`, trailing `e` added for typesetting justification). Unnormalized variants **fragment word frequencies**, **distort keyword and diachronic analyses** (since spelling variation declines over time), and **break lexicon-dependent POS/semantic taggers**.
- **[VARD 2](https://ucrel.lancs.ac.uk/vard/about/) (*Variant Detector* — a play on *Bard*):** A Java pre-processing tool that detects out-of-vocabulary variants against a modern wordlist and normalizes them via a hybrid pipeline:
  1. Extended **Soundex** phonetic matching (e.g., initial `kn-` $\approx$ `n-`).
  2. Contextual letter-replacement rules (e.g., word-initial `v` $\rightarrow$ `u`, long `s` $\rightarrow$ `s` via Unicode support).
  3. **Machine learning** trained on manual expert normalizations for a specific period, author, or genre.
  4. **Non-destructive XML output** (e.g., `<reg orig="dayes">days</reg>`) so both modernized forms (for taggers) and original forms (for historians) remain accessible.
- **Scale & Evaluation (Precision vs. Recall):** Run automatically across **Early English Books Online (EEBO)** (**>1 billion words**), achieving >98% precision under conservative thresholds and ~80% precision / ~70% recall on large-scale trials.

#### Worked Example: Precision & Recall (from 4.20)

Suppose a 100-word corpus contains **10 true spelling variants**. A normalizer flags **5 words** and normalizes **4 of them correctly**:

$$\text{Precision} = \frac{\text{Correctly normalized variants}}{\text{Total normalizations attempted}} = \frac{4}{5} = 80\%$$

$$\text{Recall} = \frac{\text{Correctly normalized variants}}{\text{Total true variants in corpus}} = \frac{4}{10} = 40\% \quad (\text{or } \frac{5}{10} = 50\% \text{ detection recall})$$

*(In the interview, Tony and Alistair illustrate detection recall of $5/10 = 50\%$ alongside $4/5 = 80\%$ precision—highlighting the classic NLP trade-off between aggressive normalization and over-correction.)*

### 7.4 Building & Repurposing Spoken Corpora (4.21 — Vaclav Brezina)
- **Motto:** *"Build a corpus for yourself with others in mind."*
- **Repurposing Existing Data — [BNC64](http://corpora.lancs.ac.uk/bnc64/):** A 1.5-million-word balanced subcorpus extracted from BNC's 4.2M-word informal conversation data—**64 speakers** (32 male, 32 female), balanced for socioeconomic status, UK region, and age—created to empirically test gender-language claims.
- **Ethics & Recruitment:** Surreptitious recording is unethical; informed consent is mandatory. Recruiting non-linguists (e.g., biology, engineering) often relies on **snowball sampling** and **reciprocity**.
- **Public Reception:** Open research can be sensationalized by media (e.g., the *Daily Mail* coverage of Brezina & Gablasova's New General Service List—see the [CASS clarification blog post](https://cass.lancs.ac.uk/its-all-sex-and-celebrity-now-page-three-corpus-linguistics/)), underscoring the importance of clear public communication.

---

## 8. Week 4 Assessment: Evaluating Student Corpus Essays (4.15–4.18)

**Essay Prompt:** *"What are the major differences between British and American English that can be observed through analysis of BE06 and AmE06?"*  
*(Both BE06 and AmE06 are ~1-million-word Brown-family corpora of written 2006 British and American English.)*

### 8.1 Comparative Evaluation Summary (from Lecturer Feedback `4.17`)

| Evaluation Criterion | Essay 1 (*"naïve but readable"*) | Essay 2 (*"too detailed & unreadable: no interpretation"*) | Essay 3 (*"clear, to the point + some interpretation"*) |
| :--- | :--- | :--- | :--- |
| **Well structured (intro, body, conclusion)?** | **YES** | **YES** | **YES** |
| **Easy to understand the argument?** | **YES**, but flawed logic & inappropriate informal style | **NO** — solid intro, but body develops no argument | **YES** |
| **Uses CL terminology correctly?** | **YES** | **YES** | **YES** |
| **Works well with the corpus data?** | **NO** — major misinterpretations of keywords & collocates | **NO** — swaps wordlist labels & only dumps raw tables | **YES** — cleans artifacts via concordances & categorizes top 100 |
| **Answers the question successfully?** | **NO** — severe errors in data interpretation | **NO** — zero interpretation of results | **YES** — best essay |

### 8.2 Diagnostic Breakdown: What Separates Strong vs. Weak Corpus Research?

#### Essay 1 — *Language in Britain and in America: Where does the difference lie?*
- **Strengths:** Readable prose; accurate conceptual definitions of keywords and collocation.
- **Critical Flaws:**
  - *General/flowery framing & circular logic:* Claims early settler English differed little from "the language of the New World" (no English existed in America before settlers arrived); irrelevant Latin etymology of *corpus*; overambitious aim; informal style (*"As you can see"*); unnumbered tables; `%` misused on tiny counts (`4/10` is clearer than `40%`); overstatement (*"The corpus has all the answers"*).
  - *Failure to check concordances (cardinal sin of CL):*
    - Treats `cent` (BE06 keyword #3, `LL = 454.366`) as the US coin and claims Britain talks more about money—in reality it is half of BrE two-word **`per cent`** (vs. AmE `percent`)!
    - Treats `amp` (BE06 keyword #2, `LL = 494.841`, mistyped as `apm`) as an acronym for *Amplifier/Ampere*—in reality it is an **uncleaned HTML/XML entity (`&amp;`)**!
    - Misses US geographical keywords `u` (`U.S.`) and `states` (`United States`).
  - *Linguistic & statistical errors:* Confuses **morphological** variation (`toward`/`towards` are distinct related words) with **orthographic** variation (`centre`/`center`); claims autostereotypes are more "salient" than heterostereotypes from MI tables without realizing `British` has more high-MI collocates in BE06 simply because `British` is far more frequent in BE06 (and vice versa for `American` in AmE06).

#### Essay 2 — *The comparison of selected words and patterns in BE06 and AmE06*
- **Strengths:** Appropriately specific title; strong literature review (Algeo 2006; Leech & Fallon 1992; Oakes 2003); clean alphabetical APA references.
- **Critical Flaws:**
  - *Too-narrow aim:* Aims only to compare "the two corpora" rather than using corpora as samples to generalize about British vs. American English.
  - *Data handling & presentation:* 50-row wordlist table belongs in an appendix; **BE06 and AmE06 wordlist labels are accidentally swapped**; reporting 90% overlap in top-50 function words is trivial (should focus on content words).
  - *Pure description & LL-score fallacy:* Repeats Table 2 & 3 figures verbatim in prose without interpretation; leaves `amp`, `lt`, `u`, `s`, `x` unexplained; **misinterprets Log-Likelihood** by claiming higher BE06 LL-scores mean British keywords are "more significant" (any $\text{LL} > 10.83$ is already highly significant at $p < 0.001$—LL is a test statistic, not an effect-size ranking across corpora).
  - *Tautological conclusion:* States only that more techniques would find more differences.

#### Essay 3 — *One language two cultures? Corpus-based analysis of keywords in BE06 and AmE06*
- **Strengths (Best Essay):**
  - Concise, engaging title and focused introduction grounded in Leech & Fallon (1992), Oakes & Farrow (2007), and Baker (2009, 2011), explicitly scoping to **written** English.
  - **Concordance-cleaned Top-10 Keyword Table:** Deletes the `&amp;` encoding artifact and clarifies `(per)cent`, `u(.s.)`, and `(united)states`.
  - **Moves beyond predictable spelling/proper-noun contrasts:** Categorizes the **top 100 keywords** (excluding proper nouns and spelling variants) using an adapted **Leech & Fallon (1992)** cultural taxonomy (*Administration & Politics*, *Society* [adapted from *Social hierarchy*], *Military & violence*, *Business*, *Mass media*, *Science & technology*, *Education*, *Time*, *Other*).
  - **Concordance-grounded interpretation & epistemic humility:** Illustrates `blacks` (`AmE06_F04`), `military` (`AmE06_A10`), and `torture` (`AmE06_E18`) with real examples, notes the absence of `queen`/`royal`/`monarchy` in top-100 BrE keywords, and cites **Baker (2009)** to caution against over-interpreting small-corpus topic spikes (`breastfeeding`, `euthanasia`, `hedonic`) that may reflect text selection rather than broad cultural differences.
- **Only Minor Critique:** `BBC` is strictly a proper noun and should have been excluded from the common-noun Table 2 analysis.

---

### 8.3 Self-Check Quiz (4.16): Essay Evaluation Questions

Test your evaluation against the lecturer's feedback before expanding the answer key.

1. Which student essay has a title that is too general?
2. Which student essay is well structured (i.e. includes introduction, body and conclusion)?
3. Which student essay uses corpus linguistics terminology *incorrectly*?
4. Which student essay uses circular logic in the introduction?
5. Which student essay does *not* include a statement of the aim or the research question?
6. Which student essay has an aim/research question that is too ambitious?
7. Which student essay does *not* provide interpretation of the results?
8. Which student essay confused the British and the American data?
9. Which student essay misinterprets some of the British and American keywords?
10. Which student essay has a conclusion that is uninformative and tautologically true?
11. Which student essay has a conclusion that is too long?
12. Which student essay does *not* successfully engage with the literature?
13. Which student essay is the best?
14. Which student essay is the least successful?

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Answer Key (grounded in Lecturer Feedback 4.17)&lt;/strong&gt;&lt;/summary&gt;

1. **Essay 1** — *"Language in Britain and in America: Where does the difference lie?"* is too general and does not indicate corpus analysis.
2. **All of the above** — All three essays contain an introduction, body, and conclusion (Table 1 in `4.17_Week_4_feedback.pdf`).
3. **None of the above** — All three essays use corpus linguistics terminology correctly (Table 1: `YES` for Essays 1, 2, and 3).
4. **Essay 1** — Claims early settler English differed little from "the language of the New World" before English was even spoken there.
5. **None of the above** — All three state an aim/research question (Essay 1's is overambitious; Essay 2's is too narrow; Essay 3's is well-scoped).
6. **Essay 1** — Promises to "explain the differences between British and American English" as a whole.
7. **Essay 2** — Lists raw wordlists and keyword tables and repeats them in prose without interpretation.
8. **Essay 2** — Accidentally swaps the BE06 and AmE06 column labels in Table 1 (wordlist comparison).
9. **Essay 1** — Misinterprets `cent` (*per cent*) as the US coin, `amp`/`apm` (`&amp;`) as *Amplifier/Ampere*, and misses `u` (*U.S.*) and `states` (*United States*). *(Note: Essay 2 also misinterprets LL-score magnitudes, while Essay 1 specifically misinterprets the meanings of individual keywords.)*
10. **Essay 2** — *"If other corpus techniques are employed, more differences can be discovered"* is explicitly flagged as *"too short and tautologically true"* (Essay 1's conclusion is also flagged as uninformative).
11. **None of the above** — None of the essays has an overly long conclusion (Essays 1 and 2 are too brief/uninformative; Essay 3 is a fair, concise conclusion).
12. **Essay 1** — Fails to cite any relevant corpus linguistics literature (Essays 2 and 3 both cite Leech & Fallon 1992, Oakes, etc.).
13. **Essay 3** — Clear, concordance-cleaned, theoretically grounded, and methodologically cautious.
14. **Essay 1** — Contains severe factual/concordance misinterpretations, circular logic, and no literature engagement.

&lt;/details&gt;

---

## 9. Readings, Discussion Prompts & Verified Resources

### Key Academic Readings (4.5, 4.13, 4.17)
- **Brezina, V., Hawtin, A., & McEnery, T. (2021).** The Written British National Corpus 2014 – design and comparability. *Text & Talk*.
- **Gablasova, D., et al. (2024).** Building a corpus of student academic writing in EMI contexts: Challenges in corpus design and data collection across international higher education settings. *Research Methods in Applied Linguistics*, 3(3).
- **Gablasova, D., Brezina, V., & McEnery, T. (2019).** The Trinity Lancaster Corpus: Development, description and application. *International Journal of Learner Corpus Research*, 5(2), 126–158.
- **Brezina, V., Gablasova, D., & McEnery, T. (2019).** *International Journal of Learner Corpus Research*, 5(2).
- **Baker, P. (2009).** The BE06 Corpus of British English and recent language change. *International Journal of Corpus Linguistics*, 14(3), 312–337.
- **Leech, G., & Fallon, R. (1992).** Computer corpora – what do they tell us about culture? *ICAME Journal*, 16, 29–50.

### Discussion Prompts (4.14 & 4.18)
1. **Your Research Needs (4.14):** What corpora would you need to investigate your own NLP or linguistic research questions? Do suitable corpora already exist, or would building a specialized corpus be practical?
2. **DIY Corpus Reflection (4.14):** What practical challenges (encoding, boilerplate cleaning, copyright, dispersion) did you encounter when building your mini-corpus in Worksheet 4?
3. **Assessment Reflection (4.18):** Did your independent evaluation of Essays 1–3 align with the lecturer's feedback in `4.17`? Which diagnostic criteria surprised you most?

### Verified Tools, Corpora & Links

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Guangwai-Lancaster CLC** | 1.2M-word error-tagged L2 Chinese corpus on Sketch Engine | [Sketch Engine CLC](https://www.sketchengine.eu/guangwai-lancaster-chinese-learner-corpus/) |
| **USAS Semantic Tagger** | UCREL Semantic Analysis System (21 domains / 232 tags) | [ucrel.lancs.ac.uk/usas](https://ucrel.lancs.ac.uk/usas/) |
| **CLAWS POS Tagger** | Constituent Likelihood Automatic Word-tagging System | [ucrel.lancs.ac.uk/claws](https://ucrel.lancs.ac.uk/claws/) |
| **Wmatrix** | Web interface for CLAWS, USAS & key semantic domains | [ucrel.lancs.ac.uk/wmatrix](https://ucrel.lancs.ac.uk/wmatrix/) |
| **VARD 2** | Variant Detector for historical & noisy-text normalization | [ucrel.lancs.ac.uk/vard/about](https://ucrel.lancs.ac.uk/vard/about/) |
| **BSL Corpus Project** | British Sign Language multimodal video corpus (DCAL, UCL) | [bslcorpusproject.org](https://bslcorpusproject.org/) |
| **ELAN** | Free video/audio annotation toolkit (MPI Psycholinguistics) | [archive.mpi.nl/tla/elan](https://archive.mpi.nl/tla/elan) |
| **BNC64** | 1.5M-word balanced spoken subcorpus of the BNC | [corpora.lancs.ac.uk/bnc64](http://corpora.lancs.ac.uk/bnc64/) |
| **TEI & XCES** | Formal XML encoding standards for digital humanities & corpora | [tei-c.org](http://www.tei-c.org) · [xces.org](http://www.xces.org) |
| **CASS Blog (Media Response)** | Vaclav Brezina's clarification of the *Daily Mail* GSL article | [CASS Blog Post](https://cass.lancs.ac.uk/its-all-sex-and-celebrity-now-page-three-corpus-linguistics/) |
| **Optional Deep-Dive Lectures** | Extended Lancaster talks (Brezina, Hardie, Rayson) | [Building a Corpus](https://www.lancaster.ac.uk/users/moocs/corpus/people/brezina-wk4/index.htm) · [XML Markup](https://www.lancaster.ac.uk/users/moocs/corpus/people/hardie-wk4/index.htm) · [Semantic Annotation](https://www.lancaster.ac.uk/users/moocs/corpus/people/rayson-wk4/index.htm) |
