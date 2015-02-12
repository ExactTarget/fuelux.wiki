[optional] Update dependencies to latest version and test build process: [![devDependency Status](https://david-dm.org/exacttarget/fuelux/dev-status.svg)](https://david-dm.org/exacttarget/fuelux#info=devDependencies)

##How to release

1. Update GitHub issue tracker for release.
      * Create a milestone in GitHub for the next version.
      * Bump any open tickets to the next version.
      * Mark the current release milestone as closed.

1. `git checkout master && git pull origin master`

1. `git checkout 3.x && git pull origin:3.x`

1. `git merge master`

1. `grunt release` or `grunt release --minor`
      * Updates the `package.json` and `bower.json` using semver. This will build the `dist` folder and update version numbers within markdown files. Visually check that `dist` file banners have the new version and commit. You will need `SAUCE_API_KEY.yml`.

1. Check dist files to make sure comment banners have correct release version listed, and that .min files are minified as expected.

1. `git add dist && git add *.md && git add *.json && git commit -m 'release x.x.x'`

1. Upload contents of `dist` folder to Fuel CDN server via FTP.

1. Push to `origin:3.x`.

1. Create tag locally. `git tag -a x.x.x -m 'vx.x.x'`. Publish tag to Github: `git push origin x.x.x`. The tag commit should exist in the major.x branch.

1. Write release notes (see below).

1. Pull the `gh-pages` branch and `bower install` [Fuel UX documentation](http://getfuelux.com/). Commit all updated assets and push to `origin`.

1. Announce
  * Tweet via @FuelUX account

##Release Notes
Write Github [release notes](https://github.com/exacttarget/fuelux-mctheme/tags) for the tag, using this template:

- Pull Requests within milestone
    - `https://github.com/exacttarget/fuelux-mctheme/issues?q=milestone:x.x.x+is:pr`

(and anything important about this release)

### Release type
Specify if it is a feature, bug fix, or feature _and_ bug fix release.

### New features and improvements

(#ticketnumber and a human-readable description of the pull request, usually the pull request title. If the ticket title doesn't make sense, either edit the ticket directly, or provide an alternative title here. Be sure to include the name of the controls modified at the end in brackets.)

    #700 - deselected and selected events added [tree] 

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