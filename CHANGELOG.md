# Changelog

All notable changes to this project will be documented in this file, per [the Keep a Changelog standard](http://keepachangelog.com/).

## [Unreleased]

### Added

- `backup_keep_for` input to set how many days the Live backups are kept before Test is promoted to Live. Default: `30`. Pantheon now rejects manual backups kept longer than 180 days.

## [v1.0.2] - 2024-08-05

### Changed

- Delete `args` from the `runs` section in the `action.yml` file
- Update the `README.md` file to document the inclusion of the Pantheon MU Plugins in the payload/artifact

## [v1.0.1] - 2024-06-13

### Changed

- Remove `mu-plugins/pantheon*` from the `rsync` excludes in order to version control the Pantheon MU-Plugins (#12)

## [v1.0.0] - 2024-04-22

### Added

- Initial action release