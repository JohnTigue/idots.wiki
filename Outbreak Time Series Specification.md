Outbreak Time Series Specification describes a model for epidemiological outbreak data. The core of the specification is a simple three-level abstract model describing the What, Where, When, and Who of an outbreak. The abstract model is mapped to specific serializations in JSON, CSV, and XML. The abstract model enables a one-to-one mapping between the JSON, CSV, and XML serializations.

The model is intentionally designed to not include any [personally identifiable information (PII)](http://en.wikipedia.org/wiki/Personally_identifiable_information) about individuals; only populations are described.

For further overview information, see [[Outbreak Time Series Specification Overview]].

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Terminology](#terminology)
- [Referenced standards](#referenced-standards)
- [Abstract data model](#abstract-data-model)
  - [`metadata`](#metadata)
  - [`time_series`](#time_series)
    - [`location`](#locations)
      - [`population`](#populations)
        - [population attributes](#attributes)
- [Serializations](#serializations)
  - [JSON](#json-serialization)
  - [CSV](#csv-serialization)
  - [XML](#xml-serialization)

## Introduction
Outbreak Time Series Specification defines an intentionally simple data model for epidemiological outbreak time series. The model essentially consists of a sequence of time intervals each of which enumerates geographical locations that have associated (sub)populations for which case summary data is summarized.

The core data model can be summarized as follows.
- An `outbreak` has
  - a `metadata` header 
  - a `time_series` which is a sequence of `time_intervals`
- Each (`time_interval`) has
  - a list of `locations` where each `location` is 
    - an ISO country code (with optional subdivision) or
    - a [Longitude, Latitude] geographical coordinates 
- Each (`time_interval`, `location`) has 
  - a list of (sub)`populations`
- Each (`time_interval`, `location`, `population`) has
  - arbitrary attributes

The following `population` attributes are pre-defined in this specification:
- `otss_cases_all`
- `otss_cases_probable`
- `otss_cases_suspected`
- `otss_cases_confirmed`
- `otss_deaths_all`
- `otss_deaths_probable`
- `otss_deaths_suspected`
- `otss_deaths_confirmed`
- `otss_basic_reproductive_number` 
- `otss_case_fatality_rate`

Not all of the above attributes are guaranteed to be in an Outbreak Time Series Specification conformant Resource. Additional attribute assignments may also be enumerated as the population attribute naming mechanism is extensible.

This simple information is sufficient for high level outbreak dashboards and similar visualization to be created. 

## Scope <a name='scope'></a>
The following sections describe what is in scope and what is out of scope of this specification. 
### In scope
Population level outbreak summary information enumerated over a set of time series intervals.

The information this spec defines is simply the time series of summary information of an outbreak down to the level of sub-populations, information which should be publicly available and easy to propagate.

### Out of scope
Although other aspects of epidemic outbreaks could be modeled with Web-native specifications and APIs, this Outbreak Time Series Specification intentionally does not address issues which require information identifying individuals (PII). 
#### Contact tracing
Contact tracing is out of scope. This spec does not address contact listing and contact tracing or any other information which might identify individuals, not even anonymized individual -- only population level information is involved. The highest resolution would be an individual treatment center.
#### Line listings
Lines listings involve PII such as name or identification number. Line listings also involve more detail than required for the scope of this effort and the information that needs to be quantified varies case-by-case.

## Referenced standards<a name='#referenced-standards'></a>
The following standards are used in this specification.
- [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.ietf.org/rfc/rfc2119.txt)
- [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](http://tools.ietf.org/html/rfc4180)
- [RFC 7158: The JavaScript Object Notation (JSON) Data Interchange Format](http://tools.ietf.org/html/rfc7158)
- [RFC 4627: The application/json Media Type for JavaScript Object Notation (JSON)](http://www.ietf.org/rfc/rfc4627.txt)
- [The GeoJSON Format Specification](http://geojson.org/geojson-spec.html)
- [Humanitarian Exchange Language](http://hxlstandard.org/) and its [standard dictionary](http://hxlstandard.org/standard/dictionary/)  
- [ISO 3166: Country Codes](http://www.iso.org/iso/country_codes.htm) 
- [RFC 5141: A Uniform Resource Name (URN) Namespace for the International Organization for Standardization (ISO)](https://tools.ietf.org/html/rfc5141)
- [RFC 5165: A Uniform Resource Name (URN) Namespace for the Open Geospatial Consortium (OGC)](https://tools.ietf.org/html/rfc5165), specifically for [OGC CRS URNs](http://www.opengeospatial.org/ogcna)

## Terminology <a name='terminology'></a>
#### Resource
This is a fancy was of saying "file or Web page." If an app needs data to work with then it loads the data via a Resource. If the Resource identity starts with `file://` then the Resource will be the contents of a file. If the Resource identity starts with `http://` then the Resource will be the body of an HTTP response. The goal of this document is to define the structure of such Resources.


## Abstract data model
This is the abstract model for the data. This abstract model can be represented in files in different formats. See the next section if you just want to see examples in a specific format and go from there.

**TBD** [Issue #8: Define abstract data model, map it to JSON, CSV, etc.](https://github.com/JohnTigue/EbolaMapper/issues/8)
 
### Metadata <a name='metadata' ></a>
**_This should also be summary info. The info in this section may be all the client wants. No need to bring down the relatively larger full time series. HDX calls this topline numbers. Maybe call this `properties` ala GeoJSON or would that just be confusing?_**

In some cases this information will be shown to end users, in titles and graph keys.
- Title
- Disease name
- Label: e.g. "West Africa Ebola Outbreak 2014"
- StartDate:
- EndDate:
- GeoArea: World, Africa, Country, or sub area. These are the ADM IDs in topoJSON.
- Geospatial resolution: maximum precision of location identity
  - admin1
  - admin2
  - admin3
  - admin4
  - admin1_plus_cities
  - admin2_plus_cities
  - admin3_plus_cities
  - admin4_plus_cities
  - coordinates (if coordinates specify resolution precision)
- ID (could be an URL) of data source
- Source
- Data license
  - could have code settings which say "only read data if it asserts" [PDDL](http://opendatacommons.org/licenses/pddl/) or such.

Andrej Verity @andrejverity · Nov 7
>licencing of CODs much trickier than most imagine - it is often mashed together from multiple sources with own licences #iccmnyc

#### Periodicity
http://www.dhss.delaware.gov/dph/epi/principles.html:  
>Changing the unit of time on the x axis may be necessary to best "see" the outbreak. This will depend on the incubation period of the disease you are dealing with.

### `time_series` <a name='time_series'></a>
http://en.wikipedia.org/wiki/Time_series
- time interval (full start and end time of time series)
- time series

An `time_series` is a sequence of of `time_interval`s. Each `time_interval` period is a single unit of the `periodicity` defined in the `metadata` e.g. `day`, `week`, `month`, or `year`.

### Locations<a name='locations'></a>
Location information can be specified in two ways: by name or by coordinates.
- By geospatial coordinates [longitude, latitude] e.g. `[-122.3239,47.5987]`  
- By name
  - [ISO 3166](http://en.wikipedia.org/wiki/ISO_3166) specifically ISO 3166-1 numeric-3 and ISO 3166-2.
  - [ISO 3166]((http://en.wikipedia.org/wiki/ISO_3166-2)) country subdivision codes

For reasons of localization, [ISO 3166-1 numeric](http://en.wikipedia.org/wiki/ISO_3166-1_numeric) (a.k.a. numeric-3) country codes are used for location identification, rather than the alpha-2 or alpha-3 codes.

[ISO 3166-2] country subdivision codes "are represented as the alpha-2 code for the country, followed by up to three characters." So if a `location` value starts with a numeral it is an 3166-1 value; if it starts with a alpha then it is a 3166-2 value.

### Populations <a name='populations' ></a>
Example sub-populations: `male`/`female`, `<10yo`/`10yo+`, `heath_care_workers`, etc. Clearly these names are values and there is a list of know values/tags to use.

There may only be one sub-population. Usually that would be `all` but that is not required to be the case.

Note that HDX uses `population` as well:  
https://github.com/OCHA-DAP/hdxviz-ebola-cases-total/blob/gh-pages/js/ebolaviz-app.js  
$scope.indicators = dataService.getIndicators();  
$scope.selectedIndicator = "population";  
Not sure if that is the same thing.

#### Populations attributes <a name='attributes'></a>
The main pre-defined attributes cover cases and deaths, with each have various qualifiers: probable, suspected, confirmed, all.

There are eight permutations (2 x 4) so there are eight different pre-defined attributes for describing this info:
- `otss_cases_all`
- `otss_cases_probable`
- `otss_cases_suspected`
- `otss_cases_confirmed`
- `otss_deaths_all`
- `otss_deaths_probable`
- `otss_deaths_suspected`
- `otss_deaths_confirmed`
- `otss_basic_reproductive_number` 

`all` is included in the predefineds because sometime there is not a breakdown into `probable`, `suspected`, `confirmed` with which to apply the equation `all = probable + suspected + confirmed` and furthermore that equation may not even hold true with the provided numbers.

## Serializations
Format is a less formal word for this; the more technical term is serializations or, in the case of REST, representations.

This is the data format for outbreak info that **EbolaMapper** can read. These are serializations of the in-memory JavaScript objects defined above.

- Times, dates, and periods are formatted according to the W3C's ISO8601 profile, [NOTE-datetime](http://www.w3.org/TR/NOTE-datetime). Here's an [overview](http://www.cl.cam.ac.uk/~mgk25/iso-time.html).

### JSON<a name='json-serialization'></a>
**TODO: define the JSON schema**  
http://en.wikipedia.org/wiki/JSON#Schema_and_Metadata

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

**TODO** what? cram GeoJSONs into a column? Maybe just OGC CRS URNs?  

**TODO** this is a CSV only comment:  
It might seem obvious that constantly repeating a string for location name repeatedly should be replace by a reference to an ID in order to make the JSON more compact. This starts to get complicated for folks manually exporting data from a spreadsheet to CSV. A future version of this API may well address this inefficiency.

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

Here's Megginson using #HXL with exactly the tags I want:  
http://demo.hxlstandard.org/data/rowca-gin-adm2/2014-11-11+04%3A14%3A43.241623/data
- #adm1	#adm1_id
- #adm2	#adm2_id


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