---
type: paper
tags:
  - research/paper
  - research/nlp
year: 2013
status: read
---

# Distributed Representations of Words and Phrases and their Compositionality

**Authors:** Tomas Mikolov, Ilya Sutskever, Kai Chen, Greg Corrado, and Jeffrey Dean
**Year:** 2013
**Arxiv / Link:** https://arxiv.org/abs/1310.4546
**Area:** NLP

---

## Problem
The core of natural language processing tasks is how to have numerical representation for words that can carry semantic meanings. The problem is how to encode efficient numerical representation that encode many linguistic regularities patterns.  

---

## Challenges
Some algorithms like skip-gram were introduced before that paper but they faced some challenges:
- Full softmax is too expensive for large vocabularies.
- Word-level vectors cannot adequately represent idiomatic phrases.

---

## Proposed Solution
The paper extends the skip-gram model with three techniques:
- **Negative sampling:** Replaces full-softmax prediction with binary classification between real word-context pairs and a few sampled negatives. Negatives are drawn from a unigram distribution raised to the 3/4 power. This 3/4 power is chosen by experiments.
- **Frequent-word subsampling:** Discards many occurrences of common words using a frequency-based probability, reducing redundant training examples.
- **Phrase detection:** Merges strongly associated words sequences into single tokens using unigram and bigram counts.

---

## Contributions
- Introduces negative sampling for efficient embedding training..
- Shows that frequent-word subsampling improves speed and often representation quality.
- Extends Skip-gram from words to automatically detected phrases.
- Introduces a 3,218-question phrase-analogy dataset.
- Demonstrates relational and additive structure in the learned vector space

---

## Experimental Results
The model was trained on a one-billion-word corpus and showed the following results:
- Negative sampling achieves up to 61% word-analogy accuracy.
- Subsampling reduces training time substantially. ![image](images/1.png)
- For phrase analogies, hierarchical softmax with subsampling achieves 47%, compared with 19% without it.
- A larger model trained on 6 billion words achieves 66% phrase-analogy accuracy. And even larger model trained on 33 billion words achieves 72% on the same task.
- The model was tested on different phrases and some additive compositionalities examples and it showed interesting closely related words and phrases. ![image](images/2.png)

---

## Strengths
- It introduced simple and computational efficiency methods with huge impact in time and considerable impact on performance.
- The algorithm can scale to billions of training tokens.
- Provided a way to interpret phrases automatically without labeled data or syntactic parser.
- Vector arithmetic provides an interpretable evaluation of learned relations.

---

## Weaknesses / Limitations
- A lot of experiments witnessed changes to several variables simultaneously, making causal attribution difficult.
- Word order is ignored.
- Each word has one context-independent vector, so polysemy is not handled.
- Phrase detection still has some shortages; it is heuristic and cannot represent unseen or flexible phrases.

---

## Personal Notes
This paper is in a series of papers that proposed efficient algorithms to generate quality embeddings for words. This helps in many downstream NLP tasks and causes a breakthrough in the field until new algorithms were introduced that are more context aware of the tokens.

---

## Reproducibility
This paper results is highly reproducible. main formulas and major hyperparameters are provided. There are some missing details such as preprocessing and learning rates, but the code is released if the exact replication is needed.
