### Basic steps

1. Before writing code for a new feature, we suggest you [search for issues](https://github.com/ExactTarget/fuelux/issues?state=open) or [create a new one](https://github.com/ExactTarget/fuelux/issues/new) to confirm where your contribution fits into our roadmap
1. [Fork the Fuel UX repository](https://github.com/ExactTarget/fuelux/fork)
1. Make your changes
1. Add unit tests for new or changed functionality
    * unit tests live in the `test` directory
1. Run `grunt` to lint and unit test your changes 
    * See [our style guide](https://github.com/ExactTarget/javascript) for lint errors/warnings)
    * Run `grunt server` and visit [http://localhost:8000/test/fuelux.html](http://localhost:8000/test/fuelux.html) to see more information about failing qunit unit tests and/or to visually confirm your unit tests ran and worked.
1. [Sync your fork](https://help.github.com/articles/syncing-a-fork/) with the latest code from Fuel UX, merging as necessary
1. If you are new to git, please review [our git conventions](https://github.com/ExactTarget/fuelux/wiki/Fuel-UX-Git-and-GitHub-Conventions)
1. Commit your changes. *Please do not commit files within the ````dist/```` folder, project maintainers will run builds as needed and push to the master branch*
1. Please use as few commits as possible, rebase and squash into a single commit if it makes sense to
1. Push to your GitHub repo, using --force if you have rebased
1. Submit a pull request to master. For help, see [GitHub help](https://help.github.com/articles/using-pull-requests)
    * New features: If you are planning on making major or significant minor changes, please open an issue for discussion so that project maintainers can mark the issue `approved for work`

### More help with squashing git commits

* [Squash Commits with Git](http://davidwalsh.name/squash-commits-git)
* [Interactive Rebasing in WebStorm](http://www.jetbrains.com/webstorm/webhelp/interactive-rebase.html)

### Philosophy for building JavaScript controls

The Bootstrap repository contained an [excellent writeup on the design and thinking](https://github.com/twitter/bootstrap/blob/5df1e2c00a295c45db7fa75dba333dc9464b128c/js/README.md) that went into building Bootstrap controls. Fuel UX follows a similar philosophy.

### Closing issues from pull request merges
[How to close an issue from a pull request](https://help.github.com/articles/closing-issues-via-commit-messages/)