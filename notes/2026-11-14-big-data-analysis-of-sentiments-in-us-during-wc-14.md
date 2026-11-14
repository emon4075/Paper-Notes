---
title: "World Cup 2014 in the Twitter World: A big data analysis of sentiments in U.S. sports fans’ tweets"
authors: "Yang Yu, Xiao Wang"
venue: "Computers in Human Behavior"
year: 2015
url: "https://doi.org/10.1016/j.chb.2015.01.075"
area: "nlp"
depth: skim
date_read: "2026-11-14"
---

<!--
area:      ml | nlp | security
depth:     deep | skim
date_read: YYYY-MM-DD
Save as notes/YYYY-MM-DD-short-slug.md, then run: python scripts/update_index.py
-->

## What problem

<!-- The question the paper is actually trying to answer, in my own words. -->
The paper tried to answer the changes of real-time sentiments among the US sports fan across US vs Opponent matches and Other vs Other matches by analyzing Tweets. It proved the disposition theory as well in the context of WC 14.   

## Prior work and its gap

<!-- What people did before, and the specific thing it couldn't do. -->
Previous studies showed that sports fans use social media for emotional release, but they relied on surveys, controlled lab experiments (which lack real-world ecological validity due to artificial settings and the Hawthorne effect). As a result, prior work could not observe and measure fans' authentic, large-scale emotional reactions as they naturally unfolded during live games.

## Method in 3 sentences

<!-- No more than three. If it takes more, I haven't understood it yet. -->
The researchers collected the using Twitter API and cleaned the data (e.g. stripped usernames, urls, hashtags etc) with NLTK. NRC Word-Emotion Association lexicon was used to measure the specific emotions including anger, fear, joy, sadness, disgust, surprise, trust, and anticipation. An application created with R was employed to extract features related to the NRC lexicon from a given tweet and then calculated  score for each emotion by counting the words that matched the eight categories.

## Data and metrics

<!-- Datasets, splits, and what is being measured. -->
The researchers used data from Twitter. They collected the geotagged data from US based tweets. For each tweet or retweet, they parsed several key properties such as user’s screen name, user ID, post time (Greenwich Mean Time, GMT), retweet frequency as well as the content. 

## Headline result

<!-- The one number worth remembering, with what it's compared against. -->
In U.S. matches, fans' fear (0.14–0.20 words/tweet) and anger (0.13–0.19 words/tweet) increased when opponents scored and dropped when the U.S. scored. While, in non U.S. matches, positive emotions dominated—anticipation (0.48) and joy (0.41) were roughly 3× higher than fear (0.15) and anger (0.14). This shows that team fanship triggers high-stakes negative anxiety while neutral sport viewing drives steady enjoyment.

## What I learned that I didn't know

<!-- The part that changed my mental model, not a summary of the abstract. -->
I didn't know about this big data based real-time approach as well as the disposition theory.

## What I'm unsure about

<!-- Claims I can't evaluate, experiments I'd want, things that smell off. -->
As the dataset is not publicly disclosed I can't look at the dataset for further verification. However, the dataset would have helped the community to reproduce the results. The curves fluctuates so much so a careful observation is much needed.

## Terms I had to look up

<!-- Vocabulary, with short definitions, so the next paper is cheaper. -->
- **Disposition Theory** - Disposition Theory is a media psychology principle stating that a viewer's emotional reaction and enjoyment during a game or story depend directly on how strongly they like or dislike the people or teams involved and whether those sides succeed or fail.
- **Hawthorne Effect** - The tendency of people to modify or pretend their behavior simply because they know they are being observed. This effect is mostly seen in lab environment surveys where the participant modifies his behavior.
- **Big Data Approach** - A big data approach is a research or analytical method that uses computational tools to collect, process, and analyze massive volumes of real-time, unstructured data (such as millions of social media posts, sensor logs, or transaction records) to uncover patterns in human behavior or events—rather than relying on small, manually collected samples like surveys or lab experiments.

## Future Scopes

<!-- Any future directions possible from the paper -->
+ We can consider the live streaming comments of the fans.
+ Consider the whole WC and World context.
+ Consider club football events like derbies, UCL finals etc.
+ Applying and comparing Decisions Models like JEV etc.
