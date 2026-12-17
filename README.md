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
        uses: wcm-io-devops/github-action-maven-deploy-site@v2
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

## Checkout

By default, the action checks out the repository with `actions/checkout`. If the build needs preparation steps before Maven runs, e.g. installing NodeJS dependencies, set `checkout: false` and check out the repository in the workflow before calling the action. A checkout within the action would remove files created by the earlier steps.

```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v7
  - name: Install NodeJS dependencies
    run: npm ci
  - name: Maven Build
    uses: wcm-io-devops/github-action-maven-deploy-site@v2
    with:
      checkout: false
      ...
```

## Maven settings

The central Maven settings for wcm.io builds are installed as `~/.m2/settings.xml` by [github-action-maven-settings](https://github.com/wcm-io-devops/github-action-maven-settings). They configure the repositories (e.g. mirrors of Maven Central) and the server credentials, and apply to nested Maven invocations as well. The `.maven-settings.xml` file in the project repository is only used for local builds, and not by this action. Passing `-s` in `maven-args` or `maven-additional-args` replaces the central settings.

Maven dependencies are cached per OS, architecture, Java version, purpose (`site`), and hash of POMs and Maven extensions. The purpose keeps this cache separate from the caches of the other wcm.io Maven actions (e.g. build and deploy with site), as they use different Maven plugins and only one of them could save a shared cache. If the hash changes, an earlier cache with the same purpose is restored, falling back to any cache for the same OS, architecture, and Java version. Maven Wrapper distributions are cached separately when wrapper properties are present. GitHub Actions cache scope restrictions apply.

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

### Parameters passed via `MAVEN_ARGS`

The parameters in `maven-env-args` control dependency resolution. They are not passed on the command line, but appended to the `MAVEN_ARGS` environment variable (which already contains `-ntp` from `actions/setup-java`). This way, they also apply to nested Maven invocations, e.g. integration tests with maven-invoker or archetype tests. The defaults are:

- `--ignore-transitive-repositories`: ignores remote repositories introduced by transitive dependencies. Requires Maven 3.9.7 or later.
- `-Daether.transport.http.retryHandler.serviceUnavailable=502,503,504`: fails fast on HTTP 429 (Too Many Requests) instead of retrying, as retries only prolong rate limiting by Maven Central. Retries on HTTP 502, 503, 504 and I/O errors are kept.

Setting `maven-env-args` replaces these defaults. Values must not contain spaces, as Maven splits `MAVEN_ARGS` at whitespace.

To only add parameters and keep the defaults, use `maven-additional-env-args`. They are appended to `MAVEN_ARGS` after `maven-env-args`, and apply to nested Maven invocations as well:

```yaml
with:
  maven-additional-env-args: |
    -Dfoo=bar
```

When a workflow run is re-run, `--update-artifacts` is added as well. It forces Maven to re-check artifacts that were cached as missing, e.g. an artifact that was released shortly before and was not yet available on Maven Central in the first attempt. This requires Maven 3.10 or later.

## Migration from v1 to v2

- The Maven settings are no longer read from `.maven-settings.xml` in the project repository, the central Maven settings are used instead (see [Maven settings](#maven-settings)). If the build needs the NodeJS proxy repository, set the environment variable `WCMIO_NODEJS_PROXY: true` in the workflow job.
- The deprecated inputs with goals and parameters in one string are removed:
  - `maven-deploy-args`: move the goals to `maven-deploy-goals` and the parameters to `maven-args`, one per line.
  - `maven-site-stage-args`: move the goals to `maven-site-stage-goals` and the parameters to `maven-args`, one per line.
  - `maven-site-publish-args`: move the goals to `maven-site-publish-goals` and the parameters to `maven-args`, one per line.

## Releasing

Push a stable `vX.Y.Z` tag to release. The floating `vX` and `vX.Y` tags are updated automatically by [github-action-update-version-tags](https://github.com/wcm-io-devops/github-action-update-version-tags).
