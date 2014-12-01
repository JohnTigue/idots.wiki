see [[White Label]]

## Configuring EbolaMapper's data source
**TBD [issue #3](https://github.com/JohnTigue/EbolaMapper/issues/3)**  
Perhaps even a default relative file URL so folks can just drop a properly named data file in the same directory as ebolamapper.html and be off and running without even looking in any HTML or JS files.

## Widget congifs
### URL paramaters
- **css=xzy**: CSS file, possibly remote. Say, the widget is hosted on server-a.com but visually is embedded in an iframe on a page on server-b.com (e.g. The Economist has done iframe embedding with their D3 ebola widget). If server-b.com is concerned about the widget having the same styling a the rest of server-b.com then the widget loaded into the iframe via a server-a.com URL can have as an URL param the name of a CSS file on server-b.com. If the widget is iframe embeddedy, no end user would see an nasty long URL with tons of params on it. If long URLs are a concern then use the default CSS URL, or go in and modify the code.

### Data configs
**TBD**  
Config/deploy related information i.e. client things.
- [ ] how to add a data URL to the dropdown in the UI
- [ ] how to specify as an URL param

### Map control
- what part of the world to show
  - globe
  - West Africa
  - specific country(ies)
- panable?
- zoomable?

### UI styling
- icons
- CSS

## Server issues
**TBD**
Notes about configuring HTTP servers such as Content-Type issues.  
- [ ] how to use your own data files and/or Web services.

For APIs see [[Outbreak Time Series Specification Overview]]
