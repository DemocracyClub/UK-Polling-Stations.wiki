## Data

* Account for any Structural Change Orders
* Import latest AddressBase/ONSPD releases

## Website

### Pre-election
* Set `NEXT_CHARISMATIC_ELECTION_DATES` in https://github.com/DemocracyClub/UK-Polling-Stations/blob/master/polling_stations/settings/constants/elections.py
* Add polling day specific content [example](https://github.com/DemocracyClub/UK-Polling-Stations/commit/7f240b0072ae7ee0ef5bed335073c1de28caee9a)

### Post-election

* Put front end back how it was [example](https://github.com/DemocracyClub/UK-Polling-Stations/pull/2530)
* Set `NEXT_CHARISMATIC_ELECTION_DATES` back to `[]`

## Deployment

When there isn't a scheduled election happening, we run our servers on burstable instances (`t3.size`) to save on hosting costs. In the run-up to a scheduled election, we need to scale up. Nodes in the front-end cluster should be deployed to `c6a.2xlarge` instances (compute-optimised) in the period leading up to an election.
