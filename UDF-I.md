# User Defined Functions
In this notebook you will solve 2 problems using UDFs.


# Task I
* convert question tags to an array using UDFs


#### Implement UDF:

Hint
* implement python function that splits string on ><
* remove < from the first word
* remove > from the last word

#### Apply the UDF:

# Task II
* For each question see if tags can be matched in the text and find number of matches.

Hint:
* the function should take the message and tags as arguments
* replace '-' in multiwords tags by white space
* use regular expression to find the match
    * you can use re.findall and add the find array to to your result array
    * flatten the result array


#### Try to make this more efficient:

Hint
* you may consider to do the replacement of '-' natively by pyspark native function regexp_replace and use the UDF only to find the matches