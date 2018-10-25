## Welcome to the Zoekmachines Elastic Search Assignment wiki!

---

**Names**: David Wessels (11323272), Nathan de Bruijn (11030399), Thomas Bellucci (11257245), Tim Frohlich (11233982)<br>
**Slides**: [presentation](presentation_link)

---

## TL;DR
Using Elastic Search to index the _380,000+ lyrics from MetroLyrics_ data set from _Kaggle_. The MetroLyrics data set contains for each of 380.000 songs attributes such as title, artist, genre, year and lyrics. Additionally, _Wikipedia_ has been scraped to obtain links for (popular) songs.

---

## Usage
1. make sure the following dependencies have been installed (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
2. Run _metrolyrics_to_index.py_ in the _indexing_ folder (this ensures that you have the data into the correct index in elastic search).
3. run routes.py (i.e. the Flask demo)

---

An in-depth explanation of each part of the search engine can be found on the following pages:

## Table of Contents  
[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  