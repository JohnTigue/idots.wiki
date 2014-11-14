This is the data format for outbreak info that **EbolaMapper** can read.

CSV
---
Why? Because folks have already done the work of compiling outbreak data into CSV files.

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files

JSON
----
Why?
Not sure yet but this just seems natural. There should be a JSON API/data-struct for outbreak data. This feels like it should be one of the major deliverables...

XML
---
Why? One would expect this format to come out of the WHO data stores but none was found.