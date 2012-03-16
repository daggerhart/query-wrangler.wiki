Template files control the majority of any query's html output. A single QW query will have at least 2 levels of file templates:

* **query-wrapper.php**: Controls the general structure of the query's output, such as header, footer, exposed filters, etc.
* **query-[style].php**: Controls the style wrapper of the query rows.
* **query-[row_style].php**: Controls the style of an individual row.