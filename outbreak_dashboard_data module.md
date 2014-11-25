### Backwards compatibility
#### JSON
`outbreak-dashboard-data` can currently read from a few non Outbreak API JSON feeds of Ebola2014 data that are on the Web. This was only simply to prove the reusability of the JavaScript object model and to hopefully encourage the adoption of the Outbreak API by the three known cases:
- Johnson
- HDX
- ebolainliberia.org

Do not expect that to continue to work moving forward (read: deprecated). For details see [[JSON Ebola2014 Data Found on the Web]].

2014-11-20: until HDX have time series data via an API, still need to deal with keeping [[Outbreak Dashboard API]] data for **EbolaMapper** fresh. See [#9](https://github.com/JohnTigue/EbolaMapper/issues/9) and [#18](https://github.com/JohnTigue/EbolaMapper/issues/18)



#### CSV
`outbreak_dashboard_data` can read the CSV at:
https://github.com/luiscape/hdx-datastorer-ebola-cases/blob/master/data/data.csv
Although this must not be **the one true** because it is not getting updated frequently. So, where is that?

### Examples
var anOutbreak = new Outbreak();
...

## Outbreak JavaScript object model<a name='javascript-object-model'></a>
The JavaScript object model is simply the abstract model realized in JavaScript. There is a one-to-one correspondence between each part of the abstract model and the various object types described here.

A good reason to code against the Outbreak JavaScript interfaces rather than simply slice up the JSON is that the Outbreak library also can read CSV files that contain outbreak APIs. So, if you code up a visualization in a browser folks who know how to export data from a spreadsheet program to CSV will be able to reuse your code without modification.
