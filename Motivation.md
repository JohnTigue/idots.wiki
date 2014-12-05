# Motivation
In researching the 2014 Ebola Outbreak in West Africa situation, the main conclusion of this **EbolaMapper** project is that readily available, liberally licensed open source tools for producing visually engaging outbreak dashboards would help mobilize a response earlier and [maintain public awareness](http://www.theguardian.com/commentisfree/cartoon/2014/oct/06/first-dog-how-to-beat-ebola) for the duration of a crisis.

## Epidemic data for the 2014 Ebola Outbreak in West Africa
In February 2014, the first case reports of the West Africa ebola outbreak surfaced in Guinea, although via retroactive tracking it seems [the outbreak started in December 2013](http://blogs.unicef.org/2014/10/27/ebola-finding-patient-zero/). For months, outbreak numbers had to be manually screen scraped from Web pages and PDF files. Therefore quality reusable data only became [widely available to the public](https://blog.datamarket.com/2014/10/15/ebola-data-on-datamarket/) in mid October 2014. 

What if someone in Guinea could have started engagingly publishing their own data back in February 2014? What if MSF had been able to cheaply and easily deploy compelling visualizations on their Website? Open data, well defined by a simple [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], published simply on the Web and visualized by liberally licensed ([gratis and libre](http://en.wikipedia.org/wiki/Gratis_versus_libre)), pre-built tools would have helped.

## Map data
As the recent financial support contributed by MSF and the Red Cross to [HOT's](http://hot.openstreetmap.org/) recent [MissingMaps.org](http://www.economist.com/news/international/21632520-rich-countries-are-deluged-data-developing-ones-are-suffering-drought) project demonstrates, the need for quality maps needs to be solved proactively for future outbreak and other disaster responses. Clearly, HOT is a successful open source community yet in the venture capital fuled software start-up context such open source projects are actually funded by commercial interests. Now with the added fuel, MissingMaps.org's work will proceed much more quickly. But now ask: what tools will global and local parties use that track an outbreak, using the OSM maps? 

# The vision

Intrigued? Here are some sites which provide evidence that the ideas promoted by this **EbolaMapper** project are easily realizable.

## EbolaMapper project blog
http://tigue.com/

Tigue has recorded the ongoing story of the **EbolaMapper** project in his blog, which also is arguably the best place on the Web for pictures of and links to [[visualizations of the 2014 Ebola 2014 Outbreak in West Africa|Gallery of Ebola Visualizations Found Across the Web]]. Reading through those posts is a great way to see what motivated this project.  

**Aside:** Unintentionally, this [[informal survey of ebola outbreak visualizations|Gallery of Ebola Visualizations Found Across the Web]] is also good way to get an overview of where the various major news outlets stand in terms of their use of visualization talent in 2014. Seemingly, the NYTimes' hiring of [Mike Bostock, a creator of D3.js](https://github.com/mbostock/d3/wiki/Gallery), was a very good move. Second place goes to The Economist, and third to National Geographic. 

## Liberian government's dashboard
[ebolainliberia.org](http://ebolainliberia.org/)  

As the site states:  
>This project commissioned by Liberia's Ministry of Information and Communication seeks to provide a central location for the latest data about the Ebola Epidemic.  

This is the sort of thing that should just come out of the box for future epidemics. Note that [15 professionals](http://ebolainliberia.org/about.html) were involved in producing that site. The goal of this project is for such a team to consist of one amateur in the future.

## Simon Johnson's work
[simonbjohnson.github.io](https://simonbjohnson.github.io/) 

Simon Johnson's ebola visualization work is very good. Note that his gallery is more about getting the code working. Then he let's others run with it and pretty it up for public consumption, as happened in the case of [his Ebola Narrative](http://simonbjohnson.github.io/Ebola-Narrative/) which [Le Temps deployed successfully](http://www.letemps.ch/tout_le_temps/le_temps/infographie/2014/ebola/).

Consider it as evidence that the project's goal (a single amateur being able to easily and freely produced an outbreak dashboard) is achievable. Simon, who is very much not an amateur, nonetheless is essentially cranking out his visualizations solo. 

Note that these type of tools can work without a network connection (for example, [The Ebola Narrative](http://simonbjohnson.github.io/Ebola-Narrative/) has been tested and proven to work when loaded via `file://` URLs of a local hard drive).

Clearly, one D3.js coder (such as Simon) can work wonders once they have high quality data to work with. If such dashboard widgets were made freely available, then in the future a "script kiddie" could put up a dashboard in a few hours, and with standardized APIs the data would be able to be aggregated which leads to all manner of interesting possibilities...