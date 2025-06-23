This page contains the documentation for the Generic CMake build located at `.github/workflows/cmake-build.yml`.

## Usage

To reuse this template in your repository, include the following in an Action file:

```yml
name: CMake build

on:
  push:
    branches: [main]

jobs:
  cmake-build:
    uses: Yellow-Dog-Man/composite-actions-templates/.github/workflows/cmake-build.yml@$TAG
```

See below for available configuration keys. Change `$TAG` at the end of the `uses` inclusion by a tag provided on the main page of this wiki.

## Inputs

| name | required | default | description |
| ---- | -------- | ------- | ----------- |
| `cmake_options` | false | none | CMake build options. For instance, `-DOPTION_ENABLE_ALL_APPS=OFF` |
| `artifact_name` | false | none | Name of the artifact to be published at the end. |

### Secrets

This workflow has no secrets.

## History

- Introduced on 2025-06-23 via `main`