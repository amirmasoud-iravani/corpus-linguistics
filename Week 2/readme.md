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
