# ETL I

## Task - Transfrom json to parquet and convert String column to an array

* load json dataset
* look at the infered schema
* define the schema explicitly
* convert column tags to array of tags using
 * split
 * explode
 * regexp_replace
 * groupBy + collect_list
 * join