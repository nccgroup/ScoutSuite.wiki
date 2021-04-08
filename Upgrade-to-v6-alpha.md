# Upgrade guide to the v6-alpha version

⚠️ This document and the [v6-alpha](https://github.com/nccgroup/ScoutSuite/tree/v6-alpha/ScoutSuite) branch are a WIP. 

## Getting started

1. Install ScoutSuite

Start by install ScoutSuite locally [via Git](https://github.com/nccgroup/ScoutSuite/wiki/Setup#via-git).

2. Change to the v6-alpha branch

```
git checkout v6-alpha
```

## Starting the new server

In the base directory, run the following command:

```
python scout.py PROVIDER --server-only PATH_TO_JSON_REPORT_FILE.json
```

where `PROVIDER` can be `aws`, `azure` or `gcp`. The JSON file is generated when creating a report and is located in the `scoutsuite-report` directory. 

You can now access the new web report at `http://localhost:5000`.

## Starting the new frontend

## FAQ 

## Know issues