---
title: CUI JUNRUI — Data Science Portfolio
---

# CUI JUNRUI
### Data Science Portfolio · CISC7204, University of Macau

---

## About me

I am a student in the CISC7204 Data Science and Data Visualization course, working on the analysis
side of a team project. My interest is in the part of data work that is usually invisible in the
final chart: deciding what a number is a share **of**, and checking that every figure can be traced
back to a row in a source file.

## Technical skills

- **Python** — pandas for integration and reshaping, NumPy for computation
- **Data cleaning** — filtering, joining on multiple keys, auditing what a join drops
- **Exploratory analysis** — grouping, proportions, comparing distributions
- **Visualization** — matplotlib for static figures, plotly and Dash for interactive views
- **Documentation** — README, codebook, reproducibility instructions
- **Version control** — Git and GitHub

## Featured project

### Mapping the World's Languages: Where Linguistic Diversity and Endangerment Concentrate

**Research question**
How are the world's documented languages and their structural features distributed across
macro-areas, and where do endangered languages concentrate when the count is expressed as a share
of each area's own languages?

**What I did**
I wrote the indicator sheet that fixes one metric, one denominator and one effective sample for each
sub-question, and I verified every number in the figures and tables against the pipeline output.
During that check I found an artefact row in the WALS file (`81A-nan`) with no language id, which
would have inflated the word-order sample by one.

**Visualization**

![The 8,296 documented languages with a macro-area](images/fig1_world_languages.png)

*Figure 1 — Every documented language at its coordinate, coloured by macro-area.*

![Endangerment share by macro-area](images/fig3_endangerment_share.png)

*Figure 3 — Endangered share of each area's own documented languages.*

![Word-order distribution](images/fig2_word_order.png)

*Figure 2 — Word-order types across the 1,375 languages that carry a value (16.6% of the mapped set).*

**Key findings**
Of the 8,296 documented languages with a macro-area, 1,375 (16.6%) carry a WALS word-order value,
and 96.2% of those match a Glottolog record. On endangerment, the two ways of ranking disagree:

| Macro-area | Endangered share |
|---|---|
| South America | 55.6% (373 of 671) |
| North America | 43.5% (322 of 740) |
| Eurasia | 38.2% (750 of 1,965) |
| Australia | 25.2% (95 of 377) |
| Papunesia | 16.8% (371 of 2,207) |
| Africa | 12.7% (296 of 2,336) |

By raw count Eurasia looks worst; by share of its own languages, South America leads and Africa is
last. A count answers "where are most endangered languages"; a share answers "how much of this area
is at risk".

**Limitation**
No speaker-level data is used, so a language with twelve speakers and one with twelve thousand are
both counted as "endangered". The analysis cannot rank areas by how close individual languages are
to disappearing, and it makes no causal claim.

**Project status**
Complete. Pipeline, three figures, an interactive dashboard, and a 25-page report are in the
repository.

**Repository**
[cisc7204-language-project](https://github.com/CuiJunrui-um/cisc7204-language-project)

---

## Other work

- **Assignment 01** — pair project: importing, wrangling and exploratory analysis in pandas.
- **Assignment 02** — group project: visualization and Dash dashboards.

*(Replace this section with your own assignment repositories if you register them for the bonus.)*

---

## Contact

University of Macau · CISC7204 · 2026/2027 Semester 1
Student ID: MC652750
