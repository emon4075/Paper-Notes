---
title: "CricBakko: A New Bangla Dataset on Bangladesh Cricket for Sentiment Analysis"
authors: "Biswas, Bijoy and Shanto, Md. Shuhayel Alom and Masum, Sumon Ahmed and Limon, Md. Shamihul Islam Khan and Rafee, Md. Mushtaq Shahriyar and Hasan, Md. Mahfujul"
venue: "2nd International Conference on Next-Generation Computing, IoT and Machine Learning (NCIM)"
year: 2025
url: "https://www.doi.org/10.1109/ncim65934.2025.11160196"
area: "nlp"
depth: skim
date_read: "2026-11-28"
---

<!--
area:      ml | nlp | security
depth:     deep | skim
date_read: YYYY-MM-DD
Save as notes/YYYY-MM-DD-short-slug.md, then run: python scripts/update_index.py
-->

## What problem

<!-- The question the paper is actually trying to answer, in my own words. -->
This paper is trying to introduce a novel and annotated Bengali dataset on Bangladesh Cricket for sentiment analysis, fan research and sports analytics.

## Prior work and its gap

<!-- What people did before, and the specific thing it couldn't do. -->
Bengali despite being a low resource language, there had been intensive research on sentiment analysis. However, the sports domain in Bengali remained quite unexplored. To address this there were already some datasets available including ABSA and extended ABSA which includes Bengali text only while excludes Banglish. However, there is a dataset by Tanjim Mahmud which includes cricket specific comments from social media but with only three sentiments annotated (positive, negative, neutral). However, this paper addresses this gap and propose a dataset with four sentiments including positive, negative, neutral and off-topic. 

## Method in 3 sentences

<!-- No more than three. If it takes more, I haven't understood it yet. -->
The authors first employed Google App Script to fetch comments from YouTube and Apify to fetch from Facebook. Then applied some preprocessing steps including cleaning, annotation, review, punctuation removal, tokenization etc. Then six machine learning models were trained and tested.

## Data and metrics

<!-- Datasets, splits, and what is being measured. -->
The CricBakko dataset is not publicly released in any online repository. However, the authors used a 60/40, 65/35, 70/30, 75/25, 80/20 split for trainig and testing data. The authors measured the accuracy of predicting the sentiment by each of the six models and reported that.

## Headline result

<!-- The one number worth remembering, with what it's compared against. -->
The highest accuracy of 70.37%, was achieved using Logistic Regression with unigram tokenization on 80% train data. However, the authors excluded the off-topic class and compared it with ABSA.

## What I learned that I didn't know

<!-- The part that changed my mental model, not a summary of the abstract. -->
While working on such data we should keep tokenization techniques like unigram and bigram. They might influence the overall result. This paper shows that more complex n-grams don't automatically win on noisy, short social media comments.

## What I'm unsure about

<!-- Claims I can't evaluate, experiments I'd want, things that smell off. -->
The dataset is not publicly released I can't verify their claims regarding annotations and experiment numbers. 

## Terms I had to look up

<!-- Vocabulary, with short definitions, so the next paper is cheaper. -->
- **Lexicon** - A lexicon is just a structured vocabulary or word-level cheat sheet that helps either humans or algorithms understand what specific words mean or carry in a given context.
- **Google Apps Script** - A lightweight coding platform built right inside Google Workspace (Docs, Sheets, Gmail). It uses JavaScript and lets you write mini-programs to automate tasks—like telling a Google Sheet, "Go talk to YouTube, fetch the comments for Video X, and paste them into Column A."
- **TF-IDF** - TF-IDF stands for Term Frequency–Inverse Document Frequency. It is a mathematical scoring method used to figure out how important a specific word is to a single document compared to a whole collection of documents. Since computers can't "read" English or Bengali like we do, TF-IDF converts text into numbers—giving high scores to unique, meaningful keywords and low scores to boring, everyday filler words (like "the", "is", "and").
- **Tokenization (Unigram, Bigram)** - Tokenization chops sentences into bite-sized pieces; using unigrams (1 word) alongside bigrams (2 adjacent words) ensures the model captures both individual keywords and two-word context like negations. 

## Future Scopes

<!-- Any future directions possible from the paper -->
+ Specific cricket tournament like work (WC, Asia Cup or BPL).
+ Beyond cricket football could also be another aspect in low resource language.
+ Explainability could enhance the results interpretation.
+ Neural Network based techniques could increase the performace.
+ Utlizing the emojis present in the dataset.
+ Expand sources accross Instagram, Twitter etc.
