<p align="center"><img src="images/header.svg" alt="Word embeddings on news: Word2Vec & FastText" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![gensim](https://img.shields.io/badge/gensim-4B8BBE?style=for-the-badge&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/news-word-embeddings/blob/main/notebooks/news_word_embeddings.ipynb)

</p>

<h3 align="center">Word embeddings on news: Word2Vec & FastText</h3>

Learning dense word vectors from 120,000 news snippets (AG News), exploring what they capture, and using them as features for topic classification.

<table align="center"><tr>
<td align="center" width="25%"><h2>📚<br>120k</h2><sub>news snippets</sub></td>
<td align="center" width="25%"><h2>🔤<br>32k</h2><sub>word vocabulary</sub></td>
<td align="center" width="25%"><h2>🧭<br>3 / 4</h2><sub>analogies solved</sub></td>
<td align="center" width="25%"><h2>🎯<br>89%</h2><sub>accuracy with 100-d vectors</sub></td>
</tr></table>

**Dataset:** AG News (Zhang, Zhao & LeCun, *Character-level Convolutional Networks for Text Classification*, NeurIPS 2015): World, Sports, Business, Sci/Tech. It is downloaded at run time and not redistributed here.

**Topics:** tokenization · phrase detection (bigrams such as *crude_oil*, *sri_lanka*) · Word2Vec skip-gram with negative sampling · FastText subword embeddings · cosine similarity · analogies · out-of-vocabulary words · t-SNE · document vectors · silhouette score · embeddings vs TF-IDF.

## 🧭 Nearest neighbours (Word2Vec, vocabulary 32,284 words)
| Word | Most similar words |
|---|---|
| oil | crude, petroleum, crude_oil, oil_exports, spr |
| football | coaches, soccer_team, soccer, boys', alumni |
| microsoft | microsoft_corp, microsoft's, windows, microsofts, software_giant |
| election | elections, presidential_election, electoral, presidential_poll, presidential_elections |
| virus | worm, worms, variant, bagle, virulent |
| nasa | nasa's, shuttle, space_agency, robotic, space_shuttle |

<p align="center"><img src="images/tsne_words.png" alt="t-SNE of word vectors" width="85%"></p>
## 📊 Classification (train 120,000 / test 7,600, logistic regression)
| Features | Dimensions | Test accuracy | Test macro-F1 |
|---|---|---|---|
| Word2Vec mean vectors (100-d) | 100 | 0.8907 | 0.8905 |
| FastText mean vectors (100-d) | 100 | 0.8895 | 0.8893 |
| TF-IDF 1-2 grams (sparse) | 236,956 | 0.9174 | 0.9172 |

## 💡 Key findings
- 3 of 4 analogies work: Paris→France, Berlin→**Germany** · Yankees→baseball, Lakers→**basketball** · Bush→Republican, Kerry→**Democrat**. The one that fails (Microsoft→Gates, Apple→?) is a corpus limitation.
- FastText handles misspellings and unseen words (*footbal* → football, *cyberattackers* → cyberattacks), where Word2Vec has no vector.
- Averaged word vectors blur topics (silhouette 0.175), but 100 dimensions still reach about 89% accuracy. A sparse TF-IDF model with ~237k features is about 2.7 points better: a strong, cheap baseline to beat.

## 🗂️ Repository structure
```
notebooks/news_word_embeddings.ipynb  full analysis (executed, with outputs)
images/                               figures used in this README
results/metrics.json                  metrics, neighbours
data/raw/                             dataset is downloaded here at run time (git-ignored)
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/news-word-embeddings.git
cd news-word-embeddings
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/news_word_embeddings.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
