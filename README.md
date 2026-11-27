# NLP Lab Practicals 1–10 — Jupyter Notebooks

These ten notebooks are based on the corresponding Practical/Assignment sections in the supplied **NLP Lab Assignments 1–12 compact PDF**. They keep the same practical topics, sample datasets and main procedures, while adding notebook-friendly checks and execution notes.

## Files

1. `Practical_01_NLP_Environment.ipynb` — NLTK, spaCy, Gensim Word2Vec and Hugging Face sentiment analysis.
2. `Practical_02_Text_Preprocessing.ipynb` — normalization, tokenization, stop-word removal, stemming and lemmatization.
3. `Practical_03_Regex_Extraction.ipynb` — extraction and validation of emails, URLs, phones, dates and hashtags.
4. `Practical_04_BoW_Ngrams.ipynb` — Bag-of-Words, N-gram frequency, sparsity and Zipf's law using Emma.
5. `Practical_05_Morphology_POS.ipynb` — morphological features, POS tags and NLTK tagger evaluation.
6. `Practical_06_NER_Spacy.ipynb` — spaCy NER, EntityRuler, IOB tags and precision/recall/F1 evaluation.
7. `Practical_07_Parsing_CFG_PCFG.ipynb` — CFG ambiguity, PCFG/Viterbi parsing, Penn Treebank and dependency parsing.
8. `Practical_08_Semantic_Similarity.ipynb` — WordNet measures, GloVe similarity, analogies and sentence similarity.
9. `Practical_09_Ngram_LSTM_Language_Model.ipynb` — MLE/Laplace/Kneser–Ney N-Grams and an LSTM language model.
10. `Practical_10_Reuters_Text_Classification.ipynb` — Reuters topic classification with BoW/TF-IDF and three classifiers.

## How to run

1. Extract the ZIP file.
2. Open Jupyter Notebook or JupyterLab in the extracted folder.
3. Open one practical notebook and select the Python 3 kernel.
4. Run the notebook from the first cell to the last cell. Each notebook has its own installation cell, so you can run the practical independently.

Use a working internet connection for first-time model and corpus downloads. Run notebooks one at a time; Practical 8 and Practical 9 need significantly more disk space/RAM than the others.

## Important runtime notes

- **Practical 1:** downloads the spaCy `en_core_web_sm` model and the Hugging Face DistilBERT sentiment model on first use.
- **Practical 4, 5, 7, 9 and 10:** download NLTK Gutenberg, Treebank or Reuters data as required.
- **Practical 7:** learns the PCFG from the first 500 Penn Treebank parses by default. Set `TREEBANK_LIMIT = None` to use all available parsed trees (higher runtime and memory use).
- **Practical 8:** downloads `glove-wiki-gigaword-100` and spaCy `en_core_web_md`. The GloVe vectors are a sizeable model download. Full WordSim-353 and Google analogy evaluations are optional: put `wordsim353.csv` (columns `Word 1`, `Word 2`, `Human (mean)`) and/or `questions-words.txt` in the notebook folder.
- **Practical 9:** `FAST_MODE = True` runs a reduced Emma subset and a short LSTM training run. Change it to `False` for the full source-corpus split and up to 15 epochs. The N-Gram section works without TensorFlow. To run the LSTM section, install TensorFlow in the active kernel (`%pip install tensorflow`), restart the kernel, and rerun.
- **Practical 10:** `FULL_TUNING = False` runs a reduced 3-fold parameter search. Change it to `True` for the five-fold, broader grid search in the source practical.
- First-time model downloads can fail behind a proxy/firewall or with restricted disk space. Rerun the specific download cell after resolving the connection issue.

## Student details

- Name: Anshul Deshmukh
- Division: AIA 5
- Batch: A
- Roll No.: 04
- Enrollment No.: ADT23SOCB0153

## Validation performed

The notebook files are generated with valid Jupyter metadata and their Python code cells are syntax-checked. Pure/local logic is smoke-tested separately. Large external model downloads and full corpus training are not claimed as completed in this build environment; they run on the user's machine when the relevant resources are downloaded.
