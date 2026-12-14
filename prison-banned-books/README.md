# The Missing Chapters: Book Bans in State Prisons

> *Behind every banned book is a question of power.*

A data story about which publications U.S. state prisons ban, who decides what counts as "dangerous," what incarcerated readers lose, and how much the public can actually learn from the records states release.
Built for **UCLA DH 101 (Intro to Digital Humanities)**, Fall 2026, by the B5 Prison Reform Group.

🔗 **Live site:** [bannedinprison.humspace.ucla.edu](https://bannedinprison.humspace.ucla.edu/)
🗄️ **Archived copy:** [Wayback Machine snapshots](https://web.archive.org/web/*/bannedinprison.humspace.ucla.edu/*)

This repository holds the data pipeline behind the site, so the project stays reproducible even if the site goes offline.

---

## The site

| Section | Link |
|---|---|
| Ch. 1: Patterns of Censorship: Where, When, and What | [link](https://bannedinprison.humspace.ucla.edu/chapter-1-patterns-of-censorship-where-when-and-what/) |
| Ch. 2: Institutional Power: Who Decides What Is Dangerous? | [link](https://bannedinprison.humspace.ucla.edu/chapter-2-institutional-power-who-decides-what-is-dangerous/) |
| Ch. 3: Education and Rehabilitation: What Is Lost When Books Are Restricted? | [link](https://bannedinprison.humspace.ucla.edu/chapter-3-education-and-rehabilitation-what-is-lost-when-books-are-restricted/) |
| Ch. 4: Transparency and Accountability: What Can We Really Know? | [link](https://bannedinprison.humspace.ucla.edu/chapter-4-transparency-and-accountability-what-can-we-really-know/) |
| Methodology | [link](https://bannedinprison.humspace.ucla.edu/methodology/) |
| Data Critique | [link](https://bannedinprison.humspace.ucla.edu/data-critique/) |

Visualizations were made with Tableau (maps, bar charts, heatmaps), Voyant Tools (word cloud of titles), and TimelineJS (timeline from 1971 to 2022).

## The data at a glance

- **55,278** ban records from **19** state prison systems, dated **1991–2022**
- 85.2% of records report a year. Four states (NJ, OR, SC, VA) report no dates at all.
- 58.4% of records are missing an author and 45.3% are missing a ban reason. That missingness is a finding in itself (see Ch. 4).
- 47,070 dated records are joined to the Vera Institute's state prison population figures, covering 181 state-years.

## Pipeline

```
Marshall Project ban lists ─┐
                            ├─► 01_build_master_dataset ─► banned_books_master.csv ─► 02_clean_and_classify ─► cleaned + summary tables ─► Tableau / site
Vera incarceration data ────┘
```

| Notebook | What it does |
|---|---|
| [`01_build_master_dataset.ipynb`](notebooks/01_build_master_dataset.ipynb) | Cleans the ban records: trims text, turns placeholders like "NONE" and "N/A" into missing values, and standardizes state codes. Uses Marshall's `year` column without filling in missing years (two impossible Wisconsin years, 1815 and 1816, are set to missing). Left-joins each ban to Vera's **prison** figures (not jail figures) by state and year, then checks the row count and every Vera value against the source file. |
| [`02_clean_and_classify.ipynb`](notebooks/02_clean_and_classify.ipynb) | Normalizes titles, authors, and reasons. Flags exact duplicates instead of deleting them. Uses rule-based regex to sort each reason into a **type** (explained reason, unexplained code, admin note, possible approval, missing) and to tag five **themes** (sexual content, violence, security/escape, criminal instructions, racial extremism), with a review flag for negated matches. Adds date-precision fields and builds the state and state-year summary tables. |

**Design rule:** no record is ever dropped. Problem values get flagged, and the original columns are kept next to the cleaned ones so every change can be traced.

### Data files

| File | Description |
|---|---|
| `data/raw/incarceration_trends_state.csv` | Vera Institute [Incarceration Trends](https://github.com/vera-institute/incarceration-trends), state level |
| `data/raw/banned_book_data_combined_lists.csv` | [The Marshall Project: prison banned books](https://observablehq.com/@themarshallproject/prison-banned-books), combined state lists |
| `data/processed/banned_books_master.csv` | Output of notebook 01: 55,278 rows × 18 columns |
| `data/processed/prison_books_cleaned.csv` | Output of notebook 02: every record plus cleaning, type, and theme fields (39 columns) |
| `data/processed/prison_books_state_summary.csv` | One row per state: counts, missing-data rates, theme coverage |
| `data/processed/prison_books_state_year_summary.csv` | One row per state-year, joined to Vera |
| `data/processed/vera_state_year_reference.csv` | Vera prison figures for each observed state-year |

## Reproduce

```bash
git clone https://github.com/seangee9008/prison-banned-books.git
cd prison-banned-books
pip install -r requirements.txt
jupyter notebook notebooks/
```

Or open either notebook in Colab. The first cell clones this repo, so the relative paths work there too:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seangee9008/prison-banned-books/blob/main/notebooks/02_clean_and_classify.ipynb)

## Limitations

- Theme tags record **which themes the reason text mentions**, not confirmed grounds for a ban. Coded reasons from Arizona, Iowa, and Virginia couldn't be interpreted.
- Raw counts reflect how much each state reports, not necessarily how restrictive it is. Compare proportions instead (for example, Texas accounts for more than half of the sexual-content matches).
- Exact duplicate rows (1,197 extra copies) are kept from the source data and flagged, but they are excluded when counting bans.

## Team: B5 Prison Reform Group

| Name | Role |
|---|---|
| Connie Gao | Data Specialist / Editor |
| **Sean Gee** | **Data Specialist / Editor**: extracted, transformed, and loaded the dataset; wrote the methodology and step-by-step data narrative |
| Noam Lazarov | Data Visualization Specialist |
| Amelia Luong | Content Developer |
| Su-Han Tan | Project Manager |
| Yize Yu | Web Designer |
| Zilong (Marc) Zhao | Content Developer |

## Acknowledgments

Ban data from [The Marshall Project](https://www.themarshallproject.org/). Incarceration data from the [Vera Institute of Justice](https://www.vera.org/). All cleaning, classification, and interpretation are the team's own.
