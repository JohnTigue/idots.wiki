The Ebola Data Jam event took place on Saturday, October 18, 2014 in NYC. The event's associated Web site is http://eboladata.org/.

Sounds like 81 folks were involved. Seems one of their artifacts was a curates list of some data sources. They collected 14 datasets. They are listed at http://eboladata.org/dataset 

The goal of this EbolaMaper project is to have open source code (Apache 2.0 licensed) which can visualize ebola outbreak data. Folks are free to do whatever they like with Apache 2.0 licensed code. For example, say, a national health ministry wishes to visualize their private info: they can knock themselves out, it's no one else's business. 

On the other hand, [Ebolalobe](http://ebolalobe.com) will host [open data](http://en.wikipedia.org/wiki/Open_data) (a.k.a. essentially public domain) feeds of ebola outbreak data. That data will be available for anyone to do with as they wish. 

Ebolalobe will also have demos of EbolaMapper. Those demos will read from the data sources on ebolalobe.com (and hopefully other sites as well, we'll see). So, we need to find open datasets and format them such that EbolaMapper can read them. 
 
# Datasets
Here are the names give to the 14 datasets mentioned on http://eboladata.org/dataset 

1. Liberia Ministry of Health & Social Welfare
2. NetHope Open Humanitarian Data Repository
3. Esri Disaster Response Program
4. Ebola in Liberia
5. Sierra Leone official regional statistics
6. Liberia official regional statistics
7. Liberia official economic data
8. Liberia official trade data
9. Worldwide Flights
10. Non-Governmental Organizations Responding to Ebola
11. Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014
12. Democratic Republic of Congo Indicators
13. CrisisNet Ebola data
14. World Health Organisation - Ebola data

# Analysis
The EbolaMapper widget will need datasources (i.e. the app and the data are separate things, with the data source being specified via an HTTP URL). We'll need to come up with an API aka data structure to that data but first let's see which of the above 14 are candidates for feeding to EbolaMapper.

The following are quick notes on each of the 14 data sources

##### 1. Liberia Ministry of Health & Social Welfare
http://eboladata.org/dataset/liberia-ministry-health-social-welfare

Ignore for now.

These are PDFs. Some are data rich and contain maps, graphs, and table. But there must be more direct ways to get at the raw data than ripping up PDFs.

##### 2. NetHope Open Humanitarian Data Repository
http://eboladata.org/dataset/nethope-open-humanitarian-data-repository

**Possibly useful**. There might be some rendering going on as well, dunno site was very slow on 2014-11-12.

This does seem to be raw data (CSV, REST, JSON, APIs). Broken out for countries in West Africa.
E.g.
http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0

http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0?f=pjson

##### 3. Esri Disaster Response Program
http://eboladata.org/dataset/esri-disaster-response-program

Some good visualizations. E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

Not free enough with the license:
"Do not copy or reuse without permission from Direct Relief: http://www.directrelief.org/about/faqs/"

OpenStreetMaps

E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases


##### 4. Ebola in Liberia
##### 5. Sierra Leone official regional statistics
##### 6. Liberia official regional statistics
##### 7. Liberia official economic data
##### 8. Liberia official trade data
##### 9. Worldwide Flights
##### 10. Non-Governmental Organizations Responding to Ebola
##### 11. Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014
##### 12. Democratic Republic of Congo Indicators
##### 13. CrisisNet Ebola data
##### 14. World Health Organisation - Ebola data

