# Does the Algorithm Know Me Before I Do?

*A DSA 210 (Introduction to Data Science) project — Sabancı University, Fall 2026*

## The Question
Recommendation algorithms on YouTube, Instagram and TikTok constantly decide what I see next.
This project uses my own exported data to ask:

1. **Who chooses what I watch — me or the algorithm?**
2. **Do I hand more control to the algorithm during exam seasons?**
3. **What kinds of "usage days" do I have, and do exams change them?**
4. **Can a model detect that I am in exam season from my usage alone — before I would say so myself?**

## Motivation
I am interested in digital marketing, and I wanted to understand how platforms shape attention from the inside — using myself as the case study.

## Key Findings
| | Finding |
|---|---|
| 🎯 YouTube | **58%** of my watches are Shorts-like, algorithm-fed scrolling |
| 📚 YouTube × exams | In exam seasons I watch **2× more videos per day** (7.7 vs. 3.8, p < 0.001) and the algorithm-fed share rises from **29% → 42%** (p < 0.001) |
| 🔁 TikTok | **83 videos** served for every search I make; I like only **5.5%** of what I watch |
| 📚 TikTok × exams | Daily watching does **not** change (455 vs. 443, p = 0.36), but I **search 2× more** (8.7 vs. 3.9, p < 0.001) |
| 🔍 TikTok searches | In Nov–Dec, searches shift toward **TV/film** and **fashion & shopping** (χ² p = 0.003) |
| 🤖 K-Means | Three day types: *Light day*, *Binge & search day*, *Night scroller*. In exam season light days drop **45% → 25%** (χ² p = 0.028) |
| ❤️ Instagram × exams | I like **18% fewer** posts in exam season (0.94 vs. 1.15/day), but this is not significant (p = 0.051) |
| 🔮 Prediction | A Random Forest trained on my past semesters detects exam season in an **unseen semester** with **78% accuracy** (baseline 69%, ROC-AUC 0.80) and raises the alarm on **29 Oct 2026 — 4 days before** exams started |

![Exam-season effect across platforms](figures/cross_platform_exam_effect.png)

**In one sentence:** during exam seasons I don't necessarily spend more time on every platform, but my usage becomes more algorithm-driven and more extreme — more passive scrolling and late-night binges, and (if anything) less active engagement.

**So, does the algorithm know me before I do?** Partly, yes: my behaviour changes so consistently that even a simple model trained on my own past data recognises my exam seasons without being told — and slightly before they officially start. The platforms themselves have far richer data than this.

## Data
All data is my own, exported directly from each platform:

| Source | How it was obtained | Period used | What it contains |
|---|---|---|---|
| YouTube | Google Takeout | Sep 2025 – Dec 2026 | 3,708 watch events (title, channel, timestamp) |
| TikTok | Settings → Download your data (JSON) | Jul – Dec 2026 (ad clicks: Sep 2025 – Dec 2026) | 82,200 watch events, 992 searches, 4,558 likes, 315 ad clicks |
| Instagram | Accounts Center → Download your information (JSON) | Jan – Dec 2026 | 384 likes (timestamps), ad categories Instagram assigns to me |
| Academic calendar | My own Sabancı course schedule | 2025–2026 | Exam-season dates (week 6 of each semester → end of finals) |

**Privacy:** raw exports contain sensitive personal information (messages, e-mail, IP addresses, full histories) and are **not** uploaded to this repository (see `.gitignore`). Notebooks only print aggregated results.

## Methods
| Step | Technique | Notebook |
|---|---|---|
| Parsing & cleaning | HTML / JSON parsing, `pandas` | 01, 02 |
| EDA | Monthly trends, top channels, time series (7-day rolling mean) | 01, 02 |
| "Who chooses?" proxy | Watch followed by another within **90 s** → Shorts-like / algorithm feed | 01 |
| Hypothesis testing | Welch's one-sided **t-test**, **chi-square** test of independence | 01, 02 |
| Text classification | Keyword-based topic categories for search terms | 02 |
| Machine learning | **K-Means** clustering of days (standardized features, silhouette score for k) | 02 |
| Cross-platform comparison | Two-sided t-test on Instagram likes, % change summary | 03 |
| Supervised learning | **Logistic Regression** and **Random Forest** predicting exam vs. normal day; trained on Sep 2025 – Jun 2026, tested on the unseen Jul – Dec 2026 semester; accuracy, balanced accuracy, ROC-AUC vs. a majority baseline | 04 |

## Results

### 1. YouTube: who chooses what I watch?
![Who chooses](figures/youtube_who_chooses.png)

### 2. YouTube: exam seasons
![YouTube exam season](figures/youtube_exam_season.png)

During exam seasons I watch about twice as many YouTube videos per day, and a larger share of them comes from the algorithm-fed feed. Both differences are statistically significant (p < 0.001). This matches my own experience: while studying on my laptop I can't use my phone, so YouTube Shorts becomes my "break".

### 3. TikTok: watching vs. searching
![TikTok watch vs search](figures/tiktok_watch_vs_search.png)

TikTok watching stays at a constant, very high level (~450 videos/day) regardless of exams — H0 cannot be rejected (p = 0.36). Searching, however, more than doubles in Nov–Dec.

### 4. TikTok: what do I search for?
![TikTok search topics](figures/tiktok_search_topics.png)

The increase in searches is driven by **TV/film** and **fashion & shopping** topics, not by study-related content. Nov–Dec also contains Black Friday and TV-series finales, so this is likely a seasonal effect rather than an exam effect.

### 5. Machine learning: what kinds of TikTok days do I have?
![TikTok day types](figures/tiktok_day_types.png)

| Day type | Videos/day | Searches/day | Night share | Days |
|---|---|---|---|---|
| Binge & search day | 644 | 9.7 | 13% | 58 |
| Light day | 349 | 3.4 | 7% | 70 |
| Night scroller | 369 | 3.3 | 34% | 52 |

The average number of videos does not change in exam season, but the **structure** of my days does: calm days become rare and binge / late-night days become more common (χ² p = 0.028).

### 6. Instagram: active engagement in exam season
Unlike passive scrolling, liking a post is an active choice. In exam seasons I like fewer Instagram posts per day (0.94 vs. 1.15, −18%), but the difference is just above the significance threshold (two-sided p = 0.051), so it is only a weak trend.

### 7. How the algorithm labels me (Instagram)
Instagram's export lists the categories advertisers can use to reach me. One of them is **"Engaged shoppers"** — which is consistent with how often my TikTok searches are about fashion, beauty and shopping.

### 8. All platforms together
See the summary chart at the top. Red bars are statistically significant (p < 0.05). The pattern across platforms: **passive, algorithm-fed consumption increases** (YouTube Shorts) or stays high (TikTok), searching rises on TikTok, while active engagement on Instagram tends to drop.

### 9. Can my data detect my exam seasons? (the title question)
![Exam detection](figures/exam_detection.png)

I trained two models on daily features — YouTube watches, Shorts-like watches, late-night watches, TikTok ad clicks, weekend flag and 7-day averages — using **Sep 2025 – Jun 2026** (four exam periods). They were then tested on **Jul – Dec 2026**, a semester they had never seen and were never told the dates of.

| Model | Accuracy | Balanced accuracy | ROC-AUC |
|---|---|---|---|
| Baseline (always "normal day") | 0.69 | 0.50 | – |
| Logistic Regression | 0.76 | 0.61 | 0.82 |
| **Random Forest** | **0.78** | **0.74** | **0.80** |

The Random Forest's exam probability crosses 50% on **29 October 2026**, four days before the exam season began on 2 November, and stays mostly above 50% until mid-December. The strongest signals are my **7-day average of Shorts-like YouTube watches**, my **7-day average of YouTube watches**, and **TikTok ad clicks**. Logistic Regression ranks days well but is too cautious (it catches only 13 of 57 exam days).

## Limitations
- **Proxy measure:** the 90-second rule estimates algorithm-fed watching; it is not an exact label.
- **Association, not causation:** "normal" periods include summer and an internship, and Nov–Dec overlaps with Black Friday and TV finales.
- **Limited history:** YouTube search history was not recorded; TikTok covers only 6 months (one exam season); Instagram only keeps about one week of ad/view history, so only likes are analysed.
- **Cross-platform summary:** the comparison chart reuses results computed in notebooks 01 and 02.
- **Text classification:** about two thirds of TikTok searches fall into "Other".
- **Clustering:** clusters are only moderately separated (silhouette ≈ 0.22).
- **Prediction:** the model also raises false alarms (mid-July and mid-September 2026), the sample is small (456 days, 5 exam periods), and exam dates are approximate. It shows that the signal exists in my data, not that the platforms actually use it.

## Repository Structure
```
├── README.md
├── figures/              # charts used in this README
├── notebooks/
│   ├── 01_youtube_eda.ipynb        # YouTube: parsing, EDA, "who chooses?", exam-season t-tests
│   ├── 02_tiktok_analysis.ipynb    # TikTok: t-tests, search topics, K-Means clustering
│   ├── 03_instagram_and_comparison.ipynb  # Instagram likes t-test, cross-platform summary
│   └── 04_can_my_data_detect_exams.ipynb  # supervised ML: detecting exam seasons in an unseen semester
└── data/processed/       # (aggregated data only, no raw exports)
```

## How to Reproduce
1. Export your own data (Google Takeout → YouTube history; TikTok → Download your data, JSON; Instagram → Download your information, JSON).
2. Open the notebooks in Google Colab and upload the exported file when prompted.
3. Run all cells.

## AI Assistance
The project brief notes that everyone now has a "magic wand". I used one, and I want to be transparent about how:

- **My part:** the project idea and title question, requesting and exporting all of my YouTube, TikTok and Instagram data, defining my exam seasons from my own academic calendar, running every notebook in Google Colab, checking the outputs against my own experience, and deciding what personal information stays out of the repository.
- **AI assistant (Claude):** suggested analysis methods (including the prediction model in notebook 04), wrote and debugged most of the Python code with me step by step, helped draft the README text and charts, and reviewed the results for statistical and privacy issues.
- Every number in this README comes from the notebooks in this repository and can be reproduced from my own data exports.
