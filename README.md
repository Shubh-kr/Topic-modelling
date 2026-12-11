# Topic Modelling of Prime Minister Speeches (2020)

How much does the economy feature in what India's Prime Minister says? This project pulls the text out of 50 speeches and finds their main themes with LDA topic modelling.

## Problem

Counting how often a word like "economy" appears says little about what a speech is really about. Topic modelling groups words that tend to appear together, so themes such as economic reform or self-reliance show up even when the word "economy" doesn't.

## Data

50 speech transcripts published as PDFs on the Press Information Bureau (PIB) website, delivered between 6 March and 3 September 2020. The PDFs themselves are not in this repo; the [report](Understanding%20the%20importance%20of%20economy%20by%20analyzing%20Prime%20Minister%20Speeches.pdf) describes how they were collected.

## Approach

All steps are in [`Analyzing the speeches(Topic Modelling).ipynb`](Analyzing%20the%20speeches(Topic%20Modelling).ipynb).

1. **Extract:** read every PDF with `pdfminer3` and append the text to one `sample.txt` file. Each line of that file is then treated as a document.
2. **Clean:** remove punctuation and numbers, drop words of 3 letters or fewer and NLTK English stop words, lowercase.
3. **Lemmatize:** keep only nouns and adjectives with spaCy (`en_core_web_sm`).
4. **Model:** gensim LDA with 7 topics, 50 passes, `random_state=100`.
5. **Explore:** dominant topic per document, most representative text per topic, word clouds of each topic's top keywords, and an interactive `pyLDAvis` map.

## Results

The 7 topics and their top keywords, from the notebook's saved output (cell 35):

| Topic | Top keywords |
|---|---|
| 0 | year, world, youth, large, business, poor, last, global, challenge, medical |
| 1 | government, country, work, important, class, policy, level, happy, line, blessing |
| 2 | **sector, economy**, year, step, world, **infrastructure**, different, strong, entire, thousand |
| 3 | time, major, nation, decision, several, **reform**, sector, **investment**, system, today |
| 4 | country, today, policy, address, many, world, **farmer**, mind, much, solution |
| 5 | people, country, **self, reliant**, today, world, effort, education, time, whole |
| 6 | friend, change, thing, path, global, private, opportunity, government, occasion, strength |

Two topics (2 and 3) are clearly about the economy: sectors, infrastructure, reform and investment. Topic 5 captures the self-reliance message of that period. Topic 6 is dominated by "friend", most likely because the speeches address their audience as "friends".

![Word clouds of topics 0 to 3](images/topic_wordclouds.png)

*Word clouds for topics 0 to 3, from the notebook's saved output.*

The interactive topic map is in [`SegmentsVisualization.html`](SegmentsVisualization.html). GitHub shows HTML files as source, so download it and open it in a browser. [`Analyzing the speeches(Topic Modelling).html`](Analyzing%20the%20speeches(Topic%20Modelling).html) is the full notebook with outputs, exported the same way.

## How to run

The notebook ran on Google Colab in September 2020 (Python 3.6), and `requirements.txt` pins libraries from that time. `pyLDAvis.gensim` and the gensim 3 API used here changed in later releases.

```bash
git clone https://github.com/Shubh-kr/Topic-modelling.git
cd Topic-modelling
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook
```

Put the speech PDFs in the notebook's folder before running the first cell. The notebook reads `/content/sample.txt`, Colab's working folder, so change that path when running elsewhere.

## Files

| File | What it is |
|---|---|
| `Analyzing the speeches(Topic Modelling).ipynb` | The analysis |
| `Analyzing the speeches(Topic Modelling).html` | The same notebook exported with outputs |
| `SegmentsVisualization.html` | Interactive pyLDAvis topic map |
| `Understanding the importance of economy by analyzing Prime Minister Speeches.pdf` | Write-up: background, data collection and method |
