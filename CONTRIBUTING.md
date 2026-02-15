# Contributing

Development follows a trunk-based approach, featuring an infinite
development branch and version-encapsulated release branches.

## Development Branch

The `main` branch serves as the ongoing development branch containing the
upcoming release.

## Release Branches

Release branches represent semantic minor versions with an indefinite
number of patch, release, and build updates. For example, the release
branch `1.0` may include versions such as:

- `1.0.2`
- `1.0.1`
- `1.0.0`

## Merge Requests

Each merge request serves as confirmation to transfer ownership to the project
and must meet the following criteria:

- The code is your own intellectual property.
- Neutral content. Free from political bias, for example.
- Pure PHP without exotic extensions.

### Bugfix

Submit merge requests targeting the release branch where the bug occurs.

### Feature

Open an issue to discuss the feature before submitting a merge request
to the `main` branch.