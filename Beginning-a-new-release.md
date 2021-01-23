The following process is based on simplified variation of [A successful Git branching model
](https://nvie.com/posts/a-successful-git-branching-model/).


## Development

Most work will be initiated from the `develop` branch (except hotfixes).

When working on a new release, work out of the `develop` branch then check-in completed work to the `master` branch and tag it as follows:

1. Check-in edits - `git commit -a -m "Bumped version number to 1.0.3"`

2. Merge back to master
   1. `git checkout master`
   2. `git merge --no-ff develop`

3. Tag the changes - `git tag -a 1.0.3`



## New Features

When [starting work on a new feature](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-feature-branch), create a new branch from develop for the work to take place. Then follow the steps from link above.

## Additional Resources

* See also [Working on a new release](https://nvie.com/posts/a-successful-git-branching-model/#release-branches)
* See also [Semantic branching model](https://dev-cafe.github.io/branching-model/) 