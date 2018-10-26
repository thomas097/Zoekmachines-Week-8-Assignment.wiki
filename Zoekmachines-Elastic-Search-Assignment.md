## Welcome to the Zoekmachines Elastic Search Assignment wiki!

---

**Names**:<br>
David Wessels (11323272), <br>
Nathan de Bruijn (11030399), <br>
Thomas Bellucci (11257245), <br>
Tim Frohlich (11233982)<br>

**Presentation**: [link](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/Zoekmachines_Presentatie.pdf)

---

## TL;DR
This wiki contains all information on the Moogle search engine created as part of the course Zoekmachines. In this project we use Elastic Search to index the '380,000+ lyrics from MetroLyrics' data set from Kaggle. This data set contains information about 380.000+ songs together with attributes such as title, artist/band name, genre, year and lyrics. (Popular) songs have been augmented with Wikipedia URLs to enable the user to find more information about the songs when available.

---

## Demo Usage
1. Make sure the following dependencies have been installed for Python 3 (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
2. Download the indexing.zip from the following Google Drive [link](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT).
3. Unzip indexing.zip. It should contain the _lyrics_aug.csv_ and _metrolyrics_to_index.py_ (which is used to index the csv). _lyrics_aug.csv_ contains the augmented Metrolyrics data set and _metrolyrics_to_index.py_ is used to create an index from this data set.
3. Run _metrolyrics_to_index.py_ to ensure that there is an index to search through (namely the songs index).
3. Run _routes.py_ (Flask demo)

---

## Table of Contents  
An in-depth explanation of each part of the search engine (that is each question of the assignment) can be found on the following pages:<br>
[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  

## References
All material is owned by Metrolyrics. The data is used for educational purposes only.
The unaltered data set (that is, without Wikipedia URLs) can be found on [Kaggle](https://www.kaggle.com/gyani95/380000-lyrics-from-metrolyrics).