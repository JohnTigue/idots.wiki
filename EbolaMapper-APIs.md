How to read from any URL which has the right APIs
=================================================
**TBD [issue #3](https://github.com/JohnTigue/EbolaMapper/issues/3)**

- how to add a data URL to the dropdown in the UI
- how to specify as an URL param
- how to use your own data
  - how to format a data feed with the APIs

Formats
=======
This is the data format for outbreak info that **EbolaMapper** can read.

CSV
---
Why? Because folks have already done the work of compiling outbreak data into CSV files.

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files

- [ ] [D3 docs say](https://github.com/mbostock/d3/wiki/CSV)  
The mime type of the request will be "text/csv"  
Well, OK but what about if EbolaMapper.html is passed around by USB stick and loaded via file:// URLs? How do we get around that? Perhaps https://github.com/mbostock/d3/wiki/Requests#d3_text

- [ ] Should probably have one of those optional accessors for typing the data as the datafeed is parsed.

JSON
----
Why?
Not sure yet but this just seems natural. There should be a JSON API/data-struct for outbreak data. This feels like it should be one of the major deliverables...

XML
---
Why? One would expect this format to come out of the WHO data stores but none was found.