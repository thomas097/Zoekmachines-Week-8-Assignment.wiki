**Introduction**: 
In this section we describe the basic layout, workings and result page of the Moogle search engine. 

**Layout and search capabilities**:<br>
Our search engine consists of three main parts: the homepage, the SERP and the song pages. Lets start with the home page.<br>
On the homepage, three search fields can be used to start the search interaction (figure 1): a field for searching in song lyrics (middle field) and two additional fields (top and bottom) for searching for artist and song title, respectively. These fields can be used all at once or separately, that is, not all fields have to be filled to start the search (filling in two fields is allowed). More on how these two additional fields can be used and how they are implemented in section 2 on [Advanced Search with Fields](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Advanced-Search-using-Fields).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/homepage_suggestions.png)<br>
**Figure 1**: The homepage consisting of three search fields.<br>

Suggestions for documents are shown to the user while typing the query (they will be updated with each full word). By clicking on one of these suggestions, you will be directed to a 'song page' where the song and all its attributes are shown in full (figure 2). The reason for creating a direct link to a song (as opposed to only having a Google-like result page) is that it allows the user to decide how he or she wants to use the search engine (it gives the user options while keeping the interface easy to use).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/songpage.png)<br>
**Figure 2**: The song page containing all information about a song (artist, genre, release year, etc.) as a result of clicking a suggestion from the homepage.

Alternatively, if the desired song is not immediately shown by the suggestions, it is possible to submit the query (or queries) by pressing the submit button (magnifying glass symbol) This will lead to the search engine result page (figure 3). 

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/serp.png)<br>
**Figure 3**: The search engine result page. 

On the SERP, ten song titles are displayed as a Google-like results list. Their ranking is determined by various collection statistics within the index created by elastic search. Exact details on our influences on ranking are given in section 2 as well.<br>
Clicking on the song title will expand the song document and show the full lyrics of the songs (instead of just the snippet) (figure 4). By clicking on it again, it will be retracted. We have opted for this approach (as opposed to a redirect to a song-document page as we did with the suggestions) because this would allow the user to find results more quickly: the user can read the lyrics of some song, inspect it and get it out of the way quickly if he/she deems it irrelevant.

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/example_expanding.png)<br>
**Figure 4**: A small section of the search engine result page in which the first item is expanded to show the full song lyrics. 

Each song hit (as in query hit) is represented by the name of the artist or band, the song title, its year of release, its genre (e.g. 'pop' or 'rock') and a small snippet. This snippet is created on-the-fly by the search engine and contains a subset of the lyrics with the largest number of query terms.<br> 
Additionally, a bar with query statistics is shown. By clicking this bar, a timeline will be displayed together with a word cloud which represents what the collections of songs has to say about the query. For more details I refer you to section [3. Query Results as Word Cloud](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Queries-as-WordClouds) and [4. Timeline](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline) which covers these in detail.<br>
Also, as shown in figure 3, an additional section of the SERP is devoted to faceted search which can be used to narrow down the results. More on this in section [5. Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search).

**Evaluation**:<br>
This current setup/layout seems to work quite well. The layout is intuitive to use (user friendly) and the result snippets seem to be very informative. Also, it is implemented efficiently, so the user does not have to wait very long for the results to appear.