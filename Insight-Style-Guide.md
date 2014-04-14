This guide explains how to structure and write insights.

Insights are the individual messages that ThinkUp delivers as a stream to users, giving them information about their activity. The name "insight" was chosen because that's exactly what a person should get from looking at one: some insight into what their activity, or their interactions with their connections, really _means_.

Insights should be created with a mind to what emotion they are attempting to evoke, and it's critically important that the design, writing and experience of interacting with insights stay true to ThinkUp's values of being positive, encouraging, challenging, smart and unexpectedly delightful.

An insight consists of three parts: a [prefix](https://github.com/ginatrapani/ThinkUp/wiki/Insight-Style-Guide#insight-prefix), a [body](https://github.com/ginatrapani/ThinkUp/wiki/Insight-Style-Guide#insight-body), and an optional [attachment](https://github.com/ginatrapani/ThinkUp/wiki/Insight-Style-Guide#insight-attachment). [See a screenshot with a sample of existing insights.](https://dl.dropboxusercontent.com/u/2301382/Gina_Trapani_s_ThinkUp-2%203.png)

## Insight Prefix

Insight prefixes consist of 2 to 4 words in sentence case, typically end in a colon (rarely an exclamation point) and should be unique to that particular insight. They serve as the title to the insight. The prefix should capture the essence of the insight's purpose with personality and flair, and differentiate insights to make the stream easy to scan. They're deliberately designed to be secondary to the insight body, so assume prefixes are slightly subordinate to the body of the insight, even though they precede it.

Examples include:

* Time machine:
* Made the list:
* New 7-day record!
* Stuff you liked:
* Post of the week:

### Color

Insight prefixes are blue by default, though it's possible to define a higher level of emphasis in an insight for particularly important or exciting achievements and announcements. High-emphasis insight prefixes are shown in green, to contrast from the usual blue prefixes.

By default, green high-emphasis prefixes should be for events or insights which occur so rarely that a user would never see more than one per day.

### Icon

The most evocative way to distinguish insight prefixes is by the use of the small icons which begin each prefix. ThinkUp uses the Font Awesome icon library to provide hundreds of choices for insight creators to use to illustrate their insights. These icons are particularly critical on mobile devices, where insight prefix icons are isolated in a prominent area of ThinkUp's stream display.

Take a look at the [full list of Font Awesome icons](http://fortawesome.github.io/Font-Awesome/icons/) to see the choices. And of course, insight prefix icons should be chosen with a mind to minimizing the re-use of icons already incorporated into other insights.

## Insight Body

An insight's body copy should be 1 or 2 sentences summarizing a point that makes the user _feel_ something or offers a call to action. The following are guidelines for writing effective insight body copy that matches existing insights. Note that examples below are intended to address isolated details and may lack features illustrated by other examples, eg. bolding.

### Write complete sentences.

Avoid sentence fragments. Each sentence should be a complete thought which ends in the appropriate punctuation (such as a period).

* Don't: Lamarr Wilson's video touched a nerve 55% of viewers liked it and 45% disliked it 
* Do: Lamarr Wilson's video touched a nerve! 55% of viewers liked it and 45% disliked it.

There is one exception to this rule: When the insight text prefaces an insight attachment, like a list of posts or users. In that case, it can be a fragment that ends in a colon. An example might read "On this day in years past, @ginatrapani liked:" followed by a list of posts in the insight attachment.

Use exclamation points sparingly, and only for truly unusual, exciting insights. 

### Use third person.

Refer to the user to whom the insight applies by network user name. 

* Don't: You are on a new list, awesome-developers.
* Do: @dougw is on a new list, awesome-developers.

Preface Twitter handles with an @ sign. 

Insights use the network user name of the account because an individual ThinkUp user might have several different services connected to their ThinkUp login. Also, it makes insights shareable/readable to the outside world.

### Link to the source network.

Wherever possible, link usernames, posts, lists/groups, etc, to the relevant URLs (profile page, permalink, etc.) at the source network. 

### Avoid gender pronouns.

One of the tricky parts of writing without using second-person words like "you" is that ThinkUp does not capture information about gender, if any, of the network user to whom the insight refers. So, find phrasings which avoid this issue instead of calling attention to it.

* Don't: @dougq is on a new list, awesome-developers, which is his/her 411th list membership.
* Do: @dougw is on a new list, awesome-developers, which makes a grand total of 411 lists.

Also avoid using the their/themselves plural form to refer to people, because it sounds really awkward:

* Don't: @dougw's tweet got 15 favorites today, double their 30-day average.
* Do: @dougw's tweet got 15 favorites today, double the 30-day average.

### Localize network terms.

An insight should use network-specific verbs and nouns. You don't tweet on Facebook, and you don't like on Twitter. Examples: 

* tweet/post/status 
* update/checkin
* retweet/reshare/reblog
* liked/faved/+1'd
* comment/reply. 

The [InsightTerms](https://github.com/ginatrapani/ThinkUp/blob/master/webapp/_lib/class.InsightTerms.php) class does this conversion for you.

### Use numerals, not words. 

* Don't: @ginatrapani's tweets averaged one reply every 7 days last week.
* Do: @ginatrapani's tweets averaged 1 reply every 7 days last week.

Format potentially large numbers.

* Don't: @ginatrapani is on a new list, bloggers, bringing the total to 4854 lists.
* Do: @ginatrapani is on a new list, bloggers, bringing the total to 4,854 lists.

An exception to this is that insights which use multiples should use words to spell them out, if possible.

* Don't: @dougw's tweet got 15 favorites today, 2x the 30-day average.
* Do: @dougw's tweet got 15 favorites today, double the 30-day average.

### Bold key stats.

* Don't @anildash favorited 157 tweets yesterday.
* Do: @anildash favorited **157 tweets** yesterday.

### Write conversationally. 

Communicate an insight the way you'd tell a friend (versus a robot reciting statistics). Don't be afraid to be funny or lighthearted.

* Don't: @jack favorited 1 tweet every 1 hour 1 day ago.
* Do: @jack favorited 1 tweet every hour yesterday.

### Avoid passive voice.

* Don't: 2 tweets were favorited by 10 users.
* Do: 10 users favorited 2 tweets.

### Be positive and encouraging.

This is one of the most fundamental aspects of ThinkUp's "personality" as an application. Not every bit of feedback is going to be information that a user wants to hear about their social networking activity, so insights should phrase things affirmatively where possible.

* Don't: John's status update got 13 likes, down from 15 on last week's best update.
* Do: John's status update got 13 likes, almost as many likes as the high of 15 last week.

### Be brief.

Drop unnecessary words (without sacrificing clarity).

### Show user icons where applicable.

Humans have an innate emotional response to faces, especially ones they recognize. If you can show avatars or user pictures inline to tell the story of an insight, do it!

### Colors

ThinkUp has a defined palette for details within Insights and their attachments; These should apply to any charts, graphs or visualizations you generate. 

<table>
  <tr><th>Color Name</th><th>Hex Value</th><th>Swatch</th></tr>

  <tr><th><h4>System Colors</h4></th><td>&nbsp;</td><td>&nbsp;</td></tr>

  <tr><td>ThinkUp Blue</td><td>#46BCFF</td><td><img src="http://placehold.it/100x16/46BCFF/46BCFF"></td></tr>
  <tr><td>&nbsp;</td><td>#3EA5CF</td><td><img src="http://placehold.it/100x16/3EA5CF/3EA5CF"></td></tr>
  <tr><td>&nbsp;</td><td>#2785D3</td><td><img src="http://placehold.it/100x16/2785D3/2785D3"></td></tr>
  <tr><td>&nbsp;</td><td>#CFDEE6</td><td><img src="http://placehold.it/100x16/CFDEE6/CFDEE6"></td></tr>
  <tr><td>&nbsp;</td><td>#B9C7CE</td><td><img src="http://placehold.it/100x16/B9C7CE/B9C7CE"></td></tr>

  <tr><td>Blue Actions</td><td>#125C9C</td><td><img src="http://placehold.it/100x16/125C9C/125C9C"></td></tr>
  <tr><td>Red Warning</td><td>#D0021B</td><td><img src="http://placehold.it/100x16/D0021B/D0021B"></td></tr>
  <tr><td>Green Success</td><td>#4CD764</td><td><img src="http://placehold.it/100x16/4CD764/4CD764"></td></tr>
  <tr><td>&nbsp;</td><td>#417505</td><td><img src="http://placehold.it/100x16/417505/417505"></td></tr>

  <tr><td>Gray</td><td>#666</td><td><img src="http://placehold.it/100x16/666/666"></td></tr>
  <tr><td>&nbsp;</td><td>#999</td><td><img src="http://placehold.it/100x16/999/999"></td></tr>
  <tr><td>&nbsp;</td><td>#DBDBDB</td><td><img src="http://placehold.it/100x16/DBDBDB/DBDBDB"></td></tr>
  <tr><td>&nbsp;</td><td>#F0F0F0</td><td><img src="http://placehold.it/100x16/F0F0F0/F0F0F0"></td></tr>

  <tr><th><h4>System Themes</h4></th><td>&nbsp;</td><td>&nbsp;</td></tr>

  <tr><td>Pea</td><td>#9DD767</td><td><img src="http://placehold.it/100x16/9DD767/9DD767"></td></tr>
  <tr><td>&nbsp;</td><td>#5FAC1C</td><td><img src="http://placehold.it/100x16/5FAC1C/5FAC1C"></td></tr>
  <tr><td>&nbsp;</td><td>#417505</td><td><img src="http://placehold.it/100x16/417505/417505"></td></tr>

  <tr><td>Salmon</td><td>#FC939E</td><td><img src="http://placehold.it/100x16/FC939E/FC939E"></td></tr>
  <tr><td>&nbsp;</td><td>#DA6070</td><td><img src="http://placehold.it/100x16/DA6070/DA6070"></td></tr>
  <tr><td>&nbsp;</td><td>#D0374B</td><td><img src="http://placehold.it/100x16/D0374B/D0374B"></td></tr>

  <tr><td>Creamsicle</td><td>#FFBB4E</td><td><img src="http://placehold.it/100x16/FFBB4E/FFBB4E"></td></tr>
  <tr><td>&nbsp;</td><td>#ff8f41</td><td><img src="http://placehold.it/100x16/FF8F41/FF8F41"></td></tr>
  <tr><td>&nbsp;</td><td>#F36400</td><td><img src="http://placehold.it/100x16/F36400/F36400"></td></tr>

  <tr><td>Sepia</td><td>#C0BDAF</td><td><img src="http://placehold.it/100x16/C0BDAF/C0BDAF"></td></tr>
  <tr><td>&nbsp;</td><td>#A19F8B</td><td><img src="http://placehold.it/100x16/A19F8B/A19F8B"></td></tr>
  <tr><td>&nbsp;</td><td>#8A876F</td><td><img src="http://placehold.it/100x16/8A876F/8A876F"></td></tr>

  <tr><td>Purple</td><td>#B690E2</td><td><img src="http://placehold.it/100x16/B690E2/B690E2"></td></tr>
  <tr><td>&nbsp;</td><td>#8E69C2</td><td><img src="http://placehold.it/100x16/8E69C2/8E69C2"></td></tr>
  <tr><td>&nbsp;</td><td>#7348B0</td><td><img src="http://placehold.it/100x16/7348B0/7348B0"></td></tr>

  <tr><td>Mint</td><td>#41DAB3</td><td><img src="http://placehold.it/100x16/41DAB3/41DAB3"></td></tr>
  <tr><td>&nbsp;</td><td>#24B98F</td><td><img src="http://placehold.it/100x16/24B98F/24B98F"></td></tr>
  <tr><td>&nbsp;</td><td>#1C8E6E</td><td><img src="http://placehold.it/100x16/1C8E6E/1C8E6E"></td></tr>

  <tr><td>Bubblegum</td><td>#F576B5</td><td><img src="http://placehold.it/100x16/F576B5/F576B5"></td></tr>
  <tr><td>&nbsp;</td><td>#B3487C</td><td><img src="http://placehold.it/100x16/B3487C/B3487C"></td></tr>
  <tr><td>&nbsp;</td><td>#8F3963</td><td><img src="http://placehold.it/100x16/8F3963/8F3963"></td></tr>

  <tr><td>Seabreeze</td><td>#44C9D7</td><td><img src="http://placehold.it/100x16/44C9D7/44C9D7"></td></tr>
  <tr><td>&nbsp;</td><td>#198A9C</td><td><img src="http://placehold.it/100x16/198A9C/198A9C"></td></tr>
  <tr><td>&nbsp;</td><td>#126370</td><td><img src="http://placehold.it/100x16/126370/126370"></td></tr>

  <tr><td>Dijon</td><td>#E4BF28</td><td><img src="http://placehold.it/100x16/E4BF28/E4BF28"></td></tr>
  <tr><td>&nbsp;</td><td>#C59301</td><td><img src="http://placehold.it/100x16/C59301/C59301"></td></tr>
  <tr><td>&nbsp;</td><td>#926D01</td><td><img src="http://placehold.it/100x16/926D01/926D01"></td></tr>

  <tr><td>Sandalwood</td><td>#FD8560</td><td><img src="http://placehold.it/100x16/FD8560/FD8560"></td></tr>
  <tr><td>&nbsp;</td><td>#D13A0A</td><td><img src="http://placehold.it/100x16/D13A0A/D13A0A"></td></tr>
  <tr><td>&nbsp;</td><td>#A02C08</td><td><img src="http://placehold.it/100x16/A02C08/A02C08"></td></tr>

  <tr><td>Caramel</td><td>#DD814B</td><td><img src="http://placehold.it/100x16/DD814B/DD814B"></td></tr>
  <tr><td>&nbsp;</td><td>#9E5E14</td><td><img src="http://placehold.it/100x16/9E5E14/9E5E14"></td></tr>
  <tr><td>&nbsp;</td><td>#71430E</td><td><img src="http://placehold.it/100x16/71430E/71430E"></td></tr>

</table>

### Old Colors

Prior to the launch of thinkup.com, an older palette was used to define colors in the app; These are listed here for reference for any legacy insights or UI elements but are deprecated. 
(Note: The table below has largely been extracted from the CSS and may need clean-up.)

<table>
  <tr><th>Color Name</th><th>Hex Value</th><th>Swatch</th><th>Sample Uses</th></tr>
  <tr><td>ThinkUp Blue</td><td>#00aeef</td><td><img src="http://placehold.it/100x16/00aeef/00aeef"></td><td></td></tr>
  <tr><td>ThinkUp Green</td><td>#31c22d</td><td><img src="http://placehold.it/100x16/31c22d/31c22d"></td><td></td></tr>
  <tr><td>purple</td><td>#a923b5</td><td><img src="http://placehold.it/100x16/a923b5/a923b5"></td><td></td></tr>
  <tr><td>gray</td><td>#7d7d7d</td><td><img src="http://placehold.it/100x16/7d7d7d/7d7d7d"></td><td></td></tr>
  <tr><td>black</td><td>#000000</td><td><img src="http://placehold.it/100x16/000000/000000"></td><td>Insight prefix text</td></tr>
  <tr><td>yellow</td><td>#f8f8b1</td><td><img src="http://placehold.it/100x16/f8f8b1/f8f8b1"></td><td></td></tr>
  <tr><td>dark gray</td><td>#979795</td><td><img src="http://placehold.it/100x16/979795/979795"></td><td></td></tr>
  <tr><td>off-white</td><td>#faf9f2</td><td><img src="http://placehold.it/100x16/faf9f2/faf9f2"></td><td></td></tr>
  <tr><td>&nbsp;</td><td>#cccccc</td><td><img src="http://placehold.it/100x16/cccccc/cccccc"></td><td>Insight body text; insight prefix emphasis</td></tr>
  <tr><td>&nbsp;</td><td>#3A87AD</td><td><img src="http://placehold.it/100x16/3A87AD/3A87AD"></td><td>Default insight prefix background</td></tr>
  <tr><td>&nbsp;</td><td>#468847</td><td><img src="http://placehold.it/100x16/468847/468847"></td><td>Emphasized insight prefix background</td></tr>
  <tr><td>&nbsp;</td><td>#0088CC</td><td><img src="http://placehold.it/100x16/0088CC/0088CC"></td><td>Insight links</td></tr>
  <tr><td>&nbsp;</td><td>#005580</td><td><img src="http://placehold.it/100x16/005580/005580"></td><td>Insight links, hovered</td></tr>
  <tr><td></td><td>#ffffff</td><td><img src="http://placehold.it/100x16/ffffff/ffffff"></td><td></td></tr>
  <tr><td></td><td>#ffb300</td><td><img src="http://placehold.it/100x16/ffb300/ffb300"></td><td></td></tr>
  <tr><td></td><td>#f5f5f5</td><td><img src="http://placehold.it/100x16/f5f5f5/f5f5f5"></td><td></td></tr>
  <tr><td></td><td>#f5ac00</td><td><img src="http://placehold.it/100x16/f5ac00/f5ac00"></td><td></td></tr>
  <tr><td></td><td>#ebebeb</td><td><img src="http://placehold.it/100x16/ebebeb/ebebeb"></td><td></td></tr>
  <tr><td></td><td>#e41b17</td><td><img src="http://placehold.it/100x16/e41b17/e41b17"></td><td></td></tr>
  <tr><td></td><td>#e2e2e2</td><td><img src="http://placehold.it/100x16/e2e2e2/e2e2e2"></td><td></td></tr>
  <tr><td></td><td>#dff0d8</td><td><img src="http://placehold.it/100x16/dff0d8/dff0d8"></td><td></td></tr>
  <tr><td></td><td>#dddddd</td><td><img src="http://placehold.it/100x16/dddddd/dddddd"></td><td></td></tr>
  <tr><td></td><td>#cacaca</td><td><img src="http://placehold.it/100x16/cacaca/cacaca"></td><td></td></tr>
  <tr><td></td><td>#b94a48</td><td><img src="http://placehold.it/100x16/b94a48/b94a48"></td><td></td></tr>
  <tr><td></td><td>#aa0033</td><td><img src="http://placehold.it/100x16/aa0033/aa0033"></td><td></td></tr>
  <tr><td></td><td>#999999</td><td><img src="http://placehold.it/100x16/999999/999999"></td><td></td></tr>
  <tr><td></td><td>#89cff1</td><td><img src="http://placehold.it/100x16/89cff1/89cff1"></td><td></td></tr>
  <tr><td></td><td>#6699cc</td><td><img src="http://placehold.it/100x16/6699cc/6699cc"></td><td></td></tr>
  <tr><td></td><td>#666666</td><td><img src="http://placehold.it/100x16/666666/666666"></td><td></td></tr>
  <tr><td></td><td>#333333</td><td><img src="http://placehold.it/100x16/333333/333333"></td><td></td></tr>
  <tr><td></td><td>#009dd6</td><td><img src="http://placehold.it/100x16/009dd6/009dd6"></td><td></td></tr>
  <tr><td></td><td>#008000</td><td><img src="http://placehold.it/100x16/008000/008000"></td><td></td></tr>
</table>

<!-- Color Palette https://dl.dropboxusercontent.com/u/2301382/ThinkUp-color-palette.png -->

## Insight Attachment

TODO - Discuss: 
* user, post, and list links 
* charts and other visuals (Google Charts API, D3)
* attachment expansion while showing top item and not.
* setting the expansion button icon

## Best Practices for Coding Insights

Developer guidelines for coding insights.

### File structure

* insightname.php and insightname.tpl
* Available view templates that list users, posts
* TestOfInsightName.php and all_plugin_tests.php
* These files can be automatically generated by running:
`./extras/dev/makeplugin/makeinsight NameOfInsight YourName YourEmailAddress`

### Performance 

* If there is no possibility of new data since last crawl, check if insight has already been generated before generating it.
* Optimize your SQL. Run EXPLAIN, consider indexes, and larger data sets.
* Curb the number of queries the insight runs to generate.

### Metadata

* Title and description for Insights Generator settings page
* Scheduling insights

### Available chart APIs

* [D3](http://d3js.org/)
* [Google Charts](https://developers.google.com/chart/interactive/docs/index)