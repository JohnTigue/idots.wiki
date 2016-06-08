This is the home page for information about The Outbreak Time Series Specification. The [[primer|Outbreak Time Series Specification Primer]] is a good place to start learning. Clearly, this is a work in progress...

## Table of Contents
- [Introduction](#introduction)
- [Documents](#documents)
- [Code](#code)
- [Data](#data)

## Introduction
The data model described by The Outbreak Time Series Specification (The Spec) is rather simple and specific. The Spec quantifies **only the population level information** required for rendering spatio-temporal visualizations of epidemics. The data model can be serialized as JSON, CSV, and/or XML but the expected main use will be of the CSV representation combined with JSON metadata as prescribed by [the W3C's CSV for the Web (CSVW)](https://www.w3.org/2013/csvw/wiki/Main_Page).

**[Personally Identifiable Information (PII)](http://en.wikipedia.org/wiki/Personally_identifiable_information) is explicitly out of scope.** The Spec is not intended to address things like line lists nor contact tracing; doing so would involve a much greater level of complexity, technically and politically.

The Spec has been designed to be intentionally simple in order to enable small, quick wins while staying out of any privacy concern quagmires. Yet just this small bit of structure might have a big payoff quickly if the rapid diffusion of this innovation means more eyeballs engagingly being kept conscious of the 2014 Ebola Outbreak in West Africa. Beyond the immediate emergency, it is hoped that the technology can be repurposed for other outbreaks.

## Documents
Relevant documents included the following.
- [[Outbreak Time Series Specification Primer]]: an informal introduction to the Specification. The tutorial is non-normative but it is very informative. This is the place to go to quickly wrap your head around The Spec and the type of thing The Spec enables.
- [[Outbreak Time Series Specification]]: the core document. The Spec is a tightly worded technical document and therefore is intentionally terse. It is not the place to start learning, it is the place where the buck stops.
- [[Outbreak Time Series Specification Requirements]]: the reqs are not as formally written as the Specification but they enumerate features of what a solution to the problem at hand should encompass.

## Code
<a href='http://tigue.com/projects/omolumeter/src/apps/omolumeter/'>Omolumeter</a> is a client web app written in JavaScript which can read and visualize Outbreak Time Series Specification compliant documents.

Various implementations conformant to this specification may make available outbreak time series information in many ways, examples include: as a single CSV file on a USB stick, as XML attachments to blog posts, as XML markup namespaced into an Atom feed (which is actually how a global outbreak monitoring network should be implemented but more on that later), or as a set of HTTP URLs with can be used to fetch the information as JSON. For a recommendation for how to do the latter ("a web service API") case, see [[Outbreak Time Series web Service API Design Recommendations]]. 

`outbreak_time_series_reader` is a JavaScript module which reads all three serializations defined in the Outbreak Time Series Specification. The `outbreak_time_series_reader` module runs in node.js based servers and in web browsers (via browserify), compatible with various popular frameworks, for example AngularJS. See [[outbreak_time_series_reader module]] for details.

## Data
To actually code against a realization of those recommendations, there is a GitHub repository which maintains an example set of HTTP URLs which provide GETable data on the 2014 Ebola Outbreak in West Africa, see [[Ebola 2014 Outbreak in West Africa data]]. Also maintained is a set of CSV files which which provide the same information but which are conformant to this Spec.

The Omolumeter client web-app is focused on reading data according to the Spec, but it also reads existing well-kwown data feeds. For example, the Omolumeter can read [the situation reports from the WHO](  - E.g. [WHO's Ebola data (CSV & JSON)](http://apps.who.int/gho/data/node.ebola-sitrep.quick-downloads?lang=en)
).