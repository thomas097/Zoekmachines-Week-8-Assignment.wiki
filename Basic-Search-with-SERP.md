## Introduction
In this section we describe the UI and inner workings of the Moogle search engine. We restrict ourselves here to the basic Google-like search capabilities. More advanced features, such as **multi-field search**, 
**word clouds**, **timelines** and **faceted search**, will be discussed in following sections.

## Layout and search capabilities
The Moogle search engine consists of three main pages: the **homepage**, the **search engine result page** (SERP) and the individual **song pages**. On the homepage, three search fields can be used to start the search interaction:

1. A **lyrics field** (middle) in which the user can specify which terms should appear in the lyrics. This field can be seen as being the most basic / elementary search field.
2. A **artists field** (top) for specifying the name of the artist or band that performed the song. 
3. A **song title field** (bottom) in which the user can specify the name of the song.<br>

These three fields can be used all at once or separately (figure 1), that is, not all fields have to be filled in to start the search (just fulling in one or two fields works fine). The artist and song title fields are considered part of the _advanced search capabilities_ of the search engine. More on how these two additional fields are implemented in section 2 on [Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/homepage_suggestions.png)<br>
**Figure 1**: The homepage consisting of three search fields.<br>

**Song suggestions** are shown to the user as **hints** while typing the query. By clicking on one of these suggestions, you will be directed to the **song page** of the selected song where the song title, artist, lyrics and all other attributes are shown (figure 2). The reason for creating a direct link to a song from the query suggestions is that it gives the user different options while keeping the UI uncluttered and intuitive to use. Additionally, it makes sense for the music domain to have direct links to songs, because users often know exactly what song they are looking for and are rarely recall-oriented (Users are not interested in all songs satisfying some query). 

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/songpage.png)<br>
**Figure 2**: A song page containing all information about a song (artist, genre, release year, etc.) as a result of clicking a suggestion from the homepage.

Alternatively, if the suggested songs do not immediately satisfy the user's information, then it is possible to submit the query (or queries if multiple fields are used) by pressing the submit button (the &#x1F50D; symbol). This will lead to a fairly traditional **search engine result page** (figure 3). 

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/serp.png)<br>
**Figure 3**: The search engine result page (SERP). 

On the SERP, ten song titles are displayed as a Google-like results list containing song title, artist/band names, genre, release year and a **song summary**. This song summary is created on-the-fly by the search engine and contains a twenty-word long subset of the lyrics with the largest number of query terms (extracted from the song title and lyric fields). The song title may be a link, linking to the Wikipedia page of the song (as is the case in the second result in figure 3).<br>
Clicking on a result bar will expand the song document and show the lyrics in full (figure 4). By clicking on it again, it will be retracted. We have opted for this approach (as opposed to a redirect to a song page as we did with the suggestions) because this would allow the user to find results more quickly: the user can read the lyrics of some song result, inspect it and get it out of the way quickly if he or she deems it irrelevant.

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/example_expanding.png)<br>
**Figure 4**: A small section of the search engine result page in which the song result bar is expanded to show the full song lyrics. 

Additionally, a bar with query statistics is shown. By clicking this bar, a timeline will be displayed together with a word cloud which represents what the collections of songs has to say about the query. For more details I refer you to the sections on [word clouds](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds) and [timelines](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline) which covers these in detail.<br>
Also, as shown in figure 3, an additional section of the SERP is devoted to faceted search which can be used to narrow down the results. More on this in the section on [faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search).

## Implementation details
ADD STUFF HERE

## Evaluation
This current setup/layout seems to work quite well. The layout is intuitive to use (user friendly) and the result snippets seem to be very informative. Also, it is implemented efficiently, so the user does not have to wait very long for the results to appear.