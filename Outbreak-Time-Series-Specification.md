The Outbreak Time Series Specification (the Spec) defines a data model, or infoset, for infectious disease outbreak time series. The core of the specification is a simple three-level abstract model describing the Who, What, Where, and When of outbreak time series.

The Spec is designed to works well with existing Web infrastructure and standards, as well as common existing outbreak time series publishing techniques, which essentially amounts to CSV files marked up without a semantic standard for interoperability.

The Spec also defines a serialization of the abstract model to CSV and JSON, compliant with the W3C's CSV for the Web Recommendations ([CSVW](https://www.w3.org/2013/csvw/wiki/Main_Page)). The CSVW serialization can be further translated to pure JSON and/or XML serializations, which are also Web-native data formats.

The model is intentionally designed to not include any [personally identifiable information (PII)](http://en.wikipedia.org/wiki/Personally_identifiable_information) about individuals; only populations are described. Perversely, populations of size one could be defined; nonetheless, this specification is not designed for such use cases.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

The Outbreak Time Series Specification is licensed under The Apache License, Version 2.0.

## Status of This Document <a name='status'/>
Currently (as of 2016-06-15) this document is going through a major rewrite. v0.0.1 had CSV, JSON, and XML as equivalent serializations. v0.1.0, which is what the current rewrite is heading towards, has [CSVW](https://www.w3.org/2013/csvw/wiki/Main_Page) as the core primary serialization. CSVW is CSV plus a bit of metadata in JSON. The CSVW spec has mechanisms for algorithmically generating JSON and XML(RDF). The abstract model defined herein is not changed between v0.0.1 and v0.1.0.

Additionally, the vocabulary of well-known indicators is being factored out to a separate specification, which is being tracked on the [[Indicator Ontology]] page.

For further overview information, see [[Outbreak Time Series Specification Overview]].

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Terminology](#terminology)
- [Referenced standards](#referenced-standards)
- [Abstract data model](#abstract-data-model)
  - [`metadata`](#metadata)
    - [periodicity](#periodicity)
  - [`time_series`](#time_series)
    - [`location`](#locations)
      - [`population`](#populations)
        - [`indicators`](#indicators)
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
  - zero or more indicators

The following `population` indicators are pre-defined in this specification:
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

Not all of the above indicators are guaranteed to be in an Outbreak Time Series Specification conformant Resource. Additional attribute assignments may also be enumerated because the population attribute naming mechanism was designed to be extensible.

This simple information is sufficient for high level outbreak dashboards and similar visualization to be created. 

## Scope <a name='scope'></a>
The following sections describe what is in scope and what is out of scope of this specification. 
### In scope
Population level outbreak summary information enumerated over a set of time series intervals.

The information this spec defines is simply the time series of summary information of an outbreak down to the level of sub-populations, information which should be publicly available and easy to propagate.

### Out of scope <a name='out_of_scope' />
Although other aspects of epidemic outbreaks could be modeled with Web-native specifications and APIs, this Outbreak Time Series Specification intentionally does not address issues which require information identifying individuals (PII). As such there is no modeling of concepts such as index case, primary case, or patient zero.

#### Contact tracing
Contact tracing is out of scope. This spec does not address contact listing and contact tracing or any other information which might identify individuals, not even anonymized individual -- only population level information is involved. The highest resolution would be an individual treatment center.
#### Line listings
Lines listings involve PII such as name or identification number. Line listings also involve more detail than required for the scope of this effort and the information that needs to be quantified varies case-by-case.

## Referenced standards<a name='#referenced-standards'></a>
The following standards are used in this specification.
- CSV
  - [Model for Tabular Data and Metadata on the Web](https://www.w3.org/TR/2015/REC-tabular-data-model-20151217/)
  - [Metadata Vocabulary for Tabular Data](https://www.w3.org/TR/2015/REC-tabular-metadata-20151217/)
  - [Tabular Data Package](http://dataprotocols.org/tabular-data-package/)
  - [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](http://tools.ietf.org/html/rfc4180)
- JSON
  - [RFC 7158: The JavaScript Object Notation (JSON) Data Interchange Format](http://tools.ietf.org/html/rfc7158)
  - [RFC 4627: The application/json Media Type for JavaScript Object Notation (JSON)](http://www.ietf.org/rfc/rfc4627.txt)
- Geo
  - [The GeoJSON Format Specification](http://geojson.org/geojson-spec.html)
  - [ISO 3166: Country Codes](http://www.iso.org/iso/country_codes.htm) 
  - [RFC 5165: A Uniform Resource Name (URN) Namespace for the Open Geospatial Consortium (OGC)](https://tools.ietf.org/html/rfc5165), specifically for [OGC CRS URNs](http://www.opengeospatial.org/ogcna)
- Miscellaneous
  - [RFC 3339](http://xml2rfc.ietf.org/public/rfc/html/rfc3339.html#anchor14) (seemingly supersedes [W3C's Date and Times Note](https://www.w3.org/TR/NOTE-datetime) e.g. the "T" can be replaced with a space)
  - [RFC 2119: Key words for use in RFCs to Indicate Requirement Levels](https://www.ietf.org/rfc/rfc2119.txt)
  - [Humanitarian Exchange Language](http://hxlstandard.org/) and its [standard dictionary](http://hxlstandard.org/standard/dictionary/)  
  - [RFC 5141: A Uniform Resource Name (URN) Namespace for the International Organization for Standardization (ISO)](https://tools.ietf.org/html/rfc5141)

## Terminology <a name='terminology'></a>
#### Resource
"Resource" in this document refers to the definition used for URIs (read: a file or Web page). This specification defines a data format for Resources, usually loaded via an URL of type `file:` or `http:` or `https:` although other URI schemes could be used. If the Resource identity starts with `file://` then the Resource will be the contents of a file. If the Resource identity starts with `http://` then the Resource will be the body of an HTTP response. The goal of this document is to define the structure of such Resources.


## Abstract data model
This is the abstract model for the data. This abstract model can be represented in files in different formats. See the next section if you just want to see examples in a specific format and go from there.

**TBD** [Issue #8: Define abstract data model, map it to JSON, CSV, etc.](https://github.com/JohnTigue/outbreak_time_series/issues/8)
 
### Metadata <a name='metadata' ></a>
**_This should also be summary info. The info in this section may be all the client wants. No need to bring down the relatively larger full time series. HDX calls this topline numbers. Maybe call this `properties` ala GeoJSON or would that just be confusing?_**

**What about things like incubation_period?**

In some cases this information will be shown to end users, in titles and graph keys.
- Title
- Disease name
- Label: e.g. "West Africa Ebola Outbreak 2014" **How to handle this regarding i18n?**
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


### `time_series` <a name='time_series'></a>
http://en.wikipedia.org/wiki/Time_series
- time interval (full start and end time of time series)
- time series

A `time_series` is a sequence of of `time_interval`s. 

#### Periodicity <a name='periodicity'/>
Each `time_interval` period is a single unit of the `periodicity` defined in the `metadata` (**TBD**: currently this is on the outbreak.time_series.periodicity, not outbreak.metadata.periodicity)e.g. `day`, `week`, `month`, or `year`. It should not be assumed that all `time_interval`s are present in the sequence. There may be missing data in the `time_series`.

For HDX data, just used `daily` and `weekly` but surely there are a nice set of periodicity values already defined in some standard (say, ISO8601 or similar). In particular, the humanitarian community likes `year_and_week` such as "week 20 of 2015 through to week 47 of 2016."

http://www.dhss.delaware.gov/dph/epi/principles.html:  
>Changing the unit of time on the x axis may be necessary to best "see" the outbreak. This will depend on the incubation period of the disease you are dealing with.

#### `intervals` <a name='intervals'></a>
`intervals` is a property of `time_series`. **Array? Object? What is best for multiple languages?**

### Location<a name='locations'></a>
Location information can be specified in two ways: by name or by coordinates.
- By geospatial coordinates [longitude, latitude] e.g. `[-122.3239,47.5987]`  
- By name
  - [ISO 3166](http://en.wikipedia.org/wiki/ISO_3166) specifically ISO 3166-1 numeric-3 and ISO 3166-2.
  - [ISO 3166]((http://en.wikipedia.org/wiki/ISO_3166-2)) country subdivision codes

[**Note:** [HDX is calling these PCodes or p-codes](https://medium.com/@Simon_B_Johnson/how-hxl-is-being-used-at-the-british-red-cross-281c0b632df6#)]

If both a name and coordinates are provided, the coordinates MUST be used over any point derived from the name. For example, if the name is an ADM2 code that code's geo-centroid MUST not be used over the explicitly provided coordinates.

For reasons of localization, [ISO 3166-1 numeric](http://en.wikipedia.org/wiki/ISO_3166-1_numeric) (a.k.a. numeric-3) country codes are used for location identification, rather than the alpha-2 or alpha-3 codes.

[ISO 3166-2] country subdivision codes "are represented as the alpha-2 code for the country, followed by up to three characters." So if a `location` value starts with a numeral it is an 3166-1 value; if it starts with a alpha then it is a 3166-2 value.

### Populations <a name='populations' ></a>
**(The domain term may well be "indicators" but that's an HDX label, not from the epi community.)**

Example sub-populations: `male`/`female`, `<10yo`/`10yo+`, `health_care_workers` (["community healthcare workers" (CHW)](https://twitter.com/HarvardGH/status/748179201262559232), etc. Clearly these names are values and there is a list of know values/tags to use.

There may only be one sub-population. Usually that would be `all` but that is not required to be the case.

Note that HDX uses `population` as well:  
https://github.com/OCHA-DAP/hdxviz-ebola-cases-total/blob/gh-pages/js/ebolaviz-app.js  
$scope.indicators = dataService.getIndicators();  
$scope.selectedIndicator = "population";  
Not sure if that is the same thing.

#### Population indicators<a name='indicators'></a>
**Define indicator**

Indicator is a flat namespace such that anyone can arbitrarily define a new indicator. Nonetheless, the following indicators are pre-defined in this Spec.
- `otss_cases_all`
- `otss_cases_probable`
- `otss_cases_suspected`
- `otss_cases_confirmed`
- `otss_deaths_all`
- `otss_deaths_probable`
- `otss_deaths_suspected`
- `otss_deaths_confirmed`
- `otss_basic_reproductive_number` **TODO: can this really change? Rather, is this a prop of something else?**

The main pre-defined indicators cover cases and deaths, with probability qualifiers: probable, suspected, or confirmed. There are eight permutations (2 x 4) so there are eight different pre-defined indicators for describing this info. `otss_cases_all` is supposed to equal `otss_cases_probable` plus `otss_cases_suspected` plus `otss_cases_confirmed`. Unfortunately that equation does not always hold; this Spec does not require that. Similiarly, `otss_deaths_all` may not equal `otss_deaths_probable` plus `otss_deaths_suspected` plus. `otss_deaths_confirmed`.

`all` is included in the list of predefined indicators because sometime there is not a breakdown into `probable`, `suspected`, `confirmed` with which to apply the equation `all = probable + suspected + confirmed` and furthermore that equation may not even hold true with the provided numbers.

## Serializations
Format is a less formal word for this; the more technical term is serializations or, in the case of REST, representations.

This is the data format for outbreak info that can be read by **Omolumeter**, and any other software which knows how to work with this Spec. These are serializations of the in-memory JavaScript objects defined above.

- Times, dates, and periods are formatted according to the W3C's ISO8601 profile, [NOTE-datetime](http://www.w3.org/TR/NOTE-datetime). Here's an [overview](http://www.cl.cam.ac.uk/~mgk25/iso-time.html).

### JSON<a name='json-serialization'></a>
For the JSON serialization, the names of items in the infoset are lowercased. For example `Timeseries` becomes `"timeseries"` and `Disease name` becomes `disease_name`. 

**TBD: Cannot simply the abstract names be ones that work in JSON, XML, and CSV? Does not [snake_case](https://en.wikipedia.org/wiki/Snake_case) fit the criteria?**

[Generating JSON from Tabular Data on the Web W3C Recommendation 17 December 2015](https://www.w3.org/TR/2015/REC-csv2json-20151217/)

**TODO: define the JSON schema**  
http://en.wikipedia.org/wiki/JSON#Schema_and_Metadata

JSON is JavaScript Object Notation. JSON is the default, de facto format for Web services.

Note that there is a design requirement in V1 of this API that all information be fetchable via a single HTTP Request/Response i.e. the number of HTTP Resources required to acquire the full info set is one. This is to ensure simplicity of deployment if someone wants to just produce a single data file and package it up with **EbolaMapper** for deployment for contexts where there is not permanent Internet connectivity. For example, **EbolaMapper** could be distributed via USB sticks for remote locations without any network connectivity. So, yes, this could be used as a RESTful API interface, and in the case of http://outbreakapis.com served data that is exactly what it is.


#### JSON examples
There are sample OTSS-compliant sample files in the repository in `test/data/otss_examples/` including `ebola_2014_west_africa.json`.

This will fetch all the information about the Ebola outbreak of 2014 for the whole world (e.g. that includes the USA and Spain cases):  
`http://outbreakapis.com/v1/ebola-2014/all-global-data`

This will fetch just the top line numbers i.e. the Metadata and Summary info but not OutbreakTimeline. This is useful for small "ticker" widgets. The JSON is much smaller that `all-global-data`:  
`http://outbreakapis.com/v1/ebola-2014/top-line`



### CSV <a name='csv-serialization'></a>
#### Table of Contents
- [CSV basics](#csv_basics)
- [CSVW](#csv_csvw)
- [HXL](#csv_hxl)
- [Example](#csv_example)

#### CSV basics <a name='csv_basics'></a>
The info needed to model an outbreak is rather simple. CSV is already used in various outbreak modeling software. The core of an OTSS document can be expressed in a single CSV file. But this spec also defines a multi-document serialization which consists of multiple interlinking CSV files. I.e. CSV files that work together with pointers occurring between the CSV files, as is common in database serialization scenarios.

The abstract data model has the concept of sub-populations. Each sub-population is serialized as a separate CSV file. **Why?** Could just have sub_population_id as a column then main data is all in one CSV. At least that has to be an option, such that folks can cram a full-but-simple report into one CSV.

**Notes**
- [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files.
- **TODO** what? cram GeoJSONs into a column? Clearly not the geometries, rather IDs/Names. Maybe just OGC CRS URNs?  
- http://www.convertcsv.com/json-to-csv.htm

#### CSVW <a name='csv_csvw'></a>
CSV for the Web ("CSVW") is the W3C's way of working with CSV files on the web, almost like a simple database schema. Basically, now that the W3C has completed its [CSV on the Web](https://www.w3.org/2013/csvw/wiki/Main_Page) work, that working groups guidelines can simply be applied to the CSV serialization.

Notes:
- [CSVW: geospaptial representation](https://www.w3.org/TR/2016/NOTE-tabular-data-primer-20160225/#geospatial)
- ibid: ["How can you specify a single schema for multiple CSV files?"](https://www.w3.org/TR/2016/NOTE-tabular-data-primer-20160225/#shared-schemas)
- The basic encoding should be to a single CSV. But there should be *optional* alternative, more efficient encodings to multiple CSVs interlinked via HATEOAS file a la CVSW.
- Accoring to the W3C: "These metadata documents should be served from a web server with a media type of application/csvm+json if possible." [CSV on the Web: A Primer](https://www.w3.org/TR/2016/NOTE-tabular-data-primer-20160225/)

CSV does break down at some level of complexity. But with CSVW, a HATEOAS API can be built out where the leaves of the hyperlinked structure are CSV files. CSVW calls for the interlinking and schema defining information to be serialized as JSON. That (JSON in the middle) does qualify as hypermedia, the "H" in HATEOS. SO, that there is your HATEOAS mult-table datastructure for an outbreak time series.

Folks could be given a template in a zip file containing multiple CSV tables and the JSON metadata file. The JSON files can be hand-tweaked (and would possibly remain unchanged after initial creation) and software apps would generate the core CSV data during a data export, which possibly involves multiple CSV files but this spec allows for simply a single CSV file to work.

#### HXL <a name='csv_hxl'></a>
**[HXL is cool but will probably end out not getting used. This section is probably going to be edited out soon]**

Outbreak Time Series Specification maximally leverages [the HXL spec](http://hxlstandard.org/standard/dictionary/), including the idea that column headers should not be data (e.g. year2014, year2015, etc.), as that hinders reusability. 

If the page/blog post has the hashtag #GOMNO #outbreak_time_series then GOMNO can find it via search engines and index the numbers.


The follow tags from [the HXL core schema](https://docs.google.com/spreadsheets/d/1En9FlmM8PrbTWgl3UHPF_MXnJ6ziVZFhBbojSJzBdLI/edit#gid=0) are used in this spec (these same #HXL tags as used in the CSV serialization and in HTML table, the latter being a specific case of XML.):

Cultural region info (country, state, etc.):
- `#country`, `#country_id`
- `#adm1`, `#adm1_id`
- `#adm2`, `#adm2_id`
- `#adm3`, `#adm3_id`
- `#adm4`, `#adm4_id`
- `#adm5`, `#adm5_id`

Geographical region info:
- `#lat_deg`: Latitude
- `#lon_deg`: Longitude

Metadata:
- #crisis, #crisis_id
- #data_lnk	Data origin link
- #report_date
- #to_date
- #from_date
- #period_date (e.g. http://hxlstandard.org/standard/tagging/ Notice Year gets #period_date)

Maybe:
- #status	
- #loc_id	
- #loc #loctype	
- #people_num	
- #people_num

##### New tags
See [HXL hashtag dictionary](http://hxlstandard.org/standard/dictionary/), Section 1.1, Tag Format:
- should start with `#x_`
- should end with
  - (none)	Plain, human-readable text (e.g. a placename).
  - _date	A date or time period (e.g. 2012).
  - _deg	Degrees of latitude or longitude.
  - _id	A code or unique identifier (e.g. a P-code from the Common Operational Datasets).
  - _lnk	A URL (web link).
  - _num	A numeric value.

#### CSV examples <a name='csv_example'></a>
**TBD**

#### HTML <a name='csv_html'></a>
**OR is this XML subsection?**



### XML <a name='xml-serialization'></a>
The XML serialization is actually just a direct translation of the CSVW JSON metadata to XML.
The time series part is still in CSV, only the JSON gets translated to XML.

#### Why XML 
- Having a well defined (yet simple) XML schema and a well-known name for that schema enables namespacing Outbreak Time Series info into, say, Atom feeds. 

"Upcasting" from JSON to XML is pretty straight forward. XML --> JSON is where things can get sticky. So, by focusing on JSON first, XML will be easy, automatic translation of JSON. 

Goals:
- XML for HATEOAS rendering via XSLT. Start from metadata, show whole datastructure. (How is CSV rendered?)
  - Simple use should have option to have all data in one file so no "H" in HATEOS, for simple cases.

Relevant:
- http://www.internetsociety.org/articles/using-json-ietf-protocols
  - watch out for mixed content and metadata (is that indicators?)
- [CSVW Note: Embedding Tabular Metadata in HTML](https://www.w3.org/TR/2016/NOTE-csvw-html-20160225/) (XML-to-HTML converter?)
- https://www.npmjs.org/package/js2xmlparser
- https://www.npmjs.org/package/xml2js

D3.js can read XML. So D3 for both CSV and XML reading:
- http://bl.ocks.org/mbostock/1080941
- https://gist.github.com/lgrammel/2772585

