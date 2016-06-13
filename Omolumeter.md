Omolumeter (pronounced OMO·lum·eter) is the main end user experience of this project. It is liberally licensed open source, the code for which is in [this repository](https://github.com/JohnTigue/outbreak_time_series/tree/master/src/apps/omolumeter). The Omolumeter code is deployed at [omolumeter.com](http://omolumeter.com), but can very easily be incorporated into other web sites as all that is required is to host some static files. Please do so and feel free to reach out for help. Contact [John Tigue](mailto:john@tigue.com) via email to discuss this.

In techno-babble: 
>Omolumeter is the proof-of-concept (read: reference implementation of the Spec), front-end, Web browser-based, white-label widgetry (read: [single page apps](http://en.wikipedia.org/wiki/Single-page_application), optionally iframe embeddable) that can parse and visualize outbreak data found on the Web.

## Status
The Omolumeter as deployed at [omolumeter.com](http://omolumeter.com) has the following visualization:
- [Raw CSV table view](http://omolumeter.com/rawdata): 17,000 rows of Ebola data
- [Compiled table view](http://omolumeter.com/timeseries): 17,000 row CSV ==> 258 days of by-country (~30) indicators
- [Epicurves](http://omolumeter.com/epicurves) (cumulative deaths) for 3 worst hit countries

The above are the most basic visualizations. The next visualizations to be added are:
- Static map
- Animated time map

After the above, the Spec (in-development) will have been exercised enough in term of reading from Spec-compliant documents. That will inform the spec. E.g. does the JSON translate into an elegant JavaScript object model (read: JavaScript API), etc. The other dimension that the Spec needs to be exercised is in mapping to existing CSVs via CSVW schema. And surely it will turn out that various CSVs will need to be proxied on omolumeter.com, probably with some data translation (read: limitations of Spec, or simply things the Spec should not do simply because there is a legacy of such having happened). Or, even just having CORS set up such that omolumter.com can be an API server to arbitrary web browser clients with Spec visualizers running in pages hosted on any website on the web.


- Data source comparison view of epicurves


