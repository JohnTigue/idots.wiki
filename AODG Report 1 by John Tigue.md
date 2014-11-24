This report was prepared by [John Tigue](https://www.linkedin.com/in/johntigue) ahead of [the Africa Open Data (AODG) conference call of 2014-12-05](https://github.com/JohnTigue/EbolaMapper/wiki/Africa-Open-Data-Group#meetup-of-2014-12-05).

This document surveys the state of Web visualizations of the 2014 ebola outbreak in West Africa, and the data behind those visualizations. It also serves as an introduction to the **EbolaMapper** open source software and related [[Outbreak API]] I have been working on, the creation of which was motivated by the situation analysis.

This document is a page in a github.com hosted wiki. Github is **the** Website where programmers share and collaborate on source code. In this case the project is called **EbolaMapper**. The sidebar to the right of this text, entitle **Pages**, list all the pages in this wiki alphabetical by title. This document weaves those pages into a coherent story with many links into the rest of this wiki.

## Table of contents
- [Survey of the Web's ebola 2014 outbreak data and visualizations](#survey)
- [Analysis of the situation](#analysis)
- [Next actions](#next-actions)
  - [Define Outbreak API](#api) 
  - [Develop open source visualizations which read via the Outbreak API](#code)
  - [Apply these tools to the current ebola outbreak](#ebola-mapper)
  - [Promote diffusion of the innovation](#diffuse-innovation)
- [Call to action](#call-to-action)
- [Further information](#further-info)

## Survey of the state of affairs<a name='survey'></a>
The good news is that since our previous meeting, [the Africa Open Data conference call of 2014-11-07](http://www.meetup.com/Africa-Open-Data/events/210071892/), the Web's availability of quality ebola outbreak visualizations has increased significantly. See this wiki's [[Gallery of Ebola Visualizations Found Across the Web]] for lots of eye candy, some of which is highly interactive.

One of my action items from the previous meeting was to review the datasets on http://eboladata.org. See [[Datasets Listed on eboladata.org]] for a high level overview. That page in turn links into some detailed technical analysis of some of the more interesting datasets.

My conclusion of the above mentioned analysis is that Web app usable data was widely available by mid 2014-10. Representative sources are cataloged in this wiki's page, [[Ebola Outbreak Data on the Web Overview]]. Some examples are worth noting.

1. On [2014-10-16 Hans Rosling tweeted](https://twitter.com/HansRosling/status/522906648638418944), "The UN data on the Ebola epidemic is now freely available on the Internet" (data which seems to be based on one of the [[datasets cataloged by the Ebola Data Jam|Datasets Listed on eboladata.org#ebola-data-jam]] of 2014-10-18, specifically [[Caitlin Rivers' GitHub|Other Coders#caitlin-rivers]].  

2. Currently, [The UN's OCHA ROWCA](http://www.unocha.org/ochain/2010/rowca.html) is updated a quality dataset on [the UN OCHA Humanitarian Data Exchange (HDX)](https://data.hdx.rwlabs.org/dataset/rowca-ebola-cases). (The Ebola Data Jam also [found this dataset](http://eboladata.org/dataset/sub-national-time-series-data-ebola-cases-and-deaths-guinea-liberia-sierra-leone-nigeria-and).) This dataset is getting widely used, for example see [the New York Times' ebola visualization](http://www.nytimes.com/interactive/2014/07/31/world/africa/ebola-virus-outbreak-qa.html). It is assumed that it also drives [the HDX ebola outbreak visualization](https://data.hdx.rwlabs.org/ebola).

3. On 2014-11-12 [[HDX|HDX Repository]] blogged about [[ebola data API experimentation|HDX Repository#apis]].

Once the data was available high quality ebola outbreak visualizations proliferated, as evidence by [[this wiki's gallery|Gallery of Ebola Visualizations Found Across the Web]]. Web app friendly (read:JSON) APIs would improve the situation greatly.

[[Recommendations for Data to Use in Web Apps]] provides a brief summary of known data useful for purposes of Web development.

Three people deserve special mention for their excellent work in this area, see [[Other Coders]] for more details.
- Caitlin Rivers has manually collected outbreak time series data and maintained it in a Github repository, which currently updates API-grade CSV files roughly daily with 27 people contributing to the repository.
- Simon Johnson has banged out by far the best visualizations to date.
- Luis Capelo has done excellent work at the HDX on the back end repository and their ebola dashboard.

## Analysis<a name='analysis'></a>
In researching this topic it became clear that there is a serious problem with getting outbreak data publicly available and visualized early in an emergency. This seems like a perfect situation for open source code reading open data through some simple APIs. Defining APIs and writing software is what I do in my professional life. So, I have started this outbreak mapping open source project.

 and software repository provide analysis of Web visualizations of the Ebola 2014 outbreak and, in response, software which is hoped will accelerate the diffusion across the Web of high-quality visualizations of the 2014 Ebola Outbreak and, arguably more valuably, prepare for quickly visualizing future outbreaks. 

Surprisingly, the core issue turns out to be data availability. Once good data can be easily accessed then open source code can illustrate an outbreak story with engaging interactive visualizations. This project aims to address this two part problem, mostly in preparation for future infectious disease outbreaks yet validating such work via the current Ebola 2014 Outbreak data, by:
  
1. Defining simple epidemiological [[Outbreak API]] for Web services    
2. Developing open source Web visualizations that engagingly present data read via the Outbreak API

The convoluted story of [how usable open data on the ebola outbreak was built up](http://docs.hdx.rwlabs.org/a-new-ebola-crisis-page-built-with-open-data/) should never have happened and must be prevented from reoccurring during future outbreaks. Bravo to the folks who worked on the problem but the situation is completely unacceptable in this day and age.

Moving forward, it is a goal of this project to very quickly support the deployment of Ebola 2014 Outbreak visualizations on various Websites (news, governmental, NGO, and blogs). Due to the non-pervasive network availability in West African (and in the future, other developing areas in similar situations) these Web page tools have been designed to work without live Internet access. After validation is realized by helping the world to visualize the Ebola 2014 Outbreak, the tools will be thoroughly documented so they are at the ready for the next outbreak, global or local.

Producing and documenting how to use such tools in preparation for whatever infectious disease outbreak next occurs (globally or locally) will be the main deliverable of this project. Those tools will be housed in this repository.

## Next Actions <a name='next-actions' ></a>
### Define Outbreak API <a name='api'></a>
### Develop open source visualizations which read data via the Outbreak API <a name='code'></a>
### Apply these tools to the current ebola outbreak <a name='ebola-mapper' ></a>
### Promote diffusion of the innovation <a name='diffuse-innovation' ></a>
- Work with major news outlets, educating them to what is available.
- Help NGOs and philanthropics deploy **EbolaMapper** widgets
- Package the JavaScript Outbreak library as a node.js module and publish it on npm
- Provide introductory HOWTO instructions for various levels of technical expertise on how to deploy these tools during future outbreaks.





# Motivation
In researching this situation, the main conclusion is that readily available, liberally licensed open source tools for producing visually engaging outbreak dashboards can help mobilize a response earlier.

## Epidemic data
As [Rob Baker(@rrbaker)](https://twitter.com/rrbaker) at USAID [tweeted](https://twitter.com/rrbaker/status/530760280448704512):
>A main takeaway from #iccmnyc: stop building closed off, complex shit. Help an org turn their Excel files into APIs.

The first case reports of the West Africa ebola outbreak were in February 2014 in Guinea, although it seems [it started in December](http://blogs.unicef.org/2014/10/27/ebola-finding-patient-zero/). The WHO released their [outbreak data](https://blog.datamarket.com/2014/10/15/ebola-data-on-datamarket/) in mid October 2014. 

What if someone in Guinea could have started engagingly publishing their own data back in February 2014? What if MSF had been able to cheaply and easily deploy compelling visualizations on their Website? Open data served up via standard [[Outbreak API]] to outbreak visualization tools pre-built and licensed [gratis and libre](http://en.wikipedia.org/wiki/Gratis_versus_libre) would have helped.

## Map data
As the recent financial support contributed by MSF and the Red Cross to [HOT's](http://hot.openstreetmap.org/) recent [MissingMaps.org](http://www.economist.com/news/international/21632520-rich-countries-are-deluged-data-developing-ones-are-suffering-drought) project demonstrates, the need for quality maps needs to be solved proactively for future outbreak and other disaster responses. Clearly, HOT is a successful open source community yet in the software start-up context such projects are actually funded by commercial interests. Now with the added fuel, MissingMaps.org's work will proceed much more quickly. But now ask: what tools will locals use that track an outbreak, using the OSM maps? 

## Internet and/or Internot
[GoogleCrisisResponse (@GoogleCR)](https://twitter.com/GoogleCR/status/530750584228691968) on twitter:
>Hongyi Hu: Humanitarian design principles to live by: Usable, Inexpensive, Robust, Portable #iccmnyc

As the West Africa Ebola 2014 outbreak has demonstrated, tools need to work in contexts where Internet connectivity cannot be assumed.

The context does not need to be a global outbreak. It could be a much more localize event. 
How do we enable the future lone [John Snow's](http://www.ph.ucla.edu/epi/snow/mapsbroadstreet.html) of this world? For up-country developing world contexts, how does such a person get the job done where the network is nothing more than, say, some [OPLC laptops](http://one.laptop.org/) with USB sticks moving over a [sneakernet](http://en.wikipedia.org/wiki/Sneakernet) serving as the long haul network? 

That can be done rather easily with nothing more unusual than modern Web browsers, if the low-connectivity design goal is followed from the beginning.

# See the vision

Intrigued? Here are some sites which provide evidence that the ideas presented in this report are easily realizable.

## This project's blog
[ebolalobe.com](http://ebolalobe.com)  

This project's ongoing story record is arguably the best place on the Web for pictures of and links to Ebola 2014 visualizations. Reading through those posts is a great way to see what motivated this project.  

**Aside:** Unintentionally, this [[informal survey of ebola outbreak visualizations|Gallery of Ebola Visualizations Found Across the Web]] is also good way to get an overview of where the various news outlets stand in terms of their internal visualization talent in 2014. The NYTimes hiring [Mike Bostock, a creator of D3.js](https://github.com/mbostock/d3/wiki/Gallery) was a very good move. A distant second place goes to The Economist, or maybe National Geographic. See this wiki's [[Gallery of Ebola Visualizations Found Across the Web]] page for a collection of sample ebola visualizations.

## Liberian government's dashboard
[ebolainliberia.org](http://ebolainliberia.org/)  

As the site states  
>This project commissioned by Liberia's Ministry of Information and Communication seeks to provide a central location for the latest data about the Ebola Epidemic.  

This is the sort of thing that should just come out of the box for future epidemics. Note that [15 professionals](http://ebolainliberia.org/about.html) were involved in producing that site. The goal of this project is for such a team to consist of one amateur in the future.

## Simon Johnson's work
[simonbjohnson.github.io](https://simonbjohnson.github.io/) 

Simon Johnson's ebola visualization work is very good. Note that his gallery is more about getting the code working. Then he let's others run with it and pretty it up for public consumption, as happened in the case of [his Ebola Narrative](http://simonbjohnson.github.io/Ebola-Narrative/) which [Le Temps deployed successfully](http://www.letemps.ch/tout_le_temps/le_temps/infographie/2014/ebola/).

Consider it as evidence that the project's goal (a single amateur being able to easily and freely produced an outbreak dashboard) is achievable. Simon, who is very much not an amateur, nonetheless is essentially cranking out his visualizations solo. 

Note that these type of tools can work without a network connection (for example, [The Ebola Narrative](http://simonbjohnson.github.io/Ebola-Narrative/) has been tested and proven to work when loaded via file:// URLs of a local hard drive).

Clearly, one D3.js coder (such as Simon) can work wonders once they have high quality data to work with. If such dashboard widgets were made freely available, then in the future a "script kiddie" could put up a dashboard in a few hours.
 
## Call to action <a name='call-to-action'></a>
So, if this sounds interesting to you please jump in and help with this open source project. All skills, technical or not, can be brought to bear.
- [The To Do List](https://github.com/JohnTigue/EbolaMapper/wiki/To-Do-List) provides an overview of where things are at.  
- [The Issue Tracker](https://github.com/JohnTigue/EbolaMapper/issues) is where to find the nitty-gritty.

## Further information <a name='further-info'></a>
My blog posts on the topic can be found at:
http://tigue.com/category/ebola/

Most information is in this project's wiki (of which this page is a member):  
https://github.com/JohnTigue/EbolaMapper/wiki

Feel free to email me at john@tigue.com ("ebola" in the subject line will help me see it)