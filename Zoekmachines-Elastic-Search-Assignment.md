## Welcome to the Zoekmachines Elastic Search Assignment wiki!

---

**Names**:<br>
David Wessels (11323272), <br>
Nathan de Bruijn (11030399), <br>
Thomas Bellucci (11257245), <br>
Tim Frohlich (11233982)<br>

**Slides**: [presentation](presentation_link)

---

## TL;DR
Using Elastic Search to index the '380,000+ lyrics from MetroLyrics' data set from Kaggle. This data set contains information about 380.000+ songs together with attributes such as title, artist/band name, genre, year and lyrics. (Popular) songs have been augmented with Wikipedia URLs to enable the user to find more information about the songs.

---

## Usage
1. make sure the following dependencies have been installed (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
2. Run _metrolyrics_to_index.py_ in the _indexing_ folder (this ensures that the data set is correctly loaded as an index into elastic search).
3. Run _routes.py_ (Flask demo)

---

## Table of Contents  
An in-depth explanation of each part of the search engine can be found on the following pages:<br>
[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  