# Global — Social Buzz to Itinerary

Business Intelligence — Fall 2026 · Chung-Ang University
Team: 락바노민에르덴 (leader), 조예진

A simple Seoul itinerary site that recommends the cafés, clothing shops and skincare stores that each
language community actually talks about, built from YouTube travel comments and Korea Tourism open data.

## Project overview

**Problem.** Foreign visitors plan Seoul trips from social videos, but guides and promoters show every
visitor the same "top places" list. What English- and Japanese-speaking viewers praise or complain about
stays buried in unstructured comments.

**BI decision.**

| | |
|---|---|
| Decision maker | Overseas marketing team of a Seoul tourism promoter |
| Action | Which 3–4 places to feature per category (cafés, clothing, skincare) on each language page |
| Baseline | The same top places for every language, ranked by overall mentions |
| Primary outcome | Visitor satisfaction (1–5) with the recommended route vs. the baseline route |
| Guardrails | Share of negative comments about featured places; coverage beyond the 10 most famous spots |

## Methodology

1. **Collect** – YouTube Data API v3: search in English and Japanese, pull top-level comments and video metadata.
2. **Clean** – remove links, timestamps, spam, emoji-only and duplicate comments; detect language from the script.
3. **Match** – link mentions to places with an English/Japanese/Korean alias list (e.g. 명동 = Myeongdong = 明洞 = ミョンドン).
4. **Score** – `Score(place, language) = share of mentions × positive rate`, with a smoothed positive rate `(pos + 1) / (pos + neg + 2)` and at least 10 mentions.
5. **Bundle** – top 3–4 places per category, ordered into a walkable route.
6. **Website** – one static HTML/JS page reading a JSON file (GitHub Pages).

**Evaluation** – blind 1–5 rating of both routes by international students; overlap with the KTO visitor
survey; time-split test (score on comments before June 2026, test on later ones, Precision@5);
hand-labelled check of matching and sentiment on 200 comments (target ≥ 0.80).

## Key results

| Stage | Status |
|---|---|
| Data collection and cleaning | ✅ 8,224 clean comments from 242 videos (5,874 English, 2,350 Japanese) — see [`DATA.md`](DATA.md) |
| Place matching and sentiment | In progress |
| Scoring, routes and website | In progress |
| Evaluation | Planned (Week 4) |

_Results will be updated after the final presentation._

## Code and reproducibility

| Notebook | What it does |
|---|---|
| [`Team_Global_YouTube_Collection.ipynb`](Team_Global_YouTube_Collection.ipynb) | Searches YouTube (26 queries), collects comments, cleans them, writes the CSV files |
| [`Team_Global_Reddit_Collection.ipynb`](Team_Global_Reddit_Collection.ipynb) | Optional Reddit check set (needs approved Reddit API access) |

**How to run**

1. Open a notebook in Google Colab (File → Upload notebook) or Jupyter.
2. Install dependencies: `pip install -r requirements.txt` (Colab already has pandas and requests).
3. Create a free YouTube Data API v3 key in Google Cloud Console (APIs & Services → Credentials) and paste it into Step 1.
   **Never commit your key.**
4. Run all cells. The YouTube notebook uses about 3,000 of the 10,000 free daily quota units.

## Deliverables

| Item | File |
|---|---|
| Proposal | [`Team Global BI Project Proposal.pptx`](Team%20Global%20BI%20Project%20Proposal.pptx) |
| Source code / notebooks | [`Team_Global_YouTube_Collection.ipynb`](Team_Global_YouTube_Collection.ipynb), [`Team_Global_Reddit_Collection.ipynb`](Team_Global_Reddit_Collection.ipynb) |
| Presentation | [`Data_Progress_Slide.pdf`](Data_Progress_Slide.pdf) (progress slide; final slides to be added) |
| Dataset description | [`DATA.md`](DATA.md) |
| Final report | To be added |

## Data and licensing

Comment text collected through the YouTube Data API is **not** included, because it is user-written content
covered by the YouTube API Services Terms. Only aggregated counts are published here; the dataset can be
rebuilt with the notebook. No API keys, passwords or personal information are included.
