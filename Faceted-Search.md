## Introduction
In this section we discuss **faceted search**, how to use faceted browsing in conjunction with search and how it is implemented under the hood.

## How to use faceted search in Moogle
When a user has issues a (multi-field) query to Moogle a SERP is shown with 10 results. With underspecified queries (queries containing only very general terms) this often results in a very large number of hits of which only ten are shown. To narrow down this list it is possible to browse through the results list using facets (figure 8).

![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/serp.png)
**Figure 8*: The SERP as a result of issuing "Eminem" (artist field) and "Lose yourself" (song title field) to Moogle. A facet-box is shown on the left-hand side of the page containing the facets artist, year and genre, respectively. 

Each facet (artist, year or genre) has a number of facet values. Only eight facet values are shown to the user, namely, the eight values that contain the largest number of documents. Also, note that even though a user may not have selected any artist facet value yet, the system may automatically fill in a facet if there is only one possible value (as is the case in figure 8 for the artist and genre facets).

## Implementation

## Evaluation