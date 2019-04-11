# Google Cloud Platform

### There are two ways to run Scout against a GCP Organization or Project.

1.  User Account
    1.  Configure the cloud shell to use the appropriate User Account credentials (`gcloud init` command to use a new
    account or `gcloud config set account <account>` to use an existing account)
    2.  Obtain access credentials to run Scout with: `gcloud auth application-default login`
    3.  Run Scout with the `--user-account` flag
2.  Service Account
    1.  Generate and download service account keys in JSON format
    (refer to <https://cloud.google.com/iam/docs/creating-managing-service-account-keys>)
    2.  Run Scout with the `--service-account` flag while providing the key file path

The following roles can be attached to the member used to run Scout in order to grant necessary permissions:

- `Viewer`
- `Security Reviewer`
- `Stackdriver Account Viewer`