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
This wiki contains all information on the Moogle search engine created as part of the final project of Zoekmachines. In this project we use Elastic Search to index the '380,000+ lyrics from MetroLyrics' data set from Kaggle. This data set contains information about 380.000+ songs together with attributes such as title, artist/band name, genre, year and lyrics. Songs have been augmented with Wikipedia URLs (if a page is available) to enable the user to find more information about the songs found by the search engine.

---

## How to use the Moogle search engine demo
1. Make sure the following dependencies have been installed for Python 3 (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
* numpy
2. Download the indexing.zip from the following Google Drive [link](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT). The data set was too large (99 MBs) to fit on github as a single file.
3. Unzip indexing.zip. The folder should contain the _lyrics_aug.csv_ (data) and _metrolyrics_to_index.py_ (indexing script).
4. Run _metrolyrics_to_index.py_ to build the index 'songs'.
5. Now download this Github repository locally as well. 
6. Run the Flask demo by running _routes.py_ (which can be found in the _Demo version.zip_).

---

## Table of Contents  
An in-depth explanation of each part of the search engine can be found in the following sections. We discuss how to use the search engine, how it is implemented in Elastic Search and how our design choices aid the user in finding the songs they are looking for:<br>

[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  

---

## License
The '380,000+ lyrics from MetroLyrics' data set has been published under the **CC BY-SA 4.0** license on [Kaggle](https://www.kaggle.com/gyani95/380000-lyrics-from-metrolyrics). This data has been adapted to include Wikipedia URLs and is shared on this page (all in line with the CC 4.0 license). This data set is redistributed under the same license.<br>

The '380,000+ lyrics from MetroLyrics' has been used for educational purposes only.