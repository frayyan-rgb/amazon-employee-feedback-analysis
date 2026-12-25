# Amazon Fulfillment Center: Employee Voice Analysis

Text analysis of what Amazon fulfillment associates say about their jobs, using Glassdoor reviews and YouTube "day in the life" videos. The project goes from raw text to a recommendation: clean the data, find the main friction points, choose which workforce segment to prioritize, and propose a small pilot.

Completed as part of an Amazon externship through Extern (Sep–Nov 2026).

## Key results

- **Data:** 139 Glassdoor reviews and 9 YouTube transcripts
- **Sentiment:** 60% of Glassdoor reviews scored positive and 11% negative, mostly tied to pay and benefits
- **Priority segment:** Full-Time Associates, who wrote 55% of the reviews and ranked first of 5 segments
- **Priority theme:** Rate & Performance Pressure, the lowest-rated of 4 complaint themes (2.95 stars, against 3.45 overall)
- **Top dissatisfaction signal:** reviews citing rate pressure were 2.2x as likely to give 1–2 stars, and 73% came from Full-Time Associates
- **Theme coverage:** raised from 29% to 65% of the data by retagging on complaint text
- **Recommendation:** a two-week pilot that reviews rate targets against physical workload (proposed, not run)

## Data

| Dataset | Volume | Notes |
|---|---|---|
| Glassdoor | 139 reviews after cleaning | Amazon Fulfillment Center reviews: a dataset provided by the externship, plus 15 reviews I added by hand |
| YouTube | 10 videos, 9 with usable transcripts | First-person "day in the life" and warehouse-shift videos |
| Combined | 148 rows | Both sources stacked, with a `platform` column and a `Theme` column |
| Segmented | 139 Glassdoor rows | Adds a `Segment` column. YouTube is excluded because it has no job status or title |

Data files are not included in this repo because the text is third-party content. To run the notebooks, use your own export with the same columns.

## Pipeline

| Notebook | What it does |
|---|---|
| `01_glassdoor_data_cleaning.ipynb` | Checks missing values and drops 6 empty, constant or redundant columns (28 → 22) |
| `02_text_cleaning.ipynb` | Builds `clean_text()` (lowercase, strip punctuation, remove NLTK stopwords) and applies it to 4 Glassdoor fields and the YouTube transcripts |
| `03_keyword_analysis.ipynb` | Counts words and bigrams, with bar charts and word clouds per platform |
| `04_sentiment_analysis.ipynb` | Scores polarity and subjectivity with TextBlob and labels each document |
| `05_sentiment_comparison.ipynb` | Compares the Glassdoor and YouTube sentiment splits |
| `06_combined_sentiment_data.ipynb` | Adds a `platform` column and stacks both sources into one 148-row file |
| `07_combined_with_themes.ipynb` | Tags three starting themes with keyword matching |
| `08_segment_labelled_data.ipynb` | Assigns each Glassdoor review to one of 5 workforce segments |
| `09_segment_analysis.ipynb` | Joins segments to themes and builds the theme-by-segment tables |
| `10_friction_table.ipynb` | Builds the friction table for the top segment and checks each quote against the review text |
| `11_complaint_themes.ipynb` | Retags the data using complaint text only, compares themes by star rating, and checks which segment raises them |

## Findings

### 1. Keywords

- **Glassdoor:** pay and benefits lead the positive language. Top bigrams include `good pay` and `good benefits`.
- **YouTube:** shift and fatigue words cluster together (`shift`, `night`, `hours`, `tired`, `sleep`), alongside `enjoy` and `worth`. With 9 transcripts, this is a lead to investigate, not a confirmed pattern.

### 2. Sentiment

TextBlob polarity above 0.1 is labeled positive, below -0.1 negative, and anything between neutral.

| Source | Positive | Neutral | Negative |
|---|---|---|---|
| Glassdoor (n = 139) | 83 (60%) | 41 (29%) | 15 (11%) |
| YouTube (n = 9) | 6 (67%) | 2 (22%) | 1 (11%) |

![Sentiment comparison: Glassdoor vs. YouTube](images/sentiment_comparison.png)

<details>
<summary>Charts by platform</summary>

| Glassdoor | YouTube |
|---|---|
| ![Glassdoor sentiment distribution](images/glassdoor_sentiment_bar.png) | ![YouTube sentiment distribution](images/youtube_sentiment_bar.png) |
| ![Glassdoor sentiment breakdown](images/glassdoor_sentiment_pie.png) | ![YouTube sentiment breakdown](images/youtube_sentiment_pie.png) |

</details>

- **The platforms look broadly aligned.** One YouTube video moves its split by about 11 points, so the gap doesn't show a real difference in tone.
- **Positive scores can hide strain.** The YouTube videos are full of fatigue language but still score mostly positive, so the rest of the project looks at specific themes.

### 3. Workforce segments

Each review goes into one segment, based on job status and title. Rules run in order and the first match wins:

1. Contract, intern or freelance status → **Contract, Intern & Freelance**
2. Manager, engineer, HR or other specialist title → **Managers & Corporate Roles**
3. Part-time status or a seasonal title → **Part-Time & Seasonal Associates**
4. Regular status → **Full-Time Associates**
5. Everything else → **Associates (Status Not Reported)**

**Theme frequency by segment**

A review can carry more than one theme, so the theme columns don't add up to "Any theme."

| Segment | Reviews | Shift Strain | Burnout & Fatigue | New-Hire Training | Any theme |
|---|---|---|---|---|---|
| Full-Time Associates | 77 (55%) | 16 | 12 | 4 | 26 |
| Part-Time & Seasonal Associates | 25 (18%) | 3 | 1 | 2 | 6 |
| Associates (Status Not Reported) | 15 (11%) | 5 | 2 | 2 | 6 |
| Managers & Corporate Roles | 12 (9%) | 2 | 1 | 1 | 3 |
| Contract, Intern & Freelance | 10 (7%) | 2 | 0 | 0 | 2 |
| **All segments** | **139** | **28** | **16** | **9** | **43** |

### 4. Segment priority

**Priority score = Impact × Severity × Size**, each scored 1–5. Size comes from review counts. Severity is judged from ratings, theme share and negative sentiment. Impact is a judgment call.

| Rank | Segment | Impact | Severity | Size | Score | Avg. rating | Rated 1–2 stars |
|---|---|---|---|---|---|---|---|
| 1 | Full-Time Associates | 5 | 3 | 5 | **75** | 3.39 | 17% |
| 2 | Managers & Corporate Roles | 4 | 5 | 2 | 40 | 2.83 | 42% |
| 3 | Associates (Status Not Reported) | 3 | 4 | 2 | 24 | 3.07 | 20% |
| 4 | Part-Time & Seasonal Associates | 3 | 2 | 3 | 18 | 3.96 | 4% |
| 5 | Contract, Intern & Freelance | 2 | 2 | 1 | 4 | 4.00 | 20% |

- **Full-Time Associates come first** because they are the largest group and have the most shift-strain and burnout mentions.
- **Managers are the least satisfied**, but that rests on only 12 reviews.

### 5. Friction table: Full-Time Associates

| Experience | Friction point | Likely impact | Evidence |
|---|---|---|---|
| 10–12 hour shifts, with overtime and night hours that can be mandatory | Extra hours arrive with little notice, and breaks are limited | Fatigue, lower morale and higher turnover | 16 reviews tagged Shift Strain; *"mandatory overtime with little to no heads up"* |
| Physically demanding, repetitive work, often standing all shift | Little recovery time, so strain builds up | Burnout, injury risk and absence | 12 reviews tagged Burnout & Fatigue; *"its a physical job so prepare to be tired."* |
| Tracked on rate and targets all shift | Missing rate brings write-ups, and associates feel valued only for their numbers | Pressure to cut corners or quit | 12 reviews from a keyword search; *"get write ups for not meeting their rate expectations"* |

### 6. Complaint themes

The starting themes left 105 of 148 rows untagged. A second pass searched complaint text only (review titles, cons and YouTube transcripts), and 96 rows then matched at least one theme. Its themes and counts therefore differ from the tables above.

| Theme | Rows tagged | Glassdoor | YouTube | Avg. rating | Rated 1–2 stars |
|---|---|---|---|---|---|
| Physical Strain & Fatigue | 46 | 40 | 6 | 3.28 | 15% |
| Shifts, Hours & Scheduling | 40 | 32 | 8 | 3.38 | 20% |
| Turnover & Management | 33 | 32 | 1 | 3.06 | 27% |
| **Rate & Performance Pressure** | **23** | 22 | 1 | **2.95** | **30%** |

Average ratings use Glassdoor only, since videos have no star rating. The 1–2 star share is out of all tagged rows. The overall average is 3.45 stars.

**Rate & Performance Pressure is the smallest theme but the lowest rated**, and it is something a site team could act on, so it became the priority.

**Which theme goes with low ratings?** Glassdoor reviews only (n = 139):

| Theme | Rated 1–2 stars, with theme | Rated 1–2 stars, without | Times as likely |
|---|---|---|---|
| **Rate & Performance Pressure** | 32% (7 of 22) | 15% (17 of 117) | **2.2x** |
| Turnover & Management | 28% (9 of 32) | 14% (15 of 107) | 2.0x |
| Shifts, Hours & Scheduling | 25% (8 of 32) | 15% (16 of 107) | 1.7x |
| Physical Strain & Fatigue | 18% (7 of 40) | 17% (17 of 99) | 1.0x |

- **Full-Time Associates wrote 16 of the 22 rate-pressure reviews (73%)**, against 55% of all reviews.
- **47% of reviews (66 of 139)** mention physical strain or shift problems.
- These groups are small, and the comparison shows an association, not a cause.

## Recommendation

### Root cause (5 Whys)

| Candidate cause | Status |
|---|---|
| **Workload:** targets aren't adjusted for physical workload | **Selected:** strongest review evidence |
| **Measurement:** performance is judged on one metric | Not selected |
| **Discretion:** no way to request an exception | Hypothesis |
| **Feedback loop:** exit and complaint data don't inform targets | Hypothesis |

### Problem statement

Full-time associates describe rate targets that don't account for the physical workload of their task and shift. This may contribute to write-up pressure, burnout and early turnover.

**How might we** reduce the mismatch between rate targets and physical workload for full-time associates?

### Proposed pilot: weekly workload rate review

This is a proposal and has not been run.

- **Scope:** full-time associates in one zone, on one shift, at one fulfillment center, for two weeks
- **How it works:** associates log tasks where the target didn't fit the workload. A 15-minute weekly review decides whether to adjust the target or pause a write-up.
- **Owner:** a Learning Ambassador, with a named manager who approves changes
- **Success signals:** flags logged and reviewed, plus a weekly one-question pulse: "My target felt fair for the work I did."
- **Main risk:** managers may not have the authority to adjust targets, so confirm this before launch

**Worksheet:** [Intervention frame (Google Sheets)](https://docs.google.com/spreadsheets/d/1nrOwYFRrm3k_zGeXphaM0VXKEWr8k4qZNpYKTb0LaQw/edit?usp=sharing)

## Limitations

**Data**
- Both sources are self-selected, so they don't represent all associates.
- YouTube has only 9 transcripts, and three segments have only 10–15 reviews. Those results are directional.

**Method**
- TextBlob scores words, not context, so it handles sarcasm and negation poorly. Removing stopwords also strips words like "not."
- Sentiment was scored on pros and cons together, so mixed reviews can look neutral.
- Theme and segment rules use keywords, so some matches are loose and some reviews are missed.
- The three starting themes were matched on the full review, including pros, after stopwords were removed. Phrases such as "no breaks" could not match.
- Impact scores are judgment. Different weights could change the ranking.

**Conclusions**
- Reviews show how associates experience the job, not how Amazon sets or enforces rates.
- Links to burnout, turnover and cost are inferences, not measured outcomes.
- A two-week pilot can show early signals, not a change in attrition.

## Tech stack

Python · pandas · NLTK · TextBlob · Matplotlib · WordCloud · Google Colab
