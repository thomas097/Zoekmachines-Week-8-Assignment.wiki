## Introduction

In this section we evaluate the effectiveness of our search engine. This is done by a variety of measures such as measuring the the mean Precision@10 over five queries. Relevance judgments are done by two judges and their agreement is measured using Cohen's Kappa.

## Queries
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
    <td>N</td>
    <td>R</td>
    <td>N</td>
  </tr>
  <tr>
    <td>2</td>
    <td>N</td>
    <td>N</td>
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
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>6</td>
    <td>R</td>
    <td>N</td>
    <td>N</td>
    <td>N</td>
    <td>R</td>
  </tr>
  <tr>
    <td>7</td>
    <td>N</td>
    <td>N</td>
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
    <td>R</td>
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
    <td class="tg-s268">N</td>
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
    <td class="tg-0lax">N</td>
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
    <td class="tg-0lax">N</td>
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
    <td class="tg-s268">9</td>
    <td class="tg-0lax">2</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax">Non Rel</td>
    <td class="tg-0lax">1</td>
    <td class="tg-0lax">38</td>
  </tr>
</table><br>

## Kappa Score
The Kappa score for the judges is (P_A-P_E)/(1-P_E) = (0.94-0.6682)/1-0.6682) = 0.8192<br>
P_A = (9 + 38)/50 = 47/50 = 0.94 <br>
P(rel) = (11 + 10)/100 = 21/100 = 0.21<br>
P(non) = (39 + 40)/100 = 79/100 = 0.79<br>
P_E = P(rel)^2 + P(non)^2 = 0.21^2 + 0.79^2 = 0.6682

Cohen's kappa score is used in statistics to measure inter-rate agreements between judges. We used two judges to evaluate our search engine, by judging the top ten results being relevant or non relevant. This can be seen in the results. These results are used to calculate the kappa score, which became 0.81. This number is pretty high, so there can be concluded that the results are pretty common and are not biased.

## Precision
For these measurements we used the relevancy data of judge 2. 

Precision: 11/39 <br>
MAP-score: 0.658<br>
### Cannot be MAP because we cannot determine how many relevant documents there are in the entire collection.
### Also, I don't think that 11/39 is the micro-precision over queries (number of tp is 11 and the tp+fp is 50 (over all queries))
 
## Conclusion
These results are not the greatest, this is due the short queries in comparison of the large lyrics we search in. It happens very often that some words from the query occur in lyrics without being very descriptive for the song. However with the facets, the returned docs can be minimized, which most of the times end up in finding the desired results. 