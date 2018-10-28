## Introduction
In this section we will discuss the advanced search capabilities of the search engine, that is, searching in more than one field. 

## Searching in multiple fields
It is possible to search in multiple fields at once or in one field alone (figure 6) as discussed in section 1 on [basic search and UI](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP). Three fields are provided:
1. The artist field
2. The lyrics field (basic search)
3. The song title field
 
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/homepage_suggestions.png)<br>
**Figure 6**: The homepage containing our initial search fields. In this example, the artist field is filled with a query "Eminem" and the lyrics field is "Lose yourself".

## Extending the Simple Search Query

To enable the user to search in multiple fields it is necessary to augment the query as given in section 1: Elasticsearch should now aim to match songs with multiple fields as opposed to just a single field. This has been implemented as follows (in pseudo code):
```
# creates list of attribute constraints such as 'song title' = 'Lose yourself'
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
Now, this list on field-query pairs can be placed into the simple search query format using the same "must" keyword as before:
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

Note the additional "operator" key. For the advanced search implementation we have experimented with various operator schemes and found a **conjunctive query** to work well for the artist field:<br>
When a user enters an artist or band name (say "Panic at the Disco"), he or she is probably only interested in that band or artist (and not bands or artists what have a similar name, such as "The Disco"). We therefore want to ensure that all terms in the artist/band name occur and that other bands are not included at all. Normally, one would use a **phrase query** for this task, but we found that phrase queries were too restrictive: there are instances of artist names in which their first and last name are swapped in the data set (phrase queries would fail in these cases because their require a strict order of terms). For example, "Eminem D12" would fail if someone issues the "D12 Eminem" query into the search engine when using phrase queries.<br>

**Disjunctive queries** work well for the lyrics and song title fields, because a user may often be unsure of what exactly was said in the song they desire to find:<br>
Say, a user wants to find "Halo" by Beyonce, and believes the song to contain "has seen your halo". If we would use this query only, then the system will not return a relevant song when using conjunctive semantics ("seen" is not included in the song). However, the user might be satisfied with a song that closely resembles the lyrics in mind, such as a song containing "your halo" only (which in fact matches the Beyonce song) or a cover (which has changed the lyrics slightly).<br>
Also, different versions of the same song are available with slightly different song titles or lyrics (for example "Lose Yourself" and "Lose Ya self", even though the latter is not a correct spelling of the song title). This indicates that different people have different interpretations of song titles and lyrics. Using Boolean OR for the song title and lyric fields will hence reduce the likelihood of missing a song in the results, due to returning a result set which is too constrained. 

In short, we use the following operator scheme to obtain the best results:
* Boolean OR for the lyrics and song title fields.
* Boolean AND for the artist field.

Also, note that we use again use the "must" key to indicate that a document has to satisfy all queries specified by the user. The reason for this design choice is that users who search for music by means of the advanced options (using artist or song title) often know exactly what song they are looking for. Therefore, the additional information provided by the user in the advanced search setting can be seen as some sort of necessary condition for a match. 

Matches are furthermore ranked based on the extent of the match based on the internal ranking scheme used by Elasticsearch. The results list is ranked such that songs are ranked higher with the number of query terms they contain (i.e. more query terms equaling a higher ranking score).

## Example queries and results
**EXAMPLE 1**: First three result of searching for "rap god" in the song title field:
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/rap_god_res.png)<br>

**EXAMPLE 2**: First three results of searching "zij gelooft in mij" in the song title field:
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/zij_gelooft_in_mij_res.png)

Note that "Andras Hazes" is in fact "Andre Hazes" (A mistake in the data set, and yes, this has been verified to be the case).

## Evaluation 
The implementation of advanced search, using the various operators for different fields and the "must" restriction, seems to work quite well in many cases (see examples above). Setting the AND operator for the artist field increases precision a lot (using the OR-operator on this field results in terrible search results).

---

**Next section**: [Query Results as WordClouds](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Query-Results-as-WordClouds)   