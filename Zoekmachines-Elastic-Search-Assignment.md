## Welcome to the Zoekmachines Elastic Search Assignment wiki!

---

**Group Members and student IDs**:<br>
David Wessels (11323272), <br>
Nathan de Bruijn (11030399), <br>
Thomas Bellucci (11257245), <br>
Tim Frohlich (11233982)<br>

**Presentation**: [link](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/Zoekmachines_Presentatie.pdf)

---

## TL;DR
This wiki contains all information on the Moogle search engine created as part of the final project of Zoekmachines. In this project we use Elasticsearch to index the '380,000+ lyrics from MetroLyrics' data set from Kaggle. This data set contains information about 380.000+ songs together with attributes such as title, artist/band name, genre, year and lyrics. Songs have been augmented with Wikipedia URLs (if a page is available) to enable the user to find more information about the songs found by the search engine.

---

## Table of Contents  
An in-depth explanation of each part of Moogle can be found in the following sections. We discuss how to use the search engine, how it is implemented in Elastic Search and how our design choices aid the user in finding the songs they are looking for:<br>

[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields)  
[3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds)  
[4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  

---

## Demo usage
A demo version of the search engine is provided. It can be used as follows:
1. Make sure the following dependencies have been installed for Python 3 (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
* numpy
2. Make sure the latest version of Elasticsearch (6.4.2) has been downloaded and extracted somewhere on your machine.
3. Start up Elasticsearch by opening a terminal, cd-ing into _elasticsearch-6.4.2/_ folder and running _./bin/elasticsearch_.
4. Download the indexing.zip from the following Google Drive [link](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT) and extract it (It should contain _lyrics_aug.csv_ and _metrolyrics_to_index.py_). The file size was too large (99 MB) to fit on Github as a single file and is therefore hosted in Google Drive. 
6. Run _metrolyrics_to_index.py_ to build the index 'songs'.<br>
7. Now download the Flask demo _Demo version.zip_ locally as well and extract it. 
8. Run the Flask demo by running _routes.py_ in a separate terminal (which can be found in the _Demo version.zip_).
9. Open http://127.0.0.1:5000/ to view the demo.

---

## License
The '380,000+ lyrics from MetroLyrics' data set has been published under the **CC BY-SA 4.0** license on [Kaggle](https://www.kaggle.com/gyani95/380000-lyrics-from-metrolyrics). This data has been adapted to include Wikipedia URLs and is shared on this page (all in line with the CC 4.0 license). This data set is redistributed under the same license.<br>

The '380,000+ lyrics from MetroLyrics' has been used for educational purposes only.