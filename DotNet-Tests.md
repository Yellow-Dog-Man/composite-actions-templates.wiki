This page contains the documentation for the .NET Test Action template located at `.github/workflows/generic-dotnet-tests.yml`.

## Usage

To reuse this template in your repository, include the following in an Action file:

```yml
name: .NET Tests

on:
  push:
    branches: [main]

jobs:
  dotnet-tests:
    uses: Yellow-Dog-Man/composite-actions-templates/.github/workflows/generic-dotnet-tests.yml@$TAG
```

See below for available configuration keys. Change `$TAG` at the end of the `uses` inclusion by a tag provided on the main page of this wiki.

## Inputs

| name | required | default | description |
| ---- | -------- | ------- | ----------- |
| `dotnet_version` | false | `9.0.x` | The version of .NET to use. |

### Secrets

This workflow has no secrets.

## History

- Introduced on 2025-07-11 via `main`