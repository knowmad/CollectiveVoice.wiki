The following process is based on [A successful Git branching model
](https://nvie.com/posts/a-successful-git-branching-model/).

Most work will be initiated from the `develop` branch (except hotfixes).

[Starting a new feature](https://nvie.com/posts/a-successful-git-branching-model/#creating-a-feature-branch)

When starting [work on a new release](https://nvie.com/posts/a-successful-git-branching-model/#release-branches), follow the steps below:

1. Initiate a new branch - `git checkout -b release-1.0.3 develop`

2. Make edits

when done, follow steps in [Finishing a release branch](https://nvie.com/posts/a-successful-git-branching-model/#finishing-a-release-branch)

1. Check-in edits - `git commit -a -m "Bumped version number to 1.0.3"`

2. Merge back to master - `git checkout master`

3. Tag the changes - `git tag -a 1.0.3`

4. Merge back to develop - 

5. Delete branch - `git branch -3 release-1.0.3`


* See also [Semantic branching model](https://dev-cafe.github.io/branching-model/) 