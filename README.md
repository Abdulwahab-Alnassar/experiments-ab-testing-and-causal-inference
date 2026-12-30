# Book Search Preview — A/B Testing & Causal Inference

An end-to-end randomized experiment design and statistical analysis to measure whether showing a two-line book-description preview in search results increases the share of readers who save a book.

**Team A&Y&F** · SDAIA Academy · Experiments, A/B Testing and Causal Inference

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Abdulwahab-Alnassar/experiments-ab-testing-and-causal-inference/blob/main/book_search_preview.ipynb)

[Project notebook](book_search_preview.ipynb) · [Experiment report (Arabic)](report.md) · [Presentation](presentation.html) · [Results](outputs/results/metrics.csv) · [الشرح بالعربي](docs/README_AR.md)

![Observed difference in book-saving rates by enrollment week in the synthetic experiment](outputs/charts/weekly_effect.svg)

The chart compares different weekly enrollment cohorts; it does not establish that the treatment effect persists within the same user over time.

## Project overview

An online library wants to make results more useful without slowing search or increasing failures. The control (A) shows the cover, title and author; the treatment (B) adds a two-line description. Accounts are assigned consistently at a 50/50 split and measured for book saving within 24 hours of their first eligible search.

## Key results

| Metric | Observed result |
|---|---:|
| Simulated accounts | **16,800** |
| Control / treatment allocation | 8,431 / 8,369 |
| Observed save rate (A → B) | 17.46% → 20.73% |
| Raw uplift | +3.27 percentage points |
| **CUPED-adjusted uplift** | **+3.38 percentage points** |
| Adjusted 95% confidence interval | +2.21 to +4.54 pp |
| Sample ratio mismatch (SRM) | p = 0.6324 |
| p95 latency change | +22.7 ms (limit: +150 ms) |
| Failed-request rate change | −0.010 pp (limit: +0.2 pp) |

The simulation satisfied the predefined launch criteria: adjusted effect exceeded the +2 pp target, its lower confidence bound was positive, and both guardrails passed. Books saved per account increased after Benjamini–Hochberg correction; the effect on book-detail opening was inconclusive. **Recommendation for this simulated scenario: launch B, but validate on real readers before rollout.** [Full results](outputs/results/metrics.csv) · [Weekly analysis](outputs/results/weekly.csv)

## Experiment design and analysis

| Design parameter | Value |
|---|---|
| Randomization unit | Account; stable hash-based assignment |
| Planning baseline / target | 18% / 20% |
| Significance / power | 5% / 80% |
| Required sample | 6,036 accounts per arm |
| Enrollment plan | 21 days at 800 eligible accounts/day; 8,400 expected per arm |
| Outcome window | 24 hours after first eligible search |
| Primary estimator | Intent-to-treat difference in save rate, adjusted with CUPED |
| Secondary outcomes | Book-detail opens, books saved per account |
| Guardrails | p95 search latency, search-request failure rate |

```mermaid
flowchart LR
    U["Eligible accounts"] --> R["Stable 50/50 assignment"]
    R --> A["A · standard cards"]
    R --> B["B · description preview"]
    A --> M["24h outcomes"]
    B --> M
    M --> S["SRM and effect estimation"]
    S --> C["CUPED and guardrails"]
    C --> D["Simulation decision"]
```

The four-day workflow covers hypothesis and allocation, power and sample-size planning, seeded simulation and statistical inference, then reporting and decision-making.

## Repository structure

| Path | Contents |
|---|---|
| [book_search_preview.ipynb](book_search_preview.ipynb) | Complete analysis notebook with design, planning and saved results. |
| [main.py](main.py) | Data simulation, checks, estimation and output generation. |
| [data/](data/) | Synthetic account-level dataset; request-level data generated at runtime. |
| [outputs/results/](outputs/results/) | Effect estimates, confidence intervals and weekly cohort results. |
| [outputs/charts/](outputs/charts/) | Saved weekly effect visualization. |
| [report.md](report.md) · [presentation.html](presentation.html) | Original Arabic experiment report and ten-minute team presentation. |
| [docs/README_AR.md](docs/README_AR.md) | Detailed Arabic project overview. |
| [requirements.txt](requirements.txt) | Pinned Python dependencies. |

## Run the project

### Run in Colab

Open the [notebook](https://colab.research.google.com/github/Abdulwahab-Alnassar/experiments-ab-testing-and-causal-inference/blob/main/book_search_preview.ipynb) and select **Runtime → Run all**.

### Run locally

Use Python 3.12.

```bash
git clone https://github.com/Abdulwahab-Alnassar/experiments-ab-testing-and-causal-inference.git
cd experiments-ab-testing-and-causal-inference
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

The script generates the account and request datasets, exports results under `outputs/`, and prints the simulated decision. Download `presentation.html` and open it in a browser to view the slides.

## Data and limitations

The study uses seeded synthetic data: 16,800 accounts and 42,113 search requests. Follow-up completeness is assumed; a real experiment must verify the 24-hour window and event timing. The conditional annual projection of approximately 9,862 additional saving accounts assumes 800 new eligible accounts daily and a constant simulated effect. It is not observed production impact.

## Team and attribution

- Abdulwahab Alnassar
- Yousef Almutairi
- Feras Alnasser

Completed as part of the November 2026 **Experiments, A/B Testing and Causal Inference** programme at [SDAIA Academy](https://github.com/SDAIAAcademy).
