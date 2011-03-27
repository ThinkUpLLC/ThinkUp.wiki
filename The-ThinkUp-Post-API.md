# The ThinkUp Post API

The ThinkUp Post API is still a work in progress but it has reached a stage where some formal documentation will be very useful for those helping test it and ensure that it's everything it can be. 

## How does it work?

The file to query for API results is located in <thinkup>/webapp/api/v1/post.php. There are a number of API call "types" and these can be specified in the "type" GET variable. Different API call types have their own set of required and optional parameters. Some of these are mapped to work in exactly the same way as the Twitter API but some are ThinkUp specific.

The output from the API is going to be modelled to look as much like the [[Twitter Mentions API|http://dev.twitter.com/doc/get/statuses/mentions]] as possible. This, however, is still a work in progress.

## How do I use it?

Using it is quite simple. Let's say you wanted to make an API call of type "user_posts" for the user "samwhoo", your request would look like this:

http://example.com/your_thinkup_install/webapp/api/v1/post.php?type=user_posts&username=samwhoo

And that will output the latest 20 posts made by samwhoo. 

# API Call Types

# post

Gets a single post.

### Required arguments

* **post_id**

    The ID of the post to retrieve.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# post_retweets

Gets all retweets to a post.

### Required arguments

* **post_id**

    The ID of the post to retrieve retweets of.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date"). The default direction to order results from this call are descending.

* **unit**

    I'm not 100% sure what this does yet. It defaults to 'km' though.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# post_replies

Gets the replies to a post.

### Required arguments

* **post_id**

    The ID of the post to retrieve replies to.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date"). The default direction to order results from this call are descending.

* **unit**

    I'm not 100% sure what this does yet. It defaults to 'km' though.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# related_posts

Gets posts that are related to a post. By this we mean replies and retweets.

### Required arguments

* **post_id**

    The ID of the post to find related posts for.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_posts_most_replied_to

Gets a user's most replied to posts.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_posts_most_retweeted

Gets a user's most retweeted posts.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_posts

Gets a user's posts.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date").

* **direction** 

    The direction to order the results in. Can be either DESC or ASC. Defaults to DESC.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_mentions

Gets posts that a user is mentioned in.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date").

* **direction** 

    The direction to order the results in. Can be either DESC or ASC. Defaults to DESC.

* **include_rts**

    Whether or not to include retweets as mentions. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_questions

Gets question posts by a user. This will return all of the posts a user has made that contain questions.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date").

* **direction** 

    The direction to order the results in. Can be either DESC or ASC. Defaults to DESC.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

# user_replies

Gets the replies to a specific user.

### Required arguments

* **user_id** or **username**

    Only one of these is required. They are to specify the user to gather posts for in this call.

### Optional Arguments

* **network**

    The network to use in the call. Defaults to 'twitter'.

* **order_by**

    The column to order the results by. Defaults to chronological order ("date").

* **direction** 

    The direction to order the results in. Can be either DESC or ASC. Defaults to DESC.

* **count**

    The number of results to display from this API call. Defaults to 20.

* **page**

    The page of results to display for this API call. Defaults to 1.

* **include_entities**
    
    Whether or not to include [[Tweet Entities|http://dev.twitter.com/pages/tweet_entities]] in the output. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **include_replies**

    Whether or not to include replies to this post in the output. This argument is recursive and will retrieve replies to replies also. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **trim_user**

    If set to true, this flag strips the user part of the output to just the user's ID and nothing else. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.

* **human_readable**

    Whether or not to output human readable JSON. This affects the amount of whitespace in the result. If set to true, the JSON output will be indented and formatted in a human readable way. Defaults to false. This argument can be set to true by making it equal to either **1**, **t** or **true**.