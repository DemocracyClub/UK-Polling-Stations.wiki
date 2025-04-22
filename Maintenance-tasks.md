## Data

* Review `misc_fixes` from the last election.
    * Most of them should probably be cleared.
    * Do any of them require follow-up?
    * Add this back in https://github.com/DemocracyClub/polling_deploy/commit/58eac0ae80a3bd5ffd8c337ef452470fea1784ea
* Import latest AddressBase/ONSPD releases
* Rebuild lookup table when local authority boundaries change 
* Ensure election regex is correct: https://github.com/DemocracyClub/polling_deploy/blob/c86e880d99f68b2836744c8ebd4d34b985543cd2/packer-vars.json#L4
* Set `NEXT_CHARISMATIC_ELECTION_DATE` https://github.com/DemocracyClub/polling_deploy/blob/cc5fe609209121fc71cf972f2c7cb5975983de24/webapp_settings/production.py#L66

## Website

### Pre-election
* Add deadline for registering to vote to "Register to Vote" card [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/93afda57ed3918aa0c8c5e87054ef8ef99c1613a)
* Add date of polling day to "You don't need your poll card to vote" card [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/81063ebdc8bb5435dc866f8cc81552a36f8c9373#diff-a90340bf3d6505bdd91c3bce1fe2e750)
* Add election-specific keywords/info to site meta-data [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/42d4b9f9fc0faa4a2e2aef252c0cfe907d543a33)
* Add polling day specific content [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/7f240b0072ae7ee0ef5bed335073c1de28caee9a)

### After registration deadline

* Remove "Register to Vote" card until polling day [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/19435a39567be712407e04ddd73f42592992bde1#diff-a90340bf3d6505bdd91c3bce1fe2e750)
* If there are elections in Scotland, switch the councils importer to import council contact details, rather than VJBs [example](https://github.com/DemocracyClub/polling_deploy/commit/193e070a746901e4c0121dbed4b2de7e5cc5aa60)

### Post-election

* Put front end back how it was [example](https://github.com/DemocracyClub/UK-Polling-Stations/pull/2530)
* If there were elections in Scotland, switch the councils importer back to VJBs [example](https://github.com/DemocracyClub/polling_deploy/commit/7db365c5220682793b0ad4fe630bcc858711a982)

Its probably possible to automate some of that based on `NEXT_CHARISMATIC_ELECTION_DATE`

## Deployment

When there isn't a scheduled election happening, we run our servers on burstable instances (`t3.size`) to save on hosting costs. In the run-up to a scheduled election, we need to scale up:

* RDS logger instance should live on a `db.m3.large` for a major election (e.g: general election, national referendum, etc). It can probably get away with being on a `db.m3.medium` for smaller elections (local councils, PCCs, etc) but scaling RDS up/down requires downtime so be conservative and plan ahead.
* Elasticache Redis instance can continue to live on a single burstable instance even when there is a major election happening as long as it is only tracking API usage to enforce rate limits. If the usage pattern for Redis changes, review this.
* Nodes in the front-end cluster should be deployed to `m5d.large` instances in the period leading up to an election. This is configured in the deploy repo: https://github.com/DemocracyClub/polling_deploy/commit/e8ba2a54652acbf209d94060a9449c13483e8692
* In the "off-season" we query EveryElection directly for election info. When there is a major scheduled election, each instance hosts its own local mirror - switch over to use the mirrors so that EveryElection doesn't choke out under traffic and ensure the synchronisation job is scheduled: https://github.com/DemocracyClub/polling_deploy/commit/dcc5c89253911856e4895301b8892d140c0cd74f Switch it back to use `elections.democracyclub.org.uk` some time after polling day.
