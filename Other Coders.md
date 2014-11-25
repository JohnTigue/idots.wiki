There are other software developers working in this space. This page lists, alphabetically, notable individuals and their ebola related work.

## Table of Contents
- [Luis Capelo](#luis-capelo)
- [Simon Johnson](#simon-johnson)
- [Caitlin Rivers](#caitlin-river)

## Luis Capelo
Github: [luiscape](https://github.com/luiscape)  
Homepage: http://www.luiscapelo.info/  
Organization: [UN Office for the Coordination of Humanitarian Affairs (OCHA)](http://www.unocha.org/)  
Twitter: https://twitter.com/luiscape  

Seems like he has been working on ebola mapping starting in 2014-08, and many of [his repositories](https://github.com/luiscape?tab=repositories) should be checked out as he seems to have been cranking out various screen scrapers to gather ebola data from around the Web.

### The ebola narrative
For example, [in 2014-08 he started working](https://github.com/luiscape/Ebola-Narrative/network) on [an ebola narrative](http://simonbjohnson.github.io/Ebola-Narrative/). It's D3.js-based and can run (tested by JFT) via file:// URLs so it should be easily offlined, which is one of the things I am interested in.

### A HDX data gather and store
https://github.com/luiscape/hdx-datastorer-ebola-cases  
>Collection of scripts to manage datasets on CKAN's DataStore.  

https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/data/data.csv  
A well data typed CSV file that seems to get updated now and again. New info is appended to the end. It has the top line numbers broken out by country. For each country, info like cases (suspected, confirmed, probable), same for deaths, both of those as Case fatality rate (CFR).

[Some code in here](https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/code/fetch-file.py) fetches data from an URL: 
```
https://data.hdx.rwlabs.org/api/action/resource_show?id=a02903a9-022b-4047-bbb5-45127b591c85
```
Which points to 
```
https://docs.google.com/spreadsheets/d/1LcGzK41O5xANVxTvympUwBBz_eioQJ7VJqzRh6r5XJc/export?format=csv
```
Which is a direct download of a CSV file of which contains the exact information which comes out of [[the HDX top line numbers experimental API|JSON-Ebola2014-Data-Found-on-the-Web#hdx-api-experiment]]. So, I guess the former feeds the latter.

## Simon Johnson
Github: [SimonbJohnson](https://github.com/SimonbJohnson)  
Home page: https://simonbjohnson.github.io/  
Twitter: https://twitter.com/Simon_B_Johnson  
Organization: British Red Cross

He has worked on [multiple visualizations and dashboards of the 2014 Ebola Outbreak](https://simonbjohnson.github.io/). He seems to have worked with Luis Capelo on [The Ebola Narrative](http://simonbjohnson.github.io/Ebola-Narrative/) and is currently maintaining it.

Judging by [his twitter feed](https://twitter.com/Simon_B_Johnson) he's be paying attention to the data problem since mid 2014-08. He [tweeted his first ebola visualization](https://twitter.com/Simon_B_Johnson/status/506422860018380800) on 2014-09-01.

### Ebola Dashboard
He cranked out high level dashboard which he maintains with fresh data: 
- the viz: http://simonbjohnson.github.io/Ebola_Dashboard/
- its github: https://github.com/SimonbJohnson/Ebola_Dashboard/tree/gh-pages


## Caitlin Rivers
Github: [cmrivers](https://github.com/cmrivers/)  
Home page: http://www.caitlinrivers.com/  
Twitter: [@cmyeaton](https://twitter.com/cmyeaton)  
Organization: Virginia Tech
  
Caitlin Rivers has manually collected outbreak time series data and maintained it in [a Github repository](https://github.com/cmrivers/ebola/), which currently updates API-grade CSV files roughly daily with [27 people contributing](https://github.com/cmrivers/ebola/graphs/contributors) to the repository. 