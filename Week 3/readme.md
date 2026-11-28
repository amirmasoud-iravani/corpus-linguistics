# 📚 Corpus Linguistics: Method, Analysis, Interpretation (Week 3)

*Course delivered by Lancaster University (ESRC Centre for Corpus Approaches to Social Science — CASS)*

Welcome to the Week 3 repository module for **Corpus Linguistics**. This week transitions from foundational tools to applied, socially-motivated research, demonstrating how corpus linguistics integrates with **Critical Discourse Analysis (CDA)** and the wider social sciences. Through an in-depth ESRC-funded case study on how the UK press represents **Refugees, Asylum Seekers, and Immigrants (RASIM)** (1996–2005), alongside `#LancsBox` / `#LancsBox X` tutorials on frequency, dispersion, and keywords (complete with **Worksheet 3** solutions), a synthesis of diachronic media representations of **Muslims and Islam (1998–2009)** (*The 9/11 Effect*), and interviews with experts across Social Discourse, Accounting & Finance, and International Relations, we explore how quantitative patterns and qualitative close reading work hand in hand.

---

## 📑 Table of Contents

1. [Corpus-Based Discourse Analysis: Methodological Foundations & Analytical Toolkit](#-1-corpus-based-discourse-analysis-methodological-foundations--analytical-toolkit)
2. [Case Study: Refugees, Asylum Seekers, and Immigrants (RASIM) in the UK Press (1996–2005)](#-2-case-study-refugees-asylum-seekers-and-immigrants-rasim-in-the-uk-press-19962005)
   * [2.1 Corpus Building & Query Design (Tabloids vs. Broadsheets)](#21-corpus-building--query-design-tabloids-vs-broadsheets)
   * [2.2 Keywords & Discourse *Topoi* (Themes)](#22-keywords--discourse-topoi-themes)
   * [2.3 Collocates & Metaphors of Quantity and Plight (`refugees`)](#23-collocates--metaphors-of-quantity-and-plight-refugees)
   * [2.4 Key Clusters: `illegal` and Forced Discourse Equivalence (`and`)](#24-key-clusters-illegal-and-forced-discourse-equivalence-and)
   * [2.5 In Focus: The Cluster `POSE AS` and Newspaper Stance](#25-in-focus-the-cluster-pose-as-and-newspaper-stance)
   * [2.6 Direct Attribution vs. Indirect Framing: `suffocated` and `drowned`](#26-direct-attribution-vs-indirect-framing-suffocated-and-drowned)
   * [2.7 Case Study Conclusions](#27-case-study-conclusions)
3. [Practical Lab: Frequencies, Dispersion, and Keywords in `#LancsBox` (`Words` Tool)](#-3-practical-lab-frequencies-dispersion-and-keywords-in-lancsbox-words-tool)
   * [3.1 Word Units, Relative Frequency, and Dispersion Measures](#31-word-units-relative-frequency-and-dispersion-measures)
   * [3.2 Positive Keywords, Negative Keywords, and Lockwords](#32-positive-keywords-negative-keywords-and-lockwords)
   * [3.3 Step-by-Step Workflows in `#LancsBox` (`Words` Tool)](#33-step-by-step-workflows-in-lancsbox-words-tool)
   * [3.4 Worksheet 3 Summary & Solutions (BNC2014 v2.0)](#34-worksheet-3-summary--solutions-bnc2014-v20)
4. [Core Reading Synthesis: *The 9/11 Effect: Change Over Time* (1998–2009)](#-4-core-reading-synthesis-the-911-effect-change-over-time-19982009)
   * [4.1 Story Volume Spikes & Diachronic `CONFLICT` Tokens](#41-story-volume-spikes--diachronic-conflict-tokens)
   * [4.2 Shifting Keywords Across Twelve Years](#42-shifting-keywords-across-twelve-years)
   * [4.3 `Muslim` vs. `Islamic`: Personalization & Changing R1 Collocates](#43-muslim-vs-islamic-personalization--changing-r1-collocates)
5. [Expert Conversations: Corpus Applications Across Disciplines](#-5-expert-conversations-corpus-applications-across-disciplines)
   * [5.1 Prof. Paul Baker: Corpus-Assisted Critical Discourse Analysis, Researcher Bias & Public Engagement](#51-in-conversation-with-prof-paul-baker-corpus-assisted-critical-discourse-analysis-researcher-bias--public-engagement)
   * [5.2 Prof. Steve Young: Corpus Methods in Accounting & Financial Narratives](#52-in-conversation-with-prof-steve-young-corpus-methods-in-accounting--financial-narratives)
   * [5.3 Dr. Basil Germond: Corpus Approaches to International Relations & Maritime Security](#53-in-conversation-with-dr-basil-germond-corpus-approaches-to-international-relations--maritime-security)
6. [References & Resources](#-6-references--resources)

---

## 🔍 1. Corpus-Based Discourse Analysis: Methodological Foundations & Analytical Toolkit

*Based on Lecture 3.3 & Handout (`3.3_lecture_slides - handout.pdf`) by Prof. Tony McEnery*

Combining **Corpus Linguistics** with **Critical Discourse Analysis (CDA)** allows researchers to examine ideological patterns across tens or hundreds of millions of words without cherry-picking isolated texts (Baker, 2006).

* **Core Characteristics of the Corpus-Based Approach:**
  * Large amounts of authentic data (tens or hundreds of millions of words across thousands of texts to reveal the "big picture").
  * Systematic frequency manipulation (moving beyond raw counts to normalized frequencies, collocations, and keyness).
  * Pattern hunting across systematic co-occurrences to explore how meaning is constructed in context.
  * Annotation and thematic/grammatical grouping of words.
  * Quantification and statistical significance testing to measure *how many*, *where*, and whether differences are statistically reliable.
* **Bridging Quantitative and Qualitative Analysis (Triangulation):**
  * Corpus linguistics does not reject qualitative analysis; instead, it enables **triangulation**—rapidly gisting text **"aboutness"** while still allowing **qualitative close reading** of large numbers of instances via **concordance lines**.
* **Four Core Analytical Concepts:**
  1. **Keyword / Key Cluster:** A single word or multi-word sequence (e.g., 2- or 3-word cluster) occurring with statistically unusual frequency in a target corpus compared against a reference corpus (accounting for corpus sizes).
  2. **Collocation:** The statistically significant co-occurrence of two words above chance within a specified span.
  3. **Semantic Prosody:** *"The consistent aura of meaning with which a form is imbued by its collocates"* (Louw, 1993: 157).
  4. **Discourse Prosody:** *"A feature which extends over more than one unit in a linear string"* (Stubbs, 2001: 111–112), communicating speaker/writer attitude across discourse.

---

## 📰 2. Case Study: Refugees, Asylum Seekers, and Immigrants (RASIM) in the UK Press (1996–2005)

*Based on Lectures 3.3, 3.4, 3.5, 3.6, & 3.7 (Transcripts & Slide Handouts) by Prof. Tony McEnery (ESRC-Funded Project)*

Throughout this case study, the acronym **RASIM** refers collectively to **R**efugees, **A**sylum **S**eekers, **I**mmigrants, and **M**igrants, because UK press reporting routinely conflates these legally distinct categories and imbues them with shared negative discourse prosodies.

### 2.1 Corpus Building & Query Design (Tabloids vs. Broadsheets)

To build a representative corpus of UK newspaper coverage from **1996 to 2005** (a decade of intense public and political debate over immigration in the UK), articles were extracted from **LexisNexis** / **Factiva** using a two-step empirical process:
1. **Pilot Corpus Keyword Extraction:** Collected a pilot corpus with basic terms (`refugee`, `asylum seeker`) and compared it against a general English reference corpus (e.g., BNC Sampler) to identify "aboutness" keywords.
2. **Concordance Verification & Exclusion:** Inspected concordance lines to include relevant morphological variants and exclude "false friends" (such as Spanish football club *Deportivo* or the noun *deportment* when searching `deport*`).

**Final Database Query:**
```text
refugee* OR asylum OR deport* OR immigr* OR emigr* OR migrant*
OR "illegal alien" OR "illegal entry" OR "leave to remain"
AND NOT deportivo AND NOT deportment
```

**Corpus Architecture (Tabloids vs. Broadsheets):**

| Metric / Titles | Tabloids (Populist Press) | Broadsheets (Quality Press) |
| :--- | :--- | :--- |
| **Total Articles** | **$50,476$** ($>50,000$) | **$100,242$** ($\approx 100,000$) |
| **Total Words** | **$29,883,001$** ($\approx 29\text{–}30\text{M}$) | **$87,001,072$** ($\approx 87\text{M}$) |
| **Newspapers Included** | *Express*, *Daily Mail* (+ *Mail on Sunday*), *Daily Mirror* (+ *Sunday Mirror*), *People*, *Star*, *Sun* | *Business*, *Guardian* (+ *Observer*), *Independent* (+ *Independent on Sunday*), *Telegraph* (+ *Sunday Telegraph*), *Times* (+ *Sunday Times*) |

> 💡 **Methodological Note on Corpus Size:** The fact that the broadsheet subcorpus has nearly three times as many words ($\approx 87\text{M}$ vs. $\approx 29\text{–}30\text{M}$) does **not** mean broadsheets were more obsessed with RASIM; broadsheet articles are simply much longer on average than tabloid articles. Cross-corpus comparisons therefore rely on **normalized frequencies (per million words)** and statistical significance tests.

---

### 2.2 Keywords & Discourse *Topoi* (Themes)

In Critical Discourse Analysis (CDA), a **topos** (plural: **topoi**) is a recurrent theme or argumentation warrant in discourse (Reisigl & Wodak, 2001). Using an ultra-strict statistical significance threshold (**$p < 1 / 100\text{ billion}$**, or $p < 10^{-11}$), keywords distinguishing Tabloids from Broadsheets were grouped into thematic *topoi*:

| Topos / Theme | Tabloid Keywords *(More frequent in Tabloids)* | Broadsheet Keywords *(More frequent in Broadsheets)* |
| :--- | :--- | :--- |
| **1. Query / Group Terms** | `emigrated, emigrating, immigrant, immigrants, immigration, migrants, refugee, refugees` | `claimant, emigre, emigres, foreign` |
| **2. Entry** *(General, Mode, Place/Route, Legality)* | `arrivals, arrive, arrived, arriving, passengers`; `eurostar, ferries, ferry, container, train(s), truck(s), trucker(s), lorries, lorry`; `calais, channel, chunnel, dover, eurotunnel, heathrow, tunnel`; `passport(s), smuggle(d/ing), sneak(ed/ing), stowaway(s)` | *(None — Entry keywords are overwhelmingly tabloid-driven)* |
| **3. Number (Quantity)** | `flood, flooding, hundreds, influx, number, numbers, rocketed, swamped, thousands` | `dozens` |
| **4. Abuse** | `abuse(d/ing), bride(s), cheat(s/ing), marriage(s), married, marry(ing), racket(eers), scam(s), wedding(s)` | *(None)* |
| **5. Cost & Finances** | **'Their' side:** `benefit(s), handout(s), job(s), scroungers, spongers`<br>**'Our' side:** `cost(ing), expense, jobless, rocketed, strain, taxes, taxpayer(s)` | *(None)* |
| **6. Threat** *(Crime & Terrorism)* | **Crime:** `crime, criminal(s), cronies, crooks, gang(s), gangmasters, gangsters, murder(ed/er/ers/ing)`<br>**Terrorism:** `antiterrorism, antiterrorist, anthrax, extremists, fanatic(s), fanatical` | *(None)* |
| **7. Residence, Legality, System & Unwelcome** | `citizenship, claim(s/ed/ing/ants), permit(s)`; `bogus, failed, fake, false, genuine, illegal(ly/s), legal(ly), posing`; `crisis, laws, lax, loophole, mockery`; `boot(ed), crack(down), deport(ation/ed/ing), kick(ed), leave` | `authentic, legitimacy` *(under Legality)* |
| **8. Plight** *(The ONLY theme led by Broadsheets)* | `desperate(ly), devastated, devastating, horrific, horrified, horror, misery, tragedy, tragic(ally), victim(s)` | `airstrikes, ceasefire, conflict(s), coup, displaced, dissident(s), earthquake, exile(s), genocide, holocaust, insurgency, massacres, militants, military, militia(s/men), nationalism, nationalist, occupation, occupied, rebel(s), sanctions, survivors` |

**Key Insight:** Tabloids dominate almost all negative and administrative *topoi* (Entry, Number, Cost, Abuse, Residence, Threat). **Plight** is the only theme shared evenly—and where Broadsheets contribute more distinct keywords—though Tabloids frame plight through sensationalist emotion while Broadsheets frame it through geopolitical conflict.

---

### 2.3 Collocates & Metaphors of Quantity and Plight (`refugees`)

Examining statistically significant collocates of `refugee(s)` ($p < 1/100\text{ billion}$) reveals two dominant semantic domains shared across both newspaper types:

1. **Quantity & Water/Animal Metaphors** (*convoy, flock/ed/ing, flood/ed/ing, freight, herded, load, million, numbering, overcrowded, pour/ed/ing, stormed, stream/ed/ing, swamp/ing, swarmed, swells*):
   * *Word forms:* **Tabloids only: $10$** (`convoy, flock, flocking, herded, overcrowded, storm, stream, swamp, swamping, swarmed`) | **Broadsheets only: $8$** (`flocked, flooded, freight, load, million, numbering, streamed, swells`) | **Both: $6$** (Headwords: `T:6`, `B:5`, `B+T:4`). Both press types heavily collectivize refugees via natural-disaster water metaphors (*flood, stream, swamp*) and animal/cargo metaphors (*flock, herded, swarmed, freight*).
2. **Plight** (*bombed, brutality, carnage, cleansed, crammed, despair, desperate, destitute, devastated, dispersed, displaced, drowned, evicted, exhausted, fled/flee/fleeing, forced/forcibly, freeze/ing, herded, holed, homeless, horrific, hunger/hungry, huddled, massacred, ordeal, persecution, plight, plucked, ravaged, scattered, scramble, shelled, shelter/ed/ing, slaughter/ed, squalid/squalor, squeezed, starvation/starved/ing, stranded, suffer/ing, suffocated, torn, tragic, trapped, vanished, weep*):
   * *Word forms:* **Tabloids only: $24$** | **Broadsheets only: $19$** | **Both: $19$** (Headwords: `T:18`, `B:14`, `B+T:16`).

---

### 2.4 Key Clusters: `illegal` and Forced Discourse Equivalence (`and`)

Right-sorting all concordance lines of `illegal` (including modifying adjectives of origin, ethnicity, race, age, religion, or work) reveals six thematic cluster groups:
* **Illegal entry:** *arrivals, crossing(s), entrant(s), entry/entries, stowaways*
* **Illegal residence:** *alien(s), asylum seeker(s), ADJ+asylum seeker(s), emigrants, emigration, foreigners, immigrant(s), ADJ+immigrant(s), immigration, immigrant population, ADJ+migrant(s), migrant(s), migration, overstayer(s), refugee(s), ADJ+refugee(s), residence, residents*
* **Illegal means:** *documents, marriages, passport(s)*
* **Illegal work:** *economic migrants/migration, employment, job, labour(ers), migrant labour, work, worker(s), workforce, working, foreign/immigrant/migrant workers*
* **Miscellaneous problems:** *immigration crisis, immigrant/immigration problem, immigration/immigrant racket(s), immigration reform*
* **Coordinated `and` clusters (Forcing Ideological Equivalence):** Phrases such as **`illegal immigration and crime`**, **`illegal immigrants and criminals`**, **`illegal immigration and fraud`**, **`illegal immigration and smuggling`**, **`illegal immigrants and terrorists`**, and **`illegal immigration and terrorism`** use `and` to bracket immigration together with criminality and terrorism—forcing a **discourse equivalence** (conjunction of discourses) that primes readers to treat them as part of the same threat.

| Cluster Category | Tabloids (per million words) | Broadsheets (per million words) |
| :--- | :---: | :---: |
| **`illegal` [TOTAL]** | **$457.10$** | **$180.31$** |
| **`illegal residence`** *(Key differentiator)* | **$325.40$** | **$121.18$** |
| **`illegal work`** | $18.98$ | $8.85$ |
| **`illegal entry`** | $11.91$ | $7.62$ |
| **`illegal means`** | $0.57$ | $0.10$ |

---

### 2.5 In Focus: The Cluster `POSE AS` and Newspaper Stance

Analyzing concordances of **`POSE AS`** within $\pm 25$ words of RASIM terms shows that tabloids use `POSE AS` **$3\times$ more frequently** than broadsheets overall ($24.19$ vs. $8.66\text{ pmw}$), and **$8\times$ more frequently** in relation to RASIM ($7.16$ vs. $0.89\text{ pmw}$):

```text
Pattern 1: [X] POSE AS [RASIM] to gain entry
  └── X = beggars, criminals, crooks, fanatics, foreigners, gangs, militants, spies, terrorists
  └── Presented as taken-for-granted fact supporting tougher measures:
        • Tabloids: 51.4% negative stance (0% challenging/alternative view)
        • Broadsheets: 58.9% negative stance, BUT 11.5% report a view challenging tough measures / neutral-positive to RASIM.

Pattern 2: [X] POSE AS [RASIM] to expose problems with the asylum system
  └── X = police, undercover reporters (e.g., BBC Five Live, Sunday Times, The People)
  └── Positive stance toward undercover stings / tougher border controls:
        • Tabloids: 22.9% of instances
        • Broadsheets: 16.7% of instances

Pattern 3: [RASIM] POSE AS [X] to exploit the system or citizens
  └── X = artists, athletes, doctors, EU citizens, nurses, scientists, sports fans, students, taxi drivers, tourists, workers
  └── Negative stance toward RASIM deception:
        • Tabloids: 23.4% of instances (e.g., Daily Star claims of bogus nurses)
        • Broadsheets: 0% (No negative-stance instances found)

Pattern 4: [Criminals] POSE AS [X] to exploit or harm RASIM
  └── X = aid workers, UN peacekeepers (e.g., Srebrenica war crimes reporting)
  └── Minor pattern in Tabloids (1.9% of instances); 0% negative stance in Broadsheets.
```

---

### 2.6 Direct Attribution vs. Indirect Framing: `suffocated` and `drowned`

When reporting transit tragedies—such as the June 2000 Dover tragedy where 58 Chinese migrants suffocated in a lorry trailer or the Morecambe Bay cockle-pickers who drowned—reporters framed illegality either **directly** or **indirectly**:

1. **Direct Attribution:** Modifying victims directly with `illegal` (*"58 illegal immigrants from China suffocated"*) or dehumanizing phrases like `illegal cargo` (*"killing 58 Chinese immigrants... illegal cargo"*).
2. **Indirect Framing:** Situating the deaths inside broader discussions of `suspected asylum seekers`, `sneaking across perilous straits`, `smuggling`, `trafficking`, `illegal entry`, or lax immigration laws.

| Framing Type | Target Word | Tabloids (%) | Broadsheets (%) | Observed Tendency |
| :--- | :--- | :---: | :---: | :--- |
| **Direct Attribution** | `suffocated` | $28.3\%$ | $19.6\%$ | Proportionately higher in **Tabloids** |
| **Direct Attribution** | `drowned` | $36.2\%$ | $23.3\%$ | Proportionately higher in **Tabloids** |
| **Indirect Framing** | `suffocated` | $17.5\%$ | $26.2\%$ | Proportionately higher in **Broadsheets** |
| **Indirect Framing** | `drowned` | $17.2\%$ | $15.8\%$ | Broadly similar |
| **TOTAL Negative / Illegal Framing** | `suffocated` / `drowned` | **$45.8\%$** / **$53.4\%$** | **$45.8\%$** / **$39.0\%$** | No statistically significant difference in combined totals |

* **Interpretation:** While Tabloids lean toward *direct* attribution and Broadsheets toward *indirect* framing (without a statistically significant difference in overall negative framing), both sectors project a humane face while implying that participation in an illegal act made victims partly responsible for their fate.

---

### 2.7 Case Study Conclusions

1. **Collapsed Distinctions (RASIM):** Despite distinct dictionary/legal definitions, *refugees*, *asylum seekers*, and *immigrants* share heavily overlapping phraseology and negative discourse prosodies in the UK press.
2. **Differences of Degree vs. Absolutes:** Most differences between Tabloids and Broadsheets are matters of degree, alongside absolute divergences (e.g., only Broadsheets give space to counter-arguments in `POSE AS`; only Tabloids use `[RASIM] POSE AS [Workers/Students]` negatively).
3. **Granularity Matters:** Grouping papers into "Tabloids" vs. "Broadsheets" is a starting point; individual titles within each group vary and warrant closer inspection.
4. **Macro-to-Micro Workflow:** Effective corpus-based discourse analysis continually oscillates between automated metrics and close qualitative reading of concordance lines.

---

## 💻 3. Practical Lab: Frequencies, Dispersion, and Keywords in `#LancsBox` (`Words` Tool)

*Based on Lectures 3.9, 3.10, Tutorials 3.9 & 3.10, & Handout (`3.9_LancsBox3.0_frequency_dispersion_keywords - handout.pdf`)*

### 3.1 Word Units, Relative Frequency, and Dispersion Measures

* **Four Definitions of a "Word" in Corpus Linguistics:**
  1. **Token (Running Word):** Every individual occurrence of a word form in a text/corpus.
  2. **Type:** Each unique orthographic word form (`word lowercase` vs. `word case-sensitive`).
  3. **Lemma:** All inflected forms sharing one stem and word class (e.g., `go_V` subsumes *go, goes, went, going, gone*).
  4. **Lexeme:** A lemma paired with a specific **USAS semantic tag** to disambiguate polysemous senses.
* **Absolute vs. Relative (Normalized) Frequency:**
  * **Absolute Frequency ($f$):** Raw hit count in the corpus.
  * **Relative Frequency ($rf$):** Normalized to a standard basis (e.g., $10,000$ words in `#LancsBox` tutorials; $1,000,000$ words by default in `#LancsBox X`):

$$\text{Relative Frequency} = \left( \frac{\text{Absolute Frequency}}{\text{Total Tokens in Corpus}} \right) \times \text{Basis for Normalisation}$$

  * *Example (`of` in BNC):* $\text{rf}_{\text{per } 10\text{k}} = \left(\frac{3,049,564}{98,542,825}\right) \times 10,000 = 309.46\text{ per }10,000\text{ words}$ (following a steep **Zipfian distribution**).
* **Dispersion Measures (Quantifying Evenness Across Texts/Sections):**
  * A high raw count can be misleading if concentrated in a single text (e.g., $10$ times in Section 1, $12$ in Section 5, $0$ in Section 4).
  * `#LancsBox` computes **Range** (number and `%` of texts), **Average Reduced Frequency (ARF)** (discounting tightly clustered hits), **Standard Deviation (SD)**, **Coefficient of Variation (CV)**, **Juilland's $D$**, and **Deviation of Proportions (DP)** (where **$0$ = perfectly even dispersion** and **$1$ = extremely uneven dispersion**).

---

### 3.2 Positive Keywords, Negative Keywords, and Lockwords

Comparing a **Corpus of Interest ($C$)** against a **Reference Corpus ($R$)** sorts items into three categories:

```text
   [ Corpus C (Target) ]                 [ Corpus R (Reference) ]
            │                                       │
            ├── 📈 More frequent in C than R  ➔  POSITIVE KEYWORDS (Typical of C)
            ├── ⚖️ Comparable in C and R     ➔  LOCKWORDS         (Stable across both)
            └── 📉 Less frequent in C than R  ➔  NEGATIVE KEYWORDS (Underrepresented in C)
```

* *Example (Academic Writing vs. General English):* Positive keywords include content words (`figure`, `different`, `data`, `social`, `model`) and grammatical/discourse markers (`this`, `however`, `is`, `due`, `also`, `order`, `therefore`).

---

### 3.3 Step-by-Step Workflows in `#LancsBox` (`Words` Tool)

#### Workflow A: Sub-Corpora, Hover KWIC & Dispersion Filtering
1. Open the **Words** tool (e.g., *BNC 2014 v2*, $858,450$ items) and choose a sub-corpus (`Academic Prose` $\rightarrow$ top word `the`; `Informal Speech` $\rightarrow$ top word `I`, $59,247$ items).
2. Hover over any row for an instant **KWIC** preview.
3. Filter `Range %` from `10` to `100` in *Informal Speech* to isolate core conversational items occurring in $\ge 10\%$ of texts (just over $2,000$ items).

#### Workflow B: Unit Selection & Extracting Core Academic Verbs
1. Switch the **Unit Selector** (`Word lowercase`, `Word case-sensitive`, `Word class`, `POS`, `Headword`, `Semantic tag`, `Lemma`, or `Lexeme`).
2. To find core academic verbs: select **Academic** $\rightarrow$ choose **Lemma** ($335,019$ lemmas) $\rightarrow$ filter `Term` by `_V` ($17,785$ verb lemmas) $\rightarrow$ filter `Range %` to `10–100` $\rightarrow$ narrows to **$550$ core academic verbs** (e.g., *calculate, write, establish, play, reveal, seek, carry, address, refer, highlight, begin, continue, estimate*).

#### Workflow C: Custom Sub-Corpus & Keyword Statistics
1. Click **New Subcorpus** $\rightarrow$ select `Genre: E-language` and `Subgenre: Email` $\rightarrow$ **OK** ($56,000\text{ words}$).
2. With `Word (lowercase)` selected, click **Keywords** and set `E-language` as the **Reference Corpus**.
3. Compare available keyword statistics: **Simple Maths Parameter** *(default sort)*, **Log-likelihood**, **Percentage Difference (%DIFF)**, and **Log Ratio** (copyable via `Ctrl+C` / `Cmd+C`).
4. Resulting email keywords include salutations, sign-offs, scheduling terms, and metadata (`hi`, `wishes`, `email`, `regards`, personal names, `carers`, `corpus`, `dear`, `shall`, `Wednesday`, dates, places).

---

### 3.4 Worksheet 3 Summary & Solutions (BNC2014 v2.0)

*Based on Documents 3.11 & 3.12 (`Worksheet 3.pdf` & `Worksheet 3 - Answers.pdf`)*

#### Task 1: Wordlist & Zipfian Frequency Tiers (`word lowercase`, Whole BNC2014)
* **Total unique types:** **$858,450$** | **Most frequent word:** **`the`**
* **Frequency Tiers:** $\ge 1,000$: **$7,333$** types | $\ge 100$: **$32,672$** types | $\ge 10$: **$120,571$** types | $= 1$ (*Hapax legomena*): **$488,054$** types ($>56\%$ of all unique types occur only once).

#### Task 2: Dispersion (`Range %` and `DP` in BNC2014)
* **Top 5 Most Widely Dispersed Words (`Range %`):** `the` ($99.15\%$), `to` ($97.05\%$), `a` ($96.78\%$), `and` ($96.57\%$), `of` ($95.85\%$).
* **Content Word Dispersion Comparison:**

| Word | Text Range (`Range %`) | Deviation of Proportions (`DP`: $0 = \text{even}$, $1 = \text{uneven}$) |
| :--- | :---: | :---: |
| `think` | **$22.65\%$** | **$0.52$** *(Most evenly dispersed of the five)* |
| `research` | $8.86\%$ | $0.77$ |
| `february` | $5.11\%$ | $0.88$ |
| `cake` | $1.74\%$ | $0.88$ |
| `hitherto` | **$0.31\%$** | **$0.98$** *(Extremely uneven / specialized)* |

#### Task 3: Top 5 Word Classes, POS Tags, Semantic Tags & Lemmas
* **Top 5 Word Classes:** `SUBST` (nouns), `VERB`, `PREP`, `ADJ`, `PRON`
* **Top 5 CLAWS7 POS Tags:** `NN1` (singular common noun), `JJ` (general adjective), `AT` (article), `NN2` (plural common noun) *(plus prepositions)*
* **Top 5 USAS Semantic Tags:** `Z5` (grammatical bin), `Z8` (pronouns), `A3` (being/states), `Z99` (unmatched), `Z1` (personal names)
* **Top 5 Lemmas by Part of Speech:**
  * *Nouns (`_N`):* **`year`**, **`time`**, **`people`**, **`thing`**, **`way`** (core framing of time, human actors, and general entities/processes across speech and writing).
  * *Verbs (`_V`):* **`be`**, **`have`**, **`do`**, **`say`**, **`will`**
  * *Adjectives (`_J`):* **`good`**, **`new`**, **`other`**, **`great`**, **`high`**

#### Task 4: Keyword Analysis — SMS Messages vs. All `elanguage`
* **SMS Subcorpus Size:** **$228\text{k}$ words** (`Genre: elanguage`, `Subgenre: SMS messages`).
* **Top 10 SMS Keywords:** **`u`**, **`lol`**, **`haha`**, **`yeah`**, **`yep`**, **`ok`**, **`yeh`**, **`tho`**, **`av`**, **`oh`**.
* **#1 Keyword (`u` — *you*):** Occurs at **$4,727.86\text{ pmw}$** in SMS vs. **$302.56\text{ pmw}$** in general `elanguage` ($>15\times$ higher due to character-limit/typing economy).

---

## 📖 4. Core Reading Synthesis: *The 9/11 Effect: Change Over Time* (1998–2009)

*Based on Reading `chpt4-discourse-analysis.pdf`: Baker, P., Gabrielatos, C., & McEnery, T. (2013), Chapter 4 ("The 9/11 effect: change over time"), pp. 94–122.*

Analyzing a **$143\text{-million-word}$ corpus** of UK national newspapers mentioning Muslims or Islam from **January 1998 to December 2009** (12 annual subcorpora), the authors trace how geopolitical shocks reshaped British media discourse.

### 4.1 Story Volume Spikes & Diachronic `CONFLICT` Tokens

* **Article Volume & Event Spikes:** After declining prior to September 2001 (following a late-1998 Balkans peak), **9/11 (September 2001)** triggered a massive monthly spike ($\approx 325$ articles/month/paper) and permanently **"ratcheted up"** baseline coverage—after subsequent spikes (**2003 Iraq invasion**, **2004 Madrid bombings**, **7/7 London bombings in 2005**, **2006 Danish Muhammad cartoons & Jack Straw's veiling debate**, and **2007 Somalia war**), volume never returned to pre-9/11 levels, peaking annually in **2006** ($\approx 24,500$ articles) before declining through 2009.
* **Dual Measurement of `CONFLICT` Tokens:** Because broadsheet articles are $\approx 80\%$ longer than tabloid articles, the authors measured `CONFLICT` semantic tokens both as a **percentage of total annual words** (broadsheet-weighted) and as **average `CONFLICT` tokens per article** (tabloid-weighted). Both metrics surged by **$50\%$ in 2001**, remained highest across **2001–2004** (peaking in 2003), and stayed at least $20\%$ above 2000 levels throughout the decade across the **entire UK press**.

---

### 4.2 Shifting Keywords Across Twelve Years

| Thematic Keyword Group | Diachronic Trajectory (1998–2009) | Key Analytical Findings |
| :--- | :--- | :--- |
| **Nationalities** | `Yugoslav` (1998–2002) $\rightarrow$ `Arab, Saudi, Afghanis, foreign` (2000–2005) $\rightarrow$ `British, Briton(s)` (2005–2009) | Shift from international conflicts abroad (1998–2004) to a domestic focus on **British Muslims** post-7/7 (2005–2009). |
| **Terrorism** | `hijack/ed/ers/ing` (2001–2002), `Osama, terror, terrorist(s)` (2001–2007) $\rightarrow$ `counterterrorism` (2007, 2009) | Explicit terror keywords peak in 2001–2002 and decline by 2008–2009, giving way to *counterterrorism*. |
| **Immigration** | `refugees` (1999–2001) $\rightarrow$ `asylum seekers` (2000–2005) $\rightarrow$ `immigration` (2002, 2005–2007) $\rightarrow$ `migration` (2006–2009) | Sequential shift from humanitarian *refugees* to *bogus asylum seekers*, *illegal immigration*, and *economic migration* (*"Muslim immigrants"* never occurs, yet tabloids pair *"illegal immigration"* with *"Muslim extremists"*). |
| **Hate & Tolerance** | Absent (1998–2000) $\rightarrow$ `Islamophobia` (2004–2006), `multiculturalism` (2005–2008), `discrimination` (2006–2009) | **$62$ of $69$** collocations of `intolerant` + `Islam` portray **Islam itself as intolerant**; in $100$ random hits of `Islamophobia`, **$33\%$ use scare quotes or sarcasm** to dispute its existence. |
| **Sexuality & Gender** | Present (1998–2000) $\rightarrow$ **Disappears (2001–2005)** $\rightarrow$ Resurfaces with `homophobia` (2006–2009) | Mirror image of Terrorism (backgrounded 2001–2005). In 2000, gay people and Muslims often appeared together as oppressed minorities; by 2009, **$35/106$** hits portray Muslims as homophobic, letting right-leaning papers attack Islam while ignoring their own homophobic reporting. |
| **Veiling & Extremism** | Veiling peaks in **2006** (`niqab, veil, burqa`); Extremism shifts chronologically: `hardliners` (1998) $\rightarrow$ `fanaticism` (2001) $\rightarrow$ `militants` (2002–2006) $\rightarrow$ `radicals` (2004–2008) $\rightarrow$ `extremism` (2005–2009) | Reflects event-driven spikes (Jack Straw's 2006 veil column) alongside lexical replacement over time. |

---

### 4.3 `Muslim` vs. `Islamic`: Personalization & Changing R1 Collocates

* **Personalization Trend:** From 1998 to 2001, abstract references to `Islam(ic)` outnumbered `Muslim(s)`. Between 2003 and 2006, this reversed—by 2006, `Muslim(s)` appeared nearly **$2\times$ as often** as `Islam(ic)`, shifting coverage from an abstract religion to **people**.
* **Contrasting R1 Collocates:**
  * **`Muslim` ($126,913$ hits):** Top R1 collocates are collectivizing and leadership terms—**`community`** ($8,265$), **`world`** ($5,081$), **`council`**, **`women`**, **`leaders`**, **`countries`**, **`cleric`**, **`country`**, **`men`**, **`communities`**—plus event-driven terms like `Muslim convert` (linked in 2008 to terrorism, cruelty, alcoholism, and mental illness).
  * **`Islamic`:** Exhibits a **markedly more negative, militant discourse prosody** across every year—top R1 collocates are **`Jihad`**, **`militants`**, **`extremists`**, **`world`**, **`law`**, **`terrorists`**, **`state`**, **`Republic`**, **`fundamentalists`**, **`fundamentalism`**, and **`Islamic regime`** (an example of *convergence*, Hall et al., 1978, pairing two negatively loaded words for Taliban Afghanistan and post-election Iran).

---

## 🎙️ 5. Expert Conversations: Corpus Applications Across Disciplines

### 5.1 In Conversation with Prof. Paul Baker: Corpus-Assisted Critical Discourse Analysis, Researcher Bias & Public Engagement

*Based on Video 3.15 — Prof. Tony McEnery interviews Prof. Paul Baker (Lancaster University)*

* **From Qualitative Beginnings to Large-Scale Corpus CDA:** Started his PhD on **Polari** (gay slang) before adopting corpus tools to examine representations of gay men across vast newspaper archives, **Hansard** parliamentary debates (e.g., fox hunting, equalizing the age of consent), and magazines without cherry-picking.
* **Formulating Research Questions & Tool Trade-Offs:**
  * Combines broad/diachronic questions with **emergent questions** (e.g., strong collocates `men` and `women` for `Muslim` prompting a gender focus).
  * **Software Trade-Offs:** *WordSmith Tools* (powerful on large local files; paid/complex UI); *AntConc* (free, intuitive for $\approx 200\text{k}$-word corpora; slower on huge datasets); *Online interfaces like COHA* (fast historical access; no full-text viewing); *Sketch Engine* (paid; strong **Word Sketch** grammatical relations—Agent vs. Patient, *"who does what to whom"*).
* **Pitfalls, Reflexivity & External Context:**
  * Reading only $\pm 5$ windows without expanding to full paragraphs can miss negation or rebuttal; plain text omits visual/multimodal layout; keywords can induce a **"difference mindset"** that hides similarities (mitigated via multiple reference corpora and lockwords).
  * Corpus methods **reduce** cherry-picking bias rather than eliminating researcher subjectivity (choices of topic, cutoffs, and reporting). Explaining *why* requires external context—press regulation (**Press Complaints Commission [PCC]**), historical events (9/11), and social attitude surveys.
* **Public Engagement:** Collaborating with **ENGAGE** and presenting to the **All-Party Parliamentary Group on Islamophobia** at the UK Parliament highlighted the value of clear, concise visual summaries over jargon.

---

### 5.2 Prof. Steve Young: Corpus Methods in Accounting & Financial Narratives

*Based on Video 3.16 — Prof. Tony McEnery interviews Prof. Steve Young (Accounting & Finance, Lancaster University)*

* **Beyond Financial Statements:** Traditional accounting research focused on the final 20–30 pages of financial numbers, overlooking extensive front-end **narrative reporting**, CEO presentations, and **executive remuneration** disclosures where firms contextualize or "spin" performance.
* **Scaling Up & Parsing Unstructured PDFs:** Moving beyond manual coding of small samples ($\approx 200$ Chairman's Statements) that faced skepticism in US finance journals, Young partnered with **Prof. Paul Rayson** (Lancaster/UCREL) and **Prof. Martin Walker** (Manchester) within **CASS** to build automated software that parses the **Table of Contents** of unstructured UK corporate PDF annual reports, segments sections, and compares narrative framing against financial metrics across thousands of reports.

---

### 5.3 Dr. Basil Germond: Corpus Approaches to International Relations & Maritime Security

*Based on Video 3.17 — Prof. Tony McEnery interviews Dr. Basil Germond (Politics, Philosophy & Religion, Lancaster University)*

* **EU Maritime Security & Naval Discourse:** Examines how the **European Union** (European Commission, Council, agencies) and national defense ministries (UK, France, Germany) construct maritime threats (such as **piracy**) and normalize **external power projection** across document volumes too large for manual reading.
* **Challenging Academic Consensus:** Whereas IR literature treats the **"Comprehensive Approach to Security"** (blending civilian aid, diplomacy, and military force) as the EU's defining trademark, corpus analysis in CASS found it **strikingly absent** from EU maritime security and piracy texts—reframing IR hypotheses while giving **naval practitioners** empirical insight into threat framing and defense budget justifications.

---

## 📚 6. References & Resources

* **Baker, P. (2006).** *Using Corpora in Discourse Analysis*. Continuum (pp. 10–21, 175–183).
* **Baker, P., Gabrielatos, C., KhosraviNik, M., Krzyżanowski, M., McEnery, T., & Wodak, R. (2008).** *A useful methodological synergy? Combining critical discourse analysis and corpus linguistics to examine discourses of refugees and asylum seekers in the UK press*. Discourse & Society, 19(3), 273–306.
* **Baker, P., Gabrielatos, C., & McEnery, T. (2013).** *Discourse Analysis and Media Attitudes: The Representation of Islam in the British Press*. Cambridge University Press (Chapter 4, *"The 9/11 effect: change over time"*, pp. 94–122).
* **Brezina, V. (2018).** *Statistics in Corpus Linguistics: A Practical Guide*. Cambridge University Press.
* **Gabrielatos, C. (2007).** *Selecting query terms to build a specialised corpus from a restricted-access database*. ICAME Journal, 31, 5–43.
* **Gablasova, D., Brezina, V., & McEnery, T. (2017a).** *Exploring learner language through corpora: Comparing and interpreting corpus frequency information*. Language Learning, 67(S1), 130–154.
* **Germond, B., & McEnery, T. (2016).** *Corpus-based approaches to maritime security and international relations*. ESRC Centre for Corpus Approaches to Social Science (CASS), Lancaster University.
* **Hall, S., Critcher, C., Jefferson, T., Clarke, J., & Roberts, B. (1978).** *Policing the Crisis: Mugging, the State, and Law and Order*. Macmillan.
* **Louw, B. (1993).** *Irony in the text or insincerity in the writer? The diagnostic potential of semantic prosodies*. In M. Baker, G. Francis, & E. Tognini-Bonelli (Eds.), *Text and Technology* (pp. 157–176). John Benjamins.
* **Reisigl, M., & Wodak, R. (2001).** *Discourse and Discrimination: Rhetorics of Racism and Antisemitism*. Routledge.
* **Stubbs, M. (1995).** *Collocations and semantic profiles: On the cause of the trouble with quantitative studies*. Functions of Language, 2(1), 23–55.
* **Stubbs, M. (2001).** *Words and Phrases: Corpus Studies of Lexical Semantics*. Blackwell.
* **Wodak, R., & van Dijk, T. A. (Eds.). (2000).** *Racism at the Top: Parliamentary Discourses on Ethnic Issues in Six European States*. Drava.
* **Online Resources:** [#LancsBox](https://corpora.lancs.ac.uk/lancsbox/) | [UK Parliament Hansard](https://hansard.parliament.uk/) | [ESRC CASS](https://cass.lancs.ac.uk/)
