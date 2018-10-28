## Introduction
In this section we discuss two major parts of this project. It provides a general description of the user interface and explains the underlying implementation of the Moogle search engine. We restrict ourselves here to the basic Google-like search capabilities (as noted in part 1 of the assignment). More advanced features, such as **multi-field search**, **word clouds**, **timelines** and **faceted search**, will be discussed in follow-up sections.<br>
Throughout this wiki, we use the "Eminem" and "Lose yourself" queries as a running example to explain the inner workings of the system.

## Layout and search capabilities
The Moogle search engine consists of three main pages: the **homepage**, the **search engine result page** (SERP) and the individual **song pages**. On the homepage, three search fields can be used to start the search interaction (figure 1):

1. A **lyrics field** (middle) in which the user can specify which terms should appear in the lyrics. This field can be seen as being the most basic search field which we focus on in this section.
2. An **artist field** (top) for specifying the name of the artist or band that performed the song. 
3. A **song title field** (bottom) in which the user can specify the name of the song.<br>

These three fields can be used all at once or separately, that is, not all fields have to be filled in to start the search (just filling in one or two fields works fine). The artist and song title fields are considered part of the _advanced search capabilities_ of the search engine. More on how these two additional fields are implemented in section 2 on [Advanced Search with Multiple Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Multiple-Fields).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/homepage_suggestions.png)<br>
**Figure 1**: The homepage consisting of three search fields.<br>

**Song suggestions** are shown to the user as **hints** while typing the query. By clicking on one of these suggestions, you will be directed to the **song page** of the selected song where the song title, artist, lyrics and all other attributes are shown (figure 2). The reason for creating a direct link to a song from the query suggestions is that it gives the user different options of how to use the search engine while keeping the UI uncluttered and intuitive to use. Additionally, it makes sense for a music search engine to have direct links to songs. Users often know exactly what song they are looking for and are rarely recall-oriented: Users often have an information need that is satisfied by a single song (that is, users are generally not interested in all songs similar to the one they have in mind).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/songpage.png)<br>
**Figure 2**: A song page containing all information about a song (artist, genre, release year, etc.) as a result of clicking a suggestion from the homepage.

Alternatively, if the suggested songs do not immediately satisfy the user's information need, then it is possible to issue the query (or queries if multiple fields are used) by pressing the submit button (the &#x1F50D; symbol). This will lead to a fairly traditional **search engine result page** (figure 3). 

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/serp.png)<br>
**Figure 3**: The search engine result page (SERP) for the query "Lose yourself" in the song title field and "Eminem" in the artist field. 

On the SERP, ten song titles are displayed as a Google-like results list. Each song in the list contains the song title, artist / band name, genre, release year and a short **song summary**. This twenty-word long song summary is created on-the-fly by the search engine and is simply a small section of the lyrics in which the largest number of query terms from either the song title field or the lyrics field appear (using the artist field for finding lyric summaries does not make sense). A song title can be link to the Wikipedia page of the song (as is the case in the second result in figure 3). How this linking is done is explained in the (optional) section on [Wikipedia linking](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Wikipedia-Linking-and-Indexing).<br>
Clicking on a result will expand the song document and show the lyrics in full (figure 4). By clicking on this result again, will retract the lyrics again. We have opted for this approach, as opposed to a redirect to a song page as we did with the suggestions, because this would allow the user to find results more quickly: the user can read the lyrics of some song, inspect it and get it out of the way quickly if it is not what he/she is looking for.

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/example_expanding.png)<br>
**Figure 4**: A small section of the search engine result page in which a song result is expanded to show the full song lyrics (only a small piece of lyrics is shown in this image). 

Additionally, a bar with **query statistics** is shown on the top of the SERP. By clicking this bar, various statistics will be displayed, such as the number of query hits, a **timeline** and a **word cloud** for the query results. For more details on the query statistics I refer you to the sections on [word clouds](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Query-Results-as-WordClouds) and [timelines](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline) which covers these in detail.<br>
An additional part of the SERP is devoted to **faceted search** which can be used to narrow down the results found by the keyword search fields. More on this in the section on [faceted search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search).

## Implementation details
Having discussed the general UI of the Moogle search engine, we devote the remainder of this section to the implementation of the most basic search capability: searching through lyrics. When the user issues a search query, for example "Lose yourself mom's spaghetti", it is passed on to ```search``` function from the Python Elasticsearch API. This function takes a query of the following form:
```
{
    "query": {
        "bool": {
            "must": [
                {"match":{"lyrics": lyrics_query}}
            ]
        }
    },
    "size": N
}
```
**Figure 5**: A simplified version of the query. Note that the additional fields and aggregations (used for faceted search) are left out. In the basic search setting, N would be set to 10 (that is, ten results are displayed on the SERP).

By default, the query in figure 5 has Boolean OR semantics, meaning that not all words have to occur in a song to match the query). In section 2 we describe a way of changing this behavior to optimize results to be more in line with the expectations of the user.

The result of this query is a JSON object (Python dictionary) similar to the query format itself. From this object we can extract the total number of hits (under the 'total' key) and extract our ten retrieved songs and their attributes (title, artist, genre, links, etc.). Additionally, each song is given a score with respect to the extent in which the song matches with the query (done internally by Elasticsearch). The songs are ranked such that songs with high scores are ranked higher up on the page. 

In later sections, we expand on this query to implement more advanced features.

## Evaluation
The current setup of the UI and the basic search for lyrics seems to work quite well. The layout is intuitive and user friendly. The result summaries seem to be informative (provided that lyrics are available for a song, which is not always the case). Also, it is implemented fairly efficiently: the user does not have to wait very long for the results to appear.<br>
The only downside, which is inherent to the domain of music search, is that very short queries with very general terms (e.g. "Love the way you lie") result in a very large list of results (237.353 hits) where the ranking sometimes feels unintuitive. One potential solution to this problem is to use **popularity** as a relevance signal for ranking (resulting in popular songs being ranked higher up). Even though this could work, we do not have this popularity information available (it is not part of the data set) and therefore we would have to resort to indirect popularity information (e.g. "does a song have a Wikipedia page?"), which is a flawed approach because it relies heavily on the precision and recall of our [Wikipedia linking](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Wikipedia-Linking-and-Indexing) strategy. 

---

**Next section**: [Advanced Search using multiple fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Multiple-Fields).