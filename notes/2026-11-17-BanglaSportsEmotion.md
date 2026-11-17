---
title: "BanglaSportsEmotion: A Sports-Focused Bangla Sentiment Corpus with Transformer and Classical Machine Learning Benchmarks"
authors: "Soumik Paul Jisun, Md. Jalal Uddin Chowdhury, Md. Mahdi Hossain Hira, Tajwar Elahi Choudhury, and Estheak Ahmed Rahe"
venue: "28th International Conference on Computer and Information Technology (ICCIT)"
year: 2025
url: "https://www.doi.org/10.1109/ICCIT68739.2025.11491620"
area: "nlp"
depth: skim
date_read: "2026-11-17"
---

<!--
area:      ml | nlp | security
depth:     deep | skim
date_read: YYYY-MM-DD
Save as notes/YYYY-MM-DD-short-slug.md, then run: python scripts/update_index.py
-->

## What problem

<!-- The question the paper is actually trying to answer, in my own words. -->
Existing sports sentiment datasets are mostly built around cricket. But this paper tries to address the gap of sentiment analysis including Joy, Anger, Support and Toxic in sports of low resource Bengali language. Which includes football, cricket, volleyball from different Facebook and YouTube sources including T Sports, BDCricTime, RabbitholeBD Sports etc.

## Prior work and its gap

<!-- What people did before, and the specific thing it couldn't do. -->
Prior works on sentiment analysis in Bengali is quite large enough but a very few of them investigates the fans sentiments. However, in Bengali there are some handful amount of work on that which includes cricket as their central focus (Rabeya et. al and Mahmud et. al). Additionally there are YouTube fans sentiments analysis in high resource languages. Most of their studies were focused on binary level data. But none of them address sports as whole for low resource language like Bengali focusing on multi class sentiment analysis. 

## Method in 3 sentences

<!-- No more than three. If it takes more, I haven't understood it yet. -->
The authors collected about 16000 data points and retained 8582 high quality and suitable data points then annotated and computed the Cohen's Kappa. The authors used 3 pretrained transformer based BERT models as well as some baseline ML models and used Optuna for hyperparameter optimization. Moreover, they used 20 epochs on NVIDIA T4 GPU with ReduceLROnPlateau scheduler, and gradient clipping and explained the result using LIME. 

## Data and metrics

<!-- Datasets, splits, and what is being measured. -->
The BanglaSportsEmotion corpus is comprised of 8582 high quality and suitable data points with Cohen's Kappa score of 0.906 and 0.893. The dataset was split into 70% for training, 10% for validation and 20% for testing. The authors measured the Accuracy, Precision, Recall, F1-Score, Confusion Matrix and McNemar's Test. Additionally, they showed the LIME analysis with an example. 

## Headline result

<!-- The one number worth remembering, with what it's compared against. -->
BanglaBERT achieved the highest performance with 80% accuracy, 0.81 precision, 0.80 recall and 0.81 F1-score. IndicBERTv2 was also close to BanglaBERT with 78% accuracy and 0.78 F1-score. However, XLM-RoBERTa witnessed the lowest accuracy alongside other metrics. Moreover, the authors mentioned that there was semantic overlap between the Toxic and Anger class.

## What I learned that I didn't know

<!-- The part that changed my mental model, not a summary of the abstract. -->
I didn't know the LIME interpretation much clear before this paper with such intuitive example. I also learned many new terms that I used to overlook. Which I included in [Terms I had to look up](#terms-i-had-to-look-up)

## What I'm unsure about

<!-- Claims I can't evaluate, experiments I'd want, things that smell off. -->
The authors did not provide the per annotator's annotation in the dataset to verify whether the Cohen's Kappa was legit or fabricated. 

## Terms I had to look up

<!-- Vocabulary, with short definitions, so the next paper is cheaper. -->
- **GloVe** - GloVe (Global Vectors for Word Representation) is an unsupervised learning algorithm developed by Stanford researchers in 2014 to generate dense, static word embeddings to represent words into numbers. 
- **BERT** - BERT (Bidirectional Encoder Representations from Transformers) is a deep learning language model designed to understand the meaning of words by looking at their surrounding context from both directions (left-to-right and right-to-left) simultaneously.
- **LIME** - Complex models like BanglaBERT are often called "black boxes"—you feed a sentence in, and an answer (Toxic or Support) comes out, but the math inside is too complex for humans to read directly. LIME opens that box so you can verify whether the AI is making decisions for the right reasons or just guessing based on coincidence.
- **Optuna** - Optuna is an automated software tool that finds the best settings (called hyperparameters) to make a machine learning model perform as accurately as possible.
- **Dropout Rate** - During each step of training, the model randomly turns off (drops) a percentage of its internal neurons so they cannot send signals. **Intuitive Analogy:** Imagine a basketball team where one star player always scores all the points, so the rest of the team gets lazy. If the coach randomly benches the star player during practice, the other players are forced to step up and learn the game. Similarly, dropout stops a few neurons from dominating, forcing the whole network to share the work.
- **Weight Decay** - Inside an AI model, connections between neurons have numerical values called weights that determine how strongly one word or feature influences a decision. Weight decay gently shrinks these numbers slightly during every update, preventing any single weight from growing massive.
- **ReduceLROnPlateau** - A scheduler that automatically lowers the learning rate(LR) (how big of a step the model takes when updating its knowledge) whenever the model's progress stalls on a "plateau".
- **Gradient Clipping** - A safety cap that prevents internal mathematical updates (called gradients) from becoming absurdly large during a single training step.
- **FastText** - FastText is a tool developed by Facebook (Meta) that turns words into numbers (word embeddings) so a machine learning model can understand them—with a special superpower: it breaks words down into smaller chunks of letters (subwords) instead of treating every word as a single, rigid unit. It is a fast, lightweight neural network model that can either do the classification itself or prepare numerical features for other models to use.
- **McNemar's Test** - McNemar's test is a statistical test used to check whether two machine learning models have a genuinely different error rate on the exact same test dataset, or if one model only got a slightly higher score by pure luck.
- **Cohen's Kappa** - Cohen's Kappa ($\kappa$) is a statistical metric used to measure inter-annotator agreement—how consistently two or more human labelers assign the same categories to the same data, while accounting for agreement that could happen purely by random chance.

## Future Scopes

<!-- Any future directions possible from the paper -->
+ Making a dataset that is an event-specific like FIFA World Cup, ICC World Cup or Olympics.
+ Increase the number of labels from 4 (Joy, Toxic, Anger, Support).
+ Analyzing personal attacks on the players, referees and opposing team.
+ Handling Code Mixed Bangla (Banglish) and Emojis.
+ Context aware sentiment modeling.