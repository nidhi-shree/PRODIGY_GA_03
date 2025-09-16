## Text Generation with Markov Chains

## Overview

This project implements a **text generation algorithm using Markov chains**. The model predicts the next word in a sequence based on the probability of occurrence following the previous words. This is a **word-level Markov model**, which analyzes the frequency of word sequences in a given corpus to generate coherent text.

---

## Features

* Load and preprocess text from classic literature (Gutenberg corpus).
* Build a **Markov chain model** for text generation.
* Generate random sentences based on the statistical properties of the training text.
* Adjustable chain order for more or less context in the generated text.
* Clear demonstration of word-level probabilities in action.

---

## Libraries Used

* `nltk` — for text corpus and preprocessing.
* `spacy` — optional for advanced tokenization.
* `markovify` — for building the Markov chain model.
* `re` — for basic text cleaning.

---

## Installation

Install the required libraries using:

```bash
!pip install nltk
!pip install spacy
!pip install markovify
!python -m spacy download en_core_web_sm
```

---

## Usage

1. **Load and preprocess text**

   * Use NLTK’s Gutenberg corpus or any custom text file.
   * Clean and tokenize the text.

2. **Build the Markov model**

   ```python
   import markovify

   text_model = markovify.Text(cleaned_text)
   ```

3. **Generate text**

   ```python
   generated_sentence = text_model.make_sentence()
   print(generated_sentence)
   ```

4. **Optional:** Adjust sentence length or chain order for variation.

---

## References

* [Text Generation with Markov Chains — Towards Data Science](https://towardsdatascience.com/text-generation-with-markov-chains-an-introduction-to-using-markovify-742e6680dc33/)
* [Predictive Text and Text Generation — GitHub](https://github.com/aparrish/predictive-text-and-text-generation/blob/master/predictive-text-and-text-generation.ipynb)

---

## Notes

* The model is **probabilistic**, so generated sentences may sometimes be nonsensical.
* Increasing the **order of the chain** (number of previous words considered) generally improves coherence.
* This implementation focuses on **word-level generation**.

---
