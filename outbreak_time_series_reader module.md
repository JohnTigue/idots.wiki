`outbreak_time_series_reader`'s main purpose is to read data conforming to the [[Outbreak Time Series API]]. It can read all three serializations defined in that spec. 

`outbreak_time_series_reader` is a JavaScript module which works with:
- Web browsers (stand alone)
- AngularJS
- node.js 

The main reason to use `outbreak_time_series_reader` rather than just directly ripping up the data through [the JSON object](https://es5.github.io/x15.12.html) is that you get an easy to use model of the data that you can dot into yet the data might have come from any 3 of the serializations defined in [[Outbreak Time Series API]]: JSON, XML, and CSV 

(Do not underestimate CSV in this context; the are significant use cases where info is exported from spreadsheets to CSV. So, if you code up an outbreak visualization in a browser primarily for a data-in-JSON context but you code against `outbreak_time_series_reader`, then folks who know how to export data from a spreadsheet program to CSV will be able to reuse your code without modification.)

## Object model<a name='javascript-object-model'></a>
The `outbreak_time_series_reader` JavaScript object model is simply the abstract model of the [[Outbreak Time Series API]] realized in JavaScript. There is a one-to-one correspondence between each part of the abstract model and the various object types described here. There are also conveniences added in, e.g.:

```
aPopulation.deaths.confirmed === aPopulation.attributes( "deathsConfirmed" ).value;
aPopulation.deaths.suspected === aPopulation.attributes( "deathsSuspected" ).value;
```

### Outbreak 
An outbreak has some metadata.
#### 
#### DataAvailable
This is a quick summary of what data attributes where actually found while parsing a Resource.


### Examples
var anOutbreak = require("outbreak_time_series_reader");
...

## Backwards compatibility
`outbreak_time_series_reader` was originally developed during the 2014 Ebola Outbreak in West Africa (Ebola2014). There were a handful of non-compatible JSON structures independently developed. The [[Outbreak Time Series API]] was developed to harmonized them. The main goal was to not have this happen in the future, thereby accelerating the diffusion of outbreak information for future outbreaks. 

### JSON
Nonetheless, in order to work with the existing data feeds (and confirm the Outbreak Time Series API would  cover of the most important use cases), `outbreak_time_series_reader` can read from the pre-existing JSON feed.

`outbreak_time_series_reader` can currently read from a few non Outbreak API JSON feeds of Ebola2014 data that are on the Web. This was only simply to prove the reusability of the JavaScript object model and to hopefully encourage the adoption of the Outbreak API by the three known cases:
- Simon Johnson
- HDX
- ebolainliberia.org

Do not expect that to continue to work moving forward (read: this is deprecated and the functionality will be removed some time in 2015). For details of the above listed ebola data feeds, see [[JSON Ebola2014 Data Found on the Web]].

2014-11-20: until HDX have time series data via an API, still need to deal with keeping [[Outbreak Time Series API]] data for **EbolaMapper** fresh. See [#9](https://github.com/JohnTigue/EbolaMapper/issues/9) and [#18](https://github.com/JohnTigue/EbolaMapper/issues/18)

### CSV
`outbreak_time_series_reader` can read the CSV at:
https://github.com/cmrivers/ebola/

What about:  
https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/data/data.csv
That is not getting updated frequently. So, perhaps not important. That's just one guy versus the Caitlin Rivers' team of 27 updating daily.

