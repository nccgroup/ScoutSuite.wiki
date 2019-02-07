# Introduction

In addition to supporting custom rules and custom rulesets, Scout Suite enables users to flag certain resources as exceptions. For example, you may want to mark the S3 bucket that receives S3 access logs as an exception to the rule flagging S3 buckets for which access logs has not been enabled. This wiki page illustrates how one may generate a list of exceptions and use it when running the Scout Suite analysis.

# Step 1: Creation of a list of exceptions

# Step 2: Run Scout Suite with a list of exceptions

In order to update the Scout Suite report, you will need to re-run Scout Suite. Because all the configuration has been fetched already, there is no need to re-do all the API calls. A local run may be performed with the following command:

```
$ Scout Suite --profile <profile-name> --local --exceptions ~/Downloads/myexceptions.json --no-browser
```

The `--no-browser` option means that Scout Suite will not open the report in a new browser window, this is optional. If you choose to do so, you then need to refresh the Scout Suite report in your browser. After clicking on the link to view the IAM dashboard, you will be able to confirm that the list of exceptions has been taken in account.

Note that, from here, if you choose to generate a new list of exception. The list of exceptions that you will generate will include the exceptions used during the last run, as well as the exceptions just set in the UI.