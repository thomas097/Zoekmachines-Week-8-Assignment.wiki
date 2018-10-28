## Introduction
In this section we briefly discuss the Wikipedia linking method (for augmenting songs with their Wikipedia URLs) and discuss some details on index creation.

## Wikipedia linking
To assign Wikipedia links to songs in the _380.000 lyrics from Metrolyrics_ data set, it is necessary to get a list of all Wikipedia pages about songs. Luckily for us, Wikipedia has a nifty category system in the form of a **directed acyclic graph** which allows us to get all Wikipedia pageIDs (unique page identifiers) of one category by traversing the subtree rooted at that category down to the lowest nodes. Doing this for [Category:Songs by year](https://en.wikipedia.org/wiki/Category:Songs_by_year) allows us to get a significant number of song page pageIDs. These pageIDs have been used to obtain page URLs, titles and summaries (first 300 characters from first paragraph) via the **Wikimedia API**.

At this point, we have a large CSV containing songs represented by a Wikipedia title, a URL and a small piece of text of 200 characters in length. This cannot be easily matched with the Metrolyrics data set, because they both have a different way of representing the titles.<br>
For example, "My name is" by Eminem is represented as "my-name-is" in the Metrolyrics data set and as "My Name Is (single)" by Wikipedia. Therefore, extensive normalization is required for both types of titles:
* For Wikipedia titles: text containing parentheses at the end of the string are mapped to a form without parentheses ("My Name Is (single)" to "my name is") and punctuation is removed (because it is not present in the metrolyrics data set).
* For the Metrolyrics titles, the '-' characters are replaced by spaces ("my-name-is" to "my name is"). 

If we would now do naive string matching of the titles, then we would be able to annotate approximately 32\% of songs in the Metrolyrics data set with Wikipedia URLs. At first glance this sounds great, but there is a major precision problem: many URL annotations link to a song by a different artist with the same song title (song titles are often very cliche).

Having solved the normalization problem by mapping both title formats to equivalent strings hence introduced the additional problem of **ambiguity** (the exact reason why Wikipedia had the "(single)" in the title). To solve this we make use of the small summaries that we have collected for each song: instead of just a string match for the title, there is an additional test that should be satisfied before a match occurs, namely:

1. A title match between the normalized strings from both the Metrolyrics data set and Wikipedia.
2. The artist that performed the song (artist attribute from the Metrolyrics data set) should occur in the Wikipedia page summary (that is, in the first 300 characters). This second assumption can be made, because it is fairly standard to present the artist / band in the first few lines of the page.

This second constraint almost solves our precision problem (as of writing this, we have not found a false positive yet). This is a prime example of a **precision-recall trade-off**. The number of matches decreases significantly: only approximately 7\% of all pages has a good link to Wikipedia.<br>
We would personally prefer less links over clicking on wrong links: this would only make the search experience frustrating and it would defeat the purpose of a search engine if nobody would use it. Therefore, we have opted to keep the second matching constraint.


## Notes on Indexing
The _lyrics_aug.csv_ which can be downloaded from [indexing.zip](https://drive.google.com/open?id=1d7WqPZBAyFQSIvCNhTL2I-e4yTCTFeKT) is a fully processed data file (that is, the Metrolyrics data set from Kaggle augmented with the Wikipedia links). The reason for providing this as a single file is to ease the indexing process (Having to also construct the actual data set from scratch is a fairly expensive task).
In the indexing phase we loop through all our song documents (now containing Wikipedia URLs) and convert those to JSON format, which can be indexed by Elasticsearch's ```helper.bulk``` function. We noticed during index construction that many songs have empty values (represented by ```NaN```). If we would leave out all songs containing these ```NaNs```, then we would lose approximately 26\% of all songs. Because this is quite a significant portion of the data set, we have opted to replace all ```NaNs``` with the string ```'Not Available'``` and index these document anyway. By doing this we are assuming that users would prefer finding the document with partial information (as opposed to not finding the document at all). 