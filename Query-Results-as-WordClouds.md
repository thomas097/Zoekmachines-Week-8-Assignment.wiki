## Introduction

As mentioned in the first section on the UI, Moogle calculates for each query a set of query-dependent statistics (under the **Query Statistics** bar), such as the number of results that have been returned, a timeline and a word cloud. In this section, we discuss our **word cloud** implementation in which words are shown to the user that are meaningful in describing the results found by the search engine.

## Word Clouds
A single word cloud is created for a list of retrieved songs using the follow procedure:
1. Create a list of all song lyrics returned by the system (capped at 1000 songs for efficiency reasons).
2. Normalize the songs lyrics (mainly punctuation removal).
3. Create a **set of terms** (the set of all unique words).
4. For each term in this set of terms, determine in how many songs it occurs in the collection of songs (i.e. document frequency) and calculate from this and the total number of documents in the collection its **inverse document frequency** (idf).
5. Take top k terms with respect to the idf values calculated for the terms.
6. Create a word cloud using the Python library ```wordcloud```. Words with higher idf are considered more important and are displayed larger in the word cloud.

The value of k, the number of words that are displayed in the word cloud, is set to 40 by default. This works well with queries for which many results are returned: the user can then use some of these words to refine their query. 
Additionally, word clouds seem to make most sense when the artist field is used: many artists have a unique style, while song lyrics snippets and song titles never really do. For example, Beyonce has a clear style (related to pop music), while a lyric such as "see your halo" does not. 

## Examples
1. An example of issuing "Beyonce" in the artist field:<br>
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/beyonce_wordcloud.png)

2. A general "Lose yourself" query in the song title field which shows bits and pieces of Eminem's Lose Yourself quite well:<br>
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/lose_yourself_wordcloud.png)

3. Another general term "love" used in the lyrics field which seem to indicate what the collection has to say about the query quite well:<br>
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/love_wordcloud.png)

4. "dog" in the lyrics field. An example that makes less sense:<br>
![](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/blob/master/images/dog_wordcloud.png)

## Some notes on Word Clouds in Music Search
Sometimes, uninformative words are shown in the word clouds (usually smaller than more informative words). This is often caused by having a small result set of songs (like a single song with little word variety).<br>Another potential issue that may arise is **word sense ambiguity** in which words like "dog" match with songs in which the word is used in different ways, that is, having different word senses or being used in a metaphorical manner. Our concern is that the user may expect a word to have a single meaning (the meaning he or she has in mind).<br>
For the query "dogs" (issued as a lyrics query) songs match in which "dog" denotes the animal, but frequently it matches with songs in which "dog" denotes an 'unpleasant person'. This results in words like "doggy" and "scorch" being included in a single word cloud which may confuse the user (users are often confused when unexpected results are returned).

These problems are unfortunately a result of the domain. It could in theory be alleviated by means of **word sense disambiguation** (WSD) by only returning songs in which a query term has a particular meaning (e.g. only returning songs in which "dog" means an "unpleasant person"). However, this meaning should then be in line with the user's information need. It should then be either extracted from the query (which is impossible for short queries) or manually specified by the user (which is time consuming). Additionally, WSD would be an expensive operation to do for each query.

## Evaluation
As mentioned, the word clouds seem to be quite informative in many cases. However, there are cases in which the word cloud makes less sense. If the query is very underspecified (only containing very general or ambiguous terms), then the word cloud will contain words that bare no real relation to each other. In these cases it is very hard to interpret the word cloud (for example the "dog" lyric query in word cloud 4 denoting either the animal or unpleasant person). 

---

**Next section**: [Timelines](https://github.com/thomas097/Zoekmachines-Week-8-Assignment/wiki/Timeline)