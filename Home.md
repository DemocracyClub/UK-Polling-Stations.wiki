## 📚 Articles

* [Maintenance Tasks](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Maintenance-tasks)
* [Stats and Feedback](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Stats-and-Feedback)
* [Deployment](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Deployment)
* [Databases](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Databases)
* [Importing Addressbase](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Keeping-addressbase-up-to-date)
* Writing Import Scripts
  * [Handy SQL Statements](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Handy-SQL-statements)
  * [Handy shell commands](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Handy-shell-commands)
  * [Handy Python snippets](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Handy-Python-snippets)
  * [Handy QGIS tips](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Handy-QGIS-tips)
  * [Issues and strategies for loading data](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Issues-and-strategies-for-loading-data)
  * [Parliamentary Elections](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Parliamentary-elections)
  * [Convert MapInfo to SHP](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Convert-MapInfo-to-SHP)
* [Creating API Tokens](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/Creating-API-tokens)

Older articles

* [AddressBase as a canonical base dataset](https://github.com/DemocracyClub/UK-Polling-Stations/wiki/AddressBase-as-a-canonical-base-dataset) - In 2017, we attempted this. It didn't work out. These are the notes we made at the time, but some things have changed since.

## 🌍 Ecosystem

WhereDoIVote relies on or interacts with:

* https://github.com/DemocracyClub/polling_deploy - Deployment scripts for WDIV
* https://github.com/DemocracyClub/wdiv-s3-trigger - Lambda trigger for processing data uploaded via [/uploads](https://wheredoivote.co.uk/uploads/councils/) and performing checks
* https://github.com/wdiv-scrapers/ - Scrapers which harvest polling station data from councils who publish their data via a portal/API.
* https://github.com/wdiv-scrapers/data - Harvested data from councils who publish their data via a portal/API lives here. Import scripts that extend `BaseGitHubImporter` import from here.
* https://github.com/DemocracyClub/uk-geo-utils - Models and import scripts for AddressBase, ONSPD, ONSUD
