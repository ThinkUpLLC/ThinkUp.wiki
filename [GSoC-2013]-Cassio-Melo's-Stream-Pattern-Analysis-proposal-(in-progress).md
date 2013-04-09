# Motivation
This proposal addresses the problem of mining closed frequent itemsets over a data stream, resulting in new qualitative insights to complement existing ThinkUp analytics. Frequent itemsets can be seen as a groups of items (e.g. words) that often occur together, for example, {"barack obama", "politics", "united states"}. Frequent itemsets can be used to derive Association Rules, which provide a valuable information on how categorical variables are related to each other. Non-trivial examples include, for instance, which car brands are related to {"realiable", "cheap", "5 seats"} per country. Frequent pattern analysis help users both qualitatively (co-occurrence among sets or words, classes and hierarchies) and quantitatively (number of co-occurrences, strength of the implication, etc).

# Contributions of this proposal may include but are not limited to:
* Algorithm for mining closed frequent itemsets in data stream using sliding window approach
* New qualitative insights on the co-occurrence of words
* Graph visualizations (e.g. implications among words)
* Several types of charts (distribution of co-occurrences for a given set of words, confidence of the rules, etc)
* Prediction/Suggestion of related content
* Formal concepts and concept lattice: Automatic discovery of generalization/specialization classes

