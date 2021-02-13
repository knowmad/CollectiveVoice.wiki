Steps for deploying new versioning. 

_NB: This work should be done on the develop branch then merged back to main._

1. Checkout `develop` branch

2. Update version
    - CV.lib (line 10 and line ~194)
    - Changes


3. Update copyright dates (on change of year)
    - CV.lib
    - README.md

4. Commit edits

5. Merge to main
    - `git checkout main`
    - `git merge --no-ff -m "Bumped version number to 1.0.4" develop`

6. Tag - `git tag -a v1.0.4 -m "my version 1.0.4"`

7. Push tag to remote - `git push --follow-tags`