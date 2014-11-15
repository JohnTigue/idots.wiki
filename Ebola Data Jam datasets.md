The Ebola Data Jam event took place on Saturday, October 18, 2014 in NYC. The event's associated Web site is http://eboladata.org/.

Sounds like 81 folks were involved. Seems one of their artifacts was a curates list of some data sources. They collected 14 datasets [UPDATE(2014-11-15): seems there are 17 now)]. They are listed at http://eboladata.org/dataset 

 
# Datasets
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
**Short answer: moving forward with #11** "Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014" See [[HDX's Data]] for more details.

The EbolaMapper widget will need datasources (i.e. the app and the data are separate things, with the data source being specified via an HTTP URL). We'll need to come up with an API aka data structure to that data but first let's see which of the above 14 are candidates for feeding to EbolaMapper.

The following are quick notes on each of the data sources

##### ReliefWeb
**TBD**  

##### Ebola Treatment Centres, Isolation Wards, Hospitals and Transit Centres
**TBD**  

##### Caitlin Rivers' GitHub
**This looks promising**

##### Liberia Ministry of Health & Social Welfare
**Ignore for now**  
http://eboladata.org/dataset/liberia-ministry-health-social-welfare

These are PDFs. Some are data rich and contain maps, graphs, and table. But there must be more direct ways to get at the raw data than ripping up PDFs.

##### NetHope Open Humanitarian Data Repository
**Possibly useful**.  
http://eboladata.org/dataset/nethope-open-humanitarian-data-repository

There might be some rendering going on as well, dunno site was very slow on 2014-11-12.

This does seem to be raw data (CSV, REST, JSON, APIs). Broken out for countries in West Africa.
E.g.
http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0

http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0?f=pjson

##### Esri Disaster Response Program
**Ignore**  
http://eboladata.org/dataset/esri-disaster-response-program

Some good visualizations. E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

Not free enough with the license:
"Do not copy or reuse without permission from Direct Relief: http://www.directrelief.org/about/faqs/"

OpenStreetMaps

E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

##### Ebola in Liberia
**TBD**  
##### Sierra Leone official regional statistics
**TBD**  
##### Liberia official regional statistics
**TBD**  
##### Liberia official economic data
**TBD**  
##### Liberia official trade data
**TBD**  
##### Worldwide Flights
**TBD**  
##### Non-Governmental Organizations Responding to Ebola
**TBD**  
##### Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014  
**USE THIS ONE**  
http://eboladata.org/dataset/sub-national-time-series-data-ebola-cases-and-deaths-guinea-liberia-sierra-leone-nigeria-and  
JFT(2014-11-14): Wow, this is the name of the HDX dataset I finally settled on using. Sadly there was no link to be found on eboladata.org. Well, a week later: https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases

##### Democratic Republic of Congo Indicators
**TBD**  
##### CrisisNet Ebola data
**TBD**  
##### World Health Organisation - Ebola data
**TBD**  

