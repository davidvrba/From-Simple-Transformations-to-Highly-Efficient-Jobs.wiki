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

#### First let Spark infer the schema:

#### Now define the schema:

#### Convert tags to an array:

Hint
* use split to get an array
* explode the array
* use regexp_replace

#### Save the data:

Hint
* repartition the data to 4 partitions before saving
    * this will create 4 files