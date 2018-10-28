## Introduction
In this section we discuss **faceted search**, how to use faceted browsing in conjunction with search and how it is implemented under the hood.

## How to use Faceted Search in Moogle
Underspecified or ambiguous queries (queries containing only very general terms) often result in a very large number of hits of which only ten are shown on the SERP. To narrow down this list it is possible to browse through the results using faceted browsing (figure 8).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/serp.png)
**Figure 8**: The SERP as a result of issuing "Eminem" (artist field) and "Lose yourself" (song title field) to Moogle. A facet-box is shown on the left-hand side of the page containing the facets ARTIST, YEAR and GENRE, respectively. 

Each facet (ARTIST, YEAR or GENRE) in the facet-box has a number of facet values and size indicators, denoting how many documents are left if the value is selected. For each facet at most eight values are shown to the user, namely the eight values that contain the largest number of documents. Note the ARTIST facet that has automatically been filled in, even though a user has not have selected any ARTIST facet value yet. The system may automatically fill in a facet if there is only one possible value (as shown in figure 9 for the ARTIST and GENRE facets).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/facet_start.png)
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/facet_result.png)<br>
**Figure 9**: The enlarged facet-box as a result of issuing "Eminem" (artist field) and "Lose yourself" (song title field) \[left\]. By selecting 2010 in the YEAR facet, the facet-box is updated and new results are shown to the user satisfying the initial queries and the new facet value \[right\].

If the user selects a facet value and submits using the _Filter_ button, then the results are narrowed down to only a subset of the initial results that satisfy the facet constraint. The facets and their (selected) values are shown to the user at all times to ensure that he or she does not feel lost during browsing. If the desired song is not found after selecting a facet, it is possible to loosen the constraints by clicking on a green facet value delete button (for example the green _2010 X_ button to remove the facet constraint for the YEAR facet in figure 9). Also, if a new keyword query is issued to the system, then it will loosen all constraints.

Note that the facets are strictly filter-based narrowing: documents are discarded from the results lists if they do not satisfy the facet constraint. As a result, the user can only select one facet value before submitting. This is to ensure that users are not left with an empty results list as a result of having selected multiple disjoint facets (facets that have an empty intersection). To narrow down using multiple filters, it is necessary to select a facet values sequentially (one at a time) and resubmit in between filters.

## Implementation
The faceted search is implemented using Elasticsearch's ```Aggregations``` (successor to the Facets API). For each query we request additional information about so called _buckets_. This information includes for each of our facets how many documents are in a results list when narrowing down on a particular value facet (how many results there are left after selecting the facet with a particular value). To this end, the advanced search query had to be extended to allow Elasticsearch to return this additional facet information:
```
{
    "query": {
        "bool": {
            "must": list
         }
    },
    "aggs": {
        "genre": {
            "terms": {
                "field": "genre.keyword"
            }
        },
        "year": {
            "terms": {
                "field": "year.keyword"
            }
        },
        "artist": {
            "terms": {
                "field": "artist.keyword"
            }
        },
    },
    "size": N
}
```
The creation of the multi-field query ```list``` is left out of the pseudo code for simplicity. Aggregations (or "aggs") returns for each possible keyword in some song attribute how many documents it contains. This allows us to create our facet box. By selecting a facet value we can update the ```list``` of queries using strict Boolean AND-semantics (in terms of implementation exactly equivalent to the artist search field).


## Evaluation
Our implementation of facets works very well. However, it does occasionally occur that selecting a facet does not do anything inherently useful. This is the case with, for example, when the query "Eminem" is issued using the artist field. Two possible facet values are then possible for the ARTIST facet, namely "Eminem" and "Eminem D12" (the rap formation). If the user selects "Eminem D12", then the results are as you would expect (just songs by "D12"). However, if the user selects "Eminem", then nothing happens. This is because "Eminem D12" is a subset of the "Eminem" facet value and, hence, no update occurs. Even though it does not do anything useful for the user, it may aid the user is understanding the song collection better. Therefore it is left in as a feature.

---

**Next section**: [Evaluating the Search Engine](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Evaluation)