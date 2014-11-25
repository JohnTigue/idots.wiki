This page documents the Outbreak Dashboard API as an abstract model and then specific serializations of the abstract model in JSON, CSV, and XML. 

There is separately a JavaScript module, `outbreak-dashboard`, which reads all three serializations defined in this document. `outbreak-dashboard` runs in node.js based servers and in Web browsers. See [[outbreak-dashboard]] for details.

## Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Abstract data model](#abstract-data-model)
  - [Metadata](#metadata)
  - [Outbreak](#outbreak)
    - [Cases](#cases)
    - [Location](#location)
- [JavaScript object model](#javascript-object-model)
- [Serializations](#serializations)
  - [JSON](#json-serialization)
  - [CSV](#csv-serialization)
  - [XML](#xml-serialization)
- [Relevant standards](#relevant-standards)
  - [OSM HOT](#osm-hot)
  - [#HXL](#hxl)
  - [UN OCHA ReliefWeb APIs](#un-ocha-reliefweb-apis)

## Introduction
Outbreak API is an intentionally simply API for information related to the timeline of an outbreak. The core data model is:
- a sequence of periods of time
- Each (time-period) has a list of locations (each an area ID or Lat+Long coords) 
- Each (time-period, location) has a list of (sub-)populations
- Each (time-period, location, sub-population) can have arbitrary attributes. These include the following pre-defined attributes:
  - cases, probable
  - cases, suspected
  - cases, confirmed
  - deaths, probable
  - deaths, suspected
  - deaths, confirmed
  - basis reproductive number

This information is sufficient for high level outbreak dashboards to be easily created. This model is very specific and simple, intentionally. Small wins first. And this one would have a big payoff.

There are other aspects of epidemic outbreaks. Some have APIs and some do not. This Outbreak API only cover what was just describe. Mashing that up with other APIs can enable all manner of monitoring tools. If this dashboard-enabling Outbreak API succeeds then maybe other aspects of crisis response can be addressed. 

## Is there really need for a new standard API?
There may well be a need for a new API for epidemic outbreak detailed data. At the very least, this project's tools need a simple API to move forward. But more generally this seems to satisfy [the prerequisites for starting a reusable standard](http://cafe.elharo.com/programming/dont-design-for-reuse/
).

If there are any relevant APIs which already exist and here the wheel is being reinvented, no big problem: the model is so simple that migrating to any pre-existing API will be trivial.

## Requirements
### Be able to work via file:// URLs
This is so that that consumers of Outbreak API data, e.g.  **EbolaMapper**, can be distributed via, say, USB sticks. In a `file://` context URL query terms do not serve to qualify what data should be loaded from the file. This also means that HTTP POST must not be a dependency.

This requirement does **not** mean that Web services providing Outbreak API data via HTTP GET with URL query terms or using the HTTP POST method fail to comply. It simply means that working via `file://` URLs is a design goal of this project.

### Enable HTTP caching
Any standard API which cannot be realized in a cache friendly manner is deeply flawed. This dovetails well with the `file://` URL requirement as that implies that the API's data can be realized as static files, which by their very nature are cache friendly.

This requirement implies that URL query terms are not a great thing as they by definition do not play well with caching. But that does not mean that an implementation that uses URL query terms (`Content-Type: application/x-www-form-urlencoded`) fails to comply with this standard. It simply means that being HTTP cache friendly is a design goal of this project.

### Be able to express all information in a single serialization
The Outbreak API must have a mechanism by which all information about an outbreak can be represented in a single file or HTTP Resource. This is useful for serializations via XML or especially CSV. For the CSV case, this enables someone to export from a spreadsheet and use the CSV file to feed, say, **EbolaMapper**.

On the other hand, there are ways of using the Outbreak API which does not return all data available on an outbreak. For example, time series data on cases and deaths can be a sizable chunk of bits. If that information is not needed, there has to be a way of not calling for all that.

### Do but do not require HATEOAS
For more complex cases (multiple files/ HTTP Resources) a HATEOAS XML formatted interlink API with associated XSL stylesheet enabling navigating the data via a Web browsers should be possible.

 (For V1, there is an explicit design goal that the entire info on an outbreak be fetchable via a single HTTP GET on one resource, so HATEOAS is not an issue, and perhaps we will not even go there; see [Understand Hypermedia application state and why you probably shouldn’t use it](http://mark-kirby.co.uk/2013/creating-a-true-rest-api/).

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

### OutbreakTimeline
Well, this might be OutbreakTimeSeries. Perhaps the epi folks have a name for such a thing already. Since the whole API is called Outbreak, a sub "class" called Outbreak is potentially confusing. And this API will grow over time to cover more aspects of an outbreak. so, not just "Outbreak" on this part of the model.
- a sequence of periods of time
  - (periods do not overlap; if different length periods are desired (say you want both eachWeek and eachMonth then that info would need to be supplied by different Resources.)
- Each (time-period) has a list of locations 
  - (each an area ID or Lat+Long coords) 
- Each (time-period, location) has a list of (sub-)populations
- Each (time-period, location, sub-population) can have arbitrary attributes. These include the following pre-defined attributes:
  - casesProbable
  - casesSuspected
  - casesConfirmed
  - deathsProbable
  - deathsSuspected
  - deathsConfirmed
  - basisReproductiveNumber

Not all of the above attributes are guaranteed to be in an Outbreak Dashboard Resource. Other attributes assignments may also be included. This API is designed to be extensible in the names of attributes.

#### Cases
- [ ] Need to get sub-populations going `male`, '<10yo', 'heath-care-worker', etc. Clearly these names are values and there is a list of know values/tags to use.

These two should probably be separate columns/fields
- what
  - death
  - case
- qualifier
  - probable
  - suspected
  - confirmed

So there are six permutations:
- cases, probable
- cases, suspected
- cases, confirmed
- deaths, probable
- deaths, suspected
- deaths, confirmed

No totals initially as that is unnecessarily complicated. Totals are simply derived numbers. Perhaps this can be added later if there is a need. Perhaps it is simply the same info but over a longer period. KISS for now i.e. basis info only. That's more of a HATEOS context.


### Location<a name='location'></a>
Note how treatment centers is available as geoJSON; clearly that is how to mark this up in JSON.

Location information can be specified in two ways by name or by (latitude, longitude)
- By name
  - [ISO 3166](http://en.wikipedia.org/wiki/ISO_3166) specifically ISO 3166-1 and ISO 3166-2.
  - [GADM database of Global Administrative Areas](http://www.gadm.org/)
- By geo
  - (Lat, Long, Alt) altitude is probably overcomplicated


## The Outbreak JavaScript object model
These are the "classes" that map one to one with abstract model defined above.

### Backwards compatibility
**EbolaMapper** can currently read from a few non Outbreak API JSON feeds of Ebola2014 data that are on the Web. This was only simply to prove the reusability of the JavaScript object model and to hopefully encourage the adoption of the Outbreak API by the three known cases:
- Johnson
- HDX
- ebolainliberia.org

Do not expect that to continue to work moving forward (read: deprecated). For details see [[JSON Ebola2014 Data Found on the Web]].

### Examples
var anOutbreak = new Outbreak();
...

## Outbreak JavaScript object model<a name='javascript-object-model'></a>
The JavaScript object model is simply the abstract model realized in JavaScript. There is a one-to-one correspondence between each part of the abstract model and the various object types described here.

A good reason to code against the Outbreak JavaScript interfaces rather than simply slice up the JSON is that the Outbreak library also can read CSV files that contain outbreak APIs. So, if you code up a visualization in a browser folks who know how to export data from a spreadsheet program to CSV will be able to reuse your code without modification.

## Serializations
Format is a less formal word for this; the more technical term is serializations or, in the case of REST, representations.

This is the data format for outbreak info that **EbolaMapper** can read. These are serializations of the in-memory JavaScript objects defined above.

- Times, dates, and periods are formatted according to the W3C's ISO8601 profile, [NOTE-datetime](http://www.w3.org/TR/NOTE-datetime). Here's an [overview](http://www.cl.cam.ac.uk/~mgk25/iso-time.html).

### JSON<a name='json-serialization'></a>
JSON is JavaScript Object Notation. JSON is the default, de facto format for Web services.

Note that there is a design requirement in V1 of this API that all information be fetchable via a single HTTP Request/Response i.e. the number of HTTP Resources required to acquire the full info set is one. This is to ensure simplicity of deployment if someone wants to just produce a single data file and package it up with **EbolaMapper** for deployment for contexts where there is not permanent Internet connectivity. For example, **EbolaMapper** could be distributed via USB sticks for remote locations without any network connectivity. So, yes, this could be used as a RESTful API interface, and in the case of http://outbreakapis.com served data that is exactly what it is.

#### JSON examples
This will fetch all the information about the Ebola outbreak of 2014 for the whole world (e.g. that includes the USA and Spain cases):  
`http://outbreakapis.com/v1/ebola-2014/all-global-data`

This will fetch just the top line numbers i.e. the Metadata and Summary info but not OutbreakTimeline. This is useful for small "ticker" widgets. The JSON is much smaller that `all-global-data`:  
`http://outbreakapis.com/v1/ebola-2014/top-line`

### CSV <a name='csv-serialization'></a>
Why? The most important reason is to make it easy for users to deploy. Humanitarians seem to be into their spreadsheets. With spreadsheet apps it is easy to export to CSV. With a CSV reading **EbolaMapper** humanitarians could more easily make compelling visualization they could put on the Web to raise the alarm earlier.

Some of the humanitarian folks have already done the work of compiling outbreak data into CSV files. So, this is the easiest way for many folks to feed data to **EbolaMapper**. 

The info needed to model an outbreak is rather simple and CSV suffices i.e. a single table. 

This is kinda weird from a design perspective but CSV does break down at some level of complexity. So, what we have here is a failure... no we have a HATEOAS API where the leaves of the hyperlinked structure are CSV files. In other words an xhtml file with links to multiple CSV files. The Outbreak JavaScript Library can read this information.

Note that the data source is [JSON](http://en.wikipedia.org/wiki/JSON), that is real JavaScript data which is a better API format than [CSV](http://en.wikipedia.org/wiki/Comma-separated_values), which in this context is usually the result of someone manually exporting data from a spreadsheet. Nonetheless, easy-to-use tools will need to [be able to read CSV files as data feeds (Issue #7)](https://github.com/JohnTigue/EbolaMapper/issues/7).


D3.js has CSV reading capability built-in. 

[jsonv.sh](https://github.com/archan937/jsonv.sh) A Bash command line tool for converting JSON to CSV will come in handy for taking a JSON file and dumping to CSV for testing.

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files.

- [ ] This should be confirmed via a naive tester (someone who has never seen any of this **EbolaMapper** stuff before) but has a spreadsheet they want to visualize. See [Issue #6](https://github.com/JohnTigue/EbolaMapper/issues/6)

#### How to structure your own CSV file
**TBD [Issue #7](https://github.com/JohnTigue/EbolaMapper/issues/7)**
(Caitlin Rivers' CSV)[https://github.com/cmrivers/ebola/blob/master/country_timeseries.csv] has column names like `Date`, `Day`, `Cases_Guinea`, `Deaths_Guinea`, ... and it goes on for each country. Note `Cases_UnitedStates` doesn't look like any standard.

Johnson and Capelo are using #HXL in [the treatment centers spreadsheet](https://docs.google.com/spreadsheets/d/1iR-JFC3CUykIHfw88Plvfoukvww6AZaf-EYYrOn_KYw/edit#gid=1656685143)
- #status	
- #loc_id	
- #country	
- #adm1 #adm1_id	
- #adm2#adm2_id	
- #loc #loctype	
- #status	
- #people_num	
- #x_notes	
- #report_date	
- #source_lnk	
- #from_date	
- #to_date	
- #loc_lnk	
- #lat_deg	
- #lon_deg	
- #x_verified	
- #people_num

An HXL demo: http://demo.hxlstandard.org/data/sbtf-lbr-health/map?tag=loc&org=sc-uk

#### CSV examples
**TBD**

### XML <a name='xml-serialization'></a>
Why? One would expect this format to come out of the WHO data stores which does XML but none was found.

D3.js can read XML:
- http://bl.ocks.org/mbostock/1080941
- https://gist.github.com/lgrammel/2772585

"Upcasting" from JSON to XML is pretty straight forward. XML --> JSON is where things can get sticky. So, by focusing on JSON first, XML will be easy. But I want XML for HATEOAS rendering via XSLT but that only comes into play later. The current effort is will have all data in one file so no "H" in HATEOS, yet.

Relevant:
- https://www.npmjs.org/package/js2xmlparser
- https://www.npmjs.org/package/xml2js

## Related standards<a name='#revious-work'></a>
See [issue #18](https://github.com/JohnTigue/EbolaMapper/issues/18) regarding proxying any JSON through Outbreak API.



### Inbox
- [OCHA's standard hashtags](https://app.box.com/s/yvobt4n9wptqa8sd0887)
  - http://irevolution.net/2014/11/05/social-media-hashtag-standards-disaster-response/
- CODs/FODs  Common Operational Datasets/ Fundamental Operational Datasets
- http://www.humanitarianresponse.info/applications/data
- https://www.mapbox.com/blog/introducing-the-surface-api/  
- **ANYTHING OF USE?** [ICCM 2014 - Open Data Collaboration - SOS](https://docs.google.com/document/d/14y74wvgALLeU7mI4zKhoUV_2lvtJMQ9i2wzW5LnphXE/edit#heading=h.5loyp2snqk9p)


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

Basically it looks like the ReliefWeb APIs do not overlap with this Outbreak API. Maybe the country codes could be seen as useful.