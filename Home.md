This is the start page of the wiki for the **EbolaMapper** project. 

## Introduction
The first mental impression **EbolaMapper** makes is that it is a collection of open source Web page widgets (a.k.a. "Web Components"), mobile apps (via Cordova, a.k.a. PhoneGap), and related tools for visualizing epidemiological outbreaks, including the 2014 Ebola Outbreak in West Africa. 

Arguably more important than pretty visualizations, this project also defines the [[Outbreak Time Series Specification|Outbreak Time Series Specification Overview]], a simple spec for expressing outbreak timelines through APIs over the Web, as well as over other network protocols such as email or file systems.

The most distinguishing core feature though is the intended scope of this project which is nothing less than modernizing the global infrastructure for monitoring epidemiological outbreaks, Internet style without the need for a centralized authority. 

**Note** the scope of the project is intentionally limited to populations level information only; out of scope are issues like contact tracing or anything that involves the identity of individuals, even if anonymized.

The project has been mindfully designed with an eye for multiple use, that is there is nothing Ebola 2014 specific under the hood. As such the software will be at the ready for the next outbreak which will happen within three or four year (according to folks who know about such things). Hopefully this will help accelerate the crisis response next time.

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