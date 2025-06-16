This page contains the documentation for the .NET Build Action template located at `.github/workflows/nuget-build-push.yml`.

## Usage

To reuse this template in your repository, include the following in an Action file:

```yml
name: Build & Push via Template

on:
  push:
    branches: [main]

jobs:
  call-build-and-push:
    uses: Yellow-Dog-Man/composite-actions-templates/.github/workflows/nuget-build-push.yml@$TAG
    with:
      dotnet_project: myproject
```

See below for available configuration keys. Change `$TAG` at the end of the `uses` inclusion by a tag provided on the main page of this wiki.

## Inputs

| name | required | default | description |
| ---- | -------- | ------- | ----------- |
| `dotnet_version` | false | `9.0.x` | The version of .NET to use. |
| `dotnet_project` | true | none | The .NET project to build. |
| `dotnet_build_path` | false | `**/bin/Release/*.nupkg` | Specifies a path where to find binaries. |
| `nuget_registry_url` | false | `https://nuget.pkg.github.com/Yellow-Dog-Man/index.json` | The NuGet registry URL |

### Secrets

| name | description |
| ---- | ----------- |
| `NUGET_LOGIN_TOKEN` | A push token to authenticate against the NuGet registry. |

## History

- Introduced on 2025-06-16 via `main`