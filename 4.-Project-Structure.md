# Project structure

The vast majority of the code written was in folder `src/AppBundle/`

## Command

In `src/AppBundle/Command/` are the scripts meant to be run throught command line. For each website we would crawl, there would be a file named `{$Webstie}Crawler.php`. Each of these file are a class of their own extending an abstract class in `PageCrawler.php`. The `execute` function required for every command file is inside PageCrawler, so every crawler gets executed the same way:
* Load models (entities as Symfony call them).
* Load logger.
* Execute crawling of the page given by the input argument, and return the text inside the html tag of interest.
* Parse the returned text and return an integer of the number of fans.
* Insert an entry into table `{$Website}Pages` with the path, if it doesn't already exist, and insert the integer value into `{$Website}FanCounts`.

Whenever we would have to write a new crawler for a new website, we would have to write functions `executeCrawling()` and `parseText()`. See `TwitterCrawler.php` which acts more as an example template than an actual file.

## Entities

Entities is `src/AppBundle/Entity/` are the files defining the tables in database, and handling data manipulation. As mentioned earlier, every website we want to crawl have the tables, `{$Website}Pages` and `{$Website}FanCounts`. As such, each entities for every website are identical (pretty much a copy-pasta) and all extend from abstract classes `Page` and `FanCount`. Encoding data into json according to each specified format is handled into `Page.php` they are always formatted the same way.

## Controllers

Only one file `src/AppBundle/Controller/FanController` is required for handling routes. Each function for each route passes down to `renderFanCounts` the class name of its Entity `{$Website}Page` to be instanciated so its data can be queried, formatted and rendered.

## Cronjobs

In `bin/` is located the file `cronjobs.php` used for listing commands to be ran at regular intervals. It uses the library [jobbyphp/jobby](https://github.com/jobbyphp/jobby) and according to its documentation, all we would have to to would be to include de line `* * * * * php /path/to/smallbackendproject/bin/cronjobs.php 1>> /dev/null 2>&1` into one of our crontab files.

**Full Disclosure: I couldn't make the cron job work on my own computer, but this is the file that would need to be ran in crontab file.**