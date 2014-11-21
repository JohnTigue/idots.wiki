Anything? [ICCM 2014 - Open Data Collaboration - SOS](https://docs.google.com/document/d/14y74wvgALLeU7mI4zKhoUV_2lvtJMQ9i2wzW5LnphXE/edit#heading=h.5loyp2snqk9p)

## Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Abstract data model](#abstract-data-model)
  - [Metadata](#metadata)
  - [Outbreak](#outbreak)
    - [Cases](#cases)
    - [Locations](#locations)
- [Formats](#formats)
- [Previous work](#previous-work)
  - [HDX](#hdx)
  - [Simon Johnson](#simon-johnson)
  - [Liberia's site](#Liberias-site)
  - [OSM HOT](#osm-hot)
  - [#HXL](#hxl)
  - [UN OCHA ReliefWeb APIs](#un-ocha-reliefweb-apis)
  
## Introduction
Outbreak API is as simple as what the name implies: an API for the timeline of an outbreak. The core data model is:
- a sequence of periods of time
- Each period has a list of locations (each an area ID or Lat+Long coords) 
- Each location has values for qualified (probable, suspected, or confirmed) deaths and cases

There are other aspects of crisis response. Some have APIs and some do not. This is very specific, intentionally. If this succeeds then maybe other aspects of crisis response can be addressed. Small wins first. And this one would have a big payoff.

## Is there actually a need for this?
There may well be a need for a new API for epidemic outbreak tracking. At the very least, this project's tools need a simple API to move forward.

If there are any relevant APIs which already exist and here the wheel is being reinvented, no big problem: the model is so simple that migrating to any pre-existing API will be trivial. [A survey of similar but seemingly not quite relevant APIs](#previous-work) is at the end of this page.

## Requirements
- Be cache friendly, ensured by being static files.
- Work offline via HTML5 Offline and file:// URLs loading from, say, USB sticks.
  - APIs can be expressed as static files.
  - For simple cases, full data must be in a single file.
  - For more complex cases (multiple files/ HTTP Resources) a HATEOAS XML formatted interlink API with associated XSL stylesheet enabling navigating the data via a Web browsers. (For V1, there is an explicit design goal that the entire info on an outbreak be fetchable via a single HTTP GET on one resource, so HATEOAS is not an issue, and perhaps we will not even go there see [Understand Hypermedia application state and why you probably shouldn’t use it](http://mark-kirby.co.uk/2013/creating-a-true-rest-api/).

An effect of there requirements is that the only HTTP Action is GET. POST is not used i.e. there is nothing that uses Content-Type: application/x-www-form-urlencoded.

## Abstract data model
This is the abstract model for the data. This abstract model can be represented in files in different formats. See the next section if you just want to see examples in a specific format and go from there.

**TBD** [Issue #8: Define abstract data model, map it to JSON, CSV, etc.](https://github.com/JohnTigue/EbolaMapper/issues/8)
 
### Metadata
This should also be summary info. The info in this section may be all the client wants. No need to bring down the relatively larger full timeline. HDX calls this topline numbers.

In some cases this information will be shown to end users, in titles and graph keys.
- Title
- Disease name
- Label: e.g. "West Africa Ebola Outbreak 2014"
- StartDate:
- EndDate:
- GeoArea: World, Africa, Country, or sub area. These are the ADM IDs in topoJSON.
- ID (could be an URL) of data source
- Source
- Data license
  - could have code settings which say "only read data if it asserts" [PDDL](http://opendatacommons.org/licenses/pddl/) or such.

Andrej Verity @andrejverity · Nov 7
>licencing of CODs much trickier than most imagine - it is often mashed together from multiple sources with own licences #iccmnyc

### OutbreakSomethingOrOthers
Well, this might be OutbreakTimeSeries. Perhaps the epi folks have a name for such a thing already. Since the whole API is called Outbreak, a sub "class" called Outbreak is potentially confusing. And this API will grow over time to cover more aspects of an outbreak. so, not just "Outbreak" on this part of the model.
- a sequence of periods of time
  - periods do not overlap
- Each period has a list of locations 
  - (each an area ID or Lat+Long coords)
- Each location has values for qualified (probable, suspected, or confirmed) deaths and cases


#### Cases
These two should probably be separate columns/fields
- what
  - death
  - case
- qualifier
  - probable
  - suspected
  - confirmed

So there are six case:
- cases, probable
- cases, suspected
- cases, confirmed
- deaths, probable
- deaths, suspected
- deaths, confirmed

No totals initially as that is unnecessarily complicated. Totals are simply derived numbers. Perhaps this can be added later if there is a need. Perhaps it is simply the same info but over a longer period. KISS for now i.e. basis info only. That's more of a HATEOS context.


### Location
- Standard area names/codes for country and region
- Lat, Long, Alt info


## The Outbreak JavaScript object model
These are the "classes" that map one to one with abstract model defined above.

### Backwards compatibility
This code can currently read from the non-standard JSON files on the Web that are being used to represent the Ebola2014 outbreak. This was only done to prove the reusability of the model to hopefully encourage the adoption of the Outbreak APIs by the three known cases:
- Johnson
- HDX
- ebolainliberia.org


### Examples
var anOutbreak = new Outbreak();
...

## Formats 
Format is the word used but a more technical term would be serializations or, in the case of REST, representations.

This is the data format for outbreak info that **EbolaMapper** can read. These are serializations of the in-memory JavaScript objects defined above.

- Times, dates, and periods are formatted according to the W3C's ISO8601 profile, [NOTE-datetime](http://www.w3.org/TR/NOTE-datetime). Here's an [overview](http://www.cl.cam.ac.uk/~mgk25/iso-time.html).

### JSON
JSON is JavaScript Object Notation. JSON is the default, de facto format for Web services.

Note that there is a design requirement in V1 of this API that all information be fetchable via a single HTTP Request/Response i.e. the number of HTTP Resources required to acquire the full info set is one. This is to ensure simplicity of deployment, especially for situations where clients, **EbolaMapper** for example, are distributed via USB sticks for remote locations without any network connectivity. So, yes, this could be used as a RESTful API interface, and in the case of http://outbreakapis.com served data that is exactly what it is.

So, this is 

#### JSON examples

### CSV
Why? The most important reason is to make it easy for users to deploy. Humanitarians seem to be into their spreadsheets. With spreadsheet apps it is easy to export to CSV. With a CSV reading **EbolaMapper** humanitarians could more easily make compelling visualization they could put on the Web to raise the alarm earlier.

Some of the humanitarian folks have already done the work of compiling outbreak data into CSV files. So, this is the easiest way for many folks to feed data to **EbolaMapper**. 

The info needed to model an outbreak is rather simple and CSV suffices i.e. a single table. 

D3.js has CSV reading capability built-in. 

[jsonv.sh](https://github.com/archan937/jsonv.sh) A Bash command line tool for converting JSON to CSV will come in handy for taking a JSON file and dumping to CSV for testing.

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files.

- [ ] Relevant issue which should be tested via a naive tester trying to deploy **EbolaMapper** [Issue #6](https://github.com/JohnTigue/EbolaMapper/issues/6)

#### How to structure a CSV file
**TBD [Issue #7](https://github.com/JohnTigue/EbolaMapper/issues/7)**
Surely #HXL belongs in here.  
a HXL demo: http://demo.hxlstandard.org/data/sbtf-lbr-health/map?tag=loc&org=sc-uk

#### CSV examples
**TBD**

### XML
Why? One would expect this format to come out of the WHO data stores but none was found.

D3.js can read XML:
- http://bl.ocks.org/mbostock/1080941
- https://gist.github.com/lgrammel/2772585

"Upcasting" from JSON to XML is pretty straight forward. XML --> JSON is where things can get sticky. So, by focusing on JSON first, XML will be easy. But I want XML for HATEOAS rendering via XSLT but that only comes into play later. The current effort is will have all data in one file so no "H" in HATEOS, yet.

Relevant:
- https://www.npmjs.org/package/js2xmlparser
- https://www.npmjs.org/package/xml2js

## Previous work<a name='#revious-work'></a>
See [issue #18](https://github.com/JohnTigue/EbolaMapper/issues/18) regarding proxying any JSON through Outbreak APIs.

### Inbox
- [OCHA's standard hashtags](https://app.box.com/s/yvobt4n9wptqa8sd0887)
  - http://irevolution.net/2014/11/05/social-media-hashtag-standards-disaster-response/
- CODs/FODs  Common Operational Datasets/ Fundamental Operational Datasets
- http://www.humanitarianresponse.info/applications/data
- https://www.mapbox.com/blog/introducing-the-surface-api/  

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

Here is [an example](https://data.hdx.rwlabs.org/dataset/topline-ebola-outbreak-figures/resource/a02903a9-022b-4047-bbb5-45127b591c85). Look for the "DATA API" button.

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

Note that the data source is [JSON](http://en.wikipedia.org/wiki/JSON), that is real JavaScript data which is a better API format than [CSV](http://en.wikipedia.org/wiki/Comma-separated_values), which in this context is usually the result of someone manually exporting data from a spreadsheet. Nonetheless, easy-to-use tools will need to [be able to read CSV files as data feeds (Issue #7)](https://github.com/JohnTigue/EbolaMapper/issues/7).

One of the maps on that site seems to use this dataset:
https://unc-crisis-team.cartodb.com/viz/374d1302-3140-11e4-9ca7-0edbca4b5057/public_map


### OSM HOT
http://wiki.openstreetmap.org/wiki/Humanitarian_OSM_Tags
This does not seem to have outbreak data.

### #HXL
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

### UN OCHA ReliefWeb APIs
These are JSON via HTTP URLs.
- http://reliefweb.int/help/api
- http://reliefweb.int/help/api/advanced
- [the API field](http://reliefweb.int/help/api/field-definitions) do not have fields for epidemic tracking details like "cases supsected in period XYZ."

Basically it looks the ReliefWeb APIs are not really an overlap. Maybe the country codes...