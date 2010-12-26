
* Friends/followers or other Twitter data never shows up no matter how many times it crawls (Increase API error rate)
* Can't add Facebook page (register Facebook user profile, choose page from "Likes" dropdown)
* Always have to manually update (set up RSS or cron auto-updates)
* "Error starting crawler; another crawl is already in progress" (crawl.pid file, etc)
* "Fatal error: Maximum execution time of 30 seconds exceeded" (Add the following line to your config.inc.php: set_time_limit ( 500 ); )
* Maximum memory allowance (Add memory line to config.inc.php)
* "SSL3_GET_SERVER_CERTIFICATE:certificate verify failed" ([[Mailing list thread|http://groups.google.com/group/thinkupapp/browse_thread/thread/b86557dbd6747ee7]])