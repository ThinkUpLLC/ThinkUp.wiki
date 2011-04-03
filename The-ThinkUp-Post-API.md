# The ThinkUp Post API

The ThinkUp Post API is still a work in progress but it has reached a stage where some formal documentation will be very useful for those helping test it and ensure that it's everything it can be. 

## How does it work?

The file to query for API results is located in <thinkup>/webapp/api/v1/post.php. There are a number of API call "types" and these can be specified in the "type" GET variable. Different API call types have their own set of required and optional parameters. Some of these are mapped to work in exactly the same way as the Twitter API but some are ThinkUp specific.

The output from the API is going to be modelled to look as much like the [[Twitter Mentions API|http://dev.twitter.com/doc/get/statuses/mentions]] as possible. This, however, is still a work in progress.

## How do I use it?

Using it is quite simple. Let's say you wanted to make an API call of type "user_posts" for the user "samwhoo", your request would look like this:

`http://example.com/your_thinkup_install/webapp/api/v1/post.php?type=user_posts&username=samwhoo`

And that will output the latest 20 posts made by samwhoo. 

# API Call Types

* [[Post|The ThinkUp Post API: Post]]
* [[Post Retweets|The ThinkUp Post API: Post Retweets]]
* [[Post Replies|The ThinkUp Post API: Post Replies]]
* [[Related Posts|The ThinkUp Post API: Related Posts]]
* [[Most Replied to Posts|The ThinkUp Post API: Most Replied to Posts]]
* [[Most Retweeted Posts|The ThinkUp Post API: Most Retweeted Posts]]
* [[User Posts|The ThinkUp Post API: User Posts]]
* [[User Mentions|The ThinkUp Post API: User Mentions]]
* [[User Questions|The ThinkUp Post API: User Questions]]
* [[User Replies|The ThinkUp Post API: User Replies]]
* [[User Posts in Range|The ThinkUp Post API: User Posts in Range]]