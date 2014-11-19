[The Humanitarian Data Exchange](https://data.hdx.rwlabs.org/) (HDX) is **the** place to pay attention to for ebola outbreak data. See [the HDX ebola dashboard](https://data.hdx.rwlabs.org/ebola) for proof.

There are many datasets on HDX, not all of which are related to the ebola outbreak, but the one that needs to be paid attention to is:  
https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases
> Sub-national time series data on Ebola cases and deaths in Guinea, Liberia, Sierra Leone, Nigeria, Senegal and Mali since March 2014
> Ebola outbreak time series data at national and sub national levels since March 2014. Data compiled manually from a number of published reports. Updated by OCHA ROWCA every working day.

This is the first highly usable data I found. The data is available as an Excell spreadsheet, Data Ebola (Public).xlsx. So, I still need to figure out how to get that information easily and automatically available via HTTP but I am hoping this has something to do with solving that problem:
https://github.com/luiscape/hdx-datastorer-ebola-cases


https://data.hdx.rwlabs.org  
   https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases  
<br/>
This is the first quality data JFT found. "Quality" means good enough to feed to a visualizer. This is a Excell file (XSLX). On 2014-11-14, JFT downloaded this and used it for development purposes.
<br/>  
As of 2014-11-12 they have started [experimenting with APIs](http://docs.hdx.rwlabs.org/an-api-for-ebola-data/) but they are just topline summaries, not the nitty-gritty that is is Outbreak APIs. 
<br/>
> Methodology: Compilation of figures released by various sources including the WHO, national health ministries and other sources.
> Caveats / Comments: Dataset compiled manually. Links to the original sources are in each record of the dataset.  

Seems that HDX may be a highly customized instance of CKAN:
https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/code/update-resource.py

See Issues #6 through #9 for more details.

