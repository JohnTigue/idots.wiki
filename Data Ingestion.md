Unbelievably (or more appropriately, diappointingly) the world seems to be at a state where ebola data acquisition revolves around screen scraping of Web pages from the CDC, WHO, etc.

# HDX
For example, the dataset on HDX seems to be built via multiple scrapers. Here's one:
https://github.com/luiscape/hdxscraper-cdc-ebola-historic/blob/master/code/scraper.R

Luis Capelo seems like he was working on ebola starting in 2014-08, and many of his repositories should be checked out further:  
https://github.com/luiscape?tab=repositories

Was he using: https://scraperwiki.com/help/whats-new/  
As seen in: https://github.com/luiscape/hdxscraper-brc-health-facilities/blob/master/http/index.html


# Future
So, hopefully we can just use their work for a while. But in the end there should be some core, highly typed data repository where data has passed through acquisition and cleaning, certified by some data lint checker (which can be used solo for devs testing data they generate).

This will need to be addressed... [Issue #11](https://github.com/JohnTigue/EbolaMapper/issues/11)
