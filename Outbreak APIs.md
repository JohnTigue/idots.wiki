There may well be a need for a new API for epidemic outbreak tracking. At the very least, this project's tools need a simple API to move forward.

If there are any relevant APIs which already exist and here the wheel is being reinvented, no big problem: the model is so simple that migrating to any pre-existing API will be trivial.

# Previous work
CODs/FODs  Common Operational Datasets/ Fundamental Operational Datasets

http://www.humanitarianresponse.info/applications/data

## OSM HOT
http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags
This does not seem to have outbreak data.

## #HXL
http://hxlstandard.org/
Certainly for the CSV, what about the JSON, and even the abstract model?

http://hxlstandard.org/standard/dictionary/  
- #crisis	Crisis description
- #data_lnk	Data origin link
- #lat_deg	Latitude
- #lon_deg	Longitude

But no outbreak timeline data  
http://www.humanitarianinnovation.org/blog/UNOCHA/HXL-Reaches-Alpha

http://simonbjohnson.github.io/HXL-Lat-Long-Mapper/

## UN OCHA ReliefWeb APIs
These are JSON via HTTP URLs.
- http://reliefweb.int/help/api
- http://reliefweb.int/help/api/advanced
- [the API field](http://reliefweb.int/help/api/field-definitions) do not have fields for epidemic tracking details like "cases supsected in period XYZ."

Basically it looks the ReliefWeb APIs are not really an overlap. Maybe the country codes...

## Simon Johnson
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


# Abstract data model
This is the abstract model for the data. This abstract model can be represented in files in different formats. See the next section if you just want to see examples in a specific format and go from there.
 
## Meta
- Disease name
- Data license
  - could have code settings which say "only read data if it asserts" [PDDL](http://opendatacommons.org/licenses/pddl/) or such.

Andrej Verity @andrejverity  ·  Nov 7
>licencing of CODs much trickier than most imagine - it is often mashed together from multiple sources with own licences #iccmnyc

- icons? Not really a data thing. So, probably just CSS and that ilk.

## Epi info
- Source
- Time period ISO8601
### Case info
These two should probably be separate columns/fields
- what
  - death
  - case
- qualifier
  - probable
  - suspected
  - confirmed

- deaths, confirmed
- deaths, suspected
- case, confirmed
- case, suspected

- [ ] do we want to get into totals? or is that simply info over a longer period?

## Location info
- Standard area names/codes for country and region
- Lat, Long, Alt info

# Formats (serializations)
This is the data format for outbreak info that **EbolaMapper** can read.

## CSV
Why? The most important reason is to make it easy for users to deploy. 

Some of the humanitarian folks have already done the work of compiling outbreak data into CSV files. 
CSV is very easy to produce with many end-user tools. So, this is the easiest way for many folks to feed data to **EbolaMapper**. 

The info needed to make outbreak viz is rather simple and CSV suffices. D3.js have CSV consuming capability built-in. 

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files.

- [ ] Relevant issue which should be tested via a naive tester trying to deploy **EbolaMapper** [Issue #6](https://github.com/JohnTigue/EbolaMapper/issues/6)

### How to structure the CSV file
**TBD [Issue #7](https://github.com/JohnTigue/EbolaMapper/issues/7)**

## JSON
Why?
Not sure yet but this just seems natural. 
**TBD [Issue #8](https://github.com/JohnTigue/EbolaMapper/issues/8)**

## XML
Why? One would expect this format to come out of the WHO data stores but none was found.
D3.js can read XML:
- http://bl.ocks.org/mbostock/1080941
- https://gist.github.com/lgrammel/2772585

# Configuring EbolaMapper's data feeds
**TBD [issue #3](https://github.com/JohnTigue/EbolaMapper/issues/3)**
**This should be split out to a separate page as this is more config/deploy related i.e. still a client thing. This page should only be about data stuff. Maybe with notes about configuring HTTP servers such as Content-Type issues.

- how to add a data URL to the dropdown in the UI
- how to specify as an URL param
- how to use your own data
  - how to format a data feed with the APIs