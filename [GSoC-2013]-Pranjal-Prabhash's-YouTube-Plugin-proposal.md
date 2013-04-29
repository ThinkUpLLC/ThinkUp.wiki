-------------------------------------------------
# Installations
================
cURL, ZendFramework, PHP version > 5.0, MySQL

# Steps:
========

1. Authentication
------------------
"The PHP client library can be used to retrieve public feeds or to execute authenticated operations. All public feeds are read-only and do not require any authentication. Authenticated operations, on the other hand, include the retrieval of private feeds, such as a user's inbox feed, as well as write, upload, update and delete operations. You will need to sign up for a developer key to be able to execute authenticated operations." - _Source: https://developers.google.com/youtube/2.0/developers_guide_php#Authentication_

2. Once A User has been authenticated, we can retrieve  a list of videos user "might" like. Hence a search can be created categorically based upon:

**Standard feed for a user: _(Source: https://developers.google.com/youtube/2.0/reference#Standard_feeds)_  
**Region Specific Feed for a user _(Source: https://developers.google.com/youtube/2.0/reference#Region_specific_feeds)_  
**Category specific Feed _(source: https://developers.google.com/youtube/2.0/reference#Category_specific_standard_feeds)_  

3. Feeds
---------

The feed which we will get will consist of Views, Likes, Comments and more which can be seen from the code extract from Google Youtube ZendFramework GData API

> _function printVideoEntry($videoEntry)_   
>   _{_   
>   _// the videoEntry object contains many helper functions_   
>   _// that access the underlying mediaGroup object_   
  _echo 'Video: ' . $videoEntry->getVideoTitle() . "\n";_   
  _echo 'Video ID: ' . $videoEntry->getVideoId() . "\n";_   
>  _echo 'Updated: ' . $videoEntry->getUpdated() . "\n";_   
>  _echo 'Description: ' . $videoEntry->getVideoDescription() . "\n";_   
>  _echo 'Category: ' . $videoEntry->getVideoCategory() . "\n";_   
>  _echo 'Tags: ' . implode(", ", $videoEntry->getVideoTags()) . "\n";_   
>  _echo 'Watch page: ' . $videoEntry->getVideoWatchPageUrl() . "\n";_   
>  _echo 'Flash Player Url: ' . $videoEntry->getFlashPlayerUrl() . "\n";_   
>  _echo 'Duration: ' . $videoEntry->getVideoDuration() . "\n";_   
>  _echo 'View count: ' . $videoEntry->getVideoViewCount() . "\n";_   
>  _echo 'Rating: ' . $videoEntry->getVideoRatingInfo() . "\n";_   
>  _echo 'Geo Location: ' . $videoEntry->getVideoGeoLocation() . "\n";_   
>  _echo 'Recorded on: ' . $videoEntry->getVideoRecorded() . "\n";_   
>  
>  _  
>  _//see the paragraph above this function for more information on the_   
>  _// 'mediaGroup' object. in the following code, we use the mediaGroup_   
>  _// object directly to retrieve its 'Mobile RSTP link' child_   
>  _foreach ($videoEntry->mediaGroup->content as $content) {_   
>    _if ($content->type === "video/3gpp") {_   
>      _echo 'Mobile RTSP link: ' . $content->url . "\n";_   
>    _}_   
>  _}_   

  
>  _echo "Thumbnails:\n";_   
>  _$videoThumbnails = $videoEntry->getVideoThumbnails();_   

  
>  _foreach($videoThumbnails as $videoThumbnail) {_   
>    _echo $videoThumbnail['time'] . ' - ' . $videoThumbnail['url'];_   
    _echo ' height=' . $videoThumbnail['height'];_   
    _echo ' width=' . $videoThumbnail['width'] . "\n";_   
  _}_   
_}_

But this feed can only be obtained for an authenticated User's Video. To check whether the user "owns" the video, "getEditLink" method has to be called on that entry.

We can also get the number of likes and dislikes, thumbnails, user comments.

4. Utilizing Data (Insights)
----------------------------
* We can have a graphical structure just like Git has where we can put the X-Axis as the time frame in Days/months/years, while keeping the Y-Axis as a stage below what X-axis is. Say X-Axis is in years, then We can put Y-Axis in months. Different colors will identify the number of views.

![Alt text](http://goo.gl/4qWwJ)

I am fond of this description of a data because, it speaks of everything. For example with just a look we can say when a video was viewed the maximum or, thhe time time when most people commented on it. so for any data when plot with respect with time, this method can be used.  And to get this representation a (very)basic idea of CSS is required. 

* A **pie Chart** can be used to show the number of likes and dislikes in a given time frame.

* _Although I have not yet read anything about obtaining the geographical location of users who viewed the video, but in case I get that information, then We can get an idea of the region where the video is more popular._

* We can also get **Demographics**. Thus we can create a pie chart depicting the number of users in various age groups who have viewed the video.

------------------------------------------------------------------
_Source: https://developers.google.com/youtube/_
------------------------------------------------------------------