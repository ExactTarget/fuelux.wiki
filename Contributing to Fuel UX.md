### Basic steps

1. Before writing code, we suggest you [search for issues](https://github.com/ExactTarget/fuelux/issues?state=open) or [create a new one](https://github.com/ExactTarget/fuelux/issues/new) to confirm where your contribution fits into our roadmap. 
1. Fork the Fuel UX repo [GitHub help](https://help.github.com/articles/fork-a-repo).
1. Make your changes, being sure to add unit tests for new or changed functionality,
1. Run the appropriate grunt tasks lint and test your changes (see the Gruntfile.js for tasks, see [our style guide](https://github.com/ExactTarget/javascript) for lint errors/warnings).
1. Update your fork with the latest code from Fuel UX, merging as necessary.
1. Commit your changes. Please do not commit files within the ````dist/```` folder, but you will still want to run 'grunt' to build the files for any local testing. Project maintainers will run a final build before each release.
1. If your work is not already in a single commit, rebase and squash into a single commit (if possible).
1. Push to your GitHub repo, using --force if you have rebased.
1. Submit a pull request to the latest work-in-progress branch (wip). For help, see [GitHub help](https://help.github.com/articles/using-pull-requests).
    * Bug fixes: If you are adding a bug-fix or patch for version 3.1.0, then the branch you would submit your pull request to would be 3.1.1 (or 3.1.1-wip). Please review [semver.org](http://semver.org/).
    * New features: If you are planning on making major or significant minor changes, please contact the maintainers ([@kevinparkerson](https://github.com/kevinparkerson), [@interactivellama](https://github.com/interactivellama), or [@vernak2539](https://github.com/vernak2539)) and they will help you get the proper working branch created.

### More help with squashing git commits

* [Squash Commits with Git](http://davidwalsh.name/squash-commits-git)
* [Interactive Rebasing in WebStorm](http://www.jetbrains.com/webstorm/webhelp/interactive-rebase.html)

### Philosophy for building JavaScript controls

The Bootstrap repo contained an [excellent writeup on the design and thinking](https://github.com/twitter/bootstrap/blob/5df1e2c00a295c45db7fa75dba333dc9464b128c/js/README.md) that went into building Bootstrap controls. Fuel UX follows a similar philosophy.