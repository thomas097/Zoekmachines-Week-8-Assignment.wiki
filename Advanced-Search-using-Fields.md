## Introduction
In this section we will discuss the advanced search capabilities of the search engine, that is, searching in more than one field. 

## Searching in multiple fields
In our search engine it is possible to search in multiple fields at once or in one fields alone (figure 6) as discussed in section 1 on [basic search and the UI](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP). Initially, on the homepage three fields are provided:
1. The artist field
2. The lyrics field (basic search)
3. The song title field
 
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/homepage_suggestions.png)<br>
**Figure 6**: The homepage containing our initial search fields. In this example, the artist field is filled with a query "Eminem" and the lyrics field is "Lose yourself".

To enable the user to search in multiple fields it is necessary to augment the query as given in section 1: Elasticsearch should now aim to match songs with multiple fields. This has been implemented as a query with the following format (in pseudo code):
```
list = []
for field, query, operator in fields:
    if the query is not empty:
        list += [{"match":{
                       field: {
                           "query": query, 
                           "operator": operator
                            }
                       }
                 }]
```
```
{
    "query": {
        "bool": {
            "must": list
         }
    },
    "size": N
}
```
**Figure 7**: Adapted query for multi-field matching of songs. Note that again, aggregations (used for faceted search) is left out.

Note the additional "operator" key. In our advanced search implementation we have experimented with various operator schemes and found a conjunctive query to work better than a disjunctive query for the artist field:<br>
When a user enters an artist or band name (say "Panic at the Disco"), he or she is probably only interested in that band or artist (and not bands or artists what have a similar name, such as "The Disco").<br>

However, disjunctive queries do work well for the lyrics and song title fields, because a user may often be unsure of what exactly was said in the song they desire:<br>
Say, a user wants to find "Halo" by Beyonce, and believes the song to contain "seen your halo". If we would use this query only, then the system will not return anything when using conjunctive semantics ("seen" is not included in the song). However, the user might be satisfied with some song that closely resembles the lyrics in mind (such as containing "your halo", which in fact matches the Beyonce song).<br>
Also, different versions of the same song are available with slightly different song titles or lyrics (for example "Lose Yourself" and "Lose Ya self", even though the latter is not a correct spelling of the song title). This indicates that different people have different interpretations of song titles and lyrics (interestingly this is not often the case for artists/bands). Using Boolean OR for the song title and lyrics fields will hence reduce the likelihood of missing a song in the results, due to returning a result set which is too small.

In short, we use the following operator scheme to obtain the best results:
* Boolean OR for the lyrics and song title fields.
* Boolean AND for the artist field.

Also, note that we use again use the "must" key to indicate that a document has to satisfy all queries specified by the user. The reason for this design choice is that users who search for music by means of the advanced options (using artist or song title) often know exactly what song they are looking for. Therefore, the additional information provided by the user in the advanced search setting can be seen as some sort of necessary condition for a match.


## Evaluation 
This implementation, using the various operators for different fields and the "must" restriction seems to work quite well in many cases (see examples above). Setting the AND operator for the artist field increases precision a lot (asing the OR-operator on this field results in terrible search results).   