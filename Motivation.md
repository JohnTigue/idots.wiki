# Motivation
In researching this situation, the main conclusion is that readily available, liberally licensed open source tools for producing visually engaging outbreak dashboards can help mobilize a response earlier.

## Epidemic data

The first case reports of the West Africa ebola outbreak were in February 2014 in Guinea, although it seems [it started in December](http://blogs.unicef.org/2014/10/27/ebola-finding-patient-zero/). The WHO released their [outbreak data](https://blog.datamarket.com/2014/10/15/ebola-data-on-datamarket/) in mid October 2014. 

What if someone in Guinea could have started engagingly publishing their own data back in February 2014? What if MSF had been able to cheaply and easily deploy compelling visualizations on their Website? Open data served up via standard [[Outbreak API]] to outbreak visualization tools pre-built and licensed [gratis and libre](http://en.wikipedia.org/wiki/Gratis_versus_libre) would have helped.

## Map data
As the recent financial support contributed by MSF and the Red Cross to [HOT's](http://hot.openstreetmap.org/) recent [MissingMaps.org](http://www.economist.com/news/international/21632520-rich-countries-are-deluged-data-developing-ones-are-suffering-drought) project demonstrates, the need for quality maps needs to be solved proactively for future outbreak and other disaster responses. Clearly, HOT is a successful open source community yet in the software start-up context such projects are actually funded by commercial interests. Now with the added fuel, MissingMaps.org's work will proceed much more quickly. But now ask: what tools will locals use that track an outbreak, using the OSM maps? 


# See the vision

Intrigued? Here are some sites which provide evidence that the ideas presented in this report are easily realizable.

## Project blog
http://tigue.com/category/ebola/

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
