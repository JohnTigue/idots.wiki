This is the start page of the wiki for the **EbolaMapper** project. 

## Table of Contents
- [Introduction](#)
- [Status, schedule, and road map](#status)
- [Orientation](#orientation)
- [Motivation](#motivation)
- [Users](#users)
- [Goals](#goal)
- [How you can help](how-you-can-help)

## Introduction
The first mental impression **EbolaMapper** may make is that it is a collection of open source Web page widgets (a.k.a. "Web Components"), mobile apps (the "Web Components" packaged via Cordova, a.k.a. PhoneGap), and related tools for visualizing epidemiological outbreaks, including the 2014 Ebola Outbreak in West Africa. 

Arguably more important than pretty visualizations, this project also defines the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], a simple spec for expressing outbreak timelines through APIs over the Web, as well as over other network protocols such as email or file systems.

Together the visualization tools and the data spec can be deployed over non-exotic Web and Internet infrastructure technologies to create a global outbreak monitoring network for monitoring epidemiological outbreaks, Internet style without the architectural weakness of a centralized authority such that the network can continue to work in times of extreme crisis.

Note that the scope of the project is intentionally limited to **population level information only**; out of scope are issues like contact tracing, the use of private phone data, or anything that involves "personally identifiable information" (PII), even if such information is anonymized. 

Nor is this project about fulfilling roles such as what [Oxford's SEEG](http://seeg.zoo.ox.ac.uk/who-cc-in-geospatial-disease-modelling) is becoming. SEEG closely collaborates with the WHO and has private agreements with multiple governments to centralize potentially sensitive information. Think of those a backend services; **EbolaMapper** is very much an edge-of-network front end, Internet focused effort designed to work even when the is no connection to the global network.

The project has been mindfully designed with an eye for multiple use, that is there is nothing Ebola 2014 specific under the hood. As such the software will be at the ready for the next outbreak which will happen within three or four year (according to folks who know about such things). Hopefully this will help accelerate the crisis response next time.

## Status, schedule, and road map <a name='status'></a>
A lot of work has gone into this project but at this time (mid December 2014) actual software development has only recently started. For example, things like mobile apps are only in the planning stage (yet they are simply the packaging up of the "Web Components" via Cordova, so they are almost free corollaries of the main development effort).

Currently (mid December 2014), the main development is on the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], the low level code to read documents conformant to The Spec, trivial HTML visualizations of the data (barebones UI), and a site with Web services to supply the data (Milestone 1). Basic HTML5 offline-able (a poor man's mobile app) D3.js-based visualizations are next (Milestone 2). 

**The goal is to have Milestone 2 completed by January 9th, 2015.** Specifically, that means a world class ebola dashboard running on gomno.org, which will also be the site serving [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]] data feeds of the 2014 Ebola Outbreak in West Africa. Additional proof of the architecture will involve having the **EbolaMapper** dashboard white labeled at other sites. 

Once fundamental outbreak monitoring is working in Web browsers, sufficient to be comparable to other existing ebola dashboards, the Cordova packaging of the dashboard "Web Components" into mobile apps is next (Milestone 3). At that point in time the the outbreak monitoring network infrastructure will be minimally functional across multiple servers and multiple clients, and the dev build system will wired up such that development can be scaled and wide spread engagement with deploy targets can begin.

Next step would be adding outbreak detection algorithms for monitoring as well as notification machinery, including Atom feeds and email. Twitter integration would follow after that.

For details on the status of work, the kanban is on HuBoard:
https://huboard.com/JohnTigue/EbolaMapper/

## Orientation 
A good non-technical summary of how this project started and its status in December 2014 is the [[AODG Report 1 from John Tigue]].

A highly visual [[Gallery of Ebola Visualizations Found Across the Web]] is maintained in this wiki.

To learn more about the Outbreak Time Series Specification, start with the [[Outbreak Time Series Specification Overview]].

If you want to get right to coding against some outbreak data, there is JavaScript code to help in the [[outbreak_time_series_reader module]].

If JavaScript is not your thing and you really just want raw data over HTTP, then [GOMNO](http://gomno.org) has data feeds of current and archival outbreaks.
 
<!--
# Uses
- Deploy to your Web site   
**EbolaMapper** is easily [[styled and customized|White Label]].
- Create videographics  
Load it up in full screen, dial in the UI on what you want to discuss, and [[record a screencast|Videographics]] with the help of **EbolaMapper**
- Generate static maps  
**EbolaMapper** uses SVG under the hood which means that high quality static images can be created, as either raster or PDF files.
- Fork it  
This project is in the public domain
-->

## Motivation
For motivational illustrations for what this project is all about check out [[Motivation]].

These tools were initially developed during the 2014 Ebola Outbreak in West Africa. As such they are specifically designed to work in situations where connectivity to the Internet is limited or intermittent. This is actually one of the features that sharply differentiates this project from other excellent visualizations tools, which all require a connection to dynamic Web servers. 

## Users
Potential users of **EbolaMapper** include:
- News organizations large and small
- Governments large and small
- NGOs who need highly engaging tools with which to promote their causes
- Local individuals: (this is the one near and dear to my heart) those special individuals on the ground in the heat of things who get things started all by their lonesome. In this context, that would be someone realizing there is trouble afoot and they want to get the word out.

## Goals
**EbolaMapper** is the proof-of-concept, front-end, Web browser-based, white label widgetry for [single page apps](http://en.wikipedia.org/wiki/Single-page_application) (optionally iframe embeddable) that can read and visualize outbreak data found on the Web.

Turns out a major task of the **EbolaMapper** project is to define the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], curate some outbreak data, and the provide/host the data as a Web service at gomno.org

**EbolaMapper** initially was a tool for validating the data from any Web service conformant with the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]]. It is also intended demonstrate multiple world-class visualizations of ebola outbreak data; it is not just supposed to be some lame, minimal proof-of-concept. It is intended to be the very best of its breed. That is to say the global Web game on epidemic visualization needs to be seriously stepped up and **EbolaMapper** is intended to be the pace car. 

There are many ebola visualization but very, very few that can be considered excellent, and of those none are open source code that reads open data via standard APIs. When **EbolaMapper** has been deployed on multiple Web sites (white labeled, locally styled, without any credit given to this **EbolaMapper** project) then this effort can be considered a success. Further success will be evidenced by a speedier engagement of the world during future outbreaks. i.e. this is not some one-off ebola specific project. (In the parlance of the medical governmental types this is "multi-use".)

A very important goal is to work with news outlets with an eye towards the future. Work with them so that their internal cultures know of the **OutbreakWidgets** and [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]] so that they will know how to get info out earlier next time. In this view, Ebola2014 is just a trial run for future outbreaks, certainly with regard to these tools which came too late. Next time though...

## How you can help
Does this sound interesting? Well, get some caffeine and check out the [[To Do List]] for an overview where things are, and aren't. Of course, [the issue tracker](https://github.com/JohnTigue/EbolaMapper/issues) is where the nitty gritty details get hashed out.