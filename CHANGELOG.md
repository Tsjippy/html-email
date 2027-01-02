# Changelog
## [Unreleased] - yyyy-mm-dd

### Added

### Changed

### Fixed

### Updated

## [10.9.4] - 2027-01-02


## [10.9.3] - 2027-01-01


## [10.9.2] - 2027-01-01


## [10.9.0] - 2026-12-31


## [10.8.8] - 2026-12-30


### Changed
- author uri

## [10.8.7] - 2026-12-29


## [10.8.6] - 2026-12-27


## [10.8.5] - 2026-12-07


### Fixed
- handling of large attachments

## [10.8.4] - 2026-11-27


## [10.8.2] - 2026-11-27


## [10.8.1] - 2026-10-04


## [10.8.0] - 2026-10-03


## [10.7.9] - 2026-10-01


## [10.7.8] - 2026-10-01


## [10.7.7] - 2026-09-27


## [10.7.6] - 2026-09-25


## [10.7.5] - 2026-09-25


## [10.7.4] - 2026-09-24


## [10.7.3] - 2026-09-24


## [10.7.2] - 2026-09-23


## [10.7.1] - 2026-09-22


## [10.7.0] - 2026-09-22


### Changed
- js refactor

## [10.6.9] - 2026-09-20


### Changed
- js to modules
- load minification js depending on SCRIPT_DEBUG constant

## [10.6.7] - 2026-09-16


## [10.6.6] - 2026-09-13


### Changed
- removed 'tested up to'

## [10.6.5] - 2026-09-11


## [10.6.4] - 2026-09-10


## [10.6.3] - 2026-09-10


## [10.6.2] - 2026-09-09


## [10.6.1] - 2026-09-03


## [10.6.0] - 2026-09-02


## [10.5.9] - 2026-09-01


## [10.5.8] - 2026-09-01


## [10.5.7] - 2026-08-31


## [10.5.6] - 2026-08-23


## [10.5.5] - 2026-08-23


## [10.5.4] - 2026-08-22


### Changed
- prefixed cache group

## [10.5.3] - 2026-07-15


## [10.5.2] - 2026-07-15


## [10.5.1] - 2026-07-14


### Changed
- styling

### Fixed
- bug when mail attachment is bigger than allowed

## [10.5.0] - 2026-07-14


## [10.4.9] - 2026-07-13


## [10.4.8] - 2026-07-13


## [10.4.7] - 2026-07-12


## [10.4.6] - 2026-07-12


## [10.4.5] - 2026-07-11


## [10.4.4] - 2026-07-11


## [10.4.3] - 2026-07-10


## [10.4.2] - 2026-07-10


## [10.4.1] - 2026-07-10


### Changed
- removed email_stats shortcode

### Fixed
- html e-mail

## [10.4.0] - 2026-07-06


## [10.3.9] - 2026-07-03


### Fixed
- plugin settings key

## [10.3.8] - 2026-07-02


## [10.3.7] - 2026-07-02


### Added
- attribute escaping
- activate shared code function

### Changed
- plugin tested up to 7.0

### Fixed
- missing echo call

## [10.3.6] - 2026-06-26


## [10.3.5] - 2026-06-25


## [10.3.4] - 2026-06-24


## [10.3.3] - 2026-06-23


## [10.3.2] - 2026-06-23


## [10.3.1] - 2026-06-23


## [10.3.0] - 2026-06-23


### Changed
- implemented db cache group by plugin
- implemented db caching

## [10.2.8] - 2026-06-21


### Fixed
- bug when attachments is not an array

## [10.2.7] - 2026-06-20


## [10.2.6] - 2026-06-19


### Changed
- use wp_rand

## [10.2.5] - 2026-06-18


### Changed
- hook and filter name update

### Fixed
- query

## [10.2.4] - 2026-06-15


## [10.2.3] - 2026-06-15


## [10.2.2] - 2026-06-15


## [10.2.1] - 2026-06-15


## [10.2.0] - 2026-06-13


## [10.1.9] - 2026-06-13


### Fixed
- shared code loader

## [10.1.8] - 2026-06-11


### Changed
- prefixed post metas and shortcodes

## [10.1.7] - 2026-06-09


### Added
- shared functionality loader

### Changed
- comply to coding standards
- code layout
- namespaced all constants
- sanitize all posts and get vars

### Fixed
- spacing problem
- foreach error
- space before dot bug

## [10.1.6] - 2026-06-03


### Added
- ech escaping

## [10.1.5] - 2026-06-01


### Changed
- merged hooks.md into readme.md

## [10.1.4] - 2026-05-30


### Changed
- do not store get_plugin_data in global variable

## [10.1.3] - 2026-05-29


### Added
- wp_unslash

## [10.1.2] - 2026-05-27


### Fixed
- empty url bug

## [10.1.1] - 2026-05-26


### Fixed
- siteurl bug

## [10.1.0] - 2026-05-26


### Fixed
- site url bug

## [10.0.9] - 2026-05-24


### Fixed
- empty url bug

## [10.0.8] - 2026-05-15


### Changed
- redirect to non-existing page

## [10.0.6] - 2026-05-14


### Changed
- date( to gmdate(

## [10.0.5] - 2026-05-12


### Changed
- permission callback for rest api

## [10.0.4] - 2026-05-06


### Changed
- changed tsjippy-table class to tsjippy table

## [10.0.3] - 2026-05-05


### Fixed
- admin menu

## [10.0.2] - 2026-05-04


## [10.0.1] - 2026-05-03


### Changed
- removed the redirection at activation as it is done by the share plugin
- use shared github workflows

## [10.0.0] - 2026-05-01


### Added
- trailing slash to pluginpath connstant
- redirection to settings page on plugin activation

### Changed
- implemented wp_get_environment_type(
- module to plugin
- sim prefix to tsjippy prefix
- base namespace to TSJIPPY
- PLUGINCONSTANT value
- exclude .vscode from releases
- updated github workflow versions

### Fixed
- admin menu

## [8.1.4] - 2026-03-05


### Changed
- trim message if needed

## [8.1.3] - 2026-01-12


### Changed
- newlines for greetings

## [8.1.2] - 2025-12-12


### Changed
- removed extra br from greeting

## [8.1.1] - 2025-12-12


### Changed
- allow mail to be sent from local by flywheel

## [8.1.0] - 2025-11-21


### Added
- support for Local

## [8.0.9] - 2025-10-30


### Changed
- use upgrade.php not install-helper.php

## [8.0.8] - 2025-10-13


### Changed
- element names and classes

## [8.0.7] - 2025-03-21


### Changed
- code order

## [8.0.6] - 2025-02-13


### Changed
- module hooks now include module slug

## [8.0.5] - 2024-11-19


### Changed
- removed unanomous functions

## [8.0.4] - 2024-10-17


### Updated
- readme

## [8.0.3] - 2024-10-11


### Fixed
- module menu

## [8.0.2] - 2024-10-11


### Added
- option to turn of e-mail logging

## [8.0.1] - 2024-10-11


### Changed
- hooks
- enqueing of styles and scripts

## [8.0.0] - 2024-10-04
