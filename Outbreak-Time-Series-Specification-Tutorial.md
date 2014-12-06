## Mental model
An Outbreak Time Series Specification conformant document can be thought of as a GeoJSON movie, where each frame (read: a GeoJSON object) enumerates the new cases, deaths, etcetera of a single interval of time. 

The top level of the Outbreak Time Series Specification model (besides the metadata) is a time series: a sequence of time_intervals. Each time_interval is GoeJSON object (I am simplifying here but the GeoJSON spec is completely respected, not modified). The GeoJSON spec has an extensibility mechanism build in, the `properties` member -- the contents of which can be any JSON object, including hierarchical information. 

Outbreak Time Series Specification builds on the GeoJSON spec by defining a model for data within the `properties`. Specifically, an array of (sub)-`population`s is the value of `properties`. Each `population` has attributes such as: 
- `cases_all`
- `cases_probable`
- `cases_suspected`
- `cases_confirmed`
- `deaths_all`
- `deaths_probable`
- `deaths_suspected`
- `deaths_confirmed`
- `basic_reproductive_number` 

That's about it. The whole thing is designed to be extremely simple by building maximally on existing standards and specification.

Using that basic model, things like the common bullseye can be derived. Usually the bullseye (two concentric circles) is for weekly reports and it shows the total cases for a `location` as a circle and there is an inner circle for cases in the last 21 days (the 3 most recent time_intervals). This is a nice way of showing whether or not things are heading in the right direction.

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

## CSV
Notice that the JSON serialization has an efficiency build in by have `populations` and `locations` in the metadata. This allows for the main data payload to simply reference populations and locations by index, `populations_index` and `locations_index` respectively, rather than repeat those strings many times in API responses. 

This CSV serialization does not do the above for two reasons.

1. Simply because that is not what is seen in practice.
2. To implement an equivalent to the JSON serialization's `populations_index` and `locations_index` would require more than a single CSV files, which is not desirable given the use case of someone exporting data from a spread sheet to CSV.

