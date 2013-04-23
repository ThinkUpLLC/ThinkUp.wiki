This proposal aims at creating new qualitative insights based on Sentiment Analysis (Opinion Mining) and Frequent Pattern Analysis to complement ThinkUp's existing analytics.

Machine learning algorithms will be employed to look for non-trivial relationships and semantics in the text, as opposed to purely number crunching approaches. Several insights may emerge from the output of the algorithms. An additional challenge is to efficiently manage storage space and handling of incremental updates (without the need to re-compute from scratch). Moreover, the design of the algorithm should be modular enough to be extended by other developers in the future. A brief description of each method followed by application examples is given below.

### Sentiment Analysis
A basic task in sentiment analysis is classifying the user "opinion" of a given text at the document, word — whether it is positive, negative, or neutral. [Sentiment140](http://www.sentiment140.com) is a good example on how sentiment analysis can be done in Twitter.

![Sentiment Analysis Insight](http://s10.postimg.org/4nk5yaqzd/sentiment.png)

**Implementation.** There are several ways of performing sentiment analysis. I will briefly overview.

### Frequent Pattern Analysis
Frequent Pattern Analysis looks at itemsets (e.g. words) that often occur together, for example, {"barack obama", "politics", "united states"}. Frequent itemsets can be used to derive Association Rules, which provide a valuable information on how categorical variables are related to each other. Non-trivial examples include, for instance, which car brands are related to {"realiable", "cheap", "5 seats"} per country. Frequent pattern analysis help users both qualitatively (co-occurrence among sets or words, classes and hierarchies) and quantitatively (number of co-occurrences, strength of the implication, etc).
[todo: examples in ThinkUp]
![Frequent Pattern Insight](http://s7.postimg.org/mk8a0h0ej/pattern.png)
![distribution chart](http://s22.postimg.org/6olomctox/pattern_distribution_chart2.png)

### Schedule

GSoC internship period lasts a total of 18 weeks. I propose to split the period in four phases of about 4 weeks each, organized by deliverable, so community feedback can be obtained earlier. The phases are: a) Prototyping, b) Sentiment Insights, c) Pattern Analysis Insights and d) Tests & Enhancements. 
During each "Insight" phase the goal is to produce insights and visualizations.

**May 27:** Accepted student proposals announced.<br/>
**May 27 - June 16:** Preparation period. Literature review, definition of the methods for sentiment and pattern analysis.<br/>
**June 17:** Internship begins.<br/>
**June 17 - July 15:** Prototyping phase. <br/> 
**July 16 - August 12:** Sentiment Insights phase. <br/> 
**July 29 - August 2:** Mid-term evaluation.<br/>
**August 3 - September 9:** Pattern Analysis Insights phase. <br/> 
**August 4 - September 22:** Tests & Enhancements phase. <br/> 
**September 23-29:** Final evaluation.<br/>

This plan will be reviewed by the mentor(s) and changes can be made through the process.

### Deliverables
* Algorithm for sentiment analysis (tweet-oriented)
* Insights based on sentiment analysis
* Algorithm for mining closed frequent itemsets in data stream using sliding window approach
* Insights based on pattern analysis
* Insights visualizations (e.g. implications among words, distribution of co-occurrences for a given set of words, confidence of the rules, etc)
* Prediction/Suggestion of related content

