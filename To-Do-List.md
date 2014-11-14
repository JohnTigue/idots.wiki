This is a high level summary of what needs to be done. For nitty-gritty details see [the issues tracker](https://github.com/JohnTigue/EbolaMapper/issues)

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
See [[Offline Mode]]

- [ ] White label instructions  
See [[White Label]]

- [ ] Localization
How to localize to a language.
  - [ ] French and English should come out of the box, as proof this work. [JFT: I think these are the 2 biggest written languages in West Africa.]

- [ ] The data APIs
  - [ ] How to read from any URL which has the right APIs
    - how to add a data URL to the dropdown in the UI
    - how to specify as an URL param
  - [ ] use your own data
    - how to format a data feed with the APIs
     
