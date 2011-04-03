This exception is thrown when there were no posts found for the API query that you made. This can be thrown even when you have made a valid API request, perhaps if the ThinkUp instance you are querying has not crawled Twitter in a little while or if they did not pick up the posts you are looking for in the last crawl.

There is also in interesting issue with retweets. ThinkUp does not seem to pick up retweets from people that you do not follow but it does update the original tweet's retweet count. This means that some posts will show up as having lots of retweets in a call to `user_posts_most_retweeted` but when querying that post under `post_retweets`, it is possible to get a lower number (or even this exception).

## Example

`webapp/api/v1/post.php?post_id=1815289696512409`

    {
        "error":{
            "type":"NotFoundException",
            "message":"No posts could be found for your request."
        }
    }