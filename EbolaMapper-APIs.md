# Configuring EbolaMapper's data feeds
**TBD [issue #3](https://github.com/JohnTigue/EbolaMapper/issues/3)**

- how to add a data URL to the dropdown in the UI
- how to specify as an URL param
- how to use your own data
  - how to format a data feed with the APIs

# Formats
This is the data format for outbreak info that **EbolaMapper** can read.

## CSV
Why? The most important reason is to make it easy for users to deploy. 

Some of the humanitarian folks have already done the work of compiling outbreak data into CSV files. 
CSV is very easy to produce with many end-user tools. So, this is the easiest way for many folks to feed data to **EbolaMapper**. 

The info needed to make outbreak viz is rather simple and CSV suffices. D3.js have CSV consuming capability built-in. 

[D3 assumes](https://github.com/mbostock/d3/wiki/CSV) that CSV data will comply with [IEFT RFC 4180](http://tools.ietf.org/html/rfc4180) Common Format and MIME Type for Comma-Separated Values (CSV) Files.

- [ ] Relevant issue which should be tested via a naive tester trying to deploy **EbolaMapper** [Issue #6](https://github.com/JohnTigue/EbolaMapper/issues/6)

### How to structure the CSV file
**TBD [Issue #7](https://github.com/JohnTigue/EbolaMapper/issues/7)**

## JSON
Why?
Not sure yet but this just seems natural. 
**TBD [Issue #8](https://github.com/JohnTigue/EbolaMapper/issues/8)**

## XML
Why? One would expect this format to come out of the WHO data stores but none was found.