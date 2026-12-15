<div align="center">

# Email Spam Detection

### A naive Bayes spam filter with a desktop window

**Messages are tokenised, stripped of stop words and reduced to the 300 most frequent words; NLTK's naive Bayes classifier learns spam from ham, and a Tkinter window classifies whatever you paste in.**

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![NLTK](https://img.shields.io/badge/NLTK-naive%20Bayes-154F5B?style=for-the-badge)](#)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-1F6FEB?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik00IDRoMTF2MmgtMTF6TTQgOWgxNnYyaC0xNnpNNCAxNGgxNnYyaC0xNnpNNCAxOWgxMXYyaC0xMXoiLz48L3N2Zz4=&logoColor=white)](https://deepwiki.com/Keerthivasan-Venkitajalam/email-spam-detection-ml)

[How it works](#how-it-works) • [Run it](#run-it) • [Files](#files)

</div>

---

## How it works

`EmailSpamPreload.py`:

1. Reads labelled messages from `spamsms-1.csv` (columns `message` and `label`).
2. Lower-cases and tokenises each message, keeping alphabetic words that are not English stop words.
3. Builds a vocabulary of the 300 most frequent words. Each message becomes 300 yes/no features: does it contain the word?
4. Trains `nltk.NaiveBayesClassifier` on those features.

`EmailSpamRun.py` opens a window with a text box and a **Classify** button that shows the predicted label.

## Run it

```bash
pip install nltk
unzip emailspamfinal.zip
python EmailSpamRun.py
```

Edit `csv_file_path` at the top of `EmailSpamPreload.py` to point to `spamsms-1.csv` first; it is set to the path on the original author's machine. The first run downloads NLTK's stop-word list and tokenizer.

## Files

| File | What it is |
|---|---|
| `emailspamfinal.zip` | the two scripts and the dataset |
| `Discrete Math Project Report AIE A Group 6.docx` | report: the probability behind naive Bayes |
| `Email Spam Detection AIE A Group 6 Presentation.pptx` | presentation |

A group course project. No licence has been chosen, so the default copyright applies.
