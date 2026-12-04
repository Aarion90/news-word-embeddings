# Word embeddings on news: Word2Vec & FastText

Learning dense word vectors from 120,000 news snippets (AG News), exploring what they capture, and using them as features for topic classification.

**Dataset:** AG News (Zhang, Zhao & LeCun, *Character-level Convolutional Networks for Text Classification*, NeurIPS 2015): World, Sports, Business, Sci/Tech. It is downloaded at run time and not redistributed here.

**Topics:** tokenization · phrase detection (bigrams such as *crude_oil*, *sri_lanka*) · Word2Vec skip-gram with negative sampling · FastText subword embeddings · cosine similarity · analogies · out-of-vocabulary words · t-SNE · document vectors · silhouette score · embeddings vs TF-IDF.

## Nearest neighbours (Word2Vec, vocabulary 32,284 words)
| Word | Most similar words |
|---|---|
| oil | crude, petroleum, crude_oil, oil_exports, spr |
| football | coaches, soccer_team, soccer, boys', alumni |
| microsoft | microsoft_corp, microsoft's, windows, microsofts, software_giant |
| election | elections, presidential_election, electoral, presidential_poll, presidential_elections |
| virus | worm, worms, variant, bagle, virulent |
| nasa | nasa's, shuttle, space_agency, robotic, space_shuttle |

![t-SNE of word vectors](images/tsne_words.png)

## Classification (train 120,000 / test 7,600, logistic regression)
| Features | Dimensions | Test accuracy | Test macro-F1 |
|---|---|---|---|
| Word2Vec mean vectors (100-d) | 100 | 0.8907 | 0.8905 |
| FastText mean vectors (100-d) | 100 | 0.8895 | 0.8893 |
| TF-IDF 1-2 grams (sparse) | 236,956 | 0.9174 | 0.9172 |

## Key findings
- 3 of 4 analogies work: Paris→France, Berlin→**Germany** · Yankees→baseball, Lakers→**basketball** · Bush→Republican, Kerry→**Democrat**. The one that fails (Microsoft→Gates, Apple→?) is a corpus limitation.
- FastText handles misspellings and unseen words (*footbal* → football, *cyberattackers* → cyberattacks), where Word2Vec has no vector.
- Averaged word vectors blur topics (silhouette 0.175), but 100 dimensions still reach about 89% accuracy. A sparse TF-IDF model with ~237k features is about 2.7 points better: a strong, cheap baseline to beat.

## Repository structure
```
notebooks/news_word_embeddings.ipynb  full analysis (executed, with outputs)
images/                               figures used in this README
results/metrics.json                  metrics, neighbours
data/raw/                             dataset is downloaded here at run time (git-ignored)
```

## Run it

```bash
git clone https://github.com/Aarion90/news-word-embeddings.git
cd news-word-embeddings
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/news_word_embeddings.ipynb
```

---
*Built while attending the AI Engineering Bootcamp at Big Blue Data Academy — an independent practice project on a public dataset.*
*Author: Angelos Stavrakoglou · [LinkedIn](https://www.linkedin.com/in/angelos-stavrakoglou-768286411) · [GitHub](https://github.com/Aarion90) · License: MIT*
