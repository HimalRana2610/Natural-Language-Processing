# Assignment 1: Tokenization and Corpus Statistics

## Overview

This assignment demonstrates basic Natural Language Processing (NLP) techniques using the Gujarati language corpus from the IndicCorpV2 dataset. The main tasks include sentence and word tokenization, storing tokenized data, and calculating corpus statistics.

## Steps Performed

1. **Dataset Loading**
	- The IndicCorpV2 Gujarati corpus is loaded using the `datasets` library.

2. **Sentence Tokenization**
	- Sentences are extracted from paragraphs using regular expressions.
	- Tokenized sentences are saved to `Q1_tokenized_sentences.txt`.

3. **Word Tokenization**
	- Each sentence is further tokenized into words using custom regex patterns.
	- Tokenized words are saved to `Q1_tokenized_sentences_from_words.txt`.

4. **Corpus Statistics**
	- The following statistics are computed and displayed:
	  - Total number of sentences
	  - Total number of words
	  - Total number of characters
	  - Average sentence length (in words)
	  - Average word length (in characters)
	  - Type/Token Ratio (TTR)

## Files

- `Q1.ipynb`: Jupyter notebook containing all code for tokenization and statistics.
- `Q1_tokenized_sentences.txt`: Output file with one sentence per line.
- `Q1_tokenized_sentences_from_words.txt`: Output file with tokenized words for each sentence.
- `Assignment - 1.pdf`: Assignment instructions.

## Requirements

- Python 3.x
- `datasets` library
- Jupyter Notebook

## How to Run

1. Activate the Python environment:
	```powershell
	.\env\Scripts\Activate.ps1
	```
2. Open `Q1.ipynb` in Jupyter Notebook.
3. Run all cells to perform tokenization and view corpus statistics.