# Test Sub Page

## Team

Keep this up to date.

* Project owned by EMEA Squad 1.
* Key client stakeholders & roles
* Others e.g. design partner

## Development

### Prerequisites

Please ensure that you have the following development dependencies installed on your machine before continuing:

- [Composer](https://getcomposer.org/) (Version 2+)
- [Docker](https://www.docker.com/products/docker-desktop)(Version 2.1+)
- [Node](https://nodejs.org/en/download/) - If you're using NVM to manage node versions, run `nvm install` to use the correct one, or manually check the required version.

### Getting started

```shell
git clone ...
composer install && npm install
composer run build
composer server start
```

View your local site at [.altis.dev](#).

#### Importing database from staging.

Download a copy of the database from the staging site, extract into project directory.

Note: If staging needs updating to reflect production data, refer to the section  on [_"syncing data from production to staging"_](#syncing-data-from-production-to-staging).

```shell
composer server cli -- db import database.sql
composer server cli -- search-replace example.altis.cloud example.altis.dev --all-tables-with-prefix
composer server cli -- cache flush
wp elasticpress sync --setup --yes
```

### Building Assets

- `npm run build` Build assets

### Linting

- `npm run lint`: Run all checks

## Hosting overview.

Where is this project hosted.

* [Link to hosting dashboard](#)
* [Dev site](#)
* [Staging site](#)
* [Production site](#)

### Deploy instructions

* The dev site is automatically deployed from the `dev` branch.
* The staging site is automatically deployed from the `staging` branch.
* The production is deployed manually deployed from the `main` branch. Do this from the Altis Dashboard.

Add the label `push to development` or `push to staging` to any pull request to automatically open a pull request from that branch against dev/staging easily.

## Workflow

Summary of workflow.

## Other Documentation

### Syncing data from production to staging

It is very important that whenever the data on the staging environment is synced with production, these steps are followed to ensure that no personal identifiable information is retained and production settings related to tracking and syncing of data are deleted.

From Altis dashboard, go to the [data panel for staging site](https://dashboard.altis-dxp.com/i/example/e/example-stag-01/import-export). Click Import from another application and copy data (both database and assets) from production. Then go to the CLI panel and run the following commands:

```shell
# Search/Replace
wp search-replace example.com example-staging.altis.cloud --all-tables-with-prefix --skip-tables=wp_users --report-changed-only
wp search-replace www.example.com example-staging.altis.cloud --all-tables-with-prefix --skip-tables=wp_users --report-changed-only

# Deactivate production only plugins.
wp plugin deactivate prod-only-plugin

# Anoynmize User Data with WP Scrubber.
wp plugin install https://github.com/10up/wp-scrubber/archive/refs/heads/trunk.zip && wp plugin activate wp-scrubber --network
wp scrub users
wp site list --field=url | xargs -n1 -I % wp --url=% scrub comments
wp cache flush --network
rm -r content/plugins/wp-scrubber

# Delete/update production settings
wp option delete hm_gtm_id

# Elasticpress Sync.
wp site list --field=url | xargs -n1 -I % wp elasticpress sync --setup --yes --url=%
```

## Testing Instructions
