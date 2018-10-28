## Introduction

In this section we evaluate the effectiveness of our initial (un-optimized) version of the search engine and the version described in this wiki (optimized to obtain increased performance). In evaluating these two versions a variety of measures have been used such as measuring the the mean Precision@10 over five queries. Relevance judgments are made by two judges for five information needs and their agreement is measured using Cohen's Kappa.

Evaluation is restricted to lyrics search only. With only five queries/information needs to evaluate with, using multiple combinations of fields would give a skewed idea of the system's performance: the performance values for precision would greatly depend on how many fields were used (more fields = more constrained search = higher precision). Therefore, precision in multi-field search is very dependent on the amount of knowledge the user is capable of issuing to the system. With this evaluation, we therefore assume that the user only has knowledge out the lyrics.<br>


## Evaluation Queries
Five queries with different levels of difficulty had been prepared for evaluation:
<pre>
&lt;topic number="1"  >
    &lt;query>Lose yourself mom's spaghetti&lt;/query>
    &lt;description>
        A simple query in which we are looking for the various versions of 
        the song "lose yourself" by Eminem (Level: easy).
    &lt;/description>
&lt;/topic>

&lt;topic number="2"  >
    &lt;query>See your halo&lt;/query>
    &lt;description>
        A more difficult query in which we are looking for various versions of 
        Beyonce's halo from lyrics only (Level: harder).
    &lt;/description>
&lt;/topic>

&lt;topic number="3"  >
    &lt;query>Sandstorm&lt;/query>
    &lt;description>
        Looking for a specific song called "sandstorm" from Darude 
        (level: harder).
    &lt;/description>
&lt;/topic>

&lt;topic number="4"  >
    &lt;query>Zij gelooft in mij&lt;/query>
    &lt;description>
        Looking for a song called "Zij gelooft in mij" by Andre Hazes 
        (level: hardest).
    &lt;/description>
&lt;/topic>

&lt;topic number="5"  >
    &lt;query>Run with us&lt;/query>
    &lt;description>
        Looking to find the song from 2pac called "thug love" 
        (level: hardest).
    &lt;/description>
&lt;/topic>

</pre>

## Results
Two judges have evaluated the initial effectiveness of the system. In this un-optimized version our query was formalized as follows: (Note that in this version we did not check whether an entry field contained any data entered by the user.)
<pre>
"query": {
            "bool": {
                "should": [{"match": {"lyrics": lyrics}},
                           {"match": {"song_title": song_title}}, 
                           {"match": {"artist": artist}}]
            }
        }
</pre>
 We let two judges evaluate the relevance of the results for the five queries given above, of which the results are displayed in the following tables:

Judge 1:<br>
<table class="tg">
  <tr>
    <th></th>
    <th>Q1</th>
    <th>Q2</th>
    <th>Q3</th>
    <th>Q4</th>
    <th>Q5</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>R</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
  </tr>
  <tr>
    <td>2</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>3</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>4</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>5</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>6</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>7</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>8</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>9</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>10</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
</table>

Judge 2:
<table class="tg">
  <tr>
    <th class="tg-s268"></th>
    <th class="tg-s268">Q1</th>
    <th class="tg-s268">Q2</th>
    <th class="tg-s268">Q3</th>
    <th class="tg-s268">Q4</th>
    <th class="tg-0lax">Q5</th>
  </tr>
  <tr>
    <td class="tg-s268">1</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">R</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-s268">2</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-s268">3</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">4</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">5</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
  </tr>
  <tr>
    <td class="tg-0lax">6</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
  </tr>
  <tr>
    <td class="tg-0lax">7</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">8</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td>9</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>10</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-s268"></th>
    <th class="tg-s268">Judge 1</th>
    <th class="tg-s268"></th>
    <th class="tg-0lax"></th>
  </tr>
  <tr>
    <td class="tg-s268"> Judge 2</td>
    <td class="tg-s268"></td>
    <td class="tg-s268">Rel</td>
    <td class="tg-0lax">Non Rel</td>
  </tr>
  <tr>
    <td class="tg-s268"></td>
    <td class="tg-s268">Rel</td>
    <td class="tg-s268">14</td>
    <td class="tg-0lax">0</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax">Non Rel</td>
    <td class="tg-0lax">0</td>
    <td class="tg-0lax">36</td>
  </tr>
</table><br>

Clear judgment **guidelines** had been set up before judging the relevance of the search results:
* The queries request a particular song (the exact song is trivially deemed relevant).
* Any cover or remix is deemed relevant (whether it is covered by some independent artist, band, TV show or movie).
* All other results are assumed non-relevant results.

## Kappa Score
The Kappa score for the judges is (P_A-P_E)/(1-P_E) = (1-0.5968)/1-0.5968) = 1<br>
P_A = (14 + 36)/50 = 47/50 = 1 <br>
P(rel) = (14 + 14)/100 = 28/100 = 0.28<br>
P(non) = (36 + 36)/100 = 72/100 = 0.72<br>
P_E = P(rel)^2 + P(non)^2 = 0.28^2 + 0.72^2 = 0.5968

Cohen's kappa score is used in statistics to measure inter-rate agreements between judges. We used two judges to evaluate our search engine, by judging the top ten results being relevant or non relevant. This can be seen in the results. These results are used to calculate the kappa score, which became 1. This number is very high, and tells us that the two judges agreed every time. There can be concluded that the results are pretty common and are not biased. A reason for the very high kappa score is that the information need of the users is likely to be very straight forward. For example, it is hard to debate over an artist belonging to a song, because it is a fact that he/she made it. 

## Precision
While our kappa score is 1, and the judges judged every thing in the same way, we only have to calculate the precision measures ones. 

The precision@10 averaged over five information needs comes down to 0.28. This seems quite low, but is expected. As mentioned in the section on 1 on [basic search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP), users are often not recall-oriented. Users and their information needs are generally satisfied by a single song or a small collection of songs often less than 10 documents in size. Therefore, precision@10 may not be a correct measure for this collection, there are simply not enough songs that are relevant.

## Ranking Optimization results
Two judges have evaluated the effectiveness of our final system aswell. Their relevance judgments can be found in the tables below (for the same five queries given above):

Judge 1:<br>
<table class="tg">
  <tr>
    <th></th>
    <th>Q1</th>
    <th>Q2</th>
    <th>Q3</th>
    <th>Q4</th>
    <th>Q5</th>
  </tr>
  <tr>
    <td>1</td>
    <td>N</td>
    <td>R</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
  </tr>
  <tr>
    <td>2</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>3</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>4</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>5</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>6</td>
    <td>R</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>7</td>
    <td>N</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>8</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>9</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>10</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
</table>

Judge 2:
<table class="tg">
  <tr>
    <th class="tg-s268"></th>
    <th class="tg-s268">Q1</th>
    <th class="tg-s268">Q2</th>
    <th class="tg-s268">Q3</th>
    <th class="tg-s268">Q4</th>
    <th class="tg-0lax">Q5</th>
  </tr>
  <tr>
    <td class="tg-s268">1</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">R</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-s268">2</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-s268">3</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">R</td>
    <td class="tg-s268">N</td>
    <td class="tg-s268">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">4</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">5</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
  </tr>
  <tr>
    <td class="tg-0lax">6</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
  </tr>
  <tr>
    <td class="tg-0lax">7</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">R</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td class="tg-0lax">8</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
    <td class="tg-0lax">N</td>
  </tr>
  <tr>
    <td>9</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
  <tr>
    <td>10</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-s268"></th>
    <th class="tg-s268">Judge 1</th>
    <th class="tg-s268"></th>
    <th class="tg-0lax"></th>
  </tr>
  <tr>
    <td class="tg-s268"> Judge 2</td>
    <td class="tg-s268"></td>
    <td class="tg-s268">Rel</td>
    <td class="tg-0lax">Non Rel</td>
  </tr>
  <tr>
    <td class="tg-s268"></td>
    <td class="tg-s268">Rel</td>
    <td class="tg-s268">14</td>
    <td class="tg-0lax">0</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax">Non Rel</td>
    <td class="tg-0lax">0</td>
    <td class="tg-0lax">36</td>
  </tr>
</table><br>

Clear judgment **guidelines** had been set up before judging the relevance of the search results:
* The queries request a particular song (the exact song is trivially deemed relevant).
* Any cover or remix is deemed relevant (whether it is covered by some independent artist, band, TV show or movie).
* All other results are assumed non-relevant results.

## Kappa Score
The Kappa score for the judges is (P_A-P_E)/(1-P_E) = (1-0.5968)/1-0.5968) = 1<br>
P_A = (14 + 36)/50 = 47/50 = 1 <br>
P(rel) = (14 + 14)/100 = 28/100 = 0.28<br>
P(non) = (36 + 36)/100 = 72/100 = 0.72<br>
P_E = P(rel)^2 + P(non)^2 = 0.28^2 + 0.72^2 = 0.5968

Cohen's kappa score is used in statistics to measure inter-rate agreements between judges. We used two judges to evaluate our search engine, by judging the top ten results being relevant or non relevant. This can be seen in the results. These results are used to calculate the kappa score, which became 1. This number is very high, and tells us that the two judges agreed every time. There can be concluded that the results are pretty common and are not biased. A reason for the very high kappa score is that the information need of the users is likely to be very straight forward. For example, it is hard to debate over an artist belonging to a song, because it is a fact that he/she made it. 

## Precision
While our kappa score is 1, and the judges judged every thing in the same way, we only have to calculate the precision measures ones. 

The precision@10 averaged over five information needs comes down to 0.28. This seems quite low, but is expected. As mentioned in the section on 1 on [basic search](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Basic-Search-with-SERP), users are often not recall-oriented. Users and their information needs are generally satisfied by a single song or a small collection of songs often less than 10 documents in size. Therefore, precision@10 may not be a correct measure for this collection, there are simply not enough songs that are relevant.
## Conclusion
These results are not the greatest in terms of the absolute effectiveness of the system. This is partly due the short queries in comparison of the large lyrics we search in (It happens frequently that some words from the query occur in lyrics without being very descriptive for the song) and the domain in which we search (often only a small set of songs satisfy the information need). However, with faceted search capabilities, the amount of returned  false positives can be minimized, which most of the time helps the system in finding the desired results. 

Note that the calculations are different from those on the slides of the presentation. This is because we have improved upon the search engine after the presentation had been done.

---

**Optional follow-up section**: [Wikipedia Linking and Notes on Indexing](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Wikipedia-Linking-and-Indexing)