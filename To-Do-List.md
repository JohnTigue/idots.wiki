## JFT
(**JFT** is for John F. Tigue, that is, me talking to myself)

- [ ] Start moving all this into issue tracking for this project.
- [ ] Add in files for [offlining](http://mislav.uniqpath.com/diveintohtml5/offline.html)

## Data wrangling
See [[Datasets on the Web]] for much more detail.
- [ ] define APIs
- [ ] collect and curate data
  - [ ] ensure open data license
  - [ ] establish machinery for keeping data fresh
 
## Documentation for deployers
These items are roughly sorted such that first is end-user stuff, then deployer needs, then developer.

- [ ] Exporting
How to export maps to
  - screen shots (derp)
  - print to PDF (D3.js's SGV is good for this)
  - print to paper (D3.js's SGV is good for this)

- [ ]  HTML5 offline application instructions
How end-users can instruct a Web browser to make the visualization work off-line. There are lots of situations where **EbolaMapper** could be useful when/where there is not connection to the Internet. This tool has been designed to work in such situations, using nothing but HTML5 tech built into modern Web browsers.
  - http://mislav.uniqpath.com/diveintohtml5/offline.html
  - http://www.html5rocks.com/en/features/offline

- [ ] White label instructions
How to Style via CSS
  - in http://vis.stanford.edu/files/2011-D3-InfoVis.pdf:
    - "Toolkit-specific scenegraph abstractions diminish compatibility and expressiveness: elements cannot be styled using external stylesheets, and graphical effects such as dashed strokes and composite filters may be unusable even if supported natively."
    - So sounds like CSS styling should be powerful

- [ ] Localization
How to localize to a language.
  - [ ] French and English should come out of the box, as proof this work. [JFT: I think these are the 2 biggest written languages in West Africa.]

- [ ] The data APIs
  - [ ] How to read from any URL which has the right APIs
    - how to add a data URL to the dropdown in the UI
    - how to specify as an URL param
  - [ ] use your own data
    - how to format a data feed with the APIs
     
