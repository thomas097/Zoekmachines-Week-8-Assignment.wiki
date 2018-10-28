## Introduction
For most of the songs in the data set there is data on their date of release. We decided to plot the distribution of these year-values in a bar plot for each query which is entered by the user. This results in a graph which indicates in which year a given artist or band was most productive or in which years certain words were used more often within lyrics or song titles. 

## Timeline
The generation of the timeline is a relatively trivial procedure which works as follows:
1. Create a list of all songs returned by the system.
2. Loop over all songs and count how often any particular _year_ occurs using a ```Counter```.
3. Display the resulting years and corresponding counts in a bar plot using ```matplotlib```.

To display our timeline (and Wordcloud), on the search engine result page, we chose to store the plots locally in the _static/images_ folder. Initially, we gave every timeline a default name so that a new plot would replace the older already existing ones. This, however, lead to a problem involving the cache memory of our browser where the browser would assume that the newly generated image was the one it already had in memory and it would always display this old timeline. To fix this problem  we choose to add a random string of 5 upper or lowercase letters so that each image would have a unique name which prevents the browser from displaying older timelines with a very high probability.

## Examples
1. Timeline generated for the artist query "Eminem":
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/timeline_eminem.png)
1. Timeline generated for the artist query "the doors":
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/timeline_the_doors.png)

## Evaluation
Our resulting timelines seem to be reasonable for newer artists and songs like in the example 1 of "Eminem" where we can see that Eminem has been an active artist ever since the early 2000's. However, the resulting timelines for artists and bands that where active longer ago, are less intuitive. This is demonstrated by second example where the timeline indicates that "The Doors" where very active in 1978, 2006 and 2007, which is remarkable because their lead singer Jim Morisson died in 1971. These types of results can be explained by the fact that these dates represent the release date of remastered editions of songs and albums released longer ago (hence, the lyrics were added to Metrolyrics at a later date). A possible interpretation could then be that the years represent the years in which they were added to the Metrolyrics archive.<br>
This quirk therefore lies within the Metrolyrics data set and not in the generation of the timeline. A possible fix could be scraping dates from Wikipedia pages of the song if they are available (scraping infoboxes would be good for this).

---

**Next section**: [Faceted Search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Faceted-Search)