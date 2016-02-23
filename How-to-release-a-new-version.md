[optional] Update dependencies to latest version and test build process: 

##How to release

1. Update GitHub issue tracker for release. Use clear, obvious language for pull request titles. Modify if necessary.
      * Create a milestone in GitHub for the next version.
      * Assign any remaining open tickets to the milestone you just created (or, if appropriate, assign them to the backlog).
      * Mark the current release milestone as closed.

1. `grunt release`
      * Creates a new release branch from remote master
      * Builds dist
      * Updates the `package.json`, `bower.json`, and markdown files with the version. This will build and run all tests on the `dist` folder (including SauceLabs cross browser testing). You will need `SAUCE_API_KEY.yml`.
      * Adds modified release files. 
      * Commits with version number
      * Adds version tag
      * Pushes to origin `git push origin 3.x`.
      * Publishes tag to Github. The tag commit should exist in the major.x branch.
      * Upload contents of `dist` folder to Fuel CDN server via SFTP: `mv dist x.x.x && scp -i ~/.ssh/fuelcdn -r x.x.x/ [user@domain]:/[id]/fuelux/ && mv x.x.x dist`
      * Pushes 3.x to master if nothing new has been merged in
      * Run `npm publish` using the fuelux profile (contact another maintainer for credentials).

1. Pull the `gh-pages` branch and `bower update` [Fuel UX documentation](http://getfuelux.com/). Commit all updated assets and push to `upstream`.

1. Announce
  * Tweet via @FuelUX account

##Release Notes
[This Ruby gem](https://skywinder.github.io/github-changelog-generator/) may be helpful in writing release notes. 

`github_changelog_generator --no-author --unreleased-only --compare-link`

And you will need to set your [github token](https://github.com/settings/applications) `export CHANGELOG_GITHUB_TOKEN="your-40-digit-github-token"`

Write Github [release notes](https://github.com/exacttarget/fuelux-mctheme/tags) for the tag, using this template:

- Pull Requests within milestone
    - `https://github.com/exacttarget/fuelux-mctheme/issues?q=milestone:x.x.x+is:pr`

(and anything important about this release)

### Release type
Specify if it is a feature, bug fix, or feature _and_ bug fix release.

### New features and improvements

(#ticketnumber and a human-readable description of the pull request, usually the pull request title. If the ticket title doesn't make sense, either edit the ticket directly, or provide an alternative title here. Be sure to include the name of the controls modified at the end in brackets.)

    Deselected and selected events added [tree] #700

###  Bug Fixes

### Upgrade Notes

(anything special that needs to be called out)

Starter release notes:
```
## Feature and bug fix release

### New Features and enhancements

###  Bug Fixes

### Upgrade Notes
```