This is a report prepared by [John Tigue](https://www.linkedin.com/in/johntigue) ahead of [the Africa Open Data Group (AODG) conference call of December 5th, 2014](https://github.com/JohnTigue/EbolaMapper/wiki/Africa-Open-Data-Group#meetup-of-2014-12-05). There is a status report of Tigue's action items from the group's previous meeting. Artifacts of that work are introduced, which include:
- An open data specification for epidemic outbreak time series
- Open source software which can read data conformant to the spec
- A survey of all datasets listed on http://eboladata.org
- A survey of Ebola outbreak visualizations from across the Web  

## Table of contents
- [Introduction](#introduction)
  - [Context](#context)
- [Survey of the Web's ebola 2014 outbreak data and visualizations](#survey)
  - [Individuals of note](#individuals-of-note)
- [Analysis of the situation](#analysis)
- [Next actions](#next-actions)
  - [Call to action](#call-to-action)
- [Further information](#further-info)

## Introduction
The previous meeting of the [[Africa Open Data Group]] was on [November 7th, 2014](http://www.meetup.com/Africa-Open-Data/events/210071892/), during which the Ebola Open Data Jam was reviewed. Tigue went away from that meeting with action items to:
- review the datasets collected during the Jam, which are listed on [the eboladata site](http://eboladata.org)
- code up some visualizations with those datasets

In the process of following through on the above action items, deeper issues became clear as illustrated by the story of open data around the 2014 Ebola Outbreak in West Africa. To address both the above action items and the deeper issues, which are not specific to the current ebola outbreak, the follow two closely related projects have been started since the previous meeting of the group.
- The [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]] is a simple spec for defining Web service APIs and machine readable documents which represent time series of epidemic outbreaks.
- [**EbolaMapper**](https://github.com/JohnTigue/EbolaMapper) is a new open source software project for Web components which can read data conformant to the Outbreak Time Series Specification, and optionally visualize such outbreaks. 

### The context of the report is a wiki <a name='context'></a>
This document is a page in a github.com hosted wiki. Github is **the** Website where programmers share and collaborate on source code. In this case the project is called **EbolaMapper**. The sidebar to the right of this text, entitle **Pages**, list all the pages in this wiki alphabetical by title. 

This document weaves this wiki into a coherent story with many links into the rest of this wiki. This report is short and high level, yet the links quickly lead down into the technical nitty gritty of an open source project.

## Survey of the Web's ebola 2014 outbreak data and visualizations<a name='survey'></a>
The good news is that since our previous meeting, [the Africa Open Data Group Conference Call of November 7th, 2014](http://www.meetup.com/Africa-Open-Data/events/210071892/), the Web's availability of quality ebola outbreak visualizations has increased significantly. See this wiki's [[Gallery of Ebola Visualizations Found Across the Web]] for multiple examples, some of which are highly interactive.

One of my action items from the previous meeting was to review the datasets on http://eboladata.org. See [[Datasets Listed on eboladata.org]] for a high level overview. That page in turn links into some detailed technical analysis of some of the more interesting datasets. The conclusion is a short list which can be found at [[Recommendations for Data to Use in Web Apps]].

My conclusion of the above mentioned analysis is that by mid October Web app usable data was available, in the form of CSV files and [[a smattering of JSON hiding in places|JSON Ebola2014 Data Found on the Web]], yet there is no standard which defines the structure of the data. Representative sources are cataloged in this wiki's page, [[Ebola Outbreak Data on the Web Overview]]. Some examples are worth noting.

1. On [2014-10-16 Hans Rosling tweeted](https://twitter.com/HansRosling/status/522906648638418944), "The UN data on the Ebola epidemic is now freely available on the Internet" (data which seems to be based on one of the [[datasets cataloged by the Ebola Data Jam|Datasets Listed on eboladata.org#ebola-data-jam]] of 2014-10-18, specifically [[Caitlin Rivers' GitHub|Other Coders#caitlin-rivers]], which is very good work.  

2. Currently, [The UN's OCHA ROWCA](http://www.unocha.org/ochain/2010/rowca.html) is updating a quality dataset on [the UN OCHA Humanitarian Data Exchange (HDX)](https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases). (The Ebola Data Jam also [found this dataset](http://eboladata.org/dataset/sub-national-time-series-data-ebola-cases-and-deaths-guinea-liberia-sierra-leone-nigeria-and).) This dataset is getting widely used, for example see [the New York Times' ebola visualization](http://www.nytimes.com/interactive/2014/07/31/world/africa/ebola-virus-outbreak-qa.html). It is assumed that it also drives [the HDX ebola outbreak visualization](https://data.hdx.rwlabs.org/ebola). (It is an open question as to whether or not this dataset is derived from the Rivers dataset.)

3. On 2014-11-12 [[HDX|HDX Repository]] blogged about [[ebola data API experimentation|HDX Repository#apis]]. Although this is not a dataset, this is relevant to point out here because APIs are what are really needed to solve this sort of problem.

Once data was available the count of high quality ebola outbreak visualizations increased, as evidence by [[this wiki's gallery|Gallery of Ebola Visualizations Found Across the Web]]. Yet, Web app-friendly APIs (read: well defined JSON) would improve the situation greatly.

### Individuals of note<a name='individuals-of-note' ></a>
Three people deserve special mention for their excellent work in this area, see [[Other Coders]] for more details.
- Caitlin Rivers has manually collected outbreak time series data and maintained it in a Github repository, which currently gets updated API-grade CSV files roughly daily with 27 people contributing to the repository.
- Simon Johnson has banged out by far the best visualizations to date.
- Luis Capelo has done excellent work at the HDX on the back end repository and their ebola dashboard.

## Analysis<a name='analysis'></a>
In researching this topic it became clear that the core issue is that there is a serious problem with getting outbreak data publicly available and visualized early in an emergency. The heart of the data publishing process for the 2014 Ebola Outbreak in West Africa started out with motivated volunteers manually screen scraping data from Web pages and PDFs. The screen scraping became [somewhat automated](https://github.com/luiscape/who-new-figures-alert) later on but still this is 2014!

The convoluted story of [how usable open data on the ebola outbreak was built up](http://docs.hdx.rwlabs.org/a-new-ebola-crisis-page-built-with-open-data/) should never have happened and must be prevented from reoccurring during future outbreaks. Bravo to the folks who worked on the problem but the situation is completely unacceptable in this day and age.

#### Internet and/or Internot
[GoogleCrisisResponse (@GoogleCR)](https://twitter.com/GoogleCR/status/530750584228691968) on twitter:
>Hongyi Hu: Humanitarian design principles to live by: Usable, Inexpensive, Robust, Portable #iccmnyc

As the 2014 Ebola Outbreak in West Africa has demonstrated, tools need to work in contexts without pervasive Internet connectivity. Considering future outbreaks, West Africa is certainly not the only place where one cannot assume a network connection to global Web servers. 

Further an imagined context does not need to be a pandemic outbreak. It could be a much more localize event. How do we enable a future lone [John Snow](http://www.ph.ucla.edu/epi/snow/mapsbroadstreet.html)? For up-country contexts, how does such a person get the job done where the network is nothing more than, say, some [OPLC laptops](http://one.laptop.org/) connected via USB sticks moving over a [sneakernet](http://en.wikipedia.org/wiki/Sneakernet) serving as the long haul network? 

That can be done rather easily with nothing more exotic than modern Web browsers. Consider [OpenEpi](http://www.openepi.com/Menu/OE_Menu.htm), which along with **EbolaMapper**-type mapping visualization tools could be pretty powerful yet not _require_ a Web server. 

The critical issue is that the low-connectivity design goal has to followed from the beginning. That is certainly not how most tools on the Web work. Yet if the working in low-connectivity is a design goal, then with a properly defined data APIs the same visualization tools can serve one machine alone in the jungle or millions of clients hitting a Web site.

## Next Actions <a name='next-actions' ></a>
As [Rob Baker(@rrbaker)](https://twitter.com/rrbaker) at USAID [tweeted](https://twitter.com/rrbaker/status/530760280448704512):
>A main takeaway from #iccmnyc: stop building closed off, complex shit. Help an org turn their Excel files into APIs.

Once good data can be easily accessed then engagingly interactive visualizations can illustrate an outbreak story. This seems like a perfect situation for open source code reading open data through some simple API. Defining APIs and writing software is what I do in my professional life. So, I have started this open source project with the following goals.

1. Define a simple epidemiological [[Outbreak Time Series Specification]] for use by Web services    
2. Develope open source Web visualizations that engagingly present data read via the Outbreak Dashboard API

Hopefully, the above mentioned spec and software will accelerate the diffusion across the Web of high-quality visualizations of the 2014 Ebola Outbreak and, arguably more valuably, prepare for quickly visualizing future outbreaks. 

These Web page based tools are being designed to work without live Internet access. 

It is a goal of this project to very quickly support the deployment of Ebola 2014 Outbreak visualizations on various Web sites (governmental, NGO, philanthropics, news outlets, and blogs). This will help maintain the current outbreak's visibility in the public's mind.

After validation of this effort is realized by helping the world to visualize the 2014 Ebola Outbreak in West Africa, the tools will be thoroughly documented so that they are at the ready for the next outbreak, global or local.

### Call to action <a name='call-to-action'></a>
So, if this sounds interesting to you please jump in and help with this open source project. All skills, technical or not, can be brought to bear.
- [The To Do List](https://github.com/JohnTigue/EbolaMapper/wiki/To-Do-List) provides an overview of where things are at.  
- [The Issue Tracker](https://github.com/JohnTigue/EbolaMapper/issues) is where to find the nitty-gritty.

## Further information <a name='further-info'></a>
My blog posts on the topic can be found at:  
http://tigue.com/category/ebola/

Most information is in this project's wiki:  
https://github.com/JohnTigue/EbolaMapper/wiki

To contact me, [myLinkedIn profile](https://www.linkedin.com/in/johntigue) has the info.