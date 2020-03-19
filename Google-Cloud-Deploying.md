## Deploying to Google App Engine

- `cd autoscheduler`
- `gcloud app deploy`
- Might have to log in / set something first?

## Deploying to Google Storage (for static files)

- `python manage.py collectstatic` to collect all of the static files
- `cd static/`
- `gsutil -m cp -r . gs://bucketautoschedulertest`