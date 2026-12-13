# Project 3 · Sentiment analysis of IMDb reviews

**Daniel T. Nguyen | CMP 262 | December 13, 2026**

[Open the executed Jupyter notebook](Project_3.ipynb) to see the API requests, cleaning steps, analyzer comparison, two charts, top-20 word cloud, and conclusions.

## Research question

Which TextBlob analyzer agrees more often with IMDb's rating-based sentiment labels? How well does each recognize negative reviews?

| Method | Correct negative | Correct positive | Overall match |
| --- | ---: | ---: | ---: |
| Default TextBlob | 70/150 | 142/150 | 212/300 (70.7%) |
| Naive Bayes | 78/150 | 145/150 | 223/300 (74.3%) |

Default TextBlob predicted 222 positive reviews and Naive Bayes predicted 217. They disagreed on 65 individual reviews. Both missed many negative reviews in this balanced sample.

## Data and rerun instructions

The notebook retrieves 300 reviews from the [Stanford IMDb dataset](https://huggingface.co/datasets/stanfordnlp/imdb) through the [Hugging Face rows API](https://huggingface.co/docs/dataset-viewer/rows). It selects six fixed blocks from the test split. The 150 positive and 150 negative labels come from the [dataset's rating thresholds](https://ai.stanford.edu/~amaas/data/sentiment/). These proportions reflect the sampling design.

Use Python 3.12 with an internet connection. From the repository directory, run:

```bash
python -m pip install -r requirements.txt
python -m jupyter lab Project_3.ipynb
```

Choose **Restart Kernel and Run All Cells**. The setup cell downloads the required NLTK resources if missing. No API key is needed. The notebook includes the saved results for viewing directly on GitHub.
