This is the start page for information about The Outbreak Time Series Specification.

If you just want to jump right to the code then, separately, there is a JavaScript module, `outbreak_time_series_reader`, which reads all three serializations defined in the Outbreak Time Series Specification. `outbreak_time_series_reader` runs in node.js based servers and in Web browsers, compatible with various popular frameworks (AngularJS, Meteor, etc.). See [[outbreak_time_series_reader module]] for details.

## Documents
Relevant documents included the following.
- [[Outbreak Time Series Specification Tutorial]]: an informal introduction to the Specification. The tutorial is non-normative but it is very informative. This is the place to go to quickly wrap your head around The Spec and the type of thing The Spec enables.
- [[Outbreak Time Series Specification]]: the core document. The Spec is a tightly worded technical document and therefore is intentionally terse. It is not the place to start learning, it is the place where the buck stops.
- [[Outbreak Time Series Specification Requirements]]: the reqs are not as formally written as the Specification but they enumerate features of what a solution to the problem at hand should encompass.

## Data model
The data model defined by the Specification is very specific and simple: **The Spec quantifies only the population level information required for plotting epidemic curves in time and space visualizations.** It is intentionally simple: small wins first, and stay out of privacy concern quagmires. Yet just this small bit of structure might have a big payoff quickly if the rapid diffusion of this innovation means more eyeballs engagingly being kept aware of the 2014 Ebola Outbreak in West Africa.

It is not intended to address things like contact listing or contact tracing. That is a whole different level of complexity: technically, socially, and politically. 

## Use cases
If this outbreak data syndication and dashboard-enabling work succeeds then maybe other aspects of crisis response can be addressed. But that is so much more complicated. This is quick pick low hanging fruit without complications of privacy issues.

Various implementations conformant to this specification may make available outbreak time series information in many ways, examples include: as XML attachments to blog posts, as a single CSV file on a USB stick, as a set of HTTP URLs with can be used to fetch the information as JSON, or how about the XML markup namespaced into an Atom feed (which is how the global outbreak monitoring network should actually be implemented but more on that later). 

For a recommendation for how to do the latter ("a Web service API") case, see [[Outbreak Time Series Web Service API Design Recommendations]]. To actually code against a realization of those recommendations, there is a GitHub repository which maintains an example set of HTTP URLs which provide GETable data on the 2014 Ebola Outbreak in West Africa, see [[2014 Ebola Outbreak in West Africa data available via Outbreak Time Series Web Service API]]. Also maintained is a set of CSV files which is conformant and provides the same information.

This Outbreak Time Series Specification only covers what was describe above. Mashing this up with other APIs can enable all manner of monitoring tools. For example, the geo location information can be used to mashup with map tiles such as from OpenStreetMaps. 

