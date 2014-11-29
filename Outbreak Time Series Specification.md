This is the Outbreak Time Series Specification, as very simple specification for interchange of outbreak time series information. The core of the specification is a simple abstract model for which specific serializations in JSON, CSV, and XML are defined. The abstract model allows for a one-to-one mapping between the JSON, CSV, and XML serializations.

Various implementations conformant to this specification may make available outbreak time series information in many ways, examples include: as XML attachments to blog posts, as a single CSV file on a USB stick, as a set of HTTP URLs with can be used to fetch the information as JSON. 

For a recommendation for how to do the latter ("a Web service API") case, see [[Outbreak Time Series Web Service API Design Recommendations]]. To actually code against a realization of those recommendations, there is a GitHub repository which maintains an example set of HTTP URLs which provide GETable data on the 2014 Ebola Outbreak in West Africa, see [[2014 Ebola Outbreak in West Africa data available via Outbreak Time Series Web Service API]]. Also maintained is a set of CSV files which is conformant and provides the same information.
 
Separately, there is a JavaScript module, `outbreak_time_series_reader`, which reads all three serializations defined in this document. `outbreak_time_series_reader` runs in node.js based servers and in Web browsers, compatible with various popular frameworks (AngularJS, Meteor, etc.). See [[outbreak_time_series_reader module]] for details.

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Quick Examples](#quick-examples)
- [Terminology](#terminology)
- [Relevant standards](#relevant-standards)
- [Requirements](#requirements)
- [Abstract data model](#abstract-data-model)
  - [Metadata](#metadata)
  - [OutbreakTimeSeries](#outbreak-time-series)
    - [Locations](#locations)
      - [Populations](#populations)
        - [Population attributes](#attributes)
- [Serializations](#serializations)
  - [JSON](#json-serialization)
  - [CSV](#csv-serialization)
  - [XML](#xml-serialization)

## Introduction


## Scope <a name='scope'></a>

### In scope
Outbreak Time Series API is an intentionally simply API for information related to the time series of an outbreak. The core data model is:
- an `outbreak` has metadata and a `timeSeries` which is a sequence of time intervals
- Each (`time-interval`) has a list of locations (each an area ID or Lat+Long coords) 
- Each (`time-interval`, `location`) has a list of (sub-)populations
- Each (`time-interval`, `location`, `population`) can have arbitrary attributes. These include the following pre-defined attributes:
  - `cases_probable`
  - `cases_suspected`
  - `cases_confirmed`
  - `cases_all`
  - `deaths_probable`
  - `deaths_suspected`
  - `deaths_confirmed`
  - `deaths_all`
  - `basis_reproductive_number`

This information is sufficient for high level outbreak dashboards and similar visualization to be easily created. This model is very specific and simple, intentionally: small wins first yet this one might have a big payoff quickly if the rapid diffusion of this innovation meant more eyeballs engagingly being kept aware of the 2014 Ebola Outbreak in West Africa.

### Out of scope
There are, of course, other aspects of epidemic outbreaks that could benefit from Web-native specs and APIs. This Outbreak Time Series API is only a simple high-level API. It is not intended to address things like contact listing or contact tracing or any other information which might identify individuals. That is a whole different level of complexity: technically, socially, and politically. The information this spec defines is simply the time series of summary information of an outbreak down to the level of sub-populations, the summary information which should be publicly available and easily propagated.

This Outbreak Time Series API only cover what was describe above. Mashing this up with other APIs can enable all manner of monitoring tools. For example, the geo location information can be used to mashup with maps such as OpenStreetMaps. 

If this outbreak data syndication and dashboard-enabling work succeeds then maybe other aspects of crisis response can be addressed. But that is so much more complicated. This is quick pick low hanging fruit without complications of privacy issues.

## Quick API overview <a name='quick-examples'></a>
Since the main envisioned use case for this specification is for the definition of APIs for Web services, here is a cut down example of what a Outbreak Time Series API JSON document would look like:
```JavaScript
{
outbreak_data: 
  {
  metadata: {},
  time_series: [ {}, {}, ... ]
  }
}
```
`metadata` defines which outbreak an `outbreak_data` applies to, the source of the data, the period and periodicity of the data, and related metadata, as well as a full enumeration of all locations referenced in the dataset and a full enumeration of all (sub)populations which the dataset applies to. 
```JavaScript
{
name = "2014 Ebola Outbreak in West Africa Time Series, sub-national",
source = "foobar",
period = "2014-05-01T00:00:00Z/2015-05-07T23:59:59Z",
periodicity ="P7D",
locations = [ {id: "", lat_long: { x, y} }, ... ],
populations = [ "adults", "healthcare works", ... ]
}
```
`period` is an [ISO8601 time interval](http://en.wikipedia.org/wiki/ISO_8601#Time_intervals). `periodicity` is an [ISO8601 period](http://en.wikipedia.org/wiki/ISO_8601#Durations), for example `P7D` means weekly.

`time_series` is an array of `outbreak-interval`s. Each `outbreak-interval` looks like the following:
```JavaScript
{
intervals_index: 48,  
locations: [ {}, {}, ... ]
}
```
The `intervals_index` is derived from the `period` and `periodicity` information in the `metadata`. Note that some `intervals_index` MAY be missing.

Each location looks like
```JavaScript
{
locations_index: 29,
populations: [ {}, {}, ...]
}
```

Each population looks like:
```JavaScript
{
populations_index: 3,
attributes: {}
}
```
`attributes` is an object with named attributes, the value of which is a JSON number. This specification enumerates the following pre-defined attributes but others can be added.
- `cases_all`
- `cases_probable`
- `cases_suspected`
- `cases_confirmed`
- `deaths_all`
- `deaths_probable`
- `deaths_suspected`
- `deaths_confirmed`
- `basic_reproductive_number` (which, of course, will usually not be an integer)


## Related standards<a name='#revious-work'></a>
See [issue #18](https://github.com/JohnTigue/EbolaMapper/issues/18) regarding proxying any outbreak JSON which isn't designed for this spec through Outbreak Time Series API.

- [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.ietf.org/rfc/rfc2119.txt)
- [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](http://tools.ietf.org/html/rfc4180)
- [RFC 4627: The application/json Media Type for JavaScript Object Notation (JSON)](http://www.ietf.org/rfc/rfc4627.txt)
- [#HXL](http://hxlstandard.org/) and its [standard dictionary](http://hxlstandard.org/standard/dictionary/)  

## Terminology <a name='terminology'></a>
### Resource
This is a fancy was of saying file or Web page. If an app wants data to work with it loads it via a Resource. If the Resource identity starts with `file://` then the Resource will be the contents of a file. If the Resource identity starts with `http://` then the Resource will be the body of an HTTP response. The goal of this document is to define the structure of such a Resource.

## Requirements <a name='requirements'></a>
### Be able to work via file:// URLs
This is so that that consumers of Outbreak Time Series API data, e.g.  **EbolaMapper**, can be distributed via, say, USB sticks. In a `file://` context URL query terms do not serve to qualify what data should be loaded from the file. This also means that HTTP POST must not be a dependency.

This requirement does **not** mean that Web services providing Outbreak Time Series API data via HTTP GET with URL query terms or using the HTTP POST method fail to comply. It simply means that working via `file://` URLs is a design goal of this project.

### Enable HTTP caching
Any standard API which cannot be realized in a cache friendly manner is deeply flawed. This dovetails well with the `file://` URL requirement as that implies that the API's data can be realized as static files, which by their very nature are cache friendly.

This requirement implies that URL query terms are not a great thing as they by definition do not play well with caching. But that does not mean that an implementation that uses URL query terms (`Content-Type: application/x-www-form-urlencoded`) fails to comply with this standard. It simply means that being HTTP cache friendly is a design goal of this project.

### Be able to express all information in a single serialization
The Outbreak Time Series API must have a mechanism by which all information about an outbreak can be represented in a single file or HTTP Resource. This is useful for serializations via XML or especially CSV. For the CSV case, this enables someone to export from a spreadsheet and use the CSV file to feed, say, **EbolaMapper**.

On the other hand, there are ways of using the Outbreak Time Series API which does not return all data available on an outbreak. For example, time series data on cases and deaths can be a sizable chunk of bits. If that information is not needed, there has to be a way of not calling for all that.

### Enable blogging infrastructure 
Be cognizant of Atom and AtomPub.

Someone should be able to attach a single file to a blog post:  
http://codex.wordpress.org/Using_Image_and_File_Attachments

Someone should be able to publish a report by simply writing a blog post without file attachments. This would be someone typing in the context "Ebola in City, State, Country", a doc-type-id-ing hashtag, and then just a list of dates with their cases.

### Do but do not require HATEOAS
For more complex cases (multiple files/ HTTP Resources) a HATEOAS XML formatted interlink API with associated XSL stylesheet enabling navigating the data via a Web browsers should be possible.

 (For V1, there is an explicit design goal that the entire info on an outbreak be fetchable via a single HTTP GET on one resource, so HATEOAS is not an issue, and perhaps we will not even go there; see [Understand Hypermedia application state and why you probably shouldn’t use it](http://mark-kirby.co.uk/2013/creating-a-true-rest-api/).

## Abstract data model
This is the abstract model for the data. This abstract model can be represented in files in different formats. See the next section if you just want to see examples in a specific format and go from there.

**TBD** [Issue #8: Define abstract data model, map it to JSON, CSV, etc.](https://github.com/JohnTigue/EbolaMapper/issues/8)
 
### Metadata
This should also be summary info. The info in this section may be all the client wants. No need to bring down the relatively larger full time series. HDX calls this topline numbers.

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


### OutbreakTimeSeries<a name='outbreak-time-series'></a>

The core of the model is:
- a time series (sequence of periods of time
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

Not all of the above attributes are guaranteed to be in an Outbreak Time Series Resource. Other attributes assignments may also be included. This API is designed to be extensible in the names of attributes.

http://en.wikipedia.org/wiki/Time_series
- time interval (full start and end time of time series)
- time series
- 

#### Locations<a name='locations'></a>
Note how treatment centers is available as geoJSON; clearly that is how to mark this up in JSON.

It might seem obvious that constantly repeating a string for location name repeatedly should be replace by a reference to an ID in order to make the JSON more compact. This starts to get complicated for folks manually exporting data from a spreadsheet to CSV. A future version of this API may well address this inefficiency.

Location information can be specified in two ways by name or by (latitude, longitude)
- By name
  - [ISO 3166](http://en.wikipedia.org/wiki/ISO_3166) specifically ISO 3166-1 and ISO 3166-2.
  - [GADM database of Global Administrative Areas](http://www.gadm.org/)
- By geo
  - (Lat, Long, Alt) altitude is probably overcomplicated

##### Populations <a name='populations' ></a>
- [ ] Need to get sub-populations going `male`, '<10yo', 'heath-care-worker', etc. Clearly these names are values and there is a list of know values/tags to use.

Note that HDX uses `population` as well:
https://github.com/OCHA-DAP/hdxviz-ebola-cases-total/blob/gh-pages/js/ebolaviz-app.js
$scope.indicators = dataService.getIndicators();  
$scope.selectedIndicator = "population";
Not sure if that is the same thing.


###### Populations attributes <a name='attributes'></a>

HDX likes having an "all".

These two should probably be separate columns/fields
- what
  - death
  - case
- qualifier
  - probable
  - suspected
  - confirmed
  - all

So there are eight permutations i.e. eight different pre-defined attributes for describing this info:
- casesProbable
- casesSuspected
- casesConfirmed
- casesAll
- deathsProbable
- deathsSuspected
- deathsConfirmed
- deathsAll

`all` is included in the predefineds because sometime there is not a breakdown into `probable`, `suspected`, `confirmed` with which to apply the equation `all = probable + suspected + confirmed` and that equation may not even be true. 

## Serializations
Format is a less formal word for this; the more technical term is serializations or, in the case of REST, representations.

This is the data format for outbreak info that **EbolaMapper** can read. These are serializations of the in-memory JavaScript objects defined above.

- Times, dates, and periods are formatted according to the W3C's ISO8601 profile, [NOTE-datetime](http://www.w3.org/TR/NOTE-datetime). Here's an [overview](http://www.cl.cam.ac.uk/~mgk25/iso-time.html).

### JSON<a name='json-serialization'></a>
JSON is JavaScript Object Notation. JSON is the default, de facto format for Web services.

Note that there is a design requirement in V1 of this API that all information be fetchable via a single HTTP Request/Response i.e. the number of HTTP Resources required to acquire the full info set is one. This is to ensure simplicity of deployment if someone wants to just produce a single data file and package it up with **EbolaMapper** for deployment for contexts where there is not permanent Internet connectivity. For example, **EbolaMapper** could be distributed via USB sticks for remote locations without any network connectivity. So, yes, this could be used as a RESTful API interface, and in the case of http://outbreakapis.com served data that is exactly what it is.

Aside: consider a JSON document of the form:
```
{
foo:
  {
  bar: {},
  bas: [],
  baz: 123
  }
}
```
This is sometimes referred to as a data envelope; `foo` is arguably cruft. This API is intentionally being design to work in non-HTTP contexts which have on HTTP headers, so having an envelope provides a place to put info that would be in HTTP headers.

#### JSON examples
This will fetch all the information about the Ebola outbreak of 2014 for the whole world (e.g. that includes the USA and Spain cases):  
`http://outbreakapis.com/v1/ebola-2014/all-global-data`

This will fetch just the top line numbers i.e. the Metadata and Summary info but not OutbreakTimeline. This is useful for small "ticker" widgets. The JSON is much smaller that `all-global-data`:  
`http://outbreakapis.com/v1/ebola-2014/top-line`

### CSV <a name='csv-serialization'></a>
Why? The most important reason is to make it easy for users to deploy. Humanitarians seem to be into their spreadsheets. With spreadsheet apps it is easy to export to CSV. With a CSV reading **EbolaMapper** humanitarians could more easily make compelling visualization they could put on the Web to raise the alarm earlier.

Some of the humanitarian folks have already done the work of compiling outbreak data into CSV files. So, this is the easiest way for many folks to feed data to **EbolaMapper**. 

The info needed to model an outbreak is rather simple and CSV suffices i.e. a single table. 

(http://hxlstandard.org/standard/dictionary/)  
- #crisis	Crisis description
- #data_lnk	Data origin link
- #lat_deg	Latitude
- #lon_deg	Longitude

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

#### HTML
The same #HXL tags as used in the CSV serialization can also be put in an HTML table. 

If the page/blog post has the hashtag #outbreak_time_series then GOMNO can find it via search engines and index the numbers.


### XML <a name='xml-serialization'></a>
#### Why XML 
- The WHO data stores produces XML and hopefully will adopt this spec.
- Having a well defined (yet simple) XML schema will enable namespacing Outbreak Time Series info into Atom feeds. 
- (... and [I was a member of the XML 1.0 Working Group](http://www.w3.org/TR/1998/REC-xml-19980210#sec-xml-wg) so I have a soft spot in my mind for the beast.)

D3.js can read XML:
- http://bl.ocks.org/mbostock/1080941
- https://gist.github.com/lgrammel/2772585

"Upcasting" from JSON to XML is pretty straight forward. XML --> JSON is where things can get sticky. So, by focusing on JSON first, XML will be easy. But I want XML for HATEOAS rendering via XSLT but that only comes into play later. The current effort is will have all data in one file so no "H" in HATEOS, yet.
- http://www.internetsociety.org/articles/using-json-ietf-protocols
  - watch out for mixed content and metadata (is that attributes?)

There should be an XML-to-HTML converter.

Relevant:
- https://www.npmjs.org/package/js2xmlparser
- https://www.npmjs.org/package/xml2js