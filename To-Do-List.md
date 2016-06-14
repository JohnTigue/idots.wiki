This is a high level summary of what needs to be done. For nitty-gritty details see [the issues tracker](https://github.com/JohnTigue/outbreak_time_series/issues).

If you want to jump in and help then these topics are sorted roughly with the lower intensity and possibly more entertaining tasks listed first.

## Cataloging of outbreak visualizations found on the Web
If you find any interesting visualizations, a gallery is maintained. Please link to them at [[Gallery of Ebola Visualizations Found Across the Web]].

If you have any comments about this the issue is [#4](https://github.com/JohnTigue/EbolaMapper/issues/4).

## Indicator ontology
An effort is underway to define an [[Indicator Ontology]] so the machine readable encodings can be generated for terms such as the following: "all deaths in the last 7 days," or "cumulative suspected cases to date, in children." The Spec needs a vocabulary of domain objects, the domain being infectious disease monitoring.

## Apply these tools to the current ebola outbreak <a name='ebola-mapper' ></a>
If you have D3.js experience, please consider cranking out more beautiful and informative **EbolaMapper** visualizations. Please code against the Outbreak module. It provides a simple model of outbreak data read via the Outbreak API. The real value of the Outbreak module is that it reads both JSON and CSV.

## Outreach
### Work with major news outlets, educating them to what is available.
We need to reach out to various news orgs and show them how easy it is to get an exciting ebola visualization widget on their site.

### Help NGOs and philanthropics deploy **EbolaMapper** widgets
Work with an NGO to deploy a pre-build visualization with the help of the [[Deployment HOWTO]]. The Médecins Sans Frontières (MSF) website (http://www.msf.org/) could be a bit fancier...

## Documentation needed
Documenting how to use such tools in preparation for whatever infectious disease outbreak next occurs (globally or locally) will be a main deliverable of this project. Provide introductory HOWTO instructions for various levels of technical expertise on how to deploy these tools during future outbreaks.

These items are roughly sorted such that first is end-user stuff, then deployer needs, then developer.

- [ ] Exporting
How to export infographics out of **EbolaMapper**. See [[Export from EbolaMapper]]

- [ ] Videographics  
See [[Videographics]] a.k.a. screeencasting a talk while fiddling with EbolaMapper. 

- [ ]  HTML5 offline application instructions  
See [[Offline Mode]]

- [ ] White label instructions  
See [[White Label]]

- [ ] Localization
How to localize to a language. See [[Localization]] page.  

- [ ] The outbreak data API  
See [[Outbreak API]]
     
## Cataloging of data sources
This is much less light fun but is arguably more important. This has proven to be a major time sink. It has also made very clear how important it is to not have this happen in the future. 
See [[Ebola Outbreak Data on the Web Overview]] for much more detail. That's the place to add anything found.