# The ThinkUp Post API

The ThinkUp Post API is still a work in progress but it has reached a stage where some formal documentation will be very useful for those helping test it and ensure that it's everything it can be. 

**Keep in mind that this is not yet merged into the master branch. It is currently an experimental feature found only in [[this branch|https://github.com/samwho/ThinkUp/tree/565-post-reply-json-output]].**

## How does it work?

The file to query for API results is located in <thinkup>/webapp/api/v1/post.php. There are a number of API call "types" and these can be specified in the "type" GET variable. Different API call types have their own set of required and optional parameters. Some of these are mapped to work in exactly the same way as the Twitter API but some are ThinkUp specific.

The output from the API is going has been modelled to look as much like the [[Twitter Mentions API|http://dev.twitter.com/doc/get/statuses/mentions]] as possible. Any ThinkUp specific data can be found in a "thinkup" variable in each post and user when the output has been JSON decoded.

**Important:** The ThinkUp API currently does not support any authentication methods. Because of this, you will not be able to query for protected posts using the API. The API will only return posts that are publicly visible on Twitter.

## How do I use it?

Using it is quite simple. Let's say you wanted to make an API call of type "user_posts" for the user "samwhoo", your request would look like this:

`http://example.com/your_thinkup_install/webapp/api/v1/post.php?type=user_posts&username=samwhoo`

And that will output the latest 20 posts made by samwhoo (as the default number of posts to return is 20).

## Consistency

Unlike the Twitter API, the ThinkUp API tries its best to return to you the same format of data for every call to the API. The format that posts (tweets) are returned in remains consistent regardless of what API call you are making.

This [[Anatomy of a Tweet|http://www.scribd.com/doc/30146338/map-of-a-tweet]] pdf is what was followed when determining the fields to use and what data to put in them. It's a very good start for anyone wishing to learn the Twitter or ThinkUp API.

## Facebook Support

As of this moment, you **can** use the API to search for Facebook posts but it is untested and experimental. The aim of this first iteration of the API was to nail Twitter support. 

## API Call Types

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

## Error types

* [[NotFoundException|The ThinkUp API: NotFoundException]]
* [[APICallTypeNotRecognised|The ThinkUp API: APICallTypeNotRecognised]]
* [[UserNotFoundException|The ThinkUp API: UserNotFoundException]]
* [[RequiredArgumentMissingException|The ThinkUp API: RequiredArgumentMissingException]]