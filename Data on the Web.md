This page is a catalog of ebola outbreak data on the Web. It is broken down into four types.

1. [Datasets](#datasets): random PDFs, HTML Web pages, CSV file, and other not-so-structured resources
2. Data catalogs(#catalogs): human readable documents which are collections of known URLs at which ebola outbreak numbers are available
3. Data repositories(#repositories): Web sites where multiple ebola datasets can be found.
4. Data via APIs(#api-feeds): this is what has to happen. 

This project is essentially the only known source for #4 at this time, although if one hacks into some of the visualizations on the Web one can find [a few tidbits here and there](https://github.com/JohnTigue/EbolaMapper/wiki/Outbreak-APIs#previous-work).

## Motivation
The goal of this **EbolaMapper** project is to have open source code (Apache 2.0 licensed) which can interactively visualize ebola outbreak data (and, during future crises, other epidemic outbreaks) in Web browsers. By definition, folks are free to do whatever they like with Apache 2.0 licensed code. For example, say, a national health ministry wishes to visualize their private info: they can deploy **EbolaMapper** privately and knock themselves out, it's no one else's business. 

On the other hand, [Ebolalobe](http://ebolalobe.com) will host [open data](http://en.wikipedia.org/wiki/Open_data) (a.k.a. essentially public domain) feeds of ebola outbreak data via [[Web service APIs|EpiData APIs]]. That data will be available for anyone to do with as they wish. 

Ebolalobe will also have demos of **EbolaMapper**. Those demos will read from the data sources on ebolalobe.com (and hopefully other sites as well, we'll see). It is hoped that [Ebolalobe](http://ebolalobe.com) will become a community site for folks interesting in making and using outbreak visualizations, with a showcase of visualizations using **EbolaMapper** code or other front-ends that simply use the data via [[the APIs|EpiData APIs]].

So, with the above in mind,we need to find open datasets and format them via Web service APIs such that **EbolaMapper** can read them. 

## Data feeds at repositories
The goal of this project is that this information be available via APIs.


## Datasets
This page is the main jumping off hub to discovered datasets and lists of datasets. This is also where to find links to this project's analysis of said datasets, on other pages of this wiki

### Global outbreak datasets
(**TBD** The above info should be put into a table, but probably after the Ebola Data Jam and data.gov lists are merged and licensing is worked out.)

1. The Humanitarian Data Exchange  
https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases  
License: public domain
This is the first quality data JFT found. "Quality" means good enough to feed to a visualizer. This is a Excell file (XSLX). On 2014-11-14, JFT downloaded this and used it for development purposes.

> Methodology: Compilation of figures released by various sources including the WHO, national health ministries and other sources.
> Caveats / Comments: Dataset compiled manually. Links to the original sources are in each record of the dataset.

2. UN  
On 2014-10-16 [Hans Rosling tweeted](https://twitter.com/HansRosling/status/522906648638418944):
> "The Un data on the Ebola epidemic is now freely available on the Internet"  
The link goes to the [DataMarket blog](https://blog.datamarket.com/2014/10/15/ebola-data-on-datamarket/)

3. Gapminder's list  
[List of datasources on the Web](https://docs.google.com/document/d/1heaGh57rLNxvuvgBrnrlu1HKUy6oVqJQBKoSkOgSCFg/edit) (a Google Doc)  
They also maintain [a calendar of report release dates](https://www.google.com/calendar/embed?src=gapminder.org_9juis638146ec8q16297gugedg@group.calendar.google.com&ctz=Europe/Stockholm)

4. Ebola Data Jam  
http://eboladata.org/dataset  
Analysis can be found on this wiki's page, [[Datasets from Data Jam]]  
License: 14 sources there, not sure about all their licenses.

5. data.gov  
https://catalog.data.gov/dataset?q=ebola  
License: many hits there, need to sort through the licensing.
No analysis of this search result yet but a quick glance leads one to think there is significant overlap with what the eboladata.org effort has curated.

6. Another GoogleDoc spreadsheet  
[A spreadsheet of ebola outbreak data](https://docs.google.com/spreadsheets/d/1t-CA4FCupjXDC6rM5_aKCd_LnpO0MwPd1PCrNxwiYoM)  
This one was found via http://www.reddit.com/r/ebola

### By Country
#### Liberia
1. [ebolainliberia.org](http://ebolainliberia.org/dashboard.html)  
Datafeed URL: http://ebolainliberia.org/data/export_main_weekly.json  
**This is very good work** This is an excellent template for how this should be done. 

Note that the data source is [JSON](http://en.wikipedia.org/wiki/JSON), that is real JavaScript data which is a better API format than [CSV](http://en.wikipedia.org/wiki/Comma-separated_values), which in this context is usually the result of someone manually exporting data from a spreadsheet. Nonetheless, easy-to-use tools will need to [be able to read CSV files as data feeds (Issue #7)](https://github.com/JohnTigue/EbolaMapper/issues/7).

One of the maps on that site seems to use this dataset:
https://unc-crisis-team.cartodb.com/viz/374d1302-3140-11e4-9ca7-0edbca4b5057/public_map