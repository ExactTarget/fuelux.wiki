## Prerequisites 
It is strongly recommended you do the following prior to actually releasing:
- [ ] Update dependencies to latest version as appropriate
- [ ] Test
    - [ ] `grunt test`
    - [ ] Test on Fuel UX Site
        - [ ] `grunt dist`
        - [ ] copy dist into fuelux-site
        - [ ] `gulp release`
        - [ ] check all known affected controls on dev instance of Fuel UX site on Heroku
- [ ] Read this entire document including [Release Notes Prerequisites](https://github.com/ExactTarget/fuelux/wiki/How-to-release-a-new-version#prerequisites-1). You may need SauceLabs, FuelCDN, NPM, Twitter, Browserstack, Aloha SSO, and TravisCI credentials in order to release.

##How to release

- [ ] 1. Update GitHub issue tracker for release. Use clear, obvious language for pull request titles. Modify if necessary.
      - [ ] 1a. Create a milestone in GitHub for the next version.
      - [ ] 1b. Assign any remaining open tickets to the milestone you just created (or, if appropriate, assign them to the backlog).
      - [ ] 1c. Mark the current release milestone as closed.

- [ ] 2. `grunt release`
    This grunt task:
      * Creates a new release branch from remote master.
      * Builds dist.
      * Updates the `package.json`, `bower.json`, and markdown files with the version. This will build and run all tests on the `dist` folder (including SauceLabs cross browser testing). **You will need `SAUCE_API_KEY.yml`**.
      * Adds modified release files. 
      * Commits with version number.
      * Adds version tag.
      * Pushes to origin (`git push origin 3.x`).
      * Publishes tag to Github. The tag commit should exist in the major.x branch.
      * Upload contents of `dist` folder to Fuel CDN server via SFTP (`mv dist x.x.x && scp -i ~/.ssh/fuelcdn -r x.x.x/ [user@domain]:/[id]/fuelux/ && mv x.x.x dist`).
      * Pushes 3.x to master if nothing new has been merged in.
      * Runs `npm publish` using the fuelux profile (**contact another maintainer for credentials**).
      * (with prompt) Runs Ruby Gem described below for Release Notes.
- [ ] 3. Create Release Notes for release and publish
        ![Draft release, copy/paste output from Ruby Gem, Publish](http://i.imgur.com/WQHN3Y6.gif)
- [ ] 4. Update getfuelux.com
      - [ ] 4a. Checkout the `gh-pages` branch.
      - [ ] 4b. Run `bower update`. 
      - [ ] 4c. Commit
      - [ ] 4d. Push to `upstream`.

- [ ] 5. Update Fuel UX Site
- [ ] 6. [Update MC Theme] (https://github.com/ExactTarget/fuelux-mctheme/wiki/How-to-release-a-new-version)
- [ ] 7. Update Rucksack
- [ ] 8. Update Fusion
- [ ] 9. Announce
      - [ ] 9a. Tweet via @FuelUX account
      - [ ] 9b. Post to Chatter in the Fuel UX Group

##Release Notes

Release notes are generated automagically using [this Ruby gem](https://skywinder.github.io/github-changelog-generator/). 

### Prerequisites
- [ ] Create a [github token](https://github.com/settings/tokens) for the changelog generator
- [ ] Copy `GITHUB_TOKEN.json.tempalte` to `GITHUB_TOKEN.json` (`GITHUB_TOKEN.json` is git ignored)
- [ ] Fill the `token` variable in GITHUB_TOKEN.json with the token you just created.
- [ ] Install Ruby
- [ ] [Install the gem](https://skywinder.github.io/github-changelog-generator/#installation) `[sudo] gem install github_changelog_generator`

### Creating Release Notes

Creating [release notes](https://github.com/exacttarget/fuelux-mctheme/tags) can either be done as part of the release (by saying yes to the prompt) or manually afterwards.

#### During Release
- [ ] Say "yes" when prompted.

#### Manually
- [ ] Run `grunt prompt:generatelogsmanually`

#### Fully Manual
Don't do this. Use the Ruby Gem.

If for some reason you can't use the Ruby Gem, here's the process for doing it manually. But don't do it. Fix your setup so you can use the Ruby Gem.

Steps involved:

- [ ] Pull Requests & Issues closed within milestone
      `https://github.com/exacttarget/fuelux/issues?q=milestone:x.x.x`
    - [ ] Copy/Paste title and link for each issue into appropriate area of template
- [ ] Fill in release description
- [ ] Fill in Release Type
- [ ] Fill in upgrade notes

```
[description of release]

### Release type
[Specify if it is a feature, bug fix, or feature _and_ bug fix release.]

### New features and improvements

(#ticketnumber and a human-readable description of the pull request, usually the pull request title. If the ticket title doesn't make sense, either edit the ticket directly, or provide an alternative title here. Be sure to include the name of the controls modified at the end in brackets.)

    Deselected and selected events added [tree] #700

###  Bug Fixes

### Upgrade Notes

(anything special that needs to be called out)
```

##### Starter release notes for copy/paste:
```
## Feature and bug fix release

### New Features and enhancements

###  Bug Fixes

### Upgrade Notes
```