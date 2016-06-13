The goal of this project is to make infectious disease **outbreak data a first-class object-type in a web-native, machine readable fashion.**  For further elaboration of the project goals, see [[Goals]].

This is the start page of the wiki for the **Outbreak Time Series** project, which is housed in this git repository. 

## Table of Contents
- [Introduction](#introduction)
- [Scope](#scope)
- [Status, schedule, and road map](#status)
- [Further information](#further-information)



## Introduction<a name='introduction'></a>
This project has two main deliverables:  

1. A web-friendly, machine-readable data standard for infection disease outbreak time lines
2. Open source software which visualizes such time line data

To further the goal, this project is producing web software which visualizes outbreak data found on the web. The best example of that is the [[Omolumeter]], which is deployed live at http://omolumeter.com.

Additionally, a web site data service is maintained containing [a library of outbreak time series](https://github.com/JohnTigue/outbreak_time_series_data). The Outbreak Time Series Service API is freely usable by web-apps across the web. The data is also maintained in the [outbreak_time_series_data](https://github.com/JohnTigue/outbreak_time_series_data) git repository. The library contains curated/compiled data on various outbreaks. (Note: [git repository changes can be digitally signed](https://ariejan.net/2014/06/04/gpg-sign-your-git-commits/) by, say, governmental organizations, NGOs, etc.)

The curate data is drawn from existing published data found on the web. That data is transformed (if necessary) to comply with the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]]. So, existing data from around the web is cached and cleaned up, with sources credited. Hopefully, eventually the original sources will eventually publish (and sign) their data in a fashion the complies with the Outbreak Time Series Specification.

## Scope<a name='scope'></a>
Together the visualization tools and the data spec can be deployed over non-exotic Web and Internet infrastructure technologies to create a global epidemiological outbreak monitoring network, Internet style without the architectural weakness of a centralized authority so that the network can continue to work in times of extreme crisis.

Note that the scope of the project is intentionally limited to **population level information only**; out of scope are issues like contact tracing, the use of private phone data, or anything that involves "personally identifiable information" (PII), even if such information is anonymized. 

Nor is this project about fulfilling roles such as what [Oxford's SEEG](http://seeg.zoo.ox.ac.uk/who-cc-in-geospatial-disease-modelling) is becoming. SEEG closely collaborates with the WHO and has private agreements with multiple governments to centralize potentially sensitive information. Think of those a backend services; **Outbreak Time Series Spec** is very much an edge-of-network front end, Internet focused effort designed to work even when the is no connection to the global network.

These tools were initially developed during the 2014 Ebola Outbreak in West Africa. As such they are specifically designed to work in situations where connectivity to the Internet is limited or intermittent. This is actually one of the features that sharply differentiates this project from other excellent visualizations tools, which usually require a connection to dynamic Web servers. 

The project has been mindfully designed with an eye for multiple use, that is there is nothing Ebola 2014 specific under the hood although that crisis is what engendered this effort. As such the software will be at the ready for the next outbreak which will happen within three or four year (according to folks who know about such things). Hopefully this will help accelerate the crisis response next time.

### Users
Potential users of **Outbreak Time Series Spec** include:
- [News organizations large and small](http://theconversation.com/a-tale-of-two-epidemics-media-reporting-on-ebola-34803)
- Governments large and small
- NGOs who need highly engaging tools with which to promote their causes
- Local individuals: (this is the one near and dear to my heart) those special individuals on the ground in the heat of things who get things started all by their lonesome. In this context, that would be someone realizing there is trouble afoot and they want to get the word out.

## Status, schedule, and road map <a name='status'></a>
A lot of work has gone into this project but at this time (mid December 2014) actual software development has only recently started. For example, things like mobile apps are only in the planning stage (yet they are simply the packaging up of the "Web Components" via Cordova, so they are almost free corollaries of the main development effort).

Currently (mid December 2014), the main development is on the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], the low level code to read documents conformant to The Spec, trivial HTML visualizations of the data (barebones UI), and a site with Web services to supply the data (Milestone 1). Basic HTML5 offline-able (a poor man's mobile app) D3.js-based visualizations are next (Milestone 2). 

Once fundamental outbreak monitoring is working in Web browsers, sufficient to be comparable to other existing ebola dashboards, the Cordova packaging of the dashboard "Web Components" into mobile apps is next (Milestone 3). At that point in time the the outbreak monitoring network infrastructure will be minimally functional across multiple servers and multiple clients, and the dev build system will wired up such that development can be scaled and wide spread engagement with deploy targets can begin.

Next step would be adding outbreak detection algorithms for monitoring as well as notification machinery, including Atom feeds and email. Twitter integration would follow after that.

For details on the status of work, the kanban is on HuBoard:
https://huboard.com/JohnTigue/outbreak_time_series/

## Further information
A good non-technical summary of how this project started and its status in December 2014 is the [[AODG Report 1 from John Tigue]].

For illustrations of what motivated this project, check out [[Motivation]].

A highly visual [[Gallery of Ebola Visualizations Found Across the Web]] is maintained in this wiki.

To learn more about the Outbreak Time Series Specification, start with the [[Outbreak Time Series Specification Overview]].

If you want to get right to coding against some outbreak data, there is JavaScript code to help in the [[outbreak_time_series_reader module]].

 
### Contributors: coders and epidemiological domain experts
Right now (as of 2016-06-11) an effort has begun to define an [[Indicator Ontology]] so the machine readable mark up can be generated for terms like the following: "all deaths in the last 7 days," or "cumulative suspected cases to date, in children."

Does this sound interesting? Well, get some caffeine and check out the [[To Do List]] for an overview where things are, and aren't. Of course, [the issue tracker](https://github.com/JohnTigue/EbolaMapper/issues) is where the nitty gritty details get hashed out.
<!--
# Uses
- Deploy to your Web site   
**Outbreak Time Series Widgets** is easily [[styled and customized|White Label]].
- Create videographics  
Load it up in full screen, dial in the UI on what you want to discuss, and [[record a screencast|Videographics]] with the help of **Outbreak Time Series Widgets**
- Generate static maps  
**Outbreak Time Series** uses SVG under the hood which means that high quality static images can be created, as either raster or PDF files.
- Fork it  
This project is in the public domain
-->