## Deploying to Google App Engine

- If you haven't done this before, run `gcloud init`
- `cd autoscheduler`
- `gcloud app deploy`
- Might have to log in / set something first?

## Deploying to Google Storage (for static files)

- `export SETTINGS_MODE=prod`
- `python manage.py collectstatic` to collect all of the static files
- `cd static/`
- `gsutil -m cp -r . gs://bucketautoschedulertest`

## Connecting to Google Cloud SQL (for database)

- `export SETTINGS_MODE=prod`
- `./cloud_sql_proxy.exe -instances=autoschedulertest:us-central1:dbautoschedulertest=tcp:3306`
- You can download the Google Cloud Sql Proxy from [here](https://cloud.google.com/sql/docs/postgres/connect-external-app?hl=en_US#proxy)