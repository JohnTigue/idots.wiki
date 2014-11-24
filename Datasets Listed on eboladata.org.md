The site http://eboladata.org is the best place found yet in terms of Ebola2014 specific information, mostly in the form of links to information at other sites although there are some dataset on eboladata.org. Not everything is ebola outbreak specific. For example, [Open Street Map - Republic of Sierra Leone](http://eboladata.org/dataset/open-street-map-republic-sierra-leone) is not specifically about Ebola2014 but maps of West Africa certainly are relevant. OpenStreetMaps is open data, making it especially apropos to [[Africa Open Data Group]].

eboladata.org is deploy of DKAN.

## Ebola Data Jam
The Ebola Data Jam event took place on Saturday, 2014-10-18 in NYC. The event's associated Web site is http://eboladata.org.

Sounds like 81 folks were involved. Apparently they searched the Web for Ebola2014 data and added what they found to http://eboladata.org.
 
# Datasets
The datasets are listed at http://eboladata.org/dataset. The first dataset seems to have been added 2014-10-07. Data sets continue to be added.
- On 2014-11-15 the count was up to 17
- On 2014-11-22 the count was up to 27
- On 2014-11-14 the count was up to 30

[This link](http://eboladata.org/dataset?sort_by=changed&sort_order=DESC) lists the datasets by date-modified, useful for checking for new stuff. 

Following are the datasets listed on http://eboladata.org/dataset, [sorted by title](http://eboladata.org/dataset?query=&sort_by=title&sort_order=ASC). The `Useful` column indicates whether the dataset might be useful for developing the [[Outbreak API]] and visualizations that would use Outbreak API. This essentially means JSON, well structured XML (not some random xhtml page), or CSV. This is not a judgement of the dataset's usefulness in other contexts.

| Inbox | Useful | Name |
|--------|---|----|
| X | Yes | Caitlin Rivers' GitHub |
| X | ? | CrisisNet Ebola data |
| X | No |  Democratic Republic of Congo Indicators |
| X | Yes | Ebola Treatment Centres, Isolation Wards, Hospitals and Transit Centres |
| X | ? | Ebola Twitter Data |
| X | Yes | Ebola Virus Disease in West Africa — The First 9 Months of the Epidemic and Forward Projections |
| X | Yes | Ebola in Liberia |
| X | No | Esri Disaster Response Program |
| X | Yes | Flowminder Estimated Mobility Patterns for West Africa |
| X | ? | Guinea official socio economic statistics |
| X | Yes | Health Map RSS |
| ? | Yes | Humanitarian Data Exchange |
| ? | No | Liberia Ministry of Health & Social Welfare |
| ? | No | Liberia official economic data |
| ? | No | Liberia official regional statistics |
| ? | No | Liberia official trade data |
| ? | Yes | NetHope Open Humanitarian Data Repository |
| ? | Yes | Non-Governmental Organizations Responding to Ebola |
| ? | Yes | Open Street Map - Republic of Sierra Leone |
| ? | ? |  | OpenStreetMap - Republic of Guinea

| Inbox | Summary | Name |
|--------|---|----|
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |
| ? | ? |  |


# Analysis
## Short answer 
Moving forward with `Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014`. See [[HDX Repository]] for more details.

`Caitlin Rivers' GitHub` is the place to go for CSV timeseries data.

## Long answer
The EbolaMapper widget will need datasources (i.e. the app and the data are separate things, with the data source being specified via an HTTP URL). We'll need to come up with an API aka data structure to that data but first let's see which of the above 14 are candidates for feeding to EbolaMapper.

The following are quick notes on each of the data sources
##### Caitlin Rivers' GitHub
http://eboladata.org/dataset/caitlin-rivers-github  
- The github links have high quality CSV files. 
- The DataMart stuff mentions APIs but download of files required login, so passed on.
Good stuff. The basis of many folks numbers. See [[Other Coders#caitlin-rivers]] for more info.

##### Democratic Republic of Congo Indicators
http://eboladata.org/dataset/democratic-republic-congo-indicators  
This is a subset of Caitlin Rivers' GitHub.  
Ignore this entry but **do** check out her repo. 

##### CrisisNet Ebola data
http://eboladata.org/dataset/crisisnet-ebola-data  
This does have JSON. Not really clear what's going on or what is available. They do have Twitter feeds of "ebola." See, https://github.com/ushahidi/crisisnet

##### Ebola Treatment Centres, Isolation Wards, Hospitals and Transit Centres
http://eboladata.org/dataset/ebola-treatment-centres-isolation-wards-hospitals-and-transit-centres  
Essentially a link to a google doc: http://goo.gl/pVb4GC

This is Simon Johnson and Luis Capelo work so it is good stuff.
Notice the #HXL being used. Updated daily.
This on [GitHub as GeoJson](https://github.com/BrcMapsTeam/Ebola_2014_West_Africa_medical_centres/blob/master/Ebola_medical_centres_open_closed_pending.geojson)

##### Ebola Twitter Data
http://eboladata.org/dataset/ebola-twitter-data  
Added on 2014-11-23. Seems like it might be a dataset added but access failed.

##### Ebola Virus Disease in West Africa — The First 9 Months of the Epidemic and Forward Projections
http://eboladata.org/dataset/ebola-virus-disease-west-africa-%E2%80%94-first-9-months-epidemic-and-forward-projections  
CSV. Quality data.

##### Ebola in Liberia
http://eboladata.org/dataset/ebola-liberia   
This is links to ebolainliberia.org  
High quality stuff.

##### Esri Disaster Response Program
http://eboladata.org/dataset/esri-disaster-response-program  

Some good visualizations. E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

Not free enough with the license:
"Do not copy or reuse without permission from Direct Relief: http://www.directrelief.org/about/faqs/"

pro: OpenStreetMaps

E.g.
http://www.esri.com/services/disaster-response/drought-famine-disease/ebola-outbreak-cases

##### Flowminder Estimated Mobility Patterns for West Africa
http://eboladata.org/dataset/flowminder-estimated-mobility-patterns-west-africa  

Very interesting. Must have come from http://www.flowminder.org/
Large, e.g. 20Mb, CSV files of predicted motion between regions, based on cell phone data. Might make for an interesting vis.

##### Guinea official socio economic statistics
http://eboladata.org/dataset/guinea-official-socio-economic-statistics  
Failed to get to data via UI...

##### Health Map RSS
http://eboladata.org/dataset/health-map-rss  
A link to http://healthmap.org/rss/ebola-all.rss  
Seemingly a collection of news items about ebola.
Has geo info for each item:
```xml
<georss:point>-25.734970 134.489563</georss:point>
<geo:lat>-25.734970</geo:lat>
<geo:long>134.489563</geo:long>
```
  

##### Humanitarian Data Exchange
http://eboladata.org/dataset/humanitarian-data-exchange
The #1 site on the Web for ebola info. See [[HDX Repository]]

##### Liberia Ministry of Health & Social Welfare
http://eboladata.org/dataset/liberia-ministry-health-social-welfare  
>Situation reports on disease incidence, treatment statistics, contact tracing, requests for resources, general humanitarian conditions

These are PDFs. Some are data rich and contain maps, graphs, and table. But there must be more direct ways to get at the raw data than ripping up PDFs. Other folks are already on the PDF and Web page scraping problems.

##### Liberia official economic data
http://eboladata.org/dataset/liberia-official-economic-data  
>Economic data and some national statistics on vehicles, communication and crime.
A link http://liberia.africadata.org/en/BulkDownload

##### Liberia official economic data 
http://eboladata.org/dataset/liberia-official-regional-statistics  
>Economic data and some national statistics on vehicles, communication and crime.
A link to http://liberia.africadata.org/en/BulkDownload

##### Liberia official trade data
http://eboladata.org/dataset/liberia-official-trade-data  
>Official data on export, import and balance of various commodities and products.
A link to  http://liberia.africadata.org/en/BulkDownload

##### NetHope Open Humanitarian Data Repository
http://eboladata.org/dataset/nethope-open-humanitarian-data-repository

This does seem to be raw data (CSV, REST, JSON, APIs). Broken out for countries in West Africa.
E.g.
http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0  
http://services1.arcgis.com/ZGrptGlLV2IILABw/arcgis/rest/services/EbolaCountriesUpdatedAugust15/FeatureServer/0?f=pjson  
There might be some rendering going on as well, dunno site was very slow on 2014-11-12.

##### Non-Governmental Organizations Responding to Ebola
http://eboladata.org/dataset/non-governmental-organizations-responding-ebola  
>This is a list of all of the NGOs that are responding to the Ebola crisis in West Africa. Produced by Center for International Disaster Information, United States Agency for International Development. Original source: http://www.cidi.org/ebola-ngos

A CSV file list of 58 NGO (name, URL). The file is at eboladata.org, not just a link.

##### Open Street Map - Republic of Sierra Leone
http://eboladata.org/dataset/open-street-map-republic-sierra-leone  
>Basic geographic details of Sierra Leone - includes roads, railways, natural features, etc.

A link to http://download.geofabrik.de/africa/sierra-leone-latest.shp.zip which is a 1Mb ZIP file contain the OpenStreetMap shapefiles for Sierra Leone

##### OpenStreetMap - Republic of Guinea
http://eboladata.org/dataset/openstreetmap-republic-guinea  
>Basic geographic details of the Republic of Guinea - includes roads, railways, natural features, etc.

A link to http://download.geofabrik.de/africa/guinea-latest.shp.zip. Assuming that's the shapefiles for Guinea





##### Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria and Senegal since March 2014  
**_USE THIS ONE_**  
http://eboladata.org/dataset/sub-national-time-series-data-ebola-cases-and-deaths-guinea-liberia-sierra-leone-nigeria-and  
JFT(2014-11-14): Wow, this is the name of the HDX dataset I finally settled on using. Sadly there was no link to be found on eboladata.org. Well, a week later: https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases
