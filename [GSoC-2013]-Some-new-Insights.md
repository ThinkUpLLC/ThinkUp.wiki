1.## Uniqueness meter for TWEET/POST

An average tweet Savvy person might have greater than 4000 tweets to his credits.The probability of a same idea repeating in this 4000 tweets is very high and if the person is very conscious about what he tweets it would be a great help if a uniqueness meter is provided as a plugin and alert the user a ratio or a percentage match to a previous tweet(s) in the past and display that to.
The same idea can be implemented across to posts too.
***
Implementation detail:

The idea for implementation is to use the shingling technique(set similarity using Jaccard coefficient) for tweets.This will be able to successfully identify subsets that are common in the multiple tweets and since this is a kind of fuzzy logic implementation the ratio or percentage can be set so that the Insight is generated if it is above a certain percentage.
If the posts are taken into consideration for uniqueness it will still give a positive result as this will identify a small portion of repeated idea from a larger group of text.
alternative :
If the shingling is not feasible then a tweet analysis for common words can be used avoiding commonly used words that will be stored before hand.This will not be as effective as the set similarity.

***
visualization:
For a visual representation the Google charts gauge representation can be used.


***

links:-
http://en.wikipedia.org/wiki/W-shingling
https://google-developers.appspot.com/chart/interactive/docs/gallery/gauge