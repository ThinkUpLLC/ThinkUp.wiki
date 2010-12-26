ThinkUp is a work in progress, and certain problems can occur on different server setups. Here's a list of known problems and solutions. If you've got one which doesn't appear here, please add it to this page.

h3. Contents

# Crawler constantly encounters Twitter API errors, ERROR 502 (Increase API error rate) #api-errors
# Friends/followers or other Twitter data never shows up no matter how many times it crawls (Increase API error rate) #outdated-data
# Can't add Facebook page (register Facebook user profile, choose page from "Likes" dropdown) #facebook-page
# Always have to manually update (set up RSS or cron auto-updates) #auto-updates
# "Error starting crawler; another crawl is already in progress" (crawl.pid file, etc) #crawl-in-progress
# "Fatal error: Maximum execution time of 30 seconds exceeded" (Add the following line to your config.inc.php: set_time_limit ( 500 ); ) #max-exec-time
# Maximum memory allowance (Add memory line to config.inc.php) #max-memory
# "SSL3_GET_SERVER_CERTIFICATE:certificate verify failed" ([[Mailing list thread|http://groups.google.com/group/thinkupapp/browse_thread/thread/b86557dbd6747ee7]]) #ssl-cert=error


h2(#api-errors) Crawler constantly encounters Twitter API errors, ERROR 502 (Increase API error rate) #api-errors

Twitter's API serves a lot of "fail whales", or HTTP errors. Every time ThinkUp encounters one, you will see it listed in red in your crawler log. By default, the ThinkUp crawler will give up after receiving 5 error responses from Twitter.com. To increase the number of errors ThinkUp tolerates, in the Twitter plugin's advanced options area, increase the number to something higher (like 50).

h2(#outdated-data). Friends/followers or other Twitter data never shows up no matter how many times it crawls

Twitter's API serves a lot of "fail whales", or HTTP errors. Every time ThinkUp encounters one, you will see it listed in red in your crawler log. By default, the ThinkUp crawler will give up after receiving 5 error responses from Twitter.com. To increase the number of errors ThinkUp tolerates, in the Twitter plugin's advanced options area, increase the number to something higher (like 50).
