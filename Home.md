## Welcome to the Search Engine Assignment wiki!

---

**Group members and student IDs**:<br>
David Wessels (11323272), <br>
Nathan de Bruijn (11030399), <br>
Thomas Bellucci (11257245), <br>
Tim Frohlich (11233982)<br>

**Presentation**: [link](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/Zoekmachines_Presentatie.pdf)

---

## TL;DR
This wiki contains all information on the **Moogle search engine** created as part of the final project for the course _Zoekmachines_ of the university of Amsterdam (UvA). In this project we use the Python API for **Elasticsearch** to build a search engine for the **380,000+ lyrics from MetroLyrics** data set from Kaggle. This data set contains information about more than 380.000 songs together with attributes such as title, artist / band name, genre, year of release and song lyrics. Additionally, songs have been augmented with Wikipedia URLs to enable the user to find more information about the songs found by the search engine.

---

## Table of Contents  
An in-depth explanation of each part of Moogle can be found in the following sections. We discuss how to use the search engine demo we have created, how it is implemented with Elastic Search and how our UI design choices aid the user in finding the songs they are looking for:<br>

[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Query-Results-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  

Since we have done some extra work, a small section is devoted to the process of linking Wikipedia pages with the Metrolyrics data set. Some notes on indexing are also briefly discussed:  
[7. Linking Wikipedia with Metrolyrics and Indexing](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Wikipedia-Linking-and-Indexing)

---

## Demo usage
A demo version of the search engine is provided (_Demo version.zip_). To use it, the following steps have to be taken:
1. Make sure the following dependencies have been installed for Python 3 (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
* numpy
2. Make sure the latest version of Elasticsearch (6.4.2) has been downloaded and extracted somewhere on your machine.
3. Start up Elasticsearch by opening a terminal, _cd_-ing into _elasticsearch-6.4.2/_ and running _./bin/elasticsearch_.
4. Download the indexing.zip from the following Google Drive [link](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT) and extract it (It should contain _lyrics_aug.csv_ and _metrolyrics_to_index.py_). The file size was too large (99 MB) to fit on Github as a single file and is therefore hosted on Google Drive. 
5. Run _metrolyrics_to_index.py_ to build the index called _songs_ containing the index needed to run the demo.

At this point, the index has been created. The previous 5 steps do not have to be repeated again. Having created the index, it is now possible to run the Moogle demo:<br>

6. Make sure that Elasticsearch is (still) running.<br>
7. Download the Flask demo _Demo version.zip_ from this repository and extract it. <br>
8. Run the Flask demo using the command: _sudo python3 routes.py_. <br>_routes_.py can be found in the new _Demo version_ folder. <br>
9. Open http://127.0.0.1:5000/ in the browser to view the demo.

---

## License
The '380,000+ lyrics from MetroLyrics' data set has originally been published under the **CC BY-SA 4.0** license on [Kaggle](https://www.kaggle.com/gyani95/380000-lyrics-from-metrolyrics). This data has been adapted by us to include Wikipedia URLs and can be found in the [Drive](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT) (all in line with the CC 4.0 license). Because of this license, the augmented data set is redistributed under the same license.<br>

The '380,000+ lyrics from MetroLyrics' has been used for educational purposes only.