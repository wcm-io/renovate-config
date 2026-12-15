<img src="https://wcm.io/images/favicon-16@2x.png"/> Central Renovate Configuration
======

Central configuration for [Renovate](https://github.com/renovatebot/renovate).

Presets
-------

* `pin-github-action-digests`: Pins digests of external GitHub actions, but not of the GitHub actions published by wcm.io (`wcm-io-devops/*`), which are referenced by their version tag. Use it instead of `helpers:pinGitHubActionDigests`.
