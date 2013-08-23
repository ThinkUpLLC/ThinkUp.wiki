An insight consists of three parts: a prefix, a body, and an optional attachment. [See a screenshot.](https://www.evernote.com/shard/s1/sh/25d84d9c-f006-481e-95c2-571228ef1564/983f17c9e9db0cac9bdc2280a76214f5/res/8e55f61c-d178-4512-a5e8-0c3a73d58a64/skitch.png)

This guide explains how to structure and write insights.

## Insight Prefix

Insight prefixes consist of 2 to 4 words, are non-capital case, typically end in a colon (rarely an exclamation point) and wherever possible, are unique to that particular insight. They serve as the insight title. The prefix should capture the essence of the insight's purpose with personality and flair, and differentiate insights to make the stream easy to scan.

Examples include:

* Time machine:
* Made the list:
* New 7-day record!
* Stuff you liked:
* Post of the week:

### Color

TODO: Discuss prefix label colors here (green and blue's relationship to insight emphasis)

### Icon

TODO: Discuss icon choices here, include link to Glyphicons possibilities.

## Insight Body

An insight's body copy should be 1 or 2 sentences summarizing a point that makes the user _feel_ something or offers a call to action. The following are guidelines for writing effective insight body copy that will match existing insights.

### Write complete sentences.

Avoid sentence fragments. Each sentence should be a complete thought which ends in the appropriate punctuation (such as a period).

* Do: Lamarr Wilson's video touched a nerve! 55% of viewers liked it and 45% disliked it.
* Don't: Lamarr Wilson's video touched a nerve 55% of viewers liked it and 45% disliked it 

There is one exception to this rule: When the insight text prefaces an insight attachment, like a list of posts or user. In that case, it can be a fragment that ends in a colon. An example might read "5 interesting users followed @capndesign:" followed by a list of those users in the insight attachment.

Use exclamation points sparingly, and only for truly unusual, exciting insights. 

### Use third person.

Refer to the user to whom the insight applies by network user name. This makes insights shareable/readable to the outside world.

* Do: @dougw is on a new list, awesome-developers.
* Don't: You are on a new list, awesome-developers.

Link usernames, posts, list names, etc to the source network wherever possible. Preface Twitter handles with an @ sign.

### Localize network terms.

An insight should use network-specific verbs and nouns. You don't tweet on Facebook, and you don't like on Twitter. Examples: tweet/post/status update/checkin, retweet/reshare/reblog, liked/faved/+1'ed, comment/reply. Developers: the InsightTerms class does this conversion for you.

### Use numerals, not words. 

* Do: @ginatrapani's tweets averaged 1 reply every 7 days last week.
* Don't: @ginatrapani's tweets averaged one reply every 7 days last week.

### Bold key stats.

* Do: @anildash favorited **15 tweets yesterday**.
* Don't @anildash favorited 15 tweets yesterday.

### Write conversationally. 

Communicate an insight the way you'd tell a friend (versus a robot reciting statistics).

* Do: @soandso favorited 1 tweet every hour yesterday.
* Don't: @soandso favorited 1 tweet every 1 hour 1 day ago.

### Avoid gender pronouns.

Not all networks provide gender information about its users, and using the non-gendered plural (them/themself) is awkward.

* Do: dougw's tweet got 15 favorites today, 2x dougw's 30-day average.
* Don't: dougw's tweet got 15 favorites today, 2x their 30-day average.

### Be brief.

Drop unnecessary words (without sacrificing clarity).

### Show user icons where applicable.

Humans have an innate emotional response to faces, especially ones they recognize.

## Insight Attachment

TODO - Discuss: 

* user, post, and list links 
* charts and other visuals (Google Charts API, D3)
* attachment expansion while showing top item and not.
* setting the expansion button icon