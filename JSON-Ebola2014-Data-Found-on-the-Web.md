This page discussed 3 know JSON feeds of Ebola2014 data found on the Web.

### Table of contents
- [HDX](#hdx)
- [Simon Johnson](#simon-johnson)
- [Liberia's site](#Liberias-site)

### HDX
On 2014-11-12 CJ Hendrix blogged about API experiments going on at HDX:  
[An API for Ebola Data](http://docs.hdx.rwlabs.org/an-api-for-ebola-data/)

This is a high level API which does not cover the information modeled in this Outbreak API. 
>HDX maintains a dataset of top line figures for the Ebola crisis.  It contains information for six indicators:  
    Cumulative Cases of Ebola  
    Cumulative Deaths from Ebola  
    Open Ebola Treatment Centers  
    People Receiving Food Aid  
    Appeal Coverage  
    Currently Affected Countries  

http://data.hdx.rwlabs.org/api/action/datastore_search?resource_id=a02903a9-022b-4047-bbb5-45127b591c85&q=appeal coverage


Here is [an example dataset which use this API](https://data.hdx.rwlabs.org/dataset/topline-ebola-outbreak-figures/resource/a02903a9-022b-4047-bbb5-45127b591c85). Look for the "DATA API" button.

Query (via SQL)	http://data.hdx.rwlabs.org/api/action/datastore_search_sql
Query example (via SQL statement)
http://data.hdx.rwlabs.org/api/action/datastore_search_sql?sql=SELECT * from "a02903a9-022b-4047-bbb5-45127b591c85" WHERE title LIKE 'jones'

**Yowza!** That looks dangerous. A malicious hacker would want to know about that!


A simple ajax (JSONP) request to the data API using jQuery.
  var data = {
    resource_id: 'a02903a9-022b-4047-bbb5-45127b591c85', // the resource id
    limit: 5, // get 5 results
    q: 'jones' // query for 'jones'
  };
  $.ajax({
    url: 'http://data.hdx.rwlabs.org/api/action/datastore_search',
    data: data,
    dataType: 'jsonp',
    success: function(data) {
      alert('Total results found: ' + data.result.total)
    }
  });


#### Data for the HDX ebola dashboard
The raw JSON data that HDX's ebola page reads is at:
https://data.hdx.rwlabs.org/api/3/action/datastore_search_sql


The SQL seems to be:
>SELECT \"Indicator\", \"Date\", \"Country\", value FROM \"f48a3cf9-110e-4892-bedf-d4c1d725a7d1\" WHERE \"Indicator\"='Cumulative number of confirmed, probable and suspected Ebola deaths' OR \"Indicator\"='Cumulative number of confirmed, probable and suspected Ebola cases' ORDER BY \"Date\"

i.e. for case and deaths, get Indicator(text), Date(timestamp), Country(text)

This requires a HTTP POST. Here's the curl command for that:
```
curl 'https://data.hdx.rwlabs.org/api/3/action/datastore_search_sql' --data $'%7B%22sql%22%3A%22SELECT%20%5C%22Indicator%5C%22%2C%20%5C%22Date%5C%22%2C%20%5C%22Country%5C%22%2C%20value%20FROM%20%5C%22f48a3cf9-110e-4892-bedf-d4c1d725a7d1%5C%22%20WHERE%20%5C%22Indicator%5C%22%3D\'Cumulative%20number%20of%20confirmed%2C%20probable%20and%20suspected%20Ebola%20deaths\'%20OR%20%5C%22Indicator%5C%22%3D\'Cumulative%20number%20of%20confirmed%2C%20probable%20and%20suspected%20Ebola%20cases\'%20ORDER%20BY%20%5C%22Date%5C%22%22%7D' 
```

### Simon Johnson
This has to be paid high attention. This is exactly what I want to standardize.

For [The Ebola Timeline Map](http://simonbjohnson.github.io/Ebola-Timeline-Map/) he used JSON. 

[totalCasesAndDeaths.js](http://simonbjohnson.github.io/Ebola-Timeline-Map/data/totalCasesAndDeaths.js):  
```javascript
var totalCasesAndDeaths = [{"Date":"31/03/2014","newCases":46,"newDeaths":25},
        {"Date":"07/04/2014","newCases":49,"newDeaths":32},
        {"Date":"14/04/2014","newCases":29,"newDeaths":18},
        {"Date":"21/04/2014","newCases":23,"newDeaths":16},
        {"Date":"28/04/2014","newCases":14,"newDeaths":14},
        {"Date":"05/05/2014","newCases":14,"newDeaths":12},
        {"Date":"12/05/2014","newCases":17,"newDeaths":20},
        ...
```

[region_cases.js](http://simonbjohnson.github.io/Ebola-Timeline-Map/data/region_cases.js):
```javascript
var regionCases = [	
  {"Date":"31/03/2014","Cases":[
    {"Region":"GIN001001","Cases":"0"},
    {"Region":"GIN001002","Cases":"0"},	
    {"Region":"GIN002001","Cases":"11"},
    ...
    {"Region":"MLI001","Cases":"0"},	
    {"Region":"MLI009","Cases":"0"} 
  ]},
  {"Date":"07/04/2014","Cases":[	
    {"Region":"GIN001001","Cases":"0"},	
    {"Region":"GIN001002","Cases":"0"},	
    ...
```
### Liberia's site
1. [ebolainliberia.org](http://ebolainliberia.org/dashboard.html)  
Datafeed URL: http://ebolainliberia.org/data/export_main_weekly.json  
**This is very good work** This is an excellent example for how this should be done. 

One of the maps on that site seems to use this dataset:
https://unc-crisis-team.cartodb.com/viz/374d1302-3140-11e4-9ca7-0edbca4b5057/public_map
