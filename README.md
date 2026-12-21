# SuperHyperStore WebView APK Template

This template repository is used by the SuperHyperStore Android app to deploy
your own web project as an installable Android WebView APK.

When you deploy from the app, it generates a repository from this template
under your GitHub account and dispatches the `Build SuperHyperStore WebView APK`
workflow with your app name and project URL. The workflow builds a small signed
WebView APK with the Android command line tools and publishes it as a GitHub
Release asset named `superhyperstore-webapk-<slug>.apk`.

- Workflow: `.github/workflows/superhyperstore-webapk.yml`
- Builder script: [`superhypersource/superhyperstore`](https://github.com/superhypersource/superhyperstore/blob/main/scripts/build-webapk.sh)
- Builds run on GitHub Actions in your account (public repositories use free
  standard runners). The APK is signed with an ephemeral preview key, so
  uninstall an older build of the same app before installing a newer one.

You can also trigger a build by hand from the **Actions** tab with
`app_name`, `start_url`, `slug` and an optional `source_repo` input.

To update an app, run the workflow again with the same `slug`. The package
name stays the same and the new release gets a higher version code. Because
each build uses a new signing key, uninstall the old preview install first.
