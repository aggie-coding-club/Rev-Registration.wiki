## Deploying to Google App Engine
- Download `gcloud` [here](https://cloud.google.com/sdk/docs/downloads-interactive) if you don't have it
- If you haven't done this before, run `gcloud init`
- `cd autoscheduler`
- `gcloud app deploy`

## Deploying to Google Storage (for static files)

- `export SETTINGS_MODE=static`
- `cd autoscheduler/` (from project root)
- `python manage.py collectstatic` to collect all of the static files
- `cd static/`
- `gsutil -m cp -r . gs://storagebucketname`

## Connecting to Google Cloud SQL (for database)
- If you don't know the database id, go to the [Google Cloud Console](https://console.cloud.google.com/), and on the menu to the left, click "SQL". If you're running your own project, create a PostgreSQL instance. If not, look at the Instance ID for the database.
- `export SETTINGS_MODE=proxy`
- `./cloud_sql_proxy.exe -instances=projectid:us-central1:dbname=tcp:3306`
- You can download the Google Cloud Sql Proxy from [here](https://cloud.google.com/sql/docs/postgres/connect-external-app?hl=en_US#proxy)

## Permissions Stuff

These are mainly for automating the deployments w/ Actions.

Had to add the following permissions to the service account for it to work:
- App Engine Deployer
- Cloud Build Service Account
- Storage Object Admin (Could probs be lower)
- App Engine Service Admin

Had to enable the following API's:
- (Look at PR that we deployed for GCP)