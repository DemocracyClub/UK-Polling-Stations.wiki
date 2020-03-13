# Setting up the database to write import scripts

This is necessary for anyone writing import scripts, as opposed to working on the API or front end. There are various licencing requirements to use addressbase so we can only make it available to those working on importing this data.

These commands will delete the old tables, so if you need to update things when a new dataset comes out you can generally just run the command. 

## Download addressbase

Get a copy of addressbase that has been 'cleaned' and call it 'addressbase_cleaned'. You can use an s3 browser or:
`$ AWS_PROFILE=<your-dem-club-profile> aws s3 cp s3 s3://<bucket-name>/addressbase/<most-recently-cleaned>.csv path/on/your/machine/addressbase_cleaned.csv`
Append `--dryrun` to see what will happen.

## Import addressbase

This assumes you've completed the set up described in the readme (tl;dr: setup a venv, install python dependencies, make a postgis db, import ONSPD and councils).

To import the addresses run:

`$ python manage.py import_cleaned_addresses path/to/dir/containing/the/csv/`

NB path should be to a directory which contains a csv called `addressbase_cleaned.csv`

## Create a uprn to council lookup table

This is a two step process where we create a lookup based on a spatial join between addressbase and councils, dump it to a csv, and then import that csv as a table. We create a new lookup table because updating every row in addressbase with a gss code is really slow.

* Create a csv:
  `$ python manage.py create_uprn_council_lookup`
  - You can add a path to where the csv will be created but you don't need to. It will create a file `uprn-to-councils.csv` by default.
* Import the csv:
  `$ python manage.py import_uprn_council_lookup uprn-to-councils.csv`
  - If you wrote the csv somewhere else (eg `/tmp`) then amend the path.
* Delete the uprn-to-councils.csv

## Create the blacklist

* Run `$ python manage.py create_blacklist`

# Updating from a new addressbase release.

* Download a new version of Addressbase Plus from the Ordnance Survey website.
* Inside your UK Polling Stations virtual env run `python manage.py clean_addressbase_plus folder/with/addressbase/csvs/`. This will create a file called `addressbase_cleaned.csv` in the same folder. 
* You can now follow the steps **Import addressbase** and **Create a uprn to council lookup table** above to update your dev copy.

To make this available for building new images:
* Rename this to something of the form `ABFLGB_CSV_2020-01-22_cleaned.csv` and upload it to s3://pollingstations-packer-assets/addressbase/.


