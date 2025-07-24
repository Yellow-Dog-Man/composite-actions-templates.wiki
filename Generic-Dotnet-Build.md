This page contains the documentation for the .NET Build Action template located at `.github/workflows/generic-dotnet-build.yml`.

## Usage

To reuse this template in your repository, include the following in an Action file:

```yml
name: .NET Build

on:
  push:
    branches: [main]

jobs:
  dotnet-build:
    uses: Yellow-Dog-Man/composite-actions-templates/.github/workflows/generic-dotnet-build.yml@$TAG
    with:
      dotnet_project: myproject
      artifact_name: ilovebacon
```

See below for available configuration keys. Change `$TAG` at the end of the `uses` inclusion by a tag provided on the main page of this wiki.

## Inputs

| name | required | default | description |
| ---- | -------- | ------- | ----------- |
| `dotnet_version` | false | `9.0.x` | The version of .NET to use. |
| `dotnet_project` | true | none | The .NET project to build. |
| `artifact_name` | true | none | The artifact name to use. |
| `dotnet_build_path` | false | `**/bin/Release/*.dll` | Specifies a path where to find binaries. |
| `dotnet_build_args` | false | none | Additional arguments to pass onto the build command. |
| `restore` | false | `false` | Allows you to run the `dotnet restore` step. |

### Secrets

This workflow has no secrets.

## History

- Introduced on 2025-06-16 via `main`
- Introduced `dotnet_build_args` to template on 2025-07-24 via `main`
- Introduced `restore` to template on 2025-07-24 via `main`