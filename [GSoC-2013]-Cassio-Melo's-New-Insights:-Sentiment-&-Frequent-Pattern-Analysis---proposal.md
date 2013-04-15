This proposal aims at creating new qualitative insights based on Sentiment Analysis and Frequent Pattern Analysis to complement ThinkUp's existing analytics.

Machine learning algorithms will be employed to look for non-trivial relationships and semantics in the text, as opposed to purely number crunching approaches. Several insights may emerge from the output of the algorithms. An additional challenge is to efficiently manage storage space and handling of incremental updates (without the need to re-compute from scratch). Moreover, the design of the algorithm should be modular enough to be extended by other developers in the future. A brief description of each method followed by application examples is given below.

### Sentiment Analysis
A basic task in sentiment analysis is classifying the user "opinion" of a given text at the document, word — whether it is positive, negative, or neutral. [Sentiment140](http://www.sentiment140.com) is a good example on how sentiment analysis can be done in Twitter.
[todo: examples in ThinkUp]

### Frequent Pattern Analysis
Frequent Pattern Analysis looks at itemsets (e.g. words) that often occur together, for example, {"barack obama", "politics", "united states"}. Frequent itemsets can be used to derive Association Rules, which provide a valuable information on how categorical variables are related to each other. Non-trivial examples include, for instance, which car brands are related to {"realiable", "cheap", "5 seats"} per country. Frequent pattern analysis help users both qualitatively (co-occurrence among sets or words, classes and hierarchies) and quantitatively (number of co-occurrences, strength of the implication, etc).
[todo: examples in ThinkUp]

### Contributions of this proposal may include but are not limited to:
* Algorithm for mining closed frequent itemsets in data stream using sliding window approach
* New qualitative insights on the co-occurrence of words
* Graph visualizations (e.g. implications among words)
* Several types of charts (distribution of co-occurrences for a given set of words, confidence of the rules, etc)
* Prediction/Suggestion of related content
* Formal concepts and concept lattice: Automatic discovery of generalization/specialization classes

