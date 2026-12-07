# NLP practicals: notebooks

One short notebook per experiment: the aim, a small diagram of the idea, the code, and viva questions.

| Exp | Notebook | |
|---|---|---|
| 1 | [Text preprocessing](Exp01_Text_Preprocessing.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp01_Text_Preprocessing.ipynb) |
| 2 | [Resume cleaning and Bag of Words](Exp02_Resume_Bag_of_Words.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp02_Resume_Bag_of_Words.ipynb) |
| 3 | [Word embeddings (Word2Vec, GloVe, FastText)](Exp03_Word_Embeddings.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp03_Word_Embeddings.ipynb) |
| 4 | [N-gram next-word prediction](Exp04_Ngram_Next_Word.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp04_Ngram_Next_Word.ipynb) |
| 5 | [Named Entity Recognition and masking](Exp05_NER_Masking.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp05_NER_Masking.ipynb) |
| 6 | [POS tagging: HMM vs BiLSTM-CRF](Exp06_POS_HMM_vs_BiLSTM.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp06_POS_HMM_vs_BiLSTM.ipynb) |
| 7 | [Constituency parsing with Benepar](Exp07_Constituency_Parsing_Benepar.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp07_Constituency_Parsing_Benepar.ipynb) |
| 8 | [Dependency vs constituency parsing](Exp08_Dependency_vs_Constituency.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp08_Dependency_vs_Constituency.ipynb) |
| 9 | [Sentiment (VADER) and TF-IDF](Exp09_Sentiment_VADER_TFIDF.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp09_Sentiment_VADER_TFIDF.ipynb) |
| 10 | [Machine translation: rule-based vs neural](Exp10_Machine_Translation.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp10_Machine_Translation.ipynb) |
| 11 | [Restaurant booking chatbot](Exp11_Booking_Chatbot.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp11_Booking_Chatbot.ipynb) |
| 12 | [Question generation with T5](Exp12_Question_Generation_T5.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp12_Question_Generation_T5.ipynb) |
| 13 | [Summarization and prompt engineering](Exp13_Summarization_Prompt_Engineering.ipynb) | [Open in Colab](https://colab.research.google.com/github/Hashim-Bhagad/nlp-practicals/blob/main/Exp13_Summarization_Prompt_Engineering.ipynb) |

## Run locally

```bash
cd ~/nlp
.venv/bin/jupyter lab colab_notebooks
```

Each notebook already points at the right kernel:

| Kernel | Environment | Used by |
|---|---|---|
| Python (NLP practicals) | `~/nlp/.venv` (Python 3.12) | Exp 1–6, 8–13 |
| Python (NLP Exp 7 benepar) | `~/nlp/.venv-benepar` (Python 3.11, transformers 4.39) | Exp 7 |

Exp 7 has its own environment because Benepar only works with `transformers<4.40`, while Flair and the other models need a newer version.

Both kernels are registered for your user, so VS Code and any other Jupyter front end will list them too.

## Rebuild the environments

```bash
cd ~/nlp
uv venv --python 3.12 .venv
uv pip install --python .venv torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python .venv -r colab_notebooks/requirements.txt pip
.venv/bin/python -m ipykernel install --user --name nlp-practicals --display-name "Python (NLP practicals)"

uv venv --python 3.11 .venv-benepar
uv pip install --python .venv-benepar torch --index-url https://download.pytorch.org/whl/cpu
uv pip install --python .venv-benepar -r colab_notebooks/requirements-benepar.txt pip
.venv-benepar/bin/python -m ipykernel install --user --name nlp-benepar --display-name "Python (NLP Exp 7 benepar)"
```

Then install the spaCy model in each one (`<env>/bin/python -m spacy download en_core_web_sm`).

## Run on Colab

Upload a notebook (File → Upload notebook). Colab may say the runtime is unrecognised and switch to its default Python 3; that is expected. The `%pip install` cells install anything Colab is missing.
