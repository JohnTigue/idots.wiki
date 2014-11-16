[The Humanitarian Data Exchange](https://data.hdx.rwlabs.org/) sounds like [a great idea](https://data.hdx.rwlabs.org/about) and it looks like they are doing a good job realizing it.

They have [an ebola specific page](https://data.hdx.rwlabs.org/ebola).

The real reason I am excited is that this is where i first found usable data:  
https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases

> Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria, Senegal and Mali since March 2014

> Ebola outbreak time series data at national and sub national levels since March 2014. Data compiled manually from a number of published reports. Updated by OCHA ROWCA every working day.

The data is available as an Excell spreadsheet, Data Ebola (Public).xlsx. So, I still need to figure out how to get that information easily and automatically available via HTTP but I am hoping this has something to do with solving that problem:
https://github.com/luiscape/hdx-datastorer-ebola-cases

See Issues #6 through #9 for more details.

Seems that HDX may simply be a well fronted instance of CKAN:
https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/code/update-resource.py