This is the wiki for EbolaMapper, a Web page widget for visualizing the ebola outbreak. 

# Goal

EbolaMapper is the proof-of-concept, front-end, Web browser-based, white label widget for [single page apps](http://en.wikipedia.org/wiki/Single-page_application) that can read and visualize outbreak data found on the Web. Turns out a major task of [the Ebolalobe project](http://ebolalobe.com) is to define the outbreak data APIs, curate the outbreak data, and the provide/host the data as a Web service. EbolaMapper is initially a tool for validating the data from the Web service.

EbolaMapper is not just supposed to be some lame, minimal proof-of-concept. It is intended to be the very best of its breed. That is to say the global Web game on epidemic visualization needs to be seriously stepped up and EbolaMapper is intended to be the pace car. 

There are many ebola visualization but very, very few that can be considered excellent, and of those none are open source code that reads open data. When EbolaMapper has been deployed on multiple Web sites (white labeled, locally styled, without any credit given to the Ebolalobe project) then this effort can be considered a success. 

The above is the short term goal: help immediately with the ebola outbreak that started in 2014. After that is done, clearly, this project will be retargeted with the goal of leaving in ready the open source tools to help with the next epidemic i.e. this should not be a one-off ebola specific project. 

# Documentation for deployers that needs to be written
- [ ]  How end-users can instruct a Web browser to make the visualization work off-line
- [ ] How to Style via CSS
  - in http://vis.stanford.edu/files/2011-D3-InfoVis.pdf:
    - "Toolkit-specific scenegraph abstractions diminish compatibility and expressiveness: elements cannot be styled using external stylesheets, and graphical effects such as dashed strokes and composite filters may be unusable even if supported natively."
    - So sounds like CSS styling should be powerful
- [ ] How to localize to a language
- [ ] How to use your own data
  - how to add a data URL to the dropdown in the UI
  - how to specify as an URL param
  - how to format a data feed
     
- [ ] How to export maps
  - screen shots
  - print to PDF (D3.js's SGV is good for this)
  - print to paper (D3.js's SGV is good for this)