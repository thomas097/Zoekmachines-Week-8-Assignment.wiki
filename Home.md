## Welcome to the Search Engine Assignment wiki!

---

**Group members**:<br>
David Wessels (11323272), <br>
Nathan de Bruijn (11030399), <br>
Thomas Bellucci (11257245), <br>
Tim Frohlich (11233982)<br>

**Presentation**: [link](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/Zoekmachines_Presentatie.pdf)

**Coursera Honor Code**:<br>
[Link 1](https://i.imgur.com/5agchtw.jpgm) and 
[Link 2](https://i.imgur.com/kBjXR2Q.jpg)

---

## TL;DR
This wiki contains all information on the **Moogle search engine** created as part of the final project for the course _Zoekmachines_ of the university of Amsterdam (UvA). In this project we use the Python API for **Elasticsearch** to build a search engine for the **380,000+ lyrics from MetroLyrics** data set from Kaggle. This data set contains information about more than 380.000 songs together with attributes such as title, artist / band name, genre, year of release and song lyrics.<br>
The search engine implements various features such as advanced **multi-field search**, a **timeline**, **word clouds** and **faceted search**. Additionally, songs have been augmented with **Wikipedia URLs** to enable the user to find more information about the songs found by the search engine.

---

## Table of Contents  
An in-depth explanation of each part of the assignment can be found in the following sections. We discuss the Moogle UI, how it is implemented under the hood with Elasticsearch and how our design choices aid the user in finding the songs they are looking for:<br>

[1. Google-like Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP)  
[2. Advanced Search with Multiple Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Multiple-Fields)  
[3. Query Results as Word Clouds](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Query-Results-as-WordClouds)  
[4. Timelines](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)  
[5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)  
[6. Search Engine Evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)  

A small section is devoted to the process of linking Wikipedia pages with the Metrolyrics data set. Some notes on indexing are also briefly discussed:  
[7. Linking Wikipedia with Metrolyrics and Indexing](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Wikipedia-Linking-and-Indexing)

---

## Using the Demo
A demo version of the search engine has been provided. We do not have access to the hardware to run it online, therefore it has to be run locally. To use it, the following steps have to be taken:
1. Install dependencies for Python 3 (using pip3 install \<name\>):
* flask
* wordcloud 
* matplotlib
* elasticsearch
* numpy
2. Make sure the latest version of Elasticsearch has been downloaded and extracted somewhere on your machine (Elasticsearch version 6.4.2 should suffice).
3. Start up Elasticsearch by opening a terminal, _cd_-ing into _elasticsearch-6.4.2/_ and running _./bin/elasticsearch_ (that is, the usual procedure).
4. Download the _indexing.zip_ from [Google Drive](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT) and extract it. The zip file size was too large (99 MB) to fit on Github as a single file and is therefore hosted on Google Drive. 
5. Run _metrolyrics_to_index.py_ to build the index called _songs_. This process may take a little bit, but in our experience it took somwhere around two minutes.

At this point, the index has been created and the previous 5 steps do not have to be repeated again, given you will use the default _similarity_ build into Elasticsearch. If you would like to test the other similarity (as we did in the second part of our [evaluation](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)), then you should uncomment the code in _metrolyrics_to_index.py_ and run the _metrolyrics_to_index.py_ script again.

Given that the previous steps have been executed, it is now possible to run the Moogle demo:<br>

6. Make sure that Elasticsearch is (still) running.<br>
7. Download the Flask demo [_Demo version.zip_](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/Demo%20version.zip) from the repository, extract it and _cd_ into the new folder. <br>
8. Run the Flask demo using the command: _sudo python3 routes.py_.
9. Open http://127.0.0.1:5000/ in the browser to view the demo.

---

## License
The _380,000+ lyrics from MetroLyrics_ data set has originally been published under the **CC BY-SA 4.0** license on [Kaggle](https://www.kaggle.com/gyani95/380000-lyrics-from-metrolyrics). This data has been adapted by us to include Wikipedia URLs and shared on this site (all in line with the CC 4.0 license). Because of this license, the augmented data set is redistributed under the same CC BY-SA 4.0 license.<br>

The _380,000+ lyrics from MetroLyrics_ has been used for educational purposes only.