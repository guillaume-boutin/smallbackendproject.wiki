# Questions

I genuinely have very little idea to answer the asked questions. Crawling 100,000 facebook pages every 10 minutes would mean that every crawling would need to take less than 6ms, while one of my crawling takes up to 3 or 4 seconds.

Since we are crawling the very same html every time, maybe store the fetched html into a cache, and compare cache with the newer version of the fetched html. This would avoid all the DOM manipulation made with crawling, but html files beign quite big themselves, I hardly see how this would speed things up.

PHP not beign well suited for async tasks, maybe consider Nodejs, or Golang, but again, rebuilding a whole application from scratch just for switching to a language that may be faster may not be a good option either.