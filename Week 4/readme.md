# Week 4: Building Corpora — Design, Transcription, Annotation, XML & Research Evaluation

> **Course:** Corpus Linguistics and New Technologies: Data, Language, Society (8-Week Course)
> **Adapted from:** Lancaster University & the ESRC Centre for Corpus Approaches to Social Science ([CASS](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2F))
> **Lead Instructors:** Prof. Vaclav Brezina, Prof. Paul Rayson & Dr. Andrew Hardie
> **Level:** Beginner-friendly (practical guide for students in Linguistics, NLP & Data Science)

Week 4 shifts from analyzing ready-made corpora to **building, cleaning, annotating, and critically evaluating your own corpus**. Through three flagship Lancaster projects—the **BNC2014** (design), **Trinity Lancaster Corpus** (spoken transcription), and **Guangwai-Lancaster Chinese Learner Corpus** (error annotation)—plus practical guides to **semantic tagging (USAS / `PyMUSAS`)**, **Modest XML**, **historical spelling normalization (VARD 2)**, building DIY corpora in **`#LancsBox X`**, and grading real student corpus essays, you will learn the full pipeline behind high-quality language datasets.

## What You'll Learn

By the end of Week 4, you will be able to:

- Explain why principled **sampling** beats raw text volume and check a corpus for representativeness, balance, and bias.
- Follow consistent spoken transcription rules (**the Three "C's"**) and understand XML + POS post-processing.
- Apply **automatic semantic tagging** (**USAS / `PyMUSAS`**) and structured **learner error tagging**.
- Write clean, parser-safe **Modest XML** and avoid three classic markup mistakes.
- Build and inspect your own manual and web-scraped mini-corpora in **`#LancsBox X`** (`My data`, `Web`, and `Text` tools).
- Evaluate spelling normalization pipelines using **precision** and **recall** (**VARD 2**).
- Critique corpus-based research essays and spot common pitfalls (like failing to check concordances or misreading Log-Likelihood scores).

## Quick Warm-Up: Your Personal Corpus

Look through documents you have already written (essays, notes, emails). Pick about **12 files** from one genre, import them into `#LancsBox X`, and check the total word count—this gives you an immediate feel for building a small, specialized "DIY corpus."

## 1. Corpora as Samples: "A Drop in the Ocean"

An average person speaks roughly **16,000 words per day**; across hundreds of millions of English speakers, daily spoken English reaches **trillions ($10^{12}$) of words**. We can never record all of it—and we don't have to:

- **Wine tasting / Ocean water analogies:** One well-mixed sip judges a bottle of wine, and one test tube of seawater from Morecambe Bay measures coastal pH (~8) without pouring the Irish Sea into a lab.
- **Proof in practice:** Just five 1M-word samples of British English (1931–2016) revealed a steady **55% decline** in the modal verb `must`, capturing a broad cultural shift away from blunt obligation.
- **Size = Granularity:** The rarer or finer-grained the feature you study, the larger the sample you need.

### Five Criteria of a Good Corpus & Main Corpus Types

A strong corpus is **Representative** (mirrors the target language), **Balanced** (proportional across genres), **Reliable/Unbiased** (clean, systematically sampled), **Contextualised** (preserves speaker/text metadata), and **Available** (ethically cleared and documented for reuse).

| Corpus Type | Purpose | Example |
| :--- | :--- | :--- |
| **General** | Broad snapshot of a language variety | **BNC2014** (~100M words: 90% written, 10% spoken) |
| **Specialised** | Focused on one genre or domain | **ADVICe** (~160k words, NZ academic supervisions) |
| **L2 / Learner** | Second-language speech or writing | **Trinity Lancaster Corpus** (>4M words), **Guangwai-Lancaster CLC** |
| **Historical / Diachronic** | Tracks language change across eras | **The Times Corpus**, **EEBO** (>1B words) |
| **Parallel / Translation** | Source texts aligned with translations | Bilingual parliamentary/literary corpora |
| **Multimodal** | Synchronized video, audio, gesture, or sign | **British Sign Language (BSL) Corpus** |

> **Why This Matters (Practical & NLP Takeaway):** Uncurated web dumps (like raw Common Crawl) are skewed toward boilerplate and SEO spam. In both corpus linguistics and LLM pretraining, **balanced domain mixtures and clean filtering** beat raw token count alone.

## 2. Three Flagship Corpus-Building Stages

### Stage 1 — Design: The British National Corpus 2014 (BNC2014)

Built to update BNC1994, **BNC2014** (~100M words, collected **2010–2017**) uses **stratified random sampling** with bias monitoring across **90% Written** (*Academic, Newspapers, Magazines, Fiction, E-language, Other*) and **10% Spoken** informal conversations. Data came from four channels: (1) web crawling, (2) publishers, (3) authors, and (4) **PPSR / citizen science** (volunteers recording everyday speech). Outputs include *Spoken BNC2014*, *Written BNC2014*, and *BNC2014 Baby+* (a handy 5M-word balanced sample).

### Stage 2 — Development & Spoken Transcription: Trinity Lancaster Corpus (TLC)

Built by **Trinity College London** and **Lancaster University**, the **TLC** (>4M words of spoken L2 English) pairs audio exams with rich speaker metadata (L1, country, proficiency, age, education). Manual transcription is slow: TLC averaged **1,500 words/hour** (~40k/week; ~1.5M/year), while an individual project like **ADVICe** (25 hours of audio) took **~250 hours** (7–10 hours per hour of speech).

Good spoken transcription follows the **Three "C's"**:
1. **Capture speech** authentically (overlaps, fillers `er`/`erm`, false starts `Au-Au-August`, pauses `<.>`, never "correcting" learner grammar).
2. **Consistent** rules across every transcriber and file.
3. **Comparable** conventions aligned with reference corpora (BNC2014, LINDSEI, CHILDES).

*Quick Guidelines Highlights:* Speaker turns (`E:`, `S:`), timestamps every 10th line (`0:03:43.4`), short/long pauses (`<.>`, `<pause=20>`), non-verbal tags (`<laugh>`), anonymization (`<name>` / `<anon type="name"/>`), `?` only for complete questions (no `.` or `,`), and post-processing into XML + CLAWS POS tags:

```xml
<text id="6_CH_1" task="conversation" proficiency="B2">
  <u who="6_CH_1_S" role="student">
    I_PNP 'm_VBB fine_AJ0 thank_VVB you_PNP
    <pause length="short" />
    how_AVQ are_VBB you_PNP ?_PUN
  </u>
</text>
```

### Stage 3 — Annotation: Learner Errors & Automatic Semantic Tagging

- **Guangwai-Lancaster Chinese Learner Corpus (1.2M words, 1,492 L2 speakers, 107 countries):** Uses a 2D XML error scheme crossing **4 Error Types** (*Omission*, *Incorrect inclusion*, *Linguistic anomaly*, *Wrong order*) with **5 Levels** (*Orthography* `<orth>`, *Punctuation* `<punct>`, *Lexico-Grammar* `<oms>/<incl>/<errf>/<wo>`, *Collocation* `<col=target>`, *Meaning* `<meaning>`).
- **Automatic POS & Semantic Tagging (Prof. Paul Rayson, UCREL):**
  - **[CLAWS](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fclaws%2F) (POS tagging):** A simple most-frequent-tag baseline gets ~90% accuracy; adding probabilistic tag transitions + context rules pushes CLAWS to **~97%**.
  - **[USAS](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fusas%2F) & `PyMUSAS` (Semantic tagging):** Built on top of POS tags, USAS maps words and **~19,000 multi-word expressions (MWEs)** (which make up ~16% of English running text, e.g., `next year` → `T1.1.3` Future) into **21 major semantic domains** (`A`–`Z`, 232 sub-tags) at **~91–92% accuracy**. Available in Python via `pip install pymusas` and extended to 12+ languages (including Finnish with a compound splitter).
  - **[Wmatrix](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fwmatrix%2F):** Computes **key semantic domains** (not just single words), used in healthcare metaphor studies, legacy software documentation gisting, open-ended survey analysis, and online child protection (**94% accuracy** detecting adult vs. child "frequency fingerprints").

## 3. Modest XML for Beginners (Dr. Andrew Hardie)

Keep four terms distinct: **Encoding** (making text digital/UTF-8), **Markup** (structural features like `<p>`, `<s>`, `<pb/>`), **Annotation** (linguistic tags like POS/semantics), and **Metadata** (data about the text, stored in a `<header>` or database).

### Seven Rules of Well-Formed XML

1. **Perfect nesting:** `<p><s>Hi.</s></p>` is valid; `<p><s>Hi.</p></s>` breaks parsers.
2. **Close every tag:** Region tags close (`<p>...</p>`); point tags self-close (`<pb n="12"/>`).
3. **One root element:** Wrap the whole file in one outer tag (e.g., `<text>...</text>`).
4. **Whitespace is ignored:** Never rely on blank lines alone for paragraphs.
5. **Straight-quoted attributes:** Always `who="SP001"`, never curly quotes.
6. **Optional header & comments:** `<?xml version="1.0" encoding="UTF-8"?>` and `<!-- comment -->`.
7. **Escape special characters:** Always replace `<` (`&lt;`), `>` (`&gt;`), and `&` (`&amp;`) in text (and `"` / `'` inside attributes).

*(Opening an `.xml` file in a browser checks **well-formedness**; checking against a **DTD/Schema** checks **validity**—like catching a `<p>` illegally placed inside an `<s>`.)*

### Three Classic XML Pitfalls to Avoid

1. **Don't repeat attributes or use subscripts** (`func1="..." func2="..."`); use child point tags (`<func name="greeting"/>`).
2. **Don't repeat speaker demographics on every line**; store `<u who="SP001">` inline and link `SP001` to a metadata table.
3. **Never leave unescaped `<` or `&` in plain text:** Even `(p < 0.05)` can trick XML-aware tools like CLAWS/CWB into thinking `< 0.05` is an unclosed tag!

## 4. Hands-On Lab: Building Your Own Corpus in `#LancsBox X`

### Five Golden Tips for DIY Corpora

1. **Start with design:** Define your topic and inclusion/exclusion rules first.
2. **Keep detailed notes:** Log URLs, dates, and exclusions for reproducibility.
3. **Save each text as a separate UTF-8 `.txt` file:** Dumping everything into one file destroys dispersion and per-text statistics!
4. **Clean your text:** Strip HTML menus, ads, and boilerplate; double-check spoken transcripts.
5. **Pick the right tool:** `#LancsBox X` handles automatic CLAWS7/USAS tagging and visualization out of the box.

### Worksheet 4 Walkthrough

1. **Manual Mini-Corpus:** Search Google using `site:` (no space), e.g., `"healthy lifestyle" site:guardian.co.uk`. Save 10–20 cleaned articles as separate UTF-8 `.txt` files.
2. **Upload & Tag (`My data`):** Import your folder into `#LancsBox X`, enable Grammatical + Semantic tagging, and check space tokens vs. grammar tokens (grammar tokens are higher because contractions like *don't* split into `do` + `n't`).
3. **Explore Per-Text Variation (`Text` tool):** Inspect token counts plus two length-safe lexical diversity metrics: **`MATTR50`** (Moving-Average TTR over 50-word windows) and **`MTLD`**. In the bubble graph, **circle size = file length** and **color = relative frequency** (blue → red); for huge corpora it samples 1,000 files by default and can be reordered by RF. Double-click any file to read it in full with inline POS/semantic tags.
4. **Automatic Web Corpus (`Web`):** Go to `add corpora > Web`, enter `https://en.wikipedia.org/wiki/Linguistics`, enable tagging, and explore `language` and `corpus linguistics` across `KWIC`, `Words`, `GraphColl`, and `Text`.

## 5. Perspectives from the Field (Spotlights & Interviews)

- **EMI Academic Writing Corpus (Dr. Dana Gablasova):** British Council project across 6 universities in Thailand (TU, PSU), China (XJTU, XJTLU), and Italy (UniMi, UniTo) building an English-Medium Instruction student writing toolkit.
- **Dr. Kearsy Cormier — [BSL Corpus Project](https://www.google.com/search?q=https%3A%2F%2Fbslcorpusproject.org%2F):** Video corpus of **249 Deaf signers** (~50,000–70,000 UK BSL users; ~95% born to hearing families, creating regional *"schoolects"*) across 8 UK regions and 4 tasks (conversation, narratives, interviews, lexical elicitation), annotated in **[ELAN](https://www.google.com/search?q=https%3A%2F%2Farchive.mpi.nl%2Ftla%2Felan)**. Documented **20+ distinct signs for *purple*** and feeds into sign-recognition and avatar tech.
- **Dr. Alistair Baron — [VARD 2](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fvard%2Fabout%2F) Spelling Normalization:** Historical texts (1500–1700) and social media (*pleeeeeease*) fragment word frequencies and break taggers. VARD 2 combines modified Soundex, contextual rules, and ML to normalize variants non-destructively in XML (`<reg orig="dayes">days</reg>`) across 1B+ words of **EEBO**.
  - *Precision vs. Recall Example:* If a 100-word text has **10** true variants and VARD flags **5** and fixes **4** correctly: **Precision** = $4/5 = 80\%$ (accuracy of fixes); **Recall** = $4/10 = 40\%$ (or $5/10 = 50\%$ detection recall).
- **Dr. Vaclav Brezina — Spoken Data Ethics & [BNC64](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F):** *"Build a corpus for yourself with others in mind."* Repurposed 64 balanced informal BNC speakers (32M/32F) into BNC64; stresses informed consent (never secret recording), snowball recruitment, and clear public communication (e.g., [CASS's blog response](https://www.google.com/search?q=https%3A%2F%2Fcass.lancs.ac.uk%2Fits-all-sex-and-celebrity-now-page-three-corpus-linguistics%2F) to tabloid spin on the New GSL).

## 6. Critical Evaluation Lab: Grading Three Student Corpus Essays

**Assignment Prompt:** *"What are the major differences between British and American English observed through BE06 and AmE06?"* (Two matched ~1M-word 2006 written corpora.)

| Criterion | Essay 1 *(Naïve)* | Essay 2 *(Data Dump)* | Essay 3 *(Best)* |
| :--- | :--- | :--- | :--- |
| **Clear intro/body/conclusion?** | Yes | Yes | Yes |
| **Clear argument?** | Flawed logic & informal tone | No argument in body | **Yes** |
| **Correct CL terminology?** | Yes | Yes | Yes |
| **Handles corpus data well?** | **No** (ignores concordances) | **No** (swaps labels; no analysis) | **Yes** (cleaned + categorized) |

### What Went Wrong vs. What Worked

- **Essay 1 (Least Successful):** Uses circular logic, cites no literature, and commits the cardinal sin of corpus linguistics—**never checking concordances**. It mistakes `cent` (from BrE **`per cent`**) for the US coin, mistakes `amp`/`apm` (an uncleaned **`&amp;`** XML entity!) for *Amplifier/Ampere*, and misreads MI tables without accounting for base frequency.
- **Essay 2 (No Interpretation):** Good literature review, but dumps a 50-row table in the main text, **accidentally swaps BE06 and AmE06 column labels**, leaves `amp`/`lt` unexplained, and misreads Log-Likelihood scores as an effect-size ranking (any $\text{LL} > 10.83$ is already $p < 0.001$).
- **Essay 3 (Best Essay):** Concise, grounded in Leech & Fallon (1992) and Baker (2009), **cleans `&amp;` and clarifies `(per)cent` and `u(.s.)`**, groups the top 100 content keywords into cultural themes, cites real concordances (`blacks`, `military`, `torture`), and shows healthy caution about small-corpus topic spikes (`breastfeeding`, `euthanasia`). *(Only minor critique: `BBC` is a proper noun and should be excluded from common nouns.)*

### Quick Self-Check Quiz (Essay Evaluation)

Match each description to **Essay 1**, **Essay 2**, **Essay 3**, **All of the above**, or **None of the above**:
1. Title is too general · 2. Well-structured (intro, body, conclusion) · 3. Uses CL terminology *incorrectly* · 4. Circular logic in intro · 5. Missing an aim/research question · 6. Aim is too ambitious · 7. No interpretation of results · 8. Confused British and American data · 9. Misinterprets keyword meanings · 10. Uninformative, tautological conclusion · 11. Conclusion is too long · 12. Fails to engage with literature · 13. Best essay · 14. Least successful essay.

&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Click to reveal Answer Key&lt;/strong&gt;&lt;/summary&gt;

1. **Essay 1** · 2. **All of the above** · 3. **None of the above** · 4. **Essay 1** · 5. **None of the above** · 6. **Essay 1** · 7. **Essay 2** · 8. **Essay 2** · 9. **Essay 1** · 10. **Essay 2** · 11. **None of the above** · 12. **Essay 1** · 13. **Essay 3** · 14. **Essay 1**

&lt;/details&gt;

## 7. Quick Glossary

| Term | Plain-English Definition |
| :--- | :--- |
| **Boilerplate** | Repetitive website clutter (menus, ads, footers) that must be stripped when building web corpora. |
| **MATTR50 / MTLD** | Lexical diversity metrics that stay reliable even when texts have different lengths. |
| **Modest XML** | Lightweight, well-formed XML (`<text>`, `<p>`, `<s>`, `<u>`) covering 99% of corpus markup needs. |
| **Precision / Recall** | Precision = % of system fixes that are right; Recall = % of all true variants the system found. |
| **USAS / `PyMUSAS`** | Lancaster's automatic semantic tagger grouping words and MWEs into 21 semantic domains. |
| **VARD 2** | Pre-processing tool that normalizes historical or noisy spelling variants while keeping original forms in XML. |

## 8. Further Reading & Useful Links

- **Tools & Corpora:** [USAS](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fusas%2F) | [CLAWS](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fclaws%2F) | [Wmatrix](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fwmatrix%2F) | [VARD 2](https://www.google.com/search?q=https%3A%2F%2Fucrel.lancs.ac.uk%2Fvard%2Fabout%2F) | [Guangwai-Lancaster CLC](https://www.google.com/search?q=https%3A%2F%2Fwww.sketchengine.eu%2Fguangwai-lancaster-chinese-learner-corpus%2F) | [BSL Corpus](https://www.google.com/search?q=https%3A%2F%2Fbslcorpusproject.org%2F) | [ELAN](https://www.google.com/search?q=https%3A%2F%2Farchive.mpi.nl%2Ftla%2Felan) | [BNC64](https://www.google.com/search?q=http%3A%2F%2Fcorpora.lancs.ac.uk%2Fbnc64%2F) | [TEI](https://www.google.com/search?q=http%3A%2F%2Fwww.tei-c.org)
- **Optional Deep-Dive Talks:** [Building a Corpus (Brezina)](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fbrezina-wk4%2Findex.htm) | [XML Markup (Hardie)](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Fhardie-wk4%2Findex.htm) | [Semantic Annotation (Rayson)](https://www.google.com/search?q=https%3A%2F%2Fwww.lancaster.ac.uk%2Fusers%2Fmoocs%2Fcorpus%2Fpeople%2Frayson-wk4%2Findex.htm)
- **Key Readings:** Brezina, Hawtin, & McEnery (2021), *Text & Talk*; Gablasova, Brezina, & McEnery (2019), *IJLCR*; Gablasova et al. (2024), *Research Methods in Applied Linguistics*; Baker (2009), *IJCL*; Baron & Rayson (2008), *VARD 2*; Rayson (2008), *IJCL*; Cormier et al. (2012), *LREC*.
