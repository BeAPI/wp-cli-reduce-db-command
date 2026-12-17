# WP-CLI Reduce DB Command

Optimize your WordPress database size efficiently using WP-CLI.

## Overview

This command-line tool allows you to significantly reduce the size of your WordPress database by:

- **Removing Non-Essential Data**:
  - Deletes revisions
  - Clears transients
  - Removes orphaned entries
- **Content Optimization**:
  - Retains only the 500 most recent contents for each content type
  - Retains only the 500 most recent comments

## Plugin Data Removal

The following plugin data will be purged during optimization:

- **Action Scheduler**
- **Broken Link Checker**
- **Cavalcade**
- **Complianz** (consent statistics and data requests)
- **Contact Form 7**
- **FacetWP**
- **FormidableForms**
- **GDPR Cookie Consent**
- **GravityForms** (entries, form views and draft submissions)
- **Log HTTP Requests**
- **Matomo**
- **Postmark** (e-mail log)
- **PublishPress Future (post-expirator)**
- **Rank Math**
- **Redirection**
- **SearchWP 3.x & 4.x**
- **Stream**
- **Sugar Calendar** (ticketing: attendees, orders, tickets)
- **TA Links**
- **ThirstyAffiliates**
- **WP All Export**
- **WP Cerber** (traffic, logs, access lists, blocked IPs, Cerber Lab IPs, request memory and user sessions)
- **WP Forms**
- **WP Mail Log**
- **WP Mail Logging**
- **WordPress Native PHP Sessions**
- **WP Rocket**
- **WP Security Audit Log**
- **WooCommerce**
- **Yoast SEO**
- **Yop Polls**

## Installing

Installing this package requires WP-CLI v0.23.0 or greater. Update to the latest stable release with `wp cli update`.

To install the package, run:
```
wp package install BeAPI/wp-cli-reduce-db-command
```
To update the package, use:
```
wp package update
```

## Usage

Start database cleanup
```
wp reduce-db
```

On a multisite, every site of the network is cleaned.

Truncate more tables than the default list. Each value matches every table whose name contains it:
```
wp reduce-db --tables-to-filter=my_log,my_stats
```

The command permanently deletes data, so it asks for a confirmation in production. The environment is:

- `WP_ENV` when it is defined (Bedrock);
- otherwise the WordPress environment type, which is `production` when `WP_ENVIRONMENT_TYPE` is not defined.

Use `--yes` to skip the confirmation, for example in a script. Without it and without a terminal, the command stops, deletes nothing and returns exit code 0:
```
wp reduce-db --yes
```

## Credits

Based on https://github.com/BeAPI/wp-cli-light-db-export for the table/plugin list
