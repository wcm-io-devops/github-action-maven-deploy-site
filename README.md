<img src="https://wcm.io/images/favicon-16@2x.png"/> github-action-maven-deploy-site
======

Composite GitHub Action that deploys Maven artifacts and Maven site.

Usage example:

```yaml
# Deploy snapshots to Sonatype OSS repository and deploy site to GitHub Pages

name: Deploy

concurrency: ${{ github.workflow }}

on:
  push:
    branches:
      - develop
  workflow_dispatch:

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
      - name: Maven Deploy with Site
        uses: wcm-io-devops/github-action-maven-deploy-site@v1
        with:
          java-version: 21
          maven-executable: ./mvnw
          sonatype-username: ${{ secrets.SONATYPE_USERNAME }}
          sonatype-password: ${{ secrets.SONATYPE_PASSWORD }}
          github-site-site-deploy-email: ${{ secrets.GH_SITE_DEPLOY_EMAIL }}
          github-site-site-deploy-name: ${{ secrets.GH_SITE_DEPLOY_NAME }}
          github-site-site-deploy-username: ${{ secrets.GH_SITE_DEPLOY_USERNAME }}
          github-site-site-deploy-password: ${{ secrets.GH_SITE_DEPLOY_PAT }}
```

For all parameters, see [action.yml](action.yml).

Maven dependencies are cached per OS, architecture, Java version, and hash of POMs, Maven extensions, and `.maven-settings.xml`. If that hash changes, an earlier cache for the same OS, architecture, and Java version can be restored. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

## Maven goals and arguments

The action runs Maven three times (deploy, stage site, publish site). Each call is composed of `maven-args`, `maven-additional-args` and the goals of that step, in this order:

| Input | Purpose |
|-------|---------|
| `maven-args` | Maven command line parameters for all calls, one per line |
| `maven-additional-args` | Additional parameters for all calls, added to the defaults of `maven-args` |
| `maven-deploy-goals` | Goals to deploy the build and generate the site |
| `maven-site-stage-goals` | Goals to stage the site |
| `maven-site-publish-goals` | Goals to publish the staged site |

Setting `maven-args` replaces the whole default list (see [action.yml](action.yml) for the defaults) for all three calls. To only add parameters and keep the defaults, use `maven-additional-args`:

```yaml
with:
  maven-additional-args: |
    -Dfoo=bar
```

The default `maven-args` include `--ignore-transitive-repositories`, which ignores remote repositories introduced by transitive dependencies. This requires Maven 3.9.7 or later. If you override `maven-args`, include the option there to retain this behavior.

### Deprecated inputs

`maven-deploy-args`, `maven-site-stage-args` and `maven-site-publish-args` (goals and parameters in one string) are deprecated. Each one, if set, replaces `maven-args` and the goals input for its own step only, `maven-additional-args` is appended after it, and a warning is logged. To migrate, move the goals to the matching `*-goals` input and the parameters to `maven-args`, one per line.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
