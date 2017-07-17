## Data
1. Review `misc_fixes` from the last election. Most of them should probably be cleared. Do any of them require follow-up?
2. Import latest AddressBase release on prod server
3. Run scraper to update council contact info

    `python manage.py import_councils`

4. Delete all the old/obsolete data from the previous election(s)

    `python manage.py teardown`

5. Import all the data for the current/upcoming election(s)

    `python manage.py import -r -e 'local.[a-z]+.2017-05-04'`

## Website
1. Add deadline for registering to vote to "You need to be registered in order to vote" card
2. Add date of polling day to "You don't need your poll card to vote" card
3. Add election-specific keywords/info to site meta-data
4. Remove 'archived site' notice (x3)
