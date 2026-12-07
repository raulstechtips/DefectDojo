# Changelog

## [Unreleased]

### Added

- Add the DefectDojo wrapper chart with CNPG, Redis, production network policies and security checks. Deploy pull request builds to the dev cluster at `dojo.dev.raulstechtips.dev` ([DEVSECOPS-218](https://raulstechtips.atlassian.net/browse/DEVSECOPS-218)).

### Fixed

- Run nginx with the image's group-0 filesystem access while retaining non-root UID 1001 and restricted container settings. This allows its startup script to update `/etc/nginx/nginx.conf` ([DEVSECOPS-218](https://raulstechtips.atlassian.net/browse/DEVSECOPS-218)).
