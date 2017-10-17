# Getting started

## Running website

* Pull the git repository.
* Create a MySQL database with the name and credentials of your choice, and dump file `dump.sql` inside of it.
* Inside of root project folder, execute following command: `cp app/config/parameters.yml.dist app/config/parameters.yml`
* In newly created file `app/config/parameters.yml`, edit your database's credentials.
* Run command `composer install`
* Start development server with `composer dev-server`.
* Go see crawled data through urls http://localhost:8000/fans/facebook/cocacola?format=linechart, http://localhost:8000/fans/facebook/cocacola?format=table, http://localhost:8000/fans/facebook/cocacola?format=muliplepage.
* Replace `cocacola` by `pepsi` in url to see crawled data for Pepsi's facebook page.

## Crawling data

* To add one more record to cocacola run in root folder `php bin/console facebook-crawler cocacola`.
* Back to http://localhost:8000/fans/facebook/cocacola (defaults to ?format=linechart), new record should show.
* No record exists yet for 7up facebook page, but by running `php bin/console facebook-crawler 7upglobal` it should create one.
* Go see it throught http://localhost:8000/fans/facebook/7upglobal.