### What is config.inc.php?

`config.inc.php` is the file located in the `/webapp` directory of your ThinkUp install that defines many of the basic configuration settings that ThinkUp uses to run. If you complete the web-based installer for ThinkUp, these should automatically be defined correctly for you. If this does not work, or you want to further customize your ThinkUp installation, these are the values you can change:

## Application Settings

These affect the behavior and appearance of your ThinkUp install.

### Application title
This is the name ThinkUp uses as a title on public-facing parts of its user interface. Changing this value lets you rebrand ThinkUp to whatever you'd like to call it.

* Configuration variable: `$THINKUP_CFG['app_title']`
* Default value: `ThinkUp`

### Application's public directory
Enter the public path of thinkup's /webapp/ folder on your web server. (For example, if the /webapp/ folder is located at http://example.com/thinkup/, set to '/thinkup/'.)

* Configuration variable: `$THINKUP_CFG['site_root_path']`
* Default value: `/`

### Application's server directory
This is the file system path to the /thinkup/ folder. Note: The value listed here is _literally_ the default value for the server directory, so if it's not changed, your ThinkUp install won't work correctly.

* Configuration variable: `$THINKUP_CFG['source_root_path']`
* Default value:  `/your-server-path-to/thinkup/`

### Your timezone
Ugh. Los Angeles. You can see [PHP's list of timezone values](http://www.php.net/manual/en/timezones.php).

* Configuration variable: `$THINKUP_CFG['timezone']`
* Default value: `America/Los_Angeles`

### Smarty caching enabled
Smarty is the templating system ThinkUp uses to cache pages in the user interface. If you'd like to disable this caching, you can set the value to false.

* Configuration variable: `$THINKUP_CFG['cache_pages']`
* Default value: `true`

### Crawler time period
The crawler collects new updates from your networks. This value sets the minimum time in minutes that must elapse before the next crawl begins. It's set to 20 minutes by default to keep services like Twitter from getting upset by your ThinkUp install making too many requests.

* Configuration variable: `$THINKUP_CFG['rss_crawler_refresh_rate']`
* Default value: `20`

## Database Settings

These are the fundamental settings for how ThinkUp stores your data.

**Core Database Settings**

For many web hosts, you may have to change the first variable's default of "localhost" into something specific to your account. This information should be on the same web page or email that you get your password and other database information from.

### Database Host Name

* Configuration variable: `$THINKUP_CFG['db_host']`
* Default value: `localhost`

### Database Type

* Configuration variable: `$THINKUP_CFG['db_type']`
* Default value: `mysql`

### Database User Name

* Configuration variable: `$THINKUP_CFG['db_user']`
* Default value: `your_database_username`

### Database Password

* Configuration variable: `$THINKUP_CFG['db_password']`
* Default value: `your_database_password`

### Database Name
(This isn't your name, it's the name of the database where ThinkUp stores its information.)

* Configuration variable: `$THINKUP_CFG['db_name'] `
* Default value: `your_thinkup_database_name`

**Advanced Database Settings**

The first two values are blank by default.

### Database Socket

* Configuration variable: `$THINKUP_CFG['db_socket']`
* Default value: _none_

### Database Port

* Configuration variable: `$THINKUP_CFG['db_port']`
* Default value: _none_

### Database Table Prefix
If your ThinkUp install is sharing a database with another app that uses the same configuration, or you have more than one ThinkUp install on the same database, this prefix can be defined to keep the different applications from accidentally conflicting with each other's tables.

* Configuration variable: `$THINKUP_CFG['table_prefix']`
* Default value: `tu_`

### PDO Database Character Set

If you'd like to explicitly set the character set of your PDO object's database connection (presumably to utf8), you can do so with this value. Otherwise, ThinkUp won't explicitly define the character set. If you have no idea what this is, don't worry, you don't need it.

* Configuration variable:`$THINKUP_CFG['set_pdo_charset']`
* Default value: `false`


## Developer configuration settings

These settings are probably only used if you're troubleshooting or doing development on ThinkUp.

### Log Location
Putting in a file system path for this setting will cause ThinkUp to start logging all of its activity in detail, which can be very helpful for debugging errors or if you just want more information on what's going on. Also see [[Enable the crawler's verbose developer log]]

* Configuration variable: `$THINKUP_CFG['log_location']`
* Default value: `false`

### SQL Query Log Location

In addition to the application log, above, you can log every SQL query that ThinkUp makes to its database. To do so, provide a file system path to where ThinkUp should store these logs. By default, the "null" value means these logs are not recorded.

* Configuration variable: `$THINKUP_CFG['sql_log_location']`
* Default value: `null`

### Slow SQL Query Timing

If the SQL Query Log is enabled (see above), ThinkUp can also keep track of queries which take a particularly long time. How long is "particularly long"? Well, it's up to you; This variable lets you define that, in seconds and tenths of a second.

* Configuration variable: `$THINKUP_CFG['slow_query_log_threshold']`
* Default value: `2.0`

### Enable Debugging

This simple true/false setting determines whether ThinkUp will show detailed information about its operation right within the user interface of the app while you're working with it. That's handy if you want more performance data right from your web browser.

* Configuration variable: `$THINKUP_CFG['debug']`
* Default value: `true`

### Enable Profiler

This setting determines whether ThinkUp shows its peformance profiling data.

* Configuration variable: `$THINKUP_CFG['enable_profiler']`
* Default value: `false`

### Database Settings For Running Tests

Define these settings so that ThinkUp can make a separate database when it needs to run its code tests. That keeps the data in your primary database safe. These work just like the same values for your non-test data. 

**IMPORTANT: **Make sure these values go within the block of code at the end of _config.inc.php_ that looks like:

> if ((isset($_SESSION["MODE"]) && $_SESSION["MODE"] == "TESTS") || getenv("MODE")=="TESTS") {

> }

### Database User Name

* Configuration variable: `$THINKUP_CFG['db_user']`
* Default value: `your_test_database_username`

### Database Password

* Configuration variable: `$THINKUP_CFG['db_password']`
* Default value: `your_test_database_password`

### Database Name
(This isn't your name, it's the name of the database where ThinkUp stores its information.)

* Configuration variable: `$THINKUP_CFG['db_name'] `
* Default value: `thinkup_tests`

