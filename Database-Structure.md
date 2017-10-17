# Dababase Structure

For each website we want to crawl, wether it's facebook, twitter or instagram, database must have two tables always with the exact same schema:

### {$Website}Pages

| id | path | 
| :------------ |:--------------| 
| `int, primary key` | `string` |

Lists by their url path (path only, not full url) all pages that have been crawled at least once. New row will be inserted for a page that has been crawled for the first time.

### {$Website}FanCounts

|    id    |    id_page    |    value    |    date    |
|:---------|:--------------|:------------|:-----------|
| `int`    | `int`         | `int`       | `DateTime` |

Lists every result for a single crawling of a given page, stored in `value` field. `id_page` references the row of {$Website}Pages containing the path of the crawled page.

{$Website}FanCount belongs to one {$Website}Page and {$Website}Page has many {$Website}FanCounts.