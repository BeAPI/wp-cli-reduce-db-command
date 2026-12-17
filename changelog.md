# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## [Unreleased]
### Added
- Ask for a confirmation in production, skipped with `--yes`. The environment is `WP_ENV` when it is defined (Bedrock), otherwise `wp_get_environment_type()`, which returns `production` by default

### Fixed
- Clean every site of a multisite: revisions, oldest contents, oldest comments and orphans were only removed from the first 100 sites
- Delete the transients of every site: only those of the current site were removed
- Document the `--tables-to-filter` option under its real name (it was documented as `--tables-to-truncate`), and ignore it with a warning when it has no value

## [0.0.9] - 2026-12-16
### Added
- Truncate Complianz data requests (`cmplz_dnsmpd`), which hold the requester's name and e-mail
- Truncate the Sugar Calendar ticketing tables (`sc_attendees`, `sc_orders`, `sc_tickets`). Events, event meta and occurrences are kept

## [0.0.8] - 2026-12-01
### Added
- Truncate the Postmark e-mail log (`postmark_log`), which holds recipients and subjects

## [0.0.7] - 2026-11-19
### Added
- Truncate Gravity Forms draft submissions (`gf_draft_submissions`), the partial entries saved with "Save and Continue"

## [0.0.6] - 2026-11-03
### Added
- Truncate Complianz consent statistics (`cmplz_statistics`)
- Truncate the WP Cerber tables holding personal data: `cerber_acl`, `cerber_blocks`, `cerber_lab`, `cerber_lab_ip`, `cerber_qmem` and `cerber_uss` (user sessions with WordPress session tokens). `cerber_lab_net` is matched by `cerber_lab` too

## [0.0.5] - 2025-02-14
### Changed
- Improve SearchWP, Yoast SEO, WP Rocket & ActionScheduler exclusion
### Added
- New support for PublishPress Future (post-expirator), Rank Math & WordPress Native PHP Sessions

## [0.0.4] - 2025-01-28
### Changed
- Fix issue with all contents removed instead of just keeping the 500 most recent.

## [0.0.3] - 2025-01-17
### Added
- Functionality to retain only the 500 most recent comments for each site.

### Changed
- Use _gmt versions of post_date and comment_date to avoid timezone issues.

## [0.0.2] - 2024-12-16
### Added
- Initial release of the WP-CLI Reduce DB Command.
- Functionality to remove non-essential data: revisions, transients, and orphaned entries.
- Feature to retain only the 500 most recent entries for each content type.
- Support for data removal from multiple plugins.
