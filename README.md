# MediaLens

**A web app that analyses news articles for sentiment and political bias, and compares how different outlets cover the same story.**

My final year project for the BSc (Hons) in Computing at TU Dublin (2026).

Paste in a link to a news article and MediaLens pulls out the text, runs it through four analysis engines (an LLM, a transformer model and two rule-based tools), and shows how positive or negative it is, how loaded its language is, and where the outlet sits politically. Give it several links about the same story and it shows how differently each outlet frames it.

<!-- Add a screenshot: save it as docs/screenshot.png and uncomment the next line -->
<!-- ![MediaLens results page](docs/screenshot.png) -->

## What it does

- **Analyse an article:** paste a URL and get a sentiment score from each engine, a bias rating, the outlet's political lean, and whether the engines agree.
- **Compare coverage:** analyse several articles on the same story side by side. MediaLens works out the spread of scores, picks out the most positive, most critical and most loaded article, and gives a verdict (similar framing, moderate differences or strong differences).
- **History:** every analysis is saved, so past results can be looked up again.
- **Stats:** a summary page across everything analysed so far.
- **Feedback:** users can rate whether a result was accurate and say how they would describe the article's lean.
- **CSV export:** download results to explore them in Excel or pandas.

## How it works

1. **Get the text.** `newspaper3k` extracts the article. If that fails (JavaScript-heavy or awkward sites), it falls back to `trafilatura`.
2. **Run four engines on it:**

   | Engine | Type | What it gives |
   |---|---|---|
   | **Gemini** (`gemini-2.5-flash`) | Large language model | Sentiment, a confidence percentage and a political lean, returned as JSON |
   | **RoBERTa** (`siebert/sentiment-roberta-large-english`) | Transformer model | Sentiment. Long articles are split into chunks the model can handle |
   | **VADER** | Rule-based | Sentiment, good with emotive wording |
   | **TextBlob** | Rule-based | Sentiment |

3. **Score the language for bias** (`bias_analysis.py`): measures how much of the article is emotive wording and how many certainty words (like "clearly" or "plainly") it uses per 1,000 words, and turns them into a bias level.
4. **Look up the outlet** (`outlet_leans.py`): a hand-built table of 132 news domains with each outlet's political lean and factual reporting rating.
5. **Check whether the engines agree.** If they disagree a lot, the result is flagged with a divergence level, so one engine's answer isn't trusted blindly.
6. **Save everything** to SQLite with SQLAlchemy (`Article`, `AnalysisResult` and `UserFeedback` tables).

**Handling AI failures:** the Gemini prompt asks for JSON only, and the reply is checked before it's used. If the reply is missing, badly formatted or the API call fails, the app carries on with the other engines instead of crashing. The app also runs without a Gemini key at all.

## Tech stack

Python, Flask, Flask-SQLAlchemy, SQLite, Hugging Face Transformers (RoBERTa), Google Gemini API, VADER, TextBlob, newspaper3k, trafilatura, scikit-learn, Pytest, Jinja2 templates

## Run it locally

You need Python 3.10 or newer.

```bash
git clone https://github.com/Yurieb/Medialens.git
cd Medialens
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
```

**Optional:** to use the Gemini engine, create a `.env` file in the project folder with your key:

```
GEMINI_API_KEY=your_key_here
```

Without a key, the other three engines still work.

Start the app:

```bash
python news_demo.py
```

Then open http://127.0.0.1:5000.

The first run downloads the RoBERTa model (about 1.4 GB), so it takes a few minutes. After that it's cached.

## Tests

55 automated tests with Pytest, covering the sentiment engines, the outlet lookup and the Flask routes. The route tests run against a fresh in-memory database, so they never touch real data.

```bash
pytest -v
```

GitHub Actions runs the tests on every push (see `.github/workflows/tests.yml`).

## Evaluation

`evaluate.py` measures the rule-based engines (VADER, TextBlob and the bias analysis) against `eval_dataset.csv`, a set of 20 short news texts I labelled by hand for sentiment and bias. It reports precision, recall and F1 for each class.

```bash
python evaluate.py
```

The Gemini and RoBERTa engines aren't part of this evaluation yet. Adding them is the next step.

In a pilot with 13 users, 12 rated the results as accurate.

## Limitations

- Sentiment isn't the same as bias. A negative article about a disaster isn't biased, and the app can only flag patterns in the language, not judge the facts.
- The outlet table covers 132 domains, mostly from the US, UK and Ireland. Unknown outlets show no lean.
- The evaluation set is small (20 texts), so the scores are a rough guide.
- Some sites block automated downloads, so a few articles can't be extracted.

## Project structure

```
news_demo.py          Flask app: routes, database models, analysis pipeline
ml_sentiment.py       Gemini, RoBERTa, VADER and TextBlob engines
bias_analysis.py      Emotive and certainty language scoring
outlet_leans.py       Political lean and factuality of 132 outlets
evaluate.py           Precision, recall and F1 against the labelled dataset
eval_dataset.csv      20 hand-labelled texts
templates/            Results, compare, history and stats pages
test_*.py             Pytest tests
```

## Author

Yurie Bohdan · [GitHub](https://github.com/Yurieb) 
