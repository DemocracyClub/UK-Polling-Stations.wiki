## Postcodes for Testing

* CF37 5YH - Valid postcode in RCT, but not in the table (it's a business address).
* WC1A 1AA - Throws `PostcodeError`
* CF24 3NY - Was dodgy - ensure we haven't regressed.
* CF42 6NW - Was giving "It's about [blank] miles away or a [blank] minute walk from CF426NW" - ensure we haven't regressed.
* CF15 7RP - RCT: addresses in this postcode map to more than one polling station. Should show `address_select` view.
* CH7 4BR - Denbighshire: addresses in this postcode map to more than one polling station. Should show `address_select` view.
* CF10 5AJ - Uses station -> district lookup (also, its the example postcode - this should work!). Should show a polling station.
* NW3 7JR - Uses district -> station lookup. Should show a polling station.
* EC2R 8AD - relies on polygon lookup instead of district/station codes.
* CF42 5HD - RCT: Postcode which maps to a polling station which we don't have a grid reference for. Should show address only - no directions or map.
* ZE2 9PZ - Centroid of addressbase points with this postcode is in the sea.
* TW14 8ND - Split between Hounslow and Hillingdon
* NP25 3SR - Split between nations 
* WV14 8TU - Split between three councils
* PA31 8PN - Includes a pier outside of council boundaries.
