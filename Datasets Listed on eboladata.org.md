The site http://eboladata.org is the best place found yet in terms of Ebola2014 information. Not everything is ebola outbreak specific. For example, [Open Street Map - Republic of Sierra Leone](http://eboladata.org/dataset/open-street-map-republic-sierra-leone) is not specifically about Ebola2014 but maps of West Africa certainly are relevant. OpenStreetMaps is open data, making it especially apropos to [[Africa Open Data Meetup]].

## Ebola Data Jam
The Ebola Data Jam event took place on Saturday, 2014-10-18 in NYC. The event's associated Web site is http://eboladata.org.

Sounds like 81 folks were involved. Apparently they searched the Web for Ebola2014 data and added what they found to http://eboladata.org.
 
# Datasets
The datasets are listed at http://eboladata.org/dataset. The first dataset seems to have been added 2014-10-07. Data sets continue to be added.
- On 2014-11-15 the count was up to 17
- On 2014-11-22 the count was up to 27

[This link](http://eboladata.org/dataset?sort_by=changed&sort_order=DESC) lists the datasets by date-modified, useful for checking for new stuff.

Here are the names given to the datasets listed on http://eboladata.org/dataset 

1. ReliefWeb
2. Ebola Treatment Centres, Isolation Wards, Hospitals and Transit Centres
3. Caitlin Rivers' GitHub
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
## Short answer 
Moving forward with "Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014" See [[Dataset on HDX]] for more details.

"Caitlin Rivers' GitHub" also looks promising, after a cursory peek.

## Long answer
The EbolaMapper widget will need datasources (i.e. the app and the data are separate things, with the data source being specified via an HTTP URL). We'll need to come up with an API aka data structure to that data but first let's see which of the above 14 are candidates for feeding to EbolaMapper.

The following are quick notes on each of the data sources

##### ReliefWeb
_TBD_  

##### Ebola Treatment Centres, Isolation Wards, Hospitals and Transit Centres
_TBD_  

##### Caitlin Rivers' GitHub
**_This looks promising_**  
http://eboladata.org/dataset/caitlin-rivers-github  
The github links have CSV files. The DataMart stuff mentions APIs but download of files required login, so passed on.

##### Liberia Ministry of Health & Social Welfare
_Ignore for now_  
http://eboladata.org/dataset/liberia-ministry-health-social-welfare

These are PDFs. Some are data rich and contain maps, graphs, and table. But there must be more direct ways to get at the raw data than ripping up PDFs.

##### NetHope Open Humanitarian Data Repository
_Possibly useful_  
http://eboladata.org/dataset/nethope-open-humanitarian-data-repository

There might be some rendering going on as well, dunno site was very slow on 2014-11-12.

This does seem to be raw data (CSV, REST, JSON, APIs). Broken out for countries in West Africa.
E.g.
http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0

http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0?f=pjson

##### Esri Disaster Response Program
_Ignore_  
http://eboladata.org/dataset/esri-disaster-response-program

Some good visualizations. E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

Not free enough with the license:
"Do not copy or reuse without permission from Direct Relief: http://www.directrelief.org/about/faqs/"

OpenStreetMaps

E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

##### Ebola in Liberia
_TBD_  
##### Sierra Leone official regional statistics
_TBD_  
##### Liberia official regional statistics
_TBD_  
##### Liberia official economic data
_TBD_  
##### Liberia official trade data
_TBD_  
##### Worldwide Flights
_TBD_  
##### Non-Governmental Organizations Responding to Ebola
_TBD_  
##### Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014  
**_USE THIS ONE_**  
http://eboladata.org/dataset/sub-national-time-series-data-ebola-cases-and-deaths-guinea-liberia-sierra-leone-nigeria-and  
JFT(2014-11-14): Wow, this is the name of the HDX dataset I finally settled on using. Sadly there was no link to be found on eboladata.org. Well, a week later: https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases

##### Democratic Republic of Congo Indicators
_TBD_  
##### CrisisNet Ebola data
_TBD_  
##### World Health Organisation - Ebola data
_TBD_  