To enable ThinkUp's verbose developer log, in the config.inc.php file, set the 
$THINKUP_CFG['log_location'] value, like this: 

```php
$THINKUP_CFG['log_location']              = 
$THINKUP_CFG['source_root_path'].'logs/crawler.log'; 
```

Then, SSH into your web server, run the crawler at the command line and tail -f crawler.log as you go. The output will look something like this (annotated).

[[https://img.skitch.com/20110324-x41yb6wq22grtx78uuwj88xnek.jpg]]