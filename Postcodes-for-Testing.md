## Postcodes for Testing

* CF37 5YH - Valid postcode in RCT, but not in the table (it's a business address).
* WC1A 1AA - Throws `KeyError` trying to access `l['wgs84_lon']` (see issue #103).
* CF24 3NY - Was dodgy - ensure we haven't regressed.
* CF42 6NW - Was giving "It's about [blank] miles away or a [blank] minute walk from CF426NW" - ensure we haven't regressed.
* CF15 7RP - RCT: addresses in this postcode map to more than one polling station. Should show `address_select` view.
* CH7 4BR - Denbighshire: addresses in this postcode map to more than one polling station. Should show `address_select` view.
* SA61 1QQ - In a district with 2 stations in it - we don't know which one is the station for this district. Should say "we don't know".
* SA61 1SW - In a district with no stations in it - we don't know where the station is for this district. Should say "we don't know".
* CF10 5AJ - Uses station -> district lookup (also, its the example postcode - this should work!). Should show a polling station.
* TF1 1LZ - Uses district -> station lookup. Should show a polling station.
* S1 2HH - Sheffield: 2 stations serving the same district - we don't know which applies to any particular postcode. Should say "we don't know". As of `3c3026e` this works by coincidence rather than design. Fixed in `d000a2e`.
* GU1 4JB - In a district which maps to a polling station that doesn't exist (Guildford D3). Should say "we don't know". As of `3c3026e` this works by coincidence rather than design. `00491da` fixes this.
* CF42 5HD - RCT: Postcode which maps to a polling station which we don't have a grid reference for. Should show address only - no directions or map.

