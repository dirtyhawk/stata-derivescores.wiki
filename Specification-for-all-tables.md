Tables for classification, crosswalks and the overview share the same csv format:
- encoding: UTF-8
- one record per line
- delimiter/separator: , (comma)
- all text cells (strings) have quotes (even if they do not contain a comma)
- the columns can be arranged in any order
- not yet decided: how to escape quotes within text

With these specifications the tables are nicely [rendered in GitHub](https://help.github.com/articles/rendering-csv-and-tsv-data/) (if not too large) and easy to produce and process.
