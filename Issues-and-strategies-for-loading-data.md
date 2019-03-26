This is intended to be a reference for how to deal with some of the issues that will be encountered when writing import scripts to load data from Local Authorities. 

## Data Quality
Warning|Issue|Strategy|
|------|-----|--------|
||Postcodes for polling stations are in different columns|use <baseclass>InconsistentPostcodesImporter instead.|
|`WARNING: Discarding record:<record> Postcode centroid is outside target local authority:<LA>`| Address discarded due to postcode centroid falling outside of LA.|If the postcode falls across two council districts we don't try to unpick it so this is the correct behaviour. Alternatively if the postcode doesn't line up with the address, addressbase might have a different postcode, you can use this if it appears to be correct.|
||Python Unicode error| Try adding `csv_encoding = "windows-1252"` to file|

## Scripting
|What|How|
|----|---|
|I want to identify a single address|`if record.property_urn.strip().lstrip("0") == "<urn from csv>": <do stuff>` |
|I want all addresses with more than one postcode|`if record.post_code in ["<postcode1>", "<postcode2>", etc]: <do stuff>` NB postcodes should be as they appear in csv. Someties you will need to use a different field.|
<tr><td>Revert Polling Station to postcode georeferencing when grid ref is wrong </td> <td rowspan="3"> `if record.polling_place_id in [id1,id2]:`<br>`    record = record._replace(polling_place_easting="0")`<br>`    record = record._replace(polling_place_northing="0")`</td></tr>
|-|-|

