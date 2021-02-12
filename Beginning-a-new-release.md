The following process is based on simplified variation of [A successful Git branching model
](https://nvie.com/posts/a-successful-git-branching-model/).


## Development

Most work will be initiated from the `develop` branch (except hotfixes).

When working on a new release, work out of the `develop` branch then check-in completed work to the `main` branch and tag it as follows:

1. Checkout - `git checkout main`

2. Merge changes - `git merge --no-ff -m "Bumped version number to 1.0.3" develop`

3. Tag the changes - `git tag -a v1.0.3 -m "my version 1.0.3"`



## New Features

When [starting work on a new feature](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-feature-branch), create a new branch from develop for the work to take place. Then follow the steps from link above.

1. Create new branch from develop - `git checkout -b myFeature develop`

2. `git commit -am "Your message"`

3. git checkout develop

4. git merge --no-ff myFeature



## Additional Resources

* See also [Working on a new release](https://nvie.com/posts/a-successful-git-branching-model/#release-branches)
* See also [Semantic branching model](https://dev-cafe.github.io/branching-model/) 