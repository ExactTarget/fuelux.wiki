### Basic steps

Before writing code for a new feature, please [search for issues](https://github.com/ExactTarget/fuelux/issues?state=open) or [create a new one](https://github.com/ExactTarget/fuelux/issues/new) to confirm where your contribution fits into our roadmap.

1. [Fork the Fuel UX repository](https://github.com/ExactTarget/fuelux/fork), clone locally, `npm install`, and make your changes. Please add unit tests for new or changed functionality. Unit tests are found in `/test`.
1. Run `grunt` to lint and unit test your changes. Run `grunt serve` and visit `http://localhost:8000/test/` for information on failing unit tests.
1. [Sync your fork](https://help.github.com/articles/syncing-a-fork/) with the upstream repo.
1. Commit your changes. Please do not commit files within ````/dist````. Rebase and squash into a single commit if it makes sense to. _Please do not commit "WIP", "part 1", "part 2" labeled commits,_ so that we may keep our history clean and meaningful.
1. Push to your forked repo and submit a pull request to master. For help, visit GitHub's [using pull requests](https://help.github.com/articles/using-pull-requests)

See [our style guide](https://github.com/ExactTarget/javascript) for lint errors/warnings). If you are new to git, please review [our git commit conventions](https://github.com/ExactTarget/fuelux/wiki/Fuel-UX-Git-and-GitHub-Conventions)

### Help with squashing git commits

* [Squash Commits with Git](http://davidwalsh.name/squash-commits-git)
* [Interactive Rebasing in WebStorm](http://www.jetbrains.com/webstorm/webhelp/interactive-rebase.html)

### Philosophy for building JavaScript controls

The Bootstrap repository contained an [excellent writeup on the design and thinking](https://github.com/twitter/bootstrap/blob/5df1e2c00a295c45db7fa75dba333dc9464b128c/js/README.md) that went into building Bootstrap controls. Fuel UX follows a similar philosophy.

### Closing issues from pull request merges
[How to close an issue from a pull request](https://help.github.com/articles/closing-issues-via-commit-messages/)