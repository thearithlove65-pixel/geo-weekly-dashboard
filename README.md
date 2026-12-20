# GEO Weekly Dashboard

Static, standalone export of the dashboard, deployed with GitHub Pages.

## Data and access

The hosted version runs in standalone admin mode. Uploaded workbook data is
stored in the browser's local storage and is not synchronized between browsers
or devices. Use the same browser profile to continue working with the data.
The passphrase screen is an application-level lock, not server-side
authentication; the site itself is public.

## Deployment

Every push to `main` deploys the site through GitHub Actions. Enable Pages in
the repository settings and select **GitHub Actions** as the build and
deployment source if it is not already enabled.
