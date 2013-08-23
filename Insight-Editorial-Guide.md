Insights are the individual messages that ThinkUp delivers as a stream to users, giving them information about their activity. The name "insight" was chosen because that's exactly what a person should get from looking at one -- some insight into what their activity, or their interactions with their connections, really _means_.

Insights should be created with a mind to what emotion they are attempting to evoke, and it's critically important that the design, writing and experience of interacting with insights stay true to ThinkUp's values of being positive, encouraging, challenging, smart and unexpectedly delightful.

An insight consists of three parts: a prefix, a body, and an optional attachment. [See a screenshot.](https://www.evernote.com/shard/s1/sh/25d84d9c-f006-481e-95c2-571228ef1564/983f17c9e9db0cac9bdc2280a76214f5/res/8e55f61c-d178-4512-a5e8-0c3a73d58a64/skitch.png)

This guide explains how to structure and write insights.

## Insight Prefix

Insight prefixes consist of 2 to 4 words, are non-capital case, typically end in a colon (rarely an exclamation point) and should be unique to that particular insight. They serve as the title to the insight. The prefix should capture the essence of the insight's purpose with personality and flair, and differentiate insights to make the stream easy to scan, but they're deliberately designed to be somewhat secondary to the actual body of the insight, so prefixes should be assumed to be slightly subordinate to the body of the insight, even though they precede it.

Examples include:

* Time machine:
* Made the list:
* New 7-day record!
* Stuff you liked:
* Post of the week:

The "7-day record" insight shows the rare use of an exclamation point, illustrating a moment that can happen at most once per week.

### Color

Insight prefixes are blue by default, though it's possible to define a higher level of emphasis in an insight for particularly important or exciting achievements and announcements. High-emphasis insight prefixes are shown in green, to contrast from the usual blue prefixes.

By default, green high-emphasis prefixes should be for events or insights which occur so rarely that a user would never see more than one per day.

### Icon

The most evocative way to distinguish insight prefixes is by the use of the small icons which begin each prefix. ThinkUp uses the Font Awesome icon library to provide hundreds of choices for insight creators to use to illustrate their insights. These icons are particularly critical on mobile devices, where insight prefix icons are isolated in a prominent area of ThinkUp's stream display.

Take a look at the [full list of Font Awesome icons](http://fortawesome.github.io/Font-Awesome/icons/) to see the choices. And of course, insight prefix icons should be chosen with a mind to minimizing the re-use of icons already incorporated into other insights.

## Insight Body

An insight's body copy should be 1 or 2 sentences summarizing a point that makes the user _feel_ something or offers a call to action. The following are guidelines for writing effective insight body copy that matches existing insights.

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

Link usernames, posts, list names, etc to the source network wherever possible. Preface Twitter handles with an @ sign. Insights use network user name of the account because an individual ThinkUp user might have several different services connected to their ThinkUp login.

### Avoid gender pronouns.

One of the tricky parts of writing without using second-person words like "you" is that ThinkUp does not capture information about gender, if any, of the network user to whom the insight refers. So, find phrasings which avoid this issue instead of calling attention to it.

* Do: @dougw is on a new list, awesome-developers, which makes a grand total of 411 lists.
* Don't: @dougq is on a new list, awesome-developers, which is his/her 411th list membership.

Similarly, be sure to avoid using the their/themself plural form to refer to people, because it sounds really awkward:

* Do: @dougw's tweet got 15 favorites today, double the 30-day average.
* Don't: @dougw's tweet got 15 favorites today, double their 30-day average.

### Localize network terms.

An insight should use network-specific verbs and nouns. You don't tweet on Facebook, and you don't like on Twitter. Examples: tweet/post/status update/checkin, retweet/reshare/reblog, liked/faved/+1'ed, comment/reply. Developers: the InsightTerms class does this conversion for you.

### Use numerals, not words. 

* Do: @ginatrapani's tweets averaged 1 reply every 7 days last week.
* Don't: @ginatrapani's tweets averaged one reply every 7 days last week.

An exception to this is that insights which use multiples should use words to spell them out, if possible.

* Do: @dougw's tweet got 15 favorites today, double the 30-day average.
* Don't: @dougw's tweet got 15 favorites today, 2x the 30-day average.

### Bold key stats.

* Do: @anildash favorited **15 tweets yesterday**.
* Don't @anildash favorited 15 tweets yesterday.

### Write conversationally. 

Communicate an insight the way you'd tell a friend (versus a robot reciting statistics). Don't be afraid to be funny or lighthearted.

* Do: @jack favorited 1 tweet every hour yesterday.
* Don't: @jack favorited 1 tweet every 1 hour 1 day ago.

### Be positive and encouraging.

This is one of the most fundamental aspects of ThinkUp's "personality" as an application. Not every bit of feedback is going to be information that a user wants to hear about their social networking activity, so insights should phrase things affirmatively where possible.

* Do: John's status update got 13 likes, almost as many likes as the high of 15 last week.
* Don't: John's status update got 13 likes, down from 15 on last week's best update.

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