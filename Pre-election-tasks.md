## Data
1. Review `misc_fixes` from the last election.
    * Most of them should probably be cleared.
    * Do any of them require follow-up?
    * Add this back in https://github.com/DemocracyClub/polling_deploy/commit/58eac0ae80a3bd5ffd8c337ef452470fea1784ea
2. Import latest AddressBase/ONSUD/ONSPD releases
3. Ensure election regex is correct: https://github.com/DemocracyClub/polling_deploy/blob/c86e880d99f68b2836744c8ebd4d34b985543cd2/packer-vars.json#L4
4. Set `NEXT_CHARISMATIC_ELECTION_DATE` https://github.com/DemocracyClub/polling_deploy/blob/cc5fe609209121fc71cf972f2c7cb5975983de24/webapp_settings/production.py#L66

## Website
1. Add deadline for registering to vote to "You need to be registered in order to vote" card
2. Add date of polling day to "You don't need your poll card to vote" card
3. Add election-specific keywords/info to site meta-data

## Scale up Infrastructure

When there isn't a scheduled election happening, we run our servers on burstable instances (`t3.size`) to save on hosting costs. In the run-up to a scheduled election, we need to scale up:

1. RDS logger instance should live on a `db.m3.large` for a major election (e.g: general election, national referendum, etc). It can probably get away with being on a `db.m3.medium` for smaller elections (local councils, PCCs, etc) but scaling RDS up/down requires downtime so be conservative and plan ahead.
2. Elasticache Redis instance can probably continue to live on a single burstable instance even when there is a major election happening as long as it is only tracking API usage to enforce rate limits. This is untested so monitor it. Also if the usage pattern for Redis changes, review this. It may be applicable to move it to a more powerful instance or a replicated setup.
3. Nodes in the front-end cluster should be deployed to `m5d.large` instances in the period leading up to an election. This is configured in the deploy repo: https://github.com/DemocracyClub/polling_deploy/commit/e8ba2a54652acbf209d94060a9449c13483e8692
4. In the "off-season" we query EveryElection directly for election info. When there is a major scheduled election, each instance hosts its own local mirror - switch over to use the mirrors so that EveryElection doesn't choke out under traffic and ensure the synchronisation job is scheduled: https://github.com/DemocracyClub/polling_deploy/commit/dcc5c89253911856e4895301b8892d140c0cd74f