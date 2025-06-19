This page contains the documentation for the Docker Build Push Action template located at `.github/workflows/docker-build-push.yml`.

A partial version without the `checkout` reference is available at `.github/workflows/docker-build-push-partial.yml`.

## Usage

To reuse this template in your repository, include the following in an Action file:

```yml
name: Build & Push via Template

on:
  push:
    branches: [main]

jobs:
  call-build-and-push:
    uses: Yellow-Dog-Man/composite-actions-templates/.github/workflows/docker-build-push.yml@$TAG
    with:
      image_name: my-org/my-app
      image_tag: ${{ github.sha }}
    secrets:
      LOGIN_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

See below for available configuration keys. Change `$TAG` at the end of the `uses` inclusion by a tag provided on the main page of this wiki.

## Inputs

| name | required | default | description |
| ---- | -------- | ------- | ----------- |
| `image_name` | true | none | Name of the Docker image to build then push. |
| `image_tag` | false | `latest` | Name of the tag you want to be added to the Docker image. |
| `context` | false | `.` | The directory containing the build context to be copied by the Docker daemon. |
| `dockerfile` | false | `Dockerfile` | The path to the Dockerfile file. By default, it should be located at the root of the repository. |
| `docker_registry` | false | `ghcr.io` | The Docker container registry to use. Defaults to GitHub's registry. |

### Secrets

| name | description |
| ---- | ----------- |
| `LOGIN_TOKEN` | A valid auth login token for the registry selected. Recommend to default to `secrets.GITHUB_TOKEN`. |

## History

- Introduced on 2025-06-15 via `main`
- Introduced partial version on 2025/06/19 via `main` 